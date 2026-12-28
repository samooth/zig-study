# Allocator Reference

Memory allocators and patterns in Zig 0.16.0 and 0.17.0.

## Allocator Overview

| API | Use case | Notes |
|-----|----------|-------|
| `DebugAllocator(config)` | Debug/testing general purpose | `var a: std.heap.DebugAllocator(.{}) = .init;`; returns `std.heap.Check` from `deinit`; exists in 0.16 and 0.17 (deprecated in 0.17) |
| `SafeAllocator` (0.17) | New safe/leak-checking allocator | `var a = std.heap.SafeAllocator.init(backing, .{});`; `deinit()` returns `usize` leak count |
| `ArenaAllocator` | Batch allocations freed together | `init(child)`, `allocator()`, `deinit()` |
| `FixedBufferAllocator` | Allocations from a fixed `[]u8` | `init(buffer)`, `allocator()`, `reset()`; no heap fallback |
| `std.heap.smp_allocator` | High-throughput multi-threaded allocator | A global `Allocator` value; designed for ReleaseFast and multithreaded programs |
| `std.heap.page_allocator` | Page-granular OS allocations | Low-level; value of type `Allocator` |
| `BufferFirstAllocator` (0.17) | Buffer first, then fallback | `init(buffer, fallback)`, `allocator()` |
| `stackFallback(size, fallback)` (0.16) | Stack buffer first, then fallback | Returns `StackFallbackAllocator(size)`; call `.get()` for an `Allocator`. Removed in 0.17 |
| `MemoryPool(T)` | Single-type allocation pool | Unmanaged: `.empty`, `create(gpa)`, `destroy(ptr)`, `deinit(gpa)` |

`std.heap.PageAllocator` is a namespace/type; the common ready-to-use value is
`std.heap.page_allocator`. Likewise `std.heap.SmpAllocator` is the
implementation namespace while `std.heap.smp_allocator` is the singleton
allocator value.

## Juicy Main Allocators

```zig
pub fn main(init: std.process.Init) !void {
    // Thread-safe general-purpose allocator chosen by startup.
    const gpa = init.gpa;
    const io = init.io;

    // Process-lifetime arena (do not deinit; startup handles it).
    const arena = init.arena;
    const arena_alloc = arena.allocator();

    // Environment and args are already initialized.
    const env = init.environ_map;
    const args = try init.minimal.args.toSlice(arena_alloc);
    _ = gpa;
    _ = io;
    _ = env;
    _ = args;
}
```

## Debug Allocator (0.16 and 0.17)

`DebugAllocator` is a comptime function taking a `Config` and returning a type.
The type has a const default `init`. `deinit()` returns `.ok` or `.leak` in
0.16 and 0.17 (deprecated in 0.17).

```zig
fn debugAllocatorExample() !void {
    var da: std.heap.DebugAllocator(.{}) = .init;
    defer _ = da.deinit();

    var da_configured: std.heap.DebugAllocator(.{
        .never_unmap = true,
        .retain_metadata = true,
    }) = .init;
    defer _ = da_configured.deinit();

    const allocator = da.allocator();
    const bytes = try allocator.alloc(u8, 16);
    allocator.free(bytes);
}
```

## Safe Allocator (0.17 only)

`SafeAllocator` is a runtime-initialized allocator backed by another allocator.
`deinit()` returns the number of leaked allocations (`usize`).

```zig
// 0.17 only — std.heap.SafeAllocator does not exist in 0.16.
fn safeAllocatorExample(backing: std.mem.Allocator) !void {
    var safe = std.heap.SafeAllocator.init(backing, .{
        .stack_trace_frames = 8,
        .check_write_after_free = true,
        .canary = 0xaa,
    });
    defer _ = safe.deinit();

    const allocator = safe.allocator();
    const bytes = try allocator.alloc(u8, 16);
    allocator.free(bytes);
}
```

`SafeAllocator.Options` fields include `stack_trace_frames`,
`check_write_after_free`, `canary`, `bucket_size_log2`, and `block_size_log2`.

## Common Patterns

### Arena for Temporary Work

