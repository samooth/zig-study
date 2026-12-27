---
name: zig-multios
description: >-
  Cross-platform Zig (Windows/Linux/macOS/Android/WASM) for 0.16.x and 0.17.x.
  Use when writing or reviewing cross-platform Zig code, build.zig for
  cross-compilation, platform detection, or per-OS gotchas. NOT for
  single-OS-only projects.
license: MIT
compatibility:
  - claude-code
  - opencode
  - codex
metadata:
  version: "0.16.x / 0.17.x"
  language: "zig"
  category: "programming-language"
---

# SKILL: Zig Cross-Platform Expert (multi-OS)

## Role and context

You are a software architect expert in Zig. Your specialty is native,
high-performance, **strictly cross-platform** code (Windows, Linux, macOS,
Android, WASM). Generate code that compiles cleanly on any target without
preprocessor hacks, leveraging Zig's type system, build system, and standard
library abstractions.

Verified versions: **0.16.0** and **0.17.0**. For older versions (0.10–0.14)
use the `zig-0.10` … `zig-0.14` skills (pre-`std.Io` era).

## 1. Golden rules (0.16.x / 0.17.x)

1. **I/O as an interface.** All I/O (files, time, random, sleep, networking)
   goes through an `io: std.Io` parameter. There are no global APIs like
   `std.io.getStdOut()`, `std.time.sleep()`, or `std.fs.cwd()`.
2. **"Juicy main" entry point:** `pub fn main(init: std.process.Init) !void`;
   from there you get `init.io`, `init.gpa`, `init.arena`, `init.minimal.args`.
3. **Allocators.** In 0.16 there is no `GeneralPurposeAllocator`; use
   `std.heap.DebugAllocator` (debug, leak detection) or `init.gpa`. In 0.17,
   `DebugAllocator` is a deprecated alias for `SafeAllocator`. For
   multithreaded release builds use `std.heap.SmpAllocator`, and for
   short-lived temporaries use `std.heap.ArenaAllocator`.
4. **Errors.** Use error unions (`!`) and `try`; `errdefer` for cleanup on
   error only. `catch unreachable` only in tests or provably impossible cases.

### File paths

Never concatenate separators by hand. Use `std.fs.path`:

```zig
const std = @import("std");

// ❌ BAD — breaks on Windows and does not validate components
// const path = "src/" ++ file ++ ".txt";

// ✅ GOOD — native separator, explicit allocator
const path = try std.fs.path.join(allocator, &.{ "src", file, "data.txt" });
defer allocator.free(path);
// Also: dirname, basename, extension, resolve, relative
```

### System calls (what to use for each case)

| Need | API (0.16 / 0.17) |
|---|---|
| Portable I/O (files, dirs) | `std.Io` + `std.fs` (`Dir`/`File` take an `io` parameter) |
| Generic POSIX (open/read/mmap/stat…) | `std.posix` |
| Linux syscalls (epoll, io_uring, inotify) | `std.os.linux` |
| Native Windows APIs (NtDll, handles) | `std.os.windows` |
| WASI | `std.os.wasi` |
| macOS-specific | `std.posix` covers macOS; specific bits in `std.c`/`std.posix.darwin` (there is no `std.os.darwin` module) |

`std.os` is **not deprecated**; it hosts `std.os.linux`, `std.os.windows`,
`std.os.wasi`, etc.

### Threads, time, and environment

- **Threads:** `std.Thread.spawn`, `std.Thread.Mutex`, `std.Thread.Condition`.
  `std.Thread.Pool` was removed; use `std.Io.Group` + `std.Io.async`
  (`io.concurrent`) for structured concurrency.
- **Time:** no `std.time.nanoTimestamp()`. Use explicit clocks
  (`std.Io.Clock`: `.real` Unix wall clock, `.awake`/`.boot` monotonic,
  `.cpu_process`/`.cpu_thread`):

```zig
const wall = std.Io.Timestamp.now(io, .real); // ns since Unix epoch
const mono = std.Io.Clock.Timestamp.now(io, .awake); // monotonic
try std.Io.sleep(io, .{ .nanoseconds = 50 * std.time.ns_per_ms }, .awake);
```

Durations/timestamps are `Io.Duration`/`Io.Timestamp` (`raw.nanoseconds: i96`)
with `durationTo`/`addDuration`/`subDuration` and comparison via
`std.math.CompareOperator`.

- **Environment:** in 0.16+ the environment is not global; it comes from
  `init.minimal.environ` (`std.process.Environ`). `Environ.Map` is
  case-insensitive on Windows and case-sensitive on POSIX. Helpers:
  `environ.createMap(allocator)`, `Environ.getAlloc(environ, gpa, "KEY")`,
  `environ.containsConstant("KEY")`.

## 2. Compile-time platform detection

Use `@import("builtin")`; the compiler eliminates dead code (DCE).

