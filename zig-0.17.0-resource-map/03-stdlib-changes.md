# Zig 0.17.0 — Standard Library Changes

New, renamed, deprecated, and removed APIs in the stable 0.17.0 standard
library compared to 0.16.0.

## New and Reworked APIs

### `std.lang` Replaces `std.builtin`

`builtin.zig` is replaced by `lang.zig`; `std.builtin` remains as a deprecated
alias (`pub const builtin = lang;`). The module contains `Type`,
`Optimize`, `CallingConvention`, `GlobalLinkage`, `SymbolVisibility`,
`AtomicOrder`, `ReduceOp`, `AtomicRmwOp`, `LinkMode`, `SubSystem`, and related
language definitions.

### `std.lang.Optimize`

`OptimizeMode` was renamed to `Optimize` and its tags lowercased:

```zig
const optimize: std.lang.Optimize = .debug;
switch (optimize) {
    .debug => {},
    .safe => {},
    .fast => {},
    .small => {},
}
```

`.Debug`, `.ReleaseSafe`, `.ReleaseFast`, and `.ReleaseSmall` remain only as
deprecated declarations; equality, inequality, and `switch` expressions using
the old names fail to compile. `std.lang.Optimize.runtimeSafety` is preferred
over `std.debug.runtime_safety`. `std.builtin.OptimizeMode` is a deprecated
alias.

### `std.lang.Type` Struct-of-Arrays Layout

The `Type` union tags were already lowercase in 0.16.0; 0.17.0 changes the
payload layouts:

- **Pointer**: `size`, `attrs` (`@"const"`, `@"volatile"`, `@"allowzero"`,
  `@"addrspace"`, `@"align"`), `child`, `sentinel_ptr`. The old direct fields
  (`is_const`, `is_volatile`, `alignment`, `address_space`, `is_allowzero`)
  were removed.
- **Struct**: `is_tuple`, `layout`, `backing_integer`, `field_names`,
  `field_types`, `field_attrs`, `decl_names`.
- **Enum**: `tag_type`, `mode` (`.exhaustive` / `.nonexhaustive`),
  `field_names`, `field_values`, `decl_names`.
- **Union**: `layout`, `tag_type`, `backing_integer`, `field_names`,
  `field_types`, `field_attrs`, `decl_names`.
- **Fn**: `attrs` (`@"callconv"`, `varargs`), `is_generic`, `return_type`,
  `param_types`, `param_attrs` (`@"noalias"`).
- **Opaque**: `decl_names`.
- **ErrorSet**: a struct with `error_names: ?[]const [:0]const u8` (previously
  `?[]const Error`).

```zig
const s = @typeInfo(MyStruct).@"struct";
inline for (s.field_names, s.field_types, s.field_attrs) |name, T, attrs| {
    _ = name;
    _ = T;
    _ = attrs;
}
for (s.decl_names) |decl_name| _ = decl_name;

const f = @typeInfo(@TypeOf(myFn)).@"fn";
_ = f.attrs.@"callconv";
_ = f.attrs.varargs;
_ = f.param_types;
```

### `std.heap.SafeAllocator`

New thread-safe debugging allocator with leak reporting and strong
use-after-free / double-free detection. It is initialized with a backing
allocator and options, and `.deinit()` returns the leak count:

```zig
var safe: std.heap.SafeAllocator = .init(std.heap.page_allocator, .{});
defer _ = safe.deinit();
const allocator = safe.allocator();
```

`std.heap.DebugAllocator` and `std.heap.Check` are deprecated, but
`DebugAllocator` is still a **separate** implementation in
`heap/debug_allocator.zig` (not an alias for `SafeAllocator`).
`DebugAllocatorConfig` is replaced by `SafeAllocator.Options`. When using the
deprecated `DebugAllocator`, initialize it with `.init`:

```zig
var dbg: std.heap.DebugAllocator(.{}) = .init;
defer _ = dbg.deinit();
const allocator = dbg.allocator();
```

### `std.heap.BufferFirstAllocator`

Reworked and renamed from `StackFallbackAllocator` (which is removed, along
with `std.heap.stackFallback`). The caller provides the buffer slice, so the
buffer alignment can be controlled and `.allocator()` no longer mutates the
type:

```zig
var stack_buf: [256]u8 = undefined;
var stack: std.heap.BufferFirstAllocator = .init(&stack_buf, gpa);
const allocator = stack.allocator();
```

### `std.ArrayList`

- `getLastOrNull` is deprecated and renamed to `last()` (returns `?T`).
- `getLast` is deprecated; use `last().?`.
- `lastPtr()` returns `?*T`.
- Debug builds add pointer-stability checking for `ArrayList`.
- `ArrayList` already used `.empty` and allocator-passed methods in 0.16.0;
  `ArrayListUnmanaged` and `ArrayListAligned` are deprecated aliases in 0.17.0.

