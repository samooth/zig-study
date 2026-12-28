# Zig 0.10.1 — Standard Library Cheat Sheet

Verified against `<zig-0.10.1>/lib/std` source.

## Entry point

```zig
const std = @import("std");

pub fn main() !void {
    // stderr (shortcut)
    std.debug.print("hello\n", .{});

    // stdout (buffered)
    const stdout_file = std.io.getStdOut().writer();
    var bw = std.io.bufferedWriter(stdout_file);
    const stdout = bw.writer();
    try stdout.print("hello\n", .{});
    try bw.flush(); // don't forget to flush!
}
```

## Allocators

```zig
// GeneralPurposeAllocator — debug allocator with leak detection
var gpa = std.heap.GeneralPurposeAllocator(.{}){};
defer _ = gpa.deinit();
const allocator = gpa.allocator();

// Arena for short-lived temporaries
var arena = std.heap.ArenaAllocator.init(allocator);
defer arena.deinit();

// Raw page allocator (OS memory)
std.heap.page_allocator;
```

## Collections (managed — allocator stored inside)

```zig
// ArrayList: init(allocator), append takes NO allocator
var list = std.ArrayList(u32).init(allocator);
defer list.deinit();
try list.append(42);                    // managed: no allocator arg
try list.appendSlice(&[_]u32{ 1, 2 });

// HashMap: init(allocator), put takes NO allocator
var map = std.StringHashMap(u32).init(allocator);
defer map.deinit();
try map.put("key", 99);                 // managed: no allocator arg
const val = map.get("key").?;           // ?u32

// AutoHashMap for non-string keys
var amap = std.AutoHashMap(u32, u64).init(allocator);
defer amap.deinit();
try amap.put(1, 2);
```

## Files

```zig
// Global cwd() — pre-Io era
const file = try std.fs.cwd().openFile("data.txt", .{});
defer file.close();
const contents = try file.readToEndAlloc(allocator, 1024 * 1024);
defer allocator.free(contents);

// Write
const f = try std.fs.cwd().createFile("out.txt", .{});
defer f.close();
try f.writeAll(bytes);

// Path helpers
const joined = try std.fs.path.join(allocator, &.{ "src", "data.txt" });
defer allocator.free(joined);
```

## Time / Random / Env

```zig
std.time.sleep(1_000_000_000);          // 1s, global
std.time.nanoTimestamp();                // i128 ns
std.time.milliTimestamp();              // i64 ms

std.crypto.random.bytes(&buf);           // global CSPRNG
var prng = std.rand.DefaultPrng.init(42);
const rand = prng.random();

// Env
const home = try std.process.getEnvVarOwned(allocator, "HOME");
defer allocator.free(home);
var env = try std.process.getEnvMap(allocator);
defer env.deinit();
```

## JSON (token-based — pre-`parseFromSlice`)

```zig
// Static into typed struct: parse with TokenStream (0.10 API)
var stream = std.json.TokenStream.init(json_bytes);
const parsed = try std.json.parse(MyStruct, &stream, .{ .allocator = allocator });
defer std.json.parseFree(MyStruct, parsed, .{ .allocator = allocator });

// Serialize
try std.json.stringify(value, .{}, writer);
```

## Threading (no Thread.Pool)

```zig
const t = try std.Thread.spawn(.{}, myFn, .{ arg });
t.join();

// Primitives only: Mutex, Condition, ResetEvent, RwLock, Semaphore, Futex
var mutex = std.Thread.Mutex{};
mutex.lock();
mutex.unlock();
```

## Testing

```zig
test "basic" {
    var list = std.ArrayList(i32).init(std.testing.allocator);
    defer list.deinit();
    try list.append(42);
    try std.testing.expectEqual(@as(i32, 42), list.pop());
}
```

Run: `zig build test` (needs the test step in build.zig) or `zig test src/main.zig`.
