# Language Reference

Zig language fundamentals for 0.16.0 and 0.17.0, including the `@typeInfo`
layout change between versions.

## Builtins

| Builtin | Purpose | Example |
|---------|---------|---------|
| `@typeInfo(T)` | Type metadata | `@typeInfo(u32).int.signedness` |
| `@typeName(T)` | Type name string | `@typeName(u32)` |
| `@as(T, v)` | Type coercion | `@as(u64, x)` |
| `@intCast(v)` | Integer cast (checked) | `@intCast(big_num)` |
| `@floatCast(v)` | Float cast | `@floatCast(f)` |
| `@bitCast(v)` | Bit reinterpretation (result type inferred) | `const u: u32 = @bitCast(f);` |
| `@truncate(v)` | Truncate integer | `@truncate(big)` |
| `@alignCast(p)` | Raise pointer alignment | `@alignCast(ptr)` |
| `@ptrCast(p)` | Pointer cast | `@ptrCast(raw)` |
| `@volatileCast(p)` | Volatile cast | `@volatileCast(ptr)` |
| `@enumFromInt(v)` | Int → enum (0.16 and 0.17; deprecated in 0.17) | `@enumFromInt(raw)` |
| `@fromBackingInt(v)` | Int → enum (new in 0.17; exact backing int type) | `@fromBackingInt(raw)` |
| `@intFromEnum(e)` | Enum → int (0.16 and 0.17; deprecated in 0.17) | `@intFromEnum(tag)` |
| `@backingInt(e)` | Enum → backing int (new in 0.17) | `@backingInt(tag)` |
| `@intFromPtr(p)` | Pointer → int | `@intFromPtr(ptr)` |
| `@ptrFromInt(i)` | Int → pointer | `@ptrFromInt(addr)` |
| `@fieldParentPtr(name, ptr)` | Recover container pointer from field pointer | `@fieldParentPtr("x", field_ptr)` |
| `@embedFile(path)` | Embed file at comptime | `@embedFile("data.txt")` |
| `@import(name)` | Import module | `@import("std")` |
| `@compileError(msg)` | Compile-time error | `@compileError("unsupported")` |
| `@compileLog(vals...)` | Compile-time debug output | `@compileLog(x)` |
| `@panic(msg)` | Runtime panic | `@panic("unreachable")` |
| `@breakpoint()` | Debug breakpoint | `@breakpoint()` |
| `@returnAddress()` | Return address | `@returnAddress()` |
| `@src()` | Source location | `@src()` |
| `@tagName(e)` | Enum/union tag name | `@tagName(tag)` |
| `@errorName(e)` | Error name | `@errorName(err)` |
| `@unionInit(U, tag, val)` | Initialize tagged union | `@unionInit(MyUnion, .tag, val)` |
| `@call(.auto, fn, args)` | Call function | `@call(.auto, func, .{a, b})` |
| `@hasField(T, name)` | Field existence | `@hasField(MyStruct, "x")` |
| `@hasDecl(T, name)` | Declaration existence | `@hasDecl(MyModule, "foo")` |
| `@sizeOf(T)` | Size in bytes | `@sizeOf(u32)` |
| `@alignOf(T)` | Alignment in bytes | `@alignOf(u32)` |
| `@offsetOf(T, field)` | Field byte offset | `@offsetOf(MyStruct, "x")` |
| `@bitSizeOf(T)` | Size in bits | `@bitSizeOf(u32)` |
| `@minValue(T)` / `@maxValue(T)` | Integer bounds | `@maxValue(u8)` |
| `@splat(x)` | Broadcast scalar to vector | `const v: @Vector(4, f32) = @splat(1.0);` |
| `@reduce(op, vec)` | Vector reduction | `@reduce(.Add, vec)` |
| `@shuffle(E, a, b, mask)` | Vector shuffle | `@shuffle(f32, a, b, [4]i32{0,1,2,3})` |
| `@select(T, pred, a, b)` | Vector select | `@select(f32, mask, a, b)` |
| `@Vector(len, T)` | SIMD vector type | `@Vector(4, f32)` |
| `@Tuple(types)` | Tuple type from a tuple of types | `@Tuple(&.{ u32, bool })` |
| `@inComptime()` | Whether evaluation is in comptime | `if (@inComptime()) ...` |

`@Type` was removed in Zig 0.16.0. Use `@typeInfo`, `@Tuple`, `@Vector`,
`@Struct`, or struct declarations instead.

## `@typeInfo` Structures

Union tag names are lowercase keywords accessed with `@"..."` in **both**
versions: `.@"struct"`, `.@"enum"`, `.@"union"`, `.@"fn"`, `.@"opaque"`.
`.Struct`, `.Enum`, `.Fn` do not exist in either version.

### Zig 0.16.0

```zig
// Pointer
info.Pointer.size
info.Pointer.is_const
info.Pointer.is_volatile
info.Pointer.alignment           // ?usize
info.Pointer.address_space
info.Pointer.child
info.Pointer.is_allowzero
info.Pointer.sentinel_ptr

// Struct
info.Struct.layout
info.Struct.backing_integer     // ?type
info.Struct.fields              // []const StructField (each has .name, .type, .default_value_ptr, ...)
info.Struct.decls               // []const Declaration
info.Struct.is_tuple

// Enum
info.Enum.tag_type              // type
info.Enum.fields                // []const EnumField (.name, .value)
info.Enum.decls
info.Enum.is_exhaustive         // bool

// Union
info.Union.layout
info.Union.tag_type             // ?type
info.Union.fields
info.Union.decls

// Function
info.Fn.calling_convention
info.Fn.is_generic
info.Fn.is_var_args
info.Fn.return_type             // ?type
info.Fn.params                  // []const Param (.is_generic, .is_noalias, .type)

// Error set — optional slice directly
info.error_set                   // ?[]const Error (.name)
```

