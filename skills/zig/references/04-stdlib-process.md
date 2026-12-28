# Process Reference

Process management in Zig 0.16.0 and 0.17.0. Both versions support the
`Init` ("juicy main") entry point and the plain `main()` entry point; the
`Init` form provides access to `io`, allocations, arguments, and environment.

## Juicy Main (`std.process.Init`)

```zig
pub fn main(init: std.process.Init) !void {
    const gpa = init.gpa;             // thread-safe allocator chosen by startup
    const io = init.io;               // default Io implementation
    const arena = init.arena;         // *ArenaAllocator, process lifetime
    const environ_map = init.environ_map; // *Environ.Map
    const preopens = init.preopens;   // Preopens

    const args = try init.minimal.args.toSlice(arena.allocator());
    _ = gpa;
    _ = io;
    _ = environ_map;
    _ = preopens;
    _ = args;
}
```

### Init Fields

| Field | Type | Description |
|-------|------|-------------|
| `minimal` | `Init.Minimal` | Raw `.args` (`Args`) and `.environ` (`Environ`) |
| `arena` | `*ArenaAllocator` | Process-lifetime arena, freed on exit |
| `gpa` | `Allocator` | General-purpose allocator |
| `io` | `Io` | Default I/O implementation |
| `environ_map` | `*Environ.Map` | Parsed environment map (initialized with `gpa`) |
| `preopens` | `Preopens` | Pre-opened directories/files (mostly WASI) |

## Spawning Child Processes

`Child.Cwd` is a union (`.inherit`, `.dir`, `.path`), so use
`.{ .path = "/tmp" }` rather than a bare string.

```zig
fn spawnExample(io: std.Io, gpa: std.mem.Allocator) !void {
    // Simple spawn and wait
    var child = try std.process.spawn(io, .{
        .argv = &.{ "ls", "-la" },
        .cwd = .{ .path = "/tmp" },
    });
    const term = try child.wait(io);
    switch (term) {
        .exited => |code| if (code != 0) return error.ProcessFailed,
        .signal => |sig| {
            _ = sig;
            return error.ProcessSignaled;
        },
        else => return error.ProcessAbnormal,
    }

    // Capture stdout through a pipe; reader buffer must be non-empty.
    var pipe_child = try std.process.spawn(io, .{
        .argv = &.{ "echo", "hello" },
        .stdout = .pipe,
    });
    defer pipe_child.kill(io);

    var read_buf: [4096]u8 = undefined;
    var reader = pipe_child.stdout.?.reader(io, &read_buf);
    const output = try reader.interface.allocRemaining(gpa, .limited(1 << 20));
    defer gpa.free(output);
    _ = try pipe_child.wait(io);
}
```

`Child` fields are `id: ?Id`, `stdin: ?Io.File`, `stdout: ?Io.File`,
`stderr: ?Io.File`, plus resource-use fields. Methods are:

- `child.wait(io) WaitError!Child.Term` — waits, cleans up pipes/resources.
- `child.kill(io) void` — forcibly terminates and cleans up; idempotent.

There is no `child.TERM()` method. Match `Child.Term` values `.exited`,
`.signal`, `.stopped`, `.unknown`. `Term.success()` exists in 0.17;
  in 0.16 switch on `.exited => |code| code == 0` instead.

### Run to Completion

`std.process.run` takes a `RunOptions` struct, not a bare argv slice:

```zig
fn runExample(io: std.Io, gpa: std.mem.Allocator) !void {
    const result = try std.process.run(gpa, io, .{
        .argv = &.{ "printf", "%s", "hello" },
        .stdout_limit = .limited(1 << 20),
        .stderr_limit = .limited(1 << 20),
    });
    defer gpa.free(result.stdout);
    defer gpa.free(result.stderr);
    _ = result.term;
}
```

`RunResult` contains `.term`, `.stdout: []u8`, `.stderr: []u8`; both slices
are owned by the caller.

## Environment Variables

Two different surfaces exist:

- `init.environ_map` is an `*Environ.Map` with `contains(key) bool`,
  `get(key) ?[]const u8`, `getPtr`, `put`, `remove`, `iterator`, `clone(gpa)`,
  `count`, and `deinit`. It is owned by startup; do not deinit it yourself.
