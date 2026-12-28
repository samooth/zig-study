# Zig 0.13.0 — Build System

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
}
```

## Notes

- Package cache is `.zig-cache` (renamed from `zig-cache`).
- `zig fetch --save <url>` adds a dependency entry (`.url` + `.hash`) to
  `build.zig.zon`.
- `.name` is still a string in 0.13's `build.zig.zon`.
- Cross-compile with `-Dtarget=...`; select `-Doptimize=...` for release modes.
