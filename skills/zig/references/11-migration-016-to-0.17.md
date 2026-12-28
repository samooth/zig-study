# Migration: 0.16 → 0.17

Key source-level changes when upgrading from Zig 0.16.x to stable 0.17.0. Both
releases share the `std.Io` architecture, `std.process.Init` entry point,
unmanaged `ArrayList`, module-based `build.zig`, and `.name`/`.fingerprint`
in `build.zig.zon`. See `zig-0.17.0-resource-map/` for the full change list.

## Language and Builtins

### `@cImport` Removed

`@cImport` works in 0.16 (deprecated) and is removed in 0.17.

```zig
// 0.16 only:
// const c = @cImport({ @cInclude("foo.h"); });
```

In 0.17 the official path is the external `translate-c` package:

```bash
zig fetch --save git+https://codeberg.org/ziglang/translate-c#zig-0.17.x
```

`b.addTranslateC` / `std.Build.Step.TranslateC` still exist in the 0.17
stdlib, but the release notes deprecate the built-in step in favor of that
package. See `08-build-system.md`.

### Enum Backing-Integer Builtins

`@backingInt` and `@fromBackingInt` are added in 0.17. The old builtins still
compile (deprecated) and `zig fmt` can rewrite them.

| Works in both | Added in 0.17, preferred |
|---------------|--------------------------|
| `@enumFromInt(x)` | `@fromBackingInt(x)` — `x` must have the exact backing integer type |
| `@intFromEnum(e)` | `@backingInt(e)` |

```zig
const Tag = enum(u8) { a = 1, b = 2 };

fn convert(raw: u8) Tag {
    return @fromBackingInt(raw); // exact backing type; use @intCast if needed
}

fn raw(tag: Tag) u8 {
    return @backingInt(tag);
}
```

`@backingInt` also works on tagged unions with a backing integer. Empty enums
use `noreturn` as their backing integer in 0.17.

### `@bitCast`, `@splat`, and Removed Syntax

- Array repetition `a ** b` is removed; use `@splat`: `const a: [4]u8 =
  @splat(0);`.
- `@bitCast` reinterprets logical bits (element-order for arrays/vectors),
  and casts involving `extern struct`/`extern union` are no longer allowed;
  use `@ptrCast` on a pointer with appropriate alignment for in-memory
  reinterpretation.
- `void{}` is removed (use `{}`).
- `errdefer |err|` capture is removed; use an inner function or `catch |err|`.
- `i0` is removed (use `u0`).
- `@hasDecl` now reports only public declarations.

### `@typeInfo` Layout Changes

Tags were already lowercase in 0.16 (`@typeInfo(T).@"struct"`); 0.17 changes
the payload shapes:

| Type | 0.16 | 0.17 |
|------|------|------|
| Pointer | `is_const`, `is_volatile`, `alignment`, `address_space`, `is_allowzero` | `attrs.@"const"`, `attrs.@"volatile"`, `attrs.@"align"`, `attrs.@"addrspace"`, `attrs.@"allowzero"` |
| Struct | `fields`, `decls` | `field_names`, `field_types`, `field_attrs`, `decl_names` |
| Enum | `fields`, `decls`, `is_exhaustive` | `field_names`, `field_values`, `decl_names`, `mode` (`.exhaustive`/`.nonexhaustive`) |
| Union | `fields`, `decls` | `field_names`, `field_types`, `field_attrs`, `decl_names`, `layout`, `tag_type`, `backing_integer` |
| Fn | `calling_convention`, `is_var_args`, `params` | `attrs.@"callconv"`, `attrs.varargs`, `is_generic`, `return_type`, `param_types`, `param_attrs` |
| Opaque | `decls` | `decl_names` |
| ErrorSet | `?[]const Error` | struct with `error_names: ?[]const [:0]const u8` |

See `02-language-reference.md` for exact field lists in both versions.

## Standard Library

### `std.builtin` → `std.lang`

`std.builtin` remains as a deprecated alias for `std.lang`.
`std.builtin.OptimizeMode` becomes `std.lang.Optimize` with lowercase tags:

```zig
// 0.16
const mode: std.builtin.OptimizeMode = .Debug;

// 0.17
const mode: std.lang.Optimize = .debug;
```

Tags: `.debug`, `.safe`, `.fast`, `.small`. `.Debug`, `.ReleaseSafe`,
`.ReleaseFast`, `.ReleaseSmall` remain as deprecated declarations, but pair
comparisons/switch arms with the lowercase tags. In `@import("builtin")`,
prefer `builtin.target.os` / `.cpu` / `.abi` / `.ofmt` over deprecated
top-level fields (`os`, `cpu`, `abi`, `object_format`).

### Allocators

`DebugAllocator` still exists in 0.17 as a separate deprecated declaration;
`SafeAllocator` is the new allocator (not an alias):