- `std.process.Environ` is the raw OS environment type. Its free function
  `Environ.contains(environ, gpa, key) ContainsError!bool` takes three
  arguments (including `gpa`).

```zig
fn envExample(init: std.process.Init) !void {
    const env = init.environ_map;

    _ = env.contains("HOME"); // bool, no allocator argument
    if (env.get("PATH")) |path| _ = path;
    if (env.getPtr("PATH")) |ptr| _ = ptr.*;

    var iter = env.iterator();
    while (iter.next()) |entry| {
        _ = entry.key_ptr.*;
        _ = entry.value_ptr.*;
    }

    const exists = try std.process.Environ.contains(init.minimal.environ, init.gpa, "HOME");
    _ = exists;
}
```

## Command-Line Arguments

```zig
fn argsExample(init: std.process.Init) !void {
    // Returned slice is allocated from the arena; elements are sentinel-terminated.
    const args = try init.minimal.args.toSlice(init.arena.allocator());
    for (args) |arg| {
        _ = arg;
    }
}
```

## Current and Executable Paths

Both functions return the number of bytes written into the supplied buffer.

```zig
fn pathExample(io: std.Io) !void {
    var buf: [std.Io.Dir.max_path_bytes]u8 = undefined;

    const cwd_len = try std.process.currentPath(io, &buf);
    const cwd = buf[0..cwd_len];
    _ = cwd;

    try std.process.setCurrentPath(io, "/tmp");

    const exe_len = try std.process.executablePath(io, &buf);
    const exe = buf[0..exe_len];
    _ = exe;
}
```

`currentPathAlloc(io, allocator)` returns an owned sentinel-terminated path;
`executablePathAlloc` has the analogous owned helper.

## Replace Process Image

```zig
fn replaceExample(io: std.Io) !void {
    // Does not return on success.
    try std.process.replace(io, .{
        .argv = &.{ "/bin/sh", "-c", "echo hello" },
    });
}
```

In 0.16, `replace(io, options)` and `replacePath(io, dir, options)` exist and
`ReplaceOptions` has `.argv`, `.expand_arg0`, `.environ_map`.
In 0.17, `ReplaceOptions` gains `.exe` (`.detect`, `.search`,
`.path: Dir`, `.file: File`, `.explicit`),, `.cwd`, `.inherit_dirs`, `.inherit_files`, and
`.start_suspended`; `spawn` uses the same `.exe` selector. `spawnPath` /
`replacePath` are 0.16 helpers and are not present in 0.17.

## Exit / Abort

```zig
fn exitExample() noreturn {
    // status is u8, not u32.
    std.process.exit(0);
}
```

`std.process.abort()` aborts immediately.

## WASI Preopens

`init.preopens` is already initialized. To build one manually, pass an
allocator (not an arena pointer):

```zig
fn preopensExample(arena: std.mem.Allocator) !void {
    const preopens = try std.process.Preopens.init(arena);
    _ = preopens;
}
```

## User Info (POSIX)

The 0.16.0 standard library declares two forms, `getUserInfo(name)` and
`posixGetUserInfo(io, name)`, but in the installed 0.16.0 source both fail to
compile when instantiated: `getUserInfo` calls `posixGetUserInfo` without its
`io` argument, and `posixGetUserInfo` calls `file.reader(&buffer)` without its
`io` argument. In 0.17.0 both are fixed and take `io`:

```zig 0.17
fn userInfo17(io: std.Io) !void {
    const info = try std.process.getUserInfo(io, "root");
    _ = info.uid;
    _ = info.gid;
}
```

## Memory Locking

`lockMemory` requires a slice aligned to at least `std.heap.page_size_min`.
`LockMemoryOptions` has `.on_fault`; `LockMemoryAllOptions` has `.current`,
`.future`, and `.on_fault`.

```zig
fn lockExample() !void {
    var page: [std.heap.page_size_min]u8 align(std.heap.page_size_min) = undefined;
    // Ensure the page is initialized before locking.
    @memset(&page, 0);

    try std.process.lockMemory(&page, .{});
    try std.process.lockMemory(&page, .{ .on_fault = true });
    try std.process.lockMemoryAll(.{ .current = true, .future = true });
}
```
