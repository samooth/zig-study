# Zig 0.11.0 — Build System and Cross-Compilation

See the build section in `skills/zig-0.11/SKILL.md` for the full canonical
`build.zig` sample (verified against `<zvm-root>/0.11.0/zig`).

## Build API notes

- New `std.Build` API: `pub fn build(b: *std.Build) void`,
  `b.addExecutable(.{ .name, .root_source_file, .target, .optimize })`,
  `b.addRunArtifact(exe)`, `b.installArtifact(exe)`.
- `root_source_file` is a `LazyPath` written as `.{ .path = "src/main.zig" }`;
  `b.path()` does not exist yet (added in 0.12).
- `b.standardOptimizeOption(.{})` replaces `standardReleaseOptions()`.
- Package manager debuts: `build.zig.zon` with `.name`, `.version`,
  `.dependencies`, `.paths`; dependency hashes are multihashes in `.hash`.
  `zig fetch` is not available until 0.12, so add entries manually.

```zig
// build.zig.zon (optional in 0.11.0)
.{
    .name = "my_app",
    .version = "0.1.0",
    .dependencies = .{},
    .paths = .{ "build.zig", "src" },
}
```

## Cross-compilation

```bash
zig build -Dtarget=x86_64-windows-gnu
zig build -Dtarget=x86_64-linux-musl
zig build -Dtarget=aarch64-macos
zig build -Dtarget=wasm32-wasi
```

`-Dtarget` accepts full triples (`arch-os-abi`). Libc is provided by Zig's
bundled cross-compilation targets (glibc, musl, macOS SDK stubs, MinGW).

## Useful commands

```bash
<zvm-root>/0.11.0/zig build
<zvm-root>/0.11.0/zig build test
<zvm-root>/0.11.0/zig build run -- arg1 arg2
<zvm-root>/0.11.0/zig fmt src/
<zvm-root>/0.11.0/zig env
```

## Inspecting the standard library

The generated signature table for this version lives in
`zig-0.11.0-resource-map/` and is produced by `tools/gen.py`:

```bash
python3 tools/gen.py --zig <zvm-root>/0.11.0/zig
python3 tools/verify.py --zig <zvm-root>/0.11.0/zig
```
