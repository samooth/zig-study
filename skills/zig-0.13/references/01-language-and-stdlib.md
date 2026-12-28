# Zig 0.13.0 — Language and Standard Library

Version-pinned companion for `skills/zig-0.13/SKILL.md`. For API signatures,
grep the installed source at `<zvm-root>/0.13.0/lib/std` or use
`zig-0.13.0-resource-map/` in this repository.

## Release focus

`std.process.Child`, `StaticStringMap`, `std.zip`, `.zig-cache`, LLVM 18.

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

## File I/O

```zig
const std = @import("std");

fn readFile(allocator: std.mem.Allocator, path: []const u8) ![]u8 {
    const file = try std.fs.cwd().openFile(path, .{});
    defer file.close();
    return file.readToEndAlloc(allocator, 1024 * 1024);
}
```

## Version-specific notes

- `std.ChildProcess` renamed to `std.process.Child` (`std.ChildProcess` is gone).
- `ComptimeStringMap` renamed to `std.StaticStringMap`.
- `std.builtin` tags were already lowercase in 0.12; keep using lowercase tags.
- `std.hash.crc` API simplified; `PriorityQueue` stores capacity instead of
  length; `std.posix.iovec` fields are `.base` and `.len`.
- `zig-cache` directory renamed to `.zig-cache` (build cache default).

- New `std.zip` module (ZIP archive support); `build.zig.zon` supports zip
  archives as package sources.
- BatBadBut mitigation in `std.process` on Windows.
- Reworked CLI progress output (`std.Progress`).
- Global I/O still: `std.io.getStdOut()`, `std.fs.cwd()`, `std.time.sleep(ns)`.
- Managed containers: `std.ArrayList(T).init(allocator)`,
  `std.StringHashMap(V).init(allocator)`.

## Error handling

```zig
fn fallible(ok: bool) !u32 {
    if (!ok) return error.Failed;
    return 1;
}

fn caller(ok: bool) u32 {
    return fallible(ok) catch |err| switch (err) {
        error.Failed => 0,
    };
}
```

## Compile-check commands

```bash
<zvm-root>/0.13.0/zig test src/main.zig
<zvm-root>/0.13.0/zig build-exe src/main.zig
```
