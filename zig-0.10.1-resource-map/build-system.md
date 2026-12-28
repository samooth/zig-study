# Zig 0.10.1 — Build System

No `build.zig.zon`, no package manager, no module system. Dependencies are
git submodules or vendored sources compiled together.

## Canonical build.zig (verified against `zig init-exe`)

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
    if (b.args) |args| {
        run_cmd.addArgs(args);
    }
    const run_step = b.step("run", "Run the app");
    run_step.dependOn(&run_cmd.step);

    const exe_tests = b.addTest("src/main.zig");
    exe_tests.setTarget(target);
    exe_tests.setBuildMode(mode);
    const test_step = b.step("test", "Run unit tests");
    test_step.dependOn(&exe_tests.step);
}
```

## Facts

- There is no package manager and no `build.zig.zon` in 0.10.x; dependencies
  are vendored or added as git submodules.
- `-Dtarget=...` is the standard cross-compilation switch; release mode is
  selected through `standardReleaseOptions()`.

- Builder type: `*std.build.Builder` (lowercase `build`)
- `addExecutable(name: []const u8, root_src: ?[]const u8)` — positional args
- `addTest(root_src: []const u8)` — positional
- Optimize modes via `standardReleaseOptions()`: `.Debug`, `.ReleaseSafe`,
  `.ReleaseFast`, `.ReleaseSmall`
- Cross-compilation: `zig build -Dtarget=x86_64-windows-gnu` (the `-Dtarget`
  option exists but target is expressed via `std.zig.CrossTarget` parsed
  strings; for full control set `exe.target`)

## Cross-compilation from CLI

```bash
zig build -Dtarget=x86_64-windows-gnu
zig build -Dtarget=aarch64-linux-musl
zig build -Dtarget=aarch64-macos
zig build -Dtarget=wasm32-wasi
```

## Dependencies in 0.10.x

There is no package manager. Options:

1. Git submodules + `addAnonymousImport`/relative imports
2. Vendor sources into the repo
3. Use system libraries via `exe.linkSystemLibrary("foo")`

## Links

- [0.10 build system docs](https://ziglang.org/learn/overview/#the-zig-build-system)
