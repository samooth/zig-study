# Zig 0.17.0 — Breaking Changes from 0.16.0

Major source-breaking changes in the stable 0.17.0 release. This is not an
exhaustive function-by-function list; see
[06-api-diff-from-0.16.md](06-api-diff-from-0.16.md) for the signature diff and
the official release notes for every change.

## Language and Builtins

### `@cImport` Removed

`@cImport` was deprecated in 0.16.0 and is removed in 0.17.0. The build-system
`TranslateC` step is also deprecated; the official migration path is the
external `translate-c` package:

```bash
zig fetch --save git+https://codeberg.org/ziglang/translate-c#zig-0.17.x
```

```zig
// build.zig
const Translator = @import("translate_c").Translator;

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const translate_c = b.dependency("translate_c", .{});
    const translator: Translator = .init(translate_c, .{
        .c_source_file = b.path("src/c.h"),
        .target = target,
        .optimize = optimize,
    });

    // Import the translated module as "c" from Zig code:
    // .imports = &.{ .{ .name = "c", .module = translator.mod } }
    _ = translator;
}
```

### Enum Backing-Integer Builtins

`@backingInt` and `@fromBackingInt` are new and replace the now-deprecated
`@intFromEnum` and `@enumFromInt`. The old builtins still compile in 0.17.0,
but `zig fmt` rewrites them to the new ones.

```zig
const Tag = enum(u8) { a = 1, b = 2 };

const raw: u8 = 1;
const tag: Tag = @fromBackingInt(raw); // exact backing integer type
const back: u8 = @backingInt(tag);

// Still accepted (deprecated) in 0.17.0:
const old_tag: Tag = @enumFromInt(raw);
const old_raw: u8 = @intFromEnum(old_tag);
```

`@backingInt` also works on tagged unions (returns the active tag's backing
integer) and on bit-packed types with explicit backing integers. Empty enums
must now use `noreturn` as their backing integer, and `@bitCast` to an enum
performs a safety check for invalid tag values.

### `@bitCast` Semantics Changed

`@bitCast` now reinterprets the **logical bit representation**, independent of
target endianness. Integer↔integer, integer↔packed struct/union casts are
unchanged. Array and vector casts use concatenated element logical bits in
element order; this can silently change behavior compared to 0.16.0,
especially on big-endian targets. Audit all `@bitCast` uses involving arrays
or vectors.

Casts involving `extern struct` or `extern union` are no longer allowed:

```zig
const TwoBytes = extern struct { b0: u8, b1: u8 };

// 0.17.0: error: cannot @bitCast from extern struct
// const int: u16 = @bitCast(bytes);

// Use @ptrCast for in-memory reinterpretation:
const bytes: TwoBytes = .{ .b0 = 0x12, .b1 = 0xAB };
const int_ptr: *align(1) const u16 = @ptrCast(&bytes);
```

### Syntax and Semantic Removals

| Change | Migration |
|--------|-----------|
| Array multiplication `a ** b` removed | Use `@splat` (e.g. `const a: [N]u8 = @splat(0);`) |
| `void{}` removed | Use `{}` |
| `errdefer |err|` capture removed | Split into an inner fallible function or `catch |err|` |
| `i0` removed | Use `u0` |
| `internal` / `link_once` `GlobalLinkage` tags removed | Omit `@export` for internal symbols; use `weak` instead of `link_once` |
| `@hasDecl` found file-local non-public declarations | Now returns `true` only for public declarations |
| Coercing/dereferencing comptime-length slice to array pointer | **Newly allowed** (`const arr: [3]u16 = slice.*;`) |
| `@SpirvType` | New builtin for SPIR-V image/sampler/runtime-array types |
| `@divCeil` | New builtin for integer division rounded toward +infinity |

## Standard Library Breaking Changes

### `std.builtin` → `std.lang`

`std.builtin` is a deprecated alias for `std.lang` and will be removed after
0.17.0. `std.builtin.OptimizeMode` is replaced by `std.lang.Optimize`:

```zig
// 0.16.0
const mode: std.builtin.OptimizeMode = .Debug;

// 0.17.0
const mode: std.lang.Optimize = .debug;
```

The old `.Debug`, `.ReleaseSafe`, `.ReleaseFast`, `.ReleaseSmall` names are
kept only as backwards-compatible declarations; expressions using `==`, `!=`,
or `switch` must switch to `.debug`, `.safe`, `.fast`, `.small`.

Also deprecated in `@import("builtin")`: `cpu`, `os`, `abi`, and
`object_format`. Use `builtin.target.cpu`, `.target.os`, `.target.abi`, and
`.target.ofmt` instead.

