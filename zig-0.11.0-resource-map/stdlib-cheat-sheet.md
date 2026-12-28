# Zig 0.11.0 — Standard Library Cheat Sheet

Verified against `<zvm-root>/0.11.0/lib/std`.

## Entry point, allocators and containers

```zig
const std = @import("std");

pub fn main() !void {
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const allocator = gpa.allocator();

    var list = std.ArrayList(u32).init(allocator);
    defer list.deinit();
    try list.append(42);

    var map = std.StringHashMap(u32).init(allocator);
    defer map.deinit();
    try map.put("key", 99);
    std.debug.print("{d} {d}\n", .{ list.items.len, map.count() });
}
```

## Global I/O

- `std.io.getStdOut().writer()` (buffered with `std.io.bufferedWriter`)
- `std.fs.cwd().openFile("data.txt", .{})`, `file.readToEndAlloc(alloc, max)`
- `std.time.sleep(nanoseconds)`
- `std.crypto.random.bytes(&buf)`

## JSON

```zig
const std = @import("std");

const Point = struct { x: i32, y: i32 };

pub fn parse(allocator: std.mem.Allocator, text: []const u8) !Point {
    const parsed = try std.json.parseFromSlice(Point, allocator, text, .{});
    defer parsed.deinit();
    return parsed.value;
}
```

## Threads

- `std.Thread.spawn(.{}, func, .{args})` returns a `std.Thread`; call `.join()`.
- 0.11.0 introduces `std.Thread.Pool` and `std.Thread.WaitGroup`.
