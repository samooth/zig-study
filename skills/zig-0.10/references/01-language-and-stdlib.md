# Zig 0.10.1 — Language and Standard Library

Version-pinned companion for `skills/zig-0.10/SKILL.md`. For API signatures,
grep the installed source at `<zvm-root>/0.10.1/lib/std` or use
`zig-0.10.1-resource-map/` in this repository.

## Release focus

Zig is self-hosted; no package manager yet; LLVM 15 / Clang 15.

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

- `@Type` is available for constructing types at comptime (removed only in 0.16).
- Anonymous struct literals and tuples behave as in 0.10.x; labeled switch and
  decl literals do not exist yet.
- Error unions: `try`, `catch`, `errdefer`; optionals use `orelse` / `if (x) |v|`.
- `std.builtin` enum fields still use the historical CamelCase names (lowercased
  in 0.12).

- Global I/O: `std.io.getStdOut()`, `std.fs.cwd()`, `std.time.sleep(ns)`.
- Managed containers: `std.ArrayList(T).init(allocator)`,
  `std.StringHashMap(V).init(allocator)`; methods take no allocator.
- Allocators: `std.heap.GeneralPurposeAllocator(.{}){}`,
  `std.heap.ArenaAllocator.init(allocator)`, `std.heap.page_allocator`.
- `std.json` uses the tokenizer/ValueTree API of this era.
- `std.Thread.spawn(.{}, func, .{args})` returns a `Thread`; call `.join()`.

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
<zvm-root>/0.10.1/zig test src/main.zig
<zvm-root>/0.10.1/zig build-exe src/main.zig
```
