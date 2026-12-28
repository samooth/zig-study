# Zig 0.11.0 — Release Overview

## Release Facts

| Field | Value |
|-------|-------|
| Version | 0.11.0 |
| Release Date | 2023-08-04 |
| Dev Cycle | 6 months |
| Headline | Package manager, build system redesign |

## Highlights

### 1. Package Manager (`build.zig.zon`)

The flagship feature. Dependencies are declared in `build.zig.zon` and
resolved by content hash (multihash format). The `zig fetch` command arrives in
0.12; in 0.11.0 you add dependency entries (`.url` and `.hash`) manually.
Internet is only needed at fetch time; builds are reproducible offline.

### 2. Build System Redesign (`std.Build`)

- `pub fn build(b: *std.Build)` (capital `Build`, replacing `*std.build.Builder`)
- Anonymous struct options: `b.addExecutable(.{ .name = ..., .root_source_file = ... })`
- `b.installArtifact(exe)` replaces `exe.install()`
- `b.addRunArtifact(exe)` replaces `exe.run()`
- `b.standardOptimizeOption(.{})` replaces `b.standardReleaseOptions()`

### 3. 

Both `-Doptimize` and `-Drelease=true|false` supported; `-Doptimize` is canonical.

### 4. Incremental Improvements

LLVM 16, clang 16. `-fno-emit-bin` for syntax checking. `zig cc` on macOS
uses native linker driver. Anonymous structs & tuples.

## Standard Library (0.11.0 era)

- Managed containers (same as 0.10): `ArrayList(T).init(allocator)`
- **New:** `std.Thread.Pool` (init via `pool.init(.{ .allocator })`, `pool.spawn(fn, args)`)
- **New:** `std.json.parseFromSlice(T, allocator, slice, options)` — returns
  `Parsed(T)` with `.deinit()`; `std.json.Value` (dynamic) is the recommended
  dynamic JSON type; `ValueTree` deprecated
- Same global I/O as 0.10: `getStdOut`, `bufferedWriter`, `std.fs.cwd()`,
  `std.time.sleep`
- `std.heap.GeneralPurposeAllocator` still primary debug allocator

## Verified facts (checked against 0.11.0 stdlib source)

| API | Signature |
|---|---|
| `addExecutable` | `pub fn addExecutable(b: *Build, options: ExecutableOptions) *Step.Compile` |
| `Thread.Pool.init` | `pub fn init(pool: *Pool, options: Options) !void` |
| `json.parseFromSlice` | in `json/static.zig`, exposed as `std.json.parseFromSlice` |
| `ArrayList.append` | `pub fn append(self: *Self, item: T) Allocator.Error!void` (managed, no allocator arg) |

## Links

- [0.11.0 Release Notes](https://ziglang.org/download/0.11.0/release-notes.html)
- [Package Manager RFC](https://github.com/ziglang/zig/issues/10656)
