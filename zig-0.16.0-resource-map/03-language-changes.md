# Zig 0.16.0 — Language Changes

## Builtin Changes

### @Type Removed

`@Type` has been removed. Use focused builtins instead:

`@Type` is removed completely (it does not work for enums or any other type).
It is replaced by focused builtins:

| Old | New |
|-----|-----|
| `@Type(.{ .int = .{ .signedness = s, .bits = n } })` | `@Int(s, n)` |
| `@Type(.{ .@"struct" = ... })` | `@Struct(layout, backing_int, field_names, field_types, field_attrs)` |
| `@Type(.{ .@"union" = ... })` | `@Union(layout, arg_type, field_names, field_types, field_attrs)` |
| `@Type(.{ .@"enum" = ... })` | `@Enum(tag_int, mode, field_names, field_values)` |
| tuple type via `@Type(.{ .@"struct" = ... .is_tuple = true })` | `@Tuple(&.{ u32, bool })` |
| `@Type(.{ .pointer = ... })` | `@Pointer(size, attrs, Element, sentinel)` |
| `@Type(.{ .@"fn" = ... })` | `@Fn(param_types, param_attrs, return_type, attrs)` |
| `@Type(.enum_literal)` | `@EnumLiteral()` |
| `@TypeInfo(T)` | `@typeInfo(T)` (lowercase `t`, unchanged) |

**Note:** `@Type` used to allow reifying tuple types with `comptime` fields and
error sets; those use cases have no direct replacement.

### @cImport Deprecated

Still compiles in 0.16.0, but will be removed in 0.17.0. Migration:

```zig
// OLD
const c = @cImport({
    @cInclude("stdio.h");
});

// NEW — build.zig
const translate_c = b.addTranslateC(.{
    .root_source_file = b.path("src/c.h"),
    .target = target,
    .optimize = optimize,
});

// NEW — src/main.zig
const c = @import("c");
```

### @Tuple

New builtin for constructing tuple types:

```zig
const MyTuple = @Tuple(&.{ u32, []const u8, bool });
```

## Syntax Changes

### Packed Struct/Union Changes

- Pointers are now **forbidden** inside packed structs and unions
- Equality comparisons on packed unions are now directly supported (no need to wrap in packed struct)

### Runtime Vector Indexing Forbidden

Runtime vector indexing is no longer allowed. Use `@as` or explicit element access instead.

### Switch Statement Changes

- Lazy values are properly resolved before comparisons with prong items
- Evaluation order is now the same for all switch types (with or without label)

### Equality Comparisons on Packed Unions

```zig
const PackedUnion = packed union {
    a: u32,
    b: u32,
};
// Now you can compare directly:
if (x == y) { ... } // Previously required wrapping in packed struct
```

## Type System Changes

### Reworked Type Resolution

- Internal dependency graph is now acyclic (except for actual dependency loops)
- Eliminates "over-analysis" — rebuilding more code than necessary
- Fixes the biggest inconsistency between incremental and non-incremental builds
- Some code that previously compiled may now hit a dependency loop error

### Pointer Changes

- Pointers inside packed structs/unions: **forbidden**
- `[*c]` pointers: behavior unchanged

## Removed Features

### `std.builtin.subsystem`

Removed — subsystem detection was flaky and not needed at compile time. The actual subsystem is only known at link time.

**Alternative:** Determine at runtime if needed.

### `std.Target.SubSystem`

Moved to `std.zig.SubSystem`. Old location kept as deprecated alias.

### `ucontext_t` and Related

Removed from standard library. Deprecated in POSIX, not available in musl.

## Renamed APIs

| Old | New |
|-----|-----|
| `std.mem.trimLeft` | `std.mem.trimStart` |
| `std.mem.trimRight` | `std.mem.trimEnd` |
| `std.process.getCwd` | `std.process.currentPath` |
| `std.process.getCwdAlloc` | `std.process.currentPathAlloc` |
| `std.Thread.Pool` | Removed (use `std.Io.Group` + `Io.async`) |

## New Standard Library APIs

### Debug Information

```zig
// Capture stack trace
pub fn captureCurrentStackTrace(options: StackUnwindOptions) StackTrace

// Write stack trace
pub fn writeStackTrace(st: *const StackTrace, t: Io.Terminal) !void

// Dump to stderr
pub fn dumpStackTrace(st: *const StackTrace) void
```

### Memory Locking

```zig
// Old
try std.posix.mlock();
try std.posix.mlock2(slice, std.posix.MLOCK_ONFAULT);
try std.posix.mlockall(slice, std.posix.MCL_CURRENT | std.posix.MCL_FUTURE);

// New
try std.process.lockMemory(slice, .{});
try std.process.lockMemory(slice, .{ .on_fault = true });
try std.process.lockMemoryAll(.{ .current = true, .future = true });
```

### Cryptography Additions

- `std.crypto.aead.aes_siv` — AES-SIV (nonce-reuse resistant)
- `std.crypto.aead.aes_gcm_siv` — AES-GCM-SIV (nonce-reuse resistant, good for embedded)
- `std.crypto.aead.ascon` — Ascon-AEAD, Ascon-Hash, Ascon-CHash (NIST SP 800-232)

### Compression

- `std.compress.zstd` — Zstandard support added alongside gzip/zlib/deflate

### Windows

- Networking via direct AFD access (no ws2_32.dll)
- Inter-process progress reporting
- All stdlib functionality now based on NtDll syscalls

## Format Specifiers

| Old | New |
|-----|-----|
| `{D}` format specifier | `{f}` with `std.Io.Duration{ .nanoseconds = ns }` |

The `{D}` format specifier was removed; format `std.Io.Duration` through its
format method (`{f}`).

## Allocator Changes

| Old | New |
|-----|-----|
| `std.heap.GeneralPurposeAllocator` | `std.heap.DebugAllocator` |
| `GeneralPurposeAllocatorConfig` | `DebugAllocatorConfig` |

`std.heap.GeneralPurposeAllocator` does **not** exist at all in 0.16.0 — it was fully removed (not kept as a deprecated alias) and replaced by `std.heap.DebugAllocator`.

## Thread Changes

`std.Thread.Pool` removed entirely. Use:

```zig
// Old
thread_pool.spawnWg(wg, func, .{args});

// New
var future = io.async(func, .{args});
defer future.await(io).deinit();
```

## Environment Variables & Args

No longer global. Access through `std.process.Init`:

```zig
pub fn main(init: std.process.Init) !void {
    const env = init.environ_map;
    const args = try init.minimal.args.toSlice(init.arena.allocator());
}
```
