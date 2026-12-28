# Zig 0.17.0 — Migration from 0.16.0

Side-by-side migration guide from Zig 0.16.0 to stable Zig 0.17.0. All new
snippets target 0.17.0; old snippets target 0.16.0. For the complete list of
changed function signatures, see
[06-api-diff-from-0.16.md](06-api-diff-from-0.16.md).

## C Translation: `@cImport` → External `translate-c` Package

`@cImport` is removed. The release notes deprecate `std.Build.Step.TranslateC`
(`b.addTranslateC`) in favor of the official external package:

```bash
zig fetch --save git+https://codeberg.org/ziglang/translate-c#zig-0.17.x
```

```zig
// build.zig
const std = @import("std");
const Translator = @import("translate_c").Translator;

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const translate_c = b.dependency("translate_c", .{});
    const translator: Translator = .init(translate_c, .{
        .c_source_file = b.path("src/c.h"),
        .target = target,
        .optimize = optimize,
        // Optional: .link_system_libs = &.{ .{ .name = "m" } },
    });

    const exe = b.addExecutable(.{
        .name = "my_app",
        .root_module = b.createModule(.{
            .root_source_file = b.path("src/main.zig"),
            .target = target,
            .optimize = optimize,
            .imports = &.{
                .{ .name = "c", .module = translator.mod },
            },
        }),
    });
    b.installArtifact(exe);
}
```

```zig
// src/main.zig (0.17.0)
const c = @import("c");
```

## Enum and Bit-Pattern Builtins

### `@enumFromInt` / `@intFromEnum` → `@fromBackingInt` / `@backingInt`

The old builtins still compile in 0.17.0 but are deprecated; `zig fmt` rewrites
them:

```zig
const Tag = enum(u8) { a = 1, b = 2 };

// 0.16.0 (also accepted as deprecated in 0.17.0)
const tag_old: Tag = @enumFromInt(1);
const raw_old: u8 = @intFromEnum(tag_old);

// 0.17.0 (preferred)
const tag: Tag = @fromBackingInt(1);
const raw: u8 = @backingInt(tag);
```

`@fromBackingInt` takes the exact backing integer type (use `@intCast` when
starting from a wider integer). Empty enums now require `noreturn` as their
backing integer.

### `@bitCast` Changes

- Array/vector casts now use the logical bit representation concatenated in
  element order; behavior is endian-agnostic and can differ from 0.16.0.
- Casting `extern struct` / `extern union` with `@bitCast` is now a compile
  error. Use `@ptrCast` or an `extern union` for type punning:

```zig
const TwoBytes = extern struct { b0: u8, b1: u8 };

const bytes: TwoBytes = .{ .b0 = 0x12, .b1 = 0xAB };
// 0.17.0:
const int_ptr: *align(1) const u16 = @ptrCast(&bytes);
_ = int_ptr;
```

### Removed Syntax and Semantics

| 0.16.0 | 0.17.0 |
|--------|--------|
| `const a = [1]u8{0} ** N;` | `const a: [N]u8 = @splat(0);` |
| `void{}` | `{}` |
| `errdefer \|err\| { ... }` | Use an inner function plus `catch \|err\|` |
| `i0` | `u0` |
| `internal` / `link_once` linkage | Do not `@export` internal symbols; use `weak` instead of `link_once` |
| `@hasDecl(T, "non_pub")` could be true in same file | `@hasDecl` returns true only for public declarations |
| `@enumFromInt` / `@intFromEnum` | Prefer `@fromBackingInt` / `@backingInt` |
| `@divCeil` not available | New builtin `@divCeil(a, b)` |

## Allocators

### General-Purpose Debug Allocator

0.16.0 has `DebugAllocator` (not `GeneralPurposeAllocator`). In 0.17.0,
`SafeAllocator` is the recommended thread-safe allocator; `DebugAllocator` is
deprecated but remains a separate type, not an alias. Both use `.init`.

```zig
// 0.16.0
var dbg: std.heap.DebugAllocator(.{}) = .init;
defer _ = dbg.deinit();
const allocator = dbg.allocator();

// 0.17.0 — prefer SafeAllocator
var safe: std.heap.SafeAllocator = .init(std.heap.page_allocator, .{});
defer _ = safe.deinit(); // returns the leak count
const allocator2 = safe.allocator();

// Still compiles in 0.17.0 (deprecated, separate implementation):
var old_dbg: std.heap.DebugAllocator(.{}) = .init;
defer _ = old_dbg.deinit();
const allocator3 = old_dbg.allocator();
```

