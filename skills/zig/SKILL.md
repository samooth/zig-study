---
name: zig
description: >-
  Zig programming language patterns and best practices for versions 0.16.x and 0.17.x.
  Use when writing, reviewing, debugging, or migrating Zig code, working with
  build.zig, build.zig.zon, comptime metaprogramming, or the std.Io interface.
  Covers language semantics, standard library, allocators, build system, and
  cross-compilation. Critical for avoiding outdated patterns from LLM training data.
license: MIT
compatibility:
  - claude-code
  - opencode
  - codex
metadata:
  version: "0.16.x / 0.17.x"
  language: "zig"
  category: "programming-language"
---

# Zig Programming Guide (0.16.x / 0.17.x)

## When To Use This Skill

- Writing new Zig code for Zig 0.16.0 or 0.17.0 (both are stable releases)
- Debugging compilation errors
- Reviewing Zig code for correctness or idiomatic patterns
- Migrating from Zig 0.15.x or earlier, or from 0.16.x to 0.17.0
- Working with `build.zig` / `build.zig.zon`
- Comptime metaprogramming and type reflection

## Local Documentation First

Before guessing API shapes, check the installed compiler and stdlib:

```bash
zig version
zig env              # prints version, std_dir, lib_dir
zig std              # opens stdlib docs in a browser
```

Then search the local stdlib for the actual declaration:

```bash
grep -rn "pub fn openFile" "$(zig env | jq -r .std_dir)"
```

The compiler and its stdlib are authoritative. `zig-0.16.0-resource-map/` and
`zig-0.17.0-resource-map/` contain version-pinned notes plus generated
signature tables.

## Version Detection

| Feature | Zig 0.16.0 | Zig 0.17.0 |
|---------|------------|------------|
| Stable release date | 2026-04-13 | 2026-10-01 |
| `std.builtin` | Primary module | Deprecated alias for `std.lang` |
| Optimize enum | `std.builtin.OptimizeMode` (`.Debug`, `.ReleaseSafe`, ...) | `std.lang.Optimize` (`.debug`, `.safe`, `.fast`, `.small`; capitalized variants remain deprecated constants) |
| Error interface allocator | `std.heap.DebugAllocator(Config)` | `std.heap.SafeAllocator` is new; `DebugAllocator` remains as a deprecated declaration |
| Buffer fallback allocator | `std.heap.stackFallback` / `StackFallbackAllocator` | Removed; use `std.heap.BufferFirstAllocator` |
| `@cImport` | Still accepted (deprecated) | Removed; use the external `translate-c` package / build step |
| `@Type` | Removed | Removed |
| `@enumFromInt` / `@intFromEnum` | Accepted | Accepted; `@fromBackingInt` / `@backingInt` added, old builtins deprecated |
| TypeInfo shape | `fields`, `is_exhaustive`, `is_const`, `params`, ... | Flat `field_names`/`field_types`/`field_attrs`, `Enum.mode`, nested `attrs`, ... |
| `std.gpu` | Present | Renamed to `std.spirv` |

For both versions the `std.Io` interface, `std.process.Init` ("juicy main"),
unmanaged `ArrayList`, `.name = .x` + `.fingerprint` in `build.zig.zon`, and
`Thread.Pool` removal are already in effect. Do not assume an API is 0.17-only
without checking the installed stdlib.

## Design Principles

1. **Type-First Development** — Define types before functions. Use comptime to enforce invariants.
2. **Make Illegal States Unrepresentable** — Use enums, packed structs, and optionals to eliminate invalid states.
3. **Memory Ownership** — Functions that allocate take an explicit `Allocator` parameter; ownership is documented by convention (`toOwnedSlice`, `dupe`, `allocRemaining` return owned memory).
4. **Error Handling** — Use `try`/`catch`/`errdefer`. Never ignore errors. Prefer `errdefer` for cleanup on error.
5. **Comptime Over Runtime** — Prefer comptime-known values and `inline for`/`inline switch`.
6. **I/O as Interface** — In 0.16/0.17, `std.Io` operations take an `io: Io` value. `Reader`/`Writer` method calls usually do **not** take `io`, because they already hold the interface they need.

## Top Breaking Changes (0.16.x → 0.17.0)

