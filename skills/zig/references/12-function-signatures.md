# Key Function Signatures

Condensed API reference for Zig 0.16.0 and 0.17.0. Signatures reflect the
installed stdlib; generated full tables live in
`zig-0.16.0-resource-map/09-function-signatures.md` and
`zig-0.17.0-resource-map/05-function-signatures.md`.

## `std.Io` Core

```zig
// Io operations
pub fn operate(io: Io, operation: Operation) Cancelable!Operation.Result
pub fn operateTimeout(io: Io, operation: Operation, timeout: Timeout) OperateTimeoutError!Operation.Result

// Time
pub fn sleep(io: Io, duration: Duration, clock: Clock) Cancelable!void
// io.sleep(std.Io.Duration.fromMilliseconds(100), .awake);
pub fn random(io: Io, buffer: []u8) void
pub fn randomSecure(io: Io, buffer: []u8) RandomSecureError!void

// Clock (enum: .awake, .monotonic, ...)
pub fn now(clock: Clock, io: Io) Io.Timestamp
pub fn resolution(clock: Clock, io: Io) ResolutionError!Io.Duration
pub fn durationTo(from: Timestamp, to: Timestamp) Duration
pub fn toMilliseconds(t: Timestamp) i64

// Duration
pub fn fromNanoseconds(x: i96) Duration
pub fn fromMilliseconds(x: i64) Duration
pub fn fromSeconds(x: i64) Duration
pub fn toNanoseconds(d: Duration) i96
// Formats as `{f}`, e.g. writer.print("{f}", .{duration})

// Timeout union: .none, .duration: Clock.Duration, .deadline: Clock.Timestamp
pub fn sleep(timeout: Timeout, io: Io) Cancelable!void

// Future(Result)
pub fn await(f: *Future(Result), io: Io) Result
pub fn cancel(f: *Future(Result), io: Io) Result // not optional

// Group (struct with `pub const init`)
var group: std.Io.Group = .init;
pub fn async(g: *Group, io: Io, function: anytype, args: anytype) void
pub fn concurrent(g: *Group, io: Io, function: anytype, args: anytype) ConcurrentError!void
pub fn await(g: *Group, io: Io) Cancelable!void
pub fn cancel(g: *Group, io: Io) void

// Select(U): select.async(io, fn, args), try select.await(), select.cancel() ?U
```

There is no `Io.group()`, `Group.deinit`, `Group.spawn`, `Group.wait`, or
`Io.sleep(timeout)`; sleep takes `(duration, clock)` and is called as a method
or namespace function.

## `std.Io.Reader` / `std.Io.Writer`

Methods on `Reader`/`Writer` do **not** take `io`; the interface value carries
the implementation.

```zig
// Reader
pub fn fixed(data: []const u8) Reader
pub fn takeByte(r: *Reader) Error!u8
pub fn peekByte(r: *Reader) Error!u8
pub fn take(r: *Reader, n: usize) Error![]u8
pub fn readSliceAll(r: *Reader, buffer: []u8) Error!void
pub fn readSliceShort(r: *Reader, buffer: []u8) ShortError!usize
pub fn readAlloc(r: *Reader, allocator: Allocator, len: usize) ReadAllocError![]u8
pub fn allocRemaining(r: *Reader, gpa: Allocator, limit: Limit) LimitedAllocError![]u8
pub fn takeDelimiterExclusive(r: *Reader, delimiter: u8) DelimiterError![]u8
pub fn takeLeb128(r: *Reader, comptime T: type) TakeLeb128Error!T
pub fn discard(r: *Reader, limit: Limit) Error!usize

// Writer
pub fn fixed(buffer: []u8) Writer
pub fn write(w: *Writer, bytes: []const u8) Error!usize
pub fn writeAll(w: *Writer, bytes: []const u8) Error!void
pub fn writeByte(w: *Writer, byte: u8) Error!void
pub fn print(w: *Writer, comptime fmt: []const u8, args: anytype) Error!void
pub fn flush(w: *Writer) Error!void
pub fn buffered(w: *const Writer) []u8
pub fn writeUleb128(w: *Writer, value: anytype) Error!void
pub fn writeSleb128(w: *Writer, value: anytype) Error!void
```

`std.Io.Limit` values: `.unlimited`, `.limited(n)`, `.limited64(n)`.

## `std.Io.Dir`

