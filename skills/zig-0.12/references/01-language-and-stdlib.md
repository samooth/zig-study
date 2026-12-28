# Zig 0.12.0 — Language and Standard Library

Version-pinned companion for `skills/zig-0.12/SKILL.md`. For API signatures,
grep the installed source at `<zvm-root>/0.12.0/lib/std` or use
`zig-0.12.0-resource-map/` in this repository.

## Release focus

`std.posix` rename, `b.path()`, new HTTP, lazy dependencies, LLVM 17.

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

- `std.builtin` enums `AtomicOrder`, `ContainerLayout`, `Endian`, `FloatMode`,
  `GlobalLinkage` and `LinkMode` use snake_case fields from 0.12 onward.
- `std_options` is now an instance of `std.Options` (defined via `pub const
  std_options: std.Options = .{ ... };`) instead of a struct type.
- `@fieldParentPtr` takes the field name/type signature of 0.12.
- `@abs` added; `@errorCast` added; alignment on function types disallowed.
- Aggregate destructuring and result-location semantics were reworked; see the
  0.12 release notes before porting comptime-heavy code.

- `std.os` renamed to `std.posix` (the old module is gone).
- `std.http` was reworked; `std.http.Headers` was removed.
- Ryu floating-point formatting replaces the old float printer.
- Global I/O still: `std.io.getStdOut()`, `std.fs.cwd()`, `std.time.sleep(ns)`.
- Managed containers: `std.ArrayList(T).init(allocator)`,
  `std.StringHashMap(V).init(allocator)`.
- `std.json.parseFromSlice`, `std.json.Value` as in 0.11; `std.json.stringify`.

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
<zvm-root>/0.12.0/zig test src/main.zig
<zvm-root>/0.12.0/zig build-exe src/main.zig
```