```zig
fn processFile(gpa: std.mem.Allocator, path: []const u8) !void {
    var arena = std.heap.ArenaAllocator.init(gpa);
    defer arena.deinit();
    const alloc = arena.allocator();

    const data = try alloc.dupe(u8, path);
    _ = data;
    // All allocations are released at once by arena.deinit().
}
```

### Fixed Buffer Allocator

`FixedBufferAllocator` has no `deinit`; call `reset()` to reuse its storage.

```zig
fn fixedBufferExample() !void {
    var buf: [1024]u8 = undefined;
    var fba = std.heap.FixedBufferAllocator.init(&buf);
    const alloc = fba.allocator();
    const s = try alloc.dupe(u8, "hello");
    _ = s;
    fba.reset();
}
```

### Stack Fallback (0.16) and Buffer First (0.17)

```zig 0.16
// 0.16 only: returns StackFallbackAllocator(size); call .get().
fn stackFallback16(gpa: std.mem.Allocator) !void {
    var sfa = std.heap.stackFallback(1024, gpa);
    const alloc = sfa.get();
    const s = try alloc.dupe(u8, "hello");
    _ = s;
}
```

```zig 0.17
// 0.17 only: BufferFirstAllocator.init(buffer, fallback); call .allocator().
fn bufferFirst17(gpa: std.mem.Allocator) !void {
    var buf: [1024]u8 = undefined;
    var bfa = std.heap.BufferFirstAllocator.init(&buf, gpa);
    const alloc = bfa.allocator();
    const s = try alloc.dupe(u8, "hello");
    _ = s;
}
```

### Memory Pool

```zig
const Item = struct { value: u32 };

fn poolExample(gpa: std.mem.Allocator) !void {
    var pool: std.heap.MemoryPool(Item) = .empty;
    defer pool.deinit(gpa);

    const item = try pool.create(gpa);
    item.value = 42;
    pool.destroy(item);
}
```

### ArrayList and Managed Map

`ArrayList` is unmanaged: `.empty` initialization, allocator passed to mutating
methods. Managed hash maps use `.init(allocator)` and do not take an allocator
per operation.

```zig
fn collections(gpa: std.mem.Allocator) !void {
    var list: std.ArrayList(u32) = .empty;
    defer list.deinit(gpa);
    try list.append(gpa, 42);
    try list.appendSlice(gpa, &.{ 1, 2, 3 });
    const owned = try list.toOwnedSlice(gpa);
    defer gpa.free(owned);

    var map = std.StringHashMap(u32).init(gpa);
    defer map.deinit();
    try map.put("key", 42);
    if (map.get("key")) |val| _ = val;
}
```

## Error Handling

```zig
fn allocationError(alloc: std.mem.Allocator) ![]u8 {
    const buf = try alloc.alloc(u8, 1024);
    defer alloc.free(buf);
    return alloc.dupe(u8, buf);
}
```

Allocation failure is `error.OutOfMemory`; use `try`, or `catch |err| switch
(err) { error.OutOfMemory => ... }` when a fallback is appropriate.

## Thread Safety

- `init.gpa` from `std.process.Init` is thread-safe for temporary allocations.
- `ArenaAllocator` is not thread-safe; do not share it across threads without
  synchronization.
- `FixedBufferAllocator` is not thread-safe.
- `std.heap.smp_allocator` is a thread-safe singleton optimized for
  multithreaded ReleaseFast programs; it is not a replacement for a debug
  leak-checking allocator.
- `SafeAllocator` documentation requires the backing allocator to be
  thread-safe if the `SafeAllocator` itself is used across threads.

## Ownership Rules

1. Functions that allocate take an explicit `Allocator` parameter or return
   memory whose ownership is documented in the name (`toOwnedSlice`,
   `allocRemaining`, `dupe`).
2. The caller owns returned owned memory and must `free` it with the same
   allocator (or let an arena free it).
3. Use `defer` or `errdefer` for cleanup, not both for the same resource.
4. Arena allocators simplify batch ownership: one `deinit` frees everything.

## Performance Note

`DebugAllocator` and `SafeAllocator` add stack traces, canaries, and
leak-tracking overhead. They are debugging tools; benchmark before choosing an
allocator for allocation-heavy hot paths:

```bash
time ./your-tool <real-input>
```