```zig
pub const max_path_bytes: usize
pub const Permissions = File.Permissions
pub const OpenFileOptions = struct { ... }
pub const CreateFileOptions = struct { ... }

pub fn cwd() Dir
pub fn close(dir: Dir, io: Io) void
pub fn openFile(dir: Dir, io: Io, sub_path: []const u8, options: OpenFileOptions) File.OpenError!File
pub fn createFile(dir: Dir, io: Io, sub_path: []const u8, options: CreateFileOptions) File.OpenError!File
pub fn openDir(dir: Dir, io: Io, sub_path: []const u8, options: OpenOptions) OpenError!Dir
pub fn createDir(dir: Dir, io: Io, sub_path: []const u8, permissions: Permissions) CreateDirError!void
pub fn deleteFile(dir: Dir, io: Io, sub_path: []const u8) DeleteFileError!void
pub fn deleteDir(dir: Dir, io: Io, sub_path: []const u8) DeleteDirError!void
pub fn deleteTree(dir: Dir, io: Io, sub_path: []const u8) DeleteTreeError!void
pub fn statFile(dir: Dir, io: Io, sub_path: []const u8, options: StatFileOptions) StatFileError!File.Stat
pub fn access(dir: Dir, io: Io, sub_path: []const u8, options: AccessOptions) AccessError!void
pub fn realPath(dir: Dir, io: Io, out_buffer: []u8) RealPathError!usize
pub fn rename(old_dir: Dir, old_sub_path: []const u8, new_dir: Dir, new_sub_path: []const u8, io: Io) RenameError!void
pub fn symLink(dir: Dir, io: Io, target: []const u8, link: []const u8, flags: SymLinkFlags) SymLinkError!void
pub fn readLink(dir: Dir, io: Io, sub_path: []const u8, buffer: []u8) ReadLinkError!usize
pub fn writeFile(dir: Dir, io: Io, options: WriteFileOptions) WriteFileError!void
pub fn readFileAlloc(dir: Dir, io: Io, sub_path: []const u8, gpa: Allocator, limit: Limit) ReadFileAllocError![]u8
pub fn walk(dir: Dir, allocator: Allocator) Allocator.Error!Walker
pub fn iterate(dir: Dir) Iterator
// Iterator.next(io: Io) !?Entry; Walker.next(io: Io) !?Walker.Entry; Walker.deinit()
```

`readFileAlloc` takes a `std.Io.Limit` value (`.limited(max)` / `.unlimited`),
not a raw integer. `rename` takes `(old_dir, old_path, new_dir, new_path, io)`.

## `std.Io.File`

```zig
pub fn stat(file: File, io: Io) StatError!Stat
pub fn close(file: File, io: Io) void
pub fn sync(file: File, io: Io) SyncError!void
pub fn setLength(file: File, io: Io, new_length: u64) SetLengthError!void
pub fn length(file: File, io: Io) LengthError!u64
pub fn reader(file: File, io: Io, buffer: []u8) Reader
pub fn writer(file: File, io: Io, buffer: []u8) Writer
pub fn readStreaming(file: File, io: Io, buffer: []const []u8) ReadStreamingError!usize
pub fn writeStreamingAll(file: File, io: Io, bytes: []const u8) Writer.Error!void
pub fn readPositional(file: File, io: Io, buffer: []const []u8, offset: u64) ReadPositionalError!usize
pub fn writePositional(file: File, io: Io, buffer: []const []const u8, offset: u64) WritePositionalError!usize
pub fn lock(file: File, io: Io, l: Lock) LockError!void
pub fn tryLock(file: File, io: Io, l: Lock) LockError!bool
pub fn unlock(file: File, io: Io) void
pub fn createMemoryMap(file: File, io: Io, options: MemoryMap.CreateOptions) MemoryMap.CreateError!MemoryMap
```

`File` has no direct `read`, `writeAll`, `seekTo`, `seekBy`, or `memoryMap`.
Use `reader`/`writer` (non-empty buffer), streaming/positional methods, or
`File.MemoryMap.create(io, file, options)`.

## `std.process`