### `std.gpu` → `std.spirv`

`std.gpu` was renamed to `std.spirv`. SPIR-V image sampling, query, write, and
barrier helpers were added, and `@SpirvType` creates SPIR-V-only types.

### Allocator Changes

`std.heap.SafeAllocator` is the new thread-safe debug allocator. The release
notes describe `DebugAllocator` and `std.heap.Check` as deprecated, but
`DebugAllocator` is still a separate implementation in
`heap/debug_allocator.zig` — it is **not** an alias for `SafeAllocator`.

```zig
// 0.16.0 (still compiles in 0.17.0, deprecated)
var dbg: std.heap.DebugAllocator(.{}) = .init;
defer _ = dbg.deinit();
const old_allocator = dbg.allocator();

// 0.17.0
var safe: std.heap.SafeAllocator = .init(std.heap.page_allocator, .{});
defer _ = safe.deinit(); // returns leak count
const allocator = safe.allocator();
```

`StackFallbackAllocator` and `std.heap.stackFallback` were removed.
`BufferFirstAllocator` replaces them and takes the buffer as an argument:

```zig
var stack_buf: [256]u8 = undefined;
var stack: std.heap.BufferFirstAllocator = .init(&stack_buf, gpa);
const allocator = stack.allocator();
```

`DebugAllocatorConfig` is replaced by `SafeAllocator.Options`. Note that the
old `std.heap.GeneralPurposeAllocator` does not exist in 0.16.0 or 0.17.0.

### `@typeInfo` / `std.lang.Type` Restructured

The union tags were already lowercase in 0.16.0 (`@typeInfo(T).@"struct"`);
0.17.0 changes the payload layouts, especially the struct-of-arrays fields for
containers and the `attrs` grouping for pointers and functions.

| Type | 0.16.0 | 0.17.0 |
|------|--------|--------|
| Pointer | `is_const`, `is_volatile`, `alignment`, `address_space`, `is_allowzero` | `attrs.@"const"`, `attrs.@"volatile"`, `attrs.@"align"`, `attrs.@"addrspace"`, `attrs.@"allowzero"` |
| Struct | `fields`, `decls` | `field_names`, `field_types`, `field_attrs`, `decl_names` (plus `is_tuple`, `layout`, `backing_integer`) |
| Enum | `fields`, `decls`, `is_exhaustive` | `field_names`, `field_values`, `decl_names`, `mode` (`exhaustive`/`nonexhaustive`), `tag_type` |
| Union | `fields`, `decls` | `field_names`, `field_types`, `field_attrs`, `decl_names`, `layout`, `tag_type`, `backing_integer` |
| Fn | `calling_convention`, `is_var_args`, `params` | `attrs.@"callconv"`, `attrs.varargs`, `is_generic`, `return_type`, `param_types`, `param_attrs` |
| Opaque | `decls` | `decl_names` |
| ErrorSet | `?[]const Error` | struct with `error_names: ?[]const [:0]const u8` |

```zig
const info = @typeInfo(*const u32).pointer;
_ = info.attrs.@"const";
_ = info.attrs.@"align";
_ = info.child;

const s = @typeInfo(MyStruct).@"struct";
inline for (s.field_names, s.field_types, s.field_attrs) |name, T, attrs| {
    _ = name;
    _ = T;
    _ = attrs;
}
```

### Removed / Renamed Stdlib APIs

- `std.meta.fieldInfo`, `fieldNames`, `fieldTypes` are deprecated; use
  `@typeInfo` directly.
- `std.fmt.allocPrint` / `allocPrintSentinel` are deprecated; use
  `allocator.print(...)` / `allocator.printSentinel(...)`.
- `std.bit_set.IntegerBitSet` → `Integer`, `ArrayBitSet` → `Array`,
  `StaticBitSet` → `Static`, `DynamicBitSetUnmanaged` → `Dynamic`;
  `DynamicBitSet` is now `DynamicManaged` (deprecated). `initEmpty` /
  `initFull` were removed in favor of `empty` / `full`.
- `std.enums.EnumSet.initEmpty` / `initFull` → `empty` / `full`.
- `std.heap.memory_pool.AlignedManaged` / `ExtraManaged` were removed; use
  `Aligned` / `Extra`.
