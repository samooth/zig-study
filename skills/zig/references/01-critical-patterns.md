# Critical Patterns: WRONG → CORRECT

Gotchas for Zig 0.16.0 and 0.17.0. Version-specific claims are marked; the
installed stdlib is the final authority.

## 1. Entry Points

Both forms compile in 0.16 and 0.17. Use the `Init` form when you need the
process `io`, allocator, arena, arguments, or environment.

```zig
// Still accepted in 0.16 and 0.17.
pub fn main() !void {}

// Recommended when I/O or process resources are needed.
pub fn initMain(init: std.process.Init) !void {
    const gpa = init.gpa;
    const io = init.io;
    const arena = init.arena;
    const args = try init.minimal.args.toSlice(arena.allocator());
    _ = gpa;
    _ = io;
    _ = args;
}
```

## 2. Allocator Names (0.16 and 0.17)

`DebugAllocator` is a function returning a type (`DebugAllocator(config)`), not
a struct you can initialize with `{}`. In 0.17 `SafeAllocator` is added as a
separate allocator; `DebugAllocator` still exists as a deprecated declaration.

```zig
// WRONG — removed in 0.16.
fn bad() void {
    var gpa = std.heap.GeneralPurposeAllocator{};
    _ = &gpa;
}

// CORRECT — works in 0.16 and 0.17.
fn good(gpa: std.mem.Allocator) !void {
    var da: std.heap.DebugAllocator(.{}) = .init;
    defer _ = da.deinit(); // returns std.heap.Check (.ok / .leak)
    const allocator = da.allocator();
    const buf = try allocator.alloc(u8, 8);
    allocator.free(buf);
    _ = gpa;
}
```

0.17-only alternative:

```zig 0.17
// SafeAllocator is not present in 0.16.
fn safe17(gpa: std.mem.Allocator) !void {
    var safe = std.heap.SafeAllocator.init(gpa, .{});
    defer _ = safe.deinit(); // returns number of leaked allocations (usize)
    const buf = try safe.allocator().alloc(u8, 8);
    safe.allocator().free(buf);
}
```

## 3. Container Initialization

`ArrayList` is unmanaged and starts with `.empty`. Managed maps
(`StringHashMap`, `AutoHashMap`, `HashMap`) use `.init(allocator)` and do
**not** take an allocator on `put`/`get`/`deinit`.

```zig
// WRONG
fn bad(gpa: std.mem.Allocator) !void {
    var list = std.ArrayList(u8){};
    defer list.deinit(gpa);
    var map = std.StringHashMap(u32).empty; // managed maps have no .empty
    defer map.deinit();
    _ = &list;
    _ = &map;
}

// CORRECT
fn good(gpa: std.mem.Allocator) !void {
    var list: std.ArrayList(u8) = .empty;
    defer list.deinit(gpa);
    try list.append(gpa, 42);

    var map = std.StringHashMap(u32).init(gpa);
    defer map.deinit();
    try map.put("key", 7);
    if (map.get("key")) |value| _ = value;
}
```

## 4. File Operations

```zig
// WRONG — missing io argument.
fn bad(io: std.Io) !void {
    const file = try std.Io.Dir.cwd().openFile("data.txt", .{});
    file.close(io);
}

// CORRECT
fn good(io: std.Io) !void {
    const file = try std.Io.Dir.cwd().openFile(io, "data.txt", .{});
    defer file.close(io);
}
```

## 5. Reader/Writer Creation

`Io.Reader`/`Io.Writer` are interface values. Their methods do not take `io`.

```zig
// WRONG — old stream API.
fn bad() void {
    var fbs = std.io.fixedBufferStream("hello");
    _ = &fbs;
}

// CORRECT
fn good() !void {
    var reader: std.Io.Reader = .fixed("hello");
    var buf: [16]u8 = undefined;
    var writer: std.Io.Writer = .fixed(&buf);
    try writer.writeAll("hi");
    try writer.print(" {d}", .{42});
    _ = try reader.takeByte();
}
```

## 6. File Reader Needs a Non-Empty Buffer

