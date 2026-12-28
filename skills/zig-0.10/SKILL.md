---
name: zig-0.10
description: >-
  Zig 0.10.1 patterns and best practices. Use when writing, reviewing, debugging
  or migrating Zig 0.10.1 code. Covers language semantics, standard library
  (pre-std.Io era), allocators, build.zig/build.zig.zon, and cross-compilation.
license: MIT
compatibility:
  - claude-code
  - opencode
  - codex
metadata:
  version: "0.10.1"
  language: "zig"
  category: "programming-language"
---

# SKILL: Zig 0.10.1

## When to use this skill

- Writing new Zig code targeting **0.10.1** (compiler at
  `<zvm-root>/0.10.1/zig`).
- Debugging compilation errors in 0.10.1.
- Reviewing Zig 0.10.1 code for outdated patterns from later versions.
- Migrating from 0.9.x or earlier to 0.10.1.
- Working with `build.zig` / `build.zig.zon` in the 0.10.1 format.

> Note: this skill covers **0.10.1**, belonging to the **pre-`std.Io` era**.
> For 0.16.x / 0.17.x use the `zig/` skill in this same repository.

## Target version and local binary

```bash
<zvm-root>/0.10.1/zig version   # 0.10.1
<zvm-root>/0.10.1/zig env       # std_dir, lib_dir, version
```

## Key differences by version (quick view)

| Feature | 0.9.x / 0.10.x (this skill) | 0.11.x / 0.14.x | 0.16.x / 0.17.x (`zig` skill) |
|---|---|---|---|
| Entry point | `pub fn main() !void` | same | `pub fn main(init: std.process.Init) !void` |
| File I/O | `std.fs.cwd().openFile(...)` | same | `std.Io.Dir.cwd().openFile(io, ...)` |
| Stdout I/O | `std.io.getStdOut().writer()` | same | `std.Io.File.stdout().writer(io, ...)` |
| Time / sleep | `std.time.sleep(nanos)` | same | `io.sleep(duration, clock)` |
| Random | `std.crypto.random.bytes(buf)` | same | `io.random(buf)` |
| Default allocator | `GeneralPurposeAllocator(.{}){}` | same | `init.gpa` (DebugAllocator 0.16 / SafeAllocator 0.17) |
| ArrayList init | `ArrayList(T){}` | same | `ArrayList(T).empty` |

## Golden rules (Zig 0.10.1)

1. **Explicit allocator.** Functions that allocate receive an `Allocator`.
2. **Error unions (`!`).** `try` to propagate, `errdefer` to clean up on error.
3. **Comptime over runtime.** Invariants and code generation in comptime.
4. **Types before functions.** Define types with `struct`/`enum` before using them.

## Entry point

```zig
pub fn main() !void {
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const allocator = gpa.allocator();

    std.debug.print("hello, world\n", .{});
}
```

## Allocators

```zig
const std = @import("std");

var gpa = std.heap.GeneralPurposeAllocator(.{}){};
defer _ = gpa.deinit();
const allocator = gpa.allocator();

var arena = std.heap.ArenaAllocator.init(allocator);
defer arena.deinit();
const tmp = arena.allocator();
```

## Files (pre-0.16 global API)

```zig
const std = @import("std");

const file = try std.fs.cwd().openFile("data.txt", .{});
defer file.close();

const contents = try file.readToEndAlloc(allocator, 1024 * 1024);
defer allocator.free(contents);
std.debug.print("contents: {s}\n", .{contents});
```

## ArrayList and HashMap

```zig
const std = @import("std");

var list = std.ArrayList(u32).init(allocator);
defer list.deinit();
try list.append(42);

var map = std.StringHashMap(u32).init(allocator);
defer map.deinit();
try map.put("key", 99);
```

## Error handling

```zig
const std = @import("std");

pub fn read(path: []const u8, allocator: std.mem.Allocator) ![]u8 {
    const file = try std.fs.cwd().openFile(path, .{});
    errdefer file.close();
    return try file.readToEndAlloc(allocator, 1024 * 1024);
}
```

## build.zig and build.zig.zon (0.10.1)

There is **no package manager and no `build.zig.zon`** in 0.10.1; dependencies
are vendored or checked out as git submodules.

**build.zig** (matches `zig init-exe`):

```zig
const std = @import("std");

pub fn build(b: *std.build.Builder) void {
    const target = b.standardTargetOptions(.{});
    const mode = b.standardReleaseOptions();

    const exe = b.addExecutable("my_app", "src/main.zig");
    exe.setTarget(target);
    exe.setBuildMode(mode);
    exe.install();

    const run_cmd = exe.run();
    run_cmd.step.dependOn(b.getInstallStep());
    if (b.args) |args| run_cmd.addArgs(args);
    const run_step = b.step("run", "Run the app");
    run_step.dependOn(&run_cmd.step);

    const exe_tests = b.addTest("src/main.zig");
    exe_tests.setTarget(target);
    exe_tests.setBuildMode(mode);
    const test_step = b.step("test", "Run unit tests");
    test_step.dependOn(&exe_tests.step);
}
```

Use `exe.linkLibC()` / `exe.linkSystemLibrary("z")` on the artifact.

Cross-compilation commands:

```bash
zig build -Dtarget=x86_64-windows-gnu
zig build -Dtarget=x86_64-linux-musl
zig build -Dtarget=aarch64-macos
zig build -Dtarget=wasm32-wasi
```

## Compile-time platform detection

```zig
const builtin = @import("builtin");

pub fn platformName() []const u8 {
    return switch (builtin.os.tag) {
        .windows => "Windows",
        .linux => if (builtin.abi == .android) "Android" else "Linux",
        .macos, .ios, .tvos, .watchos => "Apple",
        .freebsd, .netbsd, .openbsd => "BSD",
        .wasi, .emscripten => "Web",
        else => "Unknown",
    };
}
```

## References

- `references/01-language-and-stdlib.md` — version-pinned language and stdlib notes.
- `references/02-build-and-cross-compilation.md` — build system and cross-compilation.
- `zig-0.10.1-resource-map/` — prose notes plus generated function signatures
  (regenerate with `python3 tools/gen.py --zig <zvm-root>/0.10.1/zig`).
- Local stdlib source: `<zvm-root>/0.10.1/lib/std`.

> Tip: before inventing a signature, grep the local stdlib:
> `grep -rn "pub fn readToEndAlloc" <zvm-root>/0.10.1/lib/std`