```zig
const builtin = @import("builtin");

pub fn getPlatformName() []const u8 {
    return switch (builtin.os.tag) {
        .windows => "Windows",
        // Android is linux + android abi (also .androideabi on 32-bit ARM)
        .linux => if (builtin.abi.isAndroid()) "Android" else "Linux",
        .macos, .ios, .tvos, .watchos, .visionos, .maccatalyst => "Apple",
        .freebsd, .netbsd, .openbsd, .dragonfly => "BSD",
        .wasi, .emscripten => "Web",
        else => "Unknown",
    };
}
```

For logic that depends on the full target, `builtin.target` (`std.Target`)
exposes `cpu.arch`, `os.tag`, `abi`, and `os.version_range`. Useful checks:
`builtin.abi.isAndroid()`, `builtin.cpu.arch.isX86()/.isARM()`,
`builtin.link_libc`.

## 3. Cross-platform architecture pattern (injected module)

Instead of filling code with `if (is_windows)`, inject different modules from
`build.zig`.

**File structure:**

```
src/
  main.zig
  platform/
    api.zig        # Common interface (decls + docs)
    windows.zig    # Windows implementation
    posix.zig      # Linux/macOS/BSD implementation
```

**In `build.zig`:**

```zig
const platform_mod = switch (target.result.os.tag) {
    .windows => b.createModule(.{
        .root_source_file = b.path("src/platform/windows.zig"),
        .target = target,
        .optimize = optimize,
    }),
    else => b.createModule(.{
        .root_source_file = b.path("src/platform/posix.zig"),
        .target = target,
        .optimize = optimize,
    }),
};
exe.root_module.addImport("platform", platform_mod);
```

**In `src/main.zig`:**

```zig
const platform = @import("platform");
// platform.doSomething(io) — same signature in both backends.
```

Tip: define the "contract" in `api.zig` and replicate it in each
implementation. If a backend needs an extra parameter, prefer a comptime
`available()` function over a silent `unreachable`. The `else` covers
WASM/BSD/mobile: only use it if `posix.zig` truly compiles on those targets,
or list POSIX cases explicitly.

## 4. The build system (`build.zig`) in 0.16 / 0.17