| Pattern | 0.16.x | 0.17.0 |
|---------|--------|--------|
| Enum int conversion | `@enumFromInt` / `@intFromEnum` | `@fromBackingInt(T)` / `@backingInt` added; old builtins still compile (deprecated) |
| `@typeInfo(T).Struct.fields` | Valid field array | Invalid tag spelling **and** restructured shape: use `.@"struct"` and `.field_names` / `.field_types` / `.field_attrs` |
| `@typeInfo(T).Enum.is_exhaustive` | Valid | Use `.@"enum".mode == .exhaustive` |
| Optimize mode | `.Debug`, `.ReleaseSafe` | `.debug`, `.safe` (capitalized names are deprecated constants) |
| `std.builtin` | Primary | Use `std.lang` (`std.builtin` is a deprecated alias) |
| `std.gpu` | Present | Use `std.spirv` |
| `StackFallbackAllocator` | `std.heap.stackFallback(size, fallback)` | Removed; use `std.heap.BufferFirstAllocator.init(buf, fallback)` |
| `DebugAllocator` | Primary debug allocator | Still declared (deprecated); `std.heap.SafeAllocator.init(backing, .{})` is the new API |
| `@cImport` | Accepted (deprecated) | Removed builtin; build-system translate-c step is deprecated in favor of the external `translate-c` package (see Build System reference) |

`@Type` was removed in **0.16.0**, not 0.17.0.

## Correct Minimal Shapes

### Entry Point

Both plain and `Init` entry points are accepted in 0.16 and 0.17. Use the
`Init` form when you need the process `io`, allocator, arena, arguments, or
environment; plain `main()` remains useful for simple tests and programs.

```zig
// Recommended 0.16/0.17 entry point: gives access to io/gpa/arena/args/env.
pub fn main(init: std.process.Init) !void {
    const gpa = init.gpa;
    const io = init.io;
    const arena = init.arena;
    const args = try init.minimal.args.toSlice(arena.allocator());
    _ = gpa;
    _ = io;
    _ = args;
}
```

```zig
// Still valid in 0.16 and 0.17: no injected io/allocator.
pub fn main() !void {}
```

### File I/O

`Io.File` has streaming/positional methods, not `read`/`writeAll`/`seekTo`
directly. Obtain a `Reader`/`Writer` via a non-empty buffer (or use
`readStreaming`/`writeStreamingAll`).

```zig
fn example(io: std.Io, gpa: std.mem.Allocator) !void {
    const file = try std.Io.Dir.cwd().openFile(io, "data.txt", .{});
    defer file.close(io);

    var read_buf: [4096]u8 = undefined;
    var reader = file.reader(io, &read_buf);
    const contents = try reader.interface.allocRemaining(gpa, .limited(1 << 20));
    defer gpa.free(contents);

    var write_buf: [4096]u8 = undefined;
    var writer = file.writer(io, &write_buf);
    try writer.interface.writeAll(contents);
    try writer.interface.flush();
}
```

### Allocators

```zig
fn debugExample(gpa: std.mem.Allocator) !void {
    // 0.16 and 0.17: DebugAllocator is a generic function returning a type.
    var da: std.heap.DebugAllocator(.{}) = .init;
    defer _ = da.deinit();
    var arena = std.heap.ArenaAllocator.init(gpa);
    defer arena.deinit();

    const buf = try da.allocator().alloc(u8, 16);
    defer da.allocator().free(buf);
}
```

In 0.17 a separate `std.heap.SafeAllocator` exists:

```zig
fn safeExample(gpa: std.mem.Allocator) !void {
    var safe: std.heap.SafeAllocator = .init(gpa, .{});
    defer _ = safe.deinit(); // returns the number of leaked allocations
    const buf = try safe.allocator().alloc(u8, 16);
    safe.allocator().free(buf);
}
```

### Arrays and Hash Maps

`ArrayList` is unmanaged in 0.16/0.17: initialise with `.empty` and pass the
allocator to each mutating operation. **Managed** hash maps
(`std.StringHashMap`, `std.AutoHashMap`) are initialised with `.init(allocator)`
and do not take an allocator on `put`/`get`/`deinit`.

