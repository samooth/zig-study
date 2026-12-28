# Zig 0.13.0 — Standard Library Cheat Sheet

Verified against `<zvm-root>/0.13.0/lib/std`.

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

- `std.process.Child` (renamed from `std.ChildProcess`).
- `std.StaticStringMap` (renamed from `ComptimeStringMap`).
- `std.zip` archive support; `std.json` and `std.http` as in 0.12.
- `std.fs.cwd()`, `std.io.getStdOut()`, `std.time.sleep(ns)` remain global.
- `std.Thread.Pool` and `std.Thread.spawn` available.
