# Collections Reference

Data structures in Zig 0.16.0 and 0.17.0. `ArrayList`, unmanaged maps,
queues, treaps, and deques take the allocator on each mutating call; classic
managed hash maps (`StringHashMap`, `AutoHashMap`, `HashMap`) store the
allocator and are initialized with `.init(allocator)`.

## ArrayList (unmanaged)

Use `.empty` (or `.initCapacity(allocator, n)`), pass `gpa` to mutating
methods, and call `deinit(gpa)`.

```zig
fn arrayListExample(gpa: std.mem.Allocator) !void {
    var list: std.ArrayList(u32) = .empty;
    defer list.deinit(gpa);

    try list.append(gpa, 42);
    try list.appendSlice(gpa, &.{ 1, 2, 3 });
    try list.insert(gpa, 0, 99);
    _ = list.orderedRemove(0);
    _ = list.swapRemove(0);

    const item = list.items[0];
    _ = item;

    const owned = try list.toOwnedSlice(gpa);
    defer gpa.free(owned);
}
```

`ArrayList(T){}` and `ArrayListUnmanaged(T)` are not the 0.16/0.17 API.
`list.deinit(gpa)` releases storage; `toOwnedSlice(gpa)` transfers ownership.

## HashMaps

### Managed: `StringHashMap` / `AutoHashMap` / `HashMap`

Managed maps store `allocator`, use `.init(gpa)`, take only key/value on
`put`, and have a zero-argument `deinit()`.

```zig
fn hashMapExample(gpa: std.mem.Allocator) !void {
    var map = std.StringHashMap(u32).init(gpa);
    defer map.deinit();

    try map.put("key", 42);
    if (map.get("key")) |val| { _ = val; }
    if (map.getPtr("key")) |ptr| { ptr.* = 100; }
    _ = map.remove("key");

    var int_map = std.AutoHashMap(u32, bool).init(gpa);
    defer int_map.deinit();
    try int_map.put(42, true);

    var it = map.iterator();
    while (it.next()) |entry| {
        _ = entry.key_ptr.*;
        _ = entry.value_ptr.*;
    }
}
```

`map.get("missing")` returns `null`; `map.getOrPut(gpa, key)` is the
managed-map API for insert-or-get. For `std.HashMap` with a custom context use
`initContext(gpa, ctx)` so the context is initialized.

### Unmanaged: `*HashMapUnmanaged`

Unmanaged maps initialize with `.empty` and take the allocator in every
method.

```zig
fn unmanagedMapExample(gpa: std.mem.Allocator) !void {
    var map: std.StringHashMapUnmanaged(u32) = .empty;
    defer map.deinit(gpa);

    try map.put(gpa, "key", 42);
    if (map.get("key")) |val| { _ = val; }
    _ = map.remove("key");
}
```

### Ordered maps (`ArrayHashMap`)

In 0.16/0.17 the array-backed map is unmanaged. `std.ArrayHashMap` is not a
top-level alias; use `std.StringArrayHashMapUnmanaged`, or
`std.array_hash_map.String` / `.Auto` / `.Custom`.

```zig
fn orderedMapExample(gpa: std.mem.Allocator) !void {
    var map: std.StringArrayHashMapUnmanaged(u32) = .empty;
    defer map.deinit(gpa);

    try map.put(gpa, "key", 42);
    if (map.get("key")) |val| { _ = val; }
    _ = map.orderedRemove("key");
}
```

Insertion order is preserved. `orderedRemove` is O(n); `swapRemove` is O(1)
but changes order.

## MultiArrayList

Struct-of-arrays layout: pass the field name to `items`, and use `get`/`set`
to materialize whole elements.

```zig
fn multiArrayListExample(gpa: std.mem.Allocator) !void {
    const Point = struct { x: u32, y: u32, z: f32 };
    var list: std.MultiArrayList(Point) = .empty;
    defer list.deinit(gpa);

    try list.append(gpa, .{ .x = 1, .y = 2, .z = 3.0 });
    const xs = list.items(.x); // []u32
    _ = xs;
    const p = list.get(0);
    _ = p;
}
```

## Intrusive Linked Lists

`std.SinglyLinkedList` and `std.DoublyLinkedList` are **not generic** in
0.16/0.17. They are intrusive lists: embed `std.SinglyLinkedList.Node` or
`std.DoublyLinkedList.Node` in your own struct, then recover the payload with
`@fieldParentPtr`.

```zig
const SinglyItem = struct {
    data: u32,
    node: std.SinglyLinkedList.Node = .{},
};

fn singlyListExample(gpa: std.mem.Allocator) !void {
    var list: std.SinglyLinkedList = .{};
    var item = try gpa.create(SinglyItem);
    defer gpa.destroy(item);
    item.* = .{ .data = 42 };

    list.prepend(&item.node);
    if (list.popFirst()) |node| {
        const recovered: *SinglyItem = @fieldParentPtr("node", node);
        _ = recovered.data;
    }
}
```

```zig
const DoublyItem = struct {
    data: u32,
    node: std.DoublyLinkedList.Node = .{},
};

fn doublyListExample(gpa: std.mem.Allocator) !void {
    var list: std.DoublyLinkedList = .{};
    var item = try gpa.create(DoublyItem);
    defer gpa.destroy(item);
    item.* = .{ .data = 42 };

    list.append(&item.node);
    _ = list.len();
    if (list.popFirst()) |node| {
        const recovered: *DoublyItem = @fieldParentPtr("node", node);
        _ = recovered.data;
    }
    // 0.17 adds popLast; in 0.16 the same function is named pop.
    // _ = list.popLast();
}
```