```zig
fn good(io: std.Io, gpa: std.mem.Allocator) !void {
    const file = try std.Io.Dir.cwd().openFile(io, "data.txt", .{});
    defer file.close(io);

    var buffer: [4096]u8 = undefined;
    var reader = file.reader(io, &buffer);
    const data = try reader.interface.allocRemaining(gpa, .limited(1 << 20));
    defer gpa.free(data);
}
```

Passing `&.{}` as the buffer is invalid; the file reader requires storage.

## 7. String Trimming

```zig
// WRONG — old names.
fn bad() void {
    _ = std.mem.trimLeft(u8, " x ", " ");
    _ = std.mem.trimRight(u8, " x ", " ");
}

// CORRECT
fn good() void {
    _ = std.mem.trimStart(u8, " x ", " ");
    _ = std.mem.trimEnd(u8, " x ", " ");
    _ = std.mem.trim(u8, " x ", " ");
}
```

## 8. Current Directory

`currentPath` returns the number of bytes written, not a slice.

```zig
// WRONG — removed.
fn bad() !void {
    var buf: [255]u8 = undefined;
    _ = try std.process.getCwd(&buf);
}

// CORRECT
fn good(io: std.Io) !void {
    var buf: [std.Io.Dir.max_path_bytes]u8 = undefined;
    const len = try std.process.currentPath(io, &buf);
    const cwd = buf[0..len];
    _ = cwd;
}
```

## 9. Command-Line Arguments

```zig
// WRONG — old global API.
fn bad(gpa: std.mem.Allocator) !void {
    const args = try std.process.argsAlloc(gpa);
    _ = args;
}

// CORRECT — via Init.
fn good(init: std.process.Init) !void {
    const args = try init.minimal.args.toSlice(init.arena.allocator());
    _ = args;
}
```

## 10. Random Bytes

`std.crypto.random` does not exist in 0.16/0.17; use the `Io` value.

```zig
// WRONG
fn bad() void {
    var buf: [32]u8 = undefined;
    std.crypto.random.bytes(&buf);
}

// CORRECT
fn good(io: std.Io) void {
    var buf: [32]u8 = undefined;
    io.random(&buf);
}
```

`io.randomSecure(&buf)` is the fallible secure-random variant.

## 11. Sleep / Time

`Io.sleep` takes a `Duration` and a `Clock`; `Timeout.sleep` is a separate
helper for `.none`/`.duration`/`.deadline` timeouts.

```zig
// WRONG — removed.
fn bad() !void {
    std.time.sleep(1_000_000_000);
}

// CORRECT
fn good(io: std.Io) !void {
    try io.sleep(std.Io.Duration.fromSeconds(1), .awake);
    try std.Io.Timeout.sleep(.{
        .duration = .{
            .raw = std.Io.Duration.fromMilliseconds(500),
            .clock = .awake,
        },
    }, io);
}
```

## 12. `@cImport` (0.17)

`@cImport` was accepted (deprecated) in 0.16 and removed in 0.17. Note that
`b.addTranslateC` still exists in 0.17, but `Step.TranslateC` is deprecated in
favour of the external `translate-c` package.

```zig
// 0.16 only; requires a real header, so not compile-checked.
// skip-check
const c = @cImport({
    @cInclude("stdio.h");
});
```

## 13. Enum Integer Conversions

Old builtins still compile in 0.17 (they are deprecated). `@fromBackingInt`
requires the enum's exact backing integer type.

```zig
const E = enum(u8) { a = 1, b = 2 };

fn oldWays(raw: u8) E {
    // Valid in 0.16 and 0.17 (deprecated in 0.17).
    const e: E = @enumFromInt(raw);
    _ = @intFromEnum(e);
    return e;
}
```

```zig 0.17
const E = enum(u8) { a = 1, b = 2 };

fn newWays17(raw: u8) E {
    // 0.17 only; works because E's backing type is u8.
    const e: E = @fromBackingInt(raw);
    _ = @backingInt(e);
    return e;
}
```

## 14. Optimize Mode (0.17)

0.16 uses `.Debug`/`.ReleaseSafe`; 0.17 offers `.debug`/`.safe`/`.fast`/`.small`
and keeps capitalized names as deprecated constants.

```zig
// 0.17 only: std.lang does not exist in 0.16.
fn picks(mode: std.lang.Optimize) bool {
    return switch (mode) {
        .debug => true,
        .safe, .fast, .small => false,
    };
}
```