- `std.DoublyLinkedList.pop` → `popLast`.
- `std.ascii.indexOfIgnoreCase*` removed → `findIgnoreCase*`.
- `std.mem.containsAtLeastScalar` argument order changed: `(T, list, element, minimum)` (the old deprecated function had `minimum` before `element`; audit call sites — old calls may compile but be wrong).
- `std.mem.readPackedIntNative` / `readPackedIntForeign` / `writePackedIntNative` / `writePackedIntForeign` removed; use `readPackedInt` / `writePackedInt` with an endian argument.
- `std.ArrayList.getLastOrNull` → `last`; `getLast` → `last().?`; `lastPtr()` added.
  `ArrayListUnmanaged` and `ArrayListAligned` are deprecated aliases.
- `std.zon.parse` was reworked to take a struct of `gpa`, `arena`, `source`,
  `diagnostics`; `fromSliceAlloc` → `fromSlice`, old `fromSlice` →
  `fromSliceNoAlloc`, and `updateFrom*` variants were added.
- `std.Uri.getHost` moved to `std.Io.net.HostName.fromUri`;
  `Uri.getHostAlloc` was removed. `Uri` no longer performs hostname validation.
- `std.Io.Dir.openFile`/`createFile` now consistently use
  `Dir.OpenFileOptions` / `Dir.CreateFileOptions` (the `File.OpenFlags` and
  `File.CreateFlags` aliases were removed).
- `std.Io` batch APIs changed (for example `target` → `min` in queue
  `get`/`put`, and `SelectUnion` / `select` were removed); see the function
  diff for details.

## Build System Breaking Changes

From the official 0.17.0 release notes:

| 0.16.0 | 0.17.0 |
|--------|--------|
| `b.build_root` (`Cache.Directory`) | `b.root` (`Cache.Path`) |
| `ConfigHeader.Options.include_guard_override` | `include_guard` |
| `LazyPath.getDisplayName` | `format` with `{f}` (`getDisplayName` deprecated) |
| `LazyPath.basename` | Removed (name is not known until make phase) |
| `b.findProgram` | Split into `findProgram` (configure-time, poisons cache) and `findProgramLazy` (returns `LazyPath`) |
| `Run.addArtifactArg` / `addFileArg` / `addOutputFileArg` / `addFileContentArg` / `addOutputDirectoryArg` / `addDirectoryArg` / `addDepFileOutputArg` (and prefixed variants) | `...Arg2` variants taking options (`PathArgOptions` / `ArgOptions`) |
| `run_cmd.addArgs(b.args.?)` | `run_cmd.addPassthruArgs()` |
| Fmt step `paths` / `exclude_paths` string slices | `LazyPath` lists, typically built with `b.pathList(&.{...})` |
| `addOptionPath` ambiguous for files/directories | Choose `addOptionPath`, `addOptionPathDirectory`, or `addOptionPathUntracked` |
| Override build runner | Removed (use Build Server Protocol / `--listen=-`) |
| Single build runner | Separate configurer and maker processes |
| Text cache format | Binary cache format; new cache API / `zig cache-cat` |

Package management moved from the compiler into the build system. New CLI
flags include `--pkg-path`, `ZIG_LOCAL_PKG_DIR`, and `--cache-poison`.
`--print-configuration` prints the configuration as ZON.

## Quick Grep Safety Net

```bash
rg "@cImport" --include "*.zig"
rg "addTranslateC|Step\.TranslateC" --include "*.zig"
rg "@enumFromInt|@intFromEnum" --include "*.zig"
rg "std\.builtin|OptimizeMode|\.Debug\b|\.ReleaseSafe\b" --include "*.zig"
rg "std\.gpu" --include "*.zig"
rg "DebugAllocator|StackFallbackAllocator|stackFallback" --include "*.zig"
rg "@typeInfo\([^)]*\)\.(Struct|Pointer|Enum|Union|Fn|Opaque|ErrorSet)|\.is_const\b|\.is_volatile\b|\.is_allowzero\b|\.is_exhaustive\b|\.calling_convention\b|\.is_var_args\b|\.fields\b|\.decls\b" --include "*.zig"
rg "allocPrint|fieldInfo|fieldNames|fieldTypes|getLastOrNull|getLast\b" --include "*.zig"
rg "indexOfIgnoreCase|readPackedIntNative|writePackedIntForeign|containsAtLeastScalar" --include "*.zig"
rg "\.pop\(\)" --include "*.zig"        # verify DoublyLinkedList; use popLast()
rg "b\.build_root|getDisplayName|\.basename\(|add(Artifact|File|OutputFile|FileContent|OutputDirectory|Directory|DepFileOutput)Arg\b|addArgs\(" --include "*.zig"
rg "initEmpty|initFull|DynamicBitSet\b|StaticBitSet\b" --include "*.zig"
```
