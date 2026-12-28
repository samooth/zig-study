# Zig 0.12.0 — Standard Library Cheat Sheet

Verified against `<zvm-root>/0.12.0/lib/std`.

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

## Notable APIs

- `std.posix` (replaces `std.os`).
- New `std.http.Client` / `std.http.Server`; `std.http.Headers` no longer exists.
- `std.json.parseFromSlice(T, allocator, slice, .{})` / `std.json.stringify`.
- `std.fs.cwd()`, `std.io.getStdOut()`, `std.time.sleep(ns)` remain global.
- `std.Thread.spawn(.{}, func, .{args})`; `std.Thread.Pool` exists.
- `std.builtin` enums use snake_case fields from this release.