## PriorityQueue / PriorityDequeue

Both are unmanaged `.empty` containers; `push` takes `gpa`, `pop`/`peek`
return optionals.

```zig
fn lessThan(_: void, a: u32, b: u32) std.math.Order {
    return std.math.order(a, b);
}

fn priorityQueueExample(gpa: std.mem.Allocator) !void {
    var queue: std.PriorityQueue(u32, void, lessThan) = .empty;
    defer queue.deinit(gpa);
    try queue.push(gpa, 42);
    const min = queue.pop(); // ?u32
    _ = min;

    var dequeue: std.PriorityDequeue(u32, void, lessThan) = .empty;
    defer dequeue.deinit(gpa);
    try dequeue.push(gpa, 42);
    _ = dequeue.popMin();
    _ = dequeue.popMax();
}
```

## Bit Sets

0.17 renames the visible bit-set types while keeping old aliases:

| 0.17 preferred | 0.17 alias | 0.16 name |
|---|---|---|
| `bit_set.Static(N)` | `StaticBitSet(N)` | `StaticBitSet(N)` |
| `bit_set.Dynamic` | `DynamicBitSetUnmanaged` | `DynamicBitSetUnmanaged` |
| `bit_set.DynamicManaged` | `DynamicBitSet` | `DynamicBitSet` |

Static sets use `.empty`/`.full` (there are no static `initEmpty`/`initFull`
helpers in 0.17). Dynamic managed sets use `try DynamicBitSet.initEmpty(gpa,
n)` and `deinit()`; dynamic unmanaged sets take `gpa` in `deinit(gpa)`.

```zig
// 0.16 spelling (the old names remain as deprecated aliases in 0.17)
fn bitSet16(gpa: std.mem.Allocator) !void {
    var bits = std.bit_set.StaticBitSet(64).empty;
    bits.set(5);
    _ = bits.isSet(5);

    var dyn = try std.bit_set.DynamicBitSet.initEmpty(gpa, 128);
    defer dyn.deinit();
    dyn.set(5);

    var dyn_unmanaged = try std.bit_set.DynamicBitSetUnmanaged.initEmpty(gpa, 128);
    defer dyn_unmanaged.deinit(gpa);
    dyn_unmanaged.set(5);
}
```

```zig
// 0.17 preferred spelling
fn bitSet17(gpa: std.mem.Allocator) !void {
    var bits = std.bit_set.Static(64).empty;
    bits.set(5);
    _ = bits.isSet(5);

    var dyn = try std.bit_set.DynamicManaged.initEmpty(gpa, 128);
    defer dyn.deinit();
    dyn.set(5);

    var dyn_unmanaged = try std.bit_set.Dynamic.initEmpty(gpa, 128);
    defer dyn_unmanaged.deinit(gpa);
    dyn_unmanaged.set(5);
}
```

## Treap

`std.Treap(Key, compareFn)` is a randomized search tree. It does not expose
public `insert`/`find` helpers: obtain an `Entry` with `getEntryFor(key)` and
call `entry.set(node)` to insert/replace (`null` deletes). Node payloads are
embedded via `@fieldParentPtr`.

```zig
fn treapExample() void {
    var treap: std.Treap(u32, std.math.order) = .{};
    const Node = std.Treap(u32, std.math.order).Node;
    const Item = struct { value: u32, node: Node };

    var item: Item = .{ .value = 7, .node = undefined };
    var entry = treap.getEntryFor(42);
    entry.set(&item.node);

    var iter = treap.inorderIterator();
    while (iter.next()) |node| {
        const recovered: *Item = @fieldParentPtr("node", node);
        _ = recovered.value;
    }

    var remove = treap.getEntryFor(42);
    remove.set(null);
}
```

## Deque

```zig
fn dequeExample(gpa: std.mem.Allocator) !void {
    var deque: std.Deque(u32) = .empty;
    defer deque.deinit(gpa);

    try deque.pushBack(gpa, 42);
    try deque.pushFront(gpa, 99);
    _ = deque.popBack();
    _ = deque.popFront();
}
```

## StaticStringMap

Compile-time string lookup with `initComptime`; returns `?V`.

```zig
const Command = enum { help, version, build };
const command_map = std.StaticStringMap(Command).initComptime(.{
    .{ "help", .help },
    .{ "version", .version },
    .{ "build", .build },
});

fn staticStringMapExample() void {
    if (command_map.get("help")) |cmd| {
        _ = cmd;
    }
}
```

## EnumMap / EnumSet / EnumArray

These are fixed-size value types (no allocator). `EnumSet` has
`.empty`/`.full`; 0.16 also has `initEmpty()`/`initFull()`. `EnumMap.init`
takes a struct of optional values; `put`/`get` work with optional `V`.
`EnumArray` is allocated inline and always complete.

```zig
const Mode = enum { a, b };

fn enumCollectionsExample() void {
    var map = std.EnumMap(Mode, u32).init(.{ .a = 1 });
    map.put(.b, 2);
    if (map.get(.b)) |v| { _ = v; }

    var set = std.EnumSet(Mode).empty;
    set.insert(.a);
    _ = set.contains(.a);

    var array = std.EnumArray(Mode, u32).initFill(0);
    array.set(.a, 42);
    _ = array.get(.a);
}
```
