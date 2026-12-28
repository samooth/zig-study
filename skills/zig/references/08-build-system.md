# Build System Reference

`build.zig` and `build.zig.zon` for Zig 0.16.0 and 0.17.0. The two versions
share the module-based API; differences are called out inline.

## `build.zig.zon`

`.name = .my_project` (enum literal, not a string) and `.fingerprint` were
introduced in Zig 0.14, so they apply to 0.16 and 0.17 as well. `zig init`
generates a valid starting point. A minimal manifest:

```zon
.{
    .name = .my_project,
    .version = "0.1.0",
    .fingerprint = 0x1234567890abcdef,
    .minimum_zig_version = "0.17.0",
    .dependencies = .{},
    .paths = .{
        "build.zig",
        "build.zig.zon",
        "src",
    },
}
```

Generate the fingerprint by omitting the field and running `zig build`; the
compiler prints the value to paste in. Do not copy a fingerprint from another
project.

### Dependencies

```zon
.dependencies = .{
    .dep_name = .{
        .url = "git+https://example.com/repo#commit-hash",
        .hash = "dep_name-...",
    },
    // Or a local path (path and url are mutually exclusive):
    .local_dep = .{
        .path = "vendor/local_dep",
    },
},
```

`zig fetch --save <url>` adds a dependency entry and its hash. `zig build
--fetch` fetches the dependency tree; after that builds work offline.

## `build.zig`

### Basic Structure

`b.addExecutable` and `b.addTest` take a `root_module: *Module`, so create one
with `b.createModule` (private) or `b.addModule` (exported to dependents).

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const mod = b.createModule(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });

    const exe = b.addExecutable(.{
        .name = "myapp",
        .root_module = mod,
    });
    b.installArtifact(exe);

    const run_cmd = b.addRunArtifact(exe);
    run_cmd.step.dependOn(b.getInstallStep());
    // Forward arguments after `--` (version split; see Running Commands):
    //   0.16: if (b.args) |args| run_cmd.addArgs(args);
    //   0.17: run_cmd.addPassthruArgs();
    const run_step = b.step("run", "Run the app");
    run_step.dependOn(&run_cmd.step);

    const tests = b.addTest(.{
        .root_module = b.createModule(.{
            .root_source_file = b.path("src/main.zig"),
            .target = target,
            .optimize = optimize,
        }),
    });
    const run_tests = b.addRunArtifact(tests);
    const test_step = b.step("test", "Run tests");
    test_step.dependOn(&run_tests.step);
}
```

**0.17 argument forwarding:** `b.args` is gone from the `zig init` template.
Call `run_cmd.addPassthruArgs();` instead of `if (b.args) |args| ...` so
arguments after `--` are passed to the program.

**Target/optimize type:** `standardOptimizeOption` returns
`std.builtin.OptimizeMode` in 0.16 and `std.builtin.Optimize` in 0.17; both
accept `-Doptimize=Debug|ReleaseSafe|ReleaseFast|ReleaseSmall` on the command
line. `standardTargetOptions` accepts `-Dtarget=...` (for example
`aarch64-linux`).

**Build root:** 0.16 exposes `b.build_root: std.Build.Cache.Directory` and has
no `b.root`; 0.17 exposes `b.root: std.Build.Cache.Path` and no `b.build_root`.
Prefer `b.path("relative/file")` for portable source paths.

### Module Imports

`Module.CreateOptions.imports` is a slice of `.{ .name, .module }`. After
creation, use `addImport` (takes a module) or `addAnonymousImport` (takes
`CreateOptions` and creates the module for you).

```zig
const dep_mod = b.createModule(.{
    .root_source_file = b.path("src/lib.zig"),
    .target = target,
    .optimize = optimize,
});

const exe = b.addExecutable(.{
    .name = "myapp",
    .root_module = b.createModule(.{
        .root_source_file = b.path("src/main.zig"),
        .imports = &.{
            .{ .name = "mylib", .module = dep_mod },
        },
        .target = target,
        .optimize = optimize,
    }),
});

exe.root_module.addImport("other", dep_mod);
// @import("mylib") in main.zig resolves to dep_mod.
```

### Linking and C Flags

These live on the module (`*std.Build.Module`):

```zig
const mod = b.createModule(.{
    .root_source_file = b.path("src/main.zig"),
    .link_libc = true,
    .target = target,
    .optimize = optimize,
});

mod.linkSystemLibrary("z", .{});
mod.linkFramework("CoreFoundation", .{}); // macOS frameworks
mod.addIncludePath(b.path("include"));
mod.addCMacro("MY_FLAG", "1");
```

`link_libc` is a module creation option; there is no `b.linkLibC`. The same
methods are available on `exe.root_module` after creating the executable.

### Options (build-time configuration)

```zig
const use_thing = b.option(bool, "use_thing", "Enable thing") orelse false;
const optimize = b.standardOptimizeOption(.{});

// Expose a generated options module to Zig code:
const options = b.addOptions();
options.addOption(bool, "use_thing", use_thing);
mod.addOptions("build_options", options);
// In Zig: @import("build_options").use_thing
```

### Install Artifacts and Data

```zig
b.installArtifact(exe);

// installFile takes a build-root-relative path (string) and dest_rel_path.
b.installFile("data/config.json", "share/myapp/config.json");

// LazyPath sources use addInstallFile / addInstallDirectory.
const install_data = b.addInstallFile(b.path("data/config.json"), "share/myapp/config.json");
b.getInstallStep().dependOn(&install_data.step);