```zig
fn collectionsExample(gpa: std.mem.Allocator) !void {
    var list: std.ArrayList(u8) = .empty;
    defer list.deinit(gpa);
    try list.append(gpa, 42);

    var map = std.StringHashMap(u32).init(gpa);
    defer map.deinit();
    try map.put("key", 7);
    if (map.get("key")) |value| {
        _ = value;
    }
}
```

### Error Handling

```zig
fn errorExample(io: std.Io) !void {
    const file = std.Io.Dir.cwd().openFile(io, "x", .{}) catch |err| {
        std.log.err("failed to open: {}", .{err});
        return err;
    };
    defer file.close(io);
}
```

### C Interop

`@cImport` works in 0.16 (deprecated) and is removed in 0.17. In 0.17,
`b.addTranslateC` still exists but `Step.TranslateC` is deprecated in favour of
the external `translate-c` package; see `references/08-build-system.md` and the
version resource maps before changing a real build.

```zig
// 0.16 only (removed in 0.17; requires a real header, so not compile-checked).
// skip-check
const c = @cImport({
    @cInclude("stdio.h");
});
```

## Common Idempotent Patterns

### Deferred Cleanup

```zig
fn cleanupExample(resource: anytype) void {
    defer resource.deinit(); // always runs, including when errors propagate
    // Do NOT also write `errdefer resource.deinit()` here: both would run on error.
}
```

Use one cleanup path per resource, not both. A typical constructor returns an owned resource and uses only `errdefer`:

```zig
fn make(allocator: std.mem.Allocator) ![]u8 {
    const buf = try allocator.alloc(u8, 16);
    errdefer allocator.free(buf);
    // ... fill/validate; on error the allocation is released
    return buf;
}
```

### JSON Parsing

```zig
const Config = struct { name: []const u8, version: u32 };

fn parseJson(gpa: std.mem.Allocator, bytes: []const u8) !void {
    const parsed = try std.json.parseFromSlice(Config, gpa, bytes, .{});
    defer parsed.deinit();
    const config = parsed.value;
    _ = config;
}
```

### Testing

```zig
const std = @import("std");

test "basic assertion" {
    try std.testing.expectEqual(@as(u32, 42), 42);
    const io = std.testing.io;
    _ = io;
}
```

## Verification Workflow

After making changes run:

```bash
zig build
zig build test
zig build -Doptimize=ReleaseFast test
zig fmt src/
```

### This repository's self-verification tooling

```bash
python3 tools/gen.py --zig <zvm-root>/0.17.0/zig
python3 tools/verify.py --zig <zvm-root>/0.17.0/zig
python3 tools/check-skill-examples.py
make check
```

- `tools/gen.py` extracts public `fn` declarations from `<zig>/lib/std` and
  writes the `NN-function-signatures.md` tables plus `functions.html` viewers
  (generated outputs are git-ignored).
- `tools/verify.py` checks generated artifacts against the installed compiler's
  stdlib and rejects known stale claims.
- `tools/check-skill-examples.py` compiles fenced Zig examples against the
  installed compilers, detecting examples that no longer compile as well as
  `WRONG` examples that unexpectedly do.

## References

- [Critical Patterns](references/01-critical-patterns.md) — WRONG→CORRECT gotchas
- [Language Reference](references/02-language-reference.md) — Builtins, syntax, type system
- [std.Io Reference](references/03-stdlib-io.md) — File, Dir, Reader, Writer, net
- [Process Reference](references/04-stdlib-process.md) — Init, Child, Args, Environ
- [Allocator Reference](references/05-stdlib-allocators.md) — Heap allocators and patterns
- [Collections Reference](references/06-stdlib-collections.md) — ArrayList, HashMap, etc.
- [Encoding Reference](references/06-stdlib-encoding.md) — fmt, json, compress, base64
- [Crypto Reference](references/07-stdlib-crypto.md) — AEAD, hashing, KEM, signatures
- [Build System](references/08-build-system.md) — build.zig, build.zig.zon, packages
- [Common Errors](references/09-common-errors.md) — Error message → fix table
- [Idioms & Patterns](references/10-idioms-patterns.md) — Best practices and patterns
- [Migration 0.16→0.17](references/11-migration-016-to-0.17.md) — What changed between versions
- [Function Signatures](references/12-function-signatures.md) — Key API signatures
