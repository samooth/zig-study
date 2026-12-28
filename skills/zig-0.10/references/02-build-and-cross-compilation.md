# Zig 0.10.1 — Build System and Cross-Compilation

See the build section in `skills/zig-0.10/SKILL.md` for the full canonical
`build.zig` sample (verified against `<zvm-root>/0.10.1/zig`).

## Build API notes

- Builder type is `*std.build.Builder` (lowercase) in file `std/build.zig`.
- `addExecutable(name, root_src)` and `addTest(root_src)` take positional args.
- Targets: `b.standardTargetOptions(.{})` returns a `std.zig.CrossTarget`.
- Optimization: `b.standardReleaseOptions()` (modes via `-Drelease-*` flags).
- No `build.zig.zon` and no `zig fetch`; vendor dependencies or use submodules.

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
<zvm-root>/0.10.1/zig build
<zvm-root>/0.10.1/zig build test
<zvm-root>/0.10.1/zig build run -- arg1 arg2
<zvm-root>/0.10.1/zig fmt src/
<zvm-root>/0.10.1/zig env
```

## Inspecting the standard library

The generated signature table for this version lives in
`zig-0.10.1-resource-map/` and is produced by `tools/gen.py`:

```bash
python3 tools/gen.py --zig <zvm-root>/0.10.1/zig
python3 tools/verify.py --zig <zvm-root>/0.10.1/zig
```