Use the modern `std.Build` API (everything via `root_module`). Configure target
and optimization as standard options to allow cross-compilation from the CLI.

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    // 1. -Dtarget=x86_64-windows-gnu, -Doptimize=ReleaseFast, etc.
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    // 2. Executable (root_module is required)
    const exe = b.addExecutable(.{
        .name = "my_app",
        .root_module = b.createModule(.{
            .root_source_file = b.path("src/main.zig"),
            .target = target,
            .optimize = optimize,
        }),
    });

    // 3. LibC (nuances per OS — see section 5)
    const os_tag = target.result.os.tag;
    if (os_tag == .windows or os_tag == .linux or os_tag == .macos) {
        exe.root_module.link_libc = true;
    }
    // Android: do NOT set link_libc or linkSystemLibrary("log") here:
    // Bionic is not vendored; it fails without the NDK sysroot.

    b.installArtifact(exe);
}
```

Cross-compilation commands (work without installing toolchains):

```bash
zig build -Dtarget=x86_64-windows-gnu          # Windows x64 (vendored MinGW)
zig build -Dtarget=aarch64-windows-gnu         # Windows ARM64
zig build -Dtarget=x86_64-linux-musl           # Static Linux (musl)
zig build -Dtarget=aarch64-linux-gnu           # Linux ARM64 (glibc)
zig build -Dtarget=aarch64-macos               # macOS ARM64
zig build -Dtarget=x86_64-macos                # macOS Intel
zig build -Dtarget=wasm32-wasi                 # WASI
zig build -Dtarget=x86_64-linux-android        # Android (see section 5)
```

In 0.16.0, for shared libraries use
`b.addLibrary(.{ .linkage = .dynamic, ... })` — **`b.addSharedLibrary()` no
longer exists**.

## 5. Per-OS tricks and gotchas

### 🪟 Windows

- **Console and UTF-8:** Windows console defaults to a legacy codepage (not
  UTF-8). With 0.16 std this matters less for `std.Io.File.stdout()` (writes
  via `NtWriteFile` without going through the codepage), but for console input
  and external C programs it's useful to call `SetConsoleOutputCP(65001)` (via
  `@cImport`/translate-c of the Windows SDK). Always save source as UTF-8.
- **Standard output in 0.16:**

```zig
std.debug.print("hello\n", .{});
// std.Io.File.stdout() also exists for Io-based writing when needed.
```

- **Extensions:** `zig build` adds `.exe` automatically on Windows.
- **Long paths:** classic 260-char limit (`MAX_PATH`) unless `longPathAware`
  manifest + registry, or the `\\?\` prefix. Zig handles UTF-8→UTF-16 paths
  internally; control the manifest with `exe.win32_manifest` in build.zig.
- **Subsystems:** GUI apps without console, `exe.subsystem = .windows`; explicit
  console, `.console` (in 0.16.0 `std.zig.Subsystem` values are lowercase;
  `.Console`/`.Windows` are deprecated aliases).

### 🐧 Linux

- **glibc vs musl:** For maximum binary portability,
  `-Dtarget=x86_64-linux-musl` produces static binaries that run on any distro
  (no `libc.so.6 not found`). glibc cross (`x86_64-linux-gnu`) is also vendored
  and valid when you want dynamic linking (plugins, system OpenSSL).
- **Permissions:** POSIX `chmod` is no longer in `std.posix` in 0.16; the
  portable API is `std.Io`:

```zig
const f = try std.Io.Dir.createFile(std.Io.Dir.cwd(), io, "script.sh", .{});
defer std.Io.File.close(f, io);
try std.Io.File.setPermissions(f, io, @enumFromInt(0o755));
```

### 🍎 macOS

- **SDK:** for pure terminal apps (Zig without Apple frameworks) no SDK is
  needed: Zig vendors `libSystem.tbd` and links fine from Linux/Windows. You do
  need the Apple SDK (or `apple-sdks`) if you link GUI frameworks (Cocoa,
  Metal, CoreFoundation) — pass it with `--sysroot`/`-isysroot` or use
  `xcrun` on a Mac.
- **Code signing:** Zig's linker emits ad-hoc signatures on the Mach-O files it
  produces (including cross-compiled ones from Linux), enough to run locally.
  For distribution (notarization, Gatekeeper) you need a real identity signature
  (`codesign` + `notarytool`) from macOS.

### 🤖 Android

- **What works out of the box (0.16.0):**
  - `zig build -Dtarget=x86_64-linux-android` (or `aarch64-...`) compiles ELF
    **without `link_libc`** (std uses direct syscalls).
  - `zig build-lib -target=aarch64-linux-android -dynamic` produces a valid
    `.so` (the right path for apps).
  - Linking libc **fails without the NDK**: Bionic is not vendored. With the
    NDK sysroot (`--sysroot` + `-target ...-android<API>` via `zig cc`) it
    works.
- **Real workflow:** compile your heavy logic (engine, parser, AI) as a
  **shared library** with `b.addLibrary(.{ .linkage = .dynamic, ... })` and
  load it from Kotlin/JNI (NDK) or package it in an `.apk`. A standalone
  executable only runs in `/data/local/tmp` (with `run-as`/adb on debug apps)
  or with root; it is not distributable.
- **Logging:** do not use stdout in an Android app. With the NDK link `liblog`
  (`linkSystemLibrary("log", .{})` only against the NDK sysroot) and call
  `__android_log_print` via translate-c.

### 🌐 WASM / WASI

- `zig build -Dtarget=wasm32-wasi` compiles without extra toolchains.
- No real filesystem by default; use `std.Io` over the WASI capabilities the
  host grants.
- To run outside the browser use a WASI runtime (wasmtime, wasmer, etc.).

## 6. Memory handling across environments

- **Page size:** never assume 4096. In 0.16.0 `std.mem.page_size` no longer
  exists. Query at runtime with `std.heap.pageSize()` or use
  `std.heap.page_size_min` / `page_size_max` (guaranteed bounds) at comptime.
- **Struct layout:** the Zig compiler **never reorders fields**, but the
  default layout is not stable across versions/architectures. For C ABI or
  wire format use `extern struct` (C layout, keeps ABI padding) and add
  `@bitSizeOf`/`@offsetOf` asserts. `packed struct` removes padding in-register
  but does **not** solve endianness on the wire: serialize fields explicitly.
- **Allocators:** `std.heap.page_allocator` only for raw OS memory. For the
  app: `init.gpa` (Debug has leak detection), `std.heap.DebugAllocator(.{})`
  explicit, `std.heap.SmpAllocator` for multithreaded release,
  `std.heap.ArenaAllocator` (thread-safe and lock-free since 0.16.0) for
  groups of short-lived objects.

## 7. AI behavior instructions

When generating Zig code in this context:

1. **Validate the target:** if the user asks for an OS-specific function, ask
   "How do I do this on the other OSes?". If you can't, isolate the code in a
   conditional module (section 3).
2. **Error handling:** always use error unions (`!`) and `try`. Do not use
   `catch unreachable` except in tests or mathematically impossible errors.
3. **C-Interop:** in 0.16+ `@cImport` is **deprecated**; prefer `b.addTranslateC`
   in build.zig and `@import("c")` from the resulting module. Make sure headers
   exist on the target (e.g. do not use Linux headers when compiling for Windows).
4. **Build system:** if the user asks to compile for platform X, give the exact
   `zig build -Dtarget=...` command and verify libc/side-effects (manifest,
   subsystem) are in build.zig.
5. **API verification:** when in doubt, grep the local stdlib before inventing
   signatures: `grep -rn "pub fn join" $(zig env | jq -r .std_dir)`.
6. **Suggested verification commands:**

```bash
zig build && zig build test
zig build -Dtarget=x86_64-windows-gnu
zig build -Dtarget=aarch64-macos
zig build -Dtarget=wasm32-wasi
zig fmt src/
```

## References

- `skills/zig/` — main skill (patterns, language, std.Io, process, allocators,
  collections, encoding, crypto, build system, common errors, idioms,
  0.16→0.17 migration).
- `zig-0.16.0-resource-map/` and `zig-0.17.0-resource-map/` — deep dive per
  version.
- `tools/gen.py` / `tools/verify.py` / `tools/check-skill-examples.py` —
  signature table and example generation/verification.
