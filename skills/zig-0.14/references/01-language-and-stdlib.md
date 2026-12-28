# Zig 0.14.0 — Language and Standard Library

Version-pinned companion for `skills/zig-0.14/SKILL.md`. For API signatures,
grep the installed source at `<zvm-root>/0.14.0/lib/std` or use
`zig-0.14.0-resource-map/` in this repository.

## Release focus

Modules in `std.Build`, `DebugAllocator`, decl literals, labeled switch, ZON.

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

- Decl literals (`.foo` for enums, `.init` for structs/decls), labeled switch,
  `@branchHint` (replaces `@setCold`), `@FieldType`; `@export` takes a pointer;
  anonymous struct types are removed and tuples are unified.
- `@ptrCast` may change slice length; packed struct equality and atomics added.
- `std.builtin.Type` fields renamed; `Pointer.Size` fields renamed; sentinel
  types must be scalar.
- `std.debug` stack/symbol APIs adjusted for the new panic interface.

- `std.heap.DebugAllocator` is the new name/config (`GeneralPurposeAllocator`
  remains as a deprecated alias/config alias).
- `std.heap.SmpAllocator` added.
- `Allocator.remap` API changes; "unmanaged"-style containers are emphasized
  (managed variants stay for now; `std.ArrayList(T).init(alloc)` still works).
- `std.zon` parsing/serialization added; `std.crypto.tls` added.
- Runtime page size support; new panic interface; binary search helpers.
- Global I/O still: `std.io.getStdOut()`, `std.fs.cwd()`, `std.time.sleep(ns)`.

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
<zvm-root>/0.14.0/zig test src/main.zig
<zvm-root>/0.14.0/zig build-exe src/main.zig
```
