# Zig 0.17.0 Resource Map

A reference for **Zig 0.17.0, stable** — changes from 0.16.0, new and removed
APIs, and migration guidance.

**Version:** `0.17.0` (stable) | **Release date:** 2026-10-01 | **Source:** `<zvm-root>/0.17.0/lib/std/`

## Documents

| File | Contents |
|------|----------|
| [01-release-overview.md](01-release-overview.md) | Release facts, key themes, toolchain, known issues |
| [02-breaking-changes.md](02-breaking-changes.md) | Language, stdlib, and build-system breaking changes |
| [03-stdlib-changes.md](03-stdlib-changes.md) | New, renamed, deprecated, and removed stdlib APIs |
| [04-migration-from-0.16.md](04-migration-from-0.16.md) | Side-by-side 0.16 → 0.17 migration guide |
| [05-function-signatures.md](05-function-signatures.md) | All `pub fn` signatures extracted from stdlib (generated) |
| [06-api-diff-from-0.16.md](06-api-diff-from-0.16.md) | Added/removed public functions between 0.16.0 and 0.17.0 |

## Quick Comparison: 0.16.0 vs 0.17.0

| Area | 0.16.0 | 0.17.0 |
|------|--------|--------|
| `@cImport` | Deprecated, still compiled | **Removed**; use the external `translate-c` package |
| C translation step | `std.Build.Step.TranslateC` | Deprecated; prefer external `translate-c` package |
| Enum conversion builtins | `@enumFromInt` / `@intFromEnum` | Deprecated; new `@fromBackingInt` / `@backingInt` (`zig fmt` upgrades) |
| Language module | `std.builtin` | `std.lang` (`std.builtin` remains a deprecated alias) |
| Optimization enum | `std.builtin.OptimizeMode` (`.Debug`, `.ReleaseSafe`, …) | `std.lang.Optimize` (`.debug`, `.safe`, `.fast`, `.small`); old names deprecated |
| Debug allocator | `std.heap.DebugAllocator` | `std.heap.SafeAllocator` introduced; `DebugAllocator` remains a separate deprecated type (not an alias) |
| Stack-fallback allocator | `std.heap.StackFallbackAllocator` / `stackFallback` | Removed; `std.heap.BufferFirstAllocator` with an explicit buffer argument |
| Type reflection | `@typeInfo(T).@"struct".fields`, `info.pointer.is_const`, … | Struct-of-arrays: `@typeInfo(T).@"struct".field_names` / `field_types` / `field_attrs` / `decl_names`; pointer uses `attrs` |
| GPU module | `std.gpu` | `std.spirv`; new `@SpirvType` builtin |
| ArrayList | `getLastOrNull` / `getLast` | `last()` returns `?T`; `lastPtr()` added; `getLastOrNull` deprecated |
| `std.zon.parse` | Result + diagnostics structs | Struct-argument API with gpa/arena/source/diagnostics |
| Build root | `b.build_root` | `b.root` |
| Run step path args | `addFileArg`, `addOutputFileArg`, … | `addFileArg2`, `addOutputFileArg2`, … with options |
| Build process model | Single build runner | Separate configurer and maker processes; Build Server Protocol (`--listen=-`) |

## Present in Both 0.16.0 and 0.17.0 (Not New in 0.17)

These are sometimes misreported as new in 0.17.0:

- `std.Io.Dispatch` (macOS/iOS evented backend), `std.Io.fiber`, `std.Io.Uring`
- `std.Io.VTable.crashHandler`
- `std.Io.Threaded.io()`
- `std.ascii`
- `std.Options.networking`
- `std.heap.BrkAllocator`, `std.heap.SmpAllocator` / `std.heap.smp_allocator`
- `std.array_hash_map.Custom/Auto/String` and the deprecated `*ArrayHashMapUnmanaged`
  aliases
- `std.ArrayList` using `.empty` / allocator-passed methods (already in 0.16.0)

## Stdlib Location and Tooling

```
<zvm-root>/0.17.0/lib/std/
```

```bash
# Check the installed compiler version (prints: 0.17.0)
<zvm-root>/0.17.0/zig version

# Regenerate the signature table + HTML viewer (git-ignored)
python3 tools/gen.py --zig <zvm-root>/0.17.0/zig

# Verify generated artifacts against the installed stdlib
python3 tools/verify.py --zig <zvm-root>/0.17.0/zig
```
