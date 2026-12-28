# Zig 0.12.0 — Build System and Cross-Compilation

See the build section in `skills/zig-0.12/SKILL.md` for the full canonical
`build.zig` sample (verified against `<zvm-root>/0.12.0/zig`).

## Build API notes

- `b.path("src/main.zig")` replaces `.{ .path = ... }` (the latter becomes
  deprecated `LazyPath.relative`).
- System package mode and optional system library integration:
  `linkSystemLibrary` with `.use_pkg_config` / `preferred_link_mode` options.
- New release option plumbing (`-Doptimize=...`, `-Drelease=true|false`).
- Lazy dependencies: `.{ .url = "...", .hash = "...", .lazy = true }`.
- `build.zig.zon` still uses `.name = "string"`.

```zig
// build.zig.zon
.{
    .name = "my_app",
    .version = "0.1.0",
    .dependencies = .{},
    .paths = .{ "build.zig", "build.zig.zon", "src" },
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
<zvm-root>/0.12.0/zig build
<zvm-root>/0.12.0/zig build test
<zvm-root>/0.12.0/zig build run -- arg1 arg2
<zvm-root>/0.12.0/zig fmt src/
<zvm-root>/0.12.0/zig env
```

## Inspecting the standard library

The generated signature table for this version lives in
`zig-0.12.0-resource-map/` and is produced by `tools/gen.py`:

```bash
python3 tools/gen.py --zig <zvm-root>/0.12.0/zig
python3 tools/verify.py --zig <zvm-root>/0.12.0/zig
```