`DebugAllocatorConfig` is replaced by `SafeAllocator.Options`.
`std.heap.Check` is deprecated. `std.heap.DebugAllocator` must be initialized
with `.init`; the old default struct-literal initialization is deprecated.

### Stack Fallback → Buffer First

`StackFallbackAllocator` and `std.heap.stackFallback` are removed. Use
`BufferFirstAllocator` with an explicit buffer slice:

```zig
// 0.16.0
var stack = std.heap.stackFallback(256, gpa);
const allocator = stack.get();

// 0.17.0
var stack_buf: [256]u8 = undefined;
var stack: std.heap.BufferFirstAllocator = .init(&stack_buf, gpa);
const allocator = stack.allocator();
```

## Type Introspection (`@typeInfo`)

The union tags are lowercase in both versions (`@typeInfo(T).@"struct"`), but
0.17.0 changes the payload layouts.

### Pointer Attributes

```zig
// 0.16.0
const p = @typeInfo(*const u32).pointer;
if (p.is_const) {}
const align_val = p.alignment;
_ = align_val;

// 0.17.0
const p = @typeInfo(*const u32).pointer;
if (p.attrs.@"const") {}
const align_val = p.attrs.@"align";
_ = align_val;
_ = p.child;
_ = p.sentinel_ptr;
```

### Struct Fields (Struct-of-Arrays)

```zig
// 0.16.0
inline for (@typeInfo(MyStruct).@"struct".fields) |field| {
    _ = field.name;
    _ = field.type;
}

// 0.17.0
const info = @typeInfo(MyStruct).@"struct";
inline for (info.field_names, info.field_types, info.field_attrs) |name, T, attrs| {
    _ = name; // [:0]const u8
    _ = T;    // type
    _ = attrs; // FieldAttributes
}
for (info.decl_names) |decl_name| _ = decl_name;
_ = info.is_tuple;
_ = info.layout;
_ = info.backing_integer;
```

### Enum, Union, Function, Opaque, ErrorSet

```zig
// 0.16.0
const e = @typeInfo(MyEnum).@"enum";
_ = e.is_exhaustive;
inline for (e.fields) |field| { _ = field.name; _ = field.value; }

const u = @typeInfo(MyUnion).@"union";
inline for (u.fields) |field| { _ = field.name; _ = field.type; }

const f = @typeInfo(@TypeOf(myFn)).@"fn";
_ = f.calling_convention;
_ = f.is_var_args;
inline for (f.params) |param| { _ = param.type; }

inline for (@typeInfo(MyOpaque).@"opaque".decls) |decl| { _ = decl.name; }
const names_old: ?[]const std.builtin.Type.Error = @typeInfo(error{A}).error_set;
_ = names_old;

// 0.17.0
const e = @typeInfo(MyEnum).@"enum";
_ = e.tag_type;
_ = e.mode == .exhaustive;
inline for (e.field_names, e.field_values) |name, value| { _ = name; _ = value; }

const u = @typeInfo(MyUnion).@"union";
_ = u.tag_type;
_ = u.backing_integer;
inline for (u.field_names, u.field_types) |name, T| { _ = name; _ = T; }

const f = @typeInfo(@TypeOf(myFn)).@"fn";
_ = f.attrs.@"callconv";
_ = f.attrs.varargs;
_ = f.is_generic;
_ = f.return_type;
inline for (f.param_types, f.param_attrs) |T, attrs| { _ = T; _ = attrs; }

inline for (@typeInfo(MyOpaque).@"opaque".decl_names) |name| { _ = name; }
const err_info = @typeInfo(error{A}).error_set;
_ = err_info.error_names; // ?[]const [:0]const u8
```

## Modules and Names

| 0.16.0 | 0.17.0 |
|--------|--------|
| `std.builtin` | `std.lang` (`std.builtin` is a deprecated alias) |
| `std.builtin.OptimizeMode` (`.Debug`, `.ReleaseSafe`, `.ReleaseFast`, `.ReleaseSmall`) | `std.lang.Optimize` (`.debug`, `.safe`, `.fast`, `.small`) |
| `@import("builtin").cpu/os/abi/object_format` | `@import("builtin").target.cpu/os/abi/ofmt` (old names deprecated, to be removed in 0.18.0) |
| `std.gpu` | `std.spirv` |
| `std.fmt.allocPrint(gpa, fmt, args)` | `gpa.print(fmt, args)` (`std.fmt.allocPrint` deprecated) |
| `std.Uri.getHost` | `std.Io.net.HostName.fromUri` |
| `std.Uri.getHostAlloc` | Removed; use `HostName.fromUri` with a buffer |
| `std.Io.File.OpenFlags` / `CreateFlags` | `std.Io.Dir.OpenFileOptions` / `CreateFileOptions` |

