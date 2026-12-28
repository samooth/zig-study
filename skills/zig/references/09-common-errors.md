# Common Error Messages and Fixes

Compiler errors seen in Zig 0.16.0 and 0.17.0, organized by topic. Error
wording is paraphrased from the compiler; always reproduce with the exact
toolchain before matching literally.

## Container Initialization

| Error / symptom | Cause | Fix |
|-----------------|-------|-----|
| `expected 0 argument(s), found 1` / no field on `ArrayList(T){}` | Old managed `ArrayList` syntax | `var list: std.ArrayList(T) = .empty;`; pass `gpa` to `append(gpa, ...)`, `deinit(gpa)` |
| `no field named 'empty'` on `StringHashMap(V)` | Managed hash maps have no `.empty` | `var map = std.StringHashMap(V).init(gpa);` and `map.deinit()` |
| `no member named 'ArrayHashMap'` | No top-level managed array hash map | Use `std.StringArrayHashMapUnmanaged(V) = .empty` (unmanaged) or `std.array_hash_map.String` |
| `no member named 'GeneralPurposeAllocator'` | Renamed in 0.14/removed | Use `std.heap.DebugAllocator(.{}) = .init` (0.16/0.17) or `SafeAllocator` (0.17) |
| `no member named 'stackFallback'` (0.17) | `StackFallbackAllocator` removed in 0.17 | Use `std.heap.BufferFirstAllocator.init(&buf, fallback)` |
| `no member named 'SafeAllocator'` (0.16) | 0.17 API | Use `std.heap.DebugAllocator(.{})` in 0.16 |

## std.Io and File I/O

| Error / symptom | Cause | Fix |
|-----------------|-------|-----|
| `expected 2 argument(s), found 1` on `openFile` | Missing `io` | `std.Io.Dir.cwd().openFile(io, path, .{})` |
| `no member named 'read'` / `'writeAll'` / `'seekTo'` on `Io.File` | `Io.File` does not expose those methods | Use `file.readStreaming(io, ...)`, `file.writeStreamingAll(io, ...)`, `file.reader(io, &buf)` / `file.writer(io, &buf)`, `file.createMemoryMap(io, .{})`, or positional methods |
| `no member named 'fixedBufferStream'` | Old stream API | `var r: std.Io.Reader = .fixed(bytes); var w: std.Io.Writer = .fixed(&buf);` |
| `expected type '[]u8'` / assertion on `file.reader(io, &.{})` | File reader/writer buffers must be non-empty | Pass `&buf` where `var buf: [4096]u8 = undefined`; empty is only valid for stateless `Io.Reader.fixed` |
| `expected 1 argument(s), found 2` on `reader.takeByte` | `Reader`/`Writer` methods do not take `io` | Remove `io`: `try reader.takeByte()`, `try writer.writeAll(bytes)` |
| `no member named 'cwd'` on `Io.Dir` instance | `cwd` is a namespace function | `std.Io.Dir.cwd()` (no arguments) |
| `expected type 'Io.Limit'` on `readFileAlloc`/`allocRemaining` | Limit is a typed value | Pass `.limited(max_bytes)` or `.unlimited` |
| `no member named 'rename'` with 2 paths | Rename takes two dirs | `old_dir.rename(old_path, new_dir, new_path, io)` or `Dir.cwd().rename(old, Dir.cwd(), new, io)` |
| `no member named 'fs' in 'std'` | Rare/incorrect claim — `std.fs` still exists | For file I/O use `std.Io.Dir`/`std.Io.File`; `std.fs` retains constants/helpers like `max_path_bytes` |

## std.process / Environment / Arguments

| Error / symptom | Cause | Fix |
|-----------------|-------|-----|
| `no member named 'argsAlloc'` / `getCwd` | Process globals removed; use `Init` | Take `init: std.process.Init` in `main`; `try init.minimal.args.toSlice(init.arena.allocator())`; `std.process.currentPath(io, &buf)` |
| `currentPath` result used as slice | Returns byte count | `const len = try std.process.currentPath(io, &buf); const p = buf[0..len];` |
| `expected type '*const process.Environ.Map'` | Function needs a map, not `Environ` | Pass `&init.environ_map` where a map is required |
| `getUserInfo` wrong arity | Signature changed in 0.17; 0.16.0's implementation also has stale calls | 0.17: `getUserInfo(io, name)` / `posixGetUserInfo(io, name)`. In 0.16.0 both declared functions fail to compile when instantiated (missing `io` in internal calls) |
| `no member named 'spawnPath'` / `replacePath` in 0.17 | Removed | Use `spawn(io, .{ .exe = .{ .explicit = .{ .dir = cwd, .path = ... } }, ... })` or `.cwd` / `.argv` in 0.17 |
| `exit` expects `u8` | Status type | `std.process.exit(0)` (0–255) |
| `lockMemory` alignment error | Requires page-aligned slice | Allocate with `std.heap.page_allocator` or align explicitly; pass `[]align(std.heap.page_size_min) const u8` |

## Allocators and Memory

| Error / symptom | Cause | Fix |
|-----------------|-------|-----|
| `type depends on itself for alignment` | Self-referential type query | Remove recursive `@alignOf(@This())` or restructure; use a pointer |
| `defer` + `errdefer` double-free | Both registered on same resource | Register `errdefer` only for resources returned to caller, or a single `defer` for local cleanup; never both on the same release path |
| use-after-deinit | Called `deinit()` before using allocator/pointers | Release allocations first, then `deinit`; do not use an allocator after `deinit` returns |
| `expected type 'Allocator'` on `ArrayList.append` | Unmanaged list takes allocator | `try list.append(gpa, item)`, `list.deinit(gpa)` |

