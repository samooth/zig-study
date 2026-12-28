# Zig 0.14.0 — Build System and Cross-Compilation

See the build section in `skills/zig-0.14/SKILL.md` for the full canonical
`build.zig` sample (verified against `<zvm-root>/0.14.0/zig`).

## Build API notes

- Modules are first-class: `b.createModule(.{ .root_source_file, .target,
  .optimize, .imports })`, then `b.addExecutable(.{ .name, .root_module = mod })`,
  `b.addLibrary(.{ .linkage = .static, .name, .root_module = mod })`.
- `build.zig.zon`: `.name = .my_app` (enum literal), `.fingerprint` required,
  optional `.minimum_zig_version`; dependencies use `.hash`.
- `b.txt`? No: use `b.addWriteFiles()`/`addInstallFile` as in earlier versions;
  0.14 adds `Step.WriteFile`, `Step.RemoveDir`, `Step.Fmt`, and
  `b.addUpdateSourceFiles()`.
- File-system watching: `zig build --watch` (build runner watch mode).

```zig
// build.zig.zon
.{
    .name = .my_app,
    .version = "0.1.0",
    .fingerprint = 0x0123456789abcdef,
    .minimum_zig_version = "0.14.0",
    .dependencies = .{},
    .paths = .{ "build.zig", "build.zig.zon", "src" },
}
```

Delete `fingerprint` and run `zig build` to have the toolchain generate a
fingerprint for your package.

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
<zvm-root>/0.14.0/zig build
<zvm-root>/0.14.0/zig build test
<zvm-root>/0.14.0/zig build run -- arg1 arg2
<zvm-root>/0.14.0/zig fmt src/
<zvm-root>/0.14.0/zig env
```

## Inspecting the standard library

The generated signature table for this version lives in
`zig-0.14.0-resource-map/` and is produced by `tools/gen.py`:

```bash
python3 tools/gen.py --zig <zvm-root>/0.14.0/zig
python3 tools/verify.py --zig <zvm-root>/0.14.0/zig
```
