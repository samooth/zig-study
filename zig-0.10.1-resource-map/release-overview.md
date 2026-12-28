# Zig 0.10.1 — Release Overview

## Release Facts

| Field | Value |
|-------|-------|
| Version | 0.10.1 (bugfix release of 0.10.0) |
| 0.10.0 Release Date | 2022-10-31 |
| 0.10.1 Release Date | 2023-01-19 |
| Dev Cycle | 6 months |
| Headline | Zig is self-hosted! New relationships |

## Highlights of the 0.10.x Line

### 1. Zig Bootstrap Compiler Removed

The C++ implementation (`zig1.cpp`) is no longer used. Zig compiles itself with
its own self-hosted compiler. Bootstrapping uses `zig1` (built once from the
original C++ code) and proceeds from there.

### 2. LLVM 15, Clang 15, libc++ 15

Bundled compiler infrastructure updated.

### 3. Zig Test

`zig test` gained a "runner" architecture; test binaries export a
`panic` handler and can print their own output.

### 4. x86_64 Backend Improvements

The self-hosted compiler gained native x86_64 backend for small executables
(`-fno-llvm`), enabling the `zig cc`-less freestanding builds.

### 5. In-place `zig fmt`

Formatter semantics improved.

## Standard Library (0.10.x era)

- Managed containers: `std.ArrayList(T).init(allocator)`, methods take no allocator
- `std.StringHashMap`/`std.AutoHashMap`: `.init(allocator)`, `.put(key, value)`
- `std.heap.GeneralPurposeAllocator(.{}){}` — the debug allocator
- `std.io.getStdOut().writer()` — global stdout handle
- `std.io.bufferedWriter(writer)` — explicit 4096-byte buffered writer
- `std.time.sleep(nanoseconds)` — global sleep
- `std.crypto.random.bytes(buf)` — global random
- `std.fs.cwd()` — global working directory
- `std.json.parse(T, tokens, options)` / `std.json.stringify` — token-based JSON
- No `std.Thread.Pool` (spawn threads manually with `std.Thread.spawn`)
- No package manager (`build.zig.zon` does not exist)

## Build System (0.10.x era)

Old imperative API (pre-`std.Build`):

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
}
```

Key differences from later versions:

| Concept | 0.10.x | 0.11+ |
|---|---|---|
| Builder type | `*std.build.Builder` | `*std.Build` |
| Executable | `b.addExecutable(name, path)` | `b.addExecutable(.{ ... })` |
| Target | `exe.setTarget(target)` | passed via options struct |
| Mode | `b.standardReleaseOptions()` → `exe.setBuildMode()` | `b.standardOptimizeOption(.{})` → `.optimize` |
| Install | `exe.install()` | `b.installArtifact(exe)` |
| Run step | `exe.run()` | `b.addRunArtifact(exe)` |

## Links

- [0.10.0 Release Notes](https://ziglang.org/download/0.10.0/release-notes.html)
- [0.10.1 tarball](https://ziglang.org/download/0.10.1/zig-linux-x86_64-0.10.1.tar.xz)