```zig
var list: std.ArrayList(u32) = .empty;
defer list.deinit(gpa);
try list.append(gpa, 1);
const maybe_last: ?u32 = list.last();
const ptr: ?*u32 = list.lastPtr();
_ = maybe_last;
_ = ptr;
```

### `std.spirv` Replaces `std.gpu`

`gpu.zig` was renamed to `spirv.zig`, and `std.gpu` was removed in favor of
`std.spirv`. New functionality includes:

- `Scope` and `MemorySemantics`
- `controlBarrier`, `memoryBarrier`, `workgroupBarrier`
- `specConst`
- `imageSampleImplicitLod`, `imageQuerySize`, `imageWrite`
- SPIR-V builtins such as `position_in`, `frag_coord`, and
  `global_invocation_id`

Together with the new `@SpirvType` builtin, SPIR-V images, samplers, sampled
images, and runtime arrays can be declared as ordinary Zig types when
targeting SPIR-V. `@SpirvType` is a compile error on non-SPIR-V targets.

### Formatting and ZON

- `std.fmt.allocPrint` and `allocPrintSentinel` are deprecated in favor of
  `allocator.print(...)` and `allocator.printSentinel(...)`:
  `try gpa.print("{s}={d}", .{ x, y });`
- The `{q}` format specifier now allows UTF-8 through without mangling;
  `{qf}` escapes the output of a `format()` as a double-quoted literal.
- `std.zon.parse` now uses struct arguments and an arena for results and
  diagnostics:

```zig
var diag: std.zon.parse.Diagnostics = undefined;
const result = std.zon.parse.fromSlice(MyType, .{
    .gpa = gpa,
    .arena = arena,
    .source = source,
    .diagnostics = &diag,
}) catch |err| switch (err) {
    error.ParseZon => diag.fatal("input.zon"),
    error.OutOfMemory => return err,
};
_ = result; // result is allocated from the arena; free the arena in its usual way
```

  Method renames: `fromSliceAlloc` → `fromSlice`, old `fromSlice` →
  `fromSliceNoAlloc`; `updateFrom*` variants were added.

### Other Stdlib Changes

- `std.bit_set`: renamed `IntegerBitSet` → `Integer`, `ArrayBitSet` → `Array`,
  `StaticBitSet` → `Static`, `DynamicBitSetUnmanaged` → `Dynamic`;
  `DynamicBitSet` is now `DynamicManaged` and managed bitsets are deprecated.
  `initEmpty`/`initFull` removed in favor of `empty`/`full`.
- `std.enums.EnumSet`: `initEmpty`/`initFull` replaced by `empty`/`full`.
- `std.heap.memory_pool`: `AlignedManaged` and `ExtraManaged` removed in favor
  of `Aligned` and `Extra`.
- `std.meta.fieldInfo`, `fieldNames`, and `fieldTypes` are deprecated in favor
  of `@typeInfo`. `std.meta.BackingInt` was added, along with `AbsorbSentinel`,
  `BareUnion`, `Slice`, `declarations`, `tags`, and `stringToEnum` signature
  updates.
- `std.debug.SafetyLock` gained `lockShared` / `unlockShared`.
- `std.mem.eql` and `std.mem.findDiff` now handle float slices correctly
  (NaN is not equal to itself, disabling the same-memory short-circuit for
  floats).
- `std.mem.containsAtLeastScalar` now takes `(T, list, element, minimum)`,
  replacing both the old deprecated function and `containsAtLeastScalar2`.
- `std.mem.readPackedIntNative`/`Foreign` and
  `writePackedIntNative`/`Foreign` were removed; use `readPackedInt` /
  `writePackedInt` with an explicit endian value.
- `std.DoublyLinkedList.pop` → `popLast` (`pop` kept as deprecated alias).
- `std.ascii.indexOfIgnoreCase*` removed in favor of `findIgnoreCase*`.
- `std.Io.net.HostName` gained `fromUri`; `std.Uri.getHost` was moved there
  and `Uri.getHostAlloc` was removed. `Uri` no longer validates hostnames.
- `std.Io.Semaphore.waitTimeout` added.
- `std.fs.path` added appending variants for relative/resolve operations.
- `std.Target.parseCpuModel` now returns an optional instead of an error.
- `std.debug.Pdb` deduplicates inline source locations.
- `@exp` and `@exp2` gained `f128` support.
- `@import("builtin")` deprecated `cpu`, `os`, `abi`, and `object_format` in
  favor of `builtin.target.cpu`, `.target.os`, `.target.abi`, and
  `.target.ofmt` (to be removed in 0.18.0).
- `std.Io.Dir.openFile`/`createFile` use `Dir.OpenFileOptions` /
  `Dir.CreateFileOptions`; the `File.OpenFlags` / `File.CreateFlags` aliases
  were removed.
