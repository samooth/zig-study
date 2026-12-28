# Zig 0.18.0 — Master/Dev Overview

0.18.0 is the **development line** (not a stable release). The map is pinned to
the locally installed master compiler; the exact version is stamped into the
generated signature table.

## Status

- `master` builds report `0.18.0-dev.<build>+<hash>`; treat APIs as unstable.
- For stable references use `zig-0.17.0-resource-map/` and the `skills/zig` skill.
- Regenerate signatures whenever you update the master toolchain:

```bash
python3 tools/gen.py --zig <zvm-root>/master/zig
python3 tools/verify.py --zig <zvm-root>/master/zig
```

## What to expect from master

Master contains post-0.17 work: API churn inside `std.Io`, `std.lang`, build
system internals, and stdlib additions/removals. Always check
`<zvm-root>/master/lib/std` rather than assuming 0.17 APIs still exist.
