# Idioms & Patterns

Common Zig patterns for 0.16.0 and 0.17.0. Every snippet targets both versions
unless marked otherwise.

## Error Handling and Cleanup

### `errdefer` for Returned Resources

Use `errdefer` to release only when a later step fails; if the function
succeeds, ownership transfers to the caller. Do not pair `defer` and `errdefer`
on the same resource — `defer` already runs on every exit path, including
errors, so the cleanup would happen twice.

```zig
const Resource = struct {
    data: []u8,
    handle: u32,
    fn deinit(self: *Resource, gpa: std.mem.Allocator) void {
        gpa.free(self.data);
        _ = self;
    }
};

fn createResource(gpa: std.mem.Allocator) !Resource {
    var r = Resource{
        .data = try gpa.alloc(u8, 100),
        .handle = 0,
    };
    errdefer gpa.free(r.data); // only if the next step fails
    r.handle = try openHandle();
    return r; // caller owns r and must call deinit
}

fn openHandle() !u32 {
    return 7;
}

// Caller:
fn useResource(gpa: std.mem.Allocator) !void {
    var r = try createResource(gpa);
    defer r.deinit(gpa); // cleanup on success and error
    // ... use r ...
}
```

For a resource that is only local to the function, use a single `defer`; do not
add `errdefer`.

### Error Propagation and Traces

`try` propagates the error with its return trace; `catch |err| switch (err)`
handles specific cases. Logging with `std.log.err` and returning `err` keeps
the original error value.

```zig
fn readMaybe(io: std.Io) !u8 {
    var buf: [1]u8 = undefined;
    _ = &buf;
    const file = std.Io.Dir.cwd().openFile(io, "maybe.txt", .{}) catch |err| {
        std.log.debug("open failed: {}", .{err});
        return err;
    };
    defer file.close(io);
    var reader = file.reader(io, &buf);
    return reader.interface.takeByte() catch |err| return err;
}
```

## Comptime Patterns

### Comptime Table

```zig
const Table = comptime blk: {
    var t: [256]u8 = undefined;
    for (&t, 0..) |*byte, i| {
        byte.* = @intCast((i * 7 + 3) % 256);
    }
    break :blk t;
};
```

### Compile-Time String Map

`std.StaticStringMap(T).initComptime` builds a perfect-hash-like lookup at
compile time and returns `?T` from `get`.

```zig
const Opcode = enum { add, sub, mul };

const opcodes = std.StaticStringMap(Opcode).initComptime(.{
    .{ "ADD", .add },
    .{ "SUB", .sub },
    .{ "MUL", .mul },
});

fn lookupOpcode(name: []const u8) ?Opcode {
    return opcodes.get(name);
}
```

### Generic Functions and Structs

```zig
fn max(comptime T: type, a: T, b: T) T {
    return if (a > b) a else b;
}

fn Queue(comptime T: type) type {
    return struct {
        items: []T,
        gpa: std.mem.Allocator,

        const Self = @This();

        fn init(gpa: std.mem.Allocator) Self {
            return .{ .items = &.{}, .gpa = gpa };
        }

        fn deinit(self: *Self) void {
            self.items = &.{};
        }
    };
}
```

## Collections

### ArrayList (unmanaged)

`ArrayList(T)` is unmanaged in 0.16/0.17: initialize with `.empty` and pass the
allocator to mutating methods and `deinit`.

```zig
const Item = struct { name: []const u8, value: u32 };

fn collect(gpa: std.mem.Allocator, names: []const []const u8) ![]Item {
    var list: std.ArrayList(Item) = .empty;
    errdefer list.deinit(gpa);

    for (names, 0..) |name, i| {
        try list.append(gpa, .{ .name = name, .value = @intCast(i) });
    }
    return try list.toOwnedSlice(gpa);
}
```

### HashMaps

Managed maps (`StringHashMap`, `AutoHashMap`) store the allocator; use
`.init(gpa)`, `put(key, value)`, and `deinit()`. Unmanaged maps use `.empty`
and take `gpa` on every operation.

```zig
fn countWords(gpa: std.mem.Allocator, words: []const []const u8) !std.StringHashMap(usize) {
    var map = std.StringHashMap(usize).init(gpa);
    errdefer map.deinit();

    for (words) |word| {
        const gop = try map.getOrPut(word);
        if (!gop.found_existing) gop.value_ptr.* = 0;
        gop.value_ptr.* += 1;
    }
    return map;
}

fn unmanagedExample(gpa: std.mem.Allocator) !void {
    var map: std.StringHashMapUnmanaged(usize) = .empty;
    defer map.deinit(gpa);
    try map.put(gpa, "key", 1);
    if (map.getPtr("key")) |ptr| ptr.* += 1;
}
```

Note: managed `map.getOrPut(key)` takes only the key; unmanaged
`map.getOrPut(gpa, key)` takes the allocator.

## JSON Pattern

`parseFromSlice` allocates the parsed result; `parsed.deinit()` frees it.
`Stringify.valueAlloc` returns an owned string.

```zig
const Config = struct {
    name: []const u8,
    version: u32,
    enabled: bool,
};

fn roundTrip(gpa: std.mem.Allocator, json_bytes: []const u8) !void {
    const parsed = try std.json.parseFromSlice(Config, gpa, json_bytes, .{});
    defer parsed.deinit();
    const config = parsed.value;

    const out = try std.json.Stringify.valueAlloc(gpa, config, .{});
    defer gpa.free(out);
}
```