```zig
pub fn currentPath(io: Io, buffer: []u8) CurrentPathError!usize
pub fn currentPathAlloc(io: Io, allocator: Allocator) CurrentPathAllocError![:0]u8
pub fn executablePath(io: Io, out_buffer: []u8) ExecutablePathError!usize
pub fn executablePathAlloc(io: Io, allocator: Allocator) ExecutablePathAllocError![:0]u8
pub fn spawn(io: Io, options: SpawnOptions) SpawnError!Child
pub fn run(gpa: Allocator, io: Io, options: RunOptions) RunError!RunResult
pub fn setCurrentPath(io: Io, path: []const u8) !void
pub fn exit(status: u8) noreturn
pub fn abort() noreturn
pub fn lockMemory(memory: []align(std.heap.page_size_min) const u8, options: LockMemoryOptions) LockMemoryError!void
pub fn lockMemoryAll(options: LockMemoryAllOptions) LockMemoryError!void

// 0.16 only: spawnPath(io, dir, options), replacePath(io, dir, options)
// 0.17: ReplaceOptions/SpawnOptions gain exe, cwd, inherit_dirs, inherit_files,
//       and ReplaceOptions.start_suspended

// Signature changed in 0.17:
// 0.16.0 declares getUserInfo(name) and posixGetUserInfo(io, name), but both
//   fail to compile when instantiated (stale missing-io calls in std source).
// 0.17.0: pub fn getUserInfo(io: Io, name: []const u8) !UserInfo
//         pub fn posixGetUserInfo(io: Io, name: []const u8) !UserInfo

// Child
pub fn wait(child: *Child, io: Io) WaitError!Term
pub fn kill(child: *Child, io: Io) void
// Term: union { exited: u8, signal, stopped, unknown }; success() is 0.17-only
```

`std.process.exit` takes `u8`. `currentPath`/`executablePath` return the number
of bytes written, not a slice.

## `std.mem`

```zig
pub fn eql(comptime T: type, a: []const T, b: []const T) bool
pub fn order(comptime T: type, lhs: []const T, rhs: []const T) math.Order
pub fn indexOf(comptime T: type, haystack: []const T, needle: []const T) ?usize // alias of find
pub fn find(comptime T: type, haystack: []const T, needle: []const T) ?usize
pub fn findLast(comptime T: type, haystack: []const T, needle: []const T) ?usize
pub fn findScalar(comptime T: type, slice: []const T, value: T) ?usize
pub fn findScalarLast(comptime T: type, slice: []const T, value: T) ?usize
pub fn startsWith(comptime T: type, haystack: []const T, needle: []const T) bool
pub fn endsWith(comptime T: type, haystack: []const T, needle: []const T) bool
pub fn trim(comptime T: type, slice: []const T, values_to_strip: []const T) []const T
pub fn trimStart(comptime T: type, slice: []const T, values_to_strip: []const T) []const T
pub fn trimEnd(comptime T: type, slice: []const T, values_to_strip: []const T) []const T
pub fn splitScalar(comptime T: type, buffer: []const T, delimiter: T) SplitIterator(T, .scalar)
pub fn splitSequence(comptime T: type, buffer: []const T, delimiter: []const T) SplitIterator(T, .sequence)
pub fn tokenizeScalar(comptime T: type, buffer: []const T, delimiter: T) TokenIterator(T, .scalar)
pub fn join(allocator: Allocator, separator: []const u8, slices: []const []const u8) Allocator.Error![]u8
pub fn concat(allocator: Allocator, comptime T: type, slices: []const []const T) Allocator.Error![]T
pub fn copyForwards(comptime T: type, dest: []T, source: []const T) void
pub fn copyBackwards(comptime T: type, dest: []T, source: []const T) void
// Argument order changed in 0.17:
// 0.16: containsAtLeastScalar(comptime T, list, minimum: usize, element: T) bool
// 0.17: containsAtLeastScalar(comptime T, list, element: T, minimum: usize) bool
```

Deprecated aliases such as `indexOfScalar` → `findScalar` and `indexOfAny` →
`findAny` remain in both versions; prefer the `find*` names.

## `std.meta`

```zig
pub fn stringToEnum(comptime T: type, str: []const u8) ?T
pub fn tags(comptime T: type) *const [fieldNames(T).len]T
pub fn ArgsTuple(comptime Function: type) type

// 0.16:
pub fn fieldNames(comptime T: type) *const [fields(T).len][:0]const u8
pub fn declarations(comptime T: type) []const Type.Declaration
// 0.17:
pub fn fieldNames(comptime T: type) []const [:0]const u8
pub fn fieldTypes(comptime T: type) []const type
pub fn declarations(comptime T: type) []const [:0]const u8
pub fn BackingInt(comptime T: type) type
```

`std.meta.fields` is not public in 0.16/0.17; use `@typeInfo(T).@"struct"`
with `.fields` (0.16) or `.field_names`/`.field_types`/`.field_attrs` (0.17).

## `std.heap`

