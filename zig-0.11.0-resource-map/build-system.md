# Zig 0.11.0 — Build System

0.11.0 replaces the older `std.build` API with `std.Build` and debuts the
package manager (`build.zig.zon`).

## build.zig (matches `zig init-exe`)

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const exe = b.addExecutable(.{
        .name = "my_app",
        .root_source_file = .{ .path = "src/main.zig" },
        .target = target,
        .optimize = optimize,
    });
    b.installArtifact(exe);

    const run_cmd = b.addRunArtifact(exe);
    run_cmd.step.dependOn(b.getInstallStep());
    if (b.args) |args| run_cmd.addArgs(args);
    const run_step = b.step("run", "Run the app");
    run_step.dependOn(&run_cmd.step);
}
```

## build.zig.zon (optional for simple projects)

```zig
.{
    .name = "my_app",
    .version = "0.1.0",
    .dependencies = .{},
    .paths = .{ "build.zig", "src" },
}
```

## Key differences from 0.10.x

| Concept | 0.10.x | 0.11.0 |
|---|---|---|
| Builder | `*std.build.Builder` | `*std.Build` |
| Executable | `b.addExecutable(name, path)` | `b.addExecutable(.{ ... })` |
| Target/mode | `exe.setTarget()`, `exe.setBuildMode()` | fields in the options struct |
| Optimization | `b.standardReleaseOptions()` | `b.standardOptimizeOption(.{})` |
| Install | `exe.install()` | `b.installArtifact(exe)` |
| Run | `exe.run()` | `b.addRunArtifact(exe)` |
| Source path | string | `.{ .path = "src/main.zig" }` (`b.path()` arrives in 0.12) |

## Cross-compilation

```bash
zig build -Dtarget=x86_64-windows-gnu
zig build -Dtarget=x86_64-linux-musl
zig build -Dtarget=aarch64-macos
zig build -Dtarget=wasm32-wasi
```
