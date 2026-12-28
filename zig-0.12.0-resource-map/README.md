# Zig 0.12.0 Resource Map

Reference for Zig 0.12.0: release notes summary, build system, stdlib cheat
sheet, and generated function signatures.

## Contents

- [`release-overview.md`](release-overview.md) — release facts, highlights, links
- [`build-system.md`](build-system.md) — canonical `build.zig` and package setup
- [`stdlib-cheat-sheet.md`](stdlib-cheat-sheet.md) — entry point, allocators, containers, I/O
- `03-function-signatures.md` — extracted `pub fn` signatures from `<zig>/lib/std` (generated)
- `functions.html` — interactive HTML viewer (generated)

## Regeneration

```bash
python3 tools/gen.py --zig <zvm-root>/0.12.0/zig
```

## Verification

```bash
python3 tools/verify.py --zig <zvm-root>/0.12.0/zig
```
