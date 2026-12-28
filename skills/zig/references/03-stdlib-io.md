# std.Io Reference

`std.Io` is the central I/O abstraction in Zig 0.16.0 and 0.17.0. Operations
receive an `io: std.Io` value; `Reader`/`Writer` methods generally do **not**
take `io` because the interface already carries the context it needs.

## Architecture

```zig
pub const Io = struct {
    userdata: ?*anyopaque,
    vtable: *const VTable,
    // ...
};
```

All operations dispatch through `io.vtable.xxx(io.userdata, ...)`.

## Key Types

| Type | Purpose |
|------|---------|
| `Io` | Central I/O interface value |
| `Io.File` | File handle |
| `Io.Dir` | Directory handle |
| `Io.Reader` / `Io.Writer` | Generic byte reader/writer interfaces |
| `Io.Terminal` | Terminal/ANSI handling |
| `Io.net` | Networking (`IpAddress`, `HostName`, `Stream`, `Server`) |
| `Io.Timestamp` | Point in time (replaces `std.time.Instant`) |
| `Io.Duration` | Signed duration in nanoseconds |
| `Io.Timeout` | Union: `.none`, `.duration`, `.deadline` |
| `Io.Clock` | Clock selector (`real`, `awake`, `boot`, ...) |
| `Io.Limit` | Size limit enum (`.nothing`, `.unlimited`, `.limited(n)`) |
| `Io.Future(T)` | Typed async task handle |
| `Io.Group` | Task group awaited/cancelled as a whole |
| `Io.Select(U)` | Select over tagged-union results |
| `Io.Mutex`, `Io.Condition`, `Io.RwLock`, `Io.Semaphore` | Synchronization |

## File Operations

`Io.File` exposes streaming and positional methods directly; it does **not**
have `read(io, buf)`, `writeAll(io, bytes)`, `seekTo`, or `memoryMap`.

```zig
fn fileOps(io: std.Io, gpa: std.mem.Allocator) !void {
    const dir = std.Io.Dir.cwd();

    // Open (defaults to read-only)
    const file = try dir.openFile(io, "data.txt", .{});
    defer file.close(io);

    // Create/truncate
    const out = try dir.createFile(io, "out.txt", .{});
    defer out.close(io);

    // Streaming write and positional read
    try out.writeStreamingAll(io, "hello");
    var buf: [16]u8 = undefined;
    const n = try file.readPositionalAll(io, &buf, 0);
    _ = n;

    // Read-only streaming helper: buffered slices
    var sbuf: [16]u8 = undefined;
    _ = try file.readStreaming(io, &.{&sbuf});

    // Metadata and length
    const stat = try file.stat(io);
    _ = stat;
    try out.setLength(io, 0);
    try out.sync(io);

    // Advisory lock
    try file.lock(io, .shared);
    defer file.unlock(io);

    // Memory map (must be destroyed explicitly; destroy takes *MemoryMap)
    var mm = try file.createMemoryMap(io, .{ .len = 4096 });
    defer mm.destroy(io);
    _ = mm.memory;

    // Preferred whole-file helper; limit is Io.Limit
    const data = try dir.readFileAlloc(io, "data.txt", gpa, .limited(1 << 20));
    defer gpa.free(data);
}
```

`file.reader(io, &buf)` / `file.writer(io, &buf)` require a **non-empty** buffer.
The returned `File.Reader` / `File.Writer` expose `.interface` of type
`Io.Reader` / `Io.Writer`; use `writer.interface.flush()` and `writer.end()` as
needed.

## Reader / Writer

Methods take `*Reader` / `*Writer` and **no `io`**. `Io.Reader` is a
non-owning consuming reader; `Io.Writer` buffers output until flushed.