```zig
fn alloc16(gpa: std.mem.Allocator) !void {
    var dbg: std.heap.DebugAllocator(.{}) = .init;
    defer _ = dbg.deinit();
    const buf = try dbg.allocator().alloc(u8, 16);
    dbg.allocator().free(buf);
    _ = gpa;
}

// 0.17 only:
fn alloc17(gpa: std.mem.Allocator) !void {
    var safe: std.heap.SafeAllocator = .init(gpa, .{});
    defer _ = safe.deinit();
    const buf = try safe.allocator().alloc(u8, 16);
    safe.allocator().free(buf);
}
```

`std.heap.StackFallbackAllocator` / `std.heap.stackFallback` are removed in
0.17. Use `BufferFirstAllocator`:

```zig
fn fallback17(gpa: std.mem.Allocator) !void {
    var buf: [256]u8 = undefined;
    var alloc = std.heap.BufferFirstAllocator.init(&buf, gpa);
    const slice = try alloc.allocator().alloc(u8, 32);
    alloc.allocator().free(slice);
}
```

`memory_pool.AlignedManaged`/`ExtraManaged` are removed in favor of
`Aligned`/`Extra`.

### Bit Sets and Enum Sets

- `DynamicBitSetUnmanaged` is renamed `Dynamic`, `StaticBitSet` is `Static`;
  `DynamicBitSet` becomes `DynamicManaged` (old names remain aliases).
- Static sets use `.empty` / `.full`; 0.17 removed the static
  `initEmpty`/`initFull` helpers.
- `EnumSet.empty` / `.full` replace `initEmpty` / `initFull` (0.16 has both).

### Other Stdlib Changes

| Area | Change |
|------|--------|
| GPU | `std.gpu` → `std.spirv` |
| Lists | `DoublyLinkedList.pop` → `popLast`; `ArrayList.getLastOrNull` → `last`; `getLast` → `last().?`; `lastPtr()` added |
| ASCII | `indexOfIgnoreCase*` → `findIgnoreCase*` |
| Mem | `containsAtLeastScalar` argument order changes from `(T, list, minimum, element)` to `(T, list, element, minimum)` |
| Packed ints | `readPackedIntNative/Foreign` and `writePackedIntNative/Foreign` removed; use `readPackedInt`/`writePackedInt` with endian |
| URI | `getHost` moves to `std.Io.net.HostName.fromUri`; `getHostAlloc` removed |
| ZON | `std.zon.parse` reworked; `fromSliceAlloc` → `fromSlice`, old `fromSlice` → `fromSliceNoAlloc` |
| Debug format | `Duration` formats with `{f}`, not `{D}` |
| Random/time | no `std.crypto.random`, `std.time.Instant/Timer`; use `std.Io` (`io.random`, `std.Io.Timestamp`, `std.Io.Duration`, `std.Io.sleep`) |

`std.meta.fieldNames` and `std.meta.fieldTypes` still exist in 0.17 but access
shapes differ (slices vs fixed arrays; `fieldTypes` is new); using
`@typeInfo` directly avoids version-specific `std.meta` helpers.

## Build System

| 0.16 | 0.17 |
|------|------|
| `b.build_root: Cache.Directory` | `b.root: Cache.Path` |
| `if (b.args) \|args\| run_cmd.addArgs(args)` | `run_cmd.addPassthruArgs()` |
| `run.addFileArg`/`addArtifactArg`/etc. | `...Arg2` variants with options (`PathArgOptions`); old forms remain |
| `LazyPath.getDisplayName` | `format` via `{f}` |
| `b.findProgram` | split into `findProgram` and `findProgramLazy` |
| `ConfigHeader` `include_guard_override` | `include_guard` |
| Single build runner | Separate configurer/maker processes; new cache format |

0.17 adds `--cache-poison`, `--print-configuration`,
`--print-configuration-path`, `--listen=-`; `--global-cache-dir` was present
in 0.16's `zig build` help but not 0.17's. Package management moves into the
build system.

## Migration Checklist

- [ ] Remove all `@cImport`; add external `translate-c` (or retain
      `b.addTranslateC` only if accepting the 0.17 deprecation).
- [ ] Replace `std.builtin` with `std.lang`; lowercase `.debug/.safe/.fast/.small`.
- [ ] Update `@typeInfo` field accesses (pointer attrs, flat field arrays, enum mode).
- [ ] Decide on `SafeAllocator` vs deprecated `DebugAllocator`; replace
      `stackFallback` with `BufferFirstAllocator`.
- [ ] Replace `std.gpu` with `std.spirv`.
- [ ] Audit `containsAtLeastScalar`, `@bitCast`, `**`, `errdefer |err|`, `void{}`.
- [ ] Update bit-set type names and `initEmpty`/`initFull` for static sets.
- [ ] Update build scripts: `b.root`, `addPassthruArgs`, `*Arg2` variants.
- [ ] Run tests under `ReleaseSafe` as well as Debug.