const install_dir = b.addInstallDirectory(.{
    .source_dir = b.path("assets"),
    .install_dir = .prefix,
    .install_subdir = "share/myapp/assets",
});
b.getInstallStep().dependOn(&install_dir.step);
```

`b.installDirectory(.{ ... })` is shorthand for adding the install directory
step to the default install step. `InstallDir.Options` fields are
`source_dir: LazyPath`, `install_dir: InstallDir`, and
`install_subdir: []const u8`.

### Generated / Temporary Files

`b.addWriteFiles()` creates a cached step for generated files;
`b.addTempFiles()` creates one for a temporary directory that is cleaned up
after a successful build. Both return `*Step.WriteFile`, whose `add(sub_path,
contents)` returns a `LazyPath`.

```zig
const wf = b.addWriteFiles();
const generated = wf.add("version.zig", "pub const version = \"1.0.0\";\n");
mod.addImport("version_info", b.createModule(.{ .root_source_file = generated }));
```

### Running Commands

```zig
const run = b.addSystemCommand(&.{ "python3", "scripts/generate.py" });
run.addArg("--output");
const out = run.addOutputFileArg("generated.zig");
run.addFileArg(b.path("input.txt"));
run.addDirectoryArg(b.path("data"));
run.setCwd(b.path("."));
run.expectExitCode(0);

// Feed a built artifact to a command:
const tool = b.addExecutable(.{ .name = "tool", .root_module = tool_mod });
const invoke = b.addRunArtifact(tool);
invoke.addArtifactArg(tool);
```

- 0.16 methods: `addArg`, `addArgs`, `addFileArg`, `addPrefixedFileArg`,
  `addDirectoryArg`, `addArtifactArg`, `addOutputFileArg`, `setCwd`,
  `expectExitCode`.
- 0.17 adds the `*2` forms (`addFileArg2`, `addDirectoryArg2`,
  `addArtifactArg2`, `addOutputFileArg2`) that take a `PathArgOptions`, plus
  `addPassthruArgs`.
- To run the program with arguments from `zig build run -- ...`, use
  `if (b.args) |args| run_cmd.addArgs(args)` in 0.16 and
  `run_cmd.addPassthruArgs()` in 0.17.

### C Interop and `addTranslateC`

`@cImport` works in 0.16 (deprecated) and is removed in 0.17. `b.addTranslateC`
and `std.Build.Step.TranslateC` still exist in the 0.17 stdlib, but the 0.17
release notes mark the build step as deprecated in favor of the external
`translate-c` package (`zig fetch --save
git+https://codeberg.org/ziglang/translate-c#zig-0.17.x`). For 0.16 and
existing 0.17 builds, the build-step form is:

```zig
const tc = b.addTranslateC(.{
    .root_source_file = b.path("src/c.h"),
    .target = target,
    .optimize = optimize,
    // .link_libc defaults to true
});
tc.addIncludePath(b.path("include"));
tc.linkSystemLibrary("glfw", .{});

const exe = b.addExecutable(.{
    .name = "myapp",
    .root_module = b.createModule(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
        .imports = &.{
            .{ .name = "c", .module = tc.createModule() },
        },
    }),
});
```

In Zig source: `const c = @import("c");`. `createModule()` adds the translated
source as a private module; the `libc` / system-library settings from the
translate-c step propagate to it. Calling `translate-c` directly from the
command line (`zig translate-c src/c.h > src/c.zig`) is another option when
you want to commit generated code.

### Package Dependencies

```zig
const dep = b.dependency("my_dep", .{
    .target = target,
    .optimize = optimize,
});
mod.addImport("my_dep", dep.module("my_dep"));
```

`b.dependency` takes the dependency name as written in `build.zig.zon` and an
options struct forwarded to the dependency's `build.zig`.

### Build Steps and Tests

- `b.step("name", "description")` creates a top-level step; pass
  `"install"` or `"test"` only via `b.getInstallStep()` / `b.step` as shown.
- `zig build` runs the default (`install`) step; `zig build test` runs your
  `"test"` step; `zig build run` runs your `"run"` step.
- `const run = b.addRunArtifact(exe);` creates a `Run` step. Wire its `.step`
  into dependencies with `step.dependOn(&run.step)`.
- A custom test can pass flags: `b.addTest(.{ .root_module = mod })`.

Useful CLI flags verified in both versions: `-Doptimize=...`,
`-Dtarget=...`, `-Dcpu=...`, `-p/--prefix`, `--release[=mode]`,
`--verbose`, `--error-style`, `--multiline-errors`, `--test-timeout`,
`--watch`, `--fuzz[=limit]`, `--fetch[=mode]`, `--fork=<path>`,
`--build-file`, `--cache-dir`, `--summary`, `--maxrss`. Run `zig build --help`
in a project directory for the authoritative list.

## Fuzzing

`zig build test --fuzz -Doptimize=ReleaseSafe` runs the test step's fuzz
targets (the `--fuzz` flag is accepted by the build runner in both versions).

## Common Patterns

### OS-Conditional Configuration

```zig
if (target.result.os.tag == .linux) {
    mod.linkSystemLibrary("epoll", .{});
}
```

### No `findSystemLibrary`

There is no `b.findSystemLibrary`. Use `mod.linkSystemLibrary("name", .{})`
and pass `--search-prefix <path>` or `--sysroot` if the library is not in a
default location.

### Checking Standard Library Source

The build system is written in Zig in `<zig>/lib/std/Build*.zig`. When a
method name is uncertain, grep the installed stdlib for `pub fn` rather than
relying on older examples.
