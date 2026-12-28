# Zig 0.14.0 — Standard Library Cheat Sheet

Verified against `<zvm-root>/0.14.0/lib/std`.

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

- `std.heap.DebugAllocator` (new name; `GeneralPurposeAllocator` remains a
  deprecated alias) and `std.heap.SmpAllocator`.
- `std.zon.parse` / `std.zon.stringify`; `std.crypto.tls`.
- `std.fs.cwd()`, `std.io.getStdOut()`, `std.time.sleep(ns)` remain global.
- Managed containers still work: `ArrayList(T).init(alloc)`,
  `StringHashMap(V).init(alloc)` (the unmanaged style is being emphasized).
- `std.Thread.Pool` and `std.Thread.spawn` available.