## 15. `@typeInfo` Tags and Shapes

Union tags are lowercase Zig keywords in **both** versions, accessed with
`@"..."`. The 0.16 shape differs from the 0.17 restructured shape.

```zig
// WRONG — capitalized tag does not exist in either version.
const Sample = struct { x: u8 };
fn bad() usize {
    return @typeInfo(Sample).Struct.fields.len;
}
```

```zig 0.16
// CORRECT — 0.16 shape (fields array).
const Sample = struct { x: u8 };
fn fields16() usize {
    return @typeInfo(Sample).@"struct".fields.len;
}
```

```zig 0.17
// CORRECT — 0.17 shape (parallel flat arrays).
const Sample = struct { x: u8 };
fn fields17() usize {
    return @typeInfo(Sample).@"struct".field_names.len;
}
```

## 16. `std.lang` vs `std.builtin` (0.17)

```zig
// Compiles in 0.16 and 0.17; std.builtin is a deprecated alias in 0.17.
const old = std.builtin.OptimizeMode.ReleaseSafe;
```

```zig 0.17
// Preferred in 0.17:
const new = std.lang.Optimize.safe;
```

## 17. build.zig.zon

`.name = .project` and `.fingerprint` have been required since 0.14, so they
are **not** new in 0.16. The fingerprint must be a valid content hash generated
by Zig tooling; the value below is illustrative.

```zig
// .zon fragment — not a standalone Zig test file.
// skip-check
.{
    .name = .my_project,
    .version = "0.1.0",
    .fingerprint = 0x123456789abcdef0,
    .dependencies = .{},
    .paths = .{""},
}
```

## 18. Build Executable

```zig
// WRONG — addExecutable no longer takes root_source_file directly.
fn bad(b: *std.Build) void {
    const exe = b.addExecutable(.{
        .name = "myapp",
        .root_source_file = b.path("src/main.zig"),
    });
    _ = exe;
}

// CORRECT
fn good(b: *std.Build) void {
    const exe = b.addExecutable(.{
        .name = "myapp",
        .root_module = b.createModule(.{
            .root_source_file = b.path("src/main.zig"),
        }),
    });
    b.installArtifact(exe);
}
```

## 19. Thread.Pool → Io.Group

`std.Thread.Pool` is removed in 0.16/0.17. Use `std.Io.Group` (initialized
with `.init`) and its `async`/`concurrent` methods; `Group.await` waits for
all members.

```zig
// WRONG
fn bad() !void {
    var pool: std.Thread.Pool = undefined;
    try pool.init(.{ .n_jobs = 4 });
}

// CORRECT
fn work() void {}
fn good(io: std.Io) !void {
    var group: std.Io.Group = .init;
    group.async(io, work, .{});
    try group.await(io);
}
```

## 20. Memory Locking

`lockMemory` requires an aligned slice (`std.heap.page_size_min` alignment).

```zig
fn good() !void {
    var buffer: [std.heap.page_size_min]u8 align(std.heap.page_size_min) = undefined;
    try std.process.lockMemory(&buffer, .{});
    try std.process.lockMemoryAll(.{ .current = true, .future = true });
}
```

## 21. `readFileAlloc`

```zig
// WRONG — old std.fs-style signature without io and limit enum.
fn bad(io: std.Io, gpa: std.mem.Allocator) !void {
    const data = try std.fs.cwd().readFileAlloc(io, "a.txt", gpa, 1024);
    _ = data;
}

// CORRECT — limit is an Io.Limit.
fn good(io: std.Io, gpa: std.mem.Allocator) !void {
    const data = try std.Io.Dir.cwd().readFileAlloc(io, "a.txt", gpa, .limited(1024));
    defer gpa.free(data);
}
```

## 22. `@Type` Is Gone Since 0.16

```zig
// WRONG — @Type was removed in 0.16.
fn bad() type {
    return @Type(.{ .int = .{ .signedness = .unsigned, .bits = 8 } });
}

// CORRECT — derive types with builtins such as @typeInfo/@Tuple/@Vector.
fn good() type {
    return @Tuple(&.{ u8, bool });
}
```
