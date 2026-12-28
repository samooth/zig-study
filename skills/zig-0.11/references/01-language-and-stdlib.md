# Zig 0.11.0 — Language and Standard Library

Version-pinned companion for `skills/zig-0.11/SKILL.md`. For API signatures,
grep the installed source at `<zvm-root>/0.11.0/lib/std` or use
`zig-0.11.0-resource-map/` in this repository.

## Release focus

Package manager (`build.zig.zon`), new `std.Build` API, LLVM 16.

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

- `@memcpy`/`@memset` gain explicit destination/source arguments; `@min`/`@max`
  for integers; `@splat`; multi-object `for` loops; tuple types via
  `struct { ... }` declaration syntax.
- Casting builtins split/renamed: `@constCast`, `@volatileCast`, `@ptrCast`,
  `@alignCast`, etc. (see the 0.11 release notes).
- `@typeInfo` no longer returns private declarations.
- `@intFromBool` returns `u1`.

- Global I/O unchanged from 0.10.
- Managed containers: `std.ArrayList(T).init(allocator)`,
  `std.StringHashMap(V).init(allocator)`.
- New `std.Thread.Pool` (managed thread pool) and `std.Thread.WaitGroup`.
- JSON: `std.json.parseFromSlice(T, allocator, slice, .{})` returns
  `std.json.Parsed(T)` with `.deinit()`; `std.json.Value` is the dynamic type.
- `std.json.stringify` for serialization.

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
<zvm-root>/0.11.0/zig test src/main.zig
<zvm-root>/0.11.0/zig build-exe src/main.zig
```