```zig
pub const page_allocator: Allocator
pub const smp_allocator: Allocator

pub const ArenaAllocator = struct {
    pub fn init(child_allocator: Allocator) ArenaAllocator
    pub fn deinit(self: *ArenaAllocator) void
    pub fn allocator(self: *ArenaAllocator) Allocator
};
pub const FixedBufferAllocator = struct {
    pub fn init(buffer: []u8) FixedBufferAllocator
    pub fn deinit(self: *FixedBufferAllocator) void
    pub fn allocator(self: *FixedBufferAllocator) Allocator
};

// 0.16 and 0.17 (deprecated in 0.17):
pub const DebugAllocator = @import("heap/debug_allocator.zig").DebugAllocator;
// var da: std.heap.DebugAllocator(.{}) = .init;
// defer _ = da.deinit(); // returns std.heap.Check

// 0.17 only:
pub const SafeAllocator = @import("heap/SafeAllocator.zig");
// var safe: std.heap.SafeAllocator = .init(backing, .{});
// defer _ = safe.deinit(); // returns usize leak count
pub const BufferFirstAllocator = @import("heap/BufferFirstAllocator.zig");
// pub fn init(buffer: []u8, fallback_allocator: Allocator) BufferFirstAllocator
// pub fn allocator(self: *BufferFirstAllocator) Allocator

// 0.16 only:
pub fn stackFallback(comptime size: usize, fallback_allocator: Allocator) StackFallbackAllocator(size)
```

`MemoryPool` is in `std.heap.memory_pool` (`.Aligned`, `.Extra` in both;
`.AlignedManaged`/`.ExtraManaged` are removed in 0.17).

## `std.fmt`

```zig
pub fn bufPrint(buf: []u8, comptime fmt: []const u8, args: anytype) BufPrintError![]u8
pub fn allocPrint(gpa: Allocator, comptime fmt: []const u8, args: anytype) Allocator.Error![]u8
pub fn parseInt(comptime T: type, buf: []const u8, base: u8) ParseIntError!T
pub fn bytesToHex(input: anytype, case: Case) [input.len * 2]u8
pub fn hex(x: anytype) [@typeInfo(@TypeOf(x)).int.bits / 4]u8 // 0.17; 0.16 uses @sizeOf*2
```

`allocPrint` is deprecated in 0.17 in favor of `allocator.print(...)` but
remains callable. In 0.17 `std.fmt.hex` returns an array sized by the
integer's bit width (`@typeInfo(@TypeOf(x)).int.bits / 4`); in 0.16 it is
`@sizeOf(@TypeOf(x)) * 2`.

## `std.testing`

```zig
pub const allocator: Allocator
pub const io: Io // valid only in tests
pub inline fn expectEqual(expected: anytype, actual: anytype) !void
pub fn expectError(expected_error: anyerror, actual_error_union: anytype) !void
pub fn expect(ok: bool) !void
pub fn expectFmt(expected: []const u8, comptime template: []const u8, args: anytype) !void
pub fn expectEqualStrings(expected: []const u8, actual: []const u8) !void
pub fn expectEqualSlices(comptime T: type, expected: []const T, actual: []const T) !void
pub fn tmpDir(opts: Io.Dir.OpenOptions) TmpDir
```

## Crypto Key Signatures

See `07-stdlib-crypto.md` for full verified examples. Summary:

```zig
std.crypto.aead.aes_gcm.Aes256Gcm.encrypt(c, tag_ptr, m, ad, npub, key)
std.crypto.aead.aes_gcm.Aes256Gcm.decrypt(m, c, tag, ad, npub, key) AuthenticationError!void
std.crypto.hash.sha2.Sha256.hash(msg, out: *[32]u8, options)
std.crypto.auth.hmac.sha2.HmacSha256.create(out: *[32]u8, msg, key) void
std.crypto.kdf.hkdf.HkdfSha256.extract(salt, ikm) [32]u8
std.crypto.kdf.hkdf.HkdfSha256.expand(out: []u8, ctx, prk) void
std.crypto.pwhash.pbkdf2(dk: []u8, password, salt, rounds: u32, comptime Hmac) !void
std.crypto.pwhash.argon2.kdf(gpa, dk, password, salt, params, mode, io) !void
std.crypto.kem.ml_kem.MLKem768.KeyPair.generate(io)
// public_key.encaps(io) -> EncapsulatedSecret; secret_key.decaps(&ct) !shared
std.crypto.sign.mldsa.MLDSA65.KeyPair.generate(io)
// kp.sign(msg, noise: ?[noise_length]u8) !Signature; sig.verify(msg, kp.public_key) !void
```

No `std.crypto.random`; no `std.crypto.tls` namespace in these versions.