- `std.Io` batch/queue APIs changed; see
  [06-api-diff-from-0.16.md](06-api-diff-from-0.16.md).

## Deprecated / Removed / Renamed Summary

| Old | New / Status |
|-----|--------------|
| `@cImport` | Removed; external `translate-c` package |
| `std.Build.Step.TranslateC` | Deprecated in favor of `translate-c` package |
| `@enumFromInt`, `@intFromEnum` | Deprecated; use `@fromBackingInt`, `@backingInt` |
| `std.builtin` | Deprecated alias for `std.lang` |
| `std.builtin.OptimizeMode` | Deprecated alias for `std.lang.Optimize` |
| `std.gpu` | Renamed to `std.spirv` |
| `std.heap.DebugAllocator`, `DebugAllocatorConfig`, `Check` | Deprecated; `SafeAllocator`, `SafeAllocator.Options` |
| `std.heap.StackFallbackAllocator`, `stackFallback` | Removed; `BufferFirstAllocator` |
| `std.heap.memory_pool.AlignedManaged`, `ExtraManaged` | Removed; `Aligned`, `Extra` |
| `std.ArrayList.getLastOrNull`, `getLast` | `last()`, `last().?`, `lastPtr()` |
| `std.ArrayListUnmanaged`, `ArrayListAligned` | Deprecated aliases |
| `std.meta.fieldInfo`, `fieldNames`, `fieldTypes` | Deprecated; `@typeInfo` |
| `std.fmt.allocPrint`, `allocPrintSentinel` | Deprecated; `Allocator.print`, `printSentinel` |
| `std.bit_set.*BitSet` names | `Integer`, `Array`, `Static`, `Dynamic`; `DynamicManaged` deprecated |
| `std.DoublyLinkedList.pop` | `popLast` |
| `std.ascii.indexOfIgnoreCase*` | `findIgnoreCase*` |
| `std.mem.read/writePackedIntNative/Foreign` | `read/writePackedInt` |
| `std.Io.SelectUnion`, `std.Io.select` | Removed; see Io API diff |
| `std.zon.parse` old signature | Struct-argument API; method renames |
| `std.Uri.getHost`, `getHostAlloc` | `std.Io.net.HostName.fromUri`; removed |

## Unchanged from 0.16.0 (Do Not Treat as New in 0.17)

- `std.Io.Dispatch`, `std.Io.fiber`, `std.Io.Uring`, and the `Evented`
  backend selection (macOS/iOS already used Dispatch in 0.16.0).
- `std.Io.VTable.crashHandler` and `std.Io.Threaded.io()`.
- `std.ascii` module and its classification/conversion functions.
- `std.Options.networking`.
- `std.heap.BrkAllocator`, `std.heap.SmpAllocator` / `std.heap.smp_allocator`.
- `std.array_hash_map.Custom/Auto/String` and the deprecated
  `ArrayHashMapUnmanaged` / `AutoArrayHashMapUnmanaged` /
  `StringArrayHashMapUnmanaged` aliases.
- `std.heap.ArenaAllocator` source filename (already `heap/ArenaAllocator.zig`
  in 0.16.0).

## Build System Changes (Summary)

- Separate configurer and maker processes; Build Server Protocol via
  `zig build --listen=-`; `--print-configuration` prints configuration as ZON.
- `b.build_root` → `b.root`; `ConfigHeader.Options.include_guard_override` →
  `include_guard`; `LazyPath.getDisplayName` → `format` with `{f}`;
  `LazyPath.basename` removed.
- `b.findProgram` split into `findProgram` and `findProgramLazy`; new
  configuration dependency tracking helpers (`dependOnFileContents`,
  `dependOnFileMetadata`, `dependOnDirectoryContents`,
  `dependOnDirectoryMetadata`) and cache poisoning controls
  (`--cache-poison`).
- `Run` step `add*Arg` APIs replaced by `add*Arg2` variants taking option
  structs; passthrough arguments use `addPassthruArgs()`.
- `Fmt` step paths/exclude paths are `LazyPath` lists (`b.pathList`).
- `Step.Options.addOptionPath` now requires choosing file, directory
  (`addOptionPathDirectory`), or untracked (`addOptionPathUntracked`).
- `b.dependencyLazy` and `error.LazyDependencyNeeded` support lazy
  dependencies.
- Package management moved from the compiler into the build system; new
  `--pkg-path`, `ZIG_LOCAL_PKG_DIR`, and `zig cache-cat`.
- `zig fetch --save` fetches both globally and locally; plain `zig fetch`
  fetches globally.
- Windows DLL `PATH` adjustments for `Run` args now apply only to `argv[0]`.
- Windows resource compilation is moving to an external package; corresponding
  `std.Build` helpers are deprecated.
