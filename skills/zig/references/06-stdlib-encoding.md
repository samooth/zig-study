# Encoding Reference

Formatting, JSON, Base64, compression, tar, LEB128, URIs, and Unicode in Zig
0.16.0 and 0.17.0. Where a helper is new or renamed in 0.17 it is called out
explicitly.

## Formatting (`std.fmt`)

```zig
fn formatExample() !void {
    var buf: [100]u8 = undefined;
    const result = try std.fmt.bufPrint(&buf, "x={d}", .{42});
    _ = result;

    std.debug.print("value: {d}, string: {s}\n", .{ 42, "hello" });
    // Common specifiers: {} default, {s} string, {d} decimal, {x}/{X} hex,
    // {o} octal, {b} binary, {e}/{f} float, {d:.2} fixed precision, {c} char.

    // Duration formats with {f}, not {D}:
    var dbuf: [64]u8 = undefined;
    var dw: std.Io.Writer = .fixed(&dbuf);
    try dw.print("{f}", .{std.Io.Duration.fromMilliseconds(1500)});
    _ = dw.buffered();
}
```

`std.fmt.hex(x)` returns an integer-bits/4 byte array. In 0.16 its return
type is a fixed array based on the compile-time integer width; in 0.17 it
uses the same fixed-width convention with updated integer type syntax. Use
`std.fmt.bytesToHex` when you need a fixed-case lowercase/uppercase buffer.

## JSON (`std.json`)

### Parse known types

`parseFromSlice` returns a `Parsed(T)` with `deinit()`; `parsed.value` holds
the result. Use `parseFromSliceLeaky` when you manage lifetime with an arena.

```zig
const Config = struct {
    name: []const u8,
    version: u32,
    tags: []const []const u8,
};

fn parseConfig(gpa: std.mem.Allocator, json_bytes: []const u8) !void {
    const parsed = try std.json.parseFromSlice(Config, gpa, json_bytes, .{});
    defer parsed.deinit();
    const config = parsed.value;
    _ = config;
}
```

### Stringify

In 0.16/0.17 stringify lives under `std.json.Stringify`:
`Stringify.valueAlloc(gpa, value, options)` returns an owned `[]u8`;
`Stringify.value(value, options, &writer)` writes to an `Io.Writer`. There is
no `std.json.stringifyAlloc`/`std.json.stringify`.

```zig
fn stringifyConfig(gpa: std.mem.Allocator) !void {
    const config = Config{ .name = "myapp", .version = 1, .tags = &.{"zig"} };

    const json = try std.json.Stringify.valueAlloc(gpa, config, .{});
    defer gpa.free(json);

    var buf: [256]u8 = undefined;
    var writer: std.Io.Writer = .fixed(&buf);
    try std.json.Stringify.value(config, .{}, &writer);
    _ = writer.buffered();
}
```

### Dynamic parsing

`std.json.Value` is a tagged union. Check the tag, then access the payload
field (`.object`, `.array`, `.string`, etc.); the tag itself is not a
payload capture.

```zig
fn dynamicJson(gpa: std.mem.Allocator, bytes: []const u8) !void {
    const parsed = try std.json.parseFromSlice(std.json.Value, gpa, bytes, .{});
    defer parsed.deinit();

    if (parsed.value == .object) {
        const obj = parsed.value.object;
        if (obj.get("key")) |val| {
            if (val == .string) {
                const s = val.string;
                _ = s;
            }
        }
    }
}
```

## Base64 (`std.base64`)

`std.base64.standard` (and `url_safe`, `*_no_pad`) are `Codecs` values whose
`.Encoder`/`.Decoder` fields are stateful codec structs. Allocate the
destination yourself using `calcSize` / `calcSizeForSlice`.

```zig
fn base64Example(gpa: std.mem.Allocator, data: []const u8) !void {
    const encoder = std.base64.standard.Encoder;
    const encoded_len = encoder.calcSize(data.len);
    const encoded = try gpa.alloc(u8, encoded_len);
    defer gpa.free(encoded);
    const encoded_slice = encoder.encode(encoded, data);

    const decoder = std.base64.standard.Decoder;
    const decoded_len = try decoder.calcSizeForSlice(encoded_slice);
    const decoded = try gpa.alloc(u8, decoded_len);
    defer gpa.free(decoded);
    try decoder.decode(decoded, encoded_slice);
}
```

`Encoder.encode(dest, source) []const u8` returns the written slice, not a
new allocation. `Decoder.decode(dest, source) !void`. Use `encodeWriter` to
stream into an `Io.Writer`; `decoderWithIgnore` handles ignored characters.

## Compression (`std.compress`)

Both decompressors wrap an `*Io.Reader` and expose their output as
`decompress.reader` (an `Io.Reader`), so consumption is done with
`allocRemaining`, `readSliceAll`, etc. Buffers must have the documented
capacity (or pass an empty buffer where the API allows direct mode).

### Gzip / zlib / raw DEFLATE

`std.compress.flate.Decompress.init(input: *Io.Reader, container, buffer)`
requires either an empty buffer or at least `flate.max_window_len` bytes.