## Builtins and Language (0.17 focus)

| Error / symptom | Cause | Fix |
|-----------------|-------|-----|
| `invalid builtin function: '@cImport'` | `@cImport` removed in 0.17 | Use `b.addTranslateC` (0.16/legacy 0.17) or external `translate-c` package; `@import("c")` |
| `invalid builtin function: '@Type'` | Removed in 0.16 (not 0.17) | Use `@TypeOf`, `@typeInfo`, `@Type`-free patterns |
| `no member named 'Debug'` on optimize enum (0.17) | Variants lowercased | Use `.debug`, `.safe`, `.fast`, `.small`; capitalized names remain deprecated constants |
| `no builtin named 'fromBackingInt'` (0.16) | Added in 0.17 | Use `@enumFromInt` / `@intFromEnum`; in 0.17 the old builtins still compile but are deprecated |
| `@fromBackingInt` type mismatch (0.17) | Argument must be the exact backing integer type | `@fromBackingInt(@intCast(x))` or match the enum's backing type |
| `no member named 'fields' in 'Struct'` (0.17) | TypeInfo shape changed | Use `.field_names`, `.field_types`, `.field_attrs`; tag is `.@"struct"` |
| `no member named 'is_exhaustive' in 'Enum'` (0.17) | Replaced by mode | Use `.mode == .exhaustive`; tag is `.@"enum"` |
| `no member named 'is_const' in 'Pointer'` (0.17) | Moved into attrs | Use `.attrs.@"const"`, `.attrs.@"volatile"`, `.attrs.@"align"` |
| `no member named 'calling_convention'` / `'is_var_args'` / `'params'` in `Fn` (0.17) | Restructured | `.attrs.@"callconv"`, `.attrs.varargs`, `.param_types`, `.param_attrs` |
| `no member named 'decls' in 'Struct'` (0.17) | Restructured | `.decl_names` |
| `no member named 'args' in 'Build'` (0.17) | Removed in favor of passthrough | In `build.zig`, `run_cmd.addPassthruArgs()` |

## Build System

| Error / symptom | Cause | Fix |
|-----------------|-------|-----|
| `missing field 'fingerprint'` | Package identity required | Add `.fingerprint = 0x...`; omit and run `zig build` to generate |
| `name must be an enum literal` | String in `.name` | `.name = .my_project` (no quotes) |
| `missing struct field 'root_module'` | Old `addExecutable` shape | `b.addExecutable(.{ .name = "...", .root_module = b.createModule(.{ ... }) })` |
| `no member named 'linkLibC'` | Moved to module | `.link_libc = true` in `b.createModule`, or `mod.linkSystemLibrary` |
| `no member named 'root' in 'Build'` (0.16) | 0.17 field | Use `b.path(...)`, or `b.build_root` in 0.16 |
| `no member named 'findSystemLibrary'` | Never existed | `mod.linkSystemLibrary("name", .{})` + `--search-prefix` |
| `TranslateC` deprecation | 0.17 release notes | Move to external `translate-c` package; step still exists in 0.17 stdlib |

## Migration Error Table

| Error / symptom | Cause | Fix |
|-----------------|-------|-----|
| `no member named 'Pool' in 'Thread'` | `Thread.Pool` removed | Use `std.Io.Group` (`.init`, `async`, `concurrent`, `await`, `cancel`) |
| `no member named 'gpu' in 'std'` (0.17) | Renamed | Use `std.spirv` |
| `no member named 'IoUring' in 'Io'` | Name never existed | Use `std.Io.Uring` |
| `no member named 'Instant'` / `'Timer'` in `std.time` | Moved to `std.Io` | Use `std.Io.Timestamp` / `std.Io.Clock` / `std.Io.Duration` |
| `{D}` format specifier rejected | Removed | Format `std.Io.Duration` with `{f}` |
| `no member named 'ThreadSafeAllocator'` (0.16/0.17) | Not part of these versions | Use `std.heap.DebugAllocator`, `SafeAllocator` (0.17), or `smp_allocator` |
| `std.builtin` deprecation warning (0.17) | Alias of `std.lang` | Prefer `std.lang`, `std.lang.Optimize` |
| `containsAtLeastScalar` expected `usize` found `T` | Argument order changed in 0.17 | 0.16: `(T, list, minimum, element)`; 0.17: `(T, list, element, minimum)` |
| `std.crypto.random` not found | Removed in 0.16 | Use `io.random(&buf)` or `try io.randomSecure(&buf)` |

## Debugging Workflow

1. Reproduce with the exact compiler version (`zig version`).
2. Run `zig build` or `zig test` to see the first error; later errors are often cascades.
3. Inspect the installed stdlib rather than guessing:
   `grep -rn "pub fn openFile" "$(zig env | jq -r .std_dir)"`.
4. For type-shape errors, print with `@compileLog(@typeInfo(T))` at comptime.
5. Remember lazy analysis: errors inside an unused function may not appear until it is referenced by a test or export.
6. Check deprecated aliases in 0.17 (`std.builtin`, old bit-set names, old enum builtins) — they compile with warnings but prefer the new names.