```zig
fn interfaces(gpa: std.mem.Allocator) !void {
    // Fixed-input reader
    var reader: std.Io.Reader = .fixed("hello world");
    _ = try reader.takeByte(); // 'h'
    var small: [4]u8 = undefined;
    try reader.readSliceAll(&small);

    // Fixed-output writer
    var out_buf: [64]u8 = undefined;
    var writer: std.Io.Writer = .fixed(&out_buf);
    try writer.writeAll("value=");
    try writer.print("{d}", .{42});
    try writer.writeByte('\n');
    try writer.flush();
    const written: []u8 = writer.buffered(); // "value=42\n"
    _ = written;

    // Heap-allocating read with an explicit limit
    var reader2: std.Io.Reader = .fixed("abcdef");
    const owned = try reader2.allocRemaining(gpa, .limited(1024));
    defer gpa.free(owned);

    // Whole buffer
    var all_buf: [8]u8 = undefined;
    try reader2.readSliceAll(&all_buf);
}
```

Reader methods include `limited(limit, buffer)`, `fixed`, `takeByte`, `take`,
`discardAll`, `readSliceAll`, `readAlloc`, `allocRemaining(gpa, limit)`,
`takeLeb128(T)`, `takeEnum(Enum, endian)`, and delimiter routines. Writer
methods include `fixed`, `writeAll`, `write`, `print`, `writeByte`,
`writeUleb128`, `writeSleb128`, `flush`, and `buffered`.

## Directory Operations

```zig
fn dirOps(io: std.Io, gpa: std.mem.Allocator) !void {
    const dir = std.Io.Dir.cwd();

    const sub = try dir.openDir(io, "subdir", .{});
    defer sub.close(io);

    try dir.createDir(io, "new_dir", .default_dir);
    try dir.deleteFile(io, "file.txt");
    try dir.deleteDir(io, "empty_dir");

    const stat = try dir.statFile(io, "file.txt", .{});
    _ = stat;

    // Rename: method receiver is the source dir; io is last
    try dir.rename("old.txt", dir, "new.txt", io);

    try dir.symLink(io, "target", "link", .{});
    var link_buf: [std.Io.Dir.max_path_bytes]u8 = undefined;
    const len = try dir.readLink(io, "link", &link_buf);
    _ = len;

    // iterate() takes no io; Iterator.next(io) does
    var iter = dir.iterate();
    while (try iter.next(io)) |entry| {
        _ = entry.name;
        _ = entry.kind;
    }

    // walk(dir, allocator) has no io; Walker.next(io) does
    var walker = try dir.walk(gpa);
    defer walker.deinit();
    while (try walker.next(io)) |entry| {
        _ = entry.path;
        _ = entry.kind;
    }
}
```

Other `Dir` helpers include `openFileAbsolute`, `createFileAbsolute`,
`openDirAbsolute`, `createDirAbsolute`, `deleteFileAbsolute`,
`deleteDirAbsolute`, `renameAbsolute(old, new, io)`, `readFile(dir, io, path,
buffer)`, `writeFile(io, options)`, `realPathFileAlloc(io, path, gpa)`, and
`access(io, path, options)`.

## Networking

Networking methods live on address values (`IpAddress`, `UnixAddress`) and host
names, **not** as top-level `Io.net.connect`/`listen`/`bind`/`resolve` helpers.

```zig
fn netExample(io: std.Io) !void {
    // Parse a literal IPv4 address, or resolve with IpAddress.resolve(io, text, port)
    var addr = try std.Io.net.IpAddress.parse("127.0.0.1", 8080);
    addr.setPort(0); // ephemeral port when listening

    // TCP listener
    var server = try addr.listen(io, .{});
    defer server.deinit(io);
    // const stream = try server.accept(io);
    // defer stream.close(io);

    // TCP client
    // const stream = try addr.connect(io, .{});

    // UDP socket
    // var socket = try addr.bind(io, .{});
    // socket.close(io);

    // Host-name connection and URI host extraction (0.17 has HostName.fromUri)
    const host = try std.Io.net.HostName.init("example.com");
    _ = host;
}
```

- `IpAddress.parse(text, port)` / `IpAddress.resolve(io, text, port)`.
- `IpAddress.connect(io, options)` returns `Stream`.
- `IpAddress.listen(io, options)` returns `Server`; `Server.accept(io)`,
  `Server.deinit(io)`.
- `IpAddress.bind(io, options)` returns a `Socket`.
- `Stream.close(io)`, `shutdown(io, how)`, `reader(io, buffer)`,
  `writer(io, buffer)`.