```zig
fn inflateExample(gpa: std.mem.Allocator, compressed: []const u8) !void {
    var input: std.Io.Reader = .fixed(compressed);
    var window: [std.compress.flate.max_window_len]u8 = undefined;
    var decomp = std.compress.flate.Decompress.init(&input, .gzip, &window);
    const data = try decomp.reader.allocRemaining(gpa, .limited(1 << 20));
    defer gpa.free(data);
    _ = data;
}
```

### Zstandard

`zstd.Decompress.init(input, buffer, options)` needs capacity for
`options.window_len + zstd.block_size_max` when using an in-memory buffer,
or an empty buffer when streaming directly.

```zig
fn unzstdExample(gpa: std.mem.Allocator, compressed: []const u8) !void {
    var input: std.Io.Reader = .fixed(compressed);
    var window: [std.compress.zstd.default_window_len + std.compress.zstd.block_size_max]u8 = undefined;
    var decomp = std.compress.zstd.Decompress.init(&input, &window, .{});
    const data = try decomp.reader.allocRemaining(gpa, .limited(1 << 20));
    defer gpa.free(data);
    _ = data;
}
```

## Tar (`std.tar`)

There is no `std.tar.reader` function. Construct `std.tar.Iterator` with an
`*Io.Reader` and caller-owned name buffers, then iterate `next()`. For regular
files, read the current file body from `iterator.reader` before calling
`next()` again; `next()` skips unread bytes.

```zig
fn tarReadExample(gpa: std.mem.Allocator, tar_bytes: []const u8) !void {
    var input: std.Io.Reader = .fixed(tar_bytes);
    var name_buf: [std.fs.max_path_bytes]u8 = undefined;
    var link_buf: [std.fs.max_path_bytes]u8 = undefined;
    var iter = std.tar.Iterator.init(&input, .{
        .file_name_buffer = &name_buf,
        .link_name_buffer = &link_buf,
    });

    while (try iter.next()) |file| {
        _ = file.name;
        if (file.kind == .file) {
            const content = try gpa.alloc(u8, file.size);
            defer gpa.free(content);
            try iter.reader.readSliceAll(content);
        }
    }
}
```

Writing uses `std.tar.Writer` with `underlying_writer`, `writeFileBytes` (or
`writeFile` / `writeFileStream` / `writeDir` / `writeLink`), and
`finishPedantically()` to emit the end-of-archive blocks.

```zig
fn tarWriteExample() !void {
    var buf: [1024]u8 = undefined;
    var output: std.Io.Writer = .fixed(&buf);
    var writer: std.tar.Writer = .{ .underlying_writer = &output };
    try writer.writeFileBytes("hello.txt", "hello", .{});
    try writer.finishPedantically();
    _ = output.buffered();
}
```

## LEB128

Use `Io.Reader.takeLeb128(T)` and `Io.Writer.writeUleb128` /
`writeSleb128`. The old `std.leb.readUleb128`/`writeUleb128` free functions
do not exist in 0.16/0.17 (the `std.leb` module keeps fixed/extended slice
helpers).

```zig
fn lebExample() !void {
    var input: std.Io.Reader = .fixed(&.{ 0xe4, 0x8e, 0x26 });
    const value = try input.takeLeb128(u32);

    var buf: [16]u8 = undefined;
    var output: std.Io.Writer = .fixed(&buf);
    try output.writeUleb128(value);
    try output.writeSleb128(@as(i32, -7));
    _ = output.buffered();
}
```

## URI (`std.Uri`)

`std.Uri.parse` returns a struct with `scheme`, optional `user`/`password`/
`host`/`query`, optional `port`, and a `path` `Component`. A `Component` is
`.raw` or `.percent_encoded`; access the payload field directly.

```zig
fn uriFields() !void {
    const uri = try std.Uri.parse("https://example.com/path?q=1");
    const host = uri.host.?.percent_encoded;
    const path = uri.path.percent_encoded;
    const query = if (uri.query) |q| q.percent_encoded else null;
    _ = host;
    _ = path;
    _ = query;
}
```

**0.17.0 addition:** `std.Io.net.HostName.fromUri(uri: std.Uri, buffer:
*[HostName.max_len]u8) FromUriError!HostName` extracts and validates the URI
host into caller-provided storage (0.16 does not have this helper). Use
`HostName.init(bytes)` after extracting host bytes when targeting 0.16.

## Unicode (`std.unicode`)

```zig
fn unicodeExample() !void {
    const cp: u21 = try std.unicode.utf8Decode("€");
    var buf: [4]u8 = undefined;
    const len = try std.unicode.utf8Encode(cp, &buf);
    _ = buf[0..len];

    const need = try std.unicode.utf8ByteSequenceLength(buf[0]);
    _ = need;
    _ = std.unicode.utf8ValidateSlice("hello");
    _ = try std.unicode.utf8CountCodepoints("hello");
}
```

`utf8Decode` accepts a byte slice (`[]const u8`), not a single byte;
`utf8Encode` returns the number of bytes written (up to 4). For validation of
untrusted input prefer `utf8ValidateSlice`.