### Zig 0.17.0

```zig
// Pointer — attributes are nested in .attrs
info.Pointer.size
info.Pointer.attrs.@"const"
info.Pointer.attrs.@"volatile"
info.Pointer.attrs.@"align"
info.Pointer.attrs.@"addrspace"
info.Pointer.attrs.@"allowzero"
info.Pointer.child
info.Pointer.sentinel_ptr

// Struct — parallel flat arrays
info.Struct.is_tuple
info.Struct.layout
info.Struct.backing_integer
info.Struct.field_names         // []const [:0]const u8
info.Struct.field_types         // []const type
info.Struct.field_attrs         // []const FieldAttributes
info.Struct.decl_names          // []const [:0]const u8

// Enum
info.Enum.tag_type
info.Enum.mode                  // .exhaustive | .nonexhaustive
info.Enum.field_names
info.Enum.field_values
info.Enum.decl_names

// Union
info.Union.layout
info.Union.tag_type
info.Union.backing_integer
info.Union.field_names
info.Union.field_types
info.Union.field_attrs
info.Union.decl_names

// Function — attributes are nested in .attrs
info.Fn.attrs.@"callconv"
info.Fn.attrs.varargs
info.Fn.is_generic
info.Fn.return_type
info.Fn.param_types             // []const ?type (null = generic parameter)
info.Fn.param_attrs             // []const ParamAttributes

// Opaque
info.Opaque.decl_names

// Error set — wrapper struct
info.ErrorSet.error_names       // ?[]const [:0]const u8
```

### Version-split examples

```zig
// 0.16 shape
fn fieldCount16(comptime T: type) usize {
    return @typeInfo(T).@"struct".fields.len;
}

// 0.17 shape
fn fieldCount17(comptime T: type) usize {
    return @typeInfo(T).@"struct".field_names.len;
}

// Tags and enum mode
fn isExhaustive17(comptime E: type) bool {
    return @typeInfo(E).@"enum".mode == .exhaustive;
}
```

## Syntax

### Labeled Blocks

```zig
fn labeled(ok: bool) !u32 {
    const result = result: {
        if (!ok) break :result 0;
        break :result 42;
    };
    return result;
}
```

### Labeled Switch

```zig
const E = enum { a, b, c };

fn tagToInt(e: E) u2 {
    return switch (e) {
        inline .a, .b, .c => |tag| @intFromEnum(tag),
    };
}
```

### Packed Structs

```zig
const Flags = packed struct(u8) {
    read: bool = false,
    write: bool = false,
    execute: bool = false,
    reserved: u5 = 0,
};
```

Packed structs cannot contain pointers, slices, or other non-bit-packed types.

### Error Sets

```zig
const MyError = error{ NotFound, PermissionDenied, OutOfMemory };

fn mayFail(ok: bool) MyError!u32 {
    if (!ok) return error.NotFound;
    return 1;
}
```

### Sentinel-Terminated Types

```zig
fn sentinelExamples() void {
    const slice: [:0]const u8 = "hello"; // sentinel-terminated slice
    const arr: [5:0]u8 = "hello".*;      // sentinel-terminated array
    _ = slice;
    _ = arr;
}
```

## Control Flow and Cleanup

```zig
const Resource = struct {
    freed: bool = false,
    fn deinit(r: *@This()) void { r.freed = true; }
    fn init() !@This() { return .{}; }
};

fn createWithCleanup() !Resource {
    var r = try Resource.init();
    errdefer r.deinit(); // runs only when returning an error
    return r;
}

fn alwaysCleanup() !void {
    var r = try Resource.init();
    defer r.deinit(); // always runs
    _ = &r;
}
```

Do not register both `defer` and `errdefer` for the same cleanup on one path,
or the resource will be cleaned up twice on error.

### Inline For and Comptime

```zig
fn fib(comptime n: comptime_int) comptime_int {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}

const fib10 = fib(10); // computed at compile time

fn sumSizes() usize {
    var total: usize = 0;
    inline for (.{ u8, u16, u32 }) |T| total += @sizeOf(T);
    return total;
}
```

## Memory Model

- Allocations take an explicit `std.mem.Allocator` parameter.
- `defer` runs on every exit path; `errdefer` only on error returns.
- There is no garbage collector or runtime reference counting.
- Arena allocators batch allocations and free them on `deinit`.
- Slices are `(pointer, length)` pairs; single-item pointers are `*T`/`*const T`.

## Error Handling

```zig
fn mayFail(ok: bool) error{NotFound}!u32 {
    if (!ok) return error.NotFound;
    return 7;
}

fn errorPattern(ok: bool) u32 {
    // Propagate: use `try mayFail(ok)` in an error-returning function.
    // Catch and handle:
    const value = mayFail(ok) catch |err| switch (err) {
        error.NotFound => 0,
    };
    // Catch and replace:
    const fallback = mayFail(ok) catch 99;
    return value + fallback;
}

fn propagate(ok: bool) !u32 {
    return try mayFail(ok);
}
```