- `HostName.connect(io, port, options)` resolves and connects.
- `std.Io.net.HostName.fromUri(uri, &buffer)` is new in 0.17.0.

## Time

`std.time` in 0.16/0.17 contains constants and helpers, not `Instant`, `Timer`,
or `sleep`. Use `Io` time types.

```zig
fn timeOps(io: std.Io) !void {
    // Timestamp now; Clock variants include .real, .awake, .boot
    const now = std.Io.Timestamp.now(io, .real);

    // Sleep: Io.sleep(duration, clock) with no io receiver.
    try io.sleep(std.Io.Duration.fromSeconds(1), .awake);

    // Timeout helper: Timeout.sleep(timeout, io). `.duration` holds an
    // Io.Clock.Duration ({ raw, clock }), not a bare Io.Duration.
    try std.Io.Timeout.sleep(.{
        .duration = .{
            .raw = std.Io.Duration.fromMilliseconds(500),
            .clock = .awake,
        },
    }, io);

    // Duration arithmetic and conversion
    const d = std.Io.Duration.fromMilliseconds(1500);
    const secs: i64 = d.toSeconds();
    _ = secs;
    const later = now.addDuration(d);
    const diff = now.durationTo(later);
    _ = diff;
}
```

Duration formatting uses the `{f}` format specifier with `Duration`'s
`format(w: *Writer)` method (not the removed `{D}` specifier).

## Random

`std.crypto.random` no longer exists in 0.16/0.17. Use the `Io` value.

```zig
fn randomOps(io: std.Io) !void {
    var buf: [32]u8 = undefined;
    io.random(&buf);             // infallible, non-secure or OS provided
    var secure: [32]u8 = undefined;
    try io.randomSecure(&secure); // fallible CSPRNG
}
```

## Async / Concurrency

`std.Thread.Pool` is removed. Use `Io.async` / `Io.concurrent` and `Io.Group`.

```zig
fn task(x: u32) u32 {
    return x + 1;
}

fn asyncOps(io: std.Io) !void {
    // Future
    var future = io.async(task, .{41});
    const result: u32 = future.await(io); // 42
    _ = result;

    // Cancel returns the Result itself (not an optional).
    var future2 = io.async(task, .{1});
    const canceled_result: u32 = future2.cancel(io);
    _ = canceled_result;

    // Group: init is a constant, there is no io.group() factory/deinit
    var group: std.Io.Group = .init;
    group.async(io, voidTask, .{});
    try group.await(io);
}

fn voidTask() void {}

fn selectOps(io: std.Io) !void {
    const U = union(enum) { a: u32, b: u32 };
    var buffer: [4]U = undefined;
    var select = std.Io.Select(U).init(io, &buffer);
    select.async(.a, task, .{1});
    select.async(.b, task, .{2});
    const got = try select.await();
    _ = got;
    select.cancel();
}
```

- `io.async(fn, args)` returns `Future(R)`; `future.await(io) -> R`;
  `future.cancel(io) -> R` (request cancellation and wait).
- `io.concurrent(fn, args)` returns `ConcurrentError!Future(R)`.
- `Group.async(g, io, fn, args) void`; `Group.concurrent(...)` requires
  concurrency; `Group.await(g, io) Cancelable!void`; `Group.cancel(g, io) void`.
- `Select(U).init(io, buffer)`; `select.async(field, fn, args)`;
  `select.await() Cancelable!U`; `select.cancel()`.

## Backends

| Backend | Platform | Notes |
|---------|----------|-------|
| `std.Io.Uring` | Linux | io_uring |
| `std.Io.Kqueue` | BSD/macOS | kqueue |
| `std.Io.Dispatch` | macOS/iOS | Grand Central Dispatch |
| `std.Io.Threaded` | All platforms | Thread-based fallback |

These modules exist in both 0.16.0 and 0.17.0. The higher-level `init` wiring
for `std.process.Init` selects an appropriate backend.

## Testing

```zig
test "io operations" {
    const io = std.testing.io;
    const allocator = std.testing.allocator;
    _ = io;
    _ = allocator;

    var reader: std.Io.Reader = .fixed("test data");
    _ = try reader.takeByte();
}
```
