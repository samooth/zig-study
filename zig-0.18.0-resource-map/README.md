# Zig 0.18.0 Resource Map

Generated reference for Zig 0.18.0 (master/dev) standard library.

## Contents

- [`master-overview.md`](master-overview.md) — what the 0.18.0 master line means
- `07-function-signatures.md` — extracted `pub fn` signatures from `<zig>/lib/std` (generated)
- `functions.html` — interactive HTML viewer (generated)

## Regeneration

```bash
python3 tools/gen.py --zig <zvm-root>/master/zig
```

## Verification

```bash
python3 tools/verify.py --zig <zvm-root>/master/zig
```

> Note: 0.18.0 is a development/master line. Regenerate against your local master build to match the exact version.