## File I/O Pattern

`Io.File` creates `Reader`/`Writer` values with caller-provided non-empty
buffers; `reader.interface` / `writer.interface` are `Io.Reader` / `Io.Writer`
values whose methods do not take `io`. `file.reader` and `file.writer` return
`File.Reader`/`File.Writer` wrappers.

```zig
fn readFile(io: std.Io, path: []const u8, gpa: std.mem.Allocator) ![]u8 {
    const file = try std.Io.Dir.cwd().openFile(io, path, .{});
    defer file.close(io);

    var buf: [4096]u8 = undefined;
    var reader = file.reader(io, &buf);
    return try reader.interface.allocRemaining(gpa, .limited(1_000_000));
}

fn writeFile(io: std.Io, path: []const u8, bytes: []const u8) !void {
    const file = try std.Io.Dir.cwd().createFile(io, path, .{});
    defer file.close(io);

    var buf: [4096]u8 = undefined;
    var writer = file.writer(io, &buf);
    try writer.interface.writeAll(bytes);
    try writer.interface.flush();
}
```

For small whole-file operations, `std.Io.Dir.cwd().readFileAlloc(io, path,
gpa, .limited(max))` and `writeFile(io, .{ .sub_path = path, .data = bytes })`
also exist.

## Testing Pattern

`std.testing.io` provides an `Io` backed by `Io.Threaded` for tests;
`std.testing.allocator` detects leaks.

```zig
const std = @import("std");

fn add(a: u32, b: u32) u32 {
    return a + b;
}

test "feature X" {
    const io = std.testing.io;
    _ = io;
    const alloc = std.testing.allocator;

    const buf = try alloc.alloc(u8, 10);
    defer alloc.free(buf);

    try std.testing.expectEqual(@as(u32, 3), add(1, 2));
    try std.testing.expectEqual(@as(usize, 10), buf.len);
}

test "error case" {
    const result: anyerror!u32 = error.InvalidInput;
    try std.testing.expectError(error.InvalidInput, result);
}
```

## Switch Pattern

```zig
const Tag = union(enum) {
    a: void,
    b: u32,
    c: []const u8,
};

fn describe(tag: Tag) u32 {
    return switch (tag) {
        .a => 1,
        .b => |b| b,
        .c => |s| @intCast(s.len),
    };
}
```

Exhaustive switches on unions/enums require no `else`; add `else =>
unreachable` only when the compiler cannot prove exhaustiveness.

## Optional Pattern

```zig
fn find(haystack: []const u8, needle: u8) ?usize {
    for (haystack, 0..) |byte, idx| {
        if (byte == needle) return idx;
    }
    return null;
}

fn useFind(data: []const u8) void {
    if (find(data, '\n')) |idx| {
        _ = data[0..idx];
    }
}
```

## Pointer Types

```zig
const value: u32 = 5;
const ptr: *const u32 = &value; // single-item pointer
const slice: []const u8 = "hello"; // ptr + len
const many: [*]const u8 = slice.ptr; // many-item pointer
const c_ptr: [*c]const u8 = many; // C pointer
const opt: ?*const u8 = null; // nullable pointer
```

## Formatting

`Writer.print` does not take `io`; format `std.Io.Duration` with `{f}`, not
`{D}`.

```zig
fn formatExample() !void {
    std.debug.print("value: {}\n", .{42});
    std.debug.print("string: {s}\n", .{"hello"});
    std.debug.print("float: {d:.2}\n", .{3.14});

    var buf: [128]u8 = undefined;
    var writer: std.Io.Writer = .fixed(&buf);
    try writer.print("item: {d}\n", .{7});
    try writer.print("took {f}\n", .{std.Io.Duration.fromMilliseconds(1234)});
    _ = writer.buffered();
}
```

`{f}` invokes the type's `format` method (std.Io.Duration includes one); `{}`
uses default format for integers/strings.

## Thread Pattern

`std.Thread.spawn` still exists in both versions for plain OS threads when you
need a blocking thread rather than `Io` tasks. Its signature is
`spawn(config, function, args_tuple)`.

```zig
fn worker(out: *u32, value: u32) void {
    out.* = value * 2;
}

fn threadExample() !u32 {
    var result: u32 = 0;
    const thread = try std.Thread.spawn(.{}, worker, .{ &result, 21 });
    thread.join(); // returns void; read the result through the pointer
    return result;
}
```

For async I/O on an `Io` value, prefer `std.Io.Group` (`.init`, `group.async`,
`group.concurrent`, `try group.await`) or `Io.async`/`Io.Future`.

## Build.zig Idioms

### Conditional Compilation

```zig
const std = @import("std");

fn configure(b: *std.Build, target: std.Build.ResolvedTarget) void {
    const mod = b.createModule(.{ .root_source_file = b.path("src/main.zig"), .target = target });
    if (target.result.os.tag == .linux) {
        mod.linkSystemLibrary("epoll", .{});
    }
    _ = mod;
}
```

### Feature Options

```zig
const std = @import("std");

fn features(b: *std.Build, mod: *std.Build.Module) void {
    const use_thing = b.option(bool, "use_thing", "Enable thing") orelse false;
    if (use_thing) {
        mod.addCMacro("USE_THING", "1");
    }
}
```
