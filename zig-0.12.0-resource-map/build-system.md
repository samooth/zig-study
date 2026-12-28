# Zig 0.12.0 — Build System

## build.zig.zon

```zig
.{
    .name = "my_app",
    .version = "0.1.0",
    .dependencies = .{},
    .paths = .{ "build.zig", "build.zig.zon", "src" },
}
```

## build.zig (matches `zig init`)

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const exe = b.addExecutable(.{
        .name = "my_app",
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });
    b.installArtifact(exe);

    const run_cmd = b.addRunArtifact(exe);
    run_cmd.step.dependOn(b.getInstallStep());
    if (b.args) |args| run_cmd.addArgs(args);
    const run_step = b.step("run", "Run the app");
    run_step.dependOn(&run_cmd.step);

    const unit_tests = b.addTest(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });
    const run_unit_tests = b.addRunArtifact(unit_tests);
    const test_step = b.step("test", "Run unit tests");
    test_step.dependOn(&run_unit_tests.step);
}
```

## Notes

- `b.path("src/main.zig")` replaces `.{ .path = ... }` / `LazyPath.relative`.
- Lazy dependencies: `.{ .url = "...", .hash = "...", .lazy = true }`.
- System package mode and system library integration are available.
- Cross-compile with `-Dtarget=x86_64-windows-gnu`, `-Dtarget=aarch64-macos`,
  etc. Release modes use `-Doptimize=Debug|ReleaseSafe|ReleaseFast|ReleaseSmall`.