```zig
// 0.17.0 — optimize mode
const mode: std.lang.Optimize = .debug;
switch (mode) {
    .debug => {},
    .safe => {},
    .fast => {},
    .small => {},
}

// 0.17.0 — hostname extraction from a URI
var host_buf: [std.Io.net.HostName.max_len]u8 = undefined;
const host = try std.Io.net.HostName.fromUri(uri, &host_buf);
_ = host;
```

## Containers, Formatting, and ZON

### ArrayList

```zig
// 0.16.0
var list: std.ArrayList(u32) = .empty;
defer list.deinit(gpa);
try list.append(gpa, 1);
if (list.getLastOrNull()) |last| { _ = last; }
const last_value = list.getLast();

// 0.17.0
var list2: std.ArrayList(u32) = .empty;
defer list2.deinit(gpa);
try list2.append(gpa, 1);
if (list2.last()) |last| { _ = last; }
const last_value2 = list2.last().?;
const last_ptr: ?*u32 = list2.lastPtr();
_ = last_ptr;
```

### Bit Sets

```zig
// 0.16.0
const S = std.bit_set.StaticBitSet(16);
var set = S.initEmpty();
set = S.initFull();

// 0.17.0
const S2 = std.bit_set.Static(16);
var set2: S2 = .empty;
set2 = .full;

const Dyn = std.bit_set.Dynamic; // unmanaged; pass allocator arguments
_ = Dyn;
```

`IntegerBitSet` → `Integer`, `ArrayBitSet` → `Array`, `StaticBitSet` →
`Static`, `DynamicBitSetUnmanaged` → `Dynamic`; `DynamicBitSet` is now
`DynamicManaged` and is deprecated. `std.enums.EnumSet` uses `.empty` / `.full`
instead of `initEmpty` / `initFull`.

### Memory Pools

`std.heap.memory_pool.AlignedManaged` and `ExtraManaged` were removed. Use
`std.heap.memory_pool.Aligned(Item, alignment)` and
`std.heap.memory_pool.Extra(Item, options)`, which have the unmanaged API
(allocator passed to methods).

### ZON Parsing

`std.zon.parse` now takes a struct argument and allocates results/diagnostics
from the provided arena:

```zig
// 0.17.0
var diag: std.zon.parse.Diagnostics = undefined;
const value = std.zon.parse.fromSlice(MyConfig, .{
    .gpa = gpa,
    .arena = arena,
    .source = source,
    .diagnostics = &diag,
}) catch |err| switch (err) {
    error.ParseZon => diag.fatal("config.zon"),
    error.OutOfMemory => return err,
};
_ = value;
```

Method renames: `fromSliceAlloc` → `fromSlice`, old `fromSlice` →
`fromSliceNoAlloc`; `updateFrom*` variants were added for updating an
existing value.

## Notable Stdlib Function Changes

- `std.meta.fieldInfo`, `fieldNames`, `fieldTypes` → use `@typeInfo` directly.
- `std.DoublyLinkedList.pop` → `popLast` (`pop` is a deprecated alias).
- `std.ascii.indexOfIgnoreCase*` → `findIgnoreCase*`.
- `std.mem.containsAtLeastScalar(T, list, element, minimum)` — parameter order
  changed; old calls may still compile but be wrong. Audit call sites.
- `std.mem.readPackedIntNative/Foreign` and `writePackedIntNative/Foreign` →
  `readPackedInt` / `writePackedInt` with an endian argument.
- `std.mem.eql` / `std.mem.findDiff` now handle float slices correctly.
- `std.heap.memory_pool` managed variants removed (see above).
- `std.Io.Batch` queue methods use `min` instead of `target`;
  `SelectUnion` / `select` were removed. See
  [06-api-diff-from-0.16.md](06-api-diff-from-0.16.md) for all signature
  changes.
- `std.Io.net.IpAddress.connect` / `listen` and `Ip6Address.format` now take
  pointers to the address instead of values.

## Build System

### Root, LazyPath, and ConfigHeader

