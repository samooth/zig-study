# Zig 0.14.0 — Build System

## build.zig.zon

```zig
.{
    .name = .my_app,
    .version = "0.1.0",
    .fingerprint = 0x0123456789abcdef,
    .minimum_zig_version = "0.14.0",
    .dependencies = .{},
    .paths = .{ "build.zig", "build.zig.zon", "src" },
}
```

Delete `fingerprint` and run `zig build` to generate one for your package.

## build.zig (matches `zig init`)

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const exe_mod = b.createModule(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });

    const exe = b.addExecutable(.{
        .name = "my_app",
        .root_module = exe_mod,
    });
    b.installArtifact(exe);

    const run_cmd = b.addRunArtifact(exe);
    run_cmd.step.dependOn(b.getInstallStep());
    if (b.args) |args| run_cmd.addArgs(args);
    const run_step = b.step("run", "Run the app");
    run_step.dependOn(&run_cmd.step);

    const unit_tests = b.addTest(.{ .root_module = exe_mod });
    const run_unit_tests = b.addRunArtifact(unit_tests);
    const test_step = b.step("test", "Run unit tests");
    test_step.dependOn(&run_unit_tests.step);
}
```

## Notes

- `b.addLibrary(.{ .linkage = .static, .name = "mylib", .root_module = mod })`
  replaces `b.addStaticLibrary`.
- Modules support `.imports`: `.{ .name = "dep", .module = dep_mod }`.
- File-system watching: `zig build --watch`.
- Cross-compile with `-Dtarget=...`; select `-Doptimize=...`.