```zig
// 0.16.0
// b.build_root                 (Cache.Directory)
// lazy_path.getDisplayName()
// lazy_path.basename(...)
// config_header_options.include_guard_override

// 0.17.0
// b.root                       (Cache.Path)
// std.fmt.allocPrint(arena, "{f}", .{lazy_path})  // or writer.print("{f}", ...)
// basename removed (not known until make phase)
// config_header_options.include_guard
```

### Finding Programs

`b.findProgram` is split into two APIs:

- `b.findProgram(...)` searches immediately during configuration and **poisons
  the configuration cache**; use it when configuration logic must observe the
  result.
- `b.findProgramLazy(...)` returns a `LazyPath`; the search runs only if a
  depending step uses the path, and it does not poison the cache.

### Run Step Arguments

The `add*Arg` helpers were replaced by `add*Arg2` variants taking an options
struct (`PathArgOptions` or `ArgOptions`), and passthrough arguments are now
declared as a group:

```zig
// 0.16.0
if (b.args) |args| run_cmd.addArgs(args);
// run_cmd.addFileArg(lazy_path);
// run_cmd.addOutputFileArg("out.txt");

// 0.17.0
run_cmd.addPassthruArgs();
// run_cmd.addFileArg2(lazy_path, .{});
// run_cmd.addOutputFileArg2("out.txt", .{});
```

Changed helpers include `addArtifactArg`, `addOutputFileArg`, `addFileArg`,
`addFileContentArg`, `addOutputDirectoryArg`, `addDirectoryArg`,
`addDepFileOutputArg` (and their prefixed variants) → `...Arg2`.

### Fmt Step and Options

- Fmt step `paths` and `exclude_paths` are now `LazyPath` lists; use
  `b.pathList(&.{ "src", "build.zig", ... })`.
- `Step.Options`: explicitly choose `addOptionPath` (file),
  `addOptionPathDirectory` (directory), or `addOptionPathUntracked` (opts out
  of dependency tracking).

### Configuration Caching and Dependencies

- Build configurations are cached; configure-time side effects are tracked via
  configured cache poisoning.
- Prefer explicit dependency declarations:
  `dependOnFileContents`, `dependOnFileMetadata`,
  `dependOnDirectoryContents`, `dependOnDirectoryMetadata`.
- `b.dependencyLazy(...)` can return `error.LazyDependencyNeeded`; build
  functions propagating that error cause dependencies to be fetched.
- Override cache behavior with `--cache-poison[=pure|poisoned|disallowed|ignored]`
  and inspect with `--print-configuration`.

### Packaging

Package management moved from the compiler into the build system. New flags
and environment variables include `--pkg-path` and `ZIG_LOCAL_PKG_DIR`.
`zig fetch --save` fetches globally and locally; `zig fetch` alone fetches
only into the global cache. Tools and IDEs can consume the build graph via
`zig build --listen=-` (Build Server Protocol).

## Migration Checklist

- [ ] Remove all `@cImport`; add external `translate-c` dependency and import
      `translator.mod`.
- [ ] Replace `@enumFromInt` / `@intFromEnum` with `@fromBackingInt` /
      `@backingInt` (or run `zig fmt`).
- [ ] Audit `@bitCast` uses involving arrays/vectors, `extern struct`, or
      `extern union`.
- [ ] Remove `**` array multiplication, `void{}`, `errdefer |err|`, `i0`,
      and unsupported linkage tags.
- [ ] Migrate `DebugAllocator` to `SafeAllocator` and
      `StackFallbackAllocator` to `BufferFirstAllocator`.
- [ ] Update `@typeInfo` accesses for pointer attrs and struct-of-arrays
      container fields.
- [ ] Replace `std.builtin` / old optimize tags with `std.lang` / lowercase
      `std.lang.Optimize`; update `builtin.cpu/os/abi/object_format` to
      `builtin.target.*`.
- [ ] Replace `std.gpu` with `std.spirv`; use `@SpirvType` for SPIR-V types.
- [ ] Update `std.ArrayList` (`last`, `lastPtr`), `bit_set` names,
      `memory_pool.Aligned/Extra`, `allocPrint` → `allocator.print`,
      `zon.parse`, `Uri.getHost` → `HostName.fromUri`, and `Io.Dir` option
      types.
- [ ] Update `build.zig`: `b.root`, `include_guard`, `{f}` LazyPath formatting,
      findProgram split, `add*Arg2`, `addPassthruArgs`, Fmt `b.pathList`,
      option path methods, and configuration dependency declarations.
- [ ] Rebuild and test on target platforms; for x86_64-linux incremental
      builds try `zig build -fincremental --watch`.
