# Zig 0.18.0-dev.2032+ce820ab09 — Function Signatures

Source: `<zig-install-dir>/lib/std`  (generated against `0.18.0-dev.2032+ce820ab09`)

## array_hash_map

| Function | Signature |
|----------|-----------|
| `Auto` | `pub fn Auto(comptime K: type, comptime V: type) type` |
| `String` | `pub fn String(comptime V: type) type` |
| `Custom` | `pub fn Custom( comptime K: type, comptime V: type, /// A namespace that provides these two functions: /// * `pub fn hash(self, K) u32` /// * `pub fn eql(self, K, K, usize) bool` /// /// The final `usize` in the `eql` function represents the index of the key /// that's already inside the map. comptime Context: type, /// When `false`, this data structure is biased towards cheap `eql` /// functions and avoids storing each key's hash in the table. Setting /// `store_hash` to `true` incurs more memory cost but limits `eql` to /// being called only once per insertion/deletion (provided there are no /// hash collisions). comptime store_hash: bool, ) type` |
| `init` | `pub fn init(gpa: Allocator, key_list: []const K, value_list: []const V) Oom!Self` |
| `initEnsureCapacity` | `pub fn initEnsureCapacity(gpa: Allocator, expected_count: usize) Oom!Self` |
| `initEnsureCapacityContext` | `pub fn initEnsureCapacityContext(gpa: Allocator, expected_count: usize, ctx: Context) Oom!Self` |
| `reinit` | `pub fn reinit(self: *Self, gpa: Allocator, key_list: []const K, value_list: []const V) Oom!void` |
| `deinit` | `pub fn deinit(self: *Self, gpa: Allocator) void` |
| `lockPointers` | `pub fn lockPointers(self: *Self) void` |
| `unlockPointers` | `pub fn unlockPointers(self: *Self) void` |
| `clearRetainingCapacity` | `pub fn clearRetainingCapacity(self: *Self) void` |
| `clearAndFree` | `pub fn clearAndFree(self: *Self, gpa: Allocator) void` |
| `count` | `pub fn count(self: Self) usize` |
| `keys` | `pub fn keys(self: Self) []K` |
| `values` | `pub fn values(self: Self) []V` |
| `iterator` | `pub fn iterator(self: Self) Iterator` |
| `next` | `pub fn next(it: *Iterator) ?Entry` |
| `reset` | `pub fn reset(it: *Iterator) void` |
| `getOrPut` | `pub fn getOrPut(self: *Self, gpa: Allocator, key: K) Oom!GetOrPutResult` |
| `getOrPutContext` | `pub fn getOrPutContext(self: *Self, gpa: Allocator, key: K, ctx: Context) Oom!GetOrPutResult` |
| `getOrPutAdapted` | `pub fn getOrPutAdapted(self: *Self, gpa: Allocator, key: anytype, key_ctx: anytype) Oom!GetOrPutResult` |
| `getOrPutContextAdapted` | `pub fn getOrPutContextAdapted(self: *Self, gpa: Allocator, key: anytype, key_ctx: anytype, ctx: Context) Oom!GetOrPutResult` |
| `getOrPutBounded` | `pub fn getOrPutBounded(self: *Self, key: K) Oom!GetOrPutResult` |
| `getOrPutBoundedContext` | `pub fn getOrPutBoundedContext(self: *Self, key: K, ctx: Context) Oom!GetOrPutResult` |
| `getOrPutBoundedAdapted` | `pub fn getOrPutBoundedAdapted( self: *Self, key: anytype, key_ctx: anytype, ) Oom!GetOrPutResult` |
| `getOrPutAssumeCapacity` | `pub fn getOrPutAssumeCapacity(self: *Self, key: K) GetOrPutResult` |
| `getOrPutAssumeCapacityContext` | `pub fn getOrPutAssumeCapacityContext(self: *Self, key: K, ctx: Context) GetOrPutResult` |
| `getOrPutAssumeCapacityAdapted` | `pub fn getOrPutAssumeCapacityAdapted(self: *Self, key: anytype, ctx: anytype) GetOrPutResult` |
| `getOrPutValue` | `pub fn getOrPutValue(self: *Self, gpa: Allocator, key: K, value: V) Oom!GetOrPutResult` |
| `getOrPutValueContext` | `pub fn getOrPutValueContext(self: *Self, gpa: Allocator, key: K, value: V, ctx: Context) Oom!GetOrPutResult` |
| `getOrPutValueBounded` | `pub fn getOrPutValueBounded(self: *Self, key: K, value: V) Oom!GetOrPutResult` |
| `getOrPutValueBoundedContext` | `pub fn getOrPutValueBoundedContext(self: *Self, key: K, value: V, ctx: Context) Oom!GetOrPutResult` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(self: *Self, gpa: Allocator, new_capacity: usize) Oom!void` |
| `ensureTotalCapacityContext` | `pub fn ensureTotalCapacityContext(self: *Self, gpa: Allocator, new_capacity: usize, ctx: Context) Oom!void` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity( self: *Self, gpa: Allocator, additional_capacity: usize, ) Oom!void` |
| `ensureUnusedCapacityContext` | `pub fn ensureUnusedCapacityContext( self: *Self, gpa: Allocator, additional_capacity: usize, ctx: Context, ) Oom!void` |
| `capacity` | `pub fn capacity(self: Self) usize` |
| `put` | `pub fn put(self: *Self, gpa: Allocator, key: K, value: V) Oom!void` |
| `putContext` | `pub fn putContext(self: *Self, gpa: Allocator, key: K, value: V, ctx: Context) Oom!void` |
| `putBounded` | `pub fn putBounded(self: *Self, key: K, value: V) Oom!void` |
| `putBoundedContext` | `pub fn putBoundedContext(self: *Self, key: K, value: V, ctx: Context) Oom!void` |
| `putNoClobber` | `pub fn putNoClobber(self: *Self, gpa: Allocator, key: K, value: V) Oom!void` |
| `putNoClobberContext` | `pub fn putNoClobberContext(self: *Self, gpa: Allocator, key: K, value: V, ctx: Context) Oom!void` |
| `putBoundedNoClobber` | `pub fn putBoundedNoClobber(self: *Self, key: K, value: V) Oom!void` |
| `putBoundedNoClobberContext` | `pub fn putBoundedNoClobberContext(self: *Self, key: K, value: V, ctx: Context) Oom!void` |
| `putAssumeCapacity` | `pub fn putAssumeCapacity(self: *Self, key: K, value: V) void` |
| `putAssumeCapacityContext` | `pub fn putAssumeCapacityContext(self: *Self, key: K, value: V, ctx: Context) void` |
| `putAssumeCapacityNoClobber` | `pub fn putAssumeCapacityNoClobber(self: *Self, key: K, value: V) void` |
| `putAssumeCapacityNoClobberContext` | `pub fn putAssumeCapacityNoClobberContext(self: *Self, key: K, value: V, ctx: Context) void` |
| `fetchPut` | `pub fn fetchPut(self: *Self, gpa: Allocator, key: K, value: V) Oom!?KV` |
| `fetchPutContext` | `pub fn fetchPutContext(self: *Self, gpa: Allocator, key: K, value: V, ctx: Context) Oom!?KV` |
| `fetchPutBounded` | `pub fn fetchPutBounded(self: *Self, key: K, value: V) Oom!?KV` |
| `fetchPutBoundedContext` | `pub fn fetchPutBoundedContext(self: *Self, key: K, value: V, ctx: Context) Oom!?KV` |
| `fetchPutAssumeCapacity` | `pub fn fetchPutAssumeCapacity(self: *Self, key: K, value: V) ?KV` |
| `fetchPutAssumeCapacityContext` | `pub fn fetchPutAssumeCapacityContext(self: *Self, key: K, value: V, ctx: Context) ?KV` |
| `getEntry` | `pub fn getEntry(self: Self, key: K) ?Entry` |
| `getEntryContext` | `pub fn getEntryContext(self: Self, key: K, ctx: Context) ?Entry` |
| `getEntryAdapted` | `pub fn getEntryAdapted(self: Self, key: anytype, ctx: anytype) ?Entry` |
| `getIndex` | `pub fn getIndex(self: Self, key: K) ?usize` |
| `getIndexContext` | `pub fn getIndexContext(self: Self, key: K, ctx: Context) ?usize` |
| `getIndexAdapted` | `pub fn getIndexAdapted(self: Self, key: anytype, ctx: anytype) ?usize` |
| `get` | `pub fn get(self: Self, key: K) ?V` |
| `getContext` | `pub fn getContext(self: Self, key: K, ctx: Context) ?V` |
| `getAdapted` | `pub fn getAdapted(self: Self, key: anytype, ctx: anytype) ?V` |
| `getPtr` | `pub fn getPtr(self: Self, key: K) ?*V` |
| `getPtrContext` | `pub fn getPtrContext(self: Self, key: K, ctx: Context) ?*V` |
| `getPtrAdapted` | `pub fn getPtrAdapted(self: Self, key: anytype, ctx: anytype) ?*V` |
| `getKey` | `pub fn getKey(self: Self, key: K) ?K` |
| `getKeyContext` | `pub fn getKeyContext(self: Self, key: K, ctx: Context) ?K` |
| `getKeyAdapted` | `pub fn getKeyAdapted(self: Self, key: anytype, ctx: anytype) ?K` |
| `getKeyPtr` | `pub fn getKeyPtr(self: Self, key: K) ?*K` |
| `getKeyPtrContext` | `pub fn getKeyPtrContext(self: Self, key: K, ctx: Context) ?*K` |
| `getKeyPtrAdapted` | `pub fn getKeyPtrAdapted(self: Self, key: anytype, ctx: anytype) ?*K` |
| `contains` | `pub fn contains(self: Self, key: K) bool` |
| `containsContext` | `pub fn containsContext(self: Self, key: K, ctx: Context) bool` |
| `containsAdapted` | `pub fn containsAdapted(self: Self, key: anytype, ctx: anytype) bool` |
| `fetchSwapRemove` | `pub fn fetchSwapRemove(self: *Self, key: K) ?KV` |
| `fetchSwapRemoveContext` | `pub fn fetchSwapRemoveContext(self: *Self, key: K, ctx: Context) ?KV` |
| `fetchSwapRemoveAdapted` | `pub fn fetchSwapRemoveAdapted(self: *Self, key: anytype, ctx: anytype) ?KV` |
| `fetchSwapRemoveContextAdapted` | `pub fn fetchSwapRemoveContextAdapted(self: *Self, key: anytype, key_ctx: anytype, ctx: Context) ?KV` |
| `fetchOrderedRemove` | `pub fn fetchOrderedRemove(self: *Self, key: K) ?KV` |
| `fetchOrderedRemoveContext` | `pub fn fetchOrderedRemoveContext(self: *Self, key: K, ctx: Context) ?KV` |
| `fetchOrderedRemoveAdapted` | `pub fn fetchOrderedRemoveAdapted(self: *Self, key: anytype, ctx: anytype) ?KV` |
| `fetchOrderedRemoveContextAdapted` | `pub fn fetchOrderedRemoveContextAdapted(self: *Self, key: anytype, key_ctx: anytype, ctx: Context) ?KV` |
| `swapRemove` | `pub fn swapRemove(self: *Self, key: K) bool` |
| `swapRemoveContext` | `pub fn swapRemoveContext(self: *Self, key: K, ctx: Context) bool` |
| `swapRemoveAdapted` | `pub fn swapRemoveAdapted(self: *Self, key: anytype, ctx: anytype) bool` |
| `swapRemoveContextAdapted` | `pub fn swapRemoveContextAdapted(self: *Self, key: anytype, key_ctx: anytype, ctx: Context) bool` |
| `orderedRemove` | `pub fn orderedRemove(self: *Self, key: K) bool` |
| `orderedRemoveContext` | `pub fn orderedRemoveContext(self: *Self, key: K, ctx: Context) bool` |
| `orderedRemoveAdapted` | `pub fn orderedRemoveAdapted(self: *Self, key: anytype, ctx: anytype) bool` |
| `orderedRemoveContextAdapted` | `pub fn orderedRemoveContextAdapted(self: *Self, key: anytype, key_ctx: anytype, ctx: Context) bool` |
| `swapRemoveAt` | `pub fn swapRemoveAt(self: *Self, index: usize) void` |
| `swapRemoveAtContext` | `pub fn swapRemoveAtContext(self: *Self, index: usize, ctx: Context) void` |
| `orderedRemoveAt` | `pub fn orderedRemoveAt(self: *Self, index: usize) void` |
| `orderedRemoveAtContext` | `pub fn orderedRemoveAtContext(self: *Self, index: usize, ctx: Context) void` |
| `orderedRemoveAtMany` | `pub fn orderedRemoveAtMany(self: *Self, gpa: Allocator, sorted_indexes: []const usize) Oom!void` |
| `orderedRemoveAtManyContext` | `pub fn orderedRemoveAtManyContext( self: *Self, gpa: Allocator, sorted_indexes: []const usize, ctx: Context, ) Oom!void` |
| `clone` | `pub fn clone(self: Self, gpa: Allocator) Oom!Self` |
| `cloneContext` | `pub fn cloneContext(self: Self, gpa: Allocator, ctx: Context) Oom!Self` |
| `move` | `pub fn move(self: *Self) Self` |
| `reIndex` | `pub fn reIndex(self: *Self, gpa: Allocator) Oom!void` |
| `reIndexContext` | `pub fn reIndexContext(self: *Self, gpa: Allocator, ctx: Context) Oom!void` |
| `setKey` | `pub fn setKey(self: *Self, index: usize, new_key: K) void` |
| `setKeyContext` | `pub fn setKeyContext(self: *Self, index: usize, new_key: K, ctx: Context) void` |
| `sort` | `pub inline fn sort(self: *Self, sort_ctx: anytype) void` |
| `sortUnstable` | `pub inline fn sortUnstable(self: *Self, sort_ctx: anytype) void` |
| `sortContext` | `pub inline fn sortContext(self: *Self, sort_ctx: anytype, ctx: Context) void` |
| `sortUnstableContext` | `pub inline fn sortUnstableContext(self: *Self, sort_ctx: anytype, ctx: Context) void` |
| `shrinkRetainingCapacity` | `pub fn shrinkRetainingCapacity(self: *Self, new_len: usize) void` |
| `shrinkRetainingCapacityContext` | `pub fn shrinkRetainingCapacityContext(self: *Self, new_len: usize, ctx: Context) void` |
| `shrinkAndFree` | `pub fn shrinkAndFree(self: *Self, gpa: Allocator, new_len: usize) void` |
| `shrinkAndFreeContext` | `pub fn shrinkAndFreeContext(self: *Self, gpa: Allocator, new_len: usize, ctx: Context) void` |
| `pop` | `pub fn pop(self: *Self) ?KV` |
| `popContext` | `pub fn popContext(self: *Self, ctx: Context) ?KV` |
| `hash` | `pub fn hash(self: @This(), s: []const u8) u32` |
| `eql` | `pub fn eql(self: @This(), a: []const u8, b: []const u8, b_index: usize) bool` |
| `eqlString` | `pub fn eqlString(a: []const u8, b: []const u8) bool` |
| `hashString` | `pub fn hashString(s: []const u8) u32` |
| `f` | `pub fn f(allocator: Allocator) !void` |
| `lessThan` | `pub fn lessThan(ctx: @This(), a_index: usize, b_index: usize) bool` |
| `getHashPtrAddrFn` | `pub fn getHashPtrAddrFn(comptime K: type, comptime Context: type) (fn (Context, K) u32)` |
| `getTrivialEqlFn` | `pub fn getTrivialEqlFn(comptime K: type, comptime Context: type) (fn (Context, K, K) bool)` |
| `AutoContext` | `pub fn AutoContext(comptime K: type) type` |
| `getAutoHashFn` | `pub fn getAutoHashFn(comptime K: type, comptime Context: type) (fn (Context, K) u32)` |
| `getAutoEqlFn` | `pub fn getAutoEqlFn(comptime K: type, comptime Context: type) (fn (Context, K, K, usize) bool)` |
| `autoEqlIsCheap` | `pub fn autoEqlIsCheap(comptime K: type) bool` |
| `getAutoHashStratFn` | `pub fn getAutoHashStratFn(comptime K: type, comptime Context: type, comptime strategy: std.hash.Strategy) (fn (Context, K) u32)` |

## array_list

| Function | Signature |
|----------|-----------|
| `Managed` | `pub fn Managed(comptime T: type) type` |
| `AlignedManaged` | `pub fn AlignedManaged(comptime T: type, comptime alignment: ?mem.Alignment) type` |
| `SentinelSlice` | `pub fn SentinelSlice(comptime s: T) type` |
| `init` | `pub fn init(gpa: Allocator) Self` |
| `initCapacity` | `pub fn initCapacity(gpa: Allocator, num: usize) Allocator.Error!Self` |
| `deinit` | `pub fn deinit(self: Self) void` |
| `lockPointers` | `pub fn lockPointers(self: *Self) void` |
| `unlockPointers` | `pub fn unlockPointers(self: *Self) void` |
| `fromOwnedSlice` | `pub fn fromOwnedSlice(gpa: Allocator, slice: Slice) Self` |
| `fromOwnedSliceSentinel` | `pub fn fromOwnedSliceSentinel(gpa: Allocator, comptime sentinel: T, slice: [:sentinel]T) Self` |
| `moveToUnmanaged` | `pub fn moveToUnmanaged(self: *Self) Aligned(T, alignment)` |
| `toOwnedSlice` | `pub fn toOwnedSlice(self: *Self) Allocator.Error!Slice` |
| `toOwnedSliceSentinel` | `pub fn toOwnedSliceSentinel(self: *Self, comptime sentinel: T) Allocator.Error!SentinelSlice(sentinel)` |
| `clone` | `pub fn clone(self: Self) Allocator.Error!Self` |
| `insert` | `pub fn insert(self: *Self, index: usize, item: T) Allocator.Error!void` |
| `insertAssumeCapacity` | `pub fn insertAssumeCapacity(self: *Self, index: usize, item: T) void` |
| `addManyAt` | `pub fn addManyAt(self: *Self, index: usize, count: usize) Allocator.Error![]T` |
| `addManyAtAssumeCapacity` | `pub fn addManyAtAssumeCapacity(self: *Self, index: usize, count: usize) []T` |
| `insertSlice` | `pub fn insertSlice( self: *Self, index: usize, items: []const T, ) Allocator.Error!void` |
| `replaceRange` | `pub fn replaceRange(self: *Self, start: usize, len: usize, new_items: []const T) Allocator.Error!void` |
| `replaceRangeAssumeCapacity` | `pub fn replaceRangeAssumeCapacity(self: *Self, start: usize, len: usize, new_items: []const T) void` |
| `append` | `pub fn append(self: *Self, item: T) Allocator.Error!void` |
| `appendAssumeCapacity` | `pub fn appendAssumeCapacity(self: *Self, item: T) void` |
| `orderedRemove` | `pub fn orderedRemove(self: *Self, i: usize) T` |
| `swapRemove` | `pub fn swapRemove(self: *Self, i: usize) T` |
| `appendSlice` | `pub fn appendSlice(self: *Self, items: []const T) Allocator.Error!void` |
| `appendSliceAssumeCapacity` | `pub fn appendSliceAssumeCapacity(self: *Self, items: []const T) void` |
| `appendUnalignedSlice` | `pub fn appendUnalignedSlice(self: *Self, items: []align(1) const T) Allocator.Error!void` |
| `appendUnalignedSliceAssumeCapacity` | `pub fn appendUnalignedSliceAssumeCapacity(self: *Self, items: []align(1) const T) void` |
| `print` | `pub fn print(self: *Self, comptime fmt: []const u8, args: anytype) error` |
| `appendNTimes` | `pub inline fn appendNTimes(self: *Self, value: T, n: usize) Allocator.Error!void` |
| `appendNTimesAssumeCapacity` | `pub inline fn appendNTimesAssumeCapacity(self: *Self, value: T, n: usize) void` |
| `resize` | `pub fn resize(self: *Self, new_len: usize) Allocator.Error!void` |
| `shrinkAndFree` | `pub fn shrinkAndFree(self: *Self, new_len: usize) void` |
| `shrinkRetainingCapacity` | `pub fn shrinkRetainingCapacity(self: *Self, new_len: usize) void` |
| `clearRetainingCapacity` | `pub fn clearRetainingCapacity(self: *Self) void` |
| `clearAndFree` | `pub fn clearAndFree(self: *Self) void` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(self: *Self, new_capacity: usize) Allocator.Error!void` |
| `ensureTotalCapacityPrecise` | `pub fn ensureTotalCapacityPrecise(self: *Self, new_capacity: usize) Allocator.Error!void` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity(self: *Self, additional_count: usize) Allocator.Error!void` |
| `expandToCapacity` | `pub fn expandToCapacity(self: *Self) void` |
| `addOne` | `pub fn addOne(self: *Self) Allocator.Error!*T` |
| `addOneAssumeCapacity` | `pub fn addOneAssumeCapacity(self: *Self) *T` |
| `addManyAsArray` | `pub fn addManyAsArray(self: *Self, comptime n: usize) Allocator.Error!*[n]T` |
| `addManyAsArrayAssumeCapacity` | `pub fn addManyAsArrayAssumeCapacity(self: *Self, comptime n: usize) *[n]T` |
| `addManyAsSlice` | `pub fn addManyAsSlice(self: *Self, n: usize) Allocator.Error![]T` |
| `addManyAsSliceAssumeCapacity` | `pub fn addManyAsSliceAssumeCapacity(self: *Self, n: usize) []T` |
| `pop` | `pub fn pop(self: *Self) ?T` |
| `allocatedSlice` | `pub fn allocatedSlice(self: Self) Slice` |
| `unusedCapacitySlice` | `pub fn unusedCapacitySlice(self: Self) []T` |
| `getLast` | `pub fn getLast(self: Self) T` |
| `last` | `pub fn last(self: Self) ?T` |
| `lastPtr` | `pub fn lastPtr(self: Self) ?*T` |
| `Aligned` | `pub fn Aligned(comptime T: type, comptime alignment: ?mem.Alignment) type` |
| `SentinelSlice` | `pub fn SentinelSlice(comptime s: T) type` |
| `initCapacity` | `pub fn initCapacity(gpa: Allocator, num: usize) Allocator.Error!Self` |
| `initBuffer` | `pub fn initBuffer(buffer: Slice) Self` |
| `deinit` | `pub fn deinit(self: *Self, gpa: Allocator) void` |
| `lockPointers` | `pub fn lockPointers(self: *Self) void` |
| `unlockPointers` | `pub fn unlockPointers(self: *Self) void` |
| `toManaged` | `pub fn toManaged(self: *Self, gpa: Allocator) AlignedManaged(T, alignment)` |
| `fromOwnedSlice` | `pub fn fromOwnedSlice(slice: Slice) Self` |
| `fromOwnedSliceSentinel` | `pub fn fromOwnedSliceSentinel(comptime sentinel: T, slice: [:sentinel]T) Self` |
| `toOwnedSlice` | `pub fn toOwnedSlice(self: *Self, gpa: Allocator) Allocator.Error!Slice` |
| `toOwnedSliceSentinel` | `pub fn toOwnedSliceSentinel(self: *Self, gpa: Allocator, comptime sentinel: T) Allocator.Error!SentinelSlice(sentinel)` |
| `toOwnedSliceAssert` | `pub fn toOwnedSliceAssert(self: *Self) Slice` |
| `toOwnedSliceSentinelAssert` | `pub fn toOwnedSliceSentinelAssert(self: *Self, comptime sentinel: T) SentinelSlice(sentinel)` |
| `clone` | `pub fn clone(self: Self, gpa: Allocator) Allocator.Error!Self` |
| `insert` | `pub fn insert(self: *Self, gpa: Allocator, index: usize, item: T) Allocator.Error!void` |
| `insertAssumeCapacity` | `pub fn insertAssumeCapacity(self: *Self, index: usize, item: T) void` |
| `insertBounded` | `pub fn insertBounded(self: *Self, i: usize, item: T) error` |
| `addManyAt` | `pub fn addManyAt( self: *Self, gpa: Allocator, index: usize, count: usize, ) Allocator.Error![]T` |
| `addManyAtAssumeCapacity` | `pub fn addManyAtAssumeCapacity(self: *Self, index: usize, count: usize) []T` |
| `addManyAtBounded` | `pub fn addManyAtBounded(self: *Self, index: usize, count: usize) error` |
| `insertSlice` | `pub fn insertSlice( self: *Self, gpa: Allocator, index: usize, items: []const T, ) Allocator.Error!void` |
| `insertSliceAssumeCapacity` | `pub fn insertSliceAssumeCapacity( self: *Self, index: usize, items: []const T, ) void` |
| `insertSliceBounded` | `pub fn insertSliceBounded( self: *Self, index: usize, items: []const T, ) error` |
| `replaceRange` | `pub fn replaceRange( self: *Self, gpa: Allocator, start: usize, len: usize, new_items: []const T, ) Allocator.Error!void` |
| `replaceRangeAssumeCapacity` | `pub fn replaceRangeAssumeCapacity( self: *Self, start: usize, len: usize, new_items: []const T, ) void` |
| `replaceRangeBounded` | `pub fn replaceRangeBounded( self: *Self, start: usize, len: usize, new_items: []const T, ) error` |
| `append` | `pub fn append(self: *Self, gpa: Allocator, item: T) Allocator.Error!void` |
| `appendAssumeCapacity` | `pub fn appendAssumeCapacity(self: *Self, item: T) void` |
| `appendBounded` | `pub fn appendBounded(self: *Self, item: T) error` |
| `orderedRemove` | `pub fn orderedRemove(self: *Self, i: usize) T` |
| `orderedRemoveMany` | `pub fn orderedRemoveMany(self: *Self, sorted_indexes: []const usize) void` |
| `swapRemove` | `pub fn swapRemove(self: *Self, i: usize) T` |
| `appendSlice` | `pub fn appendSlice(self: *Self, gpa: Allocator, items: []const T) Allocator.Error!void` |
| `appendSliceAssumeCapacity` | `pub fn appendSliceAssumeCapacity(self: *Self, items: []const T) void` |
| `appendSliceBounded` | `pub fn appendSliceBounded(self: *Self, items: []const T) error` |
| `appendUnalignedSlice` | `pub fn appendUnalignedSlice(self: *Self, gpa: Allocator, items: []align(1) const T) Allocator.Error!void` |
| `appendUnalignedSliceAssumeCapacity` | `pub fn appendUnalignedSliceAssumeCapacity(self: *Self, items: []align(1) const T) void` |
| `appendUnalignedSliceBounded` | `pub fn appendUnalignedSliceBounded(self: *Self, items: []align(1) const T) error` |
| `print` | `pub fn print(self: *Self, gpa: Allocator, comptime fmt: []const u8, args: anytype) error` |
| `printAssumeCapacity` | `pub fn printAssumeCapacity(self: *Self, comptime fmt: []const u8, args: anytype) void` |
| `printBounded` | `pub fn printBounded(self: *Self, comptime fmt: []const u8, args: anytype) error` |
| `appendNTimes` | `pub inline fn appendNTimes(self: *Self, gpa: Allocator, value: T, n: usize) Allocator.Error!void` |
| `appendNTimesAssumeCapacity` | `pub inline fn appendNTimesAssumeCapacity(self: *Self, value: T, n: usize) void` |
| `appendNTimesBounded` | `pub inline fn appendNTimesBounded(self: *Self, value: T, n: usize) error` |
| `resize` | `pub fn resize(self: *Self, gpa: Allocator, new_len: usize) Allocator.Error!void` |
| `resizeAssumeCapacity` | `pub fn resizeAssumeCapacity(self: *Self, new_len: usize) void` |
| `shrinkAndFree` | `pub fn shrinkAndFree(self: *Self, gpa: Allocator, new_len: usize) void` |
| `shrinkAndFreePrecise` | `pub fn shrinkAndFreePrecise(self: *Self, gpa: Allocator, new_len: usize) Allocator.Error!void` |
| `shrinkToLen` | `pub fn shrinkToLen(self: *Self, gpa: Allocator) Allocator.Error!void` |
| `shrinkToLenSentinel` | `pub fn shrinkToLenSentinel(self: *Self, gpa: Allocator) Allocator.Error!void` |
| `shrinkRetainingCapacity` | `pub fn shrinkRetainingCapacity(self: *Self, new_len: usize) void` |
| `clearRetainingCapacity` | `pub fn clearRetainingCapacity(self: *Self) void` |
| `clearAndFree` | `pub fn clearAndFree(self: *Self, gpa: Allocator) void` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(self: *Self, gpa: Allocator, new_capacity: usize) Allocator.Error!void` |
| `ensureTotalCapacityPrecise` | `pub fn ensureTotalCapacityPrecise(self: *Self, gpa: Allocator, new_capacity: usize) Allocator.Error!void` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity( self: *Self, gpa: Allocator, additional_count: usize, ) Allocator.Error!void` |
| `expandToCapacity` | `pub fn expandToCapacity(self: *Self) void` |
| `addOne` | `pub fn addOne(self: *Self, gpa: Allocator) Allocator.Error!*T` |
| `addOneAssumeCapacity` | `pub fn addOneAssumeCapacity(self: *Self) *T` |
| `addOneBounded` | `pub fn addOneBounded(self: *Self) error` |
| `addManyAsArray` | `pub fn addManyAsArray(self: *Self, gpa: Allocator, comptime n: usize) Allocator.Error!*[n]T` |
| `addManyAsArrayAssumeCapacity` | `pub fn addManyAsArrayAssumeCapacity(self: *Self, comptime n: usize) *[n]T` |
| `addManyAsArrayBounded` | `pub fn addManyAsArrayBounded(self: *Self, comptime n: usize) error` |
| `addManyAsSlice` | `pub fn addManyAsSlice(self: *Self, gpa: Allocator, n: usize) Allocator.Error![]T` |
| `addManyAsSliceAssumeCapacity` | `pub fn addManyAsSliceAssumeCapacity(self: *Self, n: usize) []T` |
| `addManyAsSliceBounded` | `pub fn addManyAsSliceBounded(self: *Self, n: usize) error` |
| `pop` | `pub fn pop(self: *Self) ?T` |
| `allocatedSlice` | `pub fn allocatedSlice(self: Self) Slice` |
| `unusedCapacitySlice` | `pub fn unusedCapacitySlice(self: Self) []T` |
| `getLast` | `pub fn getLast(self: Self) T` |
| `last` | `pub fn last(self: Self) ?T` |
| `lastPtr` | `pub fn lastPtr(self: Self) ?*T` |
| `growCapacity` | `pub fn growCapacity(minimum: usize) usize` |

## ascii

| Function | Signature |
|----------|-----------|
| `isAlphanumeric` | `pub fn isAlphanumeric(c: u8) bool` |
| `isAlphabetic` | `pub fn isAlphabetic(c: u8) bool` |
| `isControl` | `pub fn isControl(c: u8) bool` |
| `isDigit` | `pub fn isDigit(c: u8) bool` |
| `isLower` | `pub fn isLower(c: u8) bool` |
| `isPrint` | `pub fn isPrint(c: u8) bool` |
| `isGraphical` | `pub fn isGraphical(c: u8) bool` |
| `isPunctuation` | `pub fn isPunctuation(c: u8) bool` |
| `isWhitespace` | `pub fn isWhitespace(c: u8) bool` |
| `isUpper` | `pub fn isUpper(c: u8) bool` |
| `isHex` | `pub fn isHex(c: u8) bool` |
| `isAscii` | `pub fn isAscii(c: u8) bool` |
| `toUpper` | `pub fn toUpper(c: u8) u8` |
| `toLower` | `pub fn toLower(c: u8) u8` |
| `lowerString` | `pub fn lowerString(noalias output: []u8, noalias input: []const u8) void` |
| `allocLowerString` | `pub fn allocLowerString(allocator: Allocator, ascii_string: []const u8) Allocator.Error![]u8` |
| `upperString` | `pub fn upperString(noalias output: []u8, noalias input: []const u8) void` |
| `allocUpperString` | `pub fn allocUpperString(allocator: Allocator, ascii_string: []const u8) Allocator.Error![]u8` |
| `eqlIgnoreCase` | `pub fn eqlIgnoreCase(a: []const u8, b: []const u8) bool` |
| `startsWithIgnoreCase` | `pub fn startsWithIgnoreCase(haystack: []const u8, needle: []const u8) bool` |
| `endsWithIgnoreCase` | `pub fn endsWithIgnoreCase(haystack: []const u8, needle: []const u8) bool` |
| `findIgnoreCase` | `pub fn findIgnoreCase(haystack: []const u8, needle: []const u8) ?usize` |
| `findIgnoreCasePos` | `pub fn findIgnoreCasePos(haystack: []const u8, start_index: usize, needle: []const u8) ?usize` |
| `findIgnoreCasePosLinear` | `pub fn findIgnoreCasePosLinear(haystack: []const u8, start_index: usize, needle: []const u8) ?usize` |
| `orderIgnoreCase` | `pub fn orderIgnoreCase(lhs: []const u8, rhs: []const u8) std.math.Order` |
| `orderIgnoreCaseZ` | `pub fn orderIgnoreCaseZ(lhs: [*:0]const u8, rhs: [*:0]const u8) std.math.Order` |
| `boundedOrderIgnoreCaseZ` | `pub fn boundedOrderIgnoreCaseZ(lhs: [*]const u8, rhs: [*]const u8, bound: usize) std.math.Order` |
| `lessThanIgnoreCase` | `pub fn lessThanIgnoreCase(lhs: []const u8, rhs: []const u8) bool` |
| `format` | `pub fn format(se: HexEscape, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `hexEscape` | `pub fn hexEscape(bytes: []const u8, case: std.fmt.Case) HexEscape` |

## atomic

| Function | Signature |
|----------|-----------|
| `Value` | `pub fn Value(comptime T: type) type` |
| `init` | `pub fn init(value: T) Self` |
| `load` | `pub inline fn load(self: *const Self, comptime order: AtomicOrder) T` |
| `store` | `pub inline fn store(self: *Self, value: T, comptime order: AtomicOrder) void` |
| `swap` | `pub inline fn swap(self: *Self, operand: T, comptime order: AtomicOrder) T` |
| `cmpxchgWeak` | `pub inline fn cmpxchgWeak( self: *Self, expected_value: T, new_value: T, comptime success_order: AtomicOrder, comptime fail_order: AtomicOrder, ) ?T` |
| `cmpxchgStrong` | `pub inline fn cmpxchgStrong( self: *Self, expected_value: T, new_value: T, comptime success_order: AtomicOrder, comptime fail_order: AtomicOrder, ) ?T` |
| `fetchAdd` | `pub inline fn fetchAdd(self: *Self, operand: T, comptime order: AtomicOrder) T` |
| `fetchSub` | `pub inline fn fetchSub(self: *Self, operand: T, comptime order: AtomicOrder) T` |
| `fetchMin` | `pub inline fn fetchMin(self: *Self, operand: T, comptime order: AtomicOrder) T` |
| `fetchMax` | `pub inline fn fetchMax(self: *Self, operand: T, comptime order: AtomicOrder) T` |
| `fetchAnd` | `pub inline fn fetchAnd(self: *Self, operand: T, comptime order: AtomicOrder) T` |
| `fetchNand` | `pub inline fn fetchNand(self: *Self, operand: T, comptime order: AtomicOrder) T` |
| `fetchXor` | `pub inline fn fetchXor(self: *Self, operand: T, comptime order: AtomicOrder) T` |
| `fetchOr` | `pub inline fn fetchOr(self: *Self, operand: T, comptime order: AtomicOrder) T` |
| `rmw` | `pub inline fn rmw( self: *Self, comptime op: std.builtin.AtomicRmwOp, operand: T, comptime order: AtomicOrder, ) T` |
| `bitSet` | `pub inline fn bitSet(self: *Self, bit: Bit, comptime order: AtomicOrder) u1` |
| `bitReset` | `pub inline fn bitReset(self: *Self, bit: Bit, comptime order: AtomicOrder) u1` |
| `bitToggle` | `pub inline fn bitToggle(self: *Self, bit: Bit, comptime order: AtomicOrder) u1` |
| `spinLoopHint` | `pub inline fn spinLoopHint() void` |
| `cacheLineForCpu` | `pub fn cacheLineForCpu(cpu: std.Target.Cpu) u16` |
| `tryLock` | `pub fn tryLock(m: *Mutex) bool` |
| `unlock` | `pub fn unlock(m: *Mutex) void` |

## base64

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(alphabet_chars: [64]u8, pad_char: ?u8) Base64Encoder` |
| `calcSize` | `pub fn calcSize(encoder: *const Base64Encoder, source_len: usize) usize` |
| `encodeWriter` | `pub fn encodeWriter(encoder: *const Base64Encoder, dest: *std.Io.Writer, source: []const u8) !void` |
| `encode` | `pub fn encode(encoder: *const Base64Encoder, dest: []u8, source: []const u8) []const u8` |
| `init` | `pub fn init(alphabet_chars: [64]u8, pad_char: ?u8) Base64Decoder` |
| `calcSizeUpperBound` | `pub fn calcSizeUpperBound(decoder: *const Base64Decoder, source_len: usize) Error!usize` |
| `calcSizeForSlice` | `pub fn calcSizeForSlice(decoder: *const Base64Decoder, source: []const u8) Error!usize` |
| `decode` | `pub fn decode(decoder: *const Base64Decoder, dest: []u8, source: []const u8) Error!void` |
| `init` | `pub fn init(alphabet_chars: [64]u8, pad_char: ?u8, ignore_chars: []const u8) Base64DecoderWithIgnore` |
| `calcSizeUpperBound` | `pub fn calcSizeUpperBound(decoder_with_ignore: *const Base64DecoderWithIgnore, source_len: usize) usize` |
| `decode` | `pub fn decode(decoder_with_ignore: *const Base64DecoderWithIgnore, dest: []u8, source: []const u8) Error!usize` |

## bit_set

| Function | Signature |
|----------|-----------|
| `Static` | `pub fn Static(comptime size: usize) type` |
| `Integer` | `pub fn Integer(comptime size: u16) type` |
| `capacity` | `pub inline fn capacity(self: Self) usize` |
| `isSet` | `pub fn isSet(self: Self, index: usize) bool` |
| `count` | `pub fn count(self: Self) usize` |
| `setValue` | `pub fn setValue(self: *Self, index: usize, value: bool) void` |
| `set` | `pub fn set(self: *Self, index: usize) void` |
| `setRangeValue` | `pub fn setRangeValue(self: *Self, range: Range, value: bool) void` |
| `unset` | `pub fn unset(self: *Self, index: usize) void` |
| `toggle` | `pub fn toggle(self: *Self, index: usize) void` |
| `toggleSet` | `pub fn toggleSet(self: *Self, toggles: Self) void` |
| `toggleAll` | `pub fn toggleAll(self: *Self) void` |
| `unsetAll` | `pub fn unsetAll(self: *Self) void` |
| `setAll` | `pub fn setAll(self: *Self) void` |
| `setUnion` | `pub fn setUnion(self: *Self, other: Self) void` |
| `setIntersection` | `pub fn setIntersection(self: *Self, other: Self) void` |
| `findFirstSet` | `pub fn findFirstSet(self: Self) ?usize` |
| `findLastSet` | `pub fn findLastSet(self: Self) ?usize` |
| `toggleFirstSet` | `pub fn toggleFirstSet(self: *Self) ?usize` |
| `eql` | `pub fn eql(self: Self, other: Self) bool` |
| `subsetOf` | `pub fn subsetOf(self: Self, other: Self) bool` |
| `supersetOf` | `pub fn supersetOf(self: Self, other: Self) bool` |
| `complement` | `pub fn complement(self: Self) Self` |
| `unionWith` | `pub fn unionWith(self: Self, other: Self) Self` |
| `intersectWith` | `pub fn intersectWith(self: Self, other: Self) Self` |
| `xorWith` | `pub fn xorWith(self: Self, other: Self) Self` |
| `differenceWith` | `pub fn differenceWith(self: Self, other: Self) Self` |
| `iterator` | `pub fn iterator(self: *const Self, comptime options: IteratorOptions) Iterator(options)` |
| `Iterator` | `pub fn Iterator(comptime options: IteratorOptions) type` |
| `next` | `pub fn next(self: *IterSelf) ?usize` |
| `Array` | `pub fn Array(comptime MaskIntType: type, comptime size: usize) type` |
| `capacity` | `pub inline fn capacity(self: Self) usize` |
| `isSet` | `pub fn isSet(self: Self, index: usize) bool` |
| `count` | `pub fn count(self: Self) usize` |
| `setValue` | `pub fn setValue(self: *Self, index: usize, value: bool) void` |
| `set` | `pub fn set(self: *Self, index: usize) void` |
| `setRangeValue` | `pub fn setRangeValue(self: *Self, range: Range, value: bool) void` |
| `unset` | `pub fn unset(self: *Self, index: usize) void` |
| `toggle` | `pub fn toggle(self: *Self, index: usize) void` |
| `toggleSet` | `pub fn toggleSet(self: *Self, toggles: Self) void` |
| `toggleAll` | `pub fn toggleAll(self: *Self) void` |
| `unsetAll` | `pub fn unsetAll(self: *Self) void` |
| `setAll` | `pub fn setAll(self: *Self) void` |
| `setUnion` | `pub fn setUnion(self: *Self, other: Self) void` |
| `setIntersection` | `pub fn setIntersection(self: *Self, other: Self) void` |
| `findFirstSet` | `pub fn findFirstSet(self: Self) ?usize` |
| `findLastSet` | `pub fn findLastSet(self: Self) ?usize` |
| `toggleFirstSet` | `pub fn toggleFirstSet(self: *Self) ?usize` |
| `eql` | `pub fn eql(self: Self, other: Self) bool` |
| `subsetOf` | `pub fn subsetOf(self: Self, other: Self) bool` |
| `supersetOf` | `pub fn supersetOf(self: Self, other: Self) bool` |
| `complement` | `pub fn complement(self: Self) Self` |
| `unionWith` | `pub fn unionWith(self: Self, other: Self) Self` |
| `intersectWith` | `pub fn intersectWith(self: Self, other: Self) Self` |
| `xorWith` | `pub fn xorWith(self: Self, other: Self) Self` |
| `differenceWith` | `pub fn differenceWith(self: Self, other: Self) Self` |
| `iterator` | `pub fn iterator(self: *const Self, comptime options: IteratorOptions) Iterator(options)` |
| `Iterator` | `pub fn Iterator(comptime options: IteratorOptions) type` |
| `initEmpty` | `pub fn initEmpty(allocator: Allocator, bit_length: usize) !Self` |
| `initFull` | `pub fn initFull(allocator: Allocator, bit_length: usize) !Self` |
| `resize` | `pub fn resize(self: *@This(), allocator: Allocator, new_len: usize, fill: bool) !void` |
| `deinit` | `pub fn deinit(self: *Self, allocator: Allocator) void` |
| `clone` | `pub fn clone(self: *const Self, new_allocator: Allocator) !Self` |
| `capacity` | `pub inline fn capacity(self: Self) usize` |
| `isSet` | `pub fn isSet(self: Self, index: usize) bool` |
| `count` | `pub fn count(self: Self) usize` |
| `setValue` | `pub fn setValue(self: *Self, index: usize, value: bool) void` |
| `set` | `pub fn set(self: *Self, index: usize) void` |
| `setRangeValue` | `pub fn setRangeValue(self: *Self, range: Range, value: bool) void` |
| `unset` | `pub fn unset(self: *Self, index: usize) void` |
| `unsetAll` | `pub fn unsetAll(self: *Self) void` |
| `setAll` | `pub fn setAll(self: *Self) void` |
| `toggle` | `pub fn toggle(self: *Self, index: usize) void` |
| `toggleSet` | `pub fn toggleSet(self: *Self, toggles: Self) void` |
| `toggleAll` | `pub fn toggleAll(self: *Self) void` |
| `setUnion` | `pub fn setUnion(self: *Self, other: Self) void` |
| `setIntersection` | `pub fn setIntersection(self: *Self, other: Self) void` |
| `findFirstSet` | `pub fn findFirstSet(self: Self) ?usize` |
| `findLastSet` | `pub fn findLastSet(self: Self) ?usize` |
| `toggleFirstSet` | `pub fn toggleFirstSet(self: *Self) ?usize` |
| `eql` | `pub fn eql(self: Self, other: Self) bool` |
| `subsetOf` | `pub fn subsetOf(self: Self, other: Self) bool` |
| `supersetOf` | `pub fn supersetOf(self: Self, other: Self) bool` |
| `iterator` | `pub fn iterator(self: *const Self, comptime options: IteratorOptions) Iterator(options)` |
| `Iterator` | `pub fn Iterator(comptime options: IteratorOptions) type` |
| `initEmpty` | `pub fn initEmpty(allocator: Allocator, bit_length: usize) !Self` |
| `initFull` | `pub fn initFull(allocator: Allocator, bit_length: usize) !Self` |
| `resize` | `pub fn resize(self: *@This(), new_len: usize, fill: bool) !void` |
| `deinit` | `pub fn deinit(self: *Self) void` |
| `clone` | `pub fn clone(self: *const Self, new_allocator: Allocator) !Self` |
| `capacity` | `pub inline fn capacity(self: Self) usize` |
| `isSet` | `pub fn isSet(self: Self, index: usize) bool` |
| `count` | `pub fn count(self: Self) usize` |
| `setValue` | `pub fn setValue(self: *Self, index: usize, value: bool) void` |
| `set` | `pub fn set(self: *Self, index: usize) void` |
| `setRangeValue` | `pub fn setRangeValue(self: *Self, range: Range, value: bool) void` |
| `unset` | `pub fn unset(self: *Self, index: usize) void` |
| `toggle` | `pub fn toggle(self: *Self, index: usize) void` |
| `toggleSet` | `pub fn toggleSet(self: *Self, toggles: Self) void` |
| `toggleAll` | `pub fn toggleAll(self: *Self) void` |
| `setUnion` | `pub fn setUnion(self: *Self, other: Self) void` |
| `setIntersection` | `pub fn setIntersection(self: *Self, other: Self) void` |
| `unsetAll` | `pub fn unsetAll(self: *Self) void` |
| `setAll` | `pub fn setAll(self: *Self) void` |
| `findFirstSet` | `pub fn findFirstSet(self: Self) ?usize` |
| `findLastSet` | `pub fn findLastSet(self: Self) ?usize` |
| `toggleFirstSet` | `pub fn toggleFirstSet(self: *Self) ?usize` |
| `eql` | `pub fn eql(self: Self, other: Self) bool` |
| `iterator` | `pub fn iterator(self: *const Self, comptime options: IteratorOptions) Iterator(options)` |
| `next` | `pub fn next(self: *Self) ?usize` |

## BitStack

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(allocator: Allocator) @This()` |
| `deinit` | `pub fn deinit(self: *@This()) void` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(self: *@This(), bit_capacity: usize) Allocator.Error!void` |
| `push` | `pub fn push(self: *@This(), b: u1) Allocator.Error!void` |
| `peek` | `pub fn peek(self: *const @This()) u1` |
| `pop` | `pub fn pop(self: *@This()) u1` |
| `pushWithStateAssumeCapacity` | `pub fn pushWithStateAssumeCapacity(buf: []u8, bit_len: *usize, b: u1) void` |
| `peekWithState` | `pub fn peekWithState(buf: []const u8, bit_len: usize) u1` |
| `popWithState` | `pub fn popWithState(buf: []const u8, bit_len: *usize) u1` |
| `capacity` | `pub fn capacity(self: Unmanaged) usize` |
| `initCapacity` | `pub fn initCapacity(gpa: Allocator, num_bits: usize) Allocator.Error!Unmanaged` |
| `initBuffer` | `pub fn initBuffer(bytes: []u8) Unmanaged` |
| `clone` | `pub fn clone(self: Unmanaged, gpa: Allocator) Allocator.Error!Unmanaged` |
| `deinit` | `pub fn deinit(self: *Unmanaged, gpa: Allocator) void` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(self: *Unmanaged, gpa: Allocator, num_bits: usize) Allocator.Error!void` |
| `ensureTotalCapacityPrecise` | `pub fn ensureTotalCapacityPrecise(self: *Unmanaged, gpa: Allocator, num_bits: usize) Allocator.Error!void` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity(self: *Unmanaged, gpa: Allocator, additional_bits: usize) Allocator.Error!void` |
| `push` | `pub fn push(self: *Unmanaged, gpa: Allocator, bit: u1) Allocator.Error!void` |
| `pushBounded` | `pub fn pushBounded(self: *Unmanaged, bit: u1) error` |
| `pushAssumeCapacity` | `pub fn pushAssumeCapacity(self: *Unmanaged, bit: u1) void` |
| `pop` | `pub fn pop(self: *Unmanaged) ?u1` |
| `peek` | `pub fn peek(self: Unmanaged) ?u1` |
| `pushBounded` | `pub fn pushBounded(bytes: []u8, bit_len: *usize, bit: u1) error` |
| `pushAssumeCapacity` | `pub fn pushAssumeCapacity(bytes: []u8, bit_len: *usize, bit: u1) void` |
| `pop` | `pub fn pop(bytes: []const u8, bit_len: *usize) ?u1` |
| `peek` | `pub fn peek(bytes: []const u8, bit_len: usize) ?u1` |
| `numBitsToNumBytes` | `pub fn numBitsToNumBytes(num_bits: usize) usize` |

## buf_map

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(allocator: Allocator) BufMap` |
| `deinit` | `pub fn deinit(self: *BufMap) void` |
| `putMove` | `pub fn putMove(self: *BufMap, key: []u8, value: []u8) !void` |
| `put` | `pub fn put(self: *BufMap, key: []const u8, value: []const u8) !void` |
| `getPtr` | `pub fn getPtr(self: BufMap, key: []const u8) ?*[]const u8` |
| `get` | `pub fn get(self: BufMap, key: []const u8) ?[]const u8` |
| `remove` | `pub fn remove(self: *BufMap, key: []const u8) void` |
| `count` | `pub fn count(self: BufMap) BufMapHashMap.Size` |
| `iterator` | `pub fn iterator(self: *const BufMap) BufMapHashMap.Iterator` |

## buf_set

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(allocator: Allocator) BufSet` |
| `deinit` | `pub fn deinit(self: *BufSet) void` |
| `insert` | `pub fn insert(self: *BufSet, value: []const u8) !void` |
| `contains` | `pub fn contains(self: BufSet, value: []const u8) bool` |
| `remove` | `pub fn remove(self: *BufSet, value: []const u8) void` |
| `count` | `pub fn count(self: *const BufSet) usize` |
| `iterator` | `pub fn iterator(self: *const BufSet) Iterator` |
| `cloneWithAllocator` | `pub fn cloneWithAllocator(self: *const BufSet, new_allocator: Allocator) Allocator.Error!BufSet` |
| `clone` | `pub fn clone(self: *const BufSet) Allocator.Error!BufSet` |

## Build

| Function | Signature |
|----------|-----------|
| `addGeneratedFile` | `pub fn addGeneratedFile(graph: *Graph, owner: *Step) Configuration.GeneratedFileIndex` |
| `dupeString` | `pub fn dupeString(graph: *const Graph, bytes: []const u8) []const u8` |
| `dupePath` | `pub fn dupePath(graph: *const Graph, bytes: []const u8) []const u8` |
| `dupeStrings` | `pub fn dupeStrings(graph: *const Graph, strings: []const []const u8) []const []const u8` |
| `cwdRelativePath` | `pub fn cwdRelativePath(graph: *Graph, sub_path: []const u8) LazyPath` |
| `path` | `pub fn path(graph: *Graph, base: Configuration.LazyPath.Relative.Base, sub_path: []const u8) LazyPath` |
| `alloc` | `pub fn alloc(graph: *const Graph, comptime T: type, n: usize) []T` |
| `create` | `pub fn create(graph: *const Graph, comptime T: type) *T` |
| `addBytesList` | `pub fn addBytesList(graph: *Graph, bytes_list: []const []const u8) []const Configuration.Bytes` |
| `addBytes` | `pub fn addBytes(graph: *Graph, bytes: []const u8) Configuration.Bytes` |
| `addString` | `pub fn addString(graph: *Graph, bytes: []const u8) Configuration.String` |
| `poisonCache` | `pub fn poisonCache(graph: *Graph) void` |
| `hash` | `pub fn hash(this: @This(), index: u32) u32` |
| `eql` | `pub fn eql(this: @This(), a_index: u32, b_index: u32, _: usize) bool` |
| `hash` | `pub fn hash(_: @This(), k: Package.Instance) u32` |
| `eql` | `pub fn eql(_: @This(), a: Package.Instance, b: Package.Instance, _: usize) bool` |
| `hash` | `pub fn hash(_: @This(), project_id: Package.ProjectId) u32` |
| `eql` | `pub fn eql(this: @This(), a_project_id: Package.ProjectId, b_index: u32, _: usize) bool` |
| `createNamespace` | `pub fn createNamespace(b: *Build) *Build` |
| `addOptions` | `pub fn addOptions(b: *Build) *Step.Options` |
| `addArchive` | `pub fn addArchive(b: *Build, options: Step.Archive.Options) *Step.Archive` |
| `addExecutable` | `pub fn addExecutable(b: *Build, options: ExecutableOptions) *Step.Compile` |
| `addObject` | `pub fn addObject(b: *Build, options: ObjectOptions) *Step.Compile` |
| `addLibrary` | `pub fn addLibrary(b: *Build, options: LibraryOptions) *Step.Compile` |
| `addTest` | `pub fn addTest(b: *Build, options: TestOptions) *Step.Compile` |
| `addModule` | `pub fn addModule(b: *Build, name: []const u8, options: Module.CreateOptions) *Module` |
| `createModule` | `pub fn createModule(b: *Build, options: Module.CreateOptions) *Module` |
| `addSystemCommand` | `pub fn addSystemCommand(b: *Build, argv: []const []const u8) *Step.Run` |
| `addRunArtifact` | `pub fn addRunArtifact(b: *Build, exe: *Step.Compile) *Step.Run` |
| `addRunFile` | `pub fn addRunFile(b: *Build, executable: LazyPath) *Step.Run` |
| `addConfigHeader` | `pub fn addConfigHeader( b: *Build, options: Step.ConfigHeader.Options, values: anytype, ) *Step.ConfigHeader` |
| `dupe` | `pub fn dupe(b: *Build, bytes: []const u8) []const u8` |
| `dupeStrings` | `pub fn dupeStrings(b: *Build, strings: []const []const u8) []const []const u8` |
| `dupePath` | `pub fn dupePath(b: *Build, bytes: []const u8) []const u8` |
| `addWriteFile` | `pub fn addWriteFile(b: *Build, file_path: []const u8, data: []const u8) *Step.WriteFile` |
| `addNamedWriteFiles` | `pub fn addNamedWriteFiles(b: *Build, name: []const u8) *Step.WriteFile` |
| `addNamedLazyPath` | `pub fn addNamedLazyPath(b: *Build, name: []const u8, lp: LazyPath) void` |
| `addTempFiles` | `pub fn addTempFiles(b: *Build) *Step.WriteFile` |
| `addMutateFiles` | `pub fn addMutateFiles(b: *Build, tmp_path: LazyPath) *Step.WriteFile` |
| `addWriteFiles` | `pub fn addWriteFiles(b: *Build) *Step.WriteFile` |
| `addUpdateSourceFiles` | `pub fn addUpdateSourceFiles(b: *Build) *Step.UpdateSourceFiles` |
| `addFail` | `pub fn addFail(b: *Build, error_msg: []const u8) *Step.Fail` |
| `addFmt` | `pub fn addFmt(b: *Build, options: Step.Fmt.Options) *Step.Fmt` |
| `getInstallStep` | `pub fn getInstallStep(b: *Build) *Step` |
| `getUninstallStep` | `pub fn getUninstallStep(b: *Build) *Step` |
| `option` | `pub fn option(b: *Build, comptime T: type, name_raw: []const u8, description_raw: []const u8) ?T` |
| `step` | `pub fn step(b: *Build, name: []const u8, description: []const u8) *Step` |
| `standardOptimizeOption` | `pub fn standardOptimizeOption(b: *Build, options: StandardOptimizeOptionOptions) std.builtin.Optimize` |
| `standardTargetOptions` | `pub fn standardTargetOptions(b: *Build, args: StandardTargetOptionsArgs) ResolvedTarget` |
| `parseTargetQuery` | `pub fn parseTargetQuery(options: std.Target.Query.ParseOptions) error` |
| `standardTargetOptionsQueryOnly` | `pub fn standardTargetOptionsQueryOnly(b: *Build, args: StandardTargetOptionsArgs) Target.Query` |
| `addUserInputOption` | `pub fn addUserInputOption(b: *Build, name: []const u8, value_raw: []const u8) error` |
| `addUserInputFlag` | `pub fn addUserInputFlag(b: *Build, name: []const u8) error` |
| `installArtifact` | `pub fn installArtifact(b: *Build, artifact: *Step.Compile) void` |
| `addInstallArtifact` | `pub fn addInstallArtifact( b: *Build, artifact: *Step.Compile, options: Step.InstallArtifact.Options, ) *Step.InstallArtifact` |
| `installFile` | `pub fn installFile(b: *Build, src_path: []const u8, dest_rel_path: []const u8) void` |
| `installDirectory` | `pub fn installDirectory(b: *Build, options: Step.InstallDir.Options) void` |
| `installBinFile` | `pub fn installBinFile(b: *Build, src_path: []const u8, dest_rel_path: []const u8) void` |
| `installLibFile` | `pub fn installLibFile(b: *Build, src_path: []const u8, dest_rel_path: []const u8) void` |
| `addObjCopy` | `pub fn addObjCopy(b: *Build, source: LazyPath, options: Step.ObjCopy.Options) *Step.ObjCopy` |
| `addInstallFile` | `pub fn addInstallFile(b: *Build, source: LazyPath, dest_rel_path: []const u8) *Step.InstallFile` |
| `addInstallBinFile` | `pub fn addInstallBinFile(b: *Build, source: LazyPath, dest_rel_path: []const u8) *Step.InstallFile` |
| `addInstallLibFile` | `pub fn addInstallLibFile(b: *Build, source: LazyPath, dest_rel_path: []const u8) *Step.InstallFile` |
| `addInstallHeaderFile` | `pub fn addInstallHeaderFile(b: *Build, source: LazyPath, dest_rel_path: []const u8) *Step.InstallFile` |
| `addInstallFileWithDir` | `pub fn addInstallFileWithDir( b: *Build, source: LazyPath, install_dir: InstallDir, dest_rel_path: []const u8, ) *Step.InstallFile` |
| `addInstallDirectory` | `pub fn addInstallDirectory(b: *Build, options: Step.InstallDir.Options) *Step.InstallDir` |
| `addCheckFile` | `pub fn addCheckFile( b: *Build, file_source: LazyPath, options: Step.CheckFile.Options, ) *Step.CheckFile` |
| `path` | `pub fn path(b: *Build, sub_path: []const u8) LazyPath` |
| `pathList` | `pub fn pathList(b: *Build, sub_paths: []const []const u8) []const LazyPath` |
| `pathJoin` | `pub fn pathJoin(b: *Build, paths: []const []const u8) []u8` |
| `pathResolve` | `pub fn pathResolve(b: *Build, paths: []const []const u8) []u8` |
| `fmt` | `pub fn fmt(b: *Build, comptime format: []const u8, args: anytype) []u8` |
| `findProgramLazy` | `pub fn findProgramLazy(b: *Build, options: Step.FindProgram.Options) LazyPath` |
| `findProgram` | `pub fn findProgram(b: *Build, options: FindProgramOptions) ?[]const u8` |
| `runAllowFail` | `pub fn runAllowFail( b: *Build, argv: []const []const u8, exit_code: *u8, stderr_behavior: process.SpawnOptions.StdIo, ) anyerror![]u8` |
| `runFallible` | `pub fn runFallible(b: *Build, argv: []const []const u8, options: RunOptions) RunResult` |
| `run` | `pub fn run(b: *Build, argv: []const []const u8) []u8` |
| `addSearchPrefix` | `pub fn addSearchPrefix(b: *Build, search_prefix: []const u8) void` |
| `artifact` | `pub fn artifact(d: *Dependency, name: []const u8) *Step.Compile` |
| `format` | `pub fn format(cq: CompilationQuery, w: *Io.Writer) Io.Writer.Error!void` |
| `compilation` | `pub fn compilation(d: *Dependency, query: CompilationQuery) *Step.Compile` |
| `module` | `pub fn module(d: *Dependency, name: []const u8) *Module` |
| `namedWriteFiles` | `pub fn namedWriteFiles(d: *Dependency, name: []const u8) *Step.WriteFile` |
| `namedLazyPath` | `pub fn namedLazyPath(d: *Dependency, name: []const u8) LazyPath` |
| `path` | `pub fn path(d: *Dependency, sub_path: []const u8) LazyPath` |
| `lazyDependency` | `pub fn lazyDependency(b: *Build, name: []const u8, args: anytype) ?*Dependency` |
| `declareDependency` | `pub fn declareDependency(b: *Build, name: []const u8) void` |
| `declareDependencyStep` | `pub fn declareDependencyStep(b: *Build, s: *Step, name: []const u8) void` |
| `dependency` | `pub fn dependency(b: *Build, name: []const u8, args: anytype) *Dependency` |
| `dependencyCanonical` | `pub fn dependencyCanonical(b: *Build, name: []const u8, args: anytype) *Dependency` |
| `dependencyStep` | `pub fn dependencyStep(b: *Build, s: *Step, name: []const u8, args: anytype) ?*Dependency` |
| `dependencyStepCanonical` | `pub fn dependencyStepCanonical(b: *Build, s: *Step, name: []const u8, args: anytype) ?*Dependency` |
| `dependencyLazy` | `pub fn dependencyLazy(b: *Build, name: []const u8, args: anytype) error` |
| `dependencyLazyCanonical` | `pub fn dependencyLazyCanonical(b: *Build, name: []const u8, args: anytype) error` |
| `dependencyAdvanced` | `pub fn dependencyAdvanced( b: *Build, name: []const u8, return_address: usize, options: DependencyAdvancedOptions, args: anytype, ) error` |
| `lazyImport` | `pub inline fn lazyImport( b: *Build, /// The build.zig struct of the package importing the dependency. /// When calling this function from the `build` function of a build.zig file's, you normally /// pass `@This()`. comptime asking_build_zig: type, comptime dep_name: []const u8, ) ?type { const build_runner = @import("root"); const deps = build_runner.dependencies; if (asking_build_zig == build_runner.root) { inline for (deps.root_deps) |root_dep| { if (comptime mem.eql(u8, root_dep[0], dep_name)) { const pkg = @field(deps.packages, root_dep[1]); return lazyImportPkg(b, pkg, dep_name); } } @compileError("bad @dependencies source"); } inline for (@typeInfo(deps.packages).@"struct".decl_names) |decl_name| { const pkg = @field(deps.packages, decl_name); if (@hasDecl(pkg, "build_zig") and pkg.build_zig == asking_build_zig) { return lazyImportPkg(b, pkg, decl_name); } } @compileError("bad @dependencies source"); } inline fn lazyImportPkg(b: *Build, comptime pkg: anytype, comptime pkg_hash: []const u8) ?type { // Presence of `available` field indicates laziness. const available = !@hasDecl(pkg, "available") or pkg.available; if (!available) { b.graph.markNeededLazyDep(pkg_hash); return null; } return if (@hasDecl(pkg, "build_zig")) pkg.build_zig else @compileError("dependency " ++ pkg_hash ++ " does not have a build.zig"); } /// Finds an already-configured, matching `Package`, or runs configuration logic for a `Package` /// with a particular set of configuration options and saves it into the cache, and possibly also /// the appropriate `deduplication_table`. /// /// Takes ownership of `package_options`, which may be unsorted. fn instantiatePackage( parent_build: *Build, name: []const u8, entry: Package.Entry, package_options: *Package.Options.Map, canonical: bool, first_return_address: usize, ) *Dependency { const graph = parent_build.graph; const io = graph.io; const arena = graph.arena; const parent_package = parent_build.package; Package.Options.sort(package_options); const child_dep_prefix = std.fmt.allocPrint(arena, "{s}{s}.", .{ parent_package.dep_prefix, name, }) catch @panic("OOM"); const new_package_path = child_dep_prefix[0 .. child_dep_prefix.len - 1]; if (graph.package_instances.get(.{ .pkg_hash = entry.hash, .options = package_options, })) |found_dependency| { return found_dependency; } const versioned: bool = versioned: { const package_hash: Package.Hash = .fromSlice(entry.hash); const project_id = package_hash.projectIdOptional() orelse break :versioned false; var namespace_it: ?*Namespace = parent_build.namespace; while (namespace_it) |ns| : (namespace_it = ns.parent) { const kv = ns.deduplicated_dependencies.getEntryAdapted(project_id, @as(ProjectIdAdapter, .{ .instances = &graph.package_instances, })) orelse continue; const index = kv.key_ptr.*; const found_canonical = kv.value_ptr.*; const found_dependency = graph.package_instances.values()[index]; if (found_canonical) return found_dependency; const found_package_instance = &graph.package_instances.keys()[index]; const found_options = found_package_instance.options; const found_pkg_hash = found_package_instance.pkg_hash; const found_dep_prefix = found_dependency.package.dep_prefix; const old_package_path = found_dep_prefix[0 .. found_dep_prefix.len - 1]; if (!mem.eql(u8, found_pkg_hash, entry.hash)) { log.err("package version conflict: {s} ({s})", .{ found_pkg_hash, old_package_path }); log.err("package version conflict: {s} ({s})", .{ entry.hash, new_package_path }); const found_package_hash: Package.Hash = .fromSlice(found_pkg_hash); const found_version = found_package_hash.version(); const entry_version = package_hash.version(); const suggested_winner = switch (entry_version.order(found_version)) { .lt, .eq => found_pkg_hash, .gt => entry.hash, }; log.info("possible resolution: zig fetch --save {s}", .{suggested_winner}); log.info("possible resolution: in build.zig, use createNamespace", .{}); std.debug.dumpCurrentStackTrace(.{ .first_address = first_return_address }); process.exit(1); } if (!Package.Options.eql(found_options, package_options)) { log.err("package {s} ({s} vs {s}) reinstantiated with non-matching options", .{ found_pkg_hash, old_package_path, new_package_path, }); Package.Options.logDifferences(found_options, package_options); const found_package_hash: Package.Hash = .fromSlice(found_pkg_hash); const found_version = found_package_hash.version(); const entry_version = package_hash.version(); const suggested_winner = switch (entry_version.order(found_version)) { .lt, .eq => found_pkg_hash, .gt => entry.hash, }; log.info("possible resolution: \"zig fetch --save {s}\" and then in build.zig, use dependencyCanonical, dependencyStepCanonical, or dependencyLazyCanonical", .{suggested_winner}); log.info("possible resolution: in build.zig, use createNamespace", .{}); std.debug.dumpCurrentStackTrace(.{ .first_address = first_return_address }); process.exit(1); } return found_dependency; } break :versioned true; }; const dep_root: Cache.Path = .{ .root_dir = .{ .path = entry.build_root, .handle = Io.Dir.cwd().openDir(io, entry.build_root, .{}) catch |err| fatal("failed to open {q}: {t}", .{ entry.build_root, err }), }, }; const child_package = arena.create(Package) catch @panic("OOM"); const child_build = arena.create(Build) catch @panic("OOM"); child_build.* = .{ .graph = graph, .allocator = arena, .package = child_package, .namespace = parent_build.namespace, }; child_package.* = .{ .root = dep_root, .install_tls = .{ .step = .init(.{ .tag = .top_level, .name = "install", .owner = child_build, }), .description = "Copy build artifacts to prefix path", }, .uninstall_tls = .{ .step = .init(.{ .tag = .top_level, .name = "uninstall", .owner = child_build, }), .description = "Remove build artifacts from prefix path", }, .user_input_options = package_options.*, .invalid_user_input = false, .default_step = &child_package.install_tls.step, .top_level_steps = .empty, .dep_prefix = child_dep_prefix, .modules = .empty, .named_writefiles = .empty, .named_lazy_paths = .empty, .pkg_hash = entry.hash, .available_deps = entry.deps, }; child_package.top_level_steps.put(arena, child_package.install_tls.step.name, &child_package.install_tls) catch @panic("OOM"); child_package.top_level_steps.put(arena, child_package.uninstall_tls.step.name, &child_package.uninstall_tls) catch @panic("OOM"); if (entry.run_build) |run_build| { run_build(child_build); if (child_package.validateUserInputDidItFail()) { std.debug.dumpCurrentStackTrace(.{ .first_address = first_return_address }); } } const dep = graph.create(Dependency); dep.* = .{ .package = child_package }; // If this assertion trips, there was a circular dependency. graph.package_instances.putNoClobber(arena, .{ .pkg_hash = entry.hash, .options = &child_package.user_input_options, }, dep) catch @panic("OOM"); if (versioned) { const key: u32 = @intCast(graph.package_instances.count() - 1); parent_build.namespace.deduplicated_dependencies.putContext(arena, key, canonical, .{ .instances = &graph.package_instances, }) catch @panic("OOM"); if (canonical) { // Canonical options should affect children only, not siblings. parent_build.package.pushed_canonical_instances.append(arena, .{ .index = @intCast(parent_build.namespace.deduplicated_dependencies.count() - 1), .namespace = parent_build.namespace, }) catch @panic("OOM"); } } return dep; } /// Build system implementation detail. pub inline fn runPackageScript(b: *Build, comptime build_zig: anytype) void { handleResult(b, build_zig.build(b)); } fn handleResult(b: *Build, result: anyerror!void) void { const graph = b.graph; const p = b.package; result catch |err| switch (err) { error.LazyDependencyNeeded => assert(graph.unlazy_deps.count() != 0), else => { if (p.dep_prefix.len == 0) { log.err("package {q} configuration failed: {t}", .{ p.dep_prefix, err }); } else { log.err("configuration failed: {t}", .{err}); } if (@errorReturnTrace()) |trace| std.debug.dumpErrorReturnTrace(trace); const lazy_count = graph.unlazy_deps.count(); if (lazy_count == 0) process.exit(1); log.info("{d} lazy dependencies detected; fetching and retrying configuration", .{lazy_count}); }, }; // Package instances marked "canonical" lose their canonicalness when they become siblings // rather than parents. for (p.pushed_canonical_instances.items) |*pushed| { pushed.namespace.deduplicated_dependencies.values()[pushed.index] = false; } } // dirnameAllowEmpty is a variant of fs.path.dirname // that allows "" to refer to the root for relative paths. // // For context, dirname("foo") and dirname("") are both null. // However, for relative paths, we want dirname("foo") to be "" // so that we can join it with another path (e.g. build root, cache root, etc.) // // dirname("") should still be null, because we can't go up any further. fn dirnameAllowEmpty(full_path: []const u8) ?[]const u8 { return fs.path.dirname(full_path) orelse { if (fs.path.isAbsolute(full_path) or full_path.len == 0) return null; return ""; }; } test dirnameAllowEmpty { try std.testing.expectEqualStrings( "foo", dirnameAllowEmpty("foo" ++ fs.path.sep_str ++ "bar") orelse @panic("unexpected null"), ); try std.testing.expectEqualStrings( "", dirnameAllowEmpty("foo") orelse @panic("unexpected null"), ); try std.testing.expect(dirnameAllowEmpty("") == null); } /// A reference to an existing or future path. pub const LazyPath = union(enum) { /// A source file path relative to build root. src_path: struct { owner: *std.Build, sub_path: []const u8, }, generated: struct { index: Configuration.GeneratedFileIndex, /// The number of parent directories to go up. /// 0 means the generated file itself. /// 1 means the directory of the generated file. /// 2 means the parent of that directory, and so on. up: usize = 0, /// Applied after `up`. sub_path: []const u8 = "", }, /// Deprecated; call `Graph.cwdRelativePath` instead. cwd_relative: []const u8, dependency: struct { dependency: *Dependency, sub_path: []const u8, }, relative: struct { base: Configuration.LazyPath.Relative.Base, sub_path: []const u8 = "", pub fn eql(a: @This(), b: @This()) bool { return a.base == b.base and mem.eql(u8, a.sub_path, b.sub_path); } }, /// Path to the Zig executable being used to execute "zig build". pub const zig_exe: LazyPath = .{ .relative = .{ .base = .zig_exe } }; /// Path to the "lib/" directory from the Zig installation being used to /// execute "zig build". pub const zig_lib: LazyPath = .{ .relative = .{ .base = .zig_lib } }; /// Path to the project's local cache directory (usually called ".zig-cache"). pub const cache_root: LazyPath = .{ .relative = .{ .base = .local_cache } }; /// Returns a lazy path referring to the directory containing this path. /// /// The dirname is not allowed to escape the logical root for underlying /// path. For example, if the path is relative to the build root, the /// dirname is not allowed to traverse outside of the build root. /// Similarly, if the path is a generated file inside zig-cache, the /// dirname is not allowed to traverse outside of zig-cache. pub fn dirname(lazy_path: LazyPath) LazyPath { return switch (lazy_path) { .src_path => |sp| .{ .src_path = .{ .owner = sp.owner, .sub_path = dirnameAllowEmpty(sp.sub_path) orelse { dumpBadDirnameHelp(null, null, "dirname() attempted to traverse outside the build root\n", .{}) catch {}; @panic("misconfigured build script"); }, } }, .generated => |generated| .{ .generated = if (dirnameAllowEmpty(generated.sub_path)) |sub_dirname| .{ .index = generated.index, .up = generated.up, .sub_path = sub_dirname, } else .{ .index = generated.index, .up = generated.up + 1, .sub_path = "", } }, .cwd_relative => |rel_path| .{ .cwd_relative = dirnameAllowEmpty(rel_path) orelse { // If we get null, it means one of two things: // - rel_path was absolute, and is now root // - rel_path was relative, and is now "" // In either case, the build script tried to go too far // and we should panic. if (fs.path.isAbsolute(rel_path)) { dumpBadDirnameHelp(null, null, \\dirname() attempted to traverse outside the root. \\No more directories left to go up. \\ , .{}) catch {}; @panic("misconfigured build script"); } else { dumpBadDirnameHelp(null, null, \\dirname() attempted to traverse outside the current working directory. \\ , .{}) catch {}; @panic("misconfigured build script"); } }, }, .relative => |r| .{ .relative = .{ .base = r.base, .sub_path = dirnameAllowEmpty(r.sub_path) orelse { dumpBadDirnameHelp(null, null, "dirname() attempted to traverse outside the base path\n", .{}) catch {}; @panic("misconfigured build script"); }, } }, .dependency => |dep| .{ .dependency = .{ .dependency = dep.dependency, .sub_path = dirnameAllowEmpty(dep.sub_path) orelse { dumpBadDirnameHelp(null, null, \\dirname() attempted to traverse outside the dependency root. \\ , .{}) catch {}; @panic("misconfigured build script"); }, } }, }; } pub fn path(lazy_path: LazyPath, b: *Build, sub_path: []const u8) LazyPath { const graph = b.graph; const arena = graph.arena; return lazy_path.join(arena, sub_path) catch @panic("OOM"); } pub fn join(lazy_path: LazyPath, arena: Allocator, sub_path: []const u8) Allocator.Error!LazyPath { return switch (lazy_path) { .src_path => |src| .{ .src_path = .{ .owner = src.owner, .sub_path = try fs.path.resolve(arena, &.{ src.sub_path, sub_path }), } }, .generated => |gen| .{ .generated = .{ .index = gen.index, .up = gen.up, .sub_path = try fs.path.resolve(arena, &.{ gen.sub_path, sub_path }), } }, .cwd_relative => |cwd_relative| .{ .cwd_relative = try fs.path.resolve(arena, &.{ cwd_relative, sub_path }), }, .relative => |r| .{ .relative = .{ .base = r.base, .sub_path = try fs.path.resolve(arena, &.{ r.sub_path, sub_path }), } }, .dependency => |dep| .{ .dependency = .{ .dependency = dep.dependency, .sub_path = try fs.path.resolve(arena, &.{ dep.sub_path, sub_path }), } }, }; } /// Deprecated, use `format` instead. pub fn getDisplayName(lazy_path: LazyPath) []const u8 { return switch (lazy_path) { .src_path => |sp| sp.sub_path, .cwd_relative => |p| p, .generated => "generated", .dependency => "dependency", .relative => |r| @tagName(r.base), }; } pub fn format(lp: LazyPath, w: *Io.Writer) Io.Writer.Error!void { switch (lp) { .src_path => |sp| try w.writeAll(sp.sub_path), .cwd_relative => |p| try w.writeAll(p), .generated => try w.writeAll("generated"), .dependency => try w.writeAll("dependency"), .relative => |r| try w.print("{t} {s}", .{ r.base, r.sub_path }), } } /// Adds dependencies this file source implies to the given step. pub fn addStepDependencies(lazy_path: LazyPath, other_step: *Step) void { switch (lazy_path) { .src_path, .cwd_relative, .relative, .dependency => {}, .generated => |gen| { const graph = other_step.owner.graph; const generated_owner_step = graph.generated_files.items[@backingInt(gen.index)]; other_step.dependOn(generated_owner_step); }, } } /// Copies the slice of paths and all internal strings. /// /// The `graph` parameter is only used for the global arena allocator. pub fn dupeList(lazy_paths: []const LazyPath, graph: *const Graph) []const LazyPath { const arena = graph.arena; const result = graph.alloc(LazyPath, lazy_paths.len); for (result, lazy_paths) |*d, s| d.* = LazyPath.dupe(s, arena); return result; } /// Copies the internal strings. pub fn dupe(lazy_path: LazyPath, arena: Allocator) LazyPath { return switch (lazy_path) { .src_path => |sp| .{ .src_path = .{ .owner = sp.owner, .sub_path = sp.owner.graph.dupePath(sp.sub_path), } }, .cwd_relative => |p| .{ .cwd_relative = Graph.dupePathInner(arena, p) }, .relative => |r| .{ .relative = r }, .generated => |gen| .{ .generated = .{ .index = gen.index, .up = gen.up, .sub_path = Graph.dupePathInner(arena, gen.sub_path), } }, .dependency => |dep| .{ .dependency = .{ .dependency = dep.dependency, .sub_path = Graph.dupePathInner(arena, dep.sub_path), } }, }; } pub fn eql(a: LazyPath, b: LazyPath) bool { if (std.meta.activeTag(a) != b) return false; switch (a) { .src_path => |a_sp| { const b_sp = b.src_path; if (a_sp.owner != b_sp.owner) return false; if (mem.eql(u8, a_sp.sub_path, b_sp.sub_path)) return false; }, .generated => |*a_gen| { const b_gen = &b.generated; if (a_gen.index != b_gen.index) return false; if (a_gen.up != b_gen.up) return false; if (mem.eql(u8, a_gen.sub_path, b_gen.sub_path)) return false; }, .cwd_relative => |a_rel_path| { const b_rel_path = b.cwd_relative; if (!mem.eql(u8, a_rel_path, b_rel_path)) return false; }, .relative => |a_relative| return a_relative.eql(b.relative), .dependency => |a_dep| { const b_dep = b.dependency; if (a_dep.dependency != b_dep.dependency) return false; if (!mem.eql(u8, a_dep.sub_path, b_dep.sub_path)) return false; }, } return true; } pub fn hash(lp: LazyPath, hasher: *std.hash.Wyhash) void { switch (lp) { .src_path => |sp| { hasher.update(sp.owner.package.pkg_hash); hasher.update(sp.sub_path); }, .generated => |gen| { hasher.update(@ptrCast(&gen.index)); hasher.update(@ptrCast(&gen.up)); hasher.update(gen.sub_path); }, .cwd_relative => |rel_path| { hasher.update(rel_path); }, .relative => |r| { hasher.update(@ptrCast(&r.base)); hasher.update(@ptrCast(&r.sub_path)); }, .dependency => |dep| { hasher.update(dep.dependency.package.pkg_hash); hasher.update(dep.sub_path); }, } } }; fn dumpBadDirnameHelp( fail_step: ?*Step, asking_step: ?*Step, comptime msg: []const u8, args: anytype, ) anyerror!void { var stderr = std.debug.lockStderr(&.{}).terminal(); defer std.debug.unlockStderr(); const w = stderr.writer; try w.print(msg, args); if (fail_step) |s| { try stderr.setStyle(.{ .color = .red }); try w.writeAll(" The step was created by this stack trace:\n"); try stderr.setStyle(.reset); s.dump(&stderr); } if (asking_step) |as| { try stderr.setStyle(.{ .color = .red }); try w.print(" The step {q} that is missing a dependency on the above step was created by this stack trace:\n", .{as.name}); try stderr.setStyle(.reset); as.dump(&stderr); } try stderr.setStyle(.{ .color = .red }); try w.writeAll(" Proceeding to panic.\n"); try stderr.setStyle(.reset); } pub const InstallDir = union(enum) { prefix: void, lib: void, bin: void, header: void, /// A path relative to the prefix custom: []const u8, /// Duplicates the install directory including the path if set to custom. pub fn dupe(dir: InstallDir, graph: *const Graph) InstallDir { if (dir == .custom) { return .{ .custom = graph.dupeString(dir.custom) }; } else { return dir; } } }; /// Creates a path leading to a directory inside "tmp" subdirectory of local /// cache which is created on demand and cleaned up by the build runner upon /// success. pub fn tmpPath(b: *Build) LazyPath { const wf = b.addTempFiles(); return wf.getDirectory(); } /// A pair of target query and fully resolved target. /// This type is generally required by build system API that need to be given a /// target. The query is kept because the Zig toolchain needs to know which parts /// of the target are "native". This can apply to the CPU, the OS, or even the ABI. pub const ResolvedTarget = struct { query: Target.Query, result: Target, }; /// Converts a target query into a fully resolved target that can be passed to /// various parts of the API. pub fn resolveTargetQuery(b: *Build, query: Target.Query) ResolvedTarget { if (query.isNative()) { // Hot path. This is faster than querying the native CPU and OS again. return b.graph.host; } const io = b.graph.io; return .{ .query = query, .result = std.zig.resolveTargetQueryOrFatal(io, b.allocator, query), }; } pub fn wantSharedLibSymLinks(target: Target) bool { return target.os.tag != .windows; } pub const SystemIntegrationOptionConfig = struct { /// If left as null, then the default will depend on system_package_mode. default: ?bool = null, }; pub fn systemIntegrationOption( b: *Build, name: []const u8, config: SystemIntegrationOptionConfig, ) bool { const graph = b.graph; const arena = graph.arena; const gop = graph.system_integration_options.getOrPut(arena, name) catch @panic("OOM"); if (gop.found_existing) switch (gop.value_ptr.*) { .user_disabled => { gop.value_ptr.* = .declared_disabled; return false; }, .user_enabled => { gop.value_ptr.* = .declared_enabled; return true; }, .declared_disabled => return false, .declared_enabled => return true, } else { gop.key_ptr.* = graph.dupeString(name); if (config.default orelse graph.system_package_mode) { gop.value_ptr.* = .declared_enabled; return true; } else { gop.value_ptr.* = .declared_disabled; return false; } } } /// Indicates that the build.zig logic depends on a particular file's contents. /// /// The file must exist when this function is called. /// /// If the file is deleted, or has its contents changed, the configure phase /// will be repeated. If the inode or mtime change, but the file contents remain /// the same, it will not cause the configure logic to be repeated. /// /// This is an alternative to `Graph.poisonCache` that avoids making every invocation /// of `zig build` into a cache miss. /// /// Only a subset of `LazyPath` are supported: /// - Relative to cwd /// - Relative to any package root /// - Relative to zig cache or zig installation /// /// If the file would be inside one of the search prefixes, then the dependency /// cannot be tracked; `Graph.poisonCache` must be used instead. pub fn dependOnFileContents(b: *Build, lazy_path: LazyPath) void { validateConfigureDependency(lazy_path); const graph = b.graph; const arena = graph.arena; graph.configure_dependencies.append(arena, .{ .lazy_path = lazy_path.dupe(arena), .is_directory = false, .metadata_only = false, }) catch @panic("OOM"); } /// Indicates that the build.zig logic depends on a particular file's size, /// inode, mtime, and contents. /// /// If the file is created, deleted, has its contents changed, or the inode /// changes, or the mtime changes, the configure phase will be repeated. /// /// This is an alternative to `Graph.poisonCache` that avoids making every invocation /// of `zig build` into a cache miss. /// /// Only a subset of `LazyPath` are supported: /// - Relative to cwd /// - Relative to any package root /// - Relative to zig cache or zig installation /// /// If the file would be inside one of the search prefixes, then the dependency /// cannot be tracked; `Graph.poisonCache` must be used instead. pub fn dependOnFileMetadata(b: *Build, lazy_path: LazyPath) void { validateConfigureDependency(lazy_path); const graph = b.graph; const arena = graph.arena; graph.configure_dependencies.append(arena, .{ .lazy_path = lazy_path.dupe(arena), .is_directory = false, .metadata_only = true, }) catch @panic("OOM"); } /// Indicates that the build.zig logic depends on a particular directory's entries. /// /// The directory must exist when this function is called. /// /// This is an alternative to `Graph.poisonCache` that avoids making every invocation /// of `zig build` into a cache miss. /// /// If any file is created, deleted, or renamed in this directory, leaving the /// directory in a different state than last configuration with respect to /// existence and naming of entries, the configure phase will be repeated. /// /// Only a subset of `LazyPath` are supported: /// - Relative to cwd /// - Relative to any package root /// - Relative to zig cache or zig installation /// /// If the directory would be inside one of the search prefixes, then the dependency /// cannot be tracked; `Graph.poisonCache` must be used instead. /// /// Not recursive. pub fn dependOnDirectoryContents(b: *Build, lazy_path: LazyPath) void { validateConfigureDependency(lazy_path); const graph = b.graph; const arena = graph.arena; graph.configure_dependencies.append(arena, .{ .lazy_path = lazy_path.dupe(arena), .is_directory = true, .metadata_only = false, }) catch @panic("OOM"); } /// Indicates that the build.zig logic depends on a particular directory's last /// modification date. /// /// This is an alternative to `Graph.poisonCache` that avoids making every invocation /// of `zig build` into a cache miss. /// /// If any file is created, deleted, or renamed in this directory, the /// configure phase will be repeated. /// /// Only a subset of `LazyPath` are supported: /// - Relative to cwd /// - Relative to any package root /// - Relative to zig cache or zig installation /// /// If the directory would be inside one of the search prefixes, then the dependency /// cannot be tracked; `Graph.poisonCache` must be used instead. /// /// Not recursive. pub fn dependOnDirectoryMetadata(b: *Build, lazy_path: LazyPath) void { validateConfigureDependency(lazy_path); const graph = b.graph; const arena = graph.arena; graph.configure_dependencies.append(arena, .{ .lazy_path = lazy_path.dupe(arena), .is_directory = true, .metadata_only = true, }) catch @panic("OOM"); } fn validateConfigureDependency(lazy_path: LazyPath) void { switch (lazy_path) { .src_path, .cwd_relative, .dependency => {}, // OK .generated => @panic("configure phase cannot depend on files generated during make phase"), .relative => |relative| switch (relative.base) { .cwd, .build_root, .local_cache, .global_cache, .zig_lib => {}, // OK .zig_exe => if (relative.sub_path.len > 0) @panic("file base cannot have a sub path"), .install_prefix, .install_lib, .install_bin, .install_include, .deployed_prefix, .deployed_lib, .deployed_bin, .deployed_include, => @panic("configure phase cannot depend on files installed during make phase"), .libc_runtimes, => @panic("configure phase cannot depend on directory known only during make phase"), }, } } /// Path to the directory containing build.zig. pub fn root(b: *const Build) Cache.Path { return b.package.root; } pub fn setDefaultStep(b: *Build, new_default_step: *Step) void { b.package.default_step = new_default_step; } test { _ = Cache; _ = Configuration; _ = Configuration; _ = Module; _ = Package; _ = Step; _ = abi; _ = &findProgram; }` |

## Build / abi

| Function | Signature |
|----------|-----------|
| `hash` | `pub fn hash(_: @This(), u: Uid) u32` |
| `eql` | `pub fn eql(_: @This(), a: Uid, b: Uid, _: usize) bool` |
| `fuzzer_init` | `pub extern fn fuzzer_init(cache_dir_path: Slice) void` |
| `fuzzer_coverage` | `pub extern fn fuzzer_coverage() Coverage` |
| `fuzzer_unslide_address` | `pub extern fn fuzzer_unslide_address(addr: usize) usize` |
| `fuzzer_main` | `pub extern fn fuzzer_main( n_tests: u32, seed: u64, limit_kind: LimitKind, amount_or_instance: u64, ) void` |
| `runner_test_run` | `pub extern fn runner_test_run(i: u32) void` |
| `runner_test_name` | `pub extern fn runner_test_name(i: u32) Slice` |
| `runner_start_input_poller` | `pub extern fn runner_start_input_poller() void` |
| `runner_stop_input_poller` | `pub extern fn runner_stop_input_poller() void` |
| `runner_futex_wait` | `pub extern fn runner_futex_wait(*const u32, expected: u32) bool` |
| `runner_futex_wake` | `pub extern fn runner_futex_wake(*const u32, waiters: u32) void` |
| `runner_broadcast_input` | `pub extern fn runner_broadcast_input(test_i: u32, bytes: Slice) void` |
| `fuzzer_receive_input` | `pub extern fn fuzzer_receive_input(test_i: u32, bytes: Slice) bool` |
| `fuzzer_set_test` | `pub extern fn fuzzer_set_test(test_one: TestOne) void` |
| `fuzzer_new_input` | `pub extern fn fuzzer_new_input(bytes: Slice) void` |
| `fuzzer_start_test` | `pub extern fn fuzzer_start_test() void` |
| `fuzzer_int` | `pub extern fn fuzzer_int(uid: Uid, weights: Weights) u64` |
| `fuzzer_eos` | `pub extern fn fuzzer_eos(uid: Uid, weights: Weights) bool` |
| `fuzzer_bytes` | `pub extern fn fuzzer_bytes(uid: Uid, out: MutSlice, weights: Weights) void` |
| `fuzzer_slice` | `pub extern fn fuzzer_slice( uid: Uid, buf: MutSlice, len_weights: Weights, byte_weights: Weights, ) u32` |
| `toSlice` | `pub fn toSlice(s: Slice) []const u8` |
| `fromSlice` | `pub fn fromSlice(s: []const u8) Slice` |
| `toSlice` | `pub fn toSlice(s: MutSlice) []u8` |
| `fromSlice` | `pub fn fromSlice(s: []u8) MutSlice` |
| `toSlice` | `pub fn toSlice(s: Weights) []const Weight` |
| `fromSlice` | `pub fn fromSlice(s: []const Weight) Weights` |
| `value` | `pub inline fn value(T: type, x: T, weight: u64) Weight` |
| `rangeAtMost` | `pub inline fn rangeAtMost(T: type, at_least: T, at_most: T, weight: u64) Weight` |
| `rangeLessThan` | `pub inline fn rangeLessThan(T: type, at_least: T, less_than: T, weight: u64) Weight` |
| `headerEnd` | `pub fn headerEnd(header: *const SeenPcsHeader) []const usize` |
| `seenBits` | `pub fn seenBits(header: *const SeenPcsHeader) []const usize` |
| `seenElemsLen` | `pub fn seenElemsLen(pcs_len: usize) usize` |
| `pcAddrs` | `pub fn pcAddrs(header: *const SeenPcsHeader) []const usize` |
| `locsLen` | `pub fn locsLen(hdr: EntryPointHeader) u24` |
| `init` | `pub fn init(locs_len: u24) EntryPointHeader` |

## Build / Cache

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(cache: *Cache) void` |
| `addPrefix` | `pub fn addPrefix(cache: *Cache, directory: Directory) void` |
| `obtain` | `pub fn obtain(cache: *Cache) Manifest` |
| `prefixes` | `pub fn prefixes(cache: *const Cache) []const Directory` |
| `hash` | `pub fn hash(_: Context, key: PrefixedPath) u64` |
| `eql` | `pub fn eql(_: Context, a: PrefixedPath, b: PrefixedPath) bool` |
| `addBytes` | `pub fn addBytes(hh: *HashHelper, bytes: []const u8) void` |
| `addBytesZ` | `pub fn addBytesZ(hh: *HashHelper, bytes: [:0]const u8) void` |
| `addOptionalBytes` | `pub fn addOptionalBytes(hh: *HashHelper, optional_bytes: ?[]const u8) void` |
| `addListOfBytes` | `pub fn addListOfBytes(hh: *HashHelper, list_of_bytes: []const []const u8) void` |
| `addOptionalListOfBytes` | `pub fn addOptionalListOfBytes(hh: *HashHelper, optional_list_of_bytes: ?[]const []const u8) void` |
| `add` | `pub fn add(hh: *HashHelper, x: anytype) void` |
| `addOptional` | `pub fn addOptional(hh: *HashHelper, optional: anytype) void` |
| `peek` | `pub fn peek(hh: HashHelper) [hex_digest_len]u8` |
| `peekBin` | `pub fn peekBin(hh: HashHelper) BinDigest` |
| `final` | `pub fn final(hh: *HashHelper) HexDigest` |
| `oneShot` | `pub fn oneShot(bytes: []const u8) [hex_digest_len]u8` |
| `binToHex` | `pub fn binToHex(bin_digest: BinDigest) HexDigest` |
| `release` | `pub fn release(lock: *Lock, io: Io) void` |
| `populated` | `pub fn populated(p: Populated) @This()` |
| `unwrap` | `pub fn unwrap(this: @This()) Unwrapped` |
| `get` | `pub fn get(this: @This(), all_contents: []const u8) ?[]const u8` |
| `get` | `pub fn get(i: @This(), manifest: *const Manifest) InputPath` |
| `offset` | `pub fn offset(i: @This(), manifest: *const Manifest) File.Offset` |
| `contents` | `pub fn contents(i: @This(), manifest: *const Manifest) []const u8` |
| `getHandle` | `pub fn getHandle(this: @This(), file: *const File) Handle` |
| `fromStat` | `pub fn fromStat(kind: Io.File.Kind) @This()` |
| `get` | `pub fn get(offset: Offset, contents: []u8) *File` |
| `getConst` | `pub fn getConst(offset: Offset, contents: []const u8) *const File` |
| `getFallible` | `pub fn getFallible(offset: Offset, contents: []u8) error` |
| `getFallibleConst` | `pub fn getFallibleConst(offset: Offset, contents: []const u8) error` |
| `flagsAndPath` | `pub fn flagsAndPath(off: File.Offset, contents: []const u8) [:0]const u8` |
| `pathFallible` | `pub fn pathFallible(off: File.Offset, contents: []const u8) error` |
| `path` | `pub fn path(off: File.Offset, contents: []const u8) [:0]const u8` |
| `pathOrDot` | `pub fn pathOrDot(off: File.Offset, contents: []const u8) [:0]const u8` |
| `hash` | `pub fn hash(this: @This(), off: Offset) u32` |
| `eql` | `pub fn eql(this: @This(), a_off: Offset, b_off: Offset, b_index: usize) bool` |
| `sizeOf` | `pub fn sizeOf(path_len: usize) usize` |
| `path` | `pub fn path(fo: FileOp, manifest: *const Manifest) Path` |
| `format` | `pub fn format(this: @This(), w: *Io.Writer) Io.Writer.Error!void` |
| `fmt` | `pub fn fmt(diagnostic: CheckDiagnostic, manifest: *const Manifest) Format` |
| `init` | `pub fn init(other: Io.File.Stat) Stat` |
| `isDirectory` | `pub fn isDirectory(this: @This()) bool` |
| `have` | `pub fn have(this: @This()) bool` |
| `addInputPath` | `pub fn addInputPath(m: *Manifest, path: Path, options: AddInputPathOptions) Allocator.Error!InputPath.Index` |
| `addInputPathOptional` | `pub fn addInputPathOptional(m: *Manifest, opt_path: ?Path, options: AddInputPathOptions) Allocator.Error!void` |
| `addInputDepFile` | `pub fn addInputDepFile(m: *Manifest, path: Path, diagnostic: ?*DepTokenizer.Token) AddInputDepFileError!void` |
| `format` | `pub fn format(this: @This(), w: *Io.Writer) Io.Writer.Error!void` |
| `fmt` | `pub fn fmt(check_result: CheckResult, manifest: *const Manifest) Format` |
| `check` | `pub fn check( man: *Manifest, diag: *CheckDiagnostic, parent_progress_node: std.Progress.Node, ) CheckError!CheckResult` |
| `checkProgressless` | `pub fn checkProgressless(man: *Manifest, diag: *CheckDiagnostic) CheckError!CheckResult` |
| `format` | `pub fn format(this: @This(), w: *Io.Writer) Io.Writer.Error!void` |
| `addDiscoveredPath` | `pub fn addDiscoveredPath(m: *Manifest, options: AddDiscoveredPathOptions) AddDiscoveredPathError!void` |
| `addDiscoveredDepFile` | `pub fn addDiscoveredDepFile( m: *Manifest, path: Path, diagnostic: ?*AddDiscoveredDepFileDiagnostic, ) AddDiscoveredDepFileError!void` |
| `hitDigest` | `pub fn hitDigest(m: *Manifest) BinDigest` |
| `hitDigestHex` | `pub fn hitDigestHex(m: *Manifest) HexDigest` |
| `missDigest` | `pub fn missDigest(m: *Manifest) BinDigest` |
| `missDigestHex` | `pub fn missDigestHex(m: *Manifest) HexDigest` |
| `finalize` | `pub fn finalize(m: *Manifest) !void` |
| `toOwnedLock` | `pub fn toOwnedLock(self: *Manifest) Lock` |
| `deinit` | `pub fn deinit(scf: *SelfContainedFiles, gpa: Allocator) void` |
| `path` | `pub fn path(scf: *const SelfContainedFiles, file_offset: File.Offset) [:0]const u8` |
| `takeFiles` | `pub fn takeFiles(m: *Manifest) SelfContainedFiles` |
| `borrowFiles` | `pub fn borrowFiles(m: *const Manifest) SelfContainedFiles` |
| `deinit` | `pub fn deinit(m: *Manifest) void` |
| `populateFileSystemInputs` | `pub fn populateFileSystemInputs(man: *const Manifest, buf: *std.ArrayList(u8)) Allocator.Error!void` |
| `addDiscoveredManifest` | `pub fn addDiscoveredManifest(m: *Manifest, discovered: *const Manifest, prefix_map: [5]u8) Allocator.Error!void` |
| `lessThan` | `pub fn lessThan(this: @This(), lhs: u32, rhs: u32) bool` |

## Build / Cache / DepTokenizer

| Function | Signature |
|----------|-----------|
| `next` | `pub fn next(self: *Tokenizer) ?Token` |
| `resolve` | `pub fn resolve(self: Token, gpa: Allocator, list: *std.ArrayList(u8)) error` |
| `format` | `pub fn format(token: Token, w: *Io.Writer) Io.Writer.Error!void` |

## Build / Cache / Directory

| Function | Signature |
|----------|-----------|
| `clone` | `pub fn clone(d: Directory, arena: Allocator) Allocator.Error!Directory` |
| `cwd` | `pub fn cwd() Directory` |
| `join` | `pub fn join(self: Directory, allocator: Allocator, paths: []const []const u8) ![]u8` |
| `joinZ` | `pub fn joinZ(self: Directory, allocator: Allocator, paths: []const []const u8) ![:0]u8` |
| `closeAndFree` | `pub fn closeAndFree(self: *Directory, gpa: Allocator, io: Io) void` |
| `format` | `pub fn format(self: Directory, writer: *std.Io.Writer) std.Io.Writer.Error!void` |
| `eql` | `pub fn eql(self: Directory, other: Directory) bool` |

## Build / Cache / Path

| Function | Signature |
|----------|-----------|
| `clone` | `pub fn clone(p: Path, arena: Allocator) Allocator.Error!Path` |
| `cwd` | `pub fn cwd() Path` |
| `initCwd` | `pub fn initCwd(sub_path: []const u8) Path` |
| `join` | `pub fn join(p: Path, arena: Allocator, sub_path: []const u8) Allocator.Error!Path` |
| `resolvePosix` | `pub fn resolvePosix(p: Path, arena: Allocator, sub_path: []const u8) Allocator.Error!Path` |
| `joinString` | `pub fn joinString(p: Path, gpa: Allocator, sub_path: []const u8) Allocator.Error![]u8` |
| `joinStringZ` | `pub fn joinStringZ(p: Path, gpa: Allocator, sub_path: []const u8) Allocator.Error![:0]u8` |
| `openFile` | `pub fn openFile(p: Path, io: Io, sub_path: []const u8, flags: Io.Dir.OpenFileOptions) !Io.File` |
| `openDir` | `pub fn openDir( p: Path, io: Io, sub_path: []const u8, args: Io.Dir.OpenOptions, ) Io.Dir.OpenError!Io.Dir` |
| `createDirPathOpen` | `pub fn createDirPathOpen(p: Path, io: Io, sub_path: []const u8, opts: Io.Dir.CreateDirPathOpenOptions) !Io.Dir` |
| `statFile` | `pub fn statFile(p: Path, io: Io, sub_path: []const u8) !Io.Dir.Stat` |
| `atomicFile` | `pub fn atomicFile( p: Path, io: Io, sub_path: []const u8, options: Io.Dir.CreateFileAtomicOptions, buf: *[Io.Dir.max_path_bytes]u8, ) !Io.File.Atomic` |
| `access` | `pub fn access(p: Path, io: Io, sub_path: []const u8, flags: Io.Dir.AccessOptions) !void` |
| `createDirPath` | `pub fn createDirPath(p: Path, io: Io, sub_path: []const u8) !void` |
| `toString` | `pub fn toString(p: Path, allocator: Allocator) Allocator.Error![]u8` |
| `toStringZ` | `pub fn toStringZ(p: Path, allocator: Allocator) Allocator.Error![:0]u8` |
| `fmtEscapeString` | `pub fn fmtEscapeString(path: Path) std.fmt.Alt(Path, formatEscapeString)` |
| `formatEscapeString` | `pub fn formatEscapeString(path: Path, writer: *Io.Writer) Io.Writer.Error!void` |
| `fmtEscapeChar` | `pub fn fmtEscapeChar(path: Path) std.fmt.Alt(Path, formatEscapeChar)` |
| `formatEscapeChar` | `pub fn formatEscapeChar(path: Path, writer: *Io.Writer) Io.Writer.Error!void` |
| `format` | `pub fn format(self: Path, writer: *Io.Writer) Io.Writer.Error!void` |
| `eql` | `pub fn eql(self: Path, other: Path) bool` |
| `subPathOpt` | `pub fn subPathOpt(self: Path) ?[]const u8` |
| `subPathOrDot` | `pub fn subPathOrDot(self: Path) []const u8` |
| `stem` | `pub fn stem(p: Path) []const u8` |
| `dirname` | `pub fn dirname(p: Path) ?Path` |
| `basename` | `pub fn basename(p: Path) []const u8` |
| `hash` | `pub fn hash(self: TableAdapter, a: Cache.Path) u32` |
| `eql` | `pub fn eql(self: TableAdapter, a: Cache.Path, b: Cache.Path, b_index: usize) bool` |

## Build / Configuration

| Function | Signature |
|----------|-----------|
| `eql` | `pub fn eql(ctx: @This(), a: ExtraSlice, b: ExtraSlice) bool` |
| `hash` | `pub fn hash(ctx: @This(), key: ExtraSlice) u64` |
| `eql` | `pub fn eql(ctx: @This(), a: TargetQuery.Index, b: TargetQuery.Index) bool` |
| `hash` | `pub fn hash(ctx: @This(), key: TargetQuery.Index) u64` |
| `eql` | `pub fn eql(_: @This(), a: String, b: String) bool` |
| `hash` | `pub fn hash(ctx: @This(), key: String) u64` |
| `eql` | `pub fn eql(ctx: @This(), a: []const u8, b: String) bool` |
| `hash` | `pub fn hash(_: @This(), adapted_key: []const u8) u64` |
| `init` | `pub fn init(gpa: Allocator) Wip` |
| `deinit` | `pub fn deinit(wip: *Wip) void` |
| `write` | `pub fn write(wip: *Wip, w: *Io.Writer, static: Static) Io.Writer.Error!void` |
| `addString` | `pub fn addString(wip: *Wip, bytes: []const u8) Allocator.Error!String` |
| `addOptionalString` | `pub fn addOptionalString(wip: *Wip, bytes: ?[]const u8) Allocator.Error!OptionalString` |
| `addStringList` | `pub fn addStringList(wip: *Wip, list: []const []const u8) Allocator.Error!StringList` |
| `addStringListInterned` | `pub fn addStringListInterned(wip: *Wip, list: []const String) Allocator.Error!StringList` |
| `addBytes` | `pub fn addBytes(wip: *Wip, bytes: []const u8) Allocator.Error!Bytes` |
| `addSemVer` | `pub fn addSemVer(wip: *Wip, sv: std.SemanticVersion) Allocator.Error!String` |
| `addTargetQuery` | `pub fn addTargetQuery(wip: *Wip, q: *const std.Target.Query) !TargetQuery.OptionalIndex` |
| `addTarget` | `pub fn addTarget(wip: *Wip, t: std.Target) !TargetQuery.Index` |
| `addExtra` | `pub fn addExtra(wip: *Wip, comptime T: type, v: T) Allocator.Error!T.Index` |
| `addExtraErased` | `pub fn addExtraErased(wip: *Wip, comptime T: type, v: T) Allocator.Error!u32` |
| `addDeduped` | `pub fn addDeduped(wip: *Wip, comptime T: type, v: T) Allocator.Error!T.Index` |
| `addExtraReserved` | `pub fn addExtraReserved(wip: *Wip, comptime T: type, v: T) T.Index` |
| `addExtraReservedErased` | `pub fn addExtraReservedErased(wip: *Wip, comptime T: type, v: T) u32` |
| `addGeneratedFile` | `pub fn addGeneratedFile(wip: *Wip) GeneratedFileIndex` |
| `stringSlice` | `pub fn stringSlice(wip: *const Wip, s: String) [:0]const u8` |
| `ptr` | `pub fn ptr(i: Index, c: *const Configuration) *const Step` |
| `unwrap` | `pub fn unwrap(this: @This()) ?Index` |
| `ptr` | `pub fn ptr(i: @This(), c: *const Configuration) ?*const Step` |
| `init` | `pub fn init(lto: ?std.zig.LtoMode) Lto` |
| `init` | `pub fn init(build_id: ?std.zig.BuildId) BuildId` |
| `unwrap` | `pub fn unwrap(this: @This(), hexstring: ?String, c: *const Configuration) ?std.zig.BuildId` |
| `init` | `pub fn init(wasi_exec_model: ?std.builtin.WasiExecModel) WasiExecModel` |
| `init` | `pub fn init(link_mode: ?std.builtin.LinkMode) Linkage` |
| `unwrap` | `pub fn unwrap(this: @This()) ?std.builtin.LinkMode` |
| `isTest` | `pub fn isTest(kind: Kind) bool` |
| `toOutputMode` | `pub fn toOutputMode(kind: Kind) std.builtin.OutputMode` |
| `init` | `pub fn init(subsystem: ?std.zig.Subsystem) Subsystem` |
| `isDynamicLibrary` | `pub fn isDynamicLibrary(compile: *const Compile) bool` |
| `isStaticLibrary` | `pub fn isStaticLibrary(compile: *const Compile) bool` |
| `producesImplib` | `pub fn producesImplib(compile: *const Compile, c: *const Configuration) bool` |
| `isDll` | `pub fn isDll(compile: *const Compile, c: *const Configuration) bool` |
| `rootModuleTarget` | `pub fn rootModuleTarget(compile: *const Compile, c: *const Configuration) TargetQuery` |
| `init` | `pub fn init(s: std.Build.Step.ConfigHeader.Style) Style` |
| `unpack` | `pub fn unpack(this: @This(), c: *const Configuration) Unpacked` |
| `initSigned` | `pub fn initSigned(x: i64) @This()` |
| `init` | `pub fn init(f: ?std.Build.Step.ObjCopy.Format) @This()` |
| `flags` | `pub fn flags(s: *const Step, c: *const Configuration) Flags` |
| `toBytes` | `pub fn toBytes(mr: MaxRss) u64` |
| `fromBytes` | `pub fn fromBytes(bytes: u64) MaxRss` |
| `unwrap` | `pub fn unwrap(this: @This()) ?Index` |
| `init` | `pub fn init(i: ?GeneratedFileIndex) OptionalGeneratedFileIndex` |
| `unwrap` | `pub fn unwrap(this: @This()) ?GeneratedFileIndex` |
| `get` | `pub fn get(i: @This(), c: *const Configuration) ?Package` |
| `depPrefixSlice` | `pub fn depPrefixSlice(i: @This(), c: *const Configuration) [:0]const u8` |
| `init` | `pub fn init(i: Index) OptionalIndex` |
| `unwrap` | `pub fn unwrap(this: @This()) ?Index` |
| `init` | `pub fn init(o: ?std.builtin.Optimize) Optimize` |
| `init` | `pub fn init(ut: ?std.builtin.UnwindTables) UnwindTables` |
| `init` | `pub fn init(sc: ?std.zig.SanitizeC) SanitizeC` |
| `init` | `pub fn init(df: ?std.dwarf.Format) DwarfFormat` |
| `get` | `pub fn get(this: @This(), c: *const Configuration) ImportTable` |
| `get` | `pub fn get(this: @This(), c: *const Configuration) Deps` |
| `slice` | `pub fn slice(this: @This(), c: *const Configuration) []const Step.Index` |
| `slice` | `pub fn slice(this: @This(), c: *const Configuration) []const String` |
| `init` | `pub fn init(opt_string_list: ?StringList) OptionalStringList` |
| `unwrap` | `pub fn unwrap(this: @This()) ?StringList` |
| `slice` | `pub fn slice(this: @This(), c: *const Configuration) ?[]const String` |
| `initCustom` | `pub fn initCustom(sub_path: String) InstallDestDir` |
| `unpack` | `pub fn unpack(this: @This()) ?Unpacked` |
| `init` | `pub fn init(s: String) OptionalString` |
| `unwrap` | `pub fn unwrap(this: @This()) ?String` |
| `slice` | `pub fn slice(this: @This(), c: *const Configuration) ?[:0]const u8` |
| `slice` | `pub fn slice(index: String, c: *const Configuration) [:0]const u8` |
| `slice` | `pub fn slice(bytes: Bytes, c: *const Configuration) []const u8` |
| `init` | `pub fn init(optional_alignment: ?std.mem.Alignment) @This()` |
| `toBytes` | `pub fn toBytes(a: @This()) ?u64` |
| `init` | `pub fn init(b: ?bool) DefaultingBool` |
| `toBool` | `pub fn toBool(db: DefaultingBool) ?bool` |
| `init` | `pub fn init(x: ?std.Build.Module.CSourceLanguage) @This()` |
| `get` | `pub fn get(this: @This()) ?std.Build.Module.CSourceLanguage` |
| `init` | `pub fn init(i: Index) OptionalIndex` |
| `unwrap` | `pub fn unwrap(this: @This()) ?Index` |
| `get` | `pub fn get(this: @This(), c: *const Configuration) ?ResolvedTarget` |
| `unwrapQuery` | `pub fn unwrapQuery(rt: *const ResolvedTarget, c: *const Configuration) ?std.Target.Query` |
| `extraSlice` | `pub fn extraSlice(i: Index, extra: []const u32) []const u32` |
| `length` | `pub fn length(i: Index, extra: []const u32) usize` |
| `get` | `pub fn get(this: @This(), c: *const Configuration) TargetQuery` |
| `init` | `pub fn init(i: Index) OptionalIndex` |
| `unwrap` | `pub fn unwrap(this: @This()) ?Index` |
| `get` | `pub fn get(this: @This(), c: *const Configuration) ?TargetQuery` |
| `init` | `pub fn init(x: std.Target.Query.CpuModel) @This()` |
| `unwrap` | `pub fn unwrap(this: @This(), c: *const Configuration) ?std.Target.Query.OsVersion` |
| `init` | `pub fn init(x: ?std.Target.Abi) @This()` |
| `unwrap` | `pub fn unwrap(this: @This()) ?std.Target.Abi` |
| `init` | `pub fn init(x: ?std.Target.Cpu.Arch) @This()` |
| `unwrap` | `pub fn unwrap(this: @This()) ?std.Target.Cpu.Arch` |
| `init` | `pub fn init(x: ?std.Target.Os.Tag) @This()` |
| `unwrap` | `pub fn unwrap(this: @This()) ?std.Target.Os.Tag` |
| `init` | `pub fn init(x: ?std.Target.ObjectFormat) @This()` |
| `unwrap` | `pub fn unwrap(this: @This()) ?std.Target.ObjectFormat` |
| `unwrapTarget` | `pub fn unwrapTarget(tq: *const TargetQuery, c: *const Configuration) std.Target` |
| `FlagOptional` | `pub fn FlagOptional( comptime flags_arg: @EnumLiteral(), comptime flag_arg: @EnumLiteral(), comptime ValueArg: type, ) type` |
| `FlagUnion` | `pub fn FlagUnion( comptime flags_arg: @EnumLiteral(), comptime flag_arg: @EnumLiteral(), comptime UnionArg: type, ) type` |
| `EnumOptional` | `pub fn EnumOptional( comptime flags_arg: @EnumLiteral(), comptime flag_arg: @EnumLiteral(), comptime tag_arg: @EnumLiteral(), comptime ValueArg: type, ) type` |
| `Extended` | `pub fn Extended(comptime BaseFlags: type, comptime U: type) type` |
| `tag` | `pub fn tag(this: @This(), c: *const Configuration) @FieldType(BaseFlags, "tag")` |
| `cast` | `pub fn cast(this: @This(), c: *const Configuration, comptime S: type) ?S` |
| `get` | `pub fn get(this: @This(), buffer: []const u32) U` |
| `FlagLengthPrefixedList` | `pub fn FlagLengthPrefixedList( comptime flags_arg: @EnumLiteral(), comptime flag_arg: @EnumLiteral(), comptime ElemArg: type, ) type` |
| `initErased` | `pub fn initErased(s: []const u32) @This()` |
| `LengthPrefixedList` | `pub fn LengthPrefixedList(comptime ElemArg: type) type` |
| `initErased` | `pub fn initErased(s: []const u32) @This()` |
| `FlagList` | `pub fn FlagList( comptime flags_arg: @EnumLiteral(), comptime flag_arg: @EnumLiteral(), comptime ElemArg: type, ) type` |
| `initErased` | `pub fn initErased(s: []const u32) @This()` |
| `MultiList` | `pub fn MultiList(comptime ElemArg: type) type` |
| `UnionList` | `pub fn UnionList( comptime flags_arg: @EnumLiteral(), comptime flag_arg: @EnumLiteral(), comptime UnionArg: type, ) type` |
| `init` | `pub fn init(s: []const Union) @This()` |
| `slice` | `pub fn slice(this: *const @This(), extra: []const u32) []const u32` |
| `get` | `pub fn get(this: *const @This(), extra: []const u32, i: usize) Union` |
| `tag` | `pub fn tag(this: *const @This(), extra: []const u32, i: usize) Tag` |
| `dataLength` | `pub fn dataLength(buffer: []const u32, i: usize, comptime S: type) usize` |
| `data` | `pub fn data(buffer: []const u32, i: *usize, comptime T: type) T` |
| `get` | `pub fn get(this: @This(), c: *const Configuration) T` |
| `extraData` | `pub fn extraData(c: *const Configuration, comptime T: type, index: usize) T` |
| `loadFile` | `pub fn loadFile(arena: Allocator, io: Io, file: Io.File) LoadFileError!Configuration` |
| `load` | `pub fn load(arena: Allocator, reader: *Io.Reader) LoadError!Configuration` |
| `loadBits` | `pub fn loadBits(comptime Int: type, buffer: []const Int, bit_offset: usize, comptime Result: type) Result` |
| `storeBits` | `pub fn storeBits(comptime Int: type, buffer: []Int, bit_offset: usize, value: anytype) void` |

## Build / Module

| Function | Signature |
|----------|-----------|
| `clangIdentifier` | `pub fn clangIdentifier(self: CSourceLanguage) [:0]const u8` |
| `dupe` | `pub fn dupe(file: CSourceFile, graph: *const std.Build.Graph) CSourceFile` |
| `init` | `pub fn init( m: *Module, owner: *std.Build, value: union(enum) { options: CreateOptions, existing: *const Module }, ) void` |
| `create` | `pub fn create(owner: *std.Build, options: CreateOptions) *Module` |
| `addImport` | `pub fn addImport(m: *Module, name: []const u8, module: *Module) void` |
| `addAnonymousImport` | `pub fn addAnonymousImport(m: *Module, name: []const u8, options: CreateOptions) void` |
| `addOptions` | `pub fn addOptions(m: *Module, module_name: []const u8, options: *Step.Options) void` |
| `linkSystemLibrary` | `pub fn linkSystemLibrary( m: *Module, name: []const u8, options: LinkSystemLibraryOptions, ) void` |
| `linkFramework` | `pub fn linkFramework(m: *Module, name: []const u8, options: LinkFrameworkOptions) void` |
| `addCSourceFiles` | `pub fn addCSourceFiles(m: *Module, options: AddCSourceFilesOptions) void` |
| `addCSourceFile` | `pub fn addCSourceFile(m: *Module, source: CSourceFile) void` |
| `addAssemblyFile` | `pub fn addAssemblyFile(m: *Module, source: LazyPath) void` |
| `addObjectFile` | `pub fn addObjectFile(m: *Module, object: LazyPath) void` |
| `addObject` | `pub fn addObject(m: *Module, object: *Step.Compile) void` |
| `linkLibrary` | `pub fn linkLibrary(m: *Module, library: *Step.Compile) void` |
| `addAfterIncludePath` | `pub fn addAfterIncludePath(m: *Module, lazy_path: LazyPath) void` |
| `addSystemIncludePath` | `pub fn addSystemIncludePath(m: *Module, lazy_path: LazyPath) void` |
| `addIncludePath` | `pub fn addIncludePath(m: *Module, lazy_path: LazyPath) void` |
| `addConfigHeader` | `pub fn addConfigHeader(m: *Module, config_header: *Step.ConfigHeader) void` |
| `addSystemFrameworkPath` | `pub fn addSystemFrameworkPath(m: *Module, directory_path: LazyPath) void` |
| `addFrameworkPath` | `pub fn addFrameworkPath(m: *Module, directory_path: LazyPath) void` |
| `addEmbedPath` | `pub fn addEmbedPath(m: *Module, lazy_path: LazyPath) void` |
| `addLibraryPath` | `pub fn addLibraryPath(m: *Module, directory_path: LazyPath) void` |
| `addRPath` | `pub fn addRPath(m: *Module, directory_path: LazyPath) void` |
| `addRPathSpecial` | `pub fn addRPathSpecial(m: *Module, bytes: []const u8) void` |
| `addCMacro` | `pub fn addCMacro(m: *Module, name: []const u8, value: []const u8) void` |
| `getGraph` | `pub fn getGraph(root: *Module) Graph` |

## Build / Package

| Function | Signature |
|----------|-----------|
| `format` | `pub fn format(up: UserProvided, w: *Io.Writer) Io.Writer.Error!void` |
| `eql` | `pub fn eql(a: UserProvided, b: UserProvided) bool` |
| `hash` | `pub fn hash(a: UserProvided, hasher: *std.hash.Wyhash) void` |
| `fromArgs` | `pub fn fromArgs(arena: Allocator, m: *Options.Map, args: anytype) void` |
| `sort` | `pub fn sort(m: *Map) void` |
| `lessThan` | `pub fn lessThan(this: @This(), a_index: usize, b_index: usize) bool` |
| `eql` | `pub fn eql(a: *const Map, b: *const Map) bool` |
| `logDifferences` | `pub fn logDifferences(a: *const Map, b: *const Map) void` |
| `init` | `pub fn init(id: u32, name: []const u8) Fingerprint` |
| `generate` | `pub fn generate(rng: std.Random, name: []const u8) Fingerprint` |
| `validate` | `pub fn validate(n: Fingerprint, name: []const u8) bool` |
| `int` | `pub fn int(n: Fingerprint) u64` |
| `fromSlice` | `pub fn fromSlice(s: []const u8) Hash` |
| `validate` | `pub fn validate(s: []const u8) Validation` |
| `toSlice` | `pub fn toSlice(ph: *const Hash) []const u8` |
| `eql` | `pub fn eql(a: *const Hash, b: *const Hash) bool` |
| `init` | `pub fn init(digest: Digest, name: []const u8, ver: []const u8, id: u32, size: u32) Hash` |
| `initPath` | `pub fn initPath(sub_path: []const u8, is_global: bool) Hash` |
| `version` | `pub fn version(hash: *const Hash) std.SemanticVersion` |
| `versionText` | `pub fn versionText(hash: *const Hash) []const u8` |
| `projectId` | `pub fn projectId(hash: *const Hash) ProjectId` |
| `projectIdOptional` | `pub fn projectIdOptional(hash: *const Hash) ?ProjectId` |
| `init` | `pub fn init(name: []const u8, fingerprint_id: u32) ProjectId` |
| `eql` | `pub fn eql(a: *const ProjectId, b: *const ProjectId) bool` |
| `hash` | `pub fn hash(a: *const ProjectId) u64` |
| `isNaked` | `pub fn isNaked(pi: *const ProjectId) bool` |
| `validateUserInputDidItFail` | `pub fn validateUserInputDidItFail(p: *Package) bool` |
| `findPkgHashOrFatal` | `pub fn findPkgHashOrFatal(p: *Package, name: []const u8) []const u8` |
| `serializeConfigurationExiting` | `pub fn serializeConfigurationExiting(p: *Package) noreturn` |
| `isRoot` | `pub fn isRoot(p: *const Package) bool` |

## Build / Serialize

| Function | Signature |
|----------|-----------|
| `write` | `pub fn write(root_package: *std.Build.Package, wc: *Configuration.Wip, writer: *std.Io.Writer) !void` |
| `systemIntegrationOptions` | `pub fn systemIntegrationOptions(graph: *std.Build.Graph, wc: *Configuration.Wip) Allocator.Error!void` |
| `packageOptions` | `pub fn packageOptions(p: *std.Build.Package, wc: *Configuration.Wip) Allocator.Error!void` |

## Build / Step

| Function | Signature |
|----------|-----------|
| `Type` | `pub fn Type(comptime tag: Tag) type` |
| `init` | `pub fn init(options: StepOptions) Step` |
| `dependOn` | `pub fn dependOn(step: *Step, other: *Step) void` |
| `cast` | `pub fn cast(step: *Step, comptime T: type) ?*T` |
| `dump` | `pub fn dump(step: *Step, t: *std.Io.Terminal) void` |

## Build / Step / Archive

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build, options: Options) *Archive` |
| `addDirectoryEntry` | `pub fn addDirectoryEntry(a: *Archive, entry_path: []const u8, options: EntryOptions) void` |
| `addDirectory` | `pub fn addDirectory(a: *Archive, prefix: []const u8, lazy_dir: LazyPath, options: EntryOptions) void` |
| `addFile` | `pub fn addFile(a: *Archive, entry_path: []const u8, lazy_path: LazyPath, options: EntryOptions) void` |
| `addFileContents` | `pub fn addFileContents( a: *Archive, entry_path: []const u8, contents: []const u8, options: EntryOptions, ) void` |
| `addLink` | `pub fn addLink(a: *Archive, entry_path: []const u8, link_contents: []const u8, options: EntryOptions) void` |
| `generatedFile` | `pub fn generatedFile(a: *Archive) LazyPath` |

## Build / Step / CheckFile

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build, file: std.Build.LazyPath, options: Options) *CheckFile` |
| `setName` | `pub fn setName(check_file: *CheckFile, name: []const u8) void` |

## Build / Step / Compile

| Function | Signature |
|----------|-----------|
| `dupe` | `pub fn dupe(file: File, graph: *const std.Build.Graph) File` |
| `dupe` | `pub fn dupe(opts: Directory.Options, graph: *const std.Build.Graph) Directory.Options` |
| `dupe` | `pub fn dupe(dir: Directory, graph: *const std.Build.Graph) Directory` |
| `getSource` | `pub fn getSource(installation: HeaderInstallation) LazyPath` |
| `dupe` | `pub fn dupe(installation: HeaderInstallation, graph: *const std.Build.Graph) HeaderInstallation` |
| `create` | `pub fn create(owner: *std.Build, options: Options) *Compile` |
| `installHeader` | `pub fn installHeader(cs: *Compile, source: LazyPath, dest_rel_path: []const u8) void` |
| `installHeadersDirectory` | `pub fn installHeadersDirectory( cs: *Compile, source: LazyPath, dest_rel_path: []const u8, options: HeaderInstallation.Directory.Options, ) void` |
| `installConfigHeader` | `pub fn installConfigHeader(cs: *Compile, config_header: *Step.ConfigHeader) void` |
| `installLibraryHeaders` | `pub fn installLibraryHeaders(cs: *Compile, lib: *Compile) void` |
| `getEmittedIncludeTree` | `pub fn getEmittedIncludeTree(cs: *Compile) LazyPath` |
| `addObjCopy` | `pub fn addObjCopy(cs: *Compile, options: Step.ObjCopy.Options) *Step.ObjCopy` |
| `setLinkerScript` | `pub fn setLinkerScript(compile: *Compile, source: LazyPath) void` |
| `setVersionScript` | `pub fn setVersionScript(compile: *Compile, source: LazyPath) void` |
| `forceUndefinedSymbol` | `pub fn forceUndefinedSymbol(compile: *Compile, symbol_name: []const u8) void` |
| `dependsOnSystemLibrary` | `pub fn dependsOnSystemLibrary(compile: *Compile, name: []const u8) bool` |
| `isDynamicLibrary` | `pub fn isDynamicLibrary(compile: *const Compile) bool` |
| `isStaticLibrary` | `pub fn isStaticLibrary(compile: *const Compile) bool` |
| `isDll` | `pub fn isDll(compile: *Compile) bool` |
| `producesPdbFile` | `pub fn producesPdbFile(compile: *Compile) bool` |
| `producesCompilerRtDynLib` | `pub fn producesCompilerRtDynLib(compile: *Compile) bool` |
| `producesImplib` | `pub fn producesImplib(compile: *Compile) bool` |
| `setVerboseLink` | `pub fn setVerboseLink(compile: *Compile, value: bool) void` |
| `setVerboseCC` | `pub fn setVerboseCC(compile: *Compile, value: bool) void` |
| `setLibCFile` | `pub fn setLibCFile(compile: *Compile, libc_file: ?LazyPath) void` |
| `getEmittedBinDirectory` | `pub fn getEmittedBinDirectory(compile: *Compile) LazyPath` |
| `getEmittedBin` | `pub fn getEmittedBin(compile: *Compile) LazyPath` |
| `getEmittedImplib` | `pub fn getEmittedImplib(compile: *Compile) LazyPath` |
| `getEmittedH` | `pub fn getEmittedH(compile: *Compile) LazyPath` |
| `getEmittedPdb` | `pub fn getEmittedPdb(compile: *Compile) LazyPath` |
| `getEmittedDocs` | `pub fn getEmittedDocs(compile: *Compile) LazyPath` |
| `getEmittedAsm` | `pub fn getEmittedAsm(compile: *Compile) LazyPath` |
| `getEmittedLlvmIr` | `pub fn getEmittedLlvmIr(compile: *Compile) LazyPath` |
| `getEmittedLlvmBc` | `pub fn getEmittedLlvmBc(compile: *Compile) LazyPath` |
| `rootModuleTarget` | `pub fn rootModuleTarget(c: *Compile) std.Target` |
| `getCompileDependencies` | `pub fn getCompileDependencies(start: *Compile, chase_dynamic: bool) []const *Compile` |

## Build / Step / ConfigHeader

| Function | Signature |
|----------|-----------|
| `getPath` | `pub fn getPath(style: Style) ?std.Build.LazyPath` |
| `create` | `pub fn create(owner: *std.Build, options: Options) *ConfigHeader` |
| `addIdent` | `pub fn addIdent(config_header: *ConfigHeader, name: []const u8, value: []const u8) void` |
| `addPath` | `pub fn addPath( config_header: *ConfigHeader, name: []const u8, value: std.Build.LazyPath, ) void` |
| `addFileContent` | `pub fn addFileContent( config_header: *ConfigHeader, name: []const u8, value: std.Build.LazyPath, ) void` |
| `addValue` | `pub fn addValue(config_header: *ConfigHeader, name: []const u8, comptime T: type, value: T) void` |
| `addValues` | `pub fn addValues(config_header: *ConfigHeader, values: anytype) void` |
| `getOutputDir` | `pub fn getOutputDir(ch: *ConfigHeader) std.Build.LazyPath` |
| `getOutputFile` | `pub fn getOutputFile(ch: *ConfigHeader) std.Build.LazyPath` |

## Build / Step / Fail

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build, error_msg: []const u8) *Fail` |

## Build / Step / FindProgram

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build, options: Options) *FindProgram` |

## Build / Step / Fmt

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build, options: Options) *Fmt` |

## Build / Step / InstallArtifact

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build, artifact: *Step.Compile, options: Options) *InstallArtifact` |

## Build / Step / InstallDir

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build, options: Options) *InstallDir` |

## Build / Step / InstallFile

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create( owner: *std.Build, source: LazyPath, dir: InstallDir, dest_rel_path: []const u8, ) *InstallFile` |

## Build / Step / ObjCopy

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build, input_file: std.Build.LazyPath, options: Options) *ObjCopy` |
| `updateSection` | `pub fn updateSection(oc: *ObjCopy, section_name: []const u8, options: UpdateSectionOptions) void` |
| `addSection` | `pub fn addSection(oc: *ObjCopy, section_name: []const u8, options: AddSectionOptions) void` |
| `getOutput` | `pub fn getOutput(oc: *const ObjCopy) std.Build.LazyPath` |
| `getOutputSeparatedDebug` | `pub fn getOutputSeparatedDebug(oc: *const ObjCopy) ?std.Build.LazyPath` |

## Build / Step / Options

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build) *Options` |
| `addOption` | `pub fn addOption(options: *Options, comptime T: type, name: []const u8, value: T) void` |
| `addOptionPath` | `pub fn addOptionPath(options: *Options, name: []const u8, path: LazyPath) void` |
| `addOptionPathDirectory` | `pub fn addOptionPathDirectory(options: *Options, name: []const u8, path: LazyPath) void` |
| `addOptionPathUntracked` | `pub fn addOptionPathUntracked(options: *Options, name: []const u8, path: LazyPath) void` |
| `createModule` | `pub fn createModule(options: *Options) *std.Build.Module` |
| `getOutput` | `pub fn getOutput(options: *Options) LazyPath` |

## Build / Step / Run

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build, name: []const u8) *Run` |
| `setName` | `pub fn setName(run: *Run, name: []const u8) void` |
| `enableTestRunnerMode` | `pub fn enableTestRunnerMode(run: *Run) void` |
| `enableProtocolMode` | `pub fn enableProtocolMode(run: *Run, opts: struct { /// The `--test-timeout` provided by the user is scaled by this amount for these tests. test_timeout_scale: u32 = 1, }) void` |
| `addArtifactArg` | `pub fn addArtifactArg(run: *Run, artifact: *Step.Compile) void` |
| `addPrefixedArtifactArg` | `pub fn addPrefixedArtifactArg(run: *Run, prefix: []const u8, artifact: *Step.Compile) void` |
| `addArtifactArg2` | `pub fn addArtifactArg2(run: *Run, artifact: *Step.Compile, options: PathArgOptions) void` |
| `addOutputFileArg` | `pub fn addOutputFileArg(run: *Run, sub_path: []const u8) std.Build.LazyPath` |
| `addPrefixedOutputFileArg` | `pub fn addPrefixedOutputFileArg( run: *Run, prefix: []const u8, sub_path: []const u8, ) std.Build.LazyPath` |
| `addOutputFileArg2` | `pub fn addOutputFileArg2( run: *Run, /// The name of the generated output file which may have zero or more path /// components. /// /// Asserted to be non-empty. sub_path: []const u8, options: PathArgOptions, ) std.Build.LazyPath` |
| `addFileArg` | `pub fn addFileArg(run: *Run, lp: std.Build.LazyPath) void` |
| `addPrefixedFileArg` | `pub fn addPrefixedFileArg(run: *Run, prefix: []const u8, lp: std.Build.LazyPath) void` |
| `addFileArg2` | `pub fn addFileArg2(run: *Run, lp: std.Build.LazyPath, options: PathArgOptions) void` |
| `addFileContentArg` | `pub fn addFileContentArg(run: *Run, lp: std.Build.LazyPath) void` |
| `addPrefixedFileContentArg` | `pub fn addPrefixedFileContentArg(run: *Run, prefix: []const u8, lp: std.Build.LazyPath) void` |
| `addFileContentArg2` | `pub fn addFileContentArg2(run: *Run, lp: std.Build.LazyPath, options: ArgOptions) void` |
| `addOutputDirectoryArg` | `pub fn addOutputDirectoryArg(run: *Run, basename: []const u8) std.Build.LazyPath` |
| `addPrefixedOutputDirectoryArg` | `pub fn addPrefixedOutputDirectoryArg( run: *Run, prefix: []const u8, basename: []const u8, ) std.Build.LazyPath` |
| `addOutputDirectoryArg2` | `pub fn addOutputDirectoryArg2( run: *Run, basename: []const u8, options: PathArgOptions, ) std.Build.LazyPath` |
| `addDirectoryArg` | `pub fn addDirectoryArg(run: *Run, lazy_directory: std.Build.LazyPath) void` |
| `addPrefixedDirectoryArg` | `pub fn addPrefixedDirectoryArg(run: *Run, prefix: []const u8, lazy_directory: std.Build.LazyPath) void` |
| `addDecoratedDirectoryArg` | `pub fn addDecoratedDirectoryArg( run: *Run, prefix: []const u8, lazy_directory: std.Build.LazyPath, suffix: []const u8, ) void` |
| `addDirectoryArg2` | `pub fn addDirectoryArg2( run: *Run, lazy_directory: std.Build.LazyPath, options: PathArgOptions, ) void` |
| `addDepFileOutputArg` | `pub fn addDepFileOutputArg(run: *Run, basename: []const u8) std.Build.LazyPath` |
| `addPrefixedDepFileOutputArg` | `pub fn addPrefixedDepFileOutputArg(run: *Run, prefix: []const u8, basename: []const u8) std.Build.LazyPath` |
| `addDepFileOutputArg2` | `pub fn addDepFileOutputArg2(run: *Run, basename: []const u8, options: PathArgOptions) std.Build.LazyPath` |
| `addArg` | `pub fn addArg(run: *Run, arg: []const u8) void` |
| `addArgs` | `pub fn addArgs(run: *Run, args: []const []const u8) void` |
| `addPassthruArgs` | `pub fn addPassthruArgs(run: *Run) void` |
| `addThirdPartyEnabledArgDarling` | `pub fn addThirdPartyEnabledArgDarling(run: *Run, toggle_flags: ToggleFlags) void` |
| `addThirdPartyEnabledArgQemu` | `pub fn addThirdPartyEnabledArgQemu(run: *Run, toggle_flags: ToggleFlags) void` |
| `addThirdPartyEnabledArgRosetta` | `pub fn addThirdPartyEnabledArgRosetta(run: *Run, toggle_flags: ToggleFlags) void` |
| `addThirdPartyEnabledArgWasmtime` | `pub fn addThirdPartyEnabledArgWasmtime(run: *Run, toggle_flags: ToggleFlags) void` |
| `addThirdPartyEnabledArgWine` | `pub fn addThirdPartyEnabledArgWine(run: *Run, toggle_flags: ToggleFlags) void` |
| `setStdIn` | `pub fn setStdIn(run: *Run, stdin: StdIn) void` |
| `setCwd` | `pub fn setCwd(run: *Run, cwd: Build.LazyPath) void` |
| `clearEnvironment` | `pub fn clearEnvironment(run: *Run) void` |
| `getEnvMap` | `pub fn getEnvMap(run: *Run) *EnvMap` |
| `setEnvironmentVariable` | `pub fn setEnvironmentVariable(run: *Run, key: []const u8, value: []const u8) void` |
| `removeEnvironmentVariable` | `pub fn removeEnvironmentVariable(run: *Run, key: []const u8) void` |
| `setPreopen` | `pub fn setPreopen(run: *Run, name: []const u8, resource: Build.LazyPath) void` |
| `expectStdErrEqual` | `pub fn expectStdErrEqual(run: *Run, bytes: []const u8) void` |
| `expectStdErrMatch` | `pub fn expectStdErrMatch(run: *Run, bytes: []const u8) void` |
| `expectStdOutEqual` | `pub fn expectStdOutEqual(run: *Run, bytes: []const u8) void` |
| `expectStdOutMatch` | `pub fn expectStdOutMatch(run: *Run, bytes: []const u8) void` |
| `expectExitCode` | `pub fn expectExitCode(run: *Run, code: u8) void` |
| `hasTermCheck` | `pub fn hasTermCheck(run: Run) bool` |
| `addCheck` | `pub fn addCheck(run: *Run, new_check: StdIo.Check) void` |
| `captureStdErr` | `pub fn captureStdErr(run: *Run, options: CapturedStdIo.Options) std.Build.LazyPath` |
| `captureStdOut` | `pub fn captureStdOut(run: *Run, options: CapturedStdIo.Options) std.Build.LazyPath` |
| `addFileInput` | `pub fn addFileInput(run: *Run, file_input: std.Build.LazyPath) void` |

## Build / Step / UpdateSourceFiles

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build) *UpdateSourceFiles` |
| `addCopyFileToSource` | `pub fn addCopyFileToSource(usf: *UpdateSourceFiles, src_file: std.Build.LazyPath, sub_path: []const u8) void` |
| `addBytesToSource` | `pub fn addBytesToSource(usf: *UpdateSourceFiles, contents: []const u8, sub_path: []const u8) void` |

## Build / Step / WriteFile

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(owner: *std.Build) *WriteFile` |
| `add` | `pub fn add(wf: *WriteFile, sub_path: []const u8, contents: []const u8) std.Build.LazyPath` |
| `addCopyFile` | `pub fn addCopyFile(wf: *WriteFile, src_file: std.Build.LazyPath, sub_path: []const u8) std.Build.LazyPath` |
| `addCopyDirectory` | `pub fn addCopyDirectory( wf: *WriteFile, src_path: std.Build.LazyPath, sub_path: []const u8, options: CopyDirectoryOptions, ) std.Build.LazyPath` |
| `getDirectory` | `pub fn getDirectory(wf: *WriteFile) std.Build.LazyPath` |

## c

| Function | Signature |
|----------|-----------|
| `versionCheck` | `pub inline fn versionCheck(comptime version: std.SemanticVersion) bool` |
| `errno` | `pub fn errno(rc: anytype) E` |
| `ISFIFO` | `pub fn ISFIFO(m: u32) bool` |
| `ISCHR` | `pub fn ISCHR(m: u32) bool` |
| `ISDIR` | `pub fn ISDIR(m: u32) bool` |
| `ISBLK` | `pub fn ISBLK(m: u32) bool` |
| `ISREG` | `pub fn ISREG(m: u32) bool` |
| `ISLNK` | `pub fn ISLNK(m: u32) bool` |
| `ISSOCK` | `pub fn ISSOCK(m: u32) bool` |
| `IWHT` | `pub fn IWHT(m: u32) bool` |
| `ISFIFO` | `pub fn ISFIFO(m: u32) bool` |
| `ISCHR` | `pub fn ISCHR(m: u32) bool` |
| `ISDIR` | `pub fn ISDIR(m: u32) bool` |
| `ISBLK` | `pub fn ISBLK(m: u32) bool` |
| `ISREG` | `pub fn ISREG(m: u32) bool` |
| `ISLNK` | `pub fn ISLNK(m: u32) bool` |
| `ISSOCK` | `pub fn ISSOCK(m: u32) bool` |
| `IWHT` | `pub fn IWHT(m: u32) bool` |
| `ISFIFO` | `pub fn ISFIFO(m: u32) bool` |
| `ISCHR` | `pub fn ISCHR(m: u32) bool` |
| `ISDIR` | `pub fn ISDIR(m: u32) bool` |
| `ISBLK` | `pub fn ISBLK(m: u32) bool` |
| `ISREG` | `pub fn ISREG(m: u32) bool` |
| `ISLNK` | `pub fn ISLNK(m: u32) bool` |
| `ISSOCK` | `pub fn ISSOCK(m: u32) bool` |
| `ISDOOR` | `pub fn ISDOOR(m: u32) bool` |
| `ISPORT` | `pub fn ISPORT(m: u32) bool` |
| `ISFIFO` | `pub fn ISFIFO(m: u32) bool` |
| `ISCHR` | `pub fn ISCHR(m: u32) bool` |
| `ISDIR` | `pub fn ISDIR(m: u32) bool` |
| `ISBLK` | `pub fn ISBLK(m: u32) bool` |
| `ISREG` | `pub fn ISREG(m: u32) bool` |
| `ISLNK` | `pub fn ISLNK(m: u32) bool` |
| `ISSOCK` | `pub fn ISSOCK(m: u32) bool` |
| `IWHT` | `pub fn IWHT(m: u32) bool` |
| `ISFIFO` | `pub fn ISFIFO(m: u32) bool` |
| `ISCHR` | `pub fn ISCHR(m: u32) bool` |
| `ISDIR` | `pub fn ISDIR(m: u32) bool` |
| `ISBLK` | `pub fn ISBLK(m: u32) bool` |
| `ISREG` | `pub fn ISREG(m: u32) bool` |
| `ISLNK` | `pub fn ISLNK(m: u32) bool` |
| `ISSOCK` | `pub fn ISSOCK(m: u32) bool` |
| `IWHT` | `pub fn IWHT(m: u32) bool` |
| `ISREG` | `pub fn ISREG(m: u32) bool` |
| `ISLNK` | `pub fn ISLNK(m: u32) bool` |
| `ISBLK` | `pub fn ISBLK(m: u32) bool` |
| `ISDIR` | `pub fn ISDIR(m: u32) bool` |
| `ISCHR` | `pub fn ISCHR(m: u32) bool` |
| `ISFIFO` | `pub fn ISFIFO(m: u32) bool` |
| `ISSOCK` | `pub fn ISSOCK(m: u32) bool` |
| `ISINDEX` | `pub fn ISINDEX(m: u32) bool` |
| `ISFIFO` | `pub fn ISFIFO(m: u32) bool` |
| `ISCHR` | `pub fn ISCHR(m: u32) bool` |
| `ISDIR` | `pub fn ISDIR(m: u32) bool` |
| `ISBLK` | `pub fn ISBLK(m: u32) bool` |
| `ISREG` | `pub fn ISREG(m: u32) bool` |
| `ISLNK` | `pub fn ISLNK(m: u32) bool` |
| `ISSOCK` | `pub fn ISSOCK(m: u32) bool` |
| `ISDIR` | `pub fn ISDIR(m: u32) bool` |
| `ISCHR` | `pub fn ISCHR(m: u32) bool` |
| `ISBLK` | `pub fn ISBLK(m: u32) bool` |
| `ISREG` | `pub fn ISREG(m: u32) bool` |
| `ISFIFO` | `pub fn ISFIFO(m: u32) bool` |
| `ISLNK` | `pub fn ISLNK(m: u32) bool` |
| `ISSOCK` | `pub fn ISSOCK(m: u32) bool` |
| `IDX` | `pub inline fn IDX(sig: usize) usize` |
| `WORD` | `pub inline fn WORD(sig: usize) usize` |
| `BIT` | `pub inline fn BIT(sig: usize) usize` |
| `VALID` | `pub inline fn VALID(sig: usize) usize` |
| `IDX` | `pub inline fn IDX(sig: usize) usize` |
| `WORD` | `pub inline fn WORD(sig: usize) usize` |
| `BIT` | `pub inline fn BIT(sig: usize) usize` |
| `VALID` | `pub inline fn VALID(sig: usize) usize` |
| `IDX` | `pub inline fn IDX(sig: usize) usize` |
| `WORD` | `pub inline fn WORD(sig: usize) usize` |
| `BIT` | `pub inline fn BIT(sig: usize) usize` |
| `VALID` | `pub inline fn VALID(sig: usize) usize` |
| `EXITSTATUS` | `pub fn EXITSTATUS(x: u32) u8` |
| `TERMSIG` | `pub fn TERMSIG(x: u32) SIG` |
| `STOPSIG` | `pub fn STOPSIG(x: u32) SIG` |
| `IFEXITED` | `pub fn IFEXITED(x: u32) bool` |
| `IFSTOPPED` | `pub fn IFSTOPPED(x: u32) bool` |
| `IFSIGNALED` | `pub fn IFSIGNALED(x: u32) bool` |
| `EXITSTATUS` | `pub fn EXITSTATUS(s: u32) u8` |
| `TERMSIG` | `pub fn TERMSIG(s: u32) SIG` |
| `STOPSIG` | `pub fn STOPSIG(s: u32) SIG` |
| `IFEXITED` | `pub fn IFEXITED(s: u32) bool` |
| `IFSTOPPED` | `pub fn IFSTOPPED(s: u32) bool` |
| `IFSIGNALED` | `pub fn IFSIGNALED(s: u32) bool` |
| `EXITSTATUS` | `pub fn EXITSTATUS(s: u32) u8` |
| `TERMSIG` | `pub fn TERMSIG(s: u32) SIG` |
| `STOPSIG` | `pub fn STOPSIG(s: u32) SIG` |
| `IFEXITED` | `pub fn IFEXITED(s: u32) bool` |
| `IFCONTINUED` | `pub fn IFCONTINUED(s: u32) bool` |
| `IFSTOPPED` | `pub fn IFSTOPPED(s: u32) bool` |
| `IFSIGNALED` | `pub fn IFSIGNALED(s: u32) bool` |
| `EXITSTATUS` | `pub fn EXITSTATUS(s: u32) u8` |
| `TERMSIG` | `pub fn TERMSIG(s: u32) SIG` |
| `STOPSIG` | `pub fn STOPSIG(s: u32) SIG` |
| `IFEXITED` | `pub fn IFEXITED(s: u32) bool` |
| `IFCONTINUED` | `pub fn IFCONTINUED(s: u32) bool` |
| `IFSTOPPED` | `pub fn IFSTOPPED(s: u32) bool` |
| `IFSIGNALED` | `pub fn IFSIGNALED(s: u32) bool` |
| `EXITSTATUS` | `pub fn EXITSTATUS(s: u32) u8` |
| `TERMSIG` | `pub fn TERMSIG(s: u32) SIG` |
| `STOPSIG` | `pub fn STOPSIG(s: u32) SIG` |
| `IFEXITED` | `pub fn IFEXITED(s: u32) bool` |
| `IFSTOPPED` | `pub fn IFSTOPPED(s: u32) bool` |
| `IFSIGNALED` | `pub fn IFSIGNALED(s: u32) bool` |
| `EXITSTATUS` | `pub fn EXITSTATUS(s: u32) u8` |
| `TERMSIG` | `pub fn TERMSIG(s: u32) SIG` |
| `STOPSIG` | `pub fn STOPSIG(s: u32) SIG` |
| `IFEXITED` | `pub fn IFEXITED(s: u32) bool` |
| `IFSTOPPED` | `pub fn IFSTOPPED(s: u32) bool` |
| `IFSIGNALED` | `pub fn IFSIGNALED(s: u32) bool` |
| `EXITSTATUS` | `pub fn EXITSTATUS(s: u32) u8` |
| `TERMSIG` | `pub fn TERMSIG(s: u32) SIG` |
| `STOPSIG` | `pub fn STOPSIG(s: u32) SIG` |
| `IFEXITED` | `pub fn IFEXITED(s: u32) bool` |
| `IFCONTINUED` | `pub fn IFCONTINUED(s: u32) bool` |
| `IFSTOPPED` | `pub fn IFSTOPPED(s: u32) bool` |
| `IFSIGNALED` | `pub fn IFSIGNALED(s: u32) bool` |
| `EXITSTATUS` | `pub fn EXITSTATUS(s: u32) u8` |
| `STOPSIG` | `pub fn STOPSIG(s: u32) SIG` |
| `TERMSIG` | `pub fn TERMSIG(s: u32) SIG` |
| `IFEXITED` | `pub fn IFEXITED(s: u32) bool` |
| `IFSTOPPED` | `pub fn IFSTOPPED(s: u32) bool` |
| `IFSIGNALED` | `pub fn IFSIGNALED(s: u32) bool` |
| `IFCONTINUED` | `pub fn IFCONTINUED(s: u32) bool` |
| `reclen` | `pub fn reclen(self: dirent) u16` |
| `atime` | `pub fn atime(self: @This()) timespec` |
| `mtime` | `pub fn mtime(self: @This()) timespec` |
| `ctime` | `pub fn ctime(self: @This()) timespec` |
| `birthtime` | `pub fn birthtime(self: @This()) timespec` |
| `atime` | `pub fn atime(self: @This()) timespec` |
| `mtime` | `pub fn mtime(self: @This()) timespec` |
| `ctime` | `pub fn ctime(self: @This()) timespec` |
| `atime` | `pub fn atime(self: @This()) timespec` |
| `mtime` | `pub fn mtime(self: @This()) timespec` |
| `ctime` | `pub fn ctime(self: @This()) timespec` |
| `birthtime` | `pub fn birthtime(self: @This()) timespec` |
| `atime` | `pub fn atime(self: @This()) timespec` |
| `mtime` | `pub fn mtime(self: @This()) timespec` |
| `ctime` | `pub fn ctime(self: @This()) timespec` |
| `atime` | `pub fn atime(self: @This()) timespec` |
| `mtime` | `pub fn mtime(self: @This()) timespec` |
| `ctime` | `pub fn ctime(self: @This()) timespec` |
| `birthtime` | `pub fn birthtime(self: @This()) timespec` |
| `atime` | `pub fn atime(self: @This()) timespec` |
| `mtime` | `pub fn mtime(self: @This()) timespec` |
| `ctime` | `pub fn ctime(self: @This()) timespec` |
| `birthtime` | `pub fn birthtime(self: @This()) timespec` |
| `atime` | `pub fn atime(self: @This()) timespec` |
| `mtime` | `pub fn mtime(self: @This()) timespec` |
| `ctime` | `pub fn ctime(self: @This()) timespec` |
| `sigrtmin` | `pub fn sigrtmin() u8` |
| `sigrtmax` | `pub fn sigrtmax() u8` |

## c / darwin

| Function | Signature |
|----------|-----------|
| `MAKE_TAG` | `pub fn MAKE_TAG(tag: u8) u32` |
| `sendAndRcv` | `pub fn sendAndRcv(send: MACH.SEND, rcv: MACH.RCV) mach_msg_option_t` |
| `mach_task_self` | `pub fn mach_task_self() callconv(.c) mach_port_t` |
| `extractResourceError` | `pub fn extractResourceError(ret: mach_msg_return_t) struct` |

## c / darwin / dispatch

| Function | Signature |
|----------|-----------|
| `once` | `pub inline fn once(predicate: *once_t, context: ?*anyopaque, function: function_t) void` |
| `get_main_queue` | `pub inline fn get_main_queue() queue_main_t` |
| `QUEUE_SERIAL` | `pub inline fn QUEUE_SERIAL() queue_attr_t` |
| `QUEUE_INACTIVE` | `pub inline fn QUEUE_INACTIVE() queue_attr_t` |
| `QUEUE_CONCURRENT` | `pub inline fn QUEUE_CONCURRENT() queue_attr_t` |
| `QUEUE_CONCURRENT_INACTIVE` | `pub inline fn QUEUE_CONCURRENT_INACTIVE() queue_attr_t` |
| `as_object` | `pub inline fn as_object(queue: queue_t) object_t` |
| `as_object` | `pub inline fn as_object(queue_attr: queue_attr_t) object_t` |
| `as_object` | `pub inline fn as_object(semaphore: semaphore_t) object_t` |
| `as_object` | `pub inline fn as_object(source: source_t) object_t` |

## c / freebsd

| Function | Signature |
|----------|-----------|
| `atime` | `pub fn atime(self: @This()) timespec` |
| `mtime` | `pub fn mtime(self: @This()) timespec` |
| `ctime` | `pub fn ctime(self: @This()) timespec` |
| `birthtime` | `pub fn birthtime(self: @This()) timespec` |

## c / haiku

| Function | Signature |
|----------|-----------|
| `getName` | `pub fn getName(dirent: *const DirEnt) [*:0]const u8` |

## c / illumos

| Function | Signature |
|----------|-----------|
| `isException` | `pub fn isException(event: u32) bool` |
| `IO` | `pub fn IO(io_type: u8, nr: u8) i32` |
| `IOR` | `pub fn IOR(io_type: u8, nr: u8, comptime IOT: type) i32` |
| `IOW` | `pub fn IOW(io_type: u8, nr: u8, comptime IOT: type) i32` |
| `IOWR` | `pub fn IOWR(io_type: u8, nr: u8, comptime IOT: type) i32` |

## c / netbsd

| Function | Signature |
|----------|-----------|
| `CLASS` | `pub fn CLASS(t: anytype) @TypeOf(t)` |
| `DSCP` | `pub fn DSCP(t: anytype) @TypeOf(t)` |
| `ECN` | `pub fn ECN(t: anytype) @TypeOf(t)` |

## coff

| Function | Signature |
|----------|-----------|
| `TlsDirectoryEntry` | `pub fn TlsDirectoryEntry(comptime magic: std.coff.OptionalHeader.Magic) type` |
| `ImportLookupTableEntry` | `pub fn ImportLookupTableEntry(comptime magic: std.coff.OptionalHeader.Magic) type` |
| `getName` | `pub fn getName(self: *align(1) const SectionHeader) ?[]const u8` |
| `getNameOffset` | `pub fn getNameOffset(self: SectionHeader) ?u32` |
| `getAlignment` | `pub fn getAlignment(self: SectionHeader) ?u16` |
| `setAlignment` | `pub fn setAlignment(self: *SectionHeader, new_alignment: u16) void` |
| `isCode` | `pub fn isCode(self: SectionHeader) bool` |
| `isComdat` | `pub fn isComdat(self: SectionHeader) bool` |
| `toByteUnits` | `pub fn toByteUnits(a: Align) ?u16` |
| `fromByteUnits` | `pub fn fromByteUnits(n: u16) Align` |
| `alignment` | `pub fn alignment(a: Align) ?std.mem.Alignment` |
| `sizeOf` | `pub fn sizeOf() comptime_int` |
| `getName` | `pub fn getName(self: *const Symbol) ?[]const u8` |
| `getNameOffset` | `pub fn getNameOffset(self: Symbol) ?u32` |
| `getFileName` | `pub fn getFileName(self: *const FileDefinition) []const u8` |
| `sizeOf` | `pub fn sizeOf() comptime_int` |
| `init` | `pub fn init(data: []const u8, is_loaded: bool) error` |
| `getPdbPath` | `pub fn getPdbPath(self: *Coff) !?[]const u8` |
| `getHeader` | `pub fn getHeader(self: Coff) Header` |
| `getOptionalHeader` | `pub fn getOptionalHeader(self: Coff) OptionalHeader` |
| `getOptionalHeader32` | `pub fn getOptionalHeader32(self: Coff) OptionalHeader.PE32` |
| `getOptionalHeader64` | `pub fn getOptionalHeader64(self: Coff) OptionalHeader.@"PE32+"` |
| `getImageBase` | `pub fn getImageBase(self: Coff) u64` |
| `getNumberOfDataDirectories` | `pub fn getNumberOfDataDirectories(self: Coff) u32` |
| `getDataDirectories` | `pub fn getDataDirectories(self: *const Coff) []align(1) const ImageDataDirectory` |
| `getSymtab` | `pub fn getSymtab(self: *const Coff) ?Symtab` |
| `getStrtab` | `pub fn getStrtab(self: *const Coff) error` |
| `strtabRequired` | `pub fn strtabRequired(self: *const Coff) bool` |
| `getSectionHeaders` | `pub fn getSectionHeaders(self: *const Coff) []align(1) const SectionHeader` |
| `getSectionHeadersAlloc` | `pub fn getSectionHeadersAlloc(self: *const Coff, allocator: std.mem.Allocator) ![]SectionHeader` |
| `getSectionName` | `pub fn getSectionName(self: *const Coff, sect_hdr: *align(1) const SectionHeader) error` |
| `getSectionByName` | `pub fn getSectionByName(self: *const Coff, name: []const u8) ?*align(1) const SectionHeader` |
| `getSectionData` | `pub fn getSectionData(self: *const Coff, sec: *align(1) const SectionHeader) []const u8` |
| `getSectionDataAlloc` | `pub fn getSectionDataAlloc(self: *const Coff, sec: *align(1) const SectionHeader, allocator: std.mem.Allocator) ![]u8` |
| `len` | `pub fn len(self: Symtab) usize` |
| `at` | `pub fn at(self: Symtab, index: usize, tag: Tag) Record` |
| `next` | `pub fn next(self: *Slice) ?Symbol` |
| `slice` | `pub fn slice(self: Symtab, start: usize, end: ?usize) Slice` |
| `get` | `pub fn get(self: Strtab, off: u32) []const u8` |
| `sizeOf` | `pub fn sizeOf() comptime_int` |
| `RelocationType` | `pub fn RelocationType(comptime machine: IMAGE.FILE.MACHINE) type` |
| `parseName` | `pub fn parseName( self: *const ArchiveMemberHeader, opt_longnames: ?[]const u8, ) ![]const u8` |
| `parseDate` | `pub fn parseDate(self: *const ArchiveMemberHeader) !u40` |
| `parseUserId` | `pub fn parseUserId(self: *const ArchiveMemberHeader) !u20` |
| `parseGroupId` | `pub fn parseGroupId(self: *const ArchiveMemberHeader) !u20` |
| `parseFileMode` | `pub fn parseFileMode(self: *const ArchiveMemberHeader) !u20` |
| `parseSize` | `pub fn parseSize(self: *const ArchiveMemberHeader) !u34` |
| `sizeOf` | `pub fn sizeOf() comptime_int` |

## compress / flate

| Function | Signature |
|----------|-----------|
| `size` | `pub fn size(w: Container) usize` |
| `headerSize` | `pub fn headerSize(w: Container) usize` |
| `footerSize` | `pub fn footerSize(w: Container) usize` |
| `header` | `pub fn header(container: Container) []const u8` |
| `init` | `pub fn init(containter: Container) Hasher` |
| `container` | `pub fn container(h: Hasher) Container` |
| `update` | `pub fn update(h: *Hasher, buf: []const u8) void` |
| `writeFooter` | `pub fn writeFooter(hasher: *Hasher, writer: *std.Io.Writer) std.Io.Writer.Error!void` |
| `init` | `pub fn init(containter: Container) Metadata` |
| `container` | `pub fn container(m: Metadata) Container` |

## compress / flate / Compress

| Function | Signature |
|----------|-----------|
| `int` | `pub fn int(p: PackedOptionalU15) u16` |
| `init` | `pub fn init(w: *Writer) BitWriter` |
| `write` | `pub fn write(b: *BitWriter, bits: u56, n: u6) Writer.Error!void` |
| `byteAlign` | `pub fn byteAlign(b: *BitWriter) void` |
| `byteAlignBlocks` | `pub fn byteAlignBlocks(b: *BitWriter) Writer.Error!void` |
| `writeClen` | `pub fn writeClen( b: *BitWriter, hclen: u4, clen_values: []u8, clen_extra: []u8, clen_codes: [19]u16, clen_bits: [19]u4, ) Writer.Error!void` |
| `int` | `pub fn int(h: BlockHeader) u3` |
| `int` | `pub fn int(h: Dynamic) u17` |
| `init` | `pub fn init( output: *Writer, buffer: []u8, container: flate.Container, opts: Options, ) Writer.Error!Compress` |
| `finish` | `pub fn finish(c: *Compress) Writer.Error!void` |
| `smaller` | `pub fn smaller(a: Node, b: Node) bool` |
| `build` | `pub fn build( freqs: []const u16, out_codes: []u16, out_bits: []u4, max_bits: u4, incomplete_allowed: bool, ) struct` |
| `val` | `pub fn val(c: @This()) flate.Container` |
| `init` | `pub fn init(output: *Writer, buffer: []u8, container: flate.Container) Writer.Error!Raw` |
| `finish` | `pub fn finish(r: *Raw) Writer.Error!void` |
| `init` | `pub fn init(buf: []u8, container: flate.Container) @This()` |
| `init` | `pub fn init(output: *Writer, buffer: []u8, container: flate.Container) Writer.Error!Huffman` |
| `finish` | `pub fn finish(h: *Huffman) Writer.Error!void` |

## compress / flate / Decompress

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(input: *Reader, container: Container, buffer: []u8) Decompress` |
| `generate` | `pub fn generate(self: *Self, lens: []const u4) !void` |
| `find` | `pub fn find(self: *Self, code: u16) !Symbol` |

## compress / flate / token

| Function | Signature |
|----------|-----------|
| `fromVal` | `pub fn fromVal(v: Value) @This()` |
| `base` | `pub fn base(c: @This()) Value` |
| `extraBits` | `pub fn extraBits(c: @This()) std.math.IntFittingRange(0, max_extra)` |
| `toInt` | `pub fn toInt(c: @This()) u5` |
| `fromInt` | `pub fn fromInt(x: u5) @This()` |
| `fromVal` | `pub fn fromVal(v: u8) LookupLenCode` |
| `base` | `pub fn base(c: LookupLenCode) u8` |
| `extraBits` | `pub fn extraBits(c: LookupLenCode) u3` |
| `toInt` | `pub fn toInt(c: LookupLenCode) u5` |
| `fromInt` | `pub fn fromInt(x: u5) LookupLenCode` |
| `fromVal` | `pub fn fromVal(v: u15) LookupDistCode` |
| `base` | `pub fn base(c: LookupDistCode) u15` |
| `extraBits` | `pub fn extraBits(c: LookupDistCode) u4` |
| `toInt` | `pub fn toInt(c: LookupDistCode) u5` |
| `fromInt` | `pub fn fromInt(x: u5) LookupDistCode` |

## compress / lzma

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(reader: *Reader) !RangeDecoder` |
| `initCounting` | `pub fn initCounting(reader: *Reader, n_read: *u64) !RangeDecoder` |
| `isFinished` | `pub fn isFinished(self: RangeDecoder) bool` |
| `get` | `pub fn get(self: *RangeDecoder, reader: *Reader, count: usize, n_read: *u64) !u32` |
| `decodeBit` | `pub fn decodeBit(self: *RangeDecoder, reader: *Reader, prob: *u16, n_read: *u64) !bool` |
| `parseReverseBitTree` | `pub fn parseReverseBitTree( self: *RangeDecoder, reader: *Reader, num_bits: u5, probs: []u16, offset: usize, n_read: *u64, ) !u32` |
| `init` | `pub fn init(gpa: Allocator, properties: Properties) !Decode` |
| `deinit` | `pub fn deinit(self: *Decode, gpa: Allocator) void` |
| `resetState` | `pub fn resetState(self: *Decode, gpa: Allocator, new_props: Properties) !void` |
| `process` | `pub fn process( self: *Decode, reader: *Reader, allocating: *Writer.Allocating, /// `CircularBuffer` or `std.compress.lzma2.AccumBuffer`. buffer: anytype, decoder: *RangeDecoder, n_read: *u64, ) !ProcessingStatus` |
| `init` | `pub fn init(dict_size: usize, mem_limit: usize) CircularBuffer` |
| `get` | `pub fn get(self: CircularBuffer, index: usize) u8` |
| `set` | `pub fn set(self: *CircularBuffer, gpa: Allocator, index: usize, value: u8) !void` |
| `lastOr` | `pub fn lastOr(self: CircularBuffer, lit: u8) u8` |
| `lastN` | `pub fn lastN(self: CircularBuffer, dist: usize) !u8` |
| `appendLiteral` | `pub fn appendLiteral( self: *CircularBuffer, gpa: Allocator, lit: u8, writer: *Writer, ) !void` |
| `appendLz` | `pub fn appendLz( self: *CircularBuffer, gpa: Allocator, len: usize, dist: usize, writer: *Writer, ) !void` |
| `finish` | `pub fn finish(self: *CircularBuffer, writer: *Writer) !void` |
| `deinit` | `pub fn deinit(self: *CircularBuffer, gpa: Allocator) void` |
| `BitTree` | `pub fn BitTree(comptime num_bits: usize) type` |
| `parse` | `pub fn parse(self: *@This(), reader: *Reader, decoder: *RangeDecoder, n_read: *u64) !u32` |
| `parseReverse` | `pub fn parseReverse( self: *@This(), reader: *Reader, decoder: *RangeDecoder, n_read: *u64, ) !u32` |
| `reset` | `pub fn reset(self: *@This()) void` |
| `decode` | `pub fn decode( self: *LenDecoder, reader: *Reader, decoder: *RangeDecoder, pos_state: usize, n_read: *u64, ) !usize` |
| `reset` | `pub fn reset(self: *LenDecoder) void` |
| `init` | `pub fn init(gpa: Allocator, value: u16, w: usize, h: usize) !Vec2d` |
| `deinit` | `pub fn deinit(v: *Vec2d, gpa: Allocator) void` |
| `fill` | `pub fn fill(v: *Vec2d, value: u16) void` |
| `readHeader` | `pub fn readHeader(reader: *Reader, options: Options) !Params` |
| `initParams` | `pub fn initParams( input: *Reader, gpa: Allocator, buffer: []u8, params: Decode.Params, mem_limit: usize, ) !Decompress` |
| `initOptions` | `pub fn initOptions( input: *Reader, gpa: Allocator, buffer: []u8, options: Decode.Options, mem_limit: usize, ) !Decompress` |
| `takeBuffer` | `pub fn takeBuffer(d: *Decompress) []u8` |
| `deinit` | `pub fn deinit(d: *Decompress) void` |

## compress / lzma2

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(memlimit: usize) AccumBuffer` |
| `appendByte` | `pub fn appendByte(self: *AccumBuffer, allocator: Allocator, byte: u8) !void` |
| `reset` | `pub fn reset(self: *AccumBuffer, writer: *Writer) !void` |
| `lastOr` | `pub fn lastOr(self: AccumBuffer, lit: u8) u8` |
| `lastN` | `pub fn lastN(self: AccumBuffer, dist: usize) !u8` |
| `appendLiteral` | `pub fn appendLiteral( self: *AccumBuffer, allocator: Allocator, lit: u8, writer: *Writer, ) !void` |
| `appendLz` | `pub fn appendLz( self: *AccumBuffer, allocator: Allocator, len: usize, dist: usize, writer: *Writer, ) !void` |
| `finish` | `pub fn finish(self: *AccumBuffer, writer: *Writer) !void` |
| `deinit` | `pub fn deinit(self: *AccumBuffer, allocator: Allocator) void` |
| `init` | `pub fn init(gpa: Allocator) !Decode` |
| `deinit` | `pub fn deinit(self: *Decode, gpa: Allocator) void` |
| `decompress` | `pub fn decompress(d: *Decode, reader: *Reader, allocating: *Writer.Allocating) !u64` |

## compress / xz / Decompress

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init( input: *Reader, gpa: Allocator, /// Decompress takes ownership of this buffer and resizes it with `gpa`. buffer: []u8, ) !Decompress` |
| `takeBuffer` | `pub fn takeBuffer(d: *Decompress) []u8` |
| `deinit` | `pub fn deinit(d: *Decompress) void` |

## compress / zstd / Decompress

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(input: *Reader, buffer: []u8, options: Options) Decompress` |
| `kind` | `pub fn kind(m: Magic) ?Kind` |
| `isSkippable` | `pub fn isSkippable(m: Magic) bool` |
| `decode` | `pub fn decode(in: *Reader) DecodeError!Header` |
| `windowSize` | `pub fn windowSize(header: Header) ?u64` |
| `prepare` | `pub fn prepare( self: *Decode, in: *Reader, remaining: *Limit, literals: LiteralsSection, sequences_header: SequencesSection.Header, ) PrepareError!void` |
| `readInitialFseState` | `pub fn readInitialFseState(self: *Decode, bit_reader: *ReverseBitReader) error` |
| `init` | `pub fn init( frame_header: Frame.Zstandard.Header, window_size_max: usize, verify_checksum: bool, ) InitError!Frame` |
| `decode` | `pub fn decode(in: *Reader, remaining: *Limit) !Header` |
| `query` | `pub fn query(self: HuffmanTree, index: usize, prefix: u16) error` |
| `weightToBitCount` | `pub fn weightToBitCount(weight: u4, max_bit_count: u4) u4` |
| `decode` | `pub fn decode(in: *Reader, remaining: *Limit) HuffmanTree.DecodeError!HuffmanTree` |
| `streamCount` | `pub fn streamCount(size_format: u2, block_type: BlockType) StreamCount` |
| `decode` | `pub fn decode(in: *Reader, remaining: *Limit, buffer: []u8) DecodeError!LiteralsSection` |
| `decode` | `pub fn decode(in: *Reader, remaining: *Limit) DecodeError!Header` |
| `decode` | `pub fn decode( bit_reader: *BitReader, expected_symbol_count: usize, max_accuracy_log: u4, entries: []Table.Fse, ) !usize` |
| `build` | `pub fn build(values: []const u16, entries: []Table.Fse) !void` |

## crypto

| Function | Signature |
|----------|-----------|
| `secureZero` | `pub fn secureZero(comptime T: type, s: []volatile T) void` |

## crypto / 25519 / curve25519

| Function | Signature |
|----------|-----------|
| `fromBytes` | `pub fn fromBytes(s: [32]u8) Curve25519` |
| `toBytes` | `pub fn toBytes(p: Curve25519) [32]u8` |
| `rejectNonCanonical` | `pub fn rejectNonCanonical(s: [32]u8) NonCanonicalError!void` |
| `rejectIdentity` | `pub fn rejectIdentity(p: Curve25519) IdentityElementError!void` |
| `clearCofactor` | `pub fn clearCofactor(p: Curve25519) WeakPublicKeyError!Curve25519` |
| `clampedMul` | `pub fn clampedMul(p: Curve25519, s: [32]u8) IdentityElementError!Curve25519` |
| `mul` | `pub fn mul(p: Curve25519, s: [32]u8) (IdentityElementError || WeakPublicKeyError)!Curve25519` |
| `elligator2` | `pub fn elligator2(r: Fe) Curve25519` |
| `fromEdwards25519` | `pub fn fromEdwards25519(p: crypto.ecc.Edwards25519) IdentityElementError!Curve25519` |

## crypto / 25519 / ed25519

| Function | Signature |
|----------|-----------|
| `seed` | `pub fn seed(self: SecretKey) [KeyPair.seed_length]u8` |
| `publicKeyBytes` | `pub fn publicKeyBytes(self: SecretKey) [PublicKey.encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(bytes: [encoded_length]u8) !SecretKey` |
| `toBytes` | `pub fn toBytes(sk: SecretKey) [encoded_length]u8` |
| `update` | `pub fn update(self: *Signer, data: []const u8) void` |
| `finalize` | `pub fn finalize(self: *Signer) Signature` |
| `fromBytes` | `pub fn fromBytes(bytes: [encoded_length]u8) NonCanonicalError!PublicKey` |
| `toBytes` | `pub fn toBytes(pk: PublicKey) [encoded_length]u8` |
| `update` | `pub fn update(self: *Verifier, msg: []const u8) void` |
| `verify` | `pub fn verify(self: *Verifier) VerifyError!void` |
| `verifyStrict` | `pub fn verifyStrict(self: *Verifier) VerifyError!void` |
| `toBytes` | `pub fn toBytes(sig: Signature) [encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(bytes: [encoded_length]u8) Signature` |
| `verifier` | `pub fn verifier(sig: Signature, public_key: PublicKey) Verifier.InitError!Verifier` |
| `verify` | `pub fn verify(sig: Signature, msg: []const u8, public_key: PublicKey) VerifyError!void` |
| `verifyStrict` | `pub fn verifyStrict(sig: Signature, msg: []const u8, public_key: PublicKey) VerifyError!void` |
| `generateDeterministic` | `pub fn generateDeterministic(seed: [seed_length]u8) IdentityElementError!KeyPair` |
| `generate` | `pub fn generate(io: std.Io) KeyPair` |
| `fromSecretKey` | `pub fn fromSecretKey(secret_key: SecretKey) (NonCanonicalError || EncodingError || IdentityElementError)!KeyPair` |
| `sign` | `pub fn sign(key_pair: KeyPair, msg: []const u8, noise: ?[noise_length]u8) (IdentityElementError || NonCanonicalError || KeyMismatchError || WeakPublicKeyError)!Signature` |
| `signerWithBaseNonce` | `pub fn signerWithBaseNonce( key_pair: KeyPair, base_nonce: [32]u8, /// If set, should be something unique for each message, such as a counter. noise: ?[noise_length]u8, ) (IdentityElementError || KeyMismatchError || NonCanonicalError || WeakPublicKeyError)!Signer` |
| `signer` | `pub fn signer( key_pair: KeyPair, /// If set, should be something unique for each message, such as a /// random nonce, or a counter. noise: ?[noise_length]u8, io: std.Io, ) (IdentityElementError || KeyMismatchError || NonCanonicalError || WeakPublicKeyError)!Signer` |
| `verifyBatch` | `pub fn verifyBatch(io: std.Io, comptime count: usize, signature_batch: [count]BatchElement) (SignatureVerificationError || IdentityElementError || WeakPublicKeyError || EncodingError || NonCanonicalError)!void` |
| `blind` | `pub fn blind(public_key: PublicKey, blind_seed: [blind_seed_length]u8, ctx: []const u8) (IdentityElementError || NonCanonicalError || EncodingError || WeakPublicKeyError)!BlindPublicKey` |
| `unblind` | `pub fn unblind(blind_public_key: BlindPublicKey, blind_seed: [blind_seed_length]u8, ctx: []const u8) (IdentityElementError || NonCanonicalError || EncodingError || WeakPublicKeyError)!PublicKey` |
| `init` | `pub fn init(key_pair: Ed25519.KeyPair, blind_seed: [blind_seed_length]u8, ctx: []const u8) (NonCanonicalError || IdentityElementError)!BlindKeyPair` |
| `sign` | `pub fn sign(key_pair: BlindKeyPair, msg: []const u8, noise: ?[noise_length]u8) (IdentityElementError || KeyMismatchError || NonCanonicalError || WeakPublicKeyError)!Signature` |

## crypto / 25519 / edwards25519

| Function | Signature |
|----------|-----------|
| `fromBytes` | `pub fn fromBytes(s: [encoded_length]u8) EncodingError!Edwards25519` |
| `toBytes` | `pub fn toBytes(p: Edwards25519) [encoded_length]u8` |
| `rejectNonCanonical` | `pub fn rejectNonCanonical(s: [32]u8) NonCanonicalError!void` |
| `rejectIdentity` | `pub fn rejectIdentity(p: Edwards25519) IdentityElementError!void` |
| `rejectUnexpectedSubgroup` | `pub fn rejectUnexpectedSubgroup(p: Edwards25519) (WeakPublicKeyError || UnexpectedSubgroupError)!void` |
| `clearCofactor` | `pub fn clearCofactor(p: Edwards25519) Edwards25519` |
| `rejectLowOrder` | `pub fn rejectLowOrder(p: Edwards25519) WeakPublicKeyError!void` |
| `neg` | `pub fn neg(p: Edwards25519) Edwards25519` |
| `dbl` | `pub fn dbl(p: Edwards25519) Edwards25519` |
| `add` | `pub fn add(p: Edwards25519, q: Edwards25519) Edwards25519` |
| `sub` | `pub fn sub(p: Edwards25519, q: Edwards25519) Edwards25519` |
| `mul` | `pub fn mul(p: Edwards25519, s: [32]u8) (IdentityElementError || WeakPublicKeyError)!Edwards25519` |
| `mulPublic` | `pub fn mulPublic(p: Edwards25519, s: [32]u8) (IdentityElementError || WeakPublicKeyError)!Edwards25519` |
| `mulDoubleBasePublic` | `pub fn mulDoubleBasePublic(p1: Edwards25519, s1: [32]u8, p2: Edwards25519, s2: [32]u8) WeakPublicKeyError!Edwards25519` |
| `mulMulti` | `pub fn mulMulti(comptime count: usize, ps: [count]Edwards25519, ss: [count][32]u8) (IdentityElementError || WeakPublicKeyError)!Edwards25519` |
| `clampedMul` | `pub fn clampedMul(p: Edwards25519, s: [32]u8) (IdentityElementError || WeakPublicKeyError)!Edwards25519` |
| `elligator2` | `pub fn elligator2(r: Fe) struct` |
| `fromHash` | `pub fn fromHash(h: [64]u8) Edwards25519` |
| `fromString` | `pub fn fromString(comptime random_oracle: bool, ctx: []const u8, s: []const u8) Edwards25519` |
| `fromUniform` | `pub fn fromUniform(r: [32]u8) Edwards25519` |

## crypto / 25519 / field

| Function | Signature |
|----------|-----------|
| `isZero` | `pub fn isZero(fe: Fe) bool` |
| `equivalent` | `pub fn equivalent(a: Fe, b: Fe) bool` |
| `fromBytes` | `pub fn fromBytes(s: [32]u8) Fe` |
| `toBytes` | `pub fn toBytes(fe: Fe) [32]u8` |
| `fromBytes64` | `pub fn fromBytes64(s: [64]u8) Fe` |
| `rejectNonCanonical` | `pub fn rejectNonCanonical(s: [32]u8, comptime ignore_extra_bit: bool) NonCanonicalError!void` |
| `add` | `pub fn add(a: Fe, b: Fe) Fe` |
| `sub` | `pub fn sub(a: Fe, b: Fe) Fe` |
| `neg` | `pub fn neg(a: Fe) Fe` |
| `isNegative` | `pub fn isNegative(a: Fe) bool` |
| `cMov` | `pub fn cMov(fe: *Fe, a: Fe, c: u64) void` |
| `cSwap2` | `pub fn cSwap2(a0: *Fe, b0: *Fe, a1: *Fe, b1: *Fe, c: u64) void` |
| `mul` | `pub fn mul(a: Fe, b: Fe) callconv(bloaty_inline) Fe` |
| `sq` | `pub fn sq(a: Fe) Fe` |
| `sq2` | `pub fn sq2(a: Fe) Fe` |
| `mul32` | `pub fn mul32(a: Fe, comptime n: u32) Fe` |
| `invert` | `pub fn invert(a: Fe) Fe` |
| `pow2523` | `pub fn pow2523(a: Fe) Fe` |
| `abs` | `pub fn abs(a: Fe) Fe` |
| `isSquare` | `pub fn isSquare(a: Fe) bool` |
| `sqrt` | `pub fn sqrt(x2: Fe) NotSquareError!Fe` |

## crypto / 25519 / ristretto255

| Function | Signature |
|----------|-----------|
| `rejectIdentity` | `pub fn rejectIdentity(p: Ristretto255) IdentityElementError!void` |
| `fromBytes` | `pub fn fromBytes(s: [encoded_length]u8) (NonCanonicalError || EncodingError)!Ristretto255` |
| `toBytes` | `pub fn toBytes(e: Ristretto255) [encoded_length]u8` |
| `fromUniform` | `pub fn fromUniform(h: [64]u8) Ristretto255` |
| `dbl` | `pub fn dbl(p: Ristretto255) Ristretto255` |
| `add` | `pub fn add(p: Ristretto255, q: Ristretto255) Ristretto255` |
| `sub` | `pub fn sub(p: Ristretto255, q: Ristretto255) Ristretto255` |
| `mul` | `pub fn mul(p: Ristretto255, s: [encoded_length]u8) (IdentityElementError || WeakPublicKeyError)!Ristretto255` |
| `equivalent` | `pub fn equivalent(p: Ristretto255, q: Ristretto255) bool` |

## crypto / 25519 / scalar

| Function | Signature |
|----------|-----------|
| `rejectNonCanonical` | `pub fn rejectNonCanonical(s: CompressedScalar) NonCanonicalError!void` |
| `reduce` | `pub fn reduce(s: CompressedScalar) CompressedScalar` |
| `reduce64` | `pub fn reduce64(s: [64]u8) CompressedScalar` |
| `clamp` | `pub fn clamp(s: *CompressedScalar) void` |
| `mul` | `pub fn mul(a: CompressedScalar, b: CompressedScalar) CompressedScalar` |
| `mulAdd` | `pub fn mulAdd(a: CompressedScalar, b: CompressedScalar, c: CompressedScalar) CompressedScalar` |
| `mul8` | `pub fn mul8(s: CompressedScalar) CompressedScalar` |
| `add` | `pub fn add(a: CompressedScalar, b: CompressedScalar) CompressedScalar` |
| `neg` | `pub fn neg(s: CompressedScalar) CompressedScalar` |
| `sub` | `pub fn sub(a: CompressedScalar, b: CompressedScalar) CompressedScalar` |
| `random` | `pub fn random(io: std.Io) CompressedScalar` |
| `fromBytes` | `pub fn fromBytes(bytes: CompressedScalar) Scalar` |
| `fromBytes64` | `pub fn fromBytes64(bytes: [64]u8) Scalar` |
| `toBytes` | `pub fn toBytes(expanded: *const Scalar) CompressedScalar` |
| `isZero` | `pub fn isZero(n: Scalar) bool` |
| `add` | `pub fn add(x: Scalar, y: Scalar) Scalar` |
| `mul` | `pub fn mul(x: Scalar, y: Scalar) Scalar` |
| `sq` | `pub fn sq(x: Scalar) Scalar` |
| `invert` | `pub fn invert(x: Scalar) Scalar` |
| `random` | `pub fn random(io: std.Io) Scalar` |

## crypto / 25519 / x25519

| Function | Signature |
|----------|-----------|
| `generateDeterministic` | `pub fn generateDeterministic(seed: [seed_length]u8) KeyPair` |
| `generate` | `pub fn generate(io: std.Io) KeyPair` |
| `fromEd25519` | `pub fn fromEd25519(ed25519_key_pair: crypto.sign.Ed25519.KeyPair) (IdentityElementError || EncodingError)!KeyPair` |
| `recoverPublicKey` | `pub fn recoverPublicKey(secret_key: [secret_length]u8) [public_length]u8` |
| `publicKeyFromEd25519` | `pub fn publicKeyFromEd25519(ed25519_public_key: crypto.sign.Ed25519.PublicKey) (IdentityElementError || EncodingError)![public_length]u8` |
| `scalarmult` | `pub fn scalarmult(secret_key: [secret_length]u8, public_key: [public_length]u8) IdentityElementError![shared_length]u8` |

## crypto / aegis

| Function | Signature |
|----------|-----------|
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) AuthenticationError!void` |
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) AuthenticationError!void` |
| `initWithNonce` | `pub fn initWithNonce(key: *const [key_length]u8, nonce: *const [nonce_length]u8) Mac` |
| `init` | `pub fn init(key: *const [key_length]u8) Mac` |
| `update` | `pub fn update(self: *Mac, b: []const u8) void` |
| `final` | `pub fn final(self: *Mac, out: *[mac_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Mac) [mac_length]u8` |
| `createWithNonce` | `pub fn createWithNonce(out: *[mac_length]u8, msg: []const u8, key: *const [key_length]u8, nonce: *const [nonce_length]u8) void` |
| `create` | `pub fn create(out: *[mac_length]u8, msg: []const u8, key: *const [key_length]u8) void` |

## crypto / aegis / bitsliced

| Function | Signature |
|----------|-----------|
| `State128X` | `pub fn State128X(comptime degree: u7) type` |
| `init` | `pub fn init(key: [16]u8, nonce: [16]u8) State` |
| `absorb` | `pub fn absorb(state: *State, src: *const [rate]u8) void` |
| `enc` | `pub fn enc(state: *State, dst: *[rate]u8, src: *const [rate]u8) void` |
| `dec` | `pub fn dec(state: *State, dst: *[rate]u8, src: *const [rate]u8) void` |
| `decLast` | `pub fn decLast(state: *State, dst: []u8, src: []const u8) void` |
| `finalize` | `pub fn finalize(state: *State, comptime tag_bits: u9, adlen: usize, mlen: usize) [tag_bits / 8]u8` |
| `finalizeMac` | `pub fn finalizeMac(state: *State, comptime tag_bits: u9, datalen: usize) [tag_bits / 8]u8` |
| `State256X` | `pub fn State256X(comptime degree: u7) type` |
| `init` | `pub fn init(key: [32]u8, nonce: [32]u8) State` |
| `absorb` | `pub fn absorb(state: *State, src: *const [rate]u8) void` |
| `enc` | `pub fn enc(state: *State, dst: *[rate]u8, src: *const [rate]u8) void` |
| `dec` | `pub fn dec(state: *State, dst: *[rate]u8, src: *const [rate]u8) void` |
| `decLast` | `pub fn decLast(state: *State, dst: []u8, src: []const u8) void` |
| `finalize` | `pub fn finalize(state: *State, comptime tag_bits: u9, adlen: usize, mlen: usize) [tag_bits / 8]u8` |
| `finalizeMac` | `pub fn finalizeMac(state: *State, comptime tag_bits: u9, datalen: usize) [tag_bits / 8]u8` |

## crypto / aes / aesni

| Function | Signature |
|----------|-----------|
| `fromBytes` | `pub fn fromBytes(bytes: *const [16]u8) Block` |
| `toBytes` | `pub fn toBytes(block: Block) [16]u8` |
| `xorBytes` | `pub fn xorBytes(block: Block, bytes: *const [16]u8) [16]u8` |
| `encrypt` | `pub fn encrypt(block: Block, round_key: Block) Block` |
| `encryptLast` | `pub fn encryptLast(block: Block, round_key: Block) Block` |
| `decrypt` | `pub fn decrypt(block: Block, inv_round_key: Block) Block` |
| `decryptLast` | `pub fn decryptLast(block: Block, inv_round_key: Block) Block` |
| `xorBlocks` | `pub fn xorBlocks(block1: Block, block2: Block) Block` |
| `andBlocks` | `pub fn andBlocks(block1: Block, block2: Block) Block` |
| `orBlocks` | `pub fn orBlocks(block1: Block, block2: Block) Block` |
| `invMixColumns` | `pub fn invMixColumns(block: Block) Block` |
| `encryptParallel` | `pub fn encryptParallel(comptime count: usize, blocks: [count]Block, round_keys: [count]Block) [count]Block` |
| `decryptParallel` | `pub fn decryptParallel(comptime count: usize, blocks: [count]Block, round_keys: [count]Block) [count]Block` |
| `encryptWide` | `pub fn encryptWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `decryptWide` | `pub fn decryptWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `encryptLastWide` | `pub fn encryptLastWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `decryptLastWide` | `pub fn decryptLastWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `BlockVec` | `pub fn BlockVec(comptime blocks_count: comptime_int) type` |
| `fromBytes` | `pub fn fromBytes(bytes: *const [blocks_count * 16]u8) Self` |
| `toBytes` | `pub fn toBytes(block_vec: Self) [blocks_count * 16]u8` |
| `xorBytes` | `pub fn xorBytes(block_vec: Self, bytes: *const [blocks_count * 16]u8) [blocks_count * 16]u8` |
| `encrypt` | `pub fn encrypt(block_vec: Self, round_key_vec: Self) Self` |
| `encryptLast` | `pub fn encryptLast(block_vec: Self, round_key_vec: Self) Self` |
| `decrypt` | `pub fn decrypt(block_vec: Self, inv_round_key_vec: Self) Self` |
| `decryptLast` | `pub fn decryptLast(block_vec: Self, inv_round_key_vec: Self) Self` |
| `xorBlocks` | `pub fn xorBlocks(block_vec1: Self, block_vec2: Self) Self` |
| `andBlocks` | `pub fn andBlocks(block_vec1: Self, block_vec2: Self) Self` |
| `orBlocks` | `pub fn orBlocks(block_vec1: Self, block_vec2: Self) Self` |
| `invMixColumns` | `pub fn invMixColumns(block_vec: Self) Self` |
| `invert` | `pub fn invert(key_schedule: Self) Self` |
| `AesEncryptCtx` | `pub fn AesEncryptCtx(comptime Aes: type) type` |
| `init` | `pub fn init(key: [Aes.key_bits / 8]u8) Self` |
| `encrypt` | `pub fn encrypt(ctx: Self, dst: *[16]u8, src: *const [16]u8) void` |
| `xor` | `pub fn xor(ctx: Self, dst: *[16]u8, src: *const [16]u8, counter: [16]u8) void` |
| `encryptWide` | `pub fn encryptWide(ctx: Self, comptime count: usize, dst: *[16 * count]u8, src: *const [16 * count]u8) void` |
| `xorWide` | `pub fn xorWide(ctx: Self, comptime count: usize, dst: *[16 * count]u8, src: *const [16 * count]u8, counters: [16 * count]u8) void` |
| `AesDecryptCtx` | `pub fn AesDecryptCtx(comptime Aes: type) type` |
| `initFromEnc` | `pub fn initFromEnc(ctx: AesEncryptCtx(Aes)) Self` |
| `init` | `pub fn init(key: [Aes.key_bits / 8]u8) Self` |
| `decrypt` | `pub fn decrypt(ctx: Self, dst: *[16]u8, src: *const [16]u8) void` |
| `decryptWide` | `pub fn decryptWide(ctx: Self, comptime count: usize, dst: *[16 * count]u8, src: *const [16 * count]u8) void` |
| `initEnc` | `pub fn initEnc(key: [key_bits / 8]u8) AesEncryptCtx(Aes128)` |
| `initDec` | `pub fn initDec(key: [key_bits / 8]u8) AesDecryptCtx(Aes128)` |
| `initEnc` | `pub fn initEnc(key: [key_bits / 8]u8) AesEncryptCtx(Aes256)` |
| `initDec` | `pub fn initDec(key: [key_bits / 8]u8) AesDecryptCtx(Aes256)` |

## crypto / aes / armcrypto

| Function | Signature |
|----------|-----------|
| `fromBytes` | `pub fn fromBytes(bytes: *const [16]u8) Block` |
| `toBytes` | `pub fn toBytes(block: Block) [16]u8` |
| `xorBytes` | `pub fn xorBytes(block: Block, bytes: *const [16]u8) [16]u8` |
| `encrypt` | `pub fn encrypt(block: Block, round_key: Block) Block` |
| `encryptLast` | `pub fn encryptLast(block: Block, round_key: Block) Block` |
| `decrypt` | `pub fn decrypt(block: Block, inv_round_key: Block) Block` |
| `decryptLast` | `pub fn decryptLast(block: Block, inv_round_key: Block) Block` |
| `xorBlocks` | `pub fn xorBlocks(block1: Block, block2: Block) Block` |
| `andBlocks` | `pub fn andBlocks(block1: Block, block2: Block) Block` |
| `orBlocks` | `pub fn orBlocks(block1: Block, block2: Block) Block` |
| `invMixColumns` | `pub fn invMixColumns(block: Block) Block` |
| `encryptParallel` | `pub fn encryptParallel(comptime count: usize, blocks: [count]Block, round_keys: [count]Block) [count]Block` |
| `decryptParallel` | `pub fn decryptParallel(comptime count: usize, blocks: [count]Block, round_keys: [count]Block) [count]Block` |
| `encryptWide` | `pub fn encryptWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `decryptWide` | `pub fn decryptWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `encryptLastWide` | `pub fn encryptLastWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `decryptLastWide` | `pub fn decryptLastWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `BlockVec` | `pub fn BlockVec(comptime blocks_count: comptime_int) type` |
| `fromBytes` | `pub fn fromBytes(bytes: *const [blocks_count * 16]u8) Self` |
| `toBytes` | `pub fn toBytes(block_vec: Self) [blocks_count * 16]u8` |
| `xorBytes` | `pub fn xorBytes(block_vec: Self, bytes: *const [blocks_count * 16]u8) [blocks_count * 16]u8` |
| `encrypt` | `pub fn encrypt(block_vec: Self, round_key_vec: Self) Self` |
| `encryptLast` | `pub fn encryptLast(block_vec: Self, round_key_vec: Self) Self` |
| `decrypt` | `pub fn decrypt(block_vec: Self, inv_round_key_vec: Self) Self` |
| `decryptLast` | `pub fn decryptLast(block_vec: Self, inv_round_key_vec: Self) Self` |
| `xorBlocks` | `pub fn xorBlocks(block_vec1: Self, block_vec2: Self) Self` |
| `andBlocks` | `pub fn andBlocks(block_vec1: Self, block_vec2: Self) Self` |
| `orBlocks` | `pub fn orBlocks(block_vec1: Self, block_vec2: Self) Self` |
| `invMixColumns` | `pub fn invMixColumns(block_vec: Self) Self` |
| `invert` | `pub fn invert(key_schedule: Self) Self` |
| `AesEncryptCtx` | `pub fn AesEncryptCtx(comptime Aes: type) type` |
| `init` | `pub fn init(key: [Aes.key_bits / 8]u8) Self` |
| `encrypt` | `pub fn encrypt(ctx: Self, dst: *[16]u8, src: *const [16]u8) void` |
| `xor` | `pub fn xor(ctx: Self, dst: *[16]u8, src: *const [16]u8, counter: [16]u8) void` |
| `encryptWide` | `pub fn encryptWide(ctx: Self, comptime count: usize, dst: *[16 * count]u8, src: *const [16 * count]u8) void` |
| `xorWide` | `pub fn xorWide(ctx: Self, comptime count: usize, dst: *[16 * count]u8, src: *const [16 * count]u8, counters: [16 * count]u8) void` |
| `AesDecryptCtx` | `pub fn AesDecryptCtx(comptime Aes: type) type` |
| `initFromEnc` | `pub fn initFromEnc(ctx: AesEncryptCtx(Aes)) Self` |
| `init` | `pub fn init(key: [Aes.key_bits / 8]u8) Self` |
| `decrypt` | `pub fn decrypt(ctx: Self, dst: *[16]u8, src: *const [16]u8) void` |
| `decryptWide` | `pub fn decryptWide(ctx: Self, comptime count: usize, dst: *[16 * count]u8, src: *const [16 * count]u8) void` |
| `initEnc` | `pub fn initEnc(key: [key_bits / 8]u8) AesEncryptCtx(Aes128)` |
| `initDec` | `pub fn initDec(key: [key_bits / 8]u8) AesDecryptCtx(Aes128)` |
| `initEnc` | `pub fn initEnc(key: [key_bits / 8]u8) AesEncryptCtx(Aes256)` |
| `initDec` | `pub fn initDec(key: [key_bits / 8]u8) AesDecryptCtx(Aes256)` |

## crypto / aes / bitsliced

| Function | Signature |
|----------|-----------|
| `Batch` | `pub fn Batch(comptime lanes: usize) type` |
| `splatWord` | `pub fn splatWord(x: u32) Word` |
| `swapMove` | `pub fn swapMove(a: *Word, b: *Word, comptime mask32: u32, comptime n: comptime_int) void` |
| `round` | `pub fn round(st: *Bitsliced) void` |
| `addRoundKey` | `pub fn addRoundKey(st: *Bitsliced, round_key: *const Bitsliced) void` |
| `packState` | `pub fn packState(st: *Bitsliced) void` |
| `unpackState` | `pub fn unpackState(st: *Bitsliced) void` |
| `packKeys` | `pub fn packKeys(round_keys: anytype) [round_keys.len]Bitsliced` |
| `encrypt` | `pub fn encrypt(comptime rounds: usize, keys: *const [rounds + 1]Bitsliced, data: *[nblocks * 16]u8) void` |
| `decrypt` | `pub fn decrypt(comptime rounds: usize, keys: *const [rounds + 1]Bitsliced, data: *[nblocks * 16]u8) void` |

## crypto / aes / soft

| Function | Signature |
|----------|-----------|
| `fromBytes` | `pub fn fromBytes(bytes: *const [16]u8) Block` |
| `toBytes` | `pub fn toBytes(block: Block) [16]u8` |
| `xorBytes` | `pub fn xorBytes(block: Block, bytes: *const [16]u8) [16]u8` |
| `encrypt` | `pub fn encrypt(block: Block, round_key: Block) Block` |
| `encryptUnprotected` | `pub fn encryptUnprotected(block: Block, round_key: Block) Block` |
| `encryptLast` | `pub fn encryptLast(block: Block, round_key: Block) Block` |
| `decrypt` | `pub fn decrypt(block: Block, round_key: Block) Block` |
| `decryptUnprotected` | `pub fn decryptUnprotected(block: Block, round_key: Block) Block` |
| `decryptLast` | `pub fn decryptLast(block: Block, round_key: Block) Block` |
| `xorBlocks` | `pub fn xorBlocks(block1: Block, block2: Block) Block` |
| `andBlocks` | `pub fn andBlocks(block1: Block, block2: Block) Block` |
| `orBlocks` | `pub fn orBlocks(block1: Block, block2: Block) Block` |
| `invMixColumns` | `pub fn invMixColumns(block: Block) Block` |
| `encryptParallel` | `pub fn encryptParallel(comptime count: usize, blocks: [count]Block, round_keys: [count]Block) [count]Block` |
| `decryptParallel` | `pub fn decryptParallel(comptime count: usize, blocks: [count]Block, round_keys: [count]Block) [count]Block` |
| `encryptWide` | `pub fn encryptWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `decryptWide` | `pub fn decryptWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `encryptLastWide` | `pub fn encryptLastWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `decryptLastWide` | `pub fn decryptLastWide(comptime count: usize, blocks: [count]Block, round_key: Block) [count]Block` |
| `BlockVec` | `pub fn BlockVec(comptime blocks_count: comptime_int) type` |
| `fromBytes` | `pub fn fromBytes(bytes: *const [blocks_count * 16]u8) Self` |
| `toBytes` | `pub fn toBytes(block_vec: Self) [blocks_count * 16]u8` |
| `xorBytes` | `pub fn xorBytes(block_vec: Self, bytes: *const [blocks_count * 16]u8) [blocks_count * 16]u8` |
| `encrypt` | `pub fn encrypt(block_vec: Self, round_key_vec: Self) Self` |
| `encryptLast` | `pub fn encryptLast(block_vec: Self, round_key_vec: Self) Self` |
| `decrypt` | `pub fn decrypt(block_vec: Self, inv_round_key_vec: Self) Self` |
| `decryptLast` | `pub fn decryptLast(block_vec: Self, inv_round_key_vec: Self) Self` |
| `xorBlocks` | `pub fn xorBlocks(block_vec1: Self, block_vec2: Self) Self` |
| `andBlocks` | `pub fn andBlocks(block_vec1: Self, block_vec2: Self) Self` |
| `orBlocks` | `pub fn orBlocks(block_vec1: Self, block_vec2: Self) Self` |
| `invMixColumns` | `pub fn invMixColumns(block_vec: Self) Self` |
| `invert` | `pub fn invert(key_schedule: Self) Self` |
| `AesEncryptCtx` | `pub fn AesEncryptCtx(comptime Aes: type) type` |
| `init` | `pub fn init(key: [Aes.key_bits / 8]u8) Self` |
| `encrypt` | `pub fn encrypt(ctx: Self, dst: *[16]u8, src: *const [16]u8) void` |
| `xor` | `pub fn xor(ctx: Self, dst: *[16]u8, src: *const [16]u8, counter: [16]u8) void` |
| `encryptWide` | `pub fn encryptWide(ctx: Self, comptime count: usize, dst: *[16 * count]u8, src: *const [16 * count]u8) void` |
| `xorWide` | `pub fn xorWide(ctx: Self, comptime count: usize, dst: *[16 * count]u8, src: *const [16 * count]u8, counters: [16 * count]u8) void` |
| `AesDecryptCtx` | `pub fn AesDecryptCtx(comptime Aes: type) type` |
| `initFromEnc` | `pub fn initFromEnc(ctx: AesEncryptCtx(Aes)) Self` |
| `init` | `pub fn init(key: [Aes.key_bits / 8]u8) Self` |
| `decrypt` | `pub fn decrypt(ctx: Self, dst: *[16]u8, src: *const [16]u8) void` |
| `decryptWide` | `pub fn decryptWide(ctx: Self, comptime count: usize, dst: *[16 * count]u8, src: *const [16 * count]u8) void` |
| `initEnc` | `pub fn initEnc(key: [key_bits / 8]u8) AesEncryptCtx(Aes128)` |
| `initDec` | `pub fn initDec(key: [key_bits / 8]u8) AesDecryptCtx(Aes128)` |
| `initEnc` | `pub fn initEnc(key: [key_bits / 8]u8) AesEncryptCtx(Aes256)` |
| `initDec` | `pub fn initDec(key: [key_bits / 8]u8) AesDecryptCtx(Aes256)` |

## crypto / aes_ccm

| Function | Signature |
|----------|-----------|
| `encrypt` | `pub fn encrypt( c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8, ) void` |
| `decrypt` | `pub fn decrypt( m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8, ) AuthenticationError!void` |

## crypto / aes_gcm

| Function | Signature |
|----------|-----------|
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) AuthenticationError!void` |

## crypto / aes_gcm_siv

| Function | Signature |
|----------|-----------|
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) AuthenticationError!void` |

## crypto / aes_ocb

| Function | Signature |
|----------|-----------|
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) AuthenticationError!void` |

## crypto / aes_siv

| Function | Signature |
|----------|-----------|
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: ?[]const u8, nonce: ?[]const u8, key: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: ?[]const u8, nonce: ?[]const u8, key: [key_length]u8) AuthenticationError!void` |
| `encryptWithAdVector` | `pub fn encryptWithAdVector(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const []const u8, key: [key_length]u8) void` |
| `decryptWithAdVector` | `pub fn decryptWithAdVector(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const []const u8, key: [key_length]u8) AuthenticationError!void` |

## crypto / argon2

| Function | Signature |
|----------|-----------|
| `fromLimits` | `pub fn fromLimits(ops_limit: u32, mem_limit: usize) Self` |
| `calcSize` | `pub fn calcSize(params: Params) usize` |
| `kdf` | `pub fn kdf( allocator: mem.Allocator, derived_key: []u8, password: []const u8, salt: []const u8, params: Params, mode: Mode, io: Io, ) KdfError!void` |
| `create` | `pub fn create( allocator: mem.Allocator, password: []const u8, params: Params, mode: Mode, buf: []u8, io: Io, ) HasherError![]const u8` |
| `verify` | `pub fn verify( allocator: mem.Allocator, str: []const u8, password: []const u8, io: Io, ) HasherError!void` |
| `strHash` | `pub fn strHash( password: []const u8, options: HashOptions, out: []u8, io: Io, ) Error![]const u8` |
| `strVerify` | `pub fn strVerify( str: []const u8, password: []const u8, options: VerifyOptions, io: Io, ) Error!void` |

## crypto / ascon

| Function | Signature |
|----------|-----------|
| `State` | `pub fn State(comptime endian: std.builtin.Endian) type` |
| `init` | `pub fn init(initial_state: [block_bytes]u8) Self` |
| `initFromWords` | `pub fn initFromWords(initial_state: [5]u64) Self` |
| `initXof` | `pub fn initXof() Self` |
| `initXofA` | `pub fn initXofA() Self` |
| `asBytes` | `pub fn asBytes(self: *Self) *[block_bytes]u8` |
| `endianSwap` | `pub fn endianSwap(self: *Self) void` |
| `setBytes` | `pub fn setBytes(self: *Self, bytes: []const u8) void` |
| `addByte` | `pub fn addByte(self: *Self, byte: u8, offset: usize) void` |
| `addBytes` | `pub fn addBytes(self: *Self, bytes: []const u8) void` |
| `extractBytes` | `pub fn extractBytes(self: *Self, out: []u8) void` |
| `xorBytes` | `pub fn xorBytes(self: *Self, out: []u8, in: []const u8) void` |
| `clear` | `pub fn clear(self: *Self, from: usize, to: usize) void` |
| `secureZero` | `pub fn secureZero(self: *Self) void` |
| `permuteR` | `pub fn permuteR(state: *Self, comptime rounds: u4) void` |
| `permute` | `pub fn permute(state: *Self) void` |
| `permuteRatchet` | `pub fn permuteRatchet(state: *Self, comptime rounds: u4, comptime rate: u6) void` |
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, k: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, k: [key_length]u8) AuthenticationError!void` |
| `init` | `pub fn init(options: Options) AsconHash256` |
| `hash` | `pub fn hash(b: []const u8, out: *[digest_length]u8, options: Options) void` |
| `update` | `pub fn update(self: *AsconHash256, b: []const u8) void` |
| `final` | `pub fn final(self: *AsconHash256, out: *[digest_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *AsconHash256) [digest_length]u8` |
| `init` | `pub fn init(options: Options) AsconXof128` |
| `hash` | `pub fn hash(bytes: []const u8, out: []u8, options: Options) void` |
| `update` | `pub fn update(self: *AsconXof128, b: []const u8) void` |
| `squeeze` | `pub fn squeeze(self: *AsconXof128, out: []u8) void` |
| `init` | `pub fn init(options: Options) AsconCxof128` |
| `hash` | `pub fn hash(bytes: []const u8, out: []u8, options: Options) void` |
| `update` | `pub fn update(self: *AsconCxof128, b: []const u8) void` |
| `squeeze` | `pub fn squeeze(self: *AsconCxof128, out: []u8) void` |

## crypto / bcrypt

| Function | Signature |
|----------|-----------|
| `bcrypt` | `pub fn bcrypt( password: []const u8, salt: *const [salt_length]u8, params: Params, ) [dk_length]u8` |
| `create` | `pub fn create(out: *[mac_length]u8, msg: []const u8, key: []const u8) void` |
| `init` | `pub fn init(key: []const u8) Self` |
| `update` | `pub fn update(self: *Self, msg: []const u8) void` |
| `final` | `pub fn final(self: *Self, out: *[mac_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [mac_length]u8` |
| `hash` | `pub fn hash(sha2pass: [Sha512.digest_length]u8, sha2salt: [Sha512.digest_length]u8) [32]u8` |
| `pbkdf` | `pub fn pbkdf(pass: []const u8, salt: []const u8, key: []u8, rounds: u32) !void` |
| `opensshKdf` | `pub fn opensshKdf(pass: []const u8, salt: []const u8, key: []u8, rounds: u32) !void` |
| `strHash` | `pub fn strHash( password: []const u8, options: HashOptions, out: []u8, io: std.Io, ) Error![]const u8` |
| `strHashWithSalt` | `pub fn strHashWithSalt( password: []const u8, options: HashOptions, out: []u8, salt: [salt_length]u8, ) Error![]const u8` |
| `strVerify` | `pub fn strVerify( str: []const u8, password: []const u8, options: VerifyOptions, ) Error!void` |

## crypto / benchmark

| Function | Signature |
|----------|-----------|
| `benchTime` | `pub fn benchTime(io: Io) i96` |
| `benchmarkHash` | `pub fn benchmarkHash(comptime Hash: anytype, comptime bytes: comptime_int, io: Io) !u64` |
| `benchmarkHashParallel` | `pub fn benchmarkHashParallel(comptime Hash: anytype, comptime bytes: comptime_int, allocator: mem.Allocator, io: std.Io) !u64` |
| `benchmarkMac` | `pub fn benchmarkMac(comptime Mac: anytype, comptime bytes: comptime_int, io: Io) !u64` |
| `benchmarkKeyExchange` | `pub fn benchmarkKeyExchange(comptime DhKeyExchange: anytype, comptime exchange_count: comptime_int, io: Io) !u64` |
| `benchmarkSignature` | `pub fn benchmarkSignature(comptime Signature: anytype, comptime signatures_count: comptime_int, io: std.Io) !u64` |
| `benchmarkSignatureVerification` | `pub fn benchmarkSignatureVerification(comptime Signature: anytype, comptime signatures_count: comptime_int, io: std.Io) !u64` |
| `benchmarkBatchSignatureVerification` | `pub fn benchmarkBatchSignatureVerification(comptime Signature: anytype, comptime signatures_count: comptime_int, io: std.Io) !u64` |
| `benchmarkKem` | `pub fn benchmarkKem(comptime Kem: anytype, comptime kems_count: comptime_int, io: std.Io) !u64` |
| `benchmarkKemDecaps` | `pub fn benchmarkKemDecaps(comptime Kem: anytype, comptime kems_count: comptime_int, io: std.Io) !u64` |
| `benchmarkKemKeyGen` | `pub fn benchmarkKemKeyGen(comptime Kem: anytype, comptime kems_count: comptime_int, io: std.Io) !u64` |
| `benchmarkAead` | `pub fn benchmarkAead(comptime Aead: anytype, comptime bytes: comptime_int, io: Io) !u64` |
| `benchmarkAes` | `pub fn benchmarkAes(comptime Aes: anytype, comptime count: comptime_int, io: Io) !u64` |
| `benchmarkAes8` | `pub fn benchmarkAes8(comptime Aes: anytype, comptime count: comptime_int, io: Io) !u64` |
| `main` | `pub fn main(init: std.process.Init) !void` |

## crypto / blake2

| Function | Signature |
|----------|-----------|
| `Blake2s` | `pub fn Blake2s(comptime out_bits: usize) type` |
| `init` | `pub fn init(options: Options) Self` |
| `hash` | `pub fn hash(b: []const u8, out: *[digest_length]u8, options: Options) void` |
| `update` | `pub fn update(d: *Self, b: []const u8) void` |
| `final` | `pub fn final(d: *Self, out: *[digest_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [digest_length]u8` |
| `Blake2b` | `pub fn Blake2b(comptime out_bits: usize) type` |
| `init` | `pub fn init(options: Options) Self` |
| `hash` | `pub fn hash(b: []const u8, out: *[digest_length]u8, options: Options) void` |
| `update` | `pub fn update(d: *Self, b: []const u8) void` |
| `final` | `pub fn final(d: *Self, out: *[digest_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [digest_length]u8` |

## crypto / blake3

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(options: Options) Blake3` |
| `initKdf` | `pub fn initKdf(context: []const u8, options: KdfOptions) Blake3` |
| `hash` | `pub fn hash(b: []const u8, out: []u8, options: Options) void` |
| `hashParallel` | `pub fn hashParallel(b: []const u8, out: []u8, options: Options, allocator: Allocator, io: Io) error` |
| `update` | `pub fn update(self: *Blake3, input: []const u8) void` |
| `updateParallel` | `pub fn updateParallel(self: *Blake3, input: []const u8, allocator: Allocator, io: Io) error` |
| `final` | `pub fn final(self: *const Blake3, out: []u8) void` |
| `finalizeSeek` | `pub fn finalizeSeek(self: *const Blake3, seek: u64, out: []u8) void` |
| `reset` | `pub fn reset(self: *Blake3) void` |

## crypto / cbc_mac

| Function | Signature |
|----------|-----------|
| `CbcMac` | `pub fn CbcMac(comptime BlockCipher: type) type` |
| `create` | `pub fn create(out: *[mac_length]u8, msg: []const u8, key: *const [key_length]u8) void` |
| `init` | `pub fn init(key: *const [key_length]u8) Self` |
| `update` | `pub fn update(self: *Self, msg: []const u8) void` |
| `final` | `pub fn final(self: *Self, out: *[mac_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [mac_length]u8` |

## crypto / Certificate

| Function | Signature |
|----------|-----------|
| `Hash` | `pub fn Hash(comptime algorithm: Algorithm) type` |
| `Curve` | `pub fn Curve(comptime curve: NamedCurve) type` |
| `slice` | `pub fn slice(p: Parsed, s: Slice) []const u8` |
| `issuer` | `pub fn issuer(p: Parsed) []const u8` |
| `subject` | `pub fn subject(p: Parsed) []const u8` |
| `commonName` | `pub fn commonName(p: Parsed) []const u8` |
| `signature` | `pub fn signature(p: Parsed) []const u8` |
| `pubKey` | `pub fn pubKey(p: Parsed) []const u8` |
| `message` | `pub fn message(p: Parsed) []const u8` |
| `subjectAltName` | `pub fn subjectAltName(p: Parsed) []const u8` |
| `verify` | `pub fn verify(parsed_subject: Parsed, parsed_issuer: Parsed, now_sec: i64) VerifyError!void` |
| `verifyHostName` | `pub fn verifyHostName(parsed_subject: Parsed, host_name: []const u8) VerifyHostNameError!void` |
| `parse` | `pub fn parse(cert: Certificate) ParseError!Parsed` |
| `verify` | `pub fn verify(subject: Certificate, issuer: Certificate, now_sec: i64) !void` |
| `contents` | `pub fn contents(cert: Certificate, elem: der.Element) []const u8` |
| `parseBitString` | `pub fn parseBitString(cert: Certificate, elem: der.Element) !der.Element.Slice` |
| `parseTime` | `pub fn parseTime(cert: Certificate, elem: der.Element) ParseTimeError!u64` |
| `toSeconds` | `pub fn toSeconds(date: Date) u64` |
| `parseTimeDigits` | `pub fn parseTimeDigits(text: *const [2]u8, min: u8, max: u8) !u8` |
| `parseYear4` | `pub fn parseYear4(text: *const [4]u8) !u16` |
| `parseAlgorithm` | `pub fn parseAlgorithm(bytes: []const u8, element: der.Element) ParseEnumError!Algorithm` |
| `parseAlgorithmCategory` | `pub fn parseAlgorithmCategory(bytes: []const u8, element: der.Element) ParseEnumError!AlgorithmCategory` |
| `parseAttribute` | `pub fn parseAttribute(bytes: []const u8, element: der.Element) ParseEnumError!Attribute` |
| `parseNamedCurve` | `pub fn parseNamedCurve(bytes: []const u8, element: der.Element) ParseEnumError!NamedCurve` |
| `parseExtensionId` | `pub fn parseExtensionId(bytes: []const u8, element: der.Element) ParseEnumError!ExtensionId` |
| `parseVersion` | `pub fn parseVersion(bytes: []const u8, version_elem: der.Element) ParseVersionError!Version` |
| `parse` | `pub fn parse(bytes: []const u8, index: u32) Element.ParseError!Element` |
| `fromBytes` | `pub fn fromBytes(comptime modulus_len: usize, msg: []const u8) [modulus_len]u8` |
| `verify` | `pub fn verify( comptime modulus_len: usize, sig: *const [modulus_len]u8, msg: []const u8, public_key: PublicKey, comptime Hash: type, ) VerifyError!void` |
| `concatVerify` | `pub fn concatVerify( comptime modulus_len: usize, sig: *const [modulus_len]u8, msg: []const []const u8, public_key: PublicKey, comptime Hash: type, ) VerifyError!void` |
| `fromBytes` | `pub fn fromBytes(comptime modulus_len: usize, msg: []const u8) [modulus_len]u8` |
| `verify` | `pub fn verify( comptime modulus_len: usize, sig: *const [modulus_len]u8, msg: []const u8, public_key: PublicKey, comptime Hash: type, ) VerifyError!void` |
| `concatVerify` | `pub fn concatVerify( comptime modulus_len: usize, sig: *const [modulus_len]u8, msg: []const []const u8, public_key: PublicKey, comptime Hash: type, ) VerifyError!void` |
| `fromBytes` | `pub fn fromBytes(pub_bytes: []const u8, modulus_bytes: []const u8) FromBytesError!PublicKey` |
| `parseDer` | `pub fn parseDer(pub_key: []const u8) ParseDerError!struct` |

## crypto / Certificate / Bundle

| Function | Signature |
|----------|-----------|
| `verify` | `pub fn verify(cb: Bundle, subject: Certificate.Parsed, now_sec: i64) VerifyError!void` |
| `find` | `pub fn find(cb: Bundle, subject_name: []const u8) ?u32` |
| `hash` | `pub fn hash(ctx: @This(), k: []const u8) u64` |
| `eql` | `pub fn eql(ctx: @This(), a: []const u8, b_key: der.Element.Slice) bool` |
| `deinit` | `pub fn deinit(cb: *Bundle, gpa: Allocator) void` |
| `rescan` | `pub fn rescan(cb: *Bundle, gpa: Allocator, io: Io, now: Io.Timestamp) RescanError!void` |
| `addCertsFromDirPath` | `pub fn addCertsFromDirPath( cb: *Bundle, gpa: Allocator, io: Io, dir: Io.Dir, sub_dir_path: []const u8, ) AddCertsFromDirPathError!void` |
| `addCertsFromDirPathAbsolute` | `pub fn addCertsFromDirPathAbsolute( cb: *Bundle, gpa: Allocator, io: Io, now: Io.Timestamp, abs_dir_path: []const u8, ) AddCertsFromDirPathError!void` |
| `addCertsFromDir` | `pub fn addCertsFromDir(cb: *Bundle, gpa: Allocator, io: Io, now: Io.Timestamp, iterable_dir: Io.Dir) AddCertsFromDirError!void` |
| `addCertsFromFilePathAbsolute` | `pub fn addCertsFromFilePathAbsolute( cb: *Bundle, gpa: Allocator, io: Io, now: Io.Timestamp, abs_file_path: []const u8, ) AddCertsFromFilePathError!void` |
| `addCertsFromFilePath` | `pub fn addCertsFromFilePath( cb: *Bundle, gpa: Allocator, io: Io, now: Io.Timestamp, dir: Io.Dir, sub_file_path: []const u8, ) AddCertsFromFilePathError!void` |
| `addCertsFromFile` | `pub fn addCertsFromFile(cb: *Bundle, gpa: Allocator, file_reader: *Io.File.Reader, now_sec: i64) AddCertsFromFileError!void` |
| `parseCert` | `pub fn parseCert(cb: *Bundle, gpa: Allocator, decoded_start: u32, now_sec: i64) ParseCertError!void` |
| `hash` | `pub fn hash(ctx: MapContext, k: der.Element.Slice) u64` |
| `eql` | `pub fn eql(ctx: MapContext, a: der.Element.Slice, b: der.Element.Slice) bool` |

## crypto / Certificate / Bundle / macos

| Function | Signature |
|----------|-----------|
| `rescanMac` | `pub fn rescanMac(cb: *Bundle, gpa: Allocator, io: Io, now: Io.Timestamp) RescanMacError!void` |

## crypto / Certificate / Chain

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(chain: *Chain) void` |
| `addCert` | `pub fn addCert(chain: *Chain, cert: []const u8) std.Io.UnexpectedError!void` |
| `verify` | `pub fn verify(chain: *const Chain, now: std.Io.Timestamp) VerifyError!void` |

## crypto / chacha20

| Function | Signature |
|----------|-----------|
| `xor` | `pub fn xor(out: []u8, in: []const u8, counter: u32, key: [key_length]u8, nonce: [nonce_length]u8) void` |
| `stream` | `pub fn stream(out: []u8, counter: u32, key: [key_length]u8, nonce: [nonce_length]u8) void` |
| `xor` | `pub fn xor(out: []u8, in: []const u8, counter: u64, key: [key_length]u8, nonce: [nonce_length]u8) void` |
| `stream` | `pub fn stream(out: []u8, counter: u64, key: [key_length]u8, nonce: [nonce_length]u8) void` |
| `xor` | `pub fn xor(out: []u8, in: []const u8, counter: u32, key: [key_length]u8, nonce: [nonce_length]u8) void` |
| `stream` | `pub fn stream(out: []u8, counter: u32, key: [key_length]u8, nonce: [nonce_length]u8) void` |
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, k: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, k: [key_length]u8) AuthenticationError!void` |
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, k: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, k: [key_length]u8) AuthenticationError!void` |

## crypto / cmac

| Function | Signature |
|----------|-----------|
| `Cmac` | `pub fn Cmac(comptime BlockCipher: type) type` |
| `create` | `pub fn create(out: *[mac_length]u8, msg: []const u8, key: *const [key_length]u8) void` |
| `init` | `pub fn init(key: *const [key_length]u8) Self` |
| `update` | `pub fn update(self: *Self, msg: []const u8) void` |
| `final` | `pub fn final(self: *Self, out: *[mac_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [mac_length]u8` |

## crypto / codecs / asn1

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(number: Tag.Number, constructed: bool, class: Tag.Class) Tag` |
| `universal` | `pub fn universal(number: Tag.Number, constructed: bool) Tag` |
| `decode` | `pub fn decode(reader: *std.Io.Reader) !Tag` |
| `encodeToSlice` | `pub fn encodeToSlice(self: Tag, buf: *[max_encoded_len]u8) []const u8` |
| `encode` | `pub fn encode(self: Tag, writer: *std.Io.Writer) std.Io.Writer.Error!void` |
| `toExpected` | `pub fn toExpected(self: Tag) ExpectedTag` |
| `fromZig` | `pub fn fromZig(comptime T: type) Tag` |
| `len` | `pub fn len(self: Slice) Index` |
| `view` | `pub fn view(self: Slice, bytes: []const u8) []const u8` |
| `decode` | `pub fn decode(bytes: []const u8, index: Index) DecodeError!Element` |
| `decodeHeader` | `pub fn decodeHeader(bytes: []const u8, index: Index) DecodeError!Element` |
| `init` | `pub fn init(number: ?Tag.Number, constructed: ?bool, class: ?Tag.Class) ExpectedTag` |
| `primitive` | `pub fn primitive(number: ?Tag.Number) ExpectedTag` |
| `match` | `pub fn match(self: ExpectedTag, tag: Tag) bool` |
| `initExplicit` | `pub fn initExplicit(number: std.meta.Tag(Tag.Number), class: Tag.Class) FieldTag` |
| `initImplicit` | `pub fn initImplicit(number: std.meta.Tag(Tag.Number), class: Tag.Class) FieldTag` |
| `fromContainer` | `pub fn fromContainer(comptime Container: type, comptime field_name: []const u8) ?FieldTag` |
| `toTag` | `pub fn toTag(self: FieldTag) Tag` |
| `bitLen` | `pub fn bitLen(self: BitString) usize` |
| `decodeDer` | `pub fn decodeDer(decoder: *der.Decoder) !BitString` |
| `encodeDer` | `pub fn encodeDer(self: BitString, encoder: *der.Encoder) !void` |
| `decodeDer` | `pub fn decodeDer(decoder: *der.Decoder) !Unsigned` |
| `encodeDer` | `pub fn encodeDer(self: Unsigned, encoder: *der.Encoder) !void` |
| `copyPadded` | `pub fn copyPadded(self: Unsigned, out: []u8) error` |
| `Opaque` | `pub fn Opaque(comptime tag: Tag) type` |
| `decodeDer` | `pub fn decodeDer(decoder: *der.Decoder) !@This()` |
| `encodeDer` | `pub fn encodeDer(self: @This(), encoder: *der.Encoder) !void` |
| `decodeDer` | `pub fn decodeDer(decoder: *der.Decoder) !@This()` |
| `encodeDer` | `pub fn encodeDer(self: @This(), encoder: *der.Encoder) !void` |

## crypto / codecs / asn1 / der

| Function | Signature |
|----------|-----------|
| `decode` | `pub fn decode(comptime T: type, encoded: []const u8) !T` |
| `encode` | `pub fn encode(allocator: std.mem.Allocator, value: anytype) ![]u8` |

## crypto / codecs / asn1 / der / ArrayListReverse

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(allocator: Allocator) ArrayListReverse` |
| `deinit` | `pub fn deinit(self: *ArrayListReverse) void` |
| `ensureCapacity` | `pub fn ensureCapacity(self: *ArrayListReverse, new_capacity: usize) Error!void` |
| `prependSlice` | `pub fn prependSlice(self: *ArrayListReverse, data: []const u8) Error!void` |
| `clearAndFree` | `pub fn clearAndFree(self: *ArrayListReverse) void` |
| `toOwnedSlice` | `pub fn toOwnedSlice(self: *ArrayListReverse) Error![]u8` |

## crypto / codecs / asn1 / der / Decoder

| Function | Signature |
|----------|-----------|
| `any` | `pub fn any(self: *Decoder, comptime T: type) !T` |
| `sequence` | `pub fn sequence(self: *Decoder) !Element` |
| `element` | `pub fn element( self: *Decoder, expected: ExpectedTag, ) (error` |
| `view` | `pub fn view(self: Decoder, elem: Element) []const u8` |

## crypto / codecs / asn1 / der / Encoder

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(allocator: std.mem.Allocator) Encoder` |
| `initBuffer` | `pub fn initBuffer(buf: []u8) Encoder` |
| `deinit` | `pub fn deinit(self: *Encoder) void` |
| `any` | `pub fn any(self: *Encoder, val: anytype) !void` |
| `tag` | `pub fn tag(self: *Encoder, tag_: Tag) !void` |
| `length` | `pub fn length(self: *Encoder, len: usize) !void` |
| `tagBytes` | `pub fn tagBytes(self: *Encoder, tag_: Tag, bytes: []const u8) !void` |
| `prependBytes` | `pub fn prependBytes(self: *Encoder, bytes: []const u8) !void` |

## crypto / codecs / asn1 / Oid

| Function | Signature |
|----------|-----------|
| `fromDot` | `pub fn fromDot(dot_notation: []const u8, out: []u8) InitError!Oid` |
| `toDot` | `pub fn toDot(self: Oid, writer: *std.Io.Writer) std.Io.Writer.Error!void` |
| `init` | `pub fn init(comptime hex: []const u8, dot_notation: []const u8) TestCase` |
| `decodeDer` | `pub fn decodeDer(decoder: *der.Decoder) !Oid` |
| `encodeDer` | `pub fn encodeDer(self: Oid, encoder: *der.Encoder) !void` |
| `fromDotComptime` | `pub fn fromDotComptime(comptime dot_notation: []const u8) Oid` |
| `StaticMap` | `pub fn StaticMap(comptime Enum: type) type` |
| `oidToEnum` | `pub fn oidToEnum(self: @This(), encoded: []const u8) ?Enum` |
| `enumToOid` | `pub fn enumToOid(self: @This(), value: Enum) Oid` |
| `initComptime` | `pub fn initComptime(comptime key_pairs: anytype) ReturnType` |

## crypto / codecs / base64_hex_ct

| Function | Signature |
|----------|-----------|
| `encode` | `pub fn encode(encoded: []u8, bin: []const u8, comptime case: std.fmt.Case) error` |
| `decode` | `pub fn decode(bin: []u8, encoded: []const u8) error` |
| `decode` | `pub fn decode( self: DecoderWithIgnore, bin: []u8, encoded: []const u8, ) error` |
| `decodedLenForSlice` | `pub fn decodedLenForSlice(decoder: DecoderWithIgnore, encoded: []const u8) !usize` |
| `decodedLenUpperBound` | `pub fn decodedLenUpperBound(hex_len: usize) usize` |
| `decoderWithIgnore` | `pub fn decoderWithIgnore(ignore_chars: []const u8) error` |
| `encodedLen` | `pub fn encodedLen(bin_len: usize, variant: Variant) usize` |
| `decodedLen` | `pub fn decodedLen(b64_len: usize, variant: Variant) !usize` |
| `encode` | `pub fn encode(encoded: []u8, bin: []const u8, comptime variant: Variant) error` |
| `decode` | `pub fn decode(bin: []u8, encoded: []const u8, comptime variant: Variant) error` |
| `decode` | `pub fn decode( self: DecoderWithIgnore, bin: []u8, encoded: []const u8, comptime variant: Variant, ) error` |
| `decodedLenForSlice` | `pub fn decodedLenForSlice(decoder: DecoderWithIgnore, encoded: []const u8, variant: Variant) !usize` |
| `decodedLenUpperBound` | `pub fn decodedLenUpperBound(b64_len: usize) usize` |
| `decoderWithIgnore` | `pub fn decoderWithIgnore(ignore_chars: []const u8) error` |

## crypto / codecs / pem

| Function | Signature |
|----------|-----------|
| `Block` | `pub fn Block(comptime Label: type) type` |
| `decode` | `pub fn decode(comptime Label: type, out: []u8, text: []const u8) (EncodingError || error` |
| `encodedLen` | `pub fn encodedLen(label: anytype, data_length: usize) usize` |
| `encode` | `pub fn encode(out: []u8, label: anytype, data: []const u8) []u8` |
| `encodeTo` | `pub fn encodeTo(w: *Writer, label: anytype, data: []const u8) Writer.Error!void` |

## crypto / ecdsa

| Function | Signature |
|----------|-----------|
| `Ecdsa` | `pub fn Ecdsa(comptime C: type, comptime H: type) type` |
| `fromBytes` | `pub fn fromBytes(bytes: [encoded_length]u8) !SecretKey` |
| `toBytes` | `pub fn toBytes(sk: SecretKey) [encoded_length]u8` |
| `fromSec1` | `pub fn fromSec1(sec1: []const u8) !PublicKey` |
| `toCompressedSec1` | `pub fn toCompressedSec1(pk: PublicKey) [compressed_sec1_encoded_length]u8` |
| `toUncompressedSec1` | `pub fn toUncompressedSec1(pk: PublicKey) [uncompressed_sec1_encoded_length]u8` |
| `verifier` | `pub fn verifier(sig: Signature, public_key: PublicKey) Verifier.InitError!Verifier` |
| `verify` | `pub fn verify(sig: Signature, msg: []const u8, public_key: PublicKey) VerifyError!void` |
| `verifyPrehashed` | `pub fn verifyPrehashed(sig: Signature, msg_hash: [Hash.digest_length]u8, public_key: PublicKey) VerifyError!void` |
| `toBytes` | `pub fn toBytes(sig: Signature) [encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(bytes: [encoded_length]u8) Signature` |
| `toDer` | `pub fn toDer(sig: Signature, buf: *[der_encoded_length_max]u8) []u8` |
| `fromDer` | `pub fn fromDer(der: []const u8) EncodingError!Signature` |
| `update` | `pub fn update(self: *Signer, data: []const u8) void` |
| `finalize` | `pub fn finalize(self: *Signer) (IdentityElementError || NonCanonicalError)!Signature` |
| `update` | `pub fn update(self: *Verifier, data: []const u8) void` |
| `verify` | `pub fn verify(self: *Verifier) VerifyError!void` |
| `generateDeterministic` | `pub fn generateDeterministic(seed: [seed_length]u8) IdentityElementError!KeyPair` |
| `generate` | `pub fn generate(io: std.Io) KeyPair` |
| `fromSecretKey` | `pub fn fromSecretKey(secret_key: SecretKey) IdentityElementError!KeyPair` |
| `sign` | `pub fn sign(key_pair: KeyPair, msg: []const u8, noise: ?[noise_length]u8) (IdentityElementError || NonCanonicalError)!Signature` |
| `signPrehashed` | `pub fn signPrehashed(key_pair: KeyPair, msg_hash: [Hash.digest_length]u8, noise: ?[noise_length]u8) (IdentityElementError || NonCanonicalError)!Signature` |
| `signer` | `pub fn signer(key_pair: KeyPair, noise: ?[noise_length]u8) !Signer` |

## crypto / ff

| Function | Signature |
|----------|-----------|
| `Uint` | `pub fn Uint(comptime max_bits: comptime_int) type` |
| `fromPrimitive` | `pub fn fromPrimitive(comptime T: type, init_value: T) OverflowError!Self` |
| `toPrimitive` | `pub fn toPrimitive(self: Self, comptime T: type) OverflowError!T` |
| `toBytes` | `pub fn toBytes(self: Self, bytes: []u8, comptime endian: Endian) OverflowError!void` |
| `fromBytes` | `pub fn fromBytes(bytes: []const u8, comptime endian: Endian) OverflowError!Self` |
| `eql` | `pub fn eql(x: Self, y: Self) bool` |
| `compare` | `pub fn compare(x: Self, y: Self) math.Order` |
| `isZero` | `pub fn isZero(x: Self) bool` |
| `isOdd` | `pub fn isOdd(x: Self) bool` |
| `isOne` | `pub fn isOne(x: Self) bool` |
| `addWithOverflow` | `pub fn addWithOverflow(x: *Self, y: Self) u1` |
| `subWithOverflow` | `pub fn subWithOverflow(x: *Self, y: Self) u1` |
| `mulAddWithOverflow` | `pub fn mulAddWithOverflow(acc: *Self, x: Self, y: Self) u1` |
| `bitLenPublic` | `pub fn bitLenPublic(x: Self) usize` |
| `trailingZeroBitsPublic` | `pub fn trailingZeroBitsPublic(x: Self) usize` |
| `shiftRightPublic` | `pub fn shiftRightPublic(x: *Self, shift: usize) void` |
| `divRemPublic` | `pub fn divRemPublic(x: *Self, divisor: usize) DivisionByZeroError!usize` |
| `gcdPublic` | `pub fn gcdPublic(x: Self, y: Self) DivisionByZeroError!Self` |
| `fromPrimitive` | `pub fn fromPrimitive(comptime T: type, m: Modulus(bits), x: T) (OverflowError || FieldElementError)!Self` |
| `toPrimitive` | `pub fn toPrimitive(self: Self, comptime T: type) (OverflowError || RepresentationError)!T` |
| `fromBytes` | `pub fn fromBytes(m: Modulus(bits), bytes: []const u8, comptime endian: Endian) (OverflowError || FieldElementError)!Self` |
| `fromBytesReduced` | `pub fn fromBytesReduced(m: Modulus(bits), bytes: []const u8, comptime endian: Endian) OverflowError!Self` |
| `toBytes` | `pub fn toBytes(self: Self, bytes: []u8, comptime endian: Endian) (OverflowError || RepresentationError)!void` |
| `eql` | `pub fn eql(x: Self, y: Self) bool` |
| `compare` | `pub fn compare(x: Self, y: Self) math.Order` |
| `isZero` | `pub fn isZero(self: Self) bool` |
| `isOdd` | `pub fn isOdd(self: Self) bool` |
| `Modulus` | `pub fn Modulus(comptime max_bits: comptime_int) type` |
| `bits` | `pub fn bits(self: Self) usize` |
| `encodedLen` | `pub fn encodedLen(self: Self) usize` |
| `one` | `pub fn one(self: Self) Fe` |
| `isOne` | `pub fn isOne(self: Self, x: Fe) bool` |
| `isMinusOne` | `pub fn isMinusOne(self: Self, x: Fe) bool` |
| `fromUint` | `pub fn fromUint(v_: FeUint) InvalidModulusError!Self` |
| `fromPrimitive` | `pub fn fromPrimitive(comptime T: type, x: T) (InvalidModulusError || OverflowError)!Self` |
| `fromBytes` | `pub fn fromBytes(bytes: []const u8, comptime endian: Endian) (InvalidModulusError || OverflowError)!Self` |
| `fromUintSecret` | `pub fn fromUintSecret(v: FeUint, announced_bits: usize) (InvalidModulusError || OverflowError)!Self` |
| `fromUintWithOptions` | `pub fn fromUintWithOptions(v_: FeUint, options: Options) InvalidModulusError!Self` |
| `fromPrimitiveWithOptions` | `pub fn fromPrimitiveWithOptions(comptime T: type, x: T, options: Options) (InvalidModulusError || OverflowError)!Self` |
| `fromBytesWithOptions` | `pub fn fromBytesWithOptions(bytes: []const u8, comptime endian: Endian, options: Options) (InvalidModulusError || OverflowError)!Self` |
| `fromProduct` | `pub fn fromProduct(a: FeUint, b: FeUint) (InvalidModulusError || OverflowError)!Self` |
| `fromProductWithOptions` | `pub fn fromProductWithOptions(a: FeUint, b: FeUint, options: Options) (InvalidModulusError || OverflowError)!Self` |
| `toBytes` | `pub fn toBytes(self: Self, bytes: []u8, comptime endian: Endian) OverflowError!void` |
| `toUint` | `pub fn toUint(self: Self) FeUint` |
| `rejectNonCanonical` | `pub fn rejectNonCanonical(self: Self, fe: Fe) error` |
| `add` | `pub fn add(self: Self, x: Fe, y: Fe) Fe` |
| `sub` | `pub fn sub(self: Self, x: Fe, y: Fe) Fe` |
| `subOne` | `pub fn subOne(self: Self, x: Fe) Fe` |
| `invertPublic` | `pub fn invertPublic(self: Self, x: Fe) ?Fe` |
| `invert` | `pub fn invert(self: Self, x: Fe) ?Fe` |
| `invertBatch` | `pub fn invertBatch(self: Self, comptime count: usize, xs_: [count]Fe) ?[count]Fe` |
| `toMontgomery` | `pub fn toMontgomery(self: Self, x: *Fe) RepresentationError!void` |
| `fromMontgomery` | `pub fn fromMontgomery(self: Self, x: *Fe) RepresentationError!void` |
| `reduce` | `pub fn reduce(self: Self, x: anytype) Fe` |
| `mul` | `pub fn mul(self: Self, x: Fe, y: Fe) Fe` |
| `sq` | `pub fn sq(self: Self, x: Fe) Fe` |
| `pow` | `pub fn pow(self: Self, x: Fe, e: Fe) (NullExponentError || RepresentationError)!Fe` |
| `powPublic` | `pub fn powPublic(self: Self, x: Fe, e: Fe) (NullExponentError || RepresentationError)!Fe` |
| `powWithEncodedExponent` | `pub fn powWithEncodedExponent(self: Self, x: Fe, e: []const u8, endian: Endian) NullExponentError!Fe` |
| `powWithEncodedPublicExponent` | `pub fn powWithEncodedPublicExponent(self: Self, x: Fe, e: []const u8, endian: Endian) NullExponentError!Fe` |

## crypto / ghash_polyval

| Function | Signature |
|----------|-----------|
| `initForBlockCount` | `pub fn initForBlockCount(key: *const [key_length]u8, block_count: usize) Self` |
| `init` | `pub fn init(key: *const [key_length]u8) Self` |
| `update` | `pub fn update(st: *Self, m: []const u8) void` |
| `pad` | `pub fn pad(st: *Self) void` |
| `final` | `pub fn final(st: *Self, out: *[mac_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [mac_length]u8` |
| `create` | `pub fn create(out: *[mac_length]u8, msg: []const u8, key: *const [key_length]u8) void` |

## crypto / hash_composition

| Function | Signature |
|----------|-----------|
| `Composition` | `pub fn Composition(comptime H1: type, comptime H2: type) type` |
| `init` | `pub fn init(options: Options) Self` |
| `hash` | `pub fn hash(b: []const u8, out: *[digest_length]u8, options: Options) void` |
| `update` | `pub fn update(d: *Self, b: []const u8) void` |
| `final` | `pub fn final(d: *Self, out: *[digest_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [digest_length]u8` |

## crypto / hkdf

| Function | Signature |
|----------|-----------|
| `Hkdf` | `pub fn Hkdf(comptime Hmac: type) type` |
| `extract` | `pub fn extract(salt: []const u8, ikm: []const u8) [prk_length]u8` |
| `extractInit` | `pub fn extractInit(salt: []const u8) Hmac` |
| `expand` | `pub fn expand(out: []u8, ctx: []const u8, prk: [prk_length]u8) void` |

## crypto / hmac

| Function | Signature |
|----------|-----------|
| `Hmac` | `pub fn Hmac(comptime Hash: type) type` |
| `create` | `pub fn create(out: *[mac_length]u8, msg: []const u8, key: []const u8) void` |
| `init` | `pub fn init(key: []const u8) Self` |
| `update` | `pub fn update(ctx: *Self, msg: []const u8) void` |
| `final` | `pub fn final(ctx: *Self, out: *[mac_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [mac_length]u8` |

## crypto / hybrid_kem

| Function | Signature |
|----------|-----------|
| `HybridKem` | `pub fn HybridKem(comptime params: Params) type` |
| `toBytes` | `pub fn toBytes(self: PublicKey) [encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(buf: *const [encoded_length]u8) PublicKey` |
| `encaps` | `pub fn encaps(pk: PublicKey, io: std.Io) !EncapsulatedSecret` |
| `encapsDeterministic` | `pub fn encapsDeterministic(pk: PublicKey, seed: *const [encaps_seed_length]u8) !EncapsulatedSecret` |
| `toBytes` | `pub fn toBytes(self: SecretKey) [encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(buf: *const [encoded_length]u8) SecretKey` |
| `decaps` | `pub fn decaps(self: SecretKey, ct: *const [params.Nct]u8) ![params.Nss]u8` |
| `generateDeterministic` | `pub fn generateDeterministic(seed: [params.Nseed]u8) !KeyPair` |
| `generate` | `pub fn generate(io: std.Io) !KeyPair` |
| `randomScalar` | `pub fn randomScalar(seed: *const [seed_length]u8) ![scalar_length]u8` |
| `mul` | `pub fn mul(p: Curve, scalar: [scalar_length]u8) !Curve` |
| `mulBase` | `pub fn mulBase(scalar: [scalar_length]u8) !Curve` |
| `elementToSharedSecret` | `pub fn elementToSharedSecret(p: Curve) [scalar_length]u8` |
| `encodePoint` | `pub fn encodePoint(p: Curve) [element_length]u8` |
| `decodePoint` | `pub fn decodePoint(bytes: *const [element_length]u8) !Curve` |
| `randomScalar` | `pub fn randomScalar(seed: *const [seed_length]u8) ![scalar_length]u8` |
| `mulBase` | `pub fn mulBase(scalar: [scalar_length]u8) ![element_length]u8` |
| `mul` | `pub fn mul(point: [element_length]u8, scalar: [scalar_length]u8) ![scalar_length]u8` |
| `elementToSharedSecret` | `pub fn elementToSharedSecret(ss: [scalar_length]u8) [scalar_length]u8` |
| `encodePoint` | `pub fn encodePoint(p: [element_length]u8) [element_length]u8` |
| `decodePoint` | `pub fn decodePoint(bytes: *const [element_length]u8) ![element_length]u8` |

## crypto / isap

| Function | Signature |
|----------|-----------|
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, key: [key_length]u8) AuthenticationError!void` |

## crypto / kangarootwelve

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(options: Options) Self` |
| `update` | `pub fn update(self: *Self, data: []const u8) void` |
| `updateParallel` | `pub fn updateParallel(self: *Self, data: []const u8, allocator: Allocator, io: Io) error` |
| `final` | `pub fn final(self: *Self, out: []u8) void` |
| `hash` | `pub fn hash(message: []const u8, out: []u8, options: Options) !void` |
| `hashParallel` | `pub fn hashParallel(message: []const u8, out: []u8, options: Options, allocator: Allocator, io: Io) error` |

## crypto / keccak_p

| Function | Signature |
|----------|-----------|
| `KeccakF` | `pub fn KeccakF(comptime f: u11) type` |
| `init` | `pub fn init(bytes: [block_bytes]u8) Self` |
| `asBytes` | `pub fn asBytes(self: *Self) *[block_bytes]u8` |
| `endianSwap` | `pub fn endianSwap(self: *Self) void` |
| `setBytes` | `pub fn setBytes(self: *Self, bytes: []const u8) void` |
| `addByte` | `pub fn addByte(self: *Self, byte: u8, offset: usize) void` |
| `addBytes` | `pub fn addBytes(self: *Self, bytes: []const u8) void` |
| `extractBytes` | `pub fn extractBytes(self: *Self, out: []u8) void` |
| `xorBytes` | `pub fn xorBytes(self: *Self, out: []u8, in: []const u8) void` |
| `clear` | `pub fn clear(self: *Self, from: usize, to: usize) void` |
| `secureZero` | `pub fn secureZero(self: *Self) void` |
| `permuteR` | `pub fn permuteR(self: *Self, comptime rounds: u5) void` |
| `permute` | `pub fn permute(self: *Self) void` |
| `State` | `pub fn State(comptime f: u11, comptime capacity: u11, comptime rounds: u5) type` |
| `absorb` | `pub fn absorb(self: *Self, bytes: []const u8) void` |
| `init` | `pub fn init(bytes: [f / 8]u8, delim: u8) Self` |
| `permute` | `pub fn permute(self: *Self) void` |
| `fillBlock` | `pub fn fillBlock(self: *Self) void` |
| `pad` | `pub fn pad(self: *Self) void` |
| `squeeze` | `pub fn squeeze(self: *Self, out: []u8) void` |

## crypto / md5

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(options: Options) Self` |
| `hash` | `pub fn hash(data: []const u8, out: *[digest_length]u8, options: Options) void` |
| `hashResult` | `pub fn hashResult(data: []const u8) [digest_length]u8` |
| `update` | `pub fn update(d: *Self, b: []const u8) void` |
| `final` | `pub fn final(d: *Self, out: *[digest_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [digest_length]u8` |

## crypto / ml_dsa

| Function | Signature |
|----------|-----------|
| `toBytes` | `pub fn toBytes(self: PublicKey) [encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(bytes: [encoded_length]u8) !PublicKey` |
| `toBytes` | `pub fn toBytes(self: SecretKey) [encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(bytes: [encoded_length]u8) !SecretKey` |
| `public` | `pub fn public(self: *const SecretKey) PublicKey` |
| `signer` | `pub fn signer(self: *const SecretKey, noise: ?[noise_length]u8) !Signer` |
| `signerWithContext` | `pub fn signerWithContext(self: *const SecretKey, noise: ?[noise_length]u8, context: []const u8) ContextTooLongError!Signer` |
| `newKeyFromSeed` | `pub fn newKeyFromSeed(seed: *const [seed_length]u8) struct` |
| `toBytes` | `pub fn toBytes(self: Signature) [encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(bytes: [encoded_length]u8) EncodingError!Signature` |
| `verify` | `pub fn verify( sig: Signature, msg: []const u8, public_key: PublicKey, ) VerifyError!void` |
| `verifyWithContext` | `pub fn verifyWithContext( sig: Signature, msg: []const u8, public_key: PublicKey, context: []const u8, ) VerifyError!void` |
| `verifier` | `pub fn verifier(self: Signature, public_key: PublicKey) !Verifier` |
| `verifierWithContext` | `pub fn verifierWithContext(self: Signature, public_key: PublicKey, context: []const u8) ContextTooLongError!Verifier` |
| `init` | `pub fn init(secret_key: *const SecretKey, noise: ?[noise_length]u8, context: []const u8) ContextTooLongError!Signer` |
| `update` | `pub fn update(self: *Signer, data: []const u8) void` |
| `finalize` | `pub fn finalize(self: *Signer) Signature` |
| `init` | `pub fn init(signature: Signature, public_key: PublicKey, context: []const u8) ContextTooLongError!Verifier` |
| `update` | `pub fn update(self: *Verifier, data: []const u8) void` |
| `verify` | `pub fn verify(self: *Verifier) SignatureVerificationError!void` |
| `generate` | `pub fn generate(io: std.Io) KeyPair` |
| `generateDeterministic` | `pub fn generateDeterministic(seed: [32]u8) !KeyPair` |
| `fromSecretKey` | `pub fn fromSecretKey(sk: SecretKey) !KeyPair` |
| `signer` | `pub fn signer(self: *const KeyPair, noise: ?[noise_length]u8) !Signer` |
| `signerWithContext` | `pub fn signerWithContext(self: *const KeyPair, noise: ?[noise_length]u8, context: []const u8) ContextTooLongError!Signer` |
| `sign` | `pub fn sign( kp: KeyPair, msg: []const u8, noise: ?[noise_length]u8, ) !Signature` |
| `signWithContext` | `pub fn signWithContext( kp: KeyPair, msg: []const u8, noise: ?[noise_length]u8, context: []const u8, ) ContextTooLongError!Signature` |

## crypto / ml_kem

| Function | Signature |
|----------|-----------|
| `encaps` | `pub fn encaps(pk: PublicKey, io: std.Io) EncapsulatedSecret` |
| `encapsDeterministic` | `pub fn encapsDeterministic(pk: PublicKey, seed: *const [encaps_seed_length]u8) EncapsulatedSecret` |
| `toBytes` | `pub fn toBytes(pk: PublicKey) [encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(buf: *const [encoded_length]u8) errors.NonCanonicalError!PublicKey` |
| `decaps` | `pub fn decaps(sk: SecretKey, ct: *const [ciphertext_length]u8) ![shared_length]u8` |
| `toBytes` | `pub fn toBytes(sk: SecretKey) [encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(buf: *const [encoded_length]u8) errors.NonCanonicalError!SecretKey` |
| `generateDeterministic` | `pub fn generateDeterministic(seed: [seed_length]u8) !KeyPair` |
| `generate` | `pub fn generate(io: std.Io) KeyPair` |

## crypto / modes

| Function | Signature |
|----------|-----------|
| `ctr` | `pub fn ctr(comptime BlockCipher: anytype, block_cipher: BlockCipher, dst: []u8, src: []const u8, iv: [BlockCipher.block_length]u8, endian: std.builtin.Endian) void` |
| `ctrSlice` | `pub fn ctrSlice( comptime BlockCipher: anytype, block_cipher: BlockCipher, dst: []u8, src: []const u8, iv: [BlockCipher.block_length]u8, endian: std.builtin.Endian, comptime counter_offset: usize, comptime counter_size: usize, ) void` |

## crypto / pbkdf2

| Function | Signature |
|----------|-----------|
| `pbkdf2` | `pub fn pbkdf2(dk: []u8, password: []const u8, salt: []const u8, rounds: u32, comptime Prf: type) (WeakParametersError || OutputTooLongError)!void` |

## crypto / pcurves / common

| Function | Signature |
|----------|-----------|
| `Field` | `pub fn Field(comptime params: FieldParams) type` |
| `rejectNonCanonical` | `pub fn rejectNonCanonical(s_: [encoded_length]u8, endian: std.builtin.Endian) NonCanonicalError!void` |
| `orderSwap` | `pub fn orderSwap(s: [encoded_length]u8) [encoded_length]u8` |
| `fromBytes` | `pub fn fromBytes(s_: [encoded_length]u8, endian: std.builtin.Endian) NonCanonicalError!Fe` |
| `toBytes` | `pub fn toBytes(fe: Fe, endian: std.builtin.Endian) [encoded_length]u8` |
| `fromInt` | `pub fn fromInt(comptime x: IntRepr) NonCanonicalError!Fe` |
| `toInt` | `pub fn toInt(fe: Fe) IntRepr` |
| `isZero` | `pub fn isZero(fe: Fe) bool` |
| `equivalent` | `pub fn equivalent(a: Fe, b: Fe) bool` |
| `isOdd` | `pub fn isOdd(fe: Fe) bool` |
| `cMov` | `pub fn cMov(fe: *Fe, a: Fe, c: u1) void` |
| `add` | `pub fn add(a: Fe, b: Fe) Fe` |
| `sub` | `pub fn sub(a: Fe, b: Fe) Fe` |
| `dbl` | `pub fn dbl(a: Fe) Fe` |
| `mul` | `pub fn mul(a: Fe, b: Fe) Fe` |
| `sq` | `pub fn sq(a: Fe) Fe` |
| `pow` | `pub fn pow(a: Fe, comptime T: type, comptime n: T) Fe` |
| `neg` | `pub fn neg(a: Fe) Fe` |
| `invert` | `pub fn invert(a: Fe) Fe` |
| `isSquare` | `pub fn isSquare(x2: Fe) bool` |
| `sqrt` | `pub fn sqrt(x2: Fe) NotSquareError!Fe` |

## crypto / pcurves / p256

| Function | Signature |
|----------|-----------|
| `rejectIdentity` | `pub fn rejectIdentity(p: P256) IdentityElementError!void` |
| `fromAffineCoordinates` | `pub fn fromAffineCoordinates(p: AffineCoordinates) EncodingError!P256` |
| `fromSerializedAffineCoordinates` | `pub fn fromSerializedAffineCoordinates(xs: [32]u8, ys: [32]u8, endian: std.builtin.Endian) (NonCanonicalError || EncodingError)!P256` |
| `recoverY` | `pub fn recoverY(x: Fe, is_odd: bool) NotSquareError!Fe` |
| `fromSec1` | `pub fn fromSec1(s: []const u8) (EncodingError || NotSquareError || NonCanonicalError)!P256` |
| `toCompressedSec1` | `pub fn toCompressedSec1(p: P256) [33]u8` |
| `toUncompressedSec1` | `pub fn toUncompressedSec1(p: P256) [65]u8` |
| `random` | `pub fn random(io: std.Io) P256` |
| `neg` | `pub fn neg(p: P256) P256` |
| `dbl` | `pub fn dbl(p: P256) P256` |
| `addMixed` | `pub fn addMixed(p: P256, q: AffineCoordinates) P256` |
| `add` | `pub fn add(p: P256, q: P256) P256` |
| `sub` | `pub fn sub(p: P256, q: P256) P256` |
| `subMixed` | `pub fn subMixed(p: P256, q: AffineCoordinates) P256` |
| `affineCoordinates` | `pub fn affineCoordinates(p: P256) AffineCoordinates` |
| `equivalent` | `pub fn equivalent(a: P256, b: P256) bool` |
| `mul` | `pub fn mul(p: P256, s_: [32]u8, endian: std.builtin.Endian) IdentityElementError!P256` |
| `mulPublic` | `pub fn mulPublic(p: P256, s_: [32]u8, endian: std.builtin.Endian) IdentityElementError!P256` |
| `mulDoubleBasePublic` | `pub fn mulDoubleBasePublic(p1: P256, s1_: [32]u8, p2: P256, s2_: [32]u8, endian: std.builtin.Endian) IdentityElementError!P256` |
| `neg` | `pub fn neg(p: AffineCoordinates) AffineCoordinates` |

## crypto / pcurves / p256 / p256_64

| Function | Signature |
|----------|-----------|
| `mul` | `pub fn mul(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `square` | `pub fn square(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `add` | `pub fn add(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `sub` | `pub fn sub(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `opp` | `pub fn opp(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `fromMontgomery` | `pub fn fromMontgomery(out1: *NonMontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `toMontgomery` | `pub fn toMontgomery(out1: *MontgomeryDomainFieldElement, arg1: NonMontgomeryDomainFieldElement) void` |
| `nonzero` | `pub fn nonzero(out1: *u64, arg1: [4]u64) void` |
| `selectznz` | `pub fn selectznz(out1: *[4]u64, arg1: u1, arg2: [4]u64, arg3: [4]u64) void` |
| `toBytes` | `pub fn toBytes(out1: *[32]u8, arg1: [4]u64) void` |
| `fromBytes` | `pub fn fromBytes(out1: *[4]u64, arg1: [32]u8) void` |
| `setOne` | `pub fn setOne(out1: *MontgomeryDomainFieldElement) void` |
| `msat` | `pub fn msat(out1: *[5]u64) void` |
| `divstep` | `pub fn divstep(out1: *u64, out2: *[5]u64, out3: *[5]u64, out4: *[4]u64, out5: *[4]u64, arg1: u64, arg2: [5]u64, arg3: [5]u64, arg4: [4]u64, arg5: [4]u64) void` |
| `divstepPrecomp` | `pub fn divstepPrecomp(out1: *[4]u64) void` |

## crypto / pcurves / p256 / p256_scalar_64

| Function | Signature |
|----------|-----------|
| `mul` | `pub fn mul(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `square` | `pub fn square(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `add` | `pub fn add(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `sub` | `pub fn sub(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `opp` | `pub fn opp(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `fromMontgomery` | `pub fn fromMontgomery(out1: *NonMontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `toMontgomery` | `pub fn toMontgomery(out1: *MontgomeryDomainFieldElement, arg1: NonMontgomeryDomainFieldElement) void` |
| `nonzero` | `pub fn nonzero(out1: *u64, arg1: [4]u64) void` |
| `selectznz` | `pub fn selectznz(out1: *[4]u64, arg1: u1, arg2: [4]u64, arg3: [4]u64) void` |
| `toBytes` | `pub fn toBytes(out1: *[32]u8, arg1: [4]u64) void` |
| `fromBytes` | `pub fn fromBytes(out1: *[4]u64, arg1: [32]u8) void` |
| `setOne` | `pub fn setOne(out1: *MontgomeryDomainFieldElement) void` |
| `msat` | `pub fn msat(out1: *[5]u64) void` |
| `divstep` | `pub fn divstep(out1: *u64, out2: *[5]u64, out3: *[5]u64, out4: *[4]u64, out5: *[4]u64, arg1: u64, arg2: [5]u64, arg3: [5]u64, arg4: [4]u64, arg5: [4]u64) void` |
| `divstepPrecomp` | `pub fn divstepPrecomp(out1: *[4]u64) void` |

## crypto / pcurves / p256 / scalar

| Function | Signature |
|----------|-----------|
| `rejectNonCanonical` | `pub fn rejectNonCanonical(s: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!void` |
| `reduce48` | `pub fn reduce48(s: [48]u8, endian: std.builtin.Endian) CompressedScalar` |
| `reduce64` | `pub fn reduce64(s: [64]u8, endian: std.builtin.Endian) CompressedScalar` |
| `mul` | `pub fn mul(a: CompressedScalar, b: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `mulAdd` | `pub fn mulAdd(a: CompressedScalar, b: CompressedScalar, c: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `add` | `pub fn add(a: CompressedScalar, b: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `neg` | `pub fn neg(s: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `sub` | `pub fn sub(a: CompressedScalar, b: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `random` | `pub fn random(io: std.Io, endian: std.builtin.Endian) CompressedScalar` |
| `fromBytes` | `pub fn fromBytes(s: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!Scalar` |
| `fromBytes48` | `pub fn fromBytes48(s: [48]u8, endian: std.builtin.Endian) Scalar` |
| `fromBytes64` | `pub fn fromBytes64(s: [64]u8, endian: std.builtin.Endian) Scalar` |
| `toBytes` | `pub fn toBytes(n: Scalar, endian: std.builtin.Endian) CompressedScalar` |
| `isZero` | `pub fn isZero(n: Scalar) bool` |
| `isOdd` | `pub fn isOdd(n: Scalar) bool` |
| `equivalent` | `pub fn equivalent(a: Scalar, b: Scalar) bool` |
| `add` | `pub fn add(x: Scalar, y: Scalar) Scalar` |
| `sub` | `pub fn sub(x: Scalar, y: Scalar) Scalar` |
| `dbl` | `pub fn dbl(n: Scalar) Scalar` |
| `mul` | `pub fn mul(x: Scalar, y: Scalar) Scalar` |
| `sq` | `pub fn sq(n: Scalar) Scalar` |
| `pow` | `pub fn pow(a: Scalar, comptime T: type, comptime n: T) Scalar` |
| `neg` | `pub fn neg(n: Scalar) Scalar` |
| `invert` | `pub fn invert(n: Scalar) Scalar` |
| `isSquare` | `pub fn isSquare(n: Scalar) bool` |
| `sqrt` | `pub fn sqrt(n: Scalar) NotSquareError!Scalar` |
| `random` | `pub fn random(io: std.Io) Scalar` |

## crypto / pcurves / p384

| Function | Signature |
|----------|-----------|
| `rejectIdentity` | `pub fn rejectIdentity(p: P384) IdentityElementError!void` |
| `fromAffineCoordinates` | `pub fn fromAffineCoordinates(p: AffineCoordinates) EncodingError!P384` |
| `fromSerializedAffineCoordinates` | `pub fn fromSerializedAffineCoordinates(xs: [48]u8, ys: [48]u8, endian: std.lang.Endian) (NonCanonicalError || EncodingError)!P384` |
| `recoverY` | `pub fn recoverY(x: Fe, is_odd: bool) NotSquareError!Fe` |
| `fromSec1` | `pub fn fromSec1(s: []const u8) (EncodingError || NotSquareError || NonCanonicalError)!P384` |
| `toCompressedSec1` | `pub fn toCompressedSec1(p: P384) [49]u8` |
| `toUncompressedSec1` | `pub fn toUncompressedSec1(p: P384) [97]u8` |
| `random` | `pub fn random(io: std.Io) P384` |
| `neg` | `pub fn neg(p: P384) P384` |
| `dbl` | `pub fn dbl(p: P384) P384` |
| `addMixed` | `pub fn addMixed(p: P384, q: AffineCoordinates) P384` |
| `add` | `pub fn add(p: P384, q: P384) P384` |
| `sub` | `pub fn sub(p: P384, q: P384) P384` |
| `subMixed` | `pub fn subMixed(p: P384, q: AffineCoordinates) P384` |
| `affineCoordinates` | `pub fn affineCoordinates(p: P384) AffineCoordinates` |
| `equivalent` | `pub fn equivalent(a: P384, b: P384) bool` |
| `mul` | `pub fn mul(p: P384, s_: [48]u8, endian: std.lang.Endian) IdentityElementError!P384` |
| `mulPublic` | `pub fn mulPublic(p: P384, s_: [48]u8, endian: std.lang.Endian) IdentityElementError!P384` |
| `mulDoubleBasePublic` | `pub fn mulDoubleBasePublic(p1: P384, s1_: [48]u8, p2: P384, s2_: [48]u8, endian: std.lang.Endian) IdentityElementError!P384` |
| `neg` | `pub fn neg(p: AffineCoordinates) AffineCoordinates` |

## crypto / pcurves / p384 / p384_64

| Function | Signature |
|----------|-----------|
| `mul` | `pub fn mul(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `square` | `pub fn square(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `add` | `pub fn add(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `sub` | `pub fn sub(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `opp` | `pub fn opp(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `fromMontgomery` | `pub fn fromMontgomery(out1: *NonMontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `toMontgomery` | `pub fn toMontgomery(out1: *MontgomeryDomainFieldElement, arg1: NonMontgomeryDomainFieldElement) void` |
| `nonzero` | `pub fn nonzero(out1: *u64, arg1: [6]u64) void` |
| `selectznz` | `pub fn selectznz(out1: *[6]u64, arg1: u1, arg2: [6]u64, arg3: [6]u64) void` |
| `toBytes` | `pub fn toBytes(out1: *[48]u8, arg1: [6]u64) void` |
| `fromBytes` | `pub fn fromBytes(out1: *[6]u64, arg1: [48]u8) void` |
| `setOne` | `pub fn setOne(out1: *MontgomeryDomainFieldElement) void` |
| `msat` | `pub fn msat(out1: *[7]u64) void` |
| `divstep` | `pub fn divstep(out1: *u64, out2: *[7]u64, out3: *[7]u64, out4: *[6]u64, out5: *[6]u64, arg1: u64, arg2: [7]u64, arg3: [7]u64, arg4: [6]u64, arg5: [6]u64) void` |
| `divstepPrecomp` | `pub fn divstepPrecomp(out1: *[6]u64) void` |

## crypto / pcurves / p384 / p384_scalar_64

| Function | Signature |
|----------|-----------|
| `mul` | `pub fn mul(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `square` | `pub fn square(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `add` | `pub fn add(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `sub` | `pub fn sub(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `opp` | `pub fn opp(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `fromMontgomery` | `pub fn fromMontgomery(out1: *NonMontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `toMontgomery` | `pub fn toMontgomery(out1: *MontgomeryDomainFieldElement, arg1: NonMontgomeryDomainFieldElement) void` |
| `nonzero` | `pub fn nonzero(out1: *u64, arg1: [6]u64) void` |
| `selectznz` | `pub fn selectznz(out1: *[6]u64, arg1: u1, arg2: [6]u64, arg3: [6]u64) void` |
| `toBytes` | `pub fn toBytes(out1: *[48]u8, arg1: [6]u64) void` |
| `fromBytes` | `pub fn fromBytes(out1: *[6]u64, arg1: [48]u8) void` |
| `setOne` | `pub fn setOne(out1: *MontgomeryDomainFieldElement) void` |
| `msat` | `pub fn msat(out1: *[7]u64) void` |
| `divstep` | `pub fn divstep(out1: *u64, out2: *[7]u64, out3: *[7]u64, out4: *[6]u64, out5: *[6]u64, arg1: u64, arg2: [7]u64, arg3: [7]u64, arg4: [6]u64, arg5: [6]u64) void` |
| `divstepPrecomp` | `pub fn divstepPrecomp(out1: *[6]u64) void` |

## crypto / pcurves / p384 / scalar

| Function | Signature |
|----------|-----------|
| `rejectNonCanonical` | `pub fn rejectNonCanonical(s: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!void` |
| `reduce64` | `pub fn reduce64(s: [64]u8, endian: std.builtin.Endian) CompressedScalar` |
| `mul` | `pub fn mul(a: CompressedScalar, b: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `mulAdd` | `pub fn mulAdd(a: CompressedScalar, b: CompressedScalar, c: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `add` | `pub fn add(a: CompressedScalar, b: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `neg` | `pub fn neg(s: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `sub` | `pub fn sub(a: CompressedScalar, b: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `random` | `pub fn random(io: std.Io, endian: std.builtin.Endian) CompressedScalar` |
| `fromBytes` | `pub fn fromBytes(s: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!Scalar` |
| `fromBytes64` | `pub fn fromBytes64(s: [64]u8, endian: std.builtin.Endian) Scalar` |
| `toBytes` | `pub fn toBytes(n: Scalar, endian: std.builtin.Endian) CompressedScalar` |
| `isZero` | `pub fn isZero(n: Scalar) bool` |
| `isOdd` | `pub fn isOdd(n: Scalar) bool` |
| `equivalent` | `pub fn equivalent(a: Scalar, b: Scalar) bool` |
| `add` | `pub fn add(x: Scalar, y: Scalar) Scalar` |
| `sub` | `pub fn sub(x: Scalar, y: Scalar) Scalar` |
| `dbl` | `pub fn dbl(n: Scalar) Scalar` |
| `mul` | `pub fn mul(x: Scalar, y: Scalar) Scalar` |
| `sq` | `pub fn sq(n: Scalar) Scalar` |
| `pow` | `pub fn pow(a: Scalar, comptime T: type, comptime n: T) Scalar` |
| `neg` | `pub fn neg(n: Scalar) Scalar` |
| `invert` | `pub fn invert(n: Scalar) Scalar` |
| `isSquare` | `pub fn isSquare(n: Scalar) bool` |
| `sqrt` | `pub fn sqrt(n: Scalar) NotSquareError!Scalar` |
| `random` | `pub fn random(io: std.Io) Scalar` |

## crypto / pcurves / safegcd

| Function | Signature |
|----------|-----------|
| `Inverter` | `pub fn Inverter(comptime modulus: comptime_int, comptime words: comptime_int) type` |
| `invert` | `pub fn invert(a: [words]u64) [words]u64` |

## crypto / pcurves / secp256k1

| Function | Signature |
|----------|-----------|
| `splitScalar` | `pub fn splitScalar(s: [32]u8, endian: std.lang.Endian) NonCanonicalError!SplitScalar` |
| `rejectIdentity` | `pub fn rejectIdentity(p: Secp256k1) IdentityElementError!void` |
| `fromAffineCoordinates` | `pub fn fromAffineCoordinates(p: AffineCoordinates) EncodingError!Secp256k1` |
| `fromSerializedAffineCoordinates` | `pub fn fromSerializedAffineCoordinates(xs: [32]u8, ys: [32]u8, endian: std.lang.Endian) (NonCanonicalError || EncodingError)!Secp256k1` |
| `recoverY` | `pub fn recoverY(x: Fe, is_odd: bool) NotSquareError!Fe` |
| `fromSec1` | `pub fn fromSec1(s: []const u8) (EncodingError || NotSquareError || NonCanonicalError)!Secp256k1` |
| `toCompressedSec1` | `pub fn toCompressedSec1(p: Secp256k1) [33]u8` |
| `toUncompressedSec1` | `pub fn toUncompressedSec1(p: Secp256k1) [65]u8` |
| `random` | `pub fn random(io: std.Io) Secp256k1` |
| `neg` | `pub fn neg(p: Secp256k1) Secp256k1` |
| `dbl` | `pub fn dbl(p: Secp256k1) Secp256k1` |
| `addMixed` | `pub fn addMixed(p: Secp256k1, q: AffineCoordinates) Secp256k1` |
| `add` | `pub fn add(p: Secp256k1, q: Secp256k1) Secp256k1` |
| `sub` | `pub fn sub(p: Secp256k1, q: Secp256k1) Secp256k1` |
| `subMixed` | `pub fn subMixed(p: Secp256k1, q: AffineCoordinates) Secp256k1` |
| `affineCoordinates` | `pub fn affineCoordinates(p: Secp256k1) AffineCoordinates` |
| `equivalent` | `pub fn equivalent(a: Secp256k1, b: Secp256k1) bool` |
| `mul` | `pub fn mul(p: Secp256k1, s_: [32]u8, endian: std.lang.Endian) IdentityElementError!Secp256k1` |
| `mulPublic` | `pub fn mulPublic(p: Secp256k1, s: [32]u8, endian: std.lang.Endian) (IdentityElementError || NonCanonicalError)!Secp256k1` |
| `mulDoubleBasePublic` | `pub fn mulDoubleBasePublic(p1: Secp256k1, s1: [32]u8, p2: Secp256k1, s2: [32]u8, endian: std.lang.Endian) IdentityElementError!Secp256k1` |
| `neg` | `pub fn neg(p: AffineCoordinates) AffineCoordinates` |

## crypto / pcurves / secp256k1 / scalar

| Function | Signature |
|----------|-----------|
| `rejectNonCanonical` | `pub fn rejectNonCanonical(s: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!void` |
| `reduce48` | `pub fn reduce48(s: [48]u8, endian: std.builtin.Endian) CompressedScalar` |
| `reduce64` | `pub fn reduce64(s: [64]u8, endian: std.builtin.Endian) CompressedScalar` |
| `mul` | `pub fn mul(a: CompressedScalar, b: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `mulAdd` | `pub fn mulAdd(a: CompressedScalar, b: CompressedScalar, c: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `add` | `pub fn add(a: CompressedScalar, b: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `neg` | `pub fn neg(s: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `sub` | `pub fn sub(a: CompressedScalar, b: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!CompressedScalar` |
| `random` | `pub fn random(io: std.Io, endian: std.builtin.Endian) CompressedScalar` |
| `fromBytes` | `pub fn fromBytes(s: CompressedScalar, endian: std.builtin.Endian) NonCanonicalError!Scalar` |
| `fromBytes48` | `pub fn fromBytes48(s: [48]u8, endian: std.builtin.Endian) Scalar` |
| `fromBytes64` | `pub fn fromBytes64(s: [64]u8, endian: std.builtin.Endian) Scalar` |
| `toBytes` | `pub fn toBytes(n: Scalar, endian: std.builtin.Endian) CompressedScalar` |
| `isZero` | `pub fn isZero(n: Scalar) bool` |
| `isOdd` | `pub fn isOdd(n: Scalar) bool` |
| `equivalent` | `pub fn equivalent(a: Scalar, b: Scalar) bool` |
| `add` | `pub fn add(x: Scalar, y: Scalar) Scalar` |
| `sub` | `pub fn sub(x: Scalar, y: Scalar) Scalar` |
| `dbl` | `pub fn dbl(n: Scalar) Scalar` |
| `mul` | `pub fn mul(x: Scalar, y: Scalar) Scalar` |
| `sq` | `pub fn sq(n: Scalar) Scalar` |
| `pow` | `pub fn pow(a: Scalar, comptime T: type, comptime n: T) Scalar` |
| `neg` | `pub fn neg(n: Scalar) Scalar` |
| `invert` | `pub fn invert(n: Scalar) Scalar` |
| `isSquare` | `pub fn isSquare(n: Scalar) bool` |
| `sqrt` | `pub fn sqrt(n: Scalar) NotSquareError!Scalar` |
| `random` | `pub fn random(io: std.Io) Scalar` |

## crypto / pcurves / secp256k1 / secp256k1_64

| Function | Signature |
|----------|-----------|
| `mul` | `pub fn mul(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `square` | `pub fn square(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `add` | `pub fn add(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `sub` | `pub fn sub(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `opp` | `pub fn opp(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `fromMontgomery` | `pub fn fromMontgomery(out1: *NonMontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `toMontgomery` | `pub fn toMontgomery(out1: *MontgomeryDomainFieldElement, arg1: NonMontgomeryDomainFieldElement) void` |
| `nonzero` | `pub fn nonzero(out1: *u64, arg1: [4]u64) void` |
| `selectznz` | `pub fn selectznz(out1: *[4]u64, arg1: u1, arg2: [4]u64, arg3: [4]u64) void` |
| `toBytes` | `pub fn toBytes(out1: *[32]u8, arg1: [4]u64) void` |
| `fromBytes` | `pub fn fromBytes(out1: *[4]u64, arg1: [32]u8) void` |
| `setOne` | `pub fn setOne(out1: *MontgomeryDomainFieldElement) void` |
| `msat` | `pub fn msat(out1: *[5]u64) void` |
| `divstep` | `pub fn divstep(out1: *u64, out2: *[5]u64, out3: *[5]u64, out4: *[4]u64, out5: *[4]u64, arg1: u64, arg2: [5]u64, arg3: [5]u64, arg4: [4]u64, arg5: [4]u64) void` |
| `divstepPrecomp` | `pub fn divstepPrecomp(out1: *[4]u64) void` |

## crypto / pcurves / secp256k1 / secp256k1_scalar_64

| Function | Signature |
|----------|-----------|
| `mul` | `pub fn mul(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `square` | `pub fn square(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `add` | `pub fn add(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `sub` | `pub fn sub(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement, arg2: MontgomeryDomainFieldElement) void` |
| `opp` | `pub fn opp(out1: *MontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `fromMontgomery` | `pub fn fromMontgomery(out1: *NonMontgomeryDomainFieldElement, arg1: MontgomeryDomainFieldElement) void` |
| `toMontgomery` | `pub fn toMontgomery(out1: *MontgomeryDomainFieldElement, arg1: NonMontgomeryDomainFieldElement) void` |
| `nonzero` | `pub fn nonzero(out1: *u64, arg1: [4]u64) void` |
| `selectznz` | `pub fn selectznz(out1: *[4]u64, arg1: u1, arg2: [4]u64, arg3: [4]u64) void` |
| `toBytes` | `pub fn toBytes(out1: *[32]u8, arg1: [4]u64) void` |
| `fromBytes` | `pub fn fromBytes(out1: *[4]u64, arg1: [32]u8) void` |
| `setOne` | `pub fn setOne(out1: *MontgomeryDomainFieldElement) void` |
| `msat` | `pub fn msat(out1: *[5]u64) void` |
| `divstep` | `pub fn divstep(out1: *u64, out2: *[5]u64, out3: *[5]u64, out4: *[4]u64, out5: *[4]u64, arg1: u64, arg2: [5]u64, arg3: [5]u64, arg4: [4]u64, arg5: [4]u64) void` |
| `divstepPrecomp` | `pub fn divstepPrecomp(out1: *[4]u64) void` |

## crypto / phc_encoding

| Function | Signature |
|----------|-----------|
| `BinValue` | `pub fn BinValue(comptime max_len: usize) type` |
| `fromSlice` | `pub fn fromSlice(slice: []const u8) Error!Self` |
| `constSlice` | `pub fn constSlice(self: *const Self) []const u8` |
| `deserialize` | `pub fn deserialize(comptime HashResult: type, str: []const u8) Error!HashResult` |
| `serialize` | `pub fn serialize(params: anytype, str: []u8) Error![]const u8` |
| `calcSize` | `pub fn calcSize(params: anytype) usize` |

## crypto / poly1305

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(key: *const [key_length]u8) Poly1305` |
| `update` | `pub fn update(st: *Poly1305, m: []const u8) void` |
| `pad` | `pub fn pad(st: *Poly1305) void` |
| `final` | `pub fn final(st: *Poly1305, out: *[mac_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Poly1305) [mac_length]u8` |
| `create` | `pub fn create(out: *[mac_length]u8, msg: []const u8, key: *const [key_length]u8) void` |

## crypto / salsa20

| Function | Signature |
|----------|-----------|
| `Salsa` | `pub fn Salsa(comptime rounds: comptime_int) type` |
| `xor` | `pub fn xor(out: []u8, in: []const u8, counter: u64, key: [key_length]u8, nonce: [nonce_length]u8) void` |
| `XSalsa` | `pub fn XSalsa(comptime rounds: comptime_int) type` |
| `xor` | `pub fn xor(out: []u8, in: []const u8, counter: u64, key: [key_length]u8, nonce: [nonce_length]u8) void` |
| `encrypt` | `pub fn encrypt(c: []u8, tag: *[tag_length]u8, m: []const u8, ad: []const u8, npub: [nonce_length]u8, k: [key_length]u8) void` |
| `decrypt` | `pub fn decrypt(m: []u8, c: []const u8, tag: [tag_length]u8, ad: []const u8, npub: [nonce_length]u8, k: [key_length]u8) AuthenticationError!void` |
| `seal` | `pub fn seal(c: []u8, m: []const u8, npub: [nonce_length]u8, k: [key_length]u8) void` |
| `open` | `pub fn open(m: []u8, c: []const u8, npub: [nonce_length]u8, k: [key_length]u8) AuthenticationError!void` |
| `createSharedSecret` | `pub fn createSharedSecret(public_key: [public_length]u8, secret_key: [secret_length]u8) (IdentityElementError || WeakPublicKeyError)![shared_length]u8` |
| `seal` | `pub fn seal(c: []u8, m: []const u8, npub: [nonce_length]u8, public_key: [public_length]u8, secret_key: [secret_length]u8) (IdentityElementError || WeakPublicKeyError)!void` |
| `open` | `pub fn open(m: []u8, c: []const u8, npub: [nonce_length]u8, public_key: [public_length]u8, secret_key: [secret_length]u8) (IdentityElementError || WeakPublicKeyError || AuthenticationError)!void` |
| `seal` | `pub fn seal(io: std.Io, c: []u8, m: []const u8, public_key: [public_length]u8) (WeakPublicKeyError || IdentityElementError)!void` |
| `open` | `pub fn open(m: []u8, c: []const u8, keypair: KeyPair) (IdentityElementError || WeakPublicKeyError || AuthenticationError)!void` |

## crypto / scrypt

| Function | Signature |
|----------|-----------|
| `fromLimits` | `pub fn fromLimits(ops_limit: u64, mem_limit: usize) Self` |
| `kdf` | `pub fn kdf( allocator: mem.Allocator, derived_key: []u8, password: []const u8, salt: []const u8, params: Params, ) KdfError!void` |
| `HashResult` | `pub fn HashResult(comptime crypt_max_hash_len: usize) type` |
| `BinValue` | `pub fn BinValue(comptime max_len: usize) type` |
| `fromSlice` | `pub fn fromSlice(slice: []const u8) EncodingError!Self` |
| `constSlice` | `pub fn constSlice(self: *const Self) []const u8` |
| `saltFromBin` | `pub fn saltFromBin(comptime len: usize, salt: [len]u8) [Codec.encodedLen(len)]u8` |
| `deserialize` | `pub fn deserialize(comptime T: type, str: []const u8) EncodingError!T` |
| `serialize` | `pub fn serialize(params: anytype, str: []u8) EncodingError![]const u8` |
| `calcSize` | `pub fn calcSize(params: anytype) usize` |
| `create` | `pub fn create( allocator: mem.Allocator, password: []const u8, params: Params, buf: []u8, io: std.Io, ) HasherError![]const u8` |
| `createWithSalt` | `pub fn createWithSalt( allocator: mem.Allocator, password: []const u8, params: Params, buf: []u8, salt: *const [default_salt_len]u8, ) HasherError![]const u8` |
| `verify` | `pub fn verify( allocator: mem.Allocator, str: []const u8, password: []const u8, ) HasherError!void` |
| `create` | `pub fn create( allocator: mem.Allocator, password: []const u8, params: Params, buf: []u8, io: std.Io, ) HasherError![]const u8` |
| `createWithSalt` | `pub fn createWithSalt( allocator: mem.Allocator, password: []const u8, params: Params, buf: []u8, salt_bin: *const [default_salt_len]u8, ) HasherError![]const u8` |
| `verify` | `pub fn verify( allocator: mem.Allocator, str: []const u8, password: []const u8, ) HasherError!void` |
| `strHash` | `pub fn strHash( password: []const u8, options: HashOptions, out: []u8, io: std.Io, ) Error![]const u8` |
| `strHashWithSalt` | `pub fn strHashWithSalt( password: []const u8, options: HashOptions, out: []u8, salt: *const [default_salt_len]u8, ) Error![]const u8` |
| `strVerify` | `pub fn strVerify( str: []const u8, password: []const u8, options: VerifyOptions, ) Error!void` |

## crypto / Sha1

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(options: Options) Sha1` |
| `hash` | `pub fn hash(b: []const u8, out: *[digest_length]u8, options: Options) void` |
| `update` | `pub fn update(d: *Sha1, b: []const u8) void` |
| `peek` | `pub fn peek(d: Sha1) [digest_length]u8` |
| `final` | `pub fn final(d: *Sha1, out: *[digest_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Sha1) [digest_length]u8` |

## crypto / sha2

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(options: Options) Self` |
| `hash` | `pub fn hash(b: []const u8, out: *[digest_length]u8, options: Options) void` |
| `update` | `pub fn update(d: *Self, b: []const u8) void` |
| `peek` | `pub fn peek(d: Self) [digest_length]u8` |
| `final` | `pub fn final(d: *Self, out: *[digest_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [digest_length]u8` |
| `init` | `pub fn init(options: Options) Self` |
| `hash` | `pub fn hash(b: []const u8, out: *[digest_length]u8, options: Options) void` |
| `update` | `pub fn update(d: *Self, b: []const u8) void` |
| `peek` | `pub fn peek(d: Self) [digest_length]u8` |
| `final` | `pub fn final(d: *Self, out: *[digest_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [digest_length]u8` |

## crypto / sha3

| Function | Signature |
|----------|-----------|
| `TurboShake128` | `pub fn TurboShake128(delim: ?u7) type` |
| `TurboShake256` | `pub fn TurboShake256(comptime delim: ?u7) type` |
| `MiniShake128` | `pub fn MiniShake128(comptime delim: ?u7) type` |
| `MiniShake256` | `pub fn MiniShake256(comptime delim: ?u7) type` |
| `Keccak` | `pub fn Keccak(comptime f: u11, comptime output_bits: u11, comptime default_delim: u8, comptime rounds: u5) type` |
| `init` | `pub fn init(options: Options) Self` |
| `hash` | `pub fn hash(bytes: []const u8, out: *[digest_length]u8, options: Options) void` |
| `update` | `pub fn update(self: *Self, bytes: []const u8) void` |
| `final` | `pub fn final(self: *Self, out: *[digest_length]u8) void` |
| `finalResult` | `pub fn finalResult(d: *Self) [digest_length]u8` |
| `Shake` | `pub fn Shake(comptime security_level: u11) type` |
| `TurboShake` | `pub fn TurboShake(comptime security_level: u11, comptime delim: ?u7) type` |
| `MiniShake` | `pub fn MiniShake(comptime security_level: u11, comptime delim: ?u7) type` |
| `init` | `pub fn init(options: Options) Self` |
| `hash` | `pub fn hash(bytes: []const u8, out: []u8, options: Options) void` |
| `update` | `pub fn update(self: *Self, bytes: []const u8) void` |
| `squeeze` | `pub fn squeeze(self: *Self, out_: []u8) void` |
| `final` | `pub fn final(self: *Self, out: []u8) void` |
| `fillBlock` | `pub fn fillBlock(self: *Self) void` |
| `CShake` | `pub fn CShake(comptime security_level: u11, comptime fname: ?[]const u8) type` |
| `init` | `pub fn init(options: Options) Self` |
| `hash` | `pub fn hash(bytes: []const u8, out: []u8, options: Options) void` |
| `update` | `pub fn update(self: *Self, bytes: []const u8) void` |
| `squeeze` | `pub fn squeeze(self: *Self, out: []u8) void` |
| `final` | `pub fn final(self: *Self, out: []u8) void` |
| `fillBlock` | `pub fn fillBlock(self: *Self) void` |
| `KMac` | `pub fn KMac(comptime security_level: u11) type` |
| `initWithOptions` | `pub fn initWithOptions(key: []const u8, options: Options) Self` |
| `init` | `pub fn init(key: []const u8) Self` |
| `update` | `pub fn update(self: *Self, b: []const u8) void` |
| `final` | `pub fn final(self: *Self, out: []u8) void` |
| `squeeze` | `pub fn squeeze(self: *Self, out: []u8) void` |
| `createWithOptions` | `pub fn createWithOptions(out: []u8, msg: []const u8, key: []const u8, options: Options) void` |
| `create` | `pub fn create(out: []u8, msg: []const u8, key: []const u8) void` |
| `TupleHash` | `pub fn TupleHash(comptime security_level: u11) type` |
| `initWithOptions` | `pub fn initWithOptions(options: Options) Self` |
| `init` | `pub fn init() Self` |
| `update` | `pub fn update(self: *Self, b: []const u8) void` |
| `final` | `pub fn final(self: *Self, out: []u8) void` |
| `fillBlock` | `pub fn fillBlock(self: *Self) void` |
| `squeeze` | `pub fn squeeze(self: *Self, out: []u8) void` |
| `slice` | `pub fn slice(self: *const Length) []const u8` |
| `encode` | `pub fn encode(comptime encoding: NistLengthEncoding, len: usize) Length` |

## crypto / siphash

| Function | Signature |
|----------|-----------|
| `SipHash64` | `pub fn SipHash64(comptime c_rounds: usize, comptime d_rounds: usize) type` |
| `SipHash128` | `pub fn SipHash128(comptime c_rounds: usize, comptime d_rounds: usize) type` |
| `init` | `pub fn init(key: *const [key_length]u8) Self` |
| `update` | `pub fn update(self: *Self, b: []const u8) void` |
| `peek` | `pub fn peek(self: Self) [mac_length]u8` |
| `final` | `pub fn final(self: *Self, out: *[mac_length]u8) void` |
| `finalResult` | `pub fn finalResult(self: *Self) [mac_length]u8` |
| `create` | `pub fn create(out: *[mac_length]u8, msg: []const u8, key: *const [key_length]u8) void` |
| `finalInt` | `pub fn finalInt(self: *Self) T` |
| `toInt` | `pub fn toInt(msg: []const u8, key: *const [key_length]u8) T` |

## crypto / timing_safe

| Function | Signature |
|----------|-----------|
| `eql` | `pub fn eql(comptime T: type, a: T, b: T) bool` |
| `compare` | `pub fn compare(comptime T: type, a: []const T, b: []const T, endian: Endian) Order` |
| `valueBarrier` | `pub fn valueBarrier(x: anytype) @TypeOf(x)` |
| `mask` | `pub fn mask(comptime T: type, c: bool) T` |
| `signMask` | `pub fn signMask(comptime T: type, x: T) T` |
| `select` | `pub fn select(comptime T: type, c: Choice, a: T, b: T) T` |
| `conditionalSwap` | `pub fn conditionalSwap(comptime T: type, c: Choice, noalias a: *T, noalias b: *T) void` |
| `lessThan` | `pub fn lessThan(comptime T: type, a: T, b: T) bool` |
| `greaterThan` | `pub fn greaterThan(comptime T: type, a: T, b: T) bool` |
| `isZero` | `pub fn isZero(comptime T: type, x: T) bool` |
| `add` | `pub fn add(comptime T: type, a: []const T, b: []const T, result: []T, endian: Endian) bool` |
| `sub` | `pub fn sub(comptime T: type, a: []const T, b: []const T, result: []T, endian: Endian) bool` |
| `classify` | `pub fn classify(ptr: anytype) void` |
| `declassify` | `pub fn declassify(ptr: anytype) void` |
| `fromBool` | `pub fn fromBool(c: bool) Protected.Choice` |
| `fromBool` | `pub fn fromBool(c: bool) Plain.Choice` |

## crypto / tls

| Function | Signature |
|----------|-----------|
| `toError` | `pub fn toError(description: Description) Error!void` |
| `with` | `pub fn with(cipher_suite: CipherSuite) With` |
| `HandshakeCipherT` | `pub fn HandshakeCipherT(comptime AeadType: type, comptime HashType: type, comptime explicit_iv_length: comptime_int) type` |
| `ApplicationCipherT` | `pub fn ApplicationCipherT(comptime AeadType: type, comptime HashType: type, comptime explicit_iv_length: comptime_int) type` |
| `hmacExpandLabel` | `pub fn hmacExpandLabel( comptime Hmac: type, secret: []const u8, label_then_seed: []const []const u8, comptime len: usize, ) [len]u8` |
| `hkdfExpandLabel` | `pub fn hkdfExpandLabel( comptime Hkdf: type, key: [Hkdf.prk_length]u8, label: []const u8, context: []const u8, comptime len: usize, ) [len]u8` |
| `emptyHash` | `pub fn emptyHash(comptime Hash: type) [Hash.digest_length]u8` |
| `hmac` | `pub fn hmac(comptime Hmac: type, message: []const u8, key: [Hmac.key_length]u8) [Hmac.mac_length]u8` |
| `extension` | `pub fn extension(et: ExtensionType, bytes: anytype) [2 + 2 + bytes.len]u8` |
| `array` | `pub fn array( comptime Len: type, comptime Elem: type, elems: anytype, ) [@divExact(@bitSizeOf(Len), 8) + @divExact(@bitSizeOf(Elem), 8) * elems.len]u8` |
| `int` | `pub fn int(comptime Int: type, val: Int) [@divExact(@bitSizeOf(Int), 8)]u8` |
| `fromTheirSlice` | `pub fn fromTheirSlice(buf: []u8) Decoder` |
| `readAtLeast` | `pub fn readAtLeast(d: *Decoder, stream: *std.Io.Reader, their_amt: usize) !void` |
| `readAtLeastOurAmt` | `pub fn readAtLeastOurAmt(d: *Decoder, stream: *std.Io.Reader, our_amt: usize) !void` |
| `ensure` | `pub fn ensure(d: *Decoder, amt: usize) !void` |
| `decode` | `pub fn decode(d: *Decoder, comptime T: type) T` |
| `array` | `pub fn array(d: *Decoder, comptime len: usize) *[len]u8` |
| `slice` | `pub fn slice(d: *Decoder, len: usize) []u8` |
| `skip` | `pub fn skip(d: *Decoder, amt: usize) void` |
| `eof` | `pub fn eof(d: Decoder) bool` |
| `sub` | `pub fn sub(d: *Decoder, their_len: usize) !Decoder` |
| `rest` | `pub fn rest(d: Decoder) []u8` |

## crypto / tls / Client

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(input: *Reader, output: *Writer, options: Options) InitError!Client` |
| `end` | `pub fn end(c: *Client) Writer.Error!void` |
| `eof` | `pub fn eof(c: Client) bool` |

## debug

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(si: *SelfInfo, io: Io) void` |
| `getSymbols` | `pub fn getSymbols(si: *SelfInfo, io: Io, symbol_allocator: Allocator, text_arena: Allocator, address: usize, include_inline_callers: bool, symbols: *std.ArrayList(Symbol)) SelfInfoError!void` |
| `getModuleName` | `pub fn getModuleName(si: *SelfInfo, io: Io, address: usize) SelfInfoError![]const u8` |
| `getModuleSlide` | `pub fn getModuleSlide(si: *SelfInfo, io: Io, address: usize) SelfInfoError!usize` |
| `init` | `pub fn init(ctx: *cpu_context.Native) Allocator.Error!UnwindContext` |
| `deinit` | `pub fn deinit(ctx: *UnwindContext) void` |
| `getFp` | `pub fn getFp(uc: *UnwindContext) usize` |
| `unwindFrame` | `pub fn unwindFrame(si: *SelfInfo, io: Io, context: *UnwindContext) SelfInfoError!usize` |
| `TargetInfo` | `pub fn TargetInfo(os: std.Target.Os.Tag, arch: std.Target.Cpu.Arch) type` |
| `FullPanic` | `pub fn FullPanic(comptime panicFn: fn ([]const u8, ?usize) noreturn) type` |
| `callFormat` | `pub fn callFormat(first_return_address: ?usize, comptime format: []const u8, args: anytype) noreturn` |
| `sentinelMismatch` | `pub fn sentinelMismatch(expected: anytype, found: @TypeOf(expected)) noreturn` |
| `unwrapError` | `pub fn unwrapError(err: anyerror) noreturn` |
| `outOfBounds` | `pub fn outOfBounds(index: usize, len: usize) noreturn` |
| `startGreaterThanEnd` | `pub fn startGreaterThanEnd(start: usize, end: usize) noreturn` |
| `inactiveUnionField` | `pub fn inactiveUnionField(active: anytype, accessed: @TypeOf(active)) noreturn` |
| `sliceCastLenRemainder` | `pub fn sliceCastLenRemainder(src_len: usize) noreturn` |
| `reachedUnreachable` | `pub fn reachedUnreachable() noreturn` |
| `unwrapNull` | `pub fn unwrapNull() noreturn` |
| `castToNull` | `pub fn castToNull() noreturn` |
| `incorrectAlignment` | `pub fn incorrectAlignment() noreturn` |
| `invalidErrorCode` | `pub fn invalidErrorCode() noreturn` |
| `unexpectedErrorCode` | `pub fn unexpectedErrorCode(err: anyerror) noreturn` |
| `integerOutOfBounds` | `pub fn integerOutOfBounds() noreturn` |
| `integerOverflow` | `pub fn integerOverflow() noreturn` |
| `shlOverflow` | `pub fn shlOverflow() noreturn` |
| `shrOverflow` | `pub fn shrOverflow() noreturn` |
| `divideByZero` | `pub fn divideByZero() noreturn` |
| `exactDivisionRemainder` | `pub fn exactDivisionRemainder() noreturn` |
| `integerPartOutOfBounds` | `pub fn integerPartOutOfBounds() noreturn` |
| `corruptSwitch` | `pub fn corruptSwitch() noreturn` |
| `shiftRhsTooBig` | `pub fn shiftRhsTooBig() noreturn` |
| `invalidEnumValue` | `pub fn invalidEnumValue() noreturn` |
| `forLenMismatch` | `pub fn forLenMismatch() noreturn` |
| `copyLenMismatch` | `pub fn copyLenMismatch() noreturn` |
| `memcpyAlias` | `pub fn memcpyAlias() noreturn` |
| `noreturnReturned` | `pub fn noreturnReturned() noreturn` |
| `loadUninstantiableType` | `pub fn loadUninstantiableType() noreturn` |
| `lockStderr` | `pub fn lockStderr(buffer: []u8) Io.LockedStderr` |
| `unlockStderr` | `pub fn unlockStderr() void` |
| `print` | `pub fn print(comptime fmt: []const u8, args: anytype) void` |
| `getSelfDebugInfo` | `pub inline fn getSelfDebugInfo() !*SelfInfo` |
| `dumpHex` | `pub fn dumpHex(bytes: []const u8) void` |
| `dumpHexFallible` | `pub fn dumpHexFallible(t: *Io.Terminal, bytes: []const u8) !void` |
| `panic` | `pub fn panic(comptime format: []const u8, args: anytype) noreturn` |
| `panicExtra` | `pub fn panicExtra(ret_addr: ?usize, comptime format: []const u8, args: anytype) noreturn` |
| `defaultPanic` | `pub fn defaultPanic(msg: []const u8, first_trace_addr: ?usize) noreturn` |
| `format` | `pub fn format(fst: FormatStackTrace, writer: *Writer) Writer.Error!void` |
| `CapturedStackTrace` | `pub fn CapturedStackTrace(comptime frames_len: usize) type` |
| `captured` | `pub fn captured(ret_addr: usize) Capture` |
| `capture` | `pub fn capture(c: *Capture, ret_addr: usize) void` |
| `stackTrace` | `pub fn stackTrace(c: *const Capture) StackTrace` |
| `fmt` | `pub fn fmt(c: *const Capture) FormatStackTrace` |
| `writeErrorReturnTrace` | `pub fn writeErrorReturnTrace(et: *const std.lang.StackTrace, t: *Io.Terminal) Writer.Error!void` |
| `writeStackTrace` | `pub fn writeStackTrace(st: *const StackTrace, t: *Io.Terminal) Writer.Error!void` |
| `dumpStackTrace` | `pub fn dumpStackTrace(st: *const StackTrace) void` |
| `dumpErrorReturnTrace` | `pub fn dumpErrorReturnTrace(et: *const std.lang.StackTrace) void` |
| `of` | `pub fn of(target: *const std.Target) FpUsability` |
| `stripInstructionPtrMarkerBits` | `pub inline fn stripInstructionPtrMarkerBits(ptr: usize) usize` |
| `getDebugInfoAllocator` | `pub fn getDebugInfoAllocator() Allocator` |
| `maybeEnableSegfaultHandler` | `pub fn maybeEnableSegfaultHandler() void` |
| `updateSegfaultHandler` | `pub fn updateSegfaultHandler(act: ?*const posix.Sigaction) void` |
| `attachSegfaultHandler` | `pub fn attachSegfaultHandler() void` |
| `defaultHandleSegfault` | `pub fn defaultHandleSegfault(addr: ?usize, name: []const u8, opt_ctx: ?CpuContextPtr) noreturn` |
| `dumpStackPointerAddr` | `pub fn dumpStackPointerAddr(prefix: []const u8) void` |
| `ConfigurableTrace` | `pub fn ConfigurableTrace(comptime size: usize, comptime stack_frame_count: usize, comptime is_enabled: bool) type` |
| `addNoOp` | `pub inline fn addNoOp(t: *@This(), note: []const u8) void` |
| `addAddr` | `pub fn addAddr(t: *@This(), addr: usize, note: []const u8) void` |
| `dump` | `pub fn dump(t: @This()) void` |
| `format` | `pub fn format(t: @This(), comptime fmt: []const u8, options: std.fmt.Options, writer: *Writer) !void` |
| `inValgrind` | `pub inline fn inValgrind() bool` |

## debug / Coverage

| Function | Signature |
|----------|-----------|
| `eql` | `pub fn eql(self: @This(), a: String, b: String, b_index: usize) bool` |
| `hash` | `pub fn hash(self: @This(), a: String) u32` |
| `eql` | `pub fn eql(self: @This(), a_slice: []const u8, b: String, b_index: usize) bool` |
| `hash` | `pub fn hash(self: @This(), a: []const u8) u32` |
| `hash` | `pub fn hash(self: MapContext, a: File) u32` |
| `eql` | `pub fn eql(self: MapContext, a: File, b: File, b_index: usize) bool` |
| `hash` | `pub fn hash(self: @This(), a: Entry) u32` |
| `eql` | `pub fn eql(self: @This(), a: Entry, b: File, b_index: usize) bool` |
| `deinit` | `pub fn deinit(cov: *Coverage, gpa: Allocator) void` |
| `fileAt` | `pub fn fileAt(cov: *Coverage, index: File.Index) *File` |
| `stringAt` | `pub fn stringAt(cov: *Coverage, index: String) [:0]const u8` |
| `resolveAddressesDwarf` | `pub fn resolveAddressesDwarf( cov: *Coverage, gpa: Allocator, io: Io, /// Asserts the addresses are in ascending order. sorted_pc_addrs: []const u64, /// Asserts its length equals length of `sorted_pc_addrs`. output: []SourceLocation, dwarf: *Dwarf, ) ResolveAddressesDwarfError!void` |
| `addStringAssumeCapacity` | `pub fn addStringAssumeCapacity(cov: *Coverage, s: []const u8) String` |

## debug / cpu_context

| Function | Signature |
|----------|-----------|
| `fromPosixSignalContext` | `pub fn fromPosixSignalContext(ctx_ptr: ?*const anyopaque) ?Native` |
| `fromWindowsContext` | `pub fn fromWindowsContext(ctx: *const std.os.windows.CONTEXT) Native` |
| `current` | `pub inline fn current() Aarch64` |
| `getFp` | `pub fn getFp(ctx: *const Aarch64) usize` |
| `getPc` | `pub fn getPc(ctx: *const Aarch64) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Aarch64, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Alpha` |
| `getFp` | `pub fn getFp(ctx: *const Alpha) usize` |
| `getPc` | `pub fn getPc(ctx: *const Alpha) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Alpha, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Arc` |
| `getFp` | `pub fn getFp(ctx: *const Arc) usize` |
| `getPc` | `pub fn getPc(ctx: *const Arc) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Arc, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Arm` |
| `getFp` | `pub fn getFp(ctx: *const Arm) usize` |
| `getPc` | `pub fn getPc(ctx: *const Arm) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Arm, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Csky` |
| `getFp` | `pub fn getFp(ctx: *const Csky) usize` |
| `getPc` | `pub fn getPc(ctx: *const Csky) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Csky, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Hexagon` |
| `getFp` | `pub fn getFp(ctx: *const Hexagon) usize` |
| `getPc` | `pub fn getPc(ctx: *const Hexagon) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Hexagon, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Kvx` |
| `getFp` | `pub fn getFp(ctx: *const Kvx) usize` |
| `getPc` | `pub fn getPc(ctx: *const Kvx) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Kvx, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Lanai` |
| `getFp` | `pub fn getFp(ctx: *const Lanai) usize` |
| `getPc` | `pub fn getPc(ctx: *const Lanai) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Lanai, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Loongarch` |
| `getFp` | `pub fn getFp(ctx: *const Loongarch) usize` |
| `getPc` | `pub fn getPc(ctx: *const Loongarch) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Loongarch, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() M68k` |
| `getFp` | `pub fn getFp(ctx: *const M68k) usize` |
| `getPc` | `pub fn getPc(ctx: *const M68k) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *M68k, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() M88k` |
| `getFp` | `pub fn getFp(ctx: *const M88k) usize` |
| `getPc` | `pub fn getPc(ctx: *const M88k) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *M88k, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Mips` |
| `getFp` | `pub fn getFp(ctx: *const Mips) usize` |
| `getPc` | `pub fn getPc(ctx: *const Mips) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Mips, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Or1k` |
| `getFp` | `pub fn getFp(ctx: *const Or1k) usize` |
| `getPc` | `pub fn getPc(ctx: *const Or1k) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Or1k, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Powerpc` |
| `getFp` | `pub fn getFp(ctx: *const Powerpc) usize` |
| `getPc` | `pub fn getPc(ctx: *const Powerpc) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Powerpc, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Riscv` |
| `getFp` | `pub fn getFp(ctx: *const Riscv) usize` |
| `getPc` | `pub fn getPc(ctx: *const Riscv) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Riscv, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() S390x` |
| `getFp` | `pub fn getFp(ctx: *const S390x) usize` |
| `getPc` | `pub fn getPc(ctx: *const S390x) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *S390x, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Sparc` |
| `getFp` | `pub fn getFp(ctx: *const Sparc) usize` |
| `getPc` | `pub fn getPc(ctx: *const Sparc) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Sparc, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() Ve` |
| `getFp` | `pub fn getFp(ctx: *const Ve) usize` |
| `getPc` | `pub fn getPc(ctx: *const Ve) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *Ve, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() X86_16` |
| `getFp` | `pub fn getFp(ctx: *const X86_16) usize` |
| `getPc` | `pub fn getPc(ctx: *const X86_16) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *X86_16, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() X86` |
| `getFp` | `pub fn getFp(ctx: *const X86) usize` |
| `getPc` | `pub fn getPc(ctx: *const X86) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *X86, register_num: u16) DwarfRegisterError![]u8` |
| `current` | `pub inline fn current() X86_64` |
| `getFp` | `pub fn getFp(ctx: *const X86_64) usize` |
| `getPc` | `pub fn getPc(ctx: *const X86_64) usize` |
| `dwarfRegisterBytes` | `pub fn dwarfRegisterBytes(ctx: *X86_64, register_num: u16) DwarfRegisterError![]u8` |

## debug / Dwarf

| Function | Signature |
|----------|-----------|
| `ptr` | `pub fn ptr(cui: CompileUnit.Index, dwarf: *const Dwarf) *CompileUnit` |
| `isInvalid` | `pub fn isInvalid(le: LineEntry) bool` |
| `findSource` | `pub fn findSource(slc: *const SrcLocCache, pc: u64) !LineEntry` |
| `findFunc` | `pub fn findFunc(cu: *const CompileUnit, pc: u64) ?Func.Index` |
| `lessThan` | `pub fn lessThan(ctx: @This(), lhs_index: usize, rhs_index: usize) bool` |
| `open` | `pub fn open(dwarf: *Dwarf, gpa: Allocator, opts: struct { populate_ranges: bool = true, }) OpenError!void` |
| `deinit` | `pub fn deinit(dwarf: *Dwarf, gpa: Allocator) void` |
| `getSymbolName` | `pub fn getSymbolName(dwarf: *const Dwarf, pc: u64) ?[]const u8` |
| `populateRanges` | `pub fn populateRanges(dwarf: *Dwarf, gpa: Allocator) OpenError!void` |
| `findCompileUnit` | `pub fn findCompileUnit(dwarf: *const Dwarf, pc: u64) ?CompileUnit.Index` |
| `lessThan` | `pub fn lessThan(ctx: @This(), a_index: usize, b_index: usize) bool` |
| `populateSrcLocCache` | `pub fn populateSrcLocCache(dwarf: *const Dwarf, gpa: Allocator, cui: CompileUnit.Index) OpenError!void` |
| `getLineNumberInfo` | `pub fn getLineNumberInfo( dwarf: *Dwarf, gpa: Allocator, text_arena: Allocator, cui: CompileUnit.Index, pc: u64, ) !std.debug.SourceLocation` |
| `reset` | `pub fn reset(self: *LineNumberProgram) void` |
| `init` | `pub fn init(is_stmt: bool, version: u16) LineNumberProgram` |
| `addRow` | `pub fn addRow(prog: *LineNumberProgram, gpa: Allocator, table: *CompileUnit.SrcLocCache.LineTable) !void` |
| `readUnitHeader` | `pub fn readUnitHeader(r: *Reader, endian: Endian) OpenError!UnitHeader` |
| `compactUnwindToDwarfRegNumber` | `pub fn compactUnwindToDwarfRegNumber(unwind_reg_number: u3) !u16` |
| `ipRegNum` | `pub fn ipRegNum(arch: std.Target.Cpu.Arch) ?u16` |
| `fpRegNum` | `pub fn fpRegNum(arch: std.Target.Cpu.Arch) u16` |
| `spRegNum` | `pub fn spRegNum(arch: std.Target.Cpu.Arch) u16` |
| `bad` | `pub fn bad() error` |
| `missing` | `pub fn missing() error` |
| `getSymbols` | `pub fn getSymbols( dwarf: *Dwarf, symbol_allocator: Allocator, text_arena: Allocator, pc: u64, resolve_inline_callers: bool, symbols: *std.ArrayList(std.debug.Symbol), ) std.debug.SelfInfoError!void` |
| `order_u64` | `pub fn order_u64(lhs: u64, rhs: u64) std.math.Order` |

## debug / Dwarf / expression

| Function | Signature |
|----------|-----------|
| `StackMachine` | `pub fn StackMachine(comptime options: Options) type` |
| `asIntegral` | `pub fn asIntegral(self: Value) !addr_type` |
| `reset` | `pub fn reset(self: *Self) void` |
| `deinit` | `pub fn deinit(self: *Self, allocator: std.mem.Allocator) void` |
| `readOperand` | `pub fn readOperand(reader: *std.Io.Reader, opcode: u8, context: Context) !?Operand` |
| `run` | `pub fn run( self: *Self, expression: []const u8, allocator: std.mem.Allocator, context: Context, initial_value: ?usize, ) Error!?Value` |
| `step` | `pub fn step( self: *Self, stream: *std.Io.Reader, allocator: std.mem.Allocator, context: Context, ) Error!bool` |
| `Builder` | `pub fn Builder(comptime options: Options) type` |
| `writeOpcode` | `pub fn writeOpcode(writer: *Writer, comptime opcode: u8) !void` |
| `writeLiteral` | `pub fn writeLiteral(writer: *Writer, literal: u8) !void` |
| `writeConst` | `pub fn writeConst(writer: *Writer, comptime T: type, value: T) !void` |
| `writeConstx` | `pub fn writeConstx(writer: *Writer, debug_addr_offset: anytype) !void` |
| `writeConstType` | `pub fn writeConstType(writer: *Writer, die_offset: anytype, value_bytes: []const u8) !void` |
| `writeAddr` | `pub fn writeAddr(writer: *Writer, value: addr_type) !void` |
| `writeAddrx` | `pub fn writeAddrx(writer: *Writer, debug_addr_offset: anytype) !void` |
| `writeFbreg` | `pub fn writeFbreg(writer: *Writer, offset: anytype) !void` |
| `writeBreg` | `pub fn writeBreg(writer: *Writer, register: u8, offset: anytype) !void` |
| `writeBregx` | `pub fn writeBregx(writer: *Writer, register: anytype, offset: anytype) !void` |
| `writeRegvalType` | `pub fn writeRegvalType(writer: *Writer, register: anytype, offset: anytype) !void` |
| `writePick` | `pub fn writePick(writer: *Writer, index: u8) !void` |
| `writeDerefSize` | `pub fn writeDerefSize(writer: *Writer, size: u8) !void` |
| `writeXDerefSize` | `pub fn writeXDerefSize(writer: *Writer, size: u8) !void` |
| `writeDerefType` | `pub fn writeDerefType(writer: *Writer, size: u8, die_offset: anytype) !void` |
| `writeXDerefType` | `pub fn writeXDerefType(writer: *Writer, size: u8, die_offset: anytype) !void` |
| `writePlusUconst` | `pub fn writePlusUconst(writer: *Writer, uint_value: anytype) !void` |
| `writeSkip` | `pub fn writeSkip(writer: *Writer, offset: i16) !void` |
| `writeBra` | `pub fn writeBra(writer: *Writer, offset: i16) !void` |
| `writeCall` | `pub fn writeCall(writer: *Writer, comptime T: type, offset: T) !void` |
| `writeCallRef` | `pub fn writeCallRef(writer: *Writer, comptime is_64: bool, value: if (is_64) u64 else u32) !void` |
| `writeConvert` | `pub fn writeConvert(writer: *Writer, die_offset: anytype) !void` |
| `writeReinterpret` | `pub fn writeReinterpret(writer: *Writer, die_offset: anytype) !void` |
| `writeEntryValue` | `pub fn writeEntryValue(writer: *Writer, expression: []const u8) !void` |
| `writeReg` | `pub fn writeReg(writer: *Writer, register: u8) !void` |
| `writeRegx` | `pub fn writeRegx(writer: *Writer, register: anytype) !void` |
| `writeImplicitValue` | `pub fn writeImplicitValue(writer: *Writer, value_bytes: []const u8) !void` |

## debug / Dwarf / SelfUnwinder

| Function | Signature |
|----------|-----------|
| `find` | `pub fn find(entries: []const CacheEntry, pc: usize) ?*const CacheEntry` |
| `populate` | `pub fn populate(entry: *const CacheEntry, entries: []CacheEntry) void` |
| `init` | `pub fn init(cpu_context: *const std.debug.cpu_context.Native) SelfUnwinder` |
| `deinit` | `pub fn deinit(unwinder: *SelfUnwinder) void` |
| `getFp` | `pub fn getFp(unwinder: *const SelfUnwinder) usize` |
| `computeRules` | `pub fn computeRules( unwinder: *SelfUnwinder, gpa: Allocator, unwind: *const Dwarf.Unwind, load_offset: usize, explicit_fde_offset: ?usize, ) !CacheEntry` |
| `next` | `pub fn next(unwinder: *SelfUnwinder, gpa: Allocator, cache_entry: *const CacheEntry) std.debug.SelfInfoError!usize` |
| `regNative` | `pub fn regNative(ctx: *std.debug.cpu_context.Native, num: u16) error` |

## debug / Dwarf / Unwind

| Function | Signature |
|----------|-----------|
| `initEhFrameHdr` | `pub fn initEhFrameHdr(header: EhFrameHeader, section_vaddr: u64, section_bytes_ptr: [*]const u8) Unwind` |
| `initSection` | `pub fn initSection(section: Section, section_vaddr: u64, section_bytes: []const u8) Unwind` |
| `deinit` | `pub fn deinit(unwind: *Unwind, gpa: Allocator) void` |
| `parse` | `pub fn parse( eh_frame_hdr_vaddr: u64, eh_frame_hdr_bytes: []const u8, addr_size_bytes: u8, endian: Endian, ) !EhFrameHeader` |
| `prepare` | `pub fn prepare( unwind: *Unwind, gpa: Allocator, addr_size_bytes: u8, endian: Endian, need_lookup: bool, /// The `__eh_frame` section in Mach-O binaries deviates from the standard `.eh_frame` section /// in one way which this function needs to be aware of. is_macho: bool, ) !void` |
| `lookupPc` | `pub fn lookupPc(unwind: *const Unwind, pc: u64, addr_size_bytes: u8, endian: Endian) !?u64` |
| `getFde` | `pub fn getFde(unwind: *const Unwind, fde_offset: u64, endian: Endian) !struct` |

## debug / Dwarf / Unwind / VirtualMachine

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(self: *VirtualMachine, gpa: Allocator) void` |
| `reset` | `pub fn reset(self: *VirtualMachine) void` |
| `rowColumns` | `pub fn rowColumns(self: *const VirtualMachine, row: *const Row) []Column` |
| `populateCieLastRow` | `pub fn populateCieLastRow( gpa: Allocator, cie: *Unwind.CommonInformationEntry, addr_size_bytes: u8, endian: std.builtin.Endian, ) !void` |
| `runTo` | `pub fn runTo( vm: *VirtualMachine, gpa: Allocator, pc: u64, cie: *const Unwind.CommonInformationEntry, fde: *const Unwind.FrameDescriptionEntry, addr_size_bytes: u8, endian: std.builtin.Endian, ) !Row` |
| `read` | `pub fn read( reader: *std.Io.Reader, addr_size_bytes: u8, endian: std.builtin.Endian, ) !Instruction` |

## debug / ElfFile

| Function | Signature |
|----------|-----------|
| `native` | `pub fn native(exe_path: []const u8) DebugInfoSearchPaths` |
| `deinit` | `pub fn deinit(ef: *ElfFile, gpa: Allocator, io: std.Io) void` |
| `load` | `pub fn load( gpa: Allocator, io: Io, elf_file: Io.File, opt_build_id: ?[]const u8, di_search_paths: *const DebugInfoSearchPaths, ) LoadError!ElfFile` |
| `searchSymtab` | `pub fn searchSymtab(ef: *ElfFile, gpa: Allocator, vaddr: u64) error` |

## debug / Info

| Function | Signature |
|----------|-----------|
| `load` | `pub fn load( gpa: Allocator, io: Io, path: Path, coverage: *Coverage, format: std.Target.ObjectFormat, arch: std.Target.Cpu.Arch, ) LoadError!Info` |
| `deinit` | `pub fn deinit(info: *Info, gpa: Allocator, io: std.Io) void` |
| `resolveAddresses` | `pub fn resolveAddresses( info: *Info, gpa: Allocator, io: Io, /// Asserts the addresses are in ascending order. sorted_pc_addrs: []const u64, /// Asserts its length equals length of `sorted_pc_addrs`. output: []SourceLocation, ) ResolveAddressesError!void` |

## debug / MachOFile

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(mf: *MachOFile, gpa: Allocator, io: Io) void` |
| `load` | `pub fn load(gpa: Allocator, io: Io, path: []const u8, arch: std.Target.Cpu.Arch) Error!MachOFile` |
| `getDwarfForAddress` | `pub fn getDwarfForAddress(mf: *MachOFile, gpa: Allocator, io: Io, vaddr: u64) !struct` |
| `lookupSymbolName` | `pub fn lookupSymbolName(mf: *MachOFile, vaddr: u64) error` |
| `hash` | `pub fn hash(ctx: SymbolAdapter, sym_name: []const u8) u32` |
| `eql` | `pub fn eql(ctx: SymbolAdapter, a_sym_name: []const u8, b_sym_index: u32, b_index: usize) bool` |

## debug / no_panic

| Function | Signature |
|----------|-----------|
| `call` | `pub fn call(_: []const u8, _: ?usize) noreturn` |
| `callFormat` | `pub fn callFormat(_: ?usize, comptime _: []const u8, _: anytype) noreturn` |
| `sentinelMismatch` | `pub fn sentinelMismatch(_: anytype, _: anytype) noreturn` |
| `unwrapError` | `pub fn unwrapError(_: anyerror) noreturn` |
| `outOfBounds` | `pub fn outOfBounds(_: usize, _: usize) noreturn` |
| `startGreaterThanEnd` | `pub fn startGreaterThanEnd(_: usize, _: usize) noreturn` |
| `inactiveUnionField` | `pub fn inactiveUnionField(_: anytype, _: anytype) noreturn` |
| `sliceCastLenRemainder` | `pub fn sliceCastLenRemainder(_: usize) noreturn` |
| `reachedUnreachable` | `pub fn reachedUnreachable() noreturn` |
| `unwrapNull` | `pub fn unwrapNull() noreturn` |
| `castToNull` | `pub fn castToNull() noreturn` |
| `incorrectAlignment` | `pub fn incorrectAlignment() noreturn` |
| `invalidErrorCode` | `pub fn invalidErrorCode() noreturn` |
| `unexpectedErrorCode` | `pub fn unexpectedErrorCode(_: anyerror) noreturn` |
| `integerOutOfBounds` | `pub fn integerOutOfBounds() noreturn` |
| `integerOverflow` | `pub fn integerOverflow() noreturn` |
| `shlOverflow` | `pub fn shlOverflow() noreturn` |
| `shrOverflow` | `pub fn shrOverflow() noreturn` |
| `divideByZero` | `pub fn divideByZero() noreturn` |
| `exactDivisionRemainder` | `pub fn exactDivisionRemainder() noreturn` |
| `integerPartOutOfBounds` | `pub fn integerPartOutOfBounds() noreturn` |
| `corruptSwitch` | `pub fn corruptSwitch() noreturn` |
| `shiftRhsTooBig` | `pub fn shiftRhsTooBig() noreturn` |
| `invalidEnumValue` | `pub fn invalidEnumValue() noreturn` |
| `forLenMismatch` | `pub fn forLenMismatch() noreturn` |
| `copyLenMismatch` | `pub fn copyLenMismatch() noreturn` |
| `memcpyAlias` | `pub fn memcpyAlias() noreturn` |
| `noreturnReturned` | `pub fn noreturnReturned() noreturn` |
| `loadUninstantiableType` | `pub fn loadUninstantiableType() noreturn` |

## debug / Pdb

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(self: *Module, allocator: Allocator) void` |
| `init` | `pub fn init(gpa: Allocator, file_reader: *File.Reader) !Pdb` |
| `deinit` | `pub fn deinit(self: *Pdb) void` |
| `parseDbiStream` | `pub fn parseDbiStream(self: *Pdb) !void` |
| `parseIpiStream` | `pub fn parseIpiStream(self: *Pdb) !void` |
| `parseInfoStream` | `pub fn parseInfoStream(self: *Pdb) !void` |
| `getProcSym` | `pub fn getProcSym(self: *Pdb, module: *Module, address: u64) ?*align(1) pdb.ProcSym` |
| `next` | `pub fn next(iter: *InlineSiteSymIterator, module: *Module) ?*align(1) pdb.InlineSiteSym` |
| `init` | `pub fn init(annotations: Iterator) RangeIterator` |
| `contains` | `pub fn contains(self: Range, offset_in_func: usize) bool` |
| `next` | `pub fn next(self: *RangeIterator) error` |
| `next` | `pub fn next(self: *Iterator) error` |
| `take` | `pub fn take(reader: *Io.Reader) Io.Reader.Error!BinaryAnnotation` |
| `takePackedU32` | `pub fn takePackedU32(reader: *Io.Reader) Io.Reader.Error!u32` |
| `takePackedI32` | `pub fn takePackedI32(reader: *Io.Reader) Io.Reader.Error!i32` |
| `decodeI32` | `pub fn decodeI32(u: u32) i32` |
| `findInlineeName` | `pub fn findInlineeName(self: *const Pdb, inlinee: u32) ?[]const u8` |
| `getInlinees` | `pub fn getInlinees(self: *Pdb, module: *Module, proc_sym: *align(1) const pdb.ProcSym) InlineSiteSymIterator` |
| `getBinaryAnnotations` | `pub fn getBinaryAnnotations(self: *Pdb, module: *Module, site: *align(1) const pdb.InlineSiteSym) BinaryAnnotation.Iterator` |
| `getInlineSiteSourceLocation` | `pub fn getInlineSiteSourceLocation( self: *Pdb, gpa: Allocator, mod: *Module, site: *align(1) const pdb.InlineSiteSym, inlinee_src_line: *align(1) const pdb.InlineeSourceLine, offset_in_func: usize, ) !?std.debug.SourceLocation` |
| `getFileName` | `pub fn getFileName(self: *Pdb, gpa: Allocator, mod: *Module, file_id: u32) ![]const u8` |
| `getSymbolName` | `pub fn getSymbolName(self: *Pdb, proc_sym: *align(1) const pdb.ProcSym) []const u8` |
| `next` | `pub fn next(iter: *InlineeSourceLocationIterator) ?*align(1) const pdb.InlineeSourceLine` |
| `getInlineeSourceLines` | `pub fn getInlineeSourceLines(self: *Pdb, mod: *Module, inlinee: u32) InlineeSourceLocationIterator` |
| `getLineNumberInfo` | `pub fn getLineNumberInfo(self: *Pdb, gpa: Allocator, module: *Module, address: u64) !std.debug.SourceLocation` |
| `getModule` | `pub fn getModule(self: *Pdb, index: usize) !?*Module` |
| `getStreamById` | `pub fn getStreamById(self: *Pdb, id: u32) ?*MsfStream` |
| `getStream` | `pub fn getStream(self: *Pdb, stream: pdb.StreamType) ?*MsfStream` |
| `logicalPos` | `pub fn logicalPos(ms: *const MsfStream) u64` |
| `seekBy` | `pub fn seekBy(ms: *MsfStream, len: i64) !void` |
| `seekTo` | `pub fn seekTo(ms: *MsfStream, len: u64) !void` |

## debug / SelfInfo / Elf

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(si: *SelfInfo, io: Io) void` |
| `getSymbols` | `pub fn getSymbols( si: *SelfInfo, io: Io, symbol_allocator: Allocator, text_arena: Allocator, address: usize, resolve_inline_callers: bool, symbols: *std.ArrayList(std.debug.Symbol), ) Error!void` |
| `getModuleName` | `pub fn getModuleName(si: *SelfInfo, io: Io, address: usize) Error![]const u8` |
| `getModuleSlide` | `pub fn getModuleSlide(si: *SelfInfo, io: Io, address: usize) Error!usize` |
| `unwindFrame` | `pub fn unwindFrame(si: *SelfInfo, io: Io, context: *UnwindContext) Error!usize` |

## debug / SelfInfo / MachO

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(si: *SelfInfo, io: Io) void` |
| `getSymbols` | `pub fn getSymbols( si: *SelfInfo, io: Io, symbol_allocator: Allocator, text_arena: Allocator, address: usize, resolve_inline_callers: bool, symbols: *std.ArrayList(std.debug.Symbol), ) Error!void` |
| `getModuleName` | `pub fn getModuleName(si: *SelfInfo, io: Io, address: usize) Error![]const u8` |
| `getModuleSlide` | `pub fn getModuleSlide(si: *SelfInfo, io: Io, address: usize) Error!usize` |
| `unwindFrame` | `pub fn unwindFrame(si: *SelfInfo, io: Io, context: *UnwindContext) Error!usize` |
| `hash` | `pub fn hash(_: Adapter, text_base: usize) u32` |
| `eql` | `pub fn eql(_: Adapter, a_text_base: usize, b_module: Module, b_index: usize) bool` |
| `hash` | `pub fn hash(_: Context, module: Module) u32` |
| `eql` | `pub fn eql(_: Context, a_module: Module, b_module: Module, b_index: usize) bool` |

## debug / SelfInfo / Windows

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(si: *SelfInfo, io: Io) void` |
| `getSymbols` | `pub fn getSymbols( si: *SelfInfo, io: Io, symbol_allocator: Allocator, text_arena: Allocator, address: usize, resolve_inline_callers: bool, symbols: *std.ArrayList(std.debug.Symbol), ) Error!void` |
| `getModuleName` | `pub fn getModuleName(si: *SelfInfo, io: Io, address: usize) Error![]const u8` |
| `getModuleSlide` | `pub fn getModuleSlide(si: *SelfInfo, io: Io, address: usize) Error!usize` |
| `init` | `pub fn init(ctx: *const std.debug.cpu_context.Native) UnwindContext` |
| `deinit` | `pub fn deinit(ctx: *UnwindContext) void` |
| `getFp` | `pub fn getFp(ctx: *UnwindContext) usize` |
| `unwindFrame` | `pub fn unwindFrame(si: *SelfInfo, io: Io, context: *UnwindContext) Error!usize` |

## debug / simple_panic

| Function | Signature |
|----------|-----------|
| `call` | `pub fn call(msg: []const u8, ra: ?usize) noreturn` |
| `callFormat` | `pub fn callFormat(ra: ?usize, comptime format: []const u8, args: anytype) noreturn` |
| `sentinelMismatch` | `pub fn sentinelMismatch(expected: anytype, found: @TypeOf(expected)) noreturn` |
| `unwrapError` | `pub fn unwrapError(err: anyerror) noreturn` |
| `outOfBounds` | `pub fn outOfBounds(index: usize, len: usize) noreturn` |
| `startGreaterThanEnd` | `pub fn startGreaterThanEnd(start: usize, end: usize) noreturn` |
| `inactiveUnionField` | `pub fn inactiveUnionField(active: anytype, accessed: @TypeOf(active)) noreturn` |
| `sliceCastLenRemainder` | `pub fn sliceCastLenRemainder(src_len: usize) noreturn` |
| `reachedUnreachable` | `pub fn reachedUnreachable() noreturn` |
| `unwrapNull` | `pub fn unwrapNull() noreturn` |
| `castToNull` | `pub fn castToNull() noreturn` |
| `incorrectAlignment` | `pub fn incorrectAlignment() noreturn` |
| `invalidErrorCode` | `pub fn invalidErrorCode() noreturn` |
| `unexpectedErrorCode` | `pub fn unexpectedErrorCode(err: anyerror) noreturn` |
| `integerOutOfBounds` | `pub fn integerOutOfBounds() noreturn` |
| `integerOverflow` | `pub fn integerOverflow() noreturn` |
| `shlOverflow` | `pub fn shlOverflow() noreturn` |
| `shrOverflow` | `pub fn shrOverflow() noreturn` |
| `divideByZero` | `pub fn divideByZero() noreturn` |
| `exactDivisionRemainder` | `pub fn exactDivisionRemainder() noreturn` |
| `integerPartOutOfBounds` | `pub fn integerPartOutOfBounds() noreturn` |
| `corruptSwitch` | `pub fn corruptSwitch() noreturn` |
| `shiftRhsTooBig` | `pub fn shiftRhsTooBig() noreturn` |
| `invalidEnumValue` | `pub fn invalidEnumValue() noreturn` |
| `forLenMismatch` | `pub fn forLenMismatch() noreturn` |
| `copyLenMismatch` | `pub fn copyLenMismatch() noreturn` |
| `memcpyAlias` | `pub fn memcpyAlias() noreturn` |
| `noreturnReturned` | `pub fn noreturnReturned() noreturn` |
| `loadUninstantiableType` | `pub fn loadUninstantiableType() noreturn` |

## deque

| Function | Signature |
|----------|-----------|
| `Deque` | `pub fn Deque(comptime T: type) type` |
| `initCapacity` | `pub fn initCapacity(gpa: Allocator, capacity: usize) Allocator.Error!Self` |
| `initBuffer` | `pub fn initBuffer(buffer: []T) Self` |
| `deinit` | `pub fn deinit(deque: *Self, gpa: Allocator) void` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(deque: *Self, gpa: Allocator, new_capacity: usize) Allocator.Error!void` |
| `ensureTotalCapacityPrecise` | `pub fn ensureTotalCapacityPrecise(deque: *Self, gpa: Allocator, new_capacity: usize) Allocator.Error!void` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity( deque: *Self, gpa: Allocator, additional_count: usize, ) Allocator.Error!void` |
| `pushFront` | `pub fn pushFront(deque: *Self, gpa: Allocator, item: T) error` |
| `pushFrontBounded` | `pub fn pushFrontBounded(deque: *Self, item: T) error` |
| `pushFrontAssumeCapacity` | `pub fn pushFrontAssumeCapacity(deque: *Self, item: T) void` |
| `pushBack` | `pub fn pushBack(deque: *Self, gpa: Allocator, item: T) error` |
| `pushBackBounded` | `pub fn pushBackBounded(deque: *Self, item: T) error` |
| `pushBackAssumeCapacity` | `pub fn pushBackAssumeCapacity(deque: *Self, item: T) void` |
| `pushFrontSlice` | `pub fn pushFrontSlice(deque: *Self, gpa: Allocator, items: []const T) error` |
| `pushFrontSliceBounded` | `pub fn pushFrontSliceBounded(deque: *Self, items: []const T) error` |
| `pushFrontSliceAssumeCapacity` | `pub fn pushFrontSliceAssumeCapacity(deque: *Self, items: []const T) void` |
| `pushBackSlice` | `pub fn pushBackSlice(deque: *Self, gpa: Allocator, items: []const T) error` |
| `pushBackSliceBounded` | `pub fn pushBackSliceBounded(deque: *Self, items: []const T) error` |
| `pushBackSliceAssumeCapacity` | `pub fn pushBackSliceAssumeCapacity(deque: *Self, items: []const T) void` |
| `front` | `pub fn front(deque: *const Self) ?T` |
| `frontPtr` | `pub fn frontPtr(deque: *const Self) ?*T` |
| `back` | `pub fn back(deque: *const Self) ?T` |
| `backPtr` | `pub fn backPtr(deque: *const Self) ?*T` |
| `at` | `pub fn at(deque: *const Self, index: usize) T` |
| `atPtr` | `pub fn atPtr(deque: *const Self, index: usize) *T` |
| `popFront` | `pub fn popFront(deque: *Self) ?T` |
| `popBack` | `pub fn popBack(deque: *Self) ?T` |
| `peek` | `pub fn peek(it: Iterator) ?T` |
| `next` | `pub fn next(it: *Iterator) ?T` |
| `peekPtr` | `pub fn peekPtr(it: Iterator) ?*T` |
| `nextPtr` | `pub fn nextPtr(it: *Iterator) ?*T` |
| `iterator` | `pub fn iterator(deque: *const Self) Iterator` |
| `init` | `pub fn init(smith: *std.testing.Smith) FuzzAllocator` |
| `allocator` | `pub fn allocator(f: *FuzzAllocator) std.mem.Allocator` |
| `allocCount` | `pub fn allocCount(f: *FuzzAllocator) u2` |

## DoublyLinkedList

| Function | Signature |
|----------|-----------|
| `insertAfter` | `pub fn insertAfter(list: *DoublyLinkedList, existing_node: *Node, new_node: *Node) void` |
| `insertBefore` | `pub fn insertBefore(list: *DoublyLinkedList, existing_node: *Node, new_node: *Node) void` |
| `concatByMoving` | `pub fn concatByMoving(list1: *DoublyLinkedList, list2: *DoublyLinkedList) void` |
| `append` | `pub fn append(list: *DoublyLinkedList, new_node: *Node) void` |
| `prepend` | `pub fn prepend(list: *DoublyLinkedList, new_node: *Node) void` |
| `remove` | `pub fn remove(list: *DoublyLinkedList, node: *const Node) void` |
| `popLast` | `pub fn popLast(list: *DoublyLinkedList) ?*Node` |
| `popFirst` | `pub fn popFirst(list: *DoublyLinkedList) ?*Node` |
| `len` | `pub fn len(list: DoublyLinkedList) usize` |

## dynamic_library

| Function | Signature |
|----------|-----------|
| `open` | `pub fn open(path: []const u8) Error!DynLib` |
| `openZ` | `pub fn openZ(path_c: [*:0]const u8) Error!DynLib` |
| `close` | `pub fn close(self: *DynLib) void` |
| `lookup` | `pub fn lookup(self: *DynLib, comptime T: type, name: [:0]const u8) ?T` |
| `end` | `pub fn end(self: *Iterator) bool` |
| `next` | `pub fn next(self: *Iterator) ?*LinkMap` |
| `get_DYNAMIC` | `pub fn get_DYNAMIC() ?[*]const elf.ElfN.Dyn` |
| `linkmap_iterator` | `pub fn linkmap_iterator() error` |
| `open` | `pub fn open(path: []const u8, LD_LIBRARY_PATH: ?[]const u8) Error!ElfDynLib` |
| `openZ` | `pub fn openZ(path_c: [*:0]const u8, LD_LIBRARY_PATH: ?[]const u8) Error!ElfDynLib` |
| `close` | `pub fn close(self: *ElfDynLib) void` |
| `lookup` | `pub fn lookup(self: *const ElfDynLib, comptime T: type, name: [:0]const u8) ?T` |
| `fromPtr` | `pub fn fromPtr(header: *elf.gnu_hash.Header) @This()` |
| `fromPtr` | `pub fn fromPtr(header: *elf.gnu_hash.Header) @This()` |
| `lookupAddress` | `pub fn lookupAddress(self: *const ElfDynLib, vername: []const u8, name: []const u8) ?usize` |
| `open` | `pub fn open(path: []const u8) Error!DlDynLib` |
| `openZ` | `pub fn openZ(path_c: [*:0]const u8) Error!DlDynLib` |
| `close` | `pub fn close(self: *DlDynLib) void` |
| `lookup` | `pub fn lookup(self: *DlDynLib, comptime T: type, name: [:0]const u8) ?T` |
| `getError` | `pub fn getError() ?[:0]const u8` |

## elf

| Function | Signature |
|----------|-----------|
| `valueType` | `pub fn valueType(tag: DT) enum` |
| `iterateProgramHeaders` | `pub fn iterateProgramHeaders(h: *const Header, file_reader: *Io.File.Reader) ProgramHeaderIterator` |
| `iterateProgramHeadersBuffer` | `pub fn iterateProgramHeadersBuffer(h: *const Header, buf: []const u8) ProgramHeaderBufferIterator` |
| `iterateSectionHeaders` | `pub fn iterateSectionHeaders(h: *const Header, file_reader: *Io.File.Reader) SectionHeaderIterator` |
| `iterateSectionHeadersBuffer` | `pub fn iterateSectionHeadersBuffer(h: *const Header, buf: []const u8) SectionHeaderBufferIterator` |
| `iterateDynamicSection` | `pub fn iterateDynamicSection( h: *const Header, file_reader: *Io.File.Reader, offset: u64, size: u64, ) DynamicSectionIterator` |
| `iterateDynamicSectionBuffer` | `pub fn iterateDynamicSectionBuffer( h: *const Header, buf: []const u8, offset: u64, size: u64, ) DynamicSectionBufferIterator` |
| `read` | `pub fn read(r: *Io.Reader) ReadError!Header` |
| `init` | `pub fn init(hdr: anytype, endian: Endian) Header` |
| `next` | `pub fn next(it: *ProgramHeaderIterator) !?Elf64.Phdr` |
| `next` | `pub fn next(it: *ProgramHeaderBufferIterator) !?Elf64.Phdr` |
| `takeProgramHeader` | `pub fn takeProgramHeader(reader: *Io.Reader, is_64: bool, endian: Endian) !Elf64.Phdr` |
| `next` | `pub fn next(it: *SectionHeaderIterator) !?Elf64.Shdr` |
| `next` | `pub fn next(it: *SectionHeaderBufferIterator) !?Elf64.Shdr` |
| `takeSectionHeader` | `pub fn takeSectionHeader(reader: *Io.Reader, is_64: bool, endian: Endian) !Elf64.Shdr` |
| `next` | `pub fn next(it: *DynamicSectionIterator) !?Elf64.Dyn` |
| `next` | `pub fn next(it: *DynamicSectionBufferIterator) !?Elf64.Dyn` |
| `takeDynamicSection` | `pub fn takeDynamicSection(reader: *Io.Reader, is_64: bool, endian: Endian) !Elf64.Dyn` |
| `st_type` | `pub inline fn st_type(self: @This()) u4` |
| `st_bind` | `pub inline fn st_bind(self: @This()) u4` |
| `st_type` | `pub inline fn st_type(self: @This()) u4` |
| `st_bind` | `pub inline fn st_bind(self: @This()) u4` |
| `r_sym` | `pub inline fn r_sym(self: @This()) u24` |
| `r_type` | `pub inline fn r_type(self: @This()) u8` |
| `r_sym` | `pub inline fn r_sym(self: @This()) u32` |
| `r_type` | `pub inline fn r_type(self: @This()) u32` |
| `r_sym` | `pub inline fn r_sym(self: @This()) u24` |
| `r_type` | `pub inline fn r_type(self: @This()) u8` |
| `r_sym` | `pub inline fn r_sym(self: @This()) u32` |
| `r_type` | `pub inline fn r_type(self: @This()) u32` |
| `size` | `pub inline fn size(class: CLASS) u8` |
| `ElfN` | `pub fn ElfN(comptime class: CLASS) type` |
| `endian` | `pub inline fn endian(data: DATA) std.lang.Endian` |
| `date` | `pub fn date(self: ar_hdr) std.fmt.ParseIntError!u64` |
| `size` | `pub fn size(self: ar_hdr) std.fmt.ParseIntError!u32` |
| `isStrtab` | `pub fn isStrtab(self: ar_hdr) bool` |
| `isSymtab` | `pub fn isSymtab(self: ar_hdr) bool` |
| `isSymtab64` | `pub fn isSymtab64(self: ar_hdr) bool` |
| `isSymdef` | `pub fn isSymdef(self: ar_hdr) bool` |
| `isSymdefSorted` | `pub fn isSymdefSorted(self: ar_hdr) bool` |
| `name` | `pub fn name(self: *const ar_hdr) ?[]const u8` |
| `nameOffset` | `pub fn nameOffset(self: ar_hdr) std.fmt.ParseIntError!?u32` |
| `calculate` | `pub fn calculate(name: []const u8) u32` |
| `calculate` | `pub fn calculate(name: []const u8) u32` |

## enums

| Function | Signature |
|----------|-----------|
| `fromInt` | `pub fn fromInt(comptime E: type, integer: anytype) ?E` |
| `EnumFieldStruct` | `pub fn EnumFieldStruct(comptime E: type, comptime Data: type, comptime field_default: ?Data) type` |
| `valuesFromFields` | `pub inline fn valuesFromFields(comptime E: type, comptime field_values: []const comptime_int) []const E` |
| `values` | `pub inline fn values(comptime E: type) []const E` |
| `tagName` | `pub fn tagName(comptime E: type, e: E) ?[:0]const u8` |
| `directEnumArrayLen` | `pub fn directEnumArrayLen(comptime E: type, comptime max_unused_slots: comptime_int) comptime_int` |
| `directEnumArray` | `pub fn directEnumArray( comptime E: type, comptime Data: type, comptime max_unused_slots: comptime_int, init_values: EnumFieldStruct(E, Data, null), ) [directEnumArrayLen(E, max_unused_slots)]Data` |
| `directEnumArrayDefault` | `pub fn directEnumArrayDefault( comptime E: type, comptime Data: type, comptime default: ?Data, comptime max_unused_slots: comptime_int, init_values: EnumFieldStruct(E, Data, default), ) [directEnumArrayLen(E, max_unused_slots)]Data` |
| `EnumSet` | `pub fn EnumSet(comptime E: type) type` |
| `init` | `pub fn init(init_values: EnumFieldStruct(E, bool, false)) Self` |
| `initMany` | `pub fn initMany(keys: []const Key) Self` |
| `initOne` | `pub fn initOne(key: Key) Self` |
| `count` | `pub fn count(self: Self) usize` |
| `contains` | `pub fn contains(self: Self, key: Key) bool` |
| `insert` | `pub fn insert(self: *Self, key: Key) void` |
| `remove` | `pub fn remove(self: *Self, key: Key) void` |
| `setPresent` | `pub fn setPresent(self: *Self, key: Key, present: bool) void` |
| `toggle` | `pub fn toggle(self: *Self, key: Key) void` |
| `toggleSet` | `pub fn toggleSet(self: *Self, other: Self) void` |
| `toggleAll` | `pub fn toggleAll(self: *Self) void` |
| `setUnion` | `pub fn setUnion(self: *Self, other: Self) void` |
| `setIntersection` | `pub fn setIntersection(self: *Self, other: Self) void` |
| `eql` | `pub fn eql(self: Self, other: Self) bool` |
| `subsetOf` | `pub fn subsetOf(self: Self, other: Self) bool` |
| `supersetOf` | `pub fn supersetOf(self: Self, other: Self) bool` |
| `complement` | `pub fn complement(self: Self) Self` |
| `unionWith` | `pub fn unionWith(self: Self, other: Self) Self` |
| `intersectWith` | `pub fn intersectWith(self: Self, other: Self) Self` |
| `xorWith` | `pub fn xorWith(self: Self, other: Self) Self` |
| `differenceWith` | `pub fn differenceWith(self: Self, other: Self) Self` |
| `iterator` | `pub fn iterator(self: *const Self) Iterator` |
| `next` | `pub fn next(self: *Iterator) ?Key` |
| `EnumMap` | `pub fn EnumMap(comptime E: type, comptime V: type) type` |
| `init` | `pub fn init(init_values: EnumFieldStruct(E, ?Value, @as(?Value, null))) Self` |
| `initFull` | `pub fn initFull(value: Value) Self` |
| `initFullWith` | `pub fn initFullWith(init_values: EnumFieldStruct(E, Value, null)) Self` |
| `initFullWithDefault` | `pub fn initFullWithDefault(comptime default: ?Value, init_values: EnumFieldStruct(E, Value, default)) Self` |
| `count` | `pub fn count(self: *const Self) usize` |
| `contains` | `pub fn contains(self: *const Self, key: Key) bool` |
| `get` | `pub fn get(self: *const Self, key: Key) ?Value` |
| `getAssertContains` | `pub fn getAssertContains(self: *const Self, key: Key) Value` |
| `getPtr` | `pub fn getPtr(self: *Self, key: Key) ?*Value` |
| `getPtrConst` | `pub fn getPtrConst(self: *const Self, key: Key) ?*const Value` |
| `getPtrAssertContains` | `pub fn getPtrAssertContains(self: *Self, key: Key) *Value` |
| `getPtrConstAssertContains` | `pub fn getPtrConstAssertContains(self: *const Self, key: Key) *const Value` |
| `put` | `pub fn put(self: *Self, key: Key, value: Value) void` |
| `putUninitialized` | `pub fn putUninitialized(self: *Self, key: Key) *Value` |
| `fetchPut` | `pub fn fetchPut(self: *Self, key: Key, value: Value) ?Value` |
| `remove` | `pub fn remove(self: *Self, key: Key) void` |
| `fetchRemove` | `pub fn fetchRemove(self: *Self, key: Key) ?Value` |
| `iterator` | `pub fn iterator(self: *Self) Iterator` |
| `next` | `pub fn next(self: *Iterator) ?Entry` |
| `EnumMultiset` | `pub fn EnumMultiset(comptime E: type) type` |
| `BoundedEnumMultiset` | `pub fn BoundedEnumMultiset(comptime E: type, comptime CountSize: type) type` |
| `init` | `pub fn init(init_counts: EnumFieldStruct(E, CountSize, 0)) Self` |
| `initWithCount` | `pub fn initWithCount(comptime c: CountSize) Self` |
| `count` | `pub fn count(self: Self) usize` |
| `contains` | `pub fn contains(self: Self, key: E) bool` |
| `removeAll` | `pub fn removeAll(self: *Self, key: E) void` |
| `addAssertSafe` | `pub fn addAssertSafe(self: *Self, key: E, c: CountSize) void` |
| `add` | `pub fn add(self: *Self, key: E, c: CountSize) error` |
| `remove` | `pub fn remove(self: *Self, key: E, c: CountSize) void` |
| `getCount` | `pub fn getCount(self: Self, key: E) CountSize` |
| `setCount` | `pub fn setCount(self: *Self, key: E, c: CountSize) void` |
| `addSetAssertSafe` | `pub fn addSetAssertSafe(self: *Self, other: Self) void` |
| `addSet` | `pub fn addSet(self: *Self, other: Self) error` |
| `removeSet` | `pub fn removeSet(self: *Self, other: Self) void` |
| `eql` | `pub fn eql(self: Self, other: Self) bool` |
| `subsetOf` | `pub fn subsetOf(self: Self, other: Self) bool` |
| `supersetOf` | `pub fn supersetOf(self: Self, other: Self) bool` |
| `plusAssertSafe` | `pub fn plusAssertSafe(self: Self, other: Self) Self` |
| `plus` | `pub fn plus(self: Self, other: Self) error` |
| `minus` | `pub fn minus(self: Self, other: Self) Self` |
| `iterator` | `pub fn iterator(self: *Self) Iterator` |
| `EnumArray` | `pub fn EnumArray(comptime E: type, comptime V: type) type` |
| `init` | `pub fn init(init_values: EnumFieldStruct(E, Value, null)) Self` |
| `initDefault` | `pub fn initDefault(comptime default: ?Value, init_values: EnumFieldStruct(E, Value, default)) Self` |
| `initUndefined` | `pub fn initUndefined() Self` |
| `initFill` | `pub fn initFill(v: Value) Self` |
| `get` | `pub fn get(self: Self, key: Key) Value` |
| `getPtr` | `pub fn getPtr(self: *Self, key: Key) *Value` |
| `getPtrConst` | `pub fn getPtrConst(self: *const Self, key: Key) *const Value` |
| `set` | `pub fn set(self: *Self, key: Key, value: Value) void` |
| `iterator` | `pub fn iterator(self: *Self) Iterator` |
| `next` | `pub fn next(self: *Iterator) ?Entry` |
| `EnumIndexer` | `pub fn EnumIndexer(comptime E: type) type` |
| `indexOf` | `pub fn indexOf(e: E) usize` |
| `keyForIndex` | `pub fn keyForIndex(i: usize) E` |
| `indexOf` | `pub fn indexOf(e: E) usize` |
| `keyForIndex` | `pub fn keyForIndex(i: usize) E` |
| `indexOf` | `pub fn indexOf(e: E) usize` |
| `keyForIndex` | `pub fn keyForIndex(i: usize) E` |
| `indexOf` | `pub fn indexOf(e: E) usize` |
| `keyForIndex` | `pub fn keyForIndex(i: usize) E` |

## fmt

| Function | Signature |
|----------|-----------|
| `toNumber` | `pub fn toNumber(o: Options, mode: Number.Mode, case: Case) Number` |
| `base` | `pub fn base(mode: Mode) ?u8` |
| `parse` | `pub fn parse(comptime bytes: []const u8) Placeholder` |
| `number` | `pub fn number(self: *@This()) ?usize` |
| `until` | `pub fn until(self: *@This(), delimiter: u8) []const u8` |
| `char` | `pub fn char(self: *@This()) ?u8` |
| `maybe` | `pub fn maybe(self: *@This(), byte: u8) bool` |
| `specifier` | `pub fn specifier(self: *@This()) !Specifier` |
| `peek` | `pub fn peek(self: *@This(), i: usize) ?u8` |
| `hasUnusedArgs` | `pub fn hasUnusedArgs(self: *@This()) bool` |
| `nextArg` | `pub fn nextArg(self: *@This(), arg_index: ?usize) ?usize` |
| `printInt` | `pub fn printInt(buffer: []u8, value: anytype, base: u8, case: Case, options: Options) usize` |
| `digits2` | `pub fn digits2(value: u8) [2]u8` |
| `Alt` | `pub fn Alt( comptime Data: type, comptime formatFn: fn (data: Data, writer: *Writer) Writer.Error!void, ) type` |
| `format` | `pub inline fn format(self: @This(), writer: *Writer) Writer.Error!void` |
| `alt` | `pub fn alt( context: anytype, comptime func_name: @EnumLiteral(), ) Alt(@TypeOf(context), @field(switch (@typeInfo(@TypeOf(context)))` |
| `other` | `pub fn other(ex: @This(), w: *Writer) Writer.Error!void` |
| `parseInt` | `pub fn parseInt(comptime T: type, buf: []const u8, base: u8) ParseIntError!T` |
| `parseIntWithGenericCharacter` | `pub fn parseIntWithGenericCharacter( comptime Result: type, comptime Character: type, buf: []const Character, base: u8, ) ParseIntError!Result` |
| `parseUnsigned` | `pub fn parseUnsigned(comptime T: type, buf: []const u8, base: u8) ParseIntError!T` |
| `parseIntSizeSuffix` | `pub fn parseIntSizeSuffix(buf: []const u8, digit_base: u8) ParseIntError!usize` |
| `charToDigit` | `pub fn charToDigit(c: u8, base: u8) (error` |
| `digitToChar` | `pub fn digitToChar(digit: u8, case: Case) u8` |
| `bufPrint` | `pub fn bufPrint(buf: []u8, comptime fmt: []const u8, args: anytype) BufPrintError![]u8` |
| `bufPrintSentinel` | `pub fn bufPrintSentinel( buf: []u8, comptime fmt: []const u8, args: anytype, comptime sentinel: u8, ) BufPrintError![:sentinel]u8` |
| `count` | `pub fn count(comptime fmt: []const u8, args: anytype) usize` |
| `allocPrint` | `pub fn allocPrint(gpa: Allocator, comptime fmt: []const u8, args: anytype) Allocator.Error![]u8` |
| `allocPrintSentinel` | `pub fn allocPrintSentinel( gpa: Allocator, comptime fmt: []const u8, args: anytype, comptime sentinel: u8, ) Allocator.Error![:sentinel]u8` |
| `comptimePrint` | `pub inline fn comptimePrint(comptime fmt: []const u8, args: anytype) *const [count(fmt, args):0]u8` |
| `format` | `pub fn format(s: @This(), writer: *Writer) Writer.Error!void` |
| `bytesToHex` | `pub fn bytesToHex(input: anytype, case: Case) [input.len * 2]u8` |
| `hexToBytes` | `pub fn hexToBytes(out: []u8, input: []const u8) ![]u8` |
| `format` | `pub fn format(self: R, writer: *Writer) Writer.Error!void` |
| `hex` | `pub fn hex(x: anytype) [@typeInfo(@TypeOf(x)).int.bits / 4]u8` |

## fmt / fp

| Function | Signature |
|----------|-----------|
| `parse` | `pub fn parse(comptime FT: type, s: []const u8) ParseError!FT` |
| `bufferSize` | `pub fn bufferSize(comptime mode: Mode, comptime T: type) comptime_int` |
| `render` | `pub fn render(s: []u8, f: anytype, options: Options) FormatError![]const u8` |
| `init` | `pub fn init(storage: []BigInt.Limb, m: u128, e: i32) Exact` |

## fmt / fp_bigint

| Function | Signature |
|----------|-----------|
| `limbsNeeded` | `pub fn limbsNeeded(comptime Backing: type) usize` |
| `init` | `pub fn init(storage: []Limb) BigInt` |
| `set` | `pub fn set(b: *BigInt, v: u128) void` |
| `isZero` | `pub fn isZero(b: *const BigInt) bool` |
| `mul` | `pub fn mul(b: *BigInt, m: Limb) void` |
| `divRem` | `pub fn divRem(b: *BigInt, d: Limb) Limb` |
| `shl` | `pub fn shl(b: *BigInt, bits: usize) void` |
| `splitHigh` | `pub fn splitHigh(b: *BigInt, k: usize) BigInt.Limb` |

## fs / path

| Function | Signature |
|----------|-----------|
| `isSep` | `pub fn isSep(byte: u8) bool` |
| `isSep` | `pub inline fn isSep(comptime path_type: PathType, comptime T: type, c: T) bool` |
| `join` | `pub fn join(allocator: Allocator, paths: []const []const u8) ![]u8` |
| `joinZ` | `pub fn joinZ(allocator: Allocator, paths: []const []const u8) ![:0]u8` |
| `fmtJoin` | `pub fn fmtJoin(paths: []const []const u8) std.fmt.Alt([]const []const u8, formatJoin)` |
| `isAbsoluteZ` | `pub fn isAbsoluteZ(path_c: [*:0]const u8) bool` |
| `isAbsolute` | `pub fn isAbsolute(path: []const u8) bool` |
| `isAbsoluteWindows` | `pub fn isAbsoluteWindows(path: []const u8) bool` |
| `isAbsoluteWindowsW` | `pub fn isAbsoluteWindowsW(path_w: [*:0]const u16) bool` |
| `isAbsoluteWindowsWtf16` | `pub fn isAbsoluteWindowsWtf16(path: []const u16) bool` |
| `isAbsoluteWindowsZ` | `pub fn isAbsoluteWindowsZ(path_c: [*:0]const u8) bool` |
| `isAbsolutePosix` | `pub fn isAbsolutePosix(path: []const u8) bool` |
| `isAbsolutePosixZ` | `pub fn isAbsolutePosixZ(path_c: [*:0]const u8) bool` |
| `windowsParsePath` | `pub fn windowsParsePath(path: []const u8) WindowsPath` |
| `parsePath` | `pub fn parsePath(path: []const u8) switch (native_os)` |
| `parsePathPosix` | `pub fn parsePathPosix(path: []const u8) PosixPath` |
| `WindowsPath2` | `pub fn WindowsPath2(comptime T: type) type` |
| `parsePathWindows` | `pub fn parsePathWindows(comptime T: type, path: []const T) WindowsPath2(T)` |
| `diskDesignator` | `pub fn diskDesignator(path: []const u8) []const u8` |
| `diskDesignatorWindows` | `pub fn diskDesignatorWindows(path: []const u8) []const u8` |
| `resolveAlloc` | `pub fn resolveAlloc(gpa: Allocator, paths: []const []const u8) Allocator.Error![]u8` |
| `resolveAppend` | `pub fn resolveAppend(gpa: Allocator, al: *std.ArrayList(u8), paths: []const []const u8) Allocator.Error!void` |
| `resolveAllocWindows` | `pub fn resolveAllocWindows(gpa: Allocator, paths: []const []const u8) Allocator.Error![]u8` |
| `resolveAppendWindows` | `pub fn resolveAppendWindows(gpa: Allocator, al: *std.ArrayList(u8), paths: []const []const u8) Allocator.Error!void` |
| `resolveAllocPosix` | `pub fn resolveAllocPosix(gpa: Allocator, paths: []const []const u8) Allocator.Error![]u8` |
| `resolveAppendPosix` | `pub fn resolveAppendPosix(gpa: Allocator, al: *std.ArrayList(u8), paths: []const []const u8) Allocator.Error!void` |
| `dirname` | `pub fn dirname(path: []const u8) ?[]const u8` |
| `dirnameWindows` | `pub fn dirnameWindows(path: []const u8) ?[]const u8` |
| `dirnamePosix` | `pub fn dirnamePosix(path: []const u8) ?[]const u8` |
| `basename` | `pub fn basename(path: []const u8) []const u8` |
| `basenamePosix` | `pub fn basenamePosix(path: []const u8) []const u8` |
| `basenameWindows` | `pub fn basenameWindows(path: []const u8) []const u8` |
| `relativeAlloc` | `pub fn relativeAlloc( gpa: Allocator, cwd: []const u8, environ_map: ?*const std.process.Environ.Map, from: []const u8, to: []const u8, ) Allocator.Error![]u8` |
| `relativeAppend` | `pub fn relativeAppend( gpa: Allocator, al: *std.ArrayList(u8), cwd: []const u8, environ_map: ?*const std.process.Environ.Map, from: []const u8, to: []const u8, ) Allocator.Error!void` |
| `relativeAllocWindows` | `pub fn relativeAllocWindows( gpa: Allocator, cwd: []const u8, environ_map: ?*const std.process.Environ.Map, from: []const u8, to: []const u8, ) Allocator.Error![]u8` |
| `relativeAppendWindows` | `pub fn relativeAppendWindows( gpa: Allocator, al: *std.ArrayList(u8), cwd: []const u8, environ_map: ?*const std.process.Environ.Map, from: []const u8, to: []const u8, ) Allocator.Error!void` |
| `relativeAllocPosix` | `pub fn relativeAllocPosix(gpa: Allocator, cwd: []const u8, from: []const u8, to: []const u8) Allocator.Error![]u8` |
| `relativeAppendPosix` | `pub fn relativeAppendPosix( gpa: Allocator, al: *std.ArrayList(u8), cwd: []const u8, from: []const u8, to: []const u8, ) Allocator.Error!void` |
| `extension` | `pub fn extension(path: []const u8) []const u8` |
| `stem` | `pub fn stem(path: []const u8) []const u8` |
| `ComponentIterator` | `pub fn ComponentIterator(comptime path_type: PathType, comptime T: type) type` |
| `init` | `pub fn init(path: []const T) Self` |
| `root` | `pub fn root(self: Self) ?[]const T` |
| `first` | `pub fn first(self: *Self) ?Component` |
| `last` | `pub fn last(self: *Self) ?Component` |
| `next` | `pub fn next(self: *Self) ?Component` |
| `peekNext` | `pub fn peekNext(self: Self) ?Component` |
| `previous` | `pub fn previous(self: *Self) ?Component` |
| `peekPrevious` | `pub fn peekPrevious(self: Self) ?Component` |
| `componentIterator` | `pub fn componentIterator(path: []const u8) NativeComponentIterator` |
| `getWin32PathType` | `pub fn getWin32PathType(comptime T: type, path: []const T) Win32PathType` |

## hash

| Function | Signature |
|----------|-----------|
| `int` | `pub fn int(input: anytype) @TypeOf(input)` |

## hash / Adler32

| Function | Signature |
|----------|-----------|
| `permute` | `pub fn permute(state: u32, input: []const u8) u32` |
| `update` | `pub fn update(a: *Adler32, input: []const u8) void` |
| `hash` | `pub fn hash(input: []const u8) u32` |

## hash / auto_hash

| Function | Signature |
|----------|-----------|
| `hashPointer` | `pub fn hashPointer(hasher: anytype, key: anytype, comptime strat: HashStrategy) void` |
| `hashArray` | `pub fn hashArray(hasher: anytype, key: anytype, comptime strat: HashStrategy) void` |
| `hash` | `pub fn hash(hasher: anytype, key: anytype, comptime strat: HashStrategy) void` |
| `autoHash` | `pub fn autoHash(hasher: anytype, key: anytype) void` |
| `init` | `pub fn init(allocator: mem.Allocator, a_: u32, b_: u16, c_: bool) !Self` |

## hash / benchmark

| Function | Signature |
|----------|-----------|
| `benchTime` | `pub fn benchTime(io: Io) i96` |
| `benchmarkHash` | `pub fn benchmarkHash(comptime H: anytype, bytes: usize, allocator: std.mem.Allocator, io: Io) !Result` |
| `benchmarkHashSmallKeys` | `pub fn benchmarkHashSmallKeys(comptime H: anytype, key_size: usize, bytes: usize, allocator: std.mem.Allocator, io: Io) !Result` |
| `benchmarkHashSmallKeysArrayPtr` | `pub fn benchmarkHashSmallKeysArrayPtr( comptime H: anytype, comptime key_size: usize, bytes: usize, allocator: std.mem.Allocator, io: Io, ) !Result` |
| `benchmarkHashSmallKeysArray` | `pub fn benchmarkHashSmallKeysArray( comptime H: anytype, comptime key_size: usize, bytes: usize, allocator: std.mem.Allocator, io: Io, ) !Result` |
| `benchmarkHashSmallApi` | `pub fn benchmarkHashSmallApi(comptime H: anytype, key_size: usize, bytes: usize, allocator: std.mem.Allocator, io: Io) !Result` |
| `main` | `pub fn main(init: std.process.Init) !void` |

## hash / cityhash

| Function | Signature |
|----------|-----------|
| `hash` | `pub fn hash(str: []const u8) u32` |
| `hash` | `pub fn hash(str: []const u8) u64` |
| `hashWithSeed` | `pub fn hashWithSeed(str: []const u8, seed: u64) u64` |
| `hashWithSeeds` | `pub fn hashWithSeeds(str: []const u8, seed0: u64, seed1: u64) u64` |

## hash / crc

| Function | Signature |
|----------|-----------|
| `Algorithm` | `pub fn Algorithm(comptime W: type) type` |
| `Generic` | `pub fn Generic(comptime W: type, comptime algorithm: Algorithm(W)) type` |
| `init` | `pub fn init() Self` |
| `update` | `pub fn update(self: *Self, bytes: []const u8) void` |
| `final` | `pub fn final(self: Self) W` |
| `hash` | `pub fn hash(bytes: []const u8) W` |

## hash / crc / Crc32c

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init() Wrapper` |
| `update` | `pub fn update(w: *Wrapper, bytes: []const u8) void` |
| `final` | `pub fn final(w: Wrapper) u32` |
| `hash` | `pub fn hash(bytes: []const u8) u32` |

## hash / fnv

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init() Self` |
| `update` | `pub fn update(self: *Self, input: []const u8) void` |
| `final` | `pub fn final(self: *Self) T` |
| `hash` | `pub fn hash(input: []const u8) T` |

## hash / murmur

| Function | Signature |
|----------|-----------|
| `hash` | `pub fn hash(str: []const u8) u32` |
| `hashWithSeed` | `pub fn hashWithSeed(str: []const u8, seed: u32) u32` |
| `hashUint32` | `pub fn hashUint32(v: u32) u32` |
| `hashUint32WithSeed` | `pub fn hashUint32WithSeed(v: u32, seed: u32) u32` |
| `hashUint64` | `pub fn hashUint64(v: u64) u32` |
| `hashUint64WithSeed` | `pub fn hashUint64WithSeed(v: u64, seed: u32) u32` |
| `hash` | `pub fn hash(str: []const u8) u64` |
| `hashWithSeed` | `pub fn hashWithSeed(str: []const u8, seed: u64) u64` |
| `hashUint32` | `pub fn hashUint32(v: u32) u64` |
| `hashUint32WithSeed` | `pub fn hashUint32WithSeed(v: u32, seed: u64) u64` |
| `hashUint64` | `pub fn hashUint64(v: u64) u64` |
| `hashUint64WithSeed` | `pub fn hashUint64WithSeed(v: u64, seed: u64) u64` |
| `hash` | `pub fn hash(str: []const u8) u32` |
| `hashWithSeed` | `pub fn hashWithSeed(str: []const u8, seed: u32) u32` |
| `hashUint32` | `pub fn hashUint32(v: u32) u32` |
| `hashUint32WithSeed` | `pub fn hashUint32WithSeed(v: u32, seed: u32) u32` |
| `hashUint64` | `pub fn hashUint64(v: u64) u32` |
| `hashUint64WithSeed` | `pub fn hashUint64WithSeed(v: u64, seed: u32) u32` |

## hash / verify

| Function | Signature |
|----------|-----------|
| `smhasher` | `pub fn smhasher(comptime hash_fn: anytype) u32` |
| `iterativeApi` | `pub fn iterativeApi(comptime Hash: anytype) !void` |

## hash / wyhash

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(seed: u64) Wyhash` |
| `update` | `pub fn update(self: *Wyhash, input: []const u8) void` |
| `final` | `pub fn final(self: *Wyhash) u64` |
| `hash` | `pub fn hash(seed: u64, input: []const u8) u64` |

## hash / xxhash

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(seed: u64) XxHash64` |
| `update` | `pub fn update(self: *XxHash64, input: anytype) void` |
| `final` | `pub fn final(self: *XxHash64) u64` |
| `hash` | `pub fn hash(seed: u64, input: anytype) u64` |
| `init` | `pub fn init(seed: u32) XxHash32` |
| `update` | `pub fn update(self: *XxHash32, input: []const u8) void` |
| `final` | `pub fn final(self: *XxHash32) u32` |
| `hash` | `pub fn hash(seed: u32, input: anytype) u32` |
| `hash` | `pub fn hash(seed: u64, input: anytype) u64` |
| `init` | `pub fn init(seed: u64) XxHash3` |
| `update` | `pub fn update(self: *XxHash3, input: anytype) void` |
| `final` | `pub fn final(self: *XxHash3) u64` |

## hash_map

| Function | Signature |
|----------|-----------|
| `Auto` | `pub fn Auto(comptime K: type, comptime V: type) type` |
| `String` | `pub fn String(comptime V: type) type` |
| `Custom` | `pub fn Custom( comptime K: type, comptime V: type, comptime Context: type, comptime max_load_percentage: u64, ) type` |
| `isUsed` | `pub fn isUsed(self: Metadata) bool` |
| `isTombstone` | `pub fn isTombstone(self: Metadata) bool` |
| `isFree` | `pub fn isFree(self: Metadata) bool` |
| `takeFingerprint` | `pub fn takeFingerprint(hash: Hash) FingerPrint` |
| `fill` | `pub fn fill(self: *Metadata, fp: FingerPrint) void` |
| `remove` | `pub fn remove(self: *Metadata) void` |
| `next` | `pub fn next(it: *Iterator) ?Entry` |
| `next` | `pub fn next(self: *@This()) ?*T` |
| `initEnsureCapacity` | `pub fn initEnsureCapacity(gpa: Allocator, expected_count: Size) Allocator.Error!Self` |
| `initEnsureCapacityContext` | `pub fn initEnsureCapacityContext( gpa: Allocator, expected_count: Size, ctx: Context, ) Allocator.Error!Self` |
| `lockPointers` | `pub fn lockPointers(self: *Self) void` |
| `unlockPointers` | `pub fn unlockPointers(self: *Self) void` |
| `deinit` | `pub fn deinit(self: *Self, allocator: Allocator) void` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(self: *Self, allocator: Allocator, new_size: Size) Allocator.Error!void` |
| `ensureTotalCapacityContext` | `pub fn ensureTotalCapacityContext(self: *Self, allocator: Allocator, new_size: Size, ctx: Context) Allocator.Error!void` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity(self: *Self, allocator: Allocator, additional_size: Size) Allocator.Error!void` |
| `ensureUnusedCapacityContext` | `pub fn ensureUnusedCapacityContext(self: *Self, allocator: Allocator, additional_size: Size, ctx: Context) Allocator.Error!void` |
| `clearRetainingCapacity` | `pub fn clearRetainingCapacity(self: *Self) void` |
| `clearAndFree` | `pub fn clearAndFree(self: *Self, allocator: Allocator) void` |
| `count` | `pub fn count(self: Self) Size` |
| `capacity` | `pub fn capacity(self: Self) Size` |
| `iterator` | `pub fn iterator(self: *const Self) Iterator` |
| `keyIterator` | `pub fn keyIterator(self: Self) KeyIterator` |
| `valueIterator` | `pub fn valueIterator(self: Self) ValueIterator` |
| `putNoClobber` | `pub fn putNoClobber(self: *Self, allocator: Allocator, key: K, value: V) Allocator.Error!void` |
| `putNoClobberContext` | `pub fn putNoClobberContext(self: *Self, allocator: Allocator, key: K, value: V, ctx: Context) Allocator.Error!void` |
| `putBoundedNoClobber` | `pub fn putBoundedNoClobber(self: *Self, key: K, value: V) Allocator.Error!void` |
| `putBoundedNoClobberContext` | `pub fn putBoundedNoClobberContext( self: *Self, key: K, value: V, ctx: Context, ) Allocator.Error!void` |
| `putAssumeCapacity` | `pub fn putAssumeCapacity(self: *Self, key: K, value: V) void` |
| `putAssumeCapacityContext` | `pub fn putAssumeCapacityContext(self: *Self, key: K, value: V, ctx: Context) void` |
| `putAssumeCapacityNoClobber` | `pub fn putAssumeCapacityNoClobber(self: *Self, key: K, value: V) void` |
| `putAssumeCapacityNoClobberContext` | `pub fn putAssumeCapacityNoClobberContext(self: *Self, key: K, value: V, ctx: Context) void` |
| `fetchPut` | `pub fn fetchPut(self: *Self, allocator: Allocator, key: K, value: V) Allocator.Error!?KV` |
| `fetchPutContext` | `pub fn fetchPutContext(self: *Self, allocator: Allocator, key: K, value: V, ctx: Context) Allocator.Error!?KV` |
| `fetchPutBounded` | `pub fn fetchPutBounded(self: *Self, key: K, value: V) Allocator.Error!?KV` |
| `fetchPutBoundedContext` | `pub fn fetchPutBoundedContext(self: *Self, key: K, value: V, ctx: Context) Allocator.Error!?KV` |
| `fetchPutAssumeCapacity` | `pub fn fetchPutAssumeCapacity(self: *Self, key: K, value: V) ?KV` |
| `fetchPutAssumeCapacityContext` | `pub fn fetchPutAssumeCapacityContext(self: *Self, key: K, value: V, ctx: Context) ?KV` |
| `fetchRemove` | `pub fn fetchRemove(self: *Self, key: K) ?KV` |
| `fetchRemoveContext` | `pub fn fetchRemoveContext(self: *Self, key: K, ctx: Context) ?KV` |
| `fetchRemoveAdapted` | `pub fn fetchRemoveAdapted(self: *Self, key: anytype, ctx: anytype) ?KV` |
| `getEntry` | `pub fn getEntry(self: Self, key: K) ?Entry` |
| `getEntryContext` | `pub fn getEntryContext(self: Self, key: K, ctx: Context) ?Entry` |
| `getEntryAdapted` | `pub fn getEntryAdapted(self: Self, key: anytype, ctx: anytype) ?Entry` |
| `put` | `pub fn put(self: *Self, allocator: Allocator, key: K, value: V) Allocator.Error!void` |
| `putContext` | `pub fn putContext(self: *Self, allocator: Allocator, key: K, value: V, ctx: Context) Allocator.Error!void` |
| `putBounded` | `pub fn putBounded(self: *Self, key: K, value: V) Allocator.Error!void` |
| `putBoundedContext` | `pub fn putBoundedContext(self: *Self, key: K, value: V, ctx: Context) Allocator.Error!void` |
| `getKeyPtr` | `pub fn getKeyPtr(self: Self, key: K) ?*K` |
| `getKeyPtrContext` | `pub fn getKeyPtrContext(self: Self, key: K, ctx: Context) ?*K` |
| `getKeyPtrAdapted` | `pub fn getKeyPtrAdapted(self: Self, key: anytype, ctx: anytype) ?*K` |
| `getKey` | `pub fn getKey(self: Self, key: K) ?K` |
| `getKeyContext` | `pub fn getKeyContext(self: Self, key: K, ctx: Context) ?K` |
| `getKeyAdapted` | `pub fn getKeyAdapted(self: Self, key: anytype, ctx: anytype) ?K` |
| `getPtr` | `pub fn getPtr(self: Self, key: K) ?*V` |
| `getPtrContext` | `pub fn getPtrContext(self: Self, key: K, ctx: Context) ?*V` |
| `getPtrAdapted` | `pub fn getPtrAdapted(self: Self, key: anytype, ctx: anytype) ?*V` |
| `get` | `pub fn get(self: Self, key: K) ?V` |
| `getContext` | `pub fn getContext(self: Self, key: K, ctx: Context) ?V` |
| `getAdapted` | `pub fn getAdapted(self: Self, key: anytype, ctx: anytype) ?V` |
| `getOrPut` | `pub fn getOrPut(self: *Self, allocator: Allocator, key: K) Allocator.Error!GetOrPutResult` |
| `getOrPutContext` | `pub fn getOrPutContext(self: *Self, allocator: Allocator, key: K, ctx: Context) Allocator.Error!GetOrPutResult` |
| `getOrPutAdapted` | `pub fn getOrPutAdapted(self: *Self, allocator: Allocator, key: anytype, key_ctx: anytype) Allocator.Error!GetOrPutResult` |
| `getOrPutContextAdapted` | `pub fn getOrPutContextAdapted(self: *Self, allocator: Allocator, key: anytype, key_ctx: anytype, ctx: Context) Allocator.Error!GetOrPutResult` |
| `getOrPutBounded` | `pub fn getOrPutBounded(self: *Self, key: K) Allocator.Error!GetOrPutResult` |
| `getOrPutBoundedContext` | `pub fn getOrPutBoundedContext( self: *Self, key: K, ctx: Context, ) Allocator.Error!GetOrPutResult` |
| `getOrPutBoundedAdapted` | `pub fn getOrPutBoundedAdapted( self: *Self, key: anytype, key_ctx: anytype, ) Allocator.Error!GetOrPutResult` |
| `getOrPutAssumeCapacity` | `pub fn getOrPutAssumeCapacity(self: *Self, key: K) GetOrPutResult` |
| `getOrPutAssumeCapacityContext` | `pub fn getOrPutAssumeCapacityContext(self: *Self, key: K, ctx: Context) GetOrPutResult` |
| `getOrPutAssumeCapacityAdapted` | `pub fn getOrPutAssumeCapacityAdapted(self: *Self, key: anytype, ctx: anytype) GetOrPutResult` |
| `getOrPutValue` | `pub fn getOrPutValue(self: *Self, allocator: Allocator, key: K, value: V) Allocator.Error!GetOrPutResult` |
| `getOrPutValueContext` | `pub fn getOrPutValueContext(self: *Self, allocator: Allocator, key: K, value: V, ctx: Context) Allocator.Error!GetOrPutResult` |
| `getOrPutValueBounded` | `pub fn getOrPutValueBounded( self: *Self, key: K, value: V, ) Allocator.Error!GetOrPutResult` |
| `getOrPutValueBoundedContext` | `pub fn getOrPutValueBoundedContext( self: *Self, key: K, value: V, ctx: Context, ) Allocator.Error!GetOrPutResult` |
| `contains` | `pub fn contains(self: Self, key: K) bool` |
| `containsContext` | `pub fn containsContext(self: Self, key: K, ctx: Context) bool` |
| `containsAdapted` | `pub fn containsAdapted(self: Self, key: anytype, ctx: anytype) bool` |
| `remove` | `pub fn remove(self: *Self, key: K) bool` |
| `removeContext` | `pub fn removeContext(self: *Self, key: K, ctx: Context) bool` |
| `removeAdapted` | `pub fn removeAdapted(self: *Self, key: anytype, ctx: anytype) bool` |
| `removeByPtr` | `pub fn removeByPtr(self: *Self, key_ptr: *const K) void` |
| `clone` | `pub fn clone(self: Self, allocator: Allocator) Allocator.Error!Self` |
| `cloneContext` | `pub fn cloneContext(self: Self, allocator: Allocator, new_ctx: anytype) Allocator.Error!Custom(K, V, @TypeOf(new_ctx), max_load_percentage)` |
| `move` | `pub fn move(self: *Self) Self` |
| `rehash` | `pub fn rehash(self: *Self) void` |
| `rehashContext` | `pub fn rehashContext(self: *Self, ctx: anytype) void` |
| `getAutoHashFn` | `pub fn getAutoHashFn(comptime K: type, comptime Context: type) (fn (Context, K) u64)` |
| `getAutoEqlFn` | `pub fn getAutoEqlFn(comptime K: type, comptime Context: type) (fn (Context, K, K) bool)` |
| `AutoContext` | `pub fn AutoContext(comptime K: type) type` |
| `hash` | `pub fn hash(self: @This(), s: []const u8) u64` |
| `eql` | `pub fn eql(self: @This(), a: []const u8, b: []const u8) bool` |
| `eqlString` | `pub fn eqlString(a: []const u8, b: []const u8) bool` |
| `hashString` | `pub fn hashString(s: []const u8) u64` |
| `eql` | `pub fn eql(_: @This(), a: u32, b: u32) bool` |
| `hash` | `pub fn hash(ctx: @This(), key: u32) u64` |
| `eql` | `pub fn eql(ctx: @This(), a: []const u8, b: u32) bool` |
| `hash` | `pub fn hash(_: @This(), adapted_key: []const u8) u64` |

## heap

| Function | Signature |
|----------|-----------|
| `MemoryPool` | `pub fn MemoryPool(comptime Item: type) type` |
| `pageSize` | `pub inline fn pageSize() usize` |
| `defaultQueryPageSize` | `pub fn defaultQueryPageSize() usize` |
| `testAllocator` | `pub fn testAllocator(base_allocator: mem.Allocator) !void` |
| `testAllocatorAligned` | `pub fn testAllocatorAligned(base_allocator: mem.Allocator) !void` |
| `testAllocatorLargeAlignment` | `pub fn testAllocatorLargeAlignment(base_allocator: mem.Allocator) !void` |
| `testAllocatorAlignedShrink` | `pub fn testAllocatorAlignedShrink(base_allocator: mem.Allocator) !void` |

## heap / ArenaAllocator

| Function | Signature |
|----------|-----------|
| `promote` | `pub fn promote(state: State, child_allocator: Allocator) ArenaAllocator` |
| `allocator` | `pub fn allocator(arena: *ArenaAllocator) Allocator` |
| `init` | `pub fn init(child_allocator: Allocator) ArenaAllocator` |
| `deinit` | `pub fn deinit(arena: ArenaAllocator) void` |
| `queryCapacity` | `pub fn queryCapacity(arena: ArenaAllocator) usize` |
| `reset` | `pub fn reset(arena: *ArenaAllocator, mode: ResetMode) bool` |

## heap / BufferFirstAllocator

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(buffer: []u8, fallback_allocator: Allocator) BufferFirstAllocator` |
| `allocator` | `pub fn allocator(self: *BufferFirstAllocator) Allocator` |

## heap / debug_allocator

| Function | Signature |
|----------|-----------|
| `DebugAllocator` | `pub fn DebugAllocator(comptime config: Config) type` |
| `allocator` | `pub fn allocator(self: *Self) Allocator` |
| `detectLeaks` | `pub fn detectLeaks(self: *Self) usize` |
| `flushRetainedMetadata` | `pub fn flushRetainedMetadata(self: *Self) void` |
| `deinit` | `pub fn deinit(self: *Self) std.heap.Check` |
| `deinitWithoutLeakChecks` | `pub fn deinitWithoutLeakChecks(self: *Self) void` |

## heap / FixedBufferAllocator

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(buffer: []u8) FixedBufferAllocator` |
| `allocator` | `pub fn allocator(self: *FixedBufferAllocator) Allocator` |
| `threadSafeAllocator` | `pub fn threadSafeAllocator(self: *FixedBufferAllocator) Allocator` |
| `ownsPtr` | `pub fn ownsPtr(self: *FixedBufferAllocator, ptr: [*]u8) bool` |
| `ownsSlice` | `pub fn ownsSlice(self: *FixedBufferAllocator, slice: []u8) bool` |
| `isLastAllocation` | `pub fn isLastAllocation(self: *FixedBufferAllocator, buf: []u8) bool` |
| `alloc` | `pub fn alloc(ctx: *anyopaque, n: usize, alignment: mem.Alignment, ra: usize) ?[*]u8` |
| `resize` | `pub fn resize( ctx: *anyopaque, buf: []u8, alignment: mem.Alignment, new_size: usize, return_address: usize, ) bool` |
| `remap` | `pub fn remap( context: *anyopaque, memory: []u8, alignment: mem.Alignment, new_len: usize, return_address: usize, ) ?[*]u8` |
| `free` | `pub fn free( ctx: *anyopaque, buf: []u8, alignment: mem.Alignment, return_address: usize, ) void` |
| `reset` | `pub fn reset(self: *FixedBufferAllocator) void` |

## heap / memory_pool

| Function | Signature |
|----------|-----------|
| `Aligned` | `pub fn Aligned(comptime Item: type, comptime alignment: Alignment) type` |
| `Extra` | `pub fn Extra(comptime Item: type, comptime pool_options: Options) type` |
| `initCapacity` | `pub fn initCapacity(allocator: Allocator, num: usize) Allocator.Error!Pool` |
| `deinit` | `pub fn deinit(pool: *Pool, allocator: Allocator) void` |
| `addCapacity` | `pub fn addCapacity(pool: *Pool, allocator: Allocator, num: usize) Allocator.Error!void` |
| `reset` | `pub fn reset(pool: *Pool, allocator: Allocator, mode: ResetMode) bool` |
| `create` | `pub fn create(pool: *Pool, allocator: Allocator) Allocator.Error!ItemPtr` |
| `destroy` | `pub fn destroy(pool: *Pool, ptr: ItemPtr) void` |

## heap / PageAllocator

| Function | Signature |
|----------|-----------|
| `map` | `pub fn map(n: usize, alignment: Alignment) ?[*]u8` |
| `unmap` | `pub fn unmap(memory: []align(page_size_min) u8) void` |
| `realloc` | `pub fn realloc(uncasted_memory: []u8, alignment: Alignment, new_len: usize, may_move: bool) ?[*]u8` |

## heap / SafeAllocator

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init( /// Must be thread-safe for this allocator to be thread-safe backing: mem.Allocator, options: Options, ) SafeAllocator` |
| `deinit` | `pub fn deinit(s: *SafeAllocator) usize` |
| `deinitLog` | `pub fn deinitLog(s: *SafeAllocator, log: bool) usize` |
| `allocator` | `pub fn allocator(s: *SafeAllocator) mem.Allocator` |
| `format` | `pub fn format(m: FormatMemory, w: *std.Io.Writer) std.Io.Writer.Error!void` |

## http

| Function | Signature |
|----------|-----------|
| `requestHasBody` | `pub fn requestHasBody(m: Method) bool` |
| `responseHasBody` | `pub fn responseHasBody(m: Method) bool` |
| `safe` | `pub fn safe(m: Method) bool` |
| `idempotent` | `pub fn idempotent(m: Method) bool` |
| `cacheable` | `pub fn cacheable(m: Method) bool` |
| `phrase` | `pub fn phrase(self: Status) ?[]const u8` |
| `class` | `pub fn class(self: Status) Class` |
| `fromString` | `pub fn fromString(s: []const u8) ?ContentEncoding` |
| `minBufferCapacity` | `pub fn minBufferCapacity(ce: ContentEncoding) usize` |
| `init` | `pub fn init(integer: u64) RemainingChunkLen` |
| `int` | `pub fn int(rcl: RemainingChunkLen) u64` |
| `receiveHead` | `pub fn receiveHead(reader: *Reader) HeadError![]const u8` |
| `bodyReader` | `pub fn bodyReader( reader: *Reader, transfer_buffer: []u8, transfer_encoding: TransferEncoding, content_length: ?u64, ) *std.Io.Reader` |
| `bodyReaderDecompressing` | `pub fn bodyReaderDecompressing( reader: *Reader, transfer_buffer: []u8, transfer_encoding: TransferEncoding, content_length: ?u64, content_encoding: ContentEncoding, decompress: *Decompress, decompress_buffer: []u8, ) *std.Io.Reader` |
| `init` | `pub fn init( decompress: *Decompress, transfer_reader: *std.Io.Reader, buffer: []u8, content_encoding: ContentEncoding, ) *std.Io.Reader` |
| `isEliding` | `pub fn isEliding(w: *const BodyWriter) bool` |
| `flush` | `pub fn flush(w: *BodyWriter) Error!void` |
| `end` | `pub fn end(w: *BodyWriter) Error!void` |
| `endUnflushed` | `pub fn endUnflushed(w: *BodyWriter) Error!void` |
| `endChunked` | `pub fn endChunked(w: *BodyWriter, options: EndChunkedOptions) Error!void` |
| `endChunkedUnflushed` | `pub fn endChunkedUnflushed(w: *BodyWriter, options: EndChunkedOptions) Error!void` |
| `contentLengthDrain` | `pub fn contentLengthDrain(w: *Writer, data: []const []const u8, splat: usize) Error!usize` |
| `noneDrain` | `pub fn noneDrain(w: *Writer, data: []const []const u8, splat: usize) Error!usize` |
| `elidingDrain` | `pub fn elidingDrain(w: *Writer, data: []const []const u8, splat: usize) Error!usize` |
| `elidingSendFile` | `pub fn elidingSendFile(w: *Writer, file_reader: *File.Reader, limit: std.Io.Limit) Writer.FileError!usize` |
| `noneSendFile` | `pub fn noneSendFile(w: *Writer, file_reader: *File.Reader, limit: std.Io.Limit) Writer.FileError!usize` |
| `contentLengthSendFile` | `pub fn contentLengthSendFile(w: *Writer, file_reader: *File.Reader, limit: std.Io.Limit) Writer.FileError!usize` |
| `chunkedSendFile` | `pub fn chunkedSendFile(w: *Writer, file_reader: *File.Reader, limit: std.Io.Limit) Writer.FileError!usize` |
| `chunkedDrain` | `pub fn chunkedDrain(w: *Writer, data: []const []const u8, splat: usize) Error!usize` |

## http / ChunkParser

| Function | Signature |
|----------|-----------|
| `feed` | `pub fn feed(p: *ChunkParser, bytes: []const u8) usize` |

## http / Client

| Function | Signature |
|----------|-----------|
| `findConnection` | `pub fn findConnection(pool: *ConnectionPool, io: Io, criteria: Criteria) Io.Cancelable!?*Connection` |
| `acquireUnsafe` | `pub fn acquireUnsafe(pool: *ConnectionPool, connection: *Connection) void` |
| `acquire` | `pub fn acquire(pool: *ConnectionPool, io: Io, connection: *Connection) Io.Cancelable!void` |
| `release` | `pub fn release(pool: *ConnectionPool, connection: *Connection, io: Io) void` |
| `addUsed` | `pub fn addUsed(pool: *ConnectionPool, io: Io, connection: *Connection) Io.Cancelable!void` |
| `resize` | `pub fn resize(pool: *ConnectionPool, io: Io, new_size: usize) Io.Cancelable!void` |
| `deinit` | `pub fn deinit(pool: *ConnectionPool, io: Io) void` |
| `fromScheme` | `pub fn fromScheme(scheme: []const u8) ?Protocol` |
| `fromUri` | `pub fn fromUri(uri: Uri) ?Protocol` |
| `getReadError` | `pub fn getReadError(c: *const Connection) ?ReadError` |
| `host` | `pub fn host(c: *Connection) HostName` |
| `destroy` | `pub fn destroy(c: *Connection, io: Io) void` |
| `writer` | `pub fn writer(c: *Connection) *Writer` |
| `reader` | `pub fn reader(c: *Connection) *Reader` |
| `flush` | `pub fn flush(c: *Connection) Writer.Error!void` |
| `end` | `pub fn end(c: *Connection) Writer.Error!void` |
| `parse` | `pub fn parse(bytes: []const u8) ParseError!Head` |
| `iterateHeaders` | `pub fn iterateHeaders(h: Head) http.HeaderIterator` |
| `reader` | `pub fn reader(response: *Response, transfer_buffer: []u8) *Reader` |
| `readerDecompressing` | `pub fn readerDecompressing( response: *Response, transfer_buffer: []u8, decompress: *http.Decompress, decompress_buffer: []u8, ) *Reader` |
| `bodyErr` | `pub fn bodyErr(response: *const Response) ?http.Reader.BodyError` |
| `iterateTrailers` | `pub fn iterateTrailers(response: *const Response) http.HeaderIterator` |
| `init` | `pub fn init(n: u16) RedirectBehavior` |
| `subtractOne` | `pub fn subtractOne(rb: *RedirectBehavior) void` |
| `remaining` | `pub fn remaining(rb: RedirectBehavior) u16` |
| `deinit` | `pub fn deinit(r: *Request) void` |
| `sendBodiless` | `pub fn sendBodiless(r: *Request) Writer.Error!void` |
| `sendBodilessUnflushed` | `pub fn sendBodilessUnflushed(r: *Request) Writer.Error!void` |
| `sendBody` | `pub fn sendBody(r: *Request, buffer: []u8) Writer.Error!http.BodyWriter` |
| `sendBodyComplete` | `pub fn sendBodyComplete(r: *Request, body: []u8) Writer.Error!void` |
| `sendBodyUnflushed` | `pub fn sendBodyUnflushed(r: *Request, buffer: []u8) Writer.Error!http.BodyWriter` |
| `receiveHead` | `pub fn receiveHead(r: *Request, redirect_buffer: []u8) ReceiveHeadError!Response` |
| `deinit` | `pub fn deinit(client: *Client) void` |
| `initDefaultProxies` | `pub fn initDefaultProxies(client: *Client, arena: Allocator, environ_map: *const std.process.Environ.Map) !void` |
| `valueLength` | `pub fn valueLength(user_len: usize, password_len: usize) usize` |
| `valueLengthFromUri` | `pub fn valueLengthFromUri(uri: Uri) usize` |
| `value` | `pub fn value(uri: Uri, out: []u8) []u8` |
| `write` | `pub fn write(uri: Uri, out: *Writer) Writer.Error!void` |
| `connectTcp` | `pub fn connectTcp( client: *Client, host: HostName, port: u16, protocol: Protocol, ) ConnectTcpError!*Connection` |
| `connectTcpOptions` | `pub fn connectTcpOptions(client: *Client, options: ConnectTcpOptions) ConnectTcpError!*Connection` |
| `connectUnix` | `pub fn connectUnix(client: *Client, path: []const u8) ConnectUnixError!*Connection` |
| `connectProxied` | `pub fn connectProxied( client: *Client, proxy: *Proxy, proxied_host: HostName, proxied_port: u16, ) !*Connection` |
| `connect` | `pub fn connect( client: *Client, host: HostName, port: u16, protocol: Protocol, ) ConnectError!*Connection` |
| `request` | `pub fn request( client: *Client, method: http.Method, uri: Uri, options: RequestOptions, ) RequestError!Request` |
| `fetch` | `pub fn fetch(client: *Client, options: FetchOptions) FetchError!FetchResult` |

## http / HeaderIterator

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(bytes: []const u8) HeaderIterator` |
| `next` | `pub fn next(it: *HeaderIterator) ?std.http.Header` |

## http / HeadParser

| Function | Signature |
|----------|-----------|
| `feed` | `pub fn feed(p: *HeadParser, bytes: []const u8) usize` |

## http / Server

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(in: *Reader, out: *Writer) Server` |
| `receiveHead` | `pub fn receiveHead(s: *Server) ReceiveHeadError!Request` |
| `parse` | `pub fn parse(bytes: []const u8) ParseError!Head` |
| `iterateHeaders` | `pub fn iterateHeaders(r: *const Request) http.HeaderIterator` |
| `respond` | `pub fn respond( request: *Request, content: []const u8, options: RespondOptions, ) ExpectContinueError!void` |
| `respondUnflushed` | `pub fn respondUnflushed( request: *Request, content: []const u8, options: RespondOptions, ) ExpectContinueError!void` |
| `respondStreaming` | `pub fn respondStreaming( request: *Request, buffer: []u8, options: RespondStreamingOptions, ) ExpectContinueError!http.BodyWriter` |
| `upgradeRequested` | `pub fn upgradeRequested(request: *const Request) UpgradeRequest` |
| `respondWebSocket` | `pub fn respondWebSocket(request: *Request, options: WebSocketOptions) ExpectContinueError!WebSocket` |
| `readerExpectContinue` | `pub fn readerExpectContinue(request: *Request, buffer: []u8) ExpectContinueError!*Reader` |
| `readerExpectNone` | `pub fn readerExpectNone(request: *Request, buffer: []u8) *Reader` |
| `writeExpectContinue` | `pub fn writeExpectContinue(request: *Request) ExpectContinueError!void` |
| `readSmallMessage` | `pub fn readSmallMessage(ws: *WebSocket) ReadSmallTextMessageError!SmallMessage` |
| `writeMessage` | `pub fn writeMessage(ws: *WebSocket, data: []const u8, op: Opcode) Writer.Error!void` |
| `writeMessageUnflushed` | `pub fn writeMessageUnflushed(ws: *WebSocket, data: []const u8, op: Opcode) Writer.Error!void` |
| `writeMessageVec` | `pub fn writeMessageVec(ws: *WebSocket, data: [][]const u8, op: Opcode) Writer.Error!void` |
| `writeMessageVecUnflushed` | `pub fn writeMessageVecUnflushed(ws: *WebSocket, data: [][]const u8, op: Opcode) Writer.Error!void` |
| `flush` | `pub fn flush(ws: *WebSocket) Writer.Error!void` |

## Io

| Function | Signature |
|----------|-----------|
| `fromIndex` | `pub fn fromIndex(i: usize) OptionalIndex` |
| `toIndex` | `pub fn toIndex(oi: OptionalIndex) u32` |
| `operate` | `pub fn operate(io: Io, operation: Operation) Cancelable!Operation.Result` |
| `operateTimeout` | `pub fn operateTimeout(io: Io, operation: Operation, timeout: Timeout) OperateTimeoutError!Operation.Result` |
| `init` | `pub fn init(storage: []Operation.Storage) Batch` |
| `add` | `pub fn add(batch: *Batch, operation: Operation) u32` |
| `addAt` | `pub fn addAt(batch: *Batch, index: u32, operation: Operation) void` |
| `next` | `pub fn next(batch: *Batch) ?Completion` |
| `awaitAsync` | `pub fn awaitAsync(batch: *Batch, io: Io) Cancelable!void` |
| `awaitConcurrent` | `pub fn awaitConcurrent(batch: *Batch, io: Io, timeout: Timeout) AwaitConcurrentError!void` |
| `cancel` | `pub fn cancel(batch: *Batch, io: Io) void` |
| `limited` | `pub fn limited(n: usize) Limit` |
| `limited64` | `pub fn limited64(n: u64) Limit` |
| `countVec` | `pub fn countVec(data: []const []const u8) Limit` |
| `min` | `pub fn min(a: Limit, b: Limit) Limit` |
| `max` | `pub fn max(a: Limit, b: Limit) Limit` |
| `minInt` | `pub fn minInt(l: Limit, n: usize) usize` |
| `minInt64` | `pub fn minInt64(l: Limit, n: u64) usize` |
| `slice` | `pub fn slice(l: Limit, s: []u8) []u8` |
| `sliceConst` | `pub fn sliceConst(l: Limit, s: []const u8) []const u8` |
| `toInt` | `pub fn toInt(l: Limit) ?usize` |
| `toInt64` | `pub fn toInt64(l: Limit) ?u64` |
| `slice1` | `pub fn slice1(l: Limit, non_empty_buffer: []u8) []u8` |
| `nonzero` | `pub fn nonzero(l: Limit) bool` |
| `subtract` | `pub fn subtract(l: Limit, amount: usize) ?Limit` |
| `now` | `pub fn now(clock: Clock, io: Io) Io.Timestamp` |
| `resolution` | `pub fn resolution(clock: Clock, io: Io) ResolutionError!Io.Duration` |
| `now` | `pub fn now(io: Io, clock: Clock) Clock.Timestamp` |
| `wait` | `pub fn wait(t: Clock.Timestamp, io: Io) Cancelable!void` |
| `durationTo` | `pub fn durationTo(from: Clock.Timestamp, to: Clock.Timestamp) Clock.Duration` |
| `addDuration` | `pub fn addDuration(from: Clock.Timestamp, duration: Clock.Duration) Clock.Timestamp` |
| `subDuration` | `pub fn subDuration(from: Clock.Timestamp, duration: Clock.Duration) Clock.Timestamp` |
| `fromNow` | `pub fn fromNow(io: Io, duration: Clock.Duration) Clock.Timestamp` |
| `untilNow` | `pub fn untilNow(timestamp: Clock.Timestamp, io: Io) Clock.Duration` |
| `durationFromNow` | `pub fn durationFromNow(timestamp: Clock.Timestamp, io: Io) Clock.Duration` |
| `toClock` | `pub fn toClock(t: Clock.Timestamp, io: Io, clock: Clock) Clock.Timestamp` |
| `compare` | `pub fn compare(lhs: Clock.Timestamp, op: math.CompareOperator, rhs: Clock.Timestamp) bool` |
| `sleep` | `pub fn sleep(duration: Clock.Duration, io: Io) Cancelable!void` |
| `now` | `pub fn now(io: Io, clock: Clock) Io.Timestamp` |
| `durationTo` | `pub fn durationTo(from: Timestamp, to: Timestamp) Duration` |
| `addDuration` | `pub fn addDuration(from: Timestamp, duration: Duration) Timestamp` |
| `subDuration` | `pub fn subDuration(from: Timestamp, duration: Duration) Timestamp` |
| `withClock` | `pub fn withClock(t: Timestamp, clock: Clock) Clock.Timestamp` |
| `fromNanoseconds` | `pub fn fromNanoseconds(x: i96) Timestamp` |
| `toMicroseconds` | `pub fn toMicroseconds(t: Timestamp) i64` |
| `toMilliseconds` | `pub fn toMilliseconds(t: Timestamp) i64` |
| `toSeconds` | `pub fn toSeconds(t: Timestamp) i64` |
| `toNanoseconds` | `pub fn toNanoseconds(t: Timestamp) i96` |
| `formatNumber` | `pub fn formatNumber(t: Timestamp, w: *std.Io.Writer, n: std.fmt.Number) std.Io.Writer.Error!void` |
| `untilNow` | `pub fn untilNow(t: Timestamp, io: Io, clock: Clock) Duration` |
| `compare` | `pub fn compare(lhs: Timestamp, op: math.CompareOperator, rhs: Timestamp) bool` |
| `fromNanoseconds` | `pub fn fromNanoseconds(x: i96) Duration` |
| `fromMicroseconds` | `pub fn fromMicroseconds(x: i64) Duration` |
| `fromMilliseconds` | `pub fn fromMilliseconds(x: i64) Duration` |
| `fromSeconds` | `pub fn fromSeconds(x: i64) Duration` |
| `toMicroseconds` | `pub fn toMicroseconds(d: Duration) i64` |
| `toMilliseconds` | `pub fn toMilliseconds(d: Duration) i64` |
| `toSeconds` | `pub fn toSeconds(d: Duration) i64` |
| `toNanoseconds` | `pub fn toNanoseconds(d: Duration) i96` |
| `format` | `pub fn format(duration: Duration, w: *Writer) Writer.Error!void` |
| `toTimestamp` | `pub fn toTimestamp(t: Timeout, io: Io) ?Clock.Timestamp` |
| `toDeadline` | `pub fn toDeadline(t: Timeout, io: Io) Timeout` |
| `toDurationFromNow` | `pub fn toDurationFromNow(t: Timeout, io: Io) ?Clock.Duration` |
| `sleep` | `pub fn sleep(timeout: Timeout, io: Io) Cancelable!void` |
| `Future` | `pub fn Future(Result: type) type` |
| `cancel` | `pub fn cancel(f: *@This(), io: Io) Result` |
| `await` | `pub fn await(f: *@This(), io: Io) Result` |
| `async` | `pub fn async(g: *Group, io: Io, function: anytype, args: std.meta.ArgsTuple(@TypeOf(function))) void` |
| `concurrent` | `pub fn concurrent(g: *Group, io: Io, function: anytype, args: std.meta.ArgsTuple(@TypeOf(function))) ConcurrentError!void` |
| `await` | `pub fn await(g: *Group, io: Io) Cancelable!void` |
| `cancel` | `pub fn cancel(g: *Group, io: Io) void` |
| `recancel` | `pub fn recancel(io: Io) void` |
| `swapCancelProtection` | `pub fn swapCancelProtection(io: Io, new: CancelProtection) CancelProtection` |
| `checkCancel` | `pub fn checkCancel(io: Io) Cancelable!void` |
| `Select` | `pub fn Select(comptime U: type) type` |
| `init` | `pub fn init(io: Io, buffer: []U) S` |
| `async` | `pub fn async( s: *S, comptime field: Field, function: anytype, args: std.meta.ArgsTuple(@TypeOf(function)), ) void` |
| `concurrent` | `pub fn concurrent( s: *S, comptime field: Field, function: anytype, args: std.meta.ArgsTuple(@TypeOf(function)), ) ConcurrentError!void` |
| `await` | `pub fn await(s: *S) Cancelable!U` |
| `awaitMany` | `pub fn awaitMany(s: *S, buffer: []U, min: usize) Cancelable!usize` |
| `cancel` | `pub fn cancel(s: *S) ?U` |
| `cancelDiscard` | `pub fn cancelDiscard(s: *S) void` |
| `futexWait` | `pub fn futexWait(io: Io, comptime T: type, ptr: *align(@alignOf(u32)) const T, expected: T) Cancelable!void` |
| `futexWaitTimeout` | `pub fn futexWaitTimeout(io: Io, comptime T: type, ptr: *align(@alignOf(u32)) const T, expected: T, timeout: Timeout) Cancelable!void` |
| `futexWaitUncancelable` | `pub fn futexWaitUncancelable(io: Io, comptime T: type, ptr: *align(@alignOf(u32)) const T, expected: T) void` |
| `futexWake` | `pub fn futexWake(io: Io, comptime T: type, ptr: *align(@alignOf(u32)) const T, max_waiters: u32) void` |
| `tryLock` | `pub fn tryLock(m: *Mutex) bool` |
| `lock` | `pub fn lock(m: *Mutex, io: Io) Cancelable!void` |
| `lockUncancelable` | `pub fn lockUncancelable(m: *Mutex, io: Io) void` |
| `unlock` | `pub fn unlock(m: *Mutex, io: Io) void` |
| `wait` | `pub fn wait(cond: *Condition, io: Io, mutex: *Mutex) Cancelable!void` |
| `waitTimeout` | `pub fn waitTimeout(cond: *Condition, io: Io, mutex: *Mutex, timeout: Timeout) WaitTimeoutError!void` |
| `waitUncancelable` | `pub fn waitUncancelable(cond: *Condition, io: Io, mutex: *Mutex) void` |
| `signal` | `pub fn signal(cond: *Condition, io: Io) void` |
| `broadcast` | `pub fn broadcast(cond: *Condition, io: Io) void` |
| `isSet` | `pub fn isSet(event: *const Event) bool` |
| `wait` | `pub fn wait(event: *Event, io: Io) Cancelable!void` |
| `waitUncancelable` | `pub fn waitUncancelable(event: *Event, io: Io) void` |
| `waitTimeout` | `pub fn waitTimeout(event: *Event, io: Io, timeout: Timeout) WaitTimeoutError!void` |
| `set` | `pub fn set(e: *Event, io: Io) void` |
| `reset` | `pub fn reset(e: *Event) void` |
| `init` | `pub fn init(buffer: []u8) TypeErasedQueue` |
| `close` | `pub fn close(q: *TypeErasedQueue, io: Io) void` |
| `put` | `pub fn put(q: *TypeErasedQueue, io: Io, elements: []const u8, min: usize) (QueueClosedError || Cancelable)!usize` |
| `putUncancelable` | `pub fn putUncancelable(q: *TypeErasedQueue, io: Io, elements: []const u8, min: usize) QueueClosedError!usize` |
| `get` | `pub fn get(q: *TypeErasedQueue, io: Io, buffer: []u8, min: usize) (QueueClosedError || Cancelable)!usize` |
| `getUncancelable` | `pub fn getUncancelable(q: *TypeErasedQueue, io: Io, buffer: []u8, min: usize) QueueClosedError!usize` |
| `Queue` | `pub fn Queue(Elem: type) type` |
| `init` | `pub fn init(buffer: []Elem) @This()` |
| `close` | `pub fn close(q: *@This(), io: Io) void` |
| `put` | `pub fn put(q: *@This(), io: Io, elements: []const Elem, min: usize) (QueueClosedError || Cancelable)!usize` |
| `putAll` | `pub fn putAll(q: *@This(), io: Io, elements: []const Elem) (QueueClosedError || Cancelable)!void` |
| `putUncancelable` | `pub fn putUncancelable(q: *@This(), io: Io, elements: []const Elem, min: usize) QueueClosedError!usize` |
| `putOne` | `pub fn putOne(q: *@This(), io: Io, item: Elem) (QueueClosedError || Cancelable)!void` |
| `putOneUncancelable` | `pub fn putOneUncancelable(q: *@This(), io: Io, item: Elem) QueueClosedError!void` |
| `get` | `pub fn get(q: *@This(), io: Io, buffer: []Elem, min: usize) (QueueClosedError || Cancelable)!usize` |
| `getUncancelable` | `pub fn getUncancelable(q: *@This(), io: Io, buffer: []Elem, min: usize) QueueClosedError!usize` |
| `getOne` | `pub fn getOne(q: *@This(), io: Io) (QueueClosedError || Cancelable)!Elem` |
| `getOneUncancelable` | `pub fn getOneUncancelable(q: *@This(), io: Io) QueueClosedError!Elem` |
| `capacity` | `pub fn capacity(q: *const @This()) usize` |
| `async` | `pub fn async( io: Io, function: anytype, args: std.meta.ArgsTuple(@TypeOf(function)), ) Future(@typeInfo(@TypeOf(function)).@"fn".return_type.?)` |
| `concurrent` | `pub fn concurrent( io: Io, function: anytype, args: std.meta.ArgsTuple(@TypeOf(function)), ) ConcurrentError!Future(@typeInfo(@TypeOf(function)).@"fn".return_type.?)` |
| `sleep` | `pub fn sleep(io: Io, duration: Duration, clock: Clock) Cancelable!void` |
| `terminal` | `pub fn terminal(ls: LockedStderr) Terminal` |
| `clear` | `pub fn clear(ls: LockedStderr, buffer: []u8) Cancelable!void` |
| `lockStderr` | `pub fn lockStderr(io: Io, buffer: []u8, terminal_mode: ?Terminal.Mode) Cancelable!LockedStderr` |
| `tryLockStderr` | `pub fn tryLockStderr(io: Io, buffer: []u8, terminal_mode: ?Terminal.Mode) Cancelable!?LockedStderr` |
| `unlockStderr` | `pub fn unlockStderr(io: Io) void` |
| `random` | `pub fn random(io: Io, buffer: []u8) void` |
| `randomSecure` | `pub fn randomSecure(io: Io, buffer: []u8) RandomSecureError!void` |
| `noCrashHandler` | `pub fn noCrashHandler(userdata: ?*anyopaque) void` |
| `noAsync` | `pub fn noAsync(userdata: ?*anyopaque, result: []u8, result_alignment: std.mem.Alignment, context: []const u8, context_alignment: std.mem.Alignment, start: *const fn (context: *const anyopaque, result: *anyopaque) void) ?*AnyFuture` |
| `failingConcurrent` | `pub fn failingConcurrent( userdata: ?*anyopaque, result_len: usize, result_alignment: std.mem.Alignment, context: []const u8, context_alignment: std.mem.Alignment, start: *const fn (context: *const anyopaque, result: *anyopaque) void, ) ConcurrentError!*AnyFuture` |
| `unreachableAwait` | `pub fn unreachableAwait( userdata: ?*anyopaque, any_future: *AnyFuture, result: []u8, result_alignment: std.mem.Alignment, ) void` |
| `unreachableCancel` | `pub fn unreachableCancel( userdata: ?*anyopaque, any_future: *AnyFuture, result: []u8, result_alignment: std.mem.Alignment, ) void` |
| `noGroupAsync` | `pub fn noGroupAsync( userdata: ?*anyopaque, group: *Group, context: []const u8, context_alignment: std.mem.Alignment, start: *const fn (context: *const anyopaque) void, ) void` |
| `failingGroupConcurrent` | `pub fn failingGroupConcurrent( userdata: ?*anyopaque, group: *Group, context: []const u8, context_alignment: std.mem.Alignment, start: *const fn (context: *const anyopaque) void, ) ConcurrentError!void` |
| `unreachableGroupAwait` | `pub fn unreachableGroupAwait(userdata: ?*anyopaque, group: *Group, token: *anyopaque) Cancelable!void` |
| `unreachableGroupCancel` | `pub fn unreachableGroupCancel(userdata: ?*anyopaque, group: *Group, token: *anyopaque) void` |
| `unreachableRecancel` | `pub fn unreachableRecancel(userdata: ?*anyopaque) void` |
| `unreachableSwapCancelProtection` | `pub fn unreachableSwapCancelProtection(userdata: ?*anyopaque, new: CancelProtection) CancelProtection` |
| `unreachableCheckCancel` | `pub fn unreachableCheckCancel(userdata: ?*anyopaque) Cancelable!void` |
| `noFutexWait` | `pub fn noFutexWait(userdata: ?*anyopaque, ptr: *const u32, expected: u32, timeout: Timeout) Cancelable!void` |
| `noFutexWaitUncancelable` | `pub fn noFutexWaitUncancelable(userdata: ?*anyopaque, ptr: *const u32, expected: u32) void` |
| `noFutexWake` | `pub fn noFutexWake(userdata: ?*anyopaque, ptr: *const u32, max_waiters: u32) void` |
| `failingOperate` | `pub fn failingOperate(userdata: ?*anyopaque, operation: Operation) Cancelable!Operation.Result` |
| `unreachableBatchAwaitAsync` | `pub fn unreachableBatchAwaitAsync(userdata: ?*anyopaque, b: *Batch) Cancelable!void` |
| `unreachableBatchAwaitConcurrent` | `pub fn unreachableBatchAwaitConcurrent(userdata: ?*anyopaque, b: *Batch, timeout: Timeout) Batch.AwaitConcurrentError!void` |
| `unreachableBatchCancel` | `pub fn unreachableBatchCancel(userdata: ?*anyopaque, b: *Batch) void` |
| `failingDirCreateDir` | `pub fn failingDirCreateDir(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, permissions: Dir.Permissions) Dir.CreateDirError!void` |
| `failingDirCreateDirPath` | `pub fn failingDirCreateDirPath(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, permissions: Dir.Permissions) Dir.CreateDirPathError!Dir.CreatePathStatus` |
| `failingDirCreateDirPathOpen` | `pub fn failingDirCreateDirPathOpen(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, permissions: Dir.Permissions, options: Dir.OpenOptions) Dir.CreateDirPathOpenError!Dir` |
| `failingDirOpenDir` | `pub fn failingDirOpenDir(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, options: Dir.OpenOptions) Dir.OpenError!Dir` |
| `failingDirStat` | `pub fn failingDirStat(userdata: ?*anyopaque, dir: Dir) Dir.StatError!Dir.Stat` |
| `failingDirStatFile` | `pub fn failingDirStatFile(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, options: Dir.StatFileOptions) Dir.StatFileError!File.Stat` |
| `failingDirAccess` | `pub fn failingDirAccess(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, options: Dir.AccessOptions) Dir.AccessError!void` |
| `failingDirCreateFile` | `pub fn failingDirCreateFile(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, options: Dir.CreateFileOptions) File.OpenError!File` |
| `failingDirCreateFileAtomic` | `pub fn failingDirCreateFileAtomic(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, options: Dir.CreateFileAtomicOptions) Dir.CreateFileAtomicError!File.Atomic` |
| `failingDirOpenFile` | `pub fn failingDirOpenFile(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, flags: Dir.OpenFileOptions) File.OpenError!File` |
| `unreachableDirClose` | `pub fn unreachableDirClose(userdata: ?*anyopaque, dirs: []const Dir) void` |
| `noDirRead` | `pub fn noDirRead(userdata: ?*anyopaque, dir_reader: *Dir.Reader, buffer: []Dir.Entry) Dir.Reader.Error!usize` |
| `failingDirRealPath` | `pub fn failingDirRealPath(userdata: ?*anyopaque, dir: Dir, out_buffer: []u8) Dir.RealPathError!usize` |
| `failingDirRealPathFile` | `pub fn failingDirRealPathFile(userdata: ?*anyopaque, dir: Dir, path_name: []const u8, out_buffer: []u8) Dir.RealPathFileError!usize` |
| `failingDirDeleteFile` | `pub fn failingDirDeleteFile(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8) Dir.DeleteFileError!void` |
| `failingDirDeleteDir` | `pub fn failingDirDeleteDir(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8) Dir.DeleteDirError!void` |
| `failingDirRename` | `pub fn failingDirRename(userdata: ?*anyopaque, old_dir: Dir, old_sub_path: []const u8, new_dir: Dir, new_sub_path: []const u8) Dir.RenameError!void` |
| `failingDirRenamePreserve` | `pub fn failingDirRenamePreserve(userdata: ?*anyopaque, old_dir: Dir, old_sub_path: []const u8, new_dir: Dir, new_sub_path: []const u8) Dir.RenamePreserveError!void` |
| `failingDirSymLink` | `pub fn failingDirSymLink(userdata: ?*anyopaque, dir: Dir, target_path: []const u8, sym_link_path: []const u8, flags: Dir.SymLinkFlags) Dir.SymLinkError!void` |
| `failingDirReadLink` | `pub fn failingDirReadLink(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, buffer: []u8) Dir.ReadLinkError!usize` |
| `failingDirSetOwner` | `pub fn failingDirSetOwner(userdata: ?*anyopaque, dir: Dir, owner: ?File.Uid, group: ?File.Gid) Dir.SetOwnerError!void` |
| `failingDirSetFileOwner` | `pub fn failingDirSetFileOwner(userdata: ?*anyopaque, dir: std.Io.Dir, sub_path: []const u8, owner: ?File.Uid, group: ?File.Gid, options: Dir.SetFileOwnerOptions) Dir.SetFileOwnerError!void` |
| `failingDirSetPermissions` | `pub fn failingDirSetPermissions(userdata: ?*anyopaque, dir: Dir, permissions: Dir.Permissions) Dir.SetPermissionsError!void` |
| `failingDirSetFilePermissions` | `pub fn failingDirSetFilePermissions(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, permissions: File.Permissions, options: Dir.SetFilePermissionsOptions) Dir.SetFilePermissionsError!void` |
| `noDirSetTimestamps` | `pub fn noDirSetTimestamps(userdata: ?*anyopaque, dir: Dir, sub_path: []const u8, options: Dir.SetTimestampsOptions) Dir.SetTimestampsError!void` |
| `failingDirHardLink` | `pub fn failingDirHardLink(userdata: ?*anyopaque, old_dir: Dir, old_sub_path: []const u8, new_dir: Dir, new_sub_path: []const u8, options: Dir.HardLinkOptions) Dir.HardLinkError!void` |
| `failingFileStat` | `pub fn failingFileStat(userdata: ?*anyopaque, file: File) File.StatError!File.Stat` |
| `failingFileLength` | `pub fn failingFileLength(userdata: ?*anyopaque, file: File) File.LengthError!u64` |
| `unreachableFileClose` | `pub fn unreachableFileClose(userdata: ?*anyopaque, files: []const File) void` |
| `failingFileWritePositional` | `pub fn failingFileWritePositional(userdata: ?*anyopaque, file: File, header: []const u8, data: []const []const u8, splat: usize, offset: u64) File.WritePositionalError!usize` |
| `noFileWriteFileStreaming` | `pub fn noFileWriteFileStreaming(userdata: ?*anyopaque, file: File, header: []const u8, file_reader: *Io.File.Reader, limit: Io.Limit) File.Writer.WriteFileError!usize` |
| `noFileWriteFilePositional` | `pub fn noFileWriteFilePositional(userdata: ?*anyopaque, file: File, header: []const u8, file_reader: *Io.File.Reader, limit: Io.Limit, offset: u64) File.WriteFilePositionalError!usize` |
| `failingFileReadPositional` | `pub fn failingFileReadPositional(userdata: ?*anyopaque, file: File, data: []const []u8, offset: u64) File.ReadPositionalError!usize` |
| `failingFileSeekBy` | `pub fn failingFileSeekBy(userdata: ?*anyopaque, file: File, relative_offset: i64) File.SeekError!void` |
| `failingFileSeekTo` | `pub fn failingFileSeekTo(userdata: ?*anyopaque, file: File, absolute_offset: u64) File.SeekError!void` |
| `failingFileSync` | `pub fn failingFileSync(userdata: ?*anyopaque, file: File) File.SyncError!void` |
| `unreachableFileIsTty` | `pub fn unreachableFileIsTty(userdata: ?*anyopaque, file: File) Cancelable!bool` |
| `unreachableFileEnableAnsiEscapeCodes` | `pub fn unreachableFileEnableAnsiEscapeCodes(userdata: ?*anyopaque, file: File) File.EnableAnsiEscapeCodesError!void` |
| `unreachableFileSupportsAnsiEscapeCodes` | `pub fn unreachableFileSupportsAnsiEscapeCodes(userdata: ?*anyopaque, file: File) Cancelable!bool` |
| `failingFileSetLength` | `pub fn failingFileSetLength(userdata: ?*anyopaque, file: File, length: u64) File.SetLengthError!void` |
| `failingFileSetOwner` | `pub fn failingFileSetOwner(userdata: ?*anyopaque, file: File, owner: ?File.Uid, group: ?File.Gid) File.SetOwnerError!void` |
| `failingFileSetPermissions` | `pub fn failingFileSetPermissions(userdata: ?*anyopaque, file: File, permissions: File.Permissions) File.SetPermissionsError!void` |
| `noFileSetTimestamps` | `pub fn noFileSetTimestamps(userdata: ?*anyopaque, file: File, options: File.SetTimestampsOptions) File.SetTimestampsError!void` |
| `failingFileLock` | `pub fn failingFileLock(userdata: ?*anyopaque, file: File, lock: File.Lock) File.LockError!void` |
| `failingFileTryLock` | `pub fn failingFileTryLock(userdata: ?*anyopaque, file: File, lock: File.Lock) File.LockError!bool` |
| `unreachableFileUnlock` | `pub fn unreachableFileUnlock(userdata: ?*anyopaque, file: File) void` |
| `failingFileDowngradeLock` | `pub fn failingFileDowngradeLock(userdata: ?*anyopaque, file: File) File.DowngradeLockError!void` |
| `failingFileRealPath` | `pub fn failingFileRealPath(userdata: ?*anyopaque, file: File, out_buffer: []u8) File.RealPathError!usize` |
| `failingFileHardLink` | `pub fn failingFileHardLink(userdata: ?*anyopaque, file: File, new_dir: Dir, new_sub_path: []const u8, options: File.HardLinkOptions) File.HardLinkError!void` |
| `failingFileMemoryMapCreate` | `pub fn failingFileMemoryMapCreate(userdata: ?*anyopaque, file: File, options: File.MemoryMap.CreateOptions) File.MemoryMap.CreateError!File.MemoryMap` |
| `unreachableFileMemoryMapDestroy` | `pub fn unreachableFileMemoryMapDestroy(userdata: ?*anyopaque, mm: *File.MemoryMap) void` |
| `unreachableFileMemoryMapSetLength` | `pub fn unreachableFileMemoryMapSetLength(userdata: ?*anyopaque, mm: *File.MemoryMap, new_len: usize) File.MemoryMap.SetLengthError!void` |
| `unreachableFileMemoryMapRead` | `pub fn unreachableFileMemoryMapRead(userdata: ?*anyopaque, mm: *File.MemoryMap) File.ReadPositionalError!void` |
| `unreachableFileMemoryMapWrite` | `pub fn unreachableFileMemoryMapWrite(userdata: ?*anyopaque, mm: *File.MemoryMap) File.WritePositionalError!void` |
| `failingProcessExecutableOpen` | `pub fn failingProcessExecutableOpen(userdata: ?*anyopaque, flags: Dir.OpenFileOptions) std.process.OpenExecutableError!File` |
| `failingProcessExecutablePath` | `pub fn failingProcessExecutablePath(userdata: ?*anyopaque, buffer: []u8) std.process.ExecutablePathError!usize` |
| `unreachableLockStderr` | `pub fn unreachableLockStderr(userdata: ?*anyopaque, terminal_mode: ?Terminal.Mode) Cancelable!LockedStderr` |
| `noTryLockStderr` | `pub fn noTryLockStderr(userdata: ?*anyopaque, terminal_mode: ?Terminal.Mode) Cancelable!?LockedStderr` |
| `unreachableUnlockStderr` | `pub fn unreachableUnlockStderr(userdata: ?*anyopaque) void` |
| `failingProcessCurrentPath` | `pub fn failingProcessCurrentPath(userdata: ?*anyopaque, buffer: []u8) std.process.CurrentPathError!usize` |
| `failingProcessSetCurrentDir` | `pub fn failingProcessSetCurrentDir(userdata: ?*anyopaque, dir: Dir) std.process.SetCurrentDirError!void` |
| `failingProcessSetCurrentPath` | `pub fn failingProcessSetCurrentPath(userdata: ?*anyopaque, path: []const u8) std.process.SetCurrentPathError!void` |
| `failingProcessReplace` | `pub fn failingProcessReplace(userdata: ?*anyopaque, options: std.process.ReplaceOptions) std.process.ReplaceError` |
| `failingProcessSpawn` | `pub fn failingProcessSpawn(userdata: ?*anyopaque, options: std.process.SpawnOptions) std.process.SpawnError!std.process.Child` |
| `unreachableChildWait` | `pub fn unreachableChildWait(userdata: ?*anyopaque, child: *std.process.Child) std.process.Child.WaitError!std.process.Child.Term` |
| `unreachableChildKill` | `pub fn unreachableChildKill(userdata: ?*anyopaque, child: *std.process.Child) void` |
| `failingProgressParentFile` | `pub fn failingProgressParentFile(userdata: ?*anyopaque) std.Progress.ParentFileError!File` |
| `failingInheritParentDir` | `pub fn failingInheritParentDir(userdata: ?*anyopaque, handle: Dir.Handle) InheritParentHandleError!Dir` |
| `failingInheritParentFile` | `pub fn failingInheritParentFile(userdata: ?*anyopaque, handle: File.Handle, flags: File.Flags) InheritParentHandleError!File` |
| `noRandom` | `pub fn noRandom(userdata: ?*anyopaque, buffer: []u8) void` |
| `failingRandomSecure` | `pub fn failingRandomSecure(userdata: ?*anyopaque, buffer: []u8) RandomSecureError!void` |
| `noNow` | `pub fn noNow(userdata: ?*anyopaque, clock: Clock) Timestamp` |
| `failingClockResolution` | `pub fn failingClockResolution(userdata: ?*anyopaque, clock: Clock) Clock.ResolutionError!Duration` |
| `noSleep` | `pub fn noSleep(userdata: ?*anyopaque, clock: Timeout) Cancelable!void` |
| `failingNetListenIp` | `pub fn failingNetListenIp(userdata: ?*anyopaque, address: *const net.IpAddress, options: net.IpAddress.ListenOptions) net.IpAddress.ListenError!net.Socket` |
| `failingNetAccept` | `pub fn failingNetAccept(userdata: ?*anyopaque, listen_fd: net.Socket.Handle, options: net.Server.AcceptOptions) net.Server.AcceptError!net.Socket` |
| `failingNetBindIp` | `pub fn failingNetBindIp(userdata: ?*anyopaque, address: *const net.IpAddress, options: net.IpAddress.BindOptions) net.IpAddress.BindError!net.Socket` |
| `failingNetConnectIp` | `pub fn failingNetConnectIp(userdata: ?*anyopaque, address: *const net.IpAddress, options: net.IpAddress.ConnectOptions) net.IpAddress.ConnectError!net.Socket` |
| `failingNetListenUnix` | `pub fn failingNetListenUnix(userdata: ?*anyopaque, address: *const net.UnixAddress, options: net.UnixAddress.ListenOptions) net.UnixAddress.ListenError!net.Socket.Handle` |
| `failingNetConnectUnix` | `pub fn failingNetConnectUnix(userdata: ?*anyopaque, address: *const net.UnixAddress) net.UnixAddress.ConnectError!net.Socket.Handle` |
| `failingNetSocketCreatePair` | `pub fn failingNetSocketCreatePair(userdata: ?*anyopaque, options: net.Socket.CreatePairOptions) net.Socket.CreatePairError![2]net.Socket` |
| `failingNetWriteFile` | `pub fn failingNetWriteFile(userdata: ?*anyopaque, handle: net.Socket.Handle, header: []const u8, file_reader: *Io.File.Reader, limit: Io.Limit) net.Stream.Writer.WriteFileError!usize` |
| `unreachableNetClose` | `pub fn unreachableNetClose(userdata: ?*anyopaque, sockets: []const net.Socket) void` |
| `failingNetShutdown` | `pub fn failingNetShutdown(userdata: ?*anyopaque, handle: net.Socket.Handle, how: net.ShutdownHow) net.ShutdownError!void` |
| `failingNetInterfaceNameResolve` | `pub fn failingNetInterfaceNameResolve(userdata: ?*anyopaque, name: *const net.Interface.Name) net.Interface.Name.ResolveError!net.Interface` |
| `unreachableNetInterfaceName` | `pub fn unreachableNetInterfaceName(userdata: ?*anyopaque, interface: net.Interface) net.Interface.NameError!net.Interface.Name` |
| `failingNetLookup` | `pub fn failingNetLookup(userdata: ?*anyopaque, host_name: net.HostName, resolved: *Queue(net.HostName.LookupResult), options: net.HostName.LookupOptions) net.HostName.LookupError!void` |

## Io / Dir

| Function | Signature |
|----------|-----------|
| `cwd` | `pub fn cwd() Dir` |
| `init` | `pub fn init(dir: Dir, buffer: []align(@alignOf(usize)) u8) Reader` |
| `read` | `pub fn read(r: *Reader, io: Io, buffer: []Entry) Error!usize` |
| `next` | `pub fn next(r: *Reader, io: Io) Error!?Entry` |
| `reset` | `pub fn reset(r: *Reader) void` |
| `init` | `pub fn init(dir: Dir, reader_state: Reader.State) Iterator` |
| `next` | `pub fn next(it: *Iterator, io: Io) Error!?Entry` |
| `iterate` | `pub fn iterate(dir: Dir) Iterator` |
| `iterateAssumeFirstIteration` | `pub fn iterateAssumeFirstIteration(dir: Dir) Iterator` |
| `next` | `pub fn next(self: *SelectiveWalker, io: Io) Error!?Walker.Entry` |
| `enter` | `pub fn enter(self: *SelectiveWalker, io: Io, entry: Walker.Entry) !void` |
| `deinit` | `pub fn deinit(self: *SelectiveWalker, io: Io) void` |
| `leave` | `pub fn leave(self: *SelectiveWalker, io: Io) void` |
| `walkSelectively` | `pub fn walkSelectively(dir: Dir, allocator: Allocator) !SelectiveWalker` |
| `depth` | `pub fn depth(self: Walker.Entry) usize` |
| `next` | `pub fn next(self: *Walker, io: Io) !?Walker.Entry` |
| `deinit` | `pub fn deinit(self: *Walker, io: Io) void` |
| `leave` | `pub fn leave(self: *Walker, io: Io) void` |
| `walk` | `pub fn walk(dir: Dir, allocator: Allocator) Allocator.Error!Walker` |
| `access` | `pub fn access(dir: Dir, io: Io, sub_path: []const u8, options: AccessOptions) AccessError!void` |
| `accessAbsolute` | `pub fn accessAbsolute(io: Io, absolute_path: []const u8, options: AccessOptions) AccessError!void` |
| `openDir` | `pub fn openDir(dir: Dir, io: Io, sub_path: []const u8, options: OpenOptions) OpenError!Dir` |
| `openDirAbsolute` | `pub fn openDirAbsolute(io: Io, absolute_path: []const u8, options: OpenOptions) OpenError!Dir` |
| `close` | `pub fn close(dir: Dir, io: Io) void` |
| `closeMany` | `pub fn closeMany(io: Io, dirs: []const Dir) void` |
| `isRead` | `pub fn isRead(self: OpenFileOptions) bool` |
| `isWrite` | `pub fn isWrite(self: OpenFileOptions) bool` |
| `openFile` | `pub fn openFile(dir: Dir, io: Io, sub_path: []const u8, options: OpenFileOptions) File.OpenError!File` |
| `openFileAbsolute` | `pub fn openFileAbsolute(io: Io, absolute_path: []const u8, options: OpenFileOptions) File.OpenError!File` |
| `createFile` | `pub fn createFile(dir: Dir, io: Io, sub_path: []const u8, flags: CreateFileOptions) File.OpenError!File` |
| `createFileAbsolute` | `pub fn createFileAbsolute(io: Io, absolute_path: []const u8, flags: CreateFileOptions) File.OpenError!File` |
| `writeFile` | `pub fn writeFile(dir: Dir, io: Io, options: WriteFileOptions) WriteFileError!void` |
| `updateFile` | `pub fn updateFile( source_dir: Dir, io: Io, source_path: []const u8, dest_dir: Dir, /// If directories in this path do not exist, they are created. dest_path: []const u8, options: CopyFileOptions, ) !PrevStatus` |
| `readFile` | `pub fn readFile(dir: Dir, io: Io, file_path: []const u8, buffer: []u8) ReadFileError![]u8` |
| `createDir` | `pub fn createDir(dir: Dir, io: Io, sub_path: []const u8, permissions: Permissions) CreateDirError!void` |
| `createDirAbsolute` | `pub fn createDirAbsolute(io: Io, absolute_path: []const u8, permissions: Permissions) CreateDirError!void` |
| `createDirPath` | `pub fn createDirPath(dir: Dir, io: Io, sub_path: []const u8) CreateDirPathError!void` |
| `createDirPathStatus` | `pub fn createDirPathStatus(dir: Dir, io: Io, sub_path: []const u8, permissions: Permissions) CreateDirPathError!CreatePathStatus` |
| `createDirPathOpen` | `pub fn createDirPathOpen(dir: Dir, io: Io, sub_path: []const u8, options: CreateDirPathOpenOptions) CreateDirPathOpenError!Dir` |
| `stat` | `pub fn stat(dir: Dir, io: Io) StatError!Stat` |
| `statFile` | `pub fn statFile(dir: Dir, io: Io, sub_path: []const u8, options: StatFileOptions) StatFileError!Stat` |
| `realPath` | `pub fn realPath(dir: Dir, io: Io, out_buffer: []u8) RealPathError!usize` |
| `realPathFile` | `pub fn realPathFile(dir: Dir, io: Io, sub_path: []const u8, out_buffer: []u8) RealPathFileError!usize` |
| `realPathFileAlloc` | `pub fn realPathFileAlloc(dir: Dir, io: Io, sub_path: []const u8, allocator: Allocator) RealPathFileAllocError![:0]u8` |
| `realPathFileAbsolute` | `pub fn realPathFileAbsolute(io: Io, absolute_path: []const u8, out_buffer: []u8) RealPathFileError!usize` |
| `realPathFileAbsoluteAlloc` | `pub fn realPathFileAbsoluteAlloc(io: Io, absolute_path: []const u8, allocator: Allocator) RealPathFileAllocError![:0]u8` |
| `deleteFile` | `pub fn deleteFile(dir: Dir, io: Io, sub_path: []const u8) DeleteFileError!void` |
| `deleteFileAbsolute` | `pub fn deleteFileAbsolute(io: Io, absolute_path: []const u8) DeleteFileError!void` |
| `deleteDir` | `pub fn deleteDir(dir: Dir, io: Io, sub_path: []const u8) DeleteDirError!void` |
| `deleteDirAbsolute` | `pub fn deleteDirAbsolute(io: Io, absolute_path: []const u8) DeleteDirError!void` |
| `rename` | `pub fn rename( old_dir: Dir, old_sub_path: []const u8, new_dir: Dir, new_sub_path: []const u8, io: Io, ) RenameError!void` |
| `renameAbsolute` | `pub fn renameAbsolute(old_path: []const u8, new_path: []const u8, io: Io) RenameError!void` |
| `renamePreserve` | `pub fn renamePreserve( old_dir: Dir, old_sub_path: []const u8, new_dir: Dir, new_sub_path: []const u8, io: Io, ) RenamePreserveError!void` |
| `hardLink` | `pub fn hardLink( old_dir: Dir, old_sub_path: []const u8, new_dir: Dir, new_sub_path: []const u8, io: Io, options: HardLinkOptions, ) HardLinkError!void` |
| `symLink` | `pub fn symLink( dir: Dir, io: Io, target_path: []const u8, sym_link_path: []const u8, flags: SymLinkFlags, ) SymLinkError!void` |
| `symLinkAbsolute` | `pub fn symLinkAbsolute( io: Io, target_path: []const u8, sym_link_path: []const u8, flags: SymLinkFlags, ) SymLinkError!void` |
| `symLinkAtomic` | `pub fn symLinkAtomic( dir: Dir, io: Io, target_path: []const u8, sym_link_path: []const u8, flags: SymLinkFlags, ) !void` |
| `readLink` | `pub fn readLink(dir: Dir, io: Io, sub_path: []const u8, buffer: []u8) ReadLinkError!usize` |
| `readLinkAbsolute` | `pub fn readLinkAbsolute(io: Io, absolute_path: []const u8, buffer: []u8) ReadLinkError!usize` |
| `readFileAlloc` | `pub fn readFileAlloc( dir: Dir, io: Io, /// On Windows, should be encoded as [WTF-8](https://wtf-8.codeberg.page/). /// On WASI, should be encoded as valid UTF-8. /// On other platforms, an opaque sequence of bytes with no particular encoding. sub_path: []const u8, /// Used to allocate the result. gpa: Allocator, /// If reached or exceeded, `error.StreamTooLong` is returned instead. limit: Io.Limit, ) ReadFileAllocError![]u8` |
| `readFileAllocOptions` | `pub fn readFileAllocOptions( dir: Dir, io: Io, /// On Windows, should be encoded as [WTF-8](https://wtf-8.codeberg.page/). /// On WASI, should be encoded as valid UTF-8. /// On other platforms, an opaque sequence of bytes with no particular encoding. sub_path: []const u8, /// Used to allocate the result. gpa: Allocator, /// If reached or exceeded, `error.StreamTooLong` is returned instead. limit: Io.Limit, comptime alignment: std.mem.Alignment, comptime sentinel: ?u8, ) ReadFileAllocError!(if (sentinel) |s| [:s]align(alignment.toByteUnits()) u8 else []align(alignment.toByteUnits()) u8)` |
| `deleteTree` | `pub fn deleteTree(dir: Dir, io: Io, sub_path: []const u8) DeleteTreeError!void` |
| `deleteTreeMinStackSize` | `pub fn deleteTreeMinStackSize(dir: Dir, io: Io, sub_path: []const u8) DeleteTreeError!void` |
| `copyFile` | `pub fn copyFile( source_dir: Dir, source_path: []const u8, dest_dir: Dir, dest_path: []const u8, io: Io, options: CopyFileOptions, ) CopyFileError!void` |
| `copyFileAbsolute` | `pub fn copyFileAbsolute( source_path: []const u8, dest_path: []const u8, io: Io, options: CopyFileOptions, ) !void` |
| `createFileAtomic` | `pub fn createFileAtomic( dir: Dir, io: Io, sub_path: []const u8, options: CreateFileAtomicOptions, ) CreateFileAtomicError!File.Atomic` |
| `setPermissions` | `pub fn setPermissions(dir: Dir, io: Io, new_permissions: File.Permissions) SetPermissionsError!void` |
| `setFilePermissions` | `pub fn setFilePermissions( dir: Dir, io: Io, sub_path: []const u8, new_permissions: File.Permissions, options: SetFilePermissionsOptions, ) SetFilePermissionsError!void` |
| `setOwner` | `pub fn setOwner(dir: Dir, io: Io, owner: ?File.Uid, group: ?File.Gid) SetOwnerError!void` |
| `setFileOwner` | `pub fn setFileOwner( dir: Dir, io: Io, sub_path: []const u8, owner: ?File.Uid, group: ?File.Gid, options: SetFileOwnerOptions, ) SetFileOwnerError!void` |
| `setTimestamps` | `pub fn setTimestamps( dir: Dir, io: Io, sub_path: []const u8, options: SetTimestampsOptions, ) SetTimestampsError!void` |
| `setTimestampsNow` | `pub fn setTimestampsNow( dir: Dir, io: Io, sub_path: []const u8, options: SetTimestampsNowOptions, ) SetTimestampsError!void` |

## Io / Dispatch

| Function | Signature |
|----------|-----------|
| `allocator` | `pub fn allocator(ev: *Evented) std.mem.Allocator` |
| `io` | `pub fn io(ev: *Evented) Io` |
| `init` | `pub fn init(ev: *Evented, backing_allocator: Allocator, options: InitOptions) !void` |
| `deinit` | `pub fn deinit(ev: *Evented) void` |

## Io / fiber

| Function | Signature |
|----------|-----------|
| `contextSwitch` | `pub inline fn contextSwitch(s: *const Switch) *const Switch` |

## Io / File

| Function | Signature |
|----------|-----------|
| `stdout` | `pub fn stdout() File` |
| `stderr` | `pub fn stderr() File` |
| `stdin` | `pub fn stdin() File` |
| `stat` | `pub fn stat(file: File, io: Io) StatError!Stat` |
| `close` | `pub fn close(file: File, io: Io) void` |
| `closeMany` | `pub fn closeMany(io: Io, files: []const File) void` |
| `sync` | `pub fn sync(file: File, io: Io) SyncError!void` |
| `isTty` | `pub fn isTty(file: File, io: Io) Io.Cancelable!bool` |
| `enableAnsiEscapeCodes` | `pub fn enableAnsiEscapeCodes(file: File, io: Io) EnableAnsiEscapeCodesError!void` |
| `supportsAnsiEscapeCodes` | `pub fn supportsAnsiEscapeCodes(file: File, io: Io) Io.Cancelable!bool` |
| `setLength` | `pub fn setLength(file: File, io: Io, new_length: u64) SetLengthError!void` |
| `length` | `pub fn length(file: File, io: Io) LengthError!u64` |
| `setPermissions` | `pub fn setPermissions(file: File, io: Io, new_permissions: Permissions) SetPermissionsError!void` |
| `setOwner` | `pub fn setOwner(file: File, io: Io, owner: ?Uid, group: ?Gid) SetOwnerError!void` |
| `toAttributes` | `pub fn toAttributes(self: @This()) windows.FILE.ATTRIBUTE` |
| `readOnly` | `pub fn readOnly(self: @This()) bool` |
| `setReadOnly` | `pub fn setReadOnly(self: @This(), read_only: bool) @This()` |
| `toMode` | `pub fn toMode(self: @This()) std.posix.mode_t` |
| `fromMode` | `pub fn fromMode(mode: std.posix.mode_t) @This()` |
| `readOnly` | `pub fn readOnly(self: @This()) bool` |
| `setReadOnly` | `pub fn setReadOnly(self: @This(), read_only: bool) @This()` |
| `init` | `pub fn init(optional: ?Io.Timestamp) SetTimestamp` |
| `setTimestamps` | `pub fn setTimestamps(file: File, io: Io, options: SetTimestampsOptions) SetTimestampsError!void` |
| `setTimestampsNow` | `pub fn setTimestampsNow(file: File, io: Io) SetTimestampsError!void` |
| `readStreaming` | `pub fn readStreaming(file: File, io: Io, buffer: []const []u8) ReadStreamingError!usize` |
| `readPositional` | `pub fn readPositional(file: File, io: Io, buffer: []const []u8, offset: u64) ReadPositionalError!usize` |
| `writePositional` | `pub fn writePositional(file: File, io: Io, buffer: []const []const u8, offset: u64) WritePositionalError!usize` |
| `writePositionalAll` | `pub fn writePositionalAll(file: File, io: Io, bytes: []const u8, offset: u64) WritePositionalError!void` |
| `reader` | `pub fn reader(file: File, io: Io, buffer: []u8) Reader` |
| `readPositionalAll` | `pub fn readPositionalAll(file: File, io: Io, buffer: []u8, offset: u64) ReadPositionalError!usize` |
| `readerStreaming` | `pub fn readerStreaming(file: File, io: Io, buffer: []u8) Reader` |
| `writer` | `pub fn writer(file: File, io: Io, buffer: []u8) Writer` |
| `writerStreaming` | `pub fn writerStreaming(file: File, io: Io, buffer: []u8) Writer` |
| `writeStreaming` | `pub fn writeStreaming(file: File, io: Io, header: []const u8, data: []const []const u8, splat: usize) Writer.Error!usize` |
| `writeStreamingAll` | `pub fn writeStreamingAll(file: File, io: Io, bytes: []const u8) Writer.Error!void` |
| `lock` | `pub fn lock(file: File, io: Io, l: Lock) LockError!void` |
| `unlock` | `pub fn unlock(file: File, io: Io) void` |
| `tryLock` | `pub fn tryLock(file: File, io: Io, l: Lock) LockError!bool` |
| `downgradeLock` | `pub fn downgradeLock(file: File, io: Io) LockError!void` |
| `realPath` | `pub fn realPath(file: File, io: Io, out_buffer: []u8) RealPathError!usize` |
| `hardLink` | `pub fn hardLink( file: File, io: Io, new_dir: Dir, new_sub_path: []const u8, options: HardLinkOptions, ) HardLinkError!void` |
| `createMemoryMap` | `pub fn createMemoryMap(file: File, io: Io, options: MemoryMap.CreateOptions) MemoryMap.CreateError!MemoryMap` |

## Io / File / Atomic

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(af: *Atomic, io: Io) void` |
| `link` | `pub fn link(af: *Atomic, io: Io) LinkError!void` |
| `replace` | `pub fn replace(af: *Atomic, io: Io) ReplaceError!void` |

## Io / File / MemoryMap

| Function | Signature |
|----------|-----------|
| `create` | `pub fn create(io: Io, file: File, options: CreateOptions) CreateError!MemoryMap` |
| `destroy` | `pub fn destroy(mm: *MemoryMap, io: Io) void` |
| `setLength` | `pub fn setLength(mm: *MemoryMap, io: Io, new_len: usize) SetLengthError!void` |
| `read` | `pub fn read(mm: *MemoryMap, io: Io) File.ReadPositionalError!void` |
| `write` | `pub fn write(mm: *MemoryMap, io: Io) File.WritePositionalError!void` |

## Io / File / MultiReader

| Function | Signature |
|----------|-----------|
| `contexts` | `pub fn contexts(s: *Streams) []Context` |
| `storage` | `pub fn storage(s: *Streams) []Io.Operation.Storage` |
| `Buffer` | `pub fn Buffer(comptime n: usize) type` |
| `toStreams` | `pub fn toStreams(b: *@This()) *Streams` |
| `init` | `pub fn init(mr: *MultiReader, gpa: Allocator, io: Io, streams: *Streams, files: []const File) void` |
| `deinit` | `pub fn deinit(mr: *MultiReader) void` |
| `fileReader` | `pub fn fileReader(mr: *MultiReader, index: usize) *File.Reader` |
| `reader` | `pub fn reader(mr: *MultiReader, index: usize) *Io.Reader` |
| `checkAnyError` | `pub fn checkAnyError(mr: *const MultiReader) UnendingError!void` |
| `toOwnedSlice` | `pub fn toOwnedSlice(mr: *MultiReader, index: usize) Allocator.Error![]u8` |
| `fill` | `pub fn fill(mr: *MultiReader, unused_capacity: usize, timeout: Io.Timeout) FillError!void` |
| `fillRemaining` | `pub fn fillRemaining(mr: *MultiReader, timeout: Io.Timeout) Io.Batch.AwaitConcurrentError!void` |

## Io / File / Reader

| Function | Signature |
|----------|-----------|
| `toStreaming` | `pub fn toStreaming(m: @This()) @This()` |
| `toSimple` | `pub fn toSimple(m: @This()) @This()` |
| `initInterface` | `pub fn initInterface(buffer: []u8) Io.Reader` |
| `init` | `pub fn init(file: File, io: Io, buffer: []u8) Reader` |
| `initSize` | `pub fn initSize(file: File, io: Io, buffer: []u8, size: ?u64) Reader` |
| `initStreaming` | `pub fn initStreaming(file: File, io: Io, buffer: []u8) Reader` |
| `getSize` | `pub fn getSize(r: *Reader) SizeError!u64` |
| `seekBy` | `pub fn seekBy(r: *Reader, offset: i64) SeekError!void` |
| `seekTo` | `pub fn seekTo(r: *Reader, offset: u64) SeekError!void` |
| `logicalPos` | `pub fn logicalPos(r: *const Reader) u64` |
| `streamMode` | `pub fn streamMode(r: *Reader, w: *Io.Writer, limit: Io.Limit, mode: Mode) Io.Reader.StreamError!usize` |
| `atEnd` | `pub fn atEnd(r: *Reader) bool` |

## Io / File / Writer

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(file: File, io: Io, buffer: []u8) Writer` |
| `initStreaming` | `pub fn initStreaming(file: File, io: Io, buffer: []u8) Writer` |
| `initDetect` | `pub fn initDetect(file: File, io: Io, buffer: []u8) Io.Cancelable!Writer` |
| `initInterface` | `pub fn initInterface(buffer: []u8) Io.Writer` |
| `moveToReader` | `pub fn moveToReader(w: *Writer) File.Reader` |
| `drain` | `pub fn drain(io_w: *Io.Writer, data: []const []const u8, splat: usize) Io.Writer.Error!usize` |
| `sendFile` | `pub fn sendFile(io_w: *Io.Writer, file_reader: *Io.File.Reader, limit: Io.Limit) Io.Writer.FileError!usize` |
| `seekTo` | `pub fn seekTo(w: *Writer, offset: u64) (SeekError || Io.Writer.Error)!void` |
| `logicalPos` | `pub fn logicalPos(w: *const Writer) u64` |
| `seekToUnbuffered` | `pub fn seekToUnbuffered(w: *Writer, offset: u64) SeekError!void` |
| `end` | `pub fn end(w: *Writer) EndError!void` |
| `flush` | `pub fn flush(w: *Writer) Error!void` |

## Io / Kqueue

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(k: *Kqueue, gpa: Allocator, options: InitOptions) !void` |
| `deinit` | `pub fn deinit(k: *Kqueue) void` |
| `createFileDescriptor` | `pub fn createFileDescriptor() CreateFileDescriptorError!posix.fd_t` |
| `io` | `pub fn io(k: *Kqueue) Io` |
| `kevent` | `pub fn kevent( kq: i32, changelist: []const posix.Kevent, eventlist: []posix.Kevent, timeout: ?*const posix.timespec, ) KEventError!usize` |

## Io / net

| Function | Signature |
|----------|-----------|
| `parseLiteral` | `pub fn parseLiteral(text: []const u8) ParseLiteralError!IpAddress` |
| `parse` | `pub fn parse(text: []const u8, port: u16) !IpAddress` |
| `parseIp4` | `pub fn parseIp4(text: []const u8, port: u16) Ip4Address.ParseError!IpAddress` |
| `parseIp6` | `pub fn parseIp6(text: []const u8, port: u16) Ip6Address.ParseError!IpAddress` |
| `resolve` | `pub fn resolve(io: Io, text: []const u8, port: u16) !IpAddress` |
| `resolveIp6` | `pub fn resolveIp6(io: Io, text: []const u8, port: u16) Ip6Address.ResolveError!IpAddress` |
| `getPort` | `pub fn getPort(a: IpAddress) u16` |
| `setPort` | `pub fn setPort(a: *IpAddress, port: u16) void` |
| `fromIp6` | `pub fn fromIp6(ip6: Ip6Address) IpAddress` |
| `formatResolved` | `pub fn formatResolved(a: IpAddress, io: Io, w: *Io.Writer) Ip6Address.FormatError!void` |
| `format` | `pub fn format(a: IpAddress, w: *Io.Writer) Io.Writer.Error!void` |
| `eql` | `pub fn eql(a: *const IpAddress, b: *const IpAddress) bool` |
| `listen` | `pub fn listen(address: *const IpAddress, io: Io, options: ListenOptions) ListenError!Server` |
| `bind` | `pub fn bind(address: *const IpAddress, io: Io, options: BindOptions) BindError!Socket` |
| `connect` | `pub fn connect(address: *const IpAddress, io: Io, options: ConnectOptions) ConnectError!Stream` |
| `loopback` | `pub fn loopback(port: u16) Ip4Address` |
| `unspecified` | `pub fn unspecified(port: u16) Ip4Address` |
| `fromIp6` | `pub fn fromIp6(ip6: Ip6Address) ?Ip4Address` |
| `fromAny` | `pub fn fromAny(addr: IpAddress) ?Ip4Address` |
| `parse` | `pub fn parse(buffer: []const u8, port: u16) ParseError!Ip4Address` |
| `format` | `pub fn format(a: Ip4Address, w: *Io.Writer) Io.Writer.Error!void` |
| `eql` | `pub fn eql(a: Ip4Address, b: Ip4Address) bool` |
| `loopback` | `pub fn loopback(port: u16) Ip6Address` |
| `unspecified` | `pub fn unspecified(port: u16) Ip6Address` |
| `fromIp4` | `pub fn fromIp4(ip4: Ip4Address) Ip6Address` |
| `fromAny` | `pub fn fromAny(addr: IpAddress) Ip6Address` |
| `parse` | `pub fn parse(text_in: []const u8) Parsed` |
| `format` | `pub fn format(u: *const Unresolved, w: *Io.Writer) Io.Writer.Error!void` |
| `parse` | `pub fn parse(buffer: []const u8, port: u16) ParseError!Ip6Address` |
| `resolve` | `pub fn resolve(io: Io, buffer: []const u8, port: u16) ResolveError!Ip6Address` |
| `formatResolved` | `pub fn formatResolved(a: *const Ip6Address, io: Io, w: *Io.Writer) FormatError!void` |
| `format` | `pub fn format(a: *const Ip6Address, w: *Io.Writer) Io.Writer.Error!void` |
| `eql` | `pub fn eql(a: Ip6Address, b: Ip6Address) bool` |
| `isMultiCast` | `pub fn isMultiCast(a: Ip6Address) bool` |
| `isLinkLocal` | `pub fn isLinkLocal(a: Ip6Address) bool` |
| `isLoopBack` | `pub fn isLoopBack(a: Ip6Address) bool` |
| `isSiteLocal` | `pub fn isSiteLocal(a: Ip6Address) bool` |
| `policy` | `pub fn policy(a: Ip6Address) *const Policy` |
| `scope` | `pub fn scope(a: Ip6Address) u8` |
| `init` | `pub fn init(p: []const u8) InitError!UnixAddress` |
| `isAbstract` | `pub fn isAbstract(ua: *const UnixAddress) bool` |
| `listen` | `pub fn listen(ua: *const UnixAddress, io: Io, options: ListenOptions) ListenError!Server` |
| `connect` | `pub fn connect(ua: *const UnixAddress, io: Io) ConnectError!Stream` |
| `toSlice` | `pub fn toSlice(n: *const Name) []const u8` |
| `fromSlice` | `pub fn fromSlice(bytes: []const u8) error` |
| `fromSliceUnchecked` | `pub fn fromSliceUnchecked(bytes: []const u8) Name` |
| `resolve` | `pub fn resolve(n: *const Name, io: Io) ResolveError!Interface` |
| `name` | `pub fn name(i: Interface, io: Io) NameError!Name` |
| `isNone` | `pub fn isNone(i: Interface) bool` |
| `close` | `pub fn close(s: *const Socket, io: Io) void` |
| `closeMany` | `pub fn closeMany(io: Io, sockets: []const Socket) void` |
| `send` | `pub fn send(s: *const Socket, io: Io, dest: *const IpAddress, data: []const u8) SendError!void` |
| `sendTimeout` | `pub fn sendTimeout( s: *const Socket, io: Io, dest: *const IpAddress, data: []const u8, timeout: Io.Timeout, ) SendTimeoutError!void` |
| `sendMany` | `pub fn sendMany(s: *const Socket, io: Io, messages: []OutgoingMessage, flags: SendFlags) SendError!void` |
| `sendManyTimeout` | `pub fn sendManyTimeout( s: *const Socket, io: Io, messages: []OutgoingMessage, flags: SendFlags, timeout: Io.Timeout, ) struct` |
| `receive` | `pub fn receive(s: *const Socket, io: Io, buffer: []u8) ReceiveError!IncomingMessage` |
| `receiveTimeout` | `pub fn receiveTimeout( s: *const Socket, io: Io, buffer: []u8, timeout: Io.Timeout, ) ReceiveTimeoutError!IncomingMessage` |
| `receiveManyTimeout` | `pub fn receiveManyTimeout( s: *const Socket, io: Io, /// Function assumes each element has initialized `control` field. /// Initializing with `IncomingMessage.init` may be helpful. message_buffer: []IncomingMessage, data_buffer: []u8, flags: ReceiveFlags, timeout: Io.Timeout, ) struct` |
| `createPair` | `pub fn createPair(io: Io, options: CreatePairOptions) CreatePairError![2]Socket` |
| `read` | `pub fn read(s: *const Stream, io: Io, data: [][]u8) Reader.Error!usize` |
| `readWithControl` | `pub fn readWithControl(s: *const Stream, io: Io, data: [][]u8, control: []u8) Reader.Error!ReadResult` |
| `close` | `pub fn close(s: *const Stream, io: Io) void` |
| `shutdown` | `pub fn shutdown(s: *const Stream, io: Io, how: ShutdownHow) ShutdownError!void` |
| `init` | `pub fn init(stream: Stream, io: Io, buffer: []u8) Reader` |
| `initWithControl` | `pub fn initWithControl( stream: Stream, io: Io, buffer: []u8, control_buffer: []align(cmsg_align) u8, ) Reader` |
| `controlSlice` | `pub fn controlSlice(r: *const Reader) []align(cmsg_align) u8` |
| `controlIterator` | `pub fn controlIterator(r: *const Reader) cmsg.Iterator` |
| `clearControl` | `pub fn clearControl(r: *Reader) void` |
| `init` | `pub fn init(stream: Stream, io: Io, buffer: []u8) Writer` |
| `reader` | `pub fn reader(stream: Stream, io: Io, buffer: []u8) Reader` |
| `readerWithControl` | `pub fn readerWithControl( stream: Stream, io: Io, buffer: []u8, control_buffer: []align(cmsg_align) u8, ) Reader` |
| `writer` | `pub fn writer(stream: Stream, io: Io, buffer: []u8) Writer` |
| `space` | `pub fn space(data_len: usize) usize` |
| `len` | `pub fn len(data_len: @FieldType(cmsghdr, "len")) @TypeOf(data_len)` |
| `data` | `pub fn data(header: *align(cmsg_align) cmsghdr) []align(cmsg_align) u8` |
| `next` | `pub fn next(it: *Iterator) ?Message` |
| `deinit` | `pub fn deinit(s: *Server, io: Io) void` |
| `accept` | `pub fn accept(s: *Server, io: Io) AcceptError!Stream` |

## Io / net / HostName

| Function | Signature |
|----------|-----------|
| `fromUri` | `pub fn fromUri(uri: std.Uri, buffer: *[HostName.max_len]u8) FromUriError!HostName` |
| `validate` | `pub fn validate(bytes: []const u8) ValidateError!void` |
| `init` | `pub fn init(bytes: []const u8) ValidateError!HostName` |
| `sameParentDomain` | `pub fn sameParentDomain(parent_host: HostName, child_host: HostName) bool` |
| `eql` | `pub fn eql(a: HostName, b: HostName) bool` |
| `lookup` | `pub fn lookup( host_name: HostName, io: Io, resolved: *Io.Queue(LookupResult), options: LookupOptions, ) LookupError!void` |
| `expand` | `pub fn expand(noalias packet: []const u8, start_i: usize, noalias dest_buffer: []u8) ExpandError!struct` |
| `init` | `pub fn init(r: []const u8) Error!DnsResponse` |
| `next` | `pub fn next(dr: *DnsResponse) Error!?Answer` |
| `connect` | `pub fn connect( host_name: HostName, io: Io, port: u16, options: IpAddress.ConnectOptions, ) ConnectError!Stream` |
| `connectMany` | `pub fn connectMany( host_name: HostName, io: Io, port: u16, results: *Io.Queue(IpAddress.ConnectError!Stream), options: IpAddress.ConnectOptions, ) LookupError!void` |
| `init` | `pub fn init(io: Io) !ResolvConf` |
| `parse` | `pub fn parse(rc: *ResolvConf, io: Io, reader: *Io.Reader) !void` |
| `nameservers` | `pub fn nameservers(rc: *const ResolvConf) []const IpAddress` |

## Io / Reader

| Function | Signature |
|----------|-----------|
| `limited` | `pub fn limited(r: *Reader, limit: Limit, buffer: []u8) Limited` |
| `fixed` | `pub fn fixed(buffer: []const u8) Reader` |
| `stream` | `pub fn stream(r: *Reader, w: *Writer, limit: Limit) StreamError!usize` |
| `discard` | `pub fn discard(r: *Reader, limit: Limit) Error!usize` |
| `defaultDiscard` | `pub fn defaultDiscard(r: *Reader, limit: Limit) Error!usize` |
| `streamExact` | `pub fn streamExact(r: *Reader, w: *Writer, n: usize) StreamError!void` |
| `streamExact64` | `pub fn streamExact64(r: *Reader, w: *Writer, n: u64) StreamError!void` |
| `streamExactPreserve` | `pub fn streamExactPreserve(r: *Reader, w: *Writer, preserve_len: usize, n: usize) StreamError!void` |
| `streamRemaining` | `pub fn streamRemaining(r: *Reader, w: *Writer) StreamRemainingError!usize` |
| `discardRemaining` | `pub fn discardRemaining(r: *Reader) ShortError!usize` |
| `allocRemaining` | `pub fn allocRemaining(r: *Reader, gpa: Allocator, limit: Limit) LimitedAllocError![]u8` |
| `allocRemainingAlignedSentinel` | `pub fn allocRemainingAlignedSentinel( r: *Reader, gpa: Allocator, limit: Limit, comptime alignment: std.mem.Alignment, comptime sentinel: ?u8, ) LimitedAllocError!(if (sentinel) |s| [:s]align(alignment.toByteUnits()) u8 else []align(alignment.toByteUnits()) u8)` |
| `appendExact` | `pub fn appendExact( r: *Reader, gpa: Allocator, list: *ArrayList(u8), n: usize, ) AppendExactError!void` |
| `appendRemaining` | `pub fn appendRemaining( r: *Reader, gpa: Allocator, list: *ArrayList(u8), limit: Limit, ) LimitedAllocError!void` |
| `appendRemainingAligned` | `pub fn appendRemainingAligned( r: *Reader, gpa: Allocator, comptime alignment: std.mem.Alignment, list: *std.array_list.Aligned(u8, alignment), limit: Limit, ) LimitedAllocError!void` |
| `appendRemainingUnlimited` | `pub fn appendRemainingUnlimited(r: *Reader, gpa: Allocator, list: *ArrayList(u8)) UnlimitedAllocError!void` |
| `readVec` | `pub fn readVec(r: *Reader, data: [][]u8) Error!usize` |
| `defaultReadVec` | `pub fn defaultReadVec(r: *Reader, data: [][]u8) Error!usize` |
| `buffered` | `pub fn buffered(r: *Reader) []u8` |
| `bufferedLen` | `pub fn bufferedLen(r: *const Reader) usize` |
| `hashed` | `pub fn hashed(r: *Reader, hasher: anytype, buffer: []u8) Hashed(@TypeOf(hasher))` |
| `readVecAll` | `pub fn readVecAll(r: *Reader, data: [][]u8) Error!void` |
| `peek` | `pub fn peek(r: *Reader, n: usize) Error![]u8` |
| `peekGreedy` | `pub fn peekGreedy(r: *Reader, n: usize) Error![]u8` |
| `toss` | `pub fn toss(r: *Reader, n: usize) void` |
| `tossBuffered` | `pub fn tossBuffered(r: *Reader) void` |
| `take` | `pub fn take(r: *Reader, n: usize) Error![]u8` |
| `takeArray` | `pub fn takeArray(r: *Reader, comptime n: usize) Error!*[n]u8` |
| `peekArray` | `pub fn peekArray(r: *Reader, comptime n: usize) Error!*[n]u8` |
| `discardAll` | `pub fn discardAll(r: *Reader, n: usize) Error!void` |
| `discardAll64` | `pub fn discardAll64(r: *Reader, n: u64) Error!void` |
| `discardShort` | `pub fn discardShort(r: *Reader, n: usize) ShortError!usize` |
| `readSliceAll` | `pub fn readSliceAll(r: *Reader, buffer: []u8) Error!void` |
| `readSliceShort` | `pub fn readSliceShort(r: *Reader, buffer: []u8) ShortError!usize` |
| `readSliceEndian` | `pub inline fn readSliceEndian( r: *Reader, comptime Elem: type, buffer: []Elem, endian: std.builtin.Endian, ) Error!void` |
| `readSliceEndianAlloc` | `pub inline fn readSliceEndianAlloc( r: *Reader, allocator: Allocator, comptime Elem: type, len: usize, endian: std.builtin.Endian, ) ReadAllocError![]Elem` |
| `readAllocAll` | `pub fn readAllocAll(r: *Reader, allocator: Allocator, len: usize) ReadAllocError![]u8` |
| `readAllocShort` | `pub fn readAllocShort(r: *Reader, allocator: Allocator, len: usize) ReadAllocError![]u8` |
| `takeSentinel` | `pub fn takeSentinel(r: *Reader, comptime sentinel: u8) DelimiterError![:sentinel]u8` |
| `peekSentinel` | `pub fn peekSentinel(r: *Reader, comptime sentinel: u8) DelimiterError![:sentinel]u8` |
| `takeDelimiterInclusive` | `pub fn takeDelimiterInclusive(r: *Reader, delimiter: u8) DelimiterError![]u8` |
| `peekDelimiterInclusive` | `pub fn peekDelimiterInclusive(r: *Reader, delimiter: u8) DelimiterError![]u8` |
| `takeDelimiterExclusive` | `pub fn takeDelimiterExclusive(r: *Reader, delimiter: u8) DelimiterError![]u8` |
| `takeDelimiter` | `pub fn takeDelimiter(r: *Reader, delimiter: u8) error` |
| `peekDelimiterExclusive` | `pub fn peekDelimiterExclusive(r: *Reader, delimiter: u8) DelimiterError![]u8` |
| `streamDelimiter` | `pub fn streamDelimiter(r: *Reader, w: *Writer, delimiter: u8) StreamError!usize` |
| `streamDelimiterEnding` | `pub fn streamDelimiterEnding( r: *Reader, w: *Writer, delimiter: u8, ) StreamRemainingError!usize` |
| `streamDelimiterLimit` | `pub fn streamDelimiterLimit( r: *Reader, w: *Writer, delimiter: u8, limit: Limit, ) StreamDelimiterLimitError!usize` |
| `discardDelimiterInclusive` | `pub fn discardDelimiterInclusive(r: *Reader, delimiter: u8) Error!usize` |
| `discardDelimiterExclusive` | `pub fn discardDelimiterExclusive(r: *Reader, delimiter: u8) ShortError!usize` |
| `discardDelimiterLimit` | `pub fn discardDelimiterLimit(r: *Reader, delimiter: u8, limit: Limit) DiscardDelimiterLimitError!usize` |
| `fill` | `pub fn fill(r: *Reader, n: usize) Error!void` |
| `fillMore` | `pub fn fillMore(r: *Reader) Error!void` |
| `peekByte` | `pub fn peekByte(r: *Reader) Error!u8` |
| `takeByte` | `pub fn takeByte(r: *Reader) Error!u8` |
| `takeByteSigned` | `pub fn takeByteSigned(r: *Reader) Error!i8` |
| `takeInt` | `pub inline fn takeInt(r: *Reader, comptime T: type, endian: std.builtin.Endian) Error!T` |
| `peekInt` | `pub inline fn peekInt(r: *Reader, comptime T: type, endian: std.builtin.Endian) Error!T` |
| `takeVarInt` | `pub fn takeVarInt(r: *Reader, comptime Int: type, endian: std.builtin.Endian, n: usize) Error!Int` |
| `takeStructPointer` | `pub fn takeStructPointer(r: *Reader, comptime T: type) Error!*align(1) T` |
| `peekStructPointer` | `pub fn peekStructPointer(r: *Reader, comptime T: type) Error!*align(1) T` |
| `takeStruct` | `pub inline fn takeStruct(r: *Reader, comptime T: type, endian: std.builtin.Endian) Error!T` |
| `peekStruct` | `pub inline fn peekStruct(r: *Reader, comptime T: type, endian: std.builtin.Endian) Error!T` |
| `takeEnum` | `pub fn takeEnum(r: *Reader, comptime Enum: type, endian: std.builtin.Endian) TakeEnumError!Enum` |
| `takeEnumNonexhaustive` | `pub fn takeEnumNonexhaustive(r: *Reader, comptime Enum: type, endian: std.builtin.Endian) Error!Enum` |
| `takeLeb128` | `pub fn takeLeb128(r: *Reader, comptime T: type) TakeLeb128Error!T` |
| `rebase` | `pub fn rebase(r: *Reader, capacity: usize) Error!void` |
| `defaultRebase` | `pub fn defaultRebase(r: *Reader, capacity: usize) Error!void` |
| `Hashed` | `pub fn Hashed(comptime Hasher: type) type` |
| `init` | `pub fn init(in: *Reader, hasher: Hasher, buffer: []u8) @This()` |
| `writableVectorPosix` | `pub fn writableVectorPosix(r: *Reader, buffer: []std.posix.iovec, data: []const []u8) Error!struct` |
| `writableVectorWsa` | `pub fn writableVectorWsa( r: *Reader, buffer: []std.os.windows.AFD.WSABUF(.@"var"), data: []const []u8, ) Error!struct` |
| `writableVector` | `pub fn writableVector(r: *Reader, buffer: [][]u8, data: []const []u8) Error!struct` |

## Io / Reader / Limited

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(reader: *Reader, limit: Limit, buffer: []u8) Limited` |

## Io / RwLock

| Function | Signature |
|----------|-----------|
| `tryLock` | `pub fn tryLock(rl: *RwLock, io: Io) bool` |
| `lockUncancelable` | `pub fn lockUncancelable(rl: *RwLock, io: Io) void` |
| `lock` | `pub fn lock(rl: *RwLock, io: Io) Io.Cancelable!void` |
| `unlock` | `pub fn unlock(rl: *RwLock, io: Io) void` |
| `tryLockShared` | `pub fn tryLockShared(rl: *RwLock, io: Io) bool` |
| `lockSharedUncancelable` | `pub fn lockSharedUncancelable(rl: *RwLock, io: Io) void` |
| `lockShared` | `pub fn lockShared(rl: *RwLock, io: Io) Io.Cancelable!void` |
| `unlockShared` | `pub fn unlockShared(rl: *RwLock, io: Io) void` |

## Io / Semaphore

| Function | Signature |
|----------|-----------|
| `wait` | `pub fn wait(s: *Semaphore, io: Io) Io.Cancelable!void` |
| `waitTimeout` | `pub fn waitTimeout(s: *Semaphore, io: Io, timeout: Io.Timeout) WaitTimeoutError!void` |
| `waitUncancelable` | `pub fn waitUncancelable(s: *Semaphore, io: Io) void` |
| `post` | `pub fn post(s: *Semaphore, io: Io) void` |

## Io / Terminal

| Function | Signature |
|----------|-----------|
| `detect` | `pub fn detect(io: Io, file: File, NO_COLOR: bool, CLICOLOR_FORCE: bool) Io.Cancelable!Mode` |
| `update` | `pub fn update(s: Style, changes: UpdateOptions) Style` |
| `eql` | `pub fn eql(a: Style, b: Style) bool` |
| `updateStyle` | `pub fn updateStyle(term: *Terminal, changes: Style.UpdateOptions) Io.Writer.Error!void` |
| `setStyle` | `pub fn setStyle(term: *Terminal, new_style: Style) Io.Writer.Error!void` |
| `setColor` | `pub fn setColor(t: Terminal, color: Color) SetColorError!void` |

## Io / Threaded

| Function | Signature |
|----------|-----------|
| `isInitialized` | `pub fn isInitialized(c: *const Csprng) bool` |
| `init` | `pub fn init(args: process.Args) Argv0` |
| `init` | `pub fn init(args: process.Args) Argv0` |
| `scan` | `pub fn scan(environ: *Environ, allocator: Allocator) void` |
| `waitForApcOrAlert` | `pub fn waitForApcOrAlert() void` |
| `init` | `pub fn init( /// Must be threadsafe. Only used for the following functions: /// * `Io.VTable.async` /// * `Io.VTable.concurrent` /// * `Io.VTable.groupAsync` /// * `Io.VTable.groupConcurrent` /// If these functions are avoided, then `Allocator.failing` may be passed /// here. gpa: Allocator, options: InitOptions, ) Threaded` |
| `setAsyncLimit` | `pub fn setAsyncLimit(t: *Threaded, new_limit: Io.Limit) void` |
| `deinit` | `pub fn deinit(t: *Threaded) void` |
| `io` | `pub fn io(t: *Threaded) Io` |
| `dirOpenFileWtf16` | `pub fn dirOpenFileWtf16( dir_handle: ?windows.HANDLE, sub_path_w: []const u16, flags: Dir.OpenFileOptions, ) File.OpenError!File` |
| `dirOpenDirWindows` | `pub fn dirOpenDirWindows( dir: Dir, sub_path_w: []const u16, options: Dir.OpenOptions, ) Dir.OpenError!Dir` |
| `GetFinalPathNameByHandle` | `pub fn GetFinalPathNameByHandle( hFile: windows.HANDLE, fmt: GetFinalPathNameByHandleFormat, out_buffer: []u16, ) GetFinalPathNameByHandleError![]u16` |
| `QueryObjectName` | `pub fn QueryObjectName(handle: windows.HANDLE, out_buffer: []u16) QueryObjectNameError![]u16` |
| `wToPrefixedFileW` | `pub fn wToPrefixedFileW(dir: ?windows.HANDLE, path: [:0]const u16, options: Wtf16ToPrefixedFileWOptions) Wtf16ToPrefixedFileWError!WindowsPathSpace` |
| `sliceToPrefixedFileW` | `pub fn sliceToPrefixedFileW(dir: ?windows.HANDLE, path: []const u8, options: Wtf16ToPrefixedFileWOptions) Wtf8ToPrefixedFileWError!WindowsPathSpace` |
| `span` | `pub fn span(wps: *const WindowsPathSpace) [:0]const u16` |
| `string` | `pub fn string(wps: *const WindowsPathSpace) windows.UNICODE_STRING` |
| `posixAddressFamily` | `pub fn posixAddressFamily(a: *const IpAddress) sa_family_t` |
| `addressFromPosix` | `pub fn addressFromPosix(posix_address: *const PosixAddress) IpAddress` |
| `addressToPosix` | `pub fn addressToPosix(a: *const IpAddress, storage: *PosixAddress) socklen_t` |
| `errnoBug` | `pub fn errnoBug(err: posix.E) Io.UnexpectedError` |
| `posixSocketModeProtocol` | `pub fn posixSocketModeProtocol(family: sa_family_t, mode: net.Socket.Mode, protocol: ?net.Protocol) !struct` |
| `recoverableOsBugDetected` | `pub fn recoverableOsBugDetected() void` |
| `clockToPosix` | `pub fn clockToPosix(clock: Io.Clock) ?posix.clockid_t` |
| `statFromLinux` | `pub fn statFromLinux(stx: *const std.os.linux.Statx) Io.UnexpectedError!File.Stat` |
| `statxKind` | `pub fn statxKind(stx_mode: u16) File.Kind` |
| `statFromPosix` | `pub fn statFromPosix(st: *const posix.Stat) File.Stat` |
| `timestampFromPosix` | `pub fn timestampFromPosix(timespec: *const posix.timespec) Io.Timestamp` |
| `nanosecondsFromPosix` | `pub fn nanosecondsFromPosix(timespec: *const posix.timespec) i96` |
| `setTimestampToPosix` | `pub fn setTimestampToPosix(set_ts: File.SetTimestamp) posix.timespec` |
| `pathToPosix` | `pub fn pathToPosix(file_path: []const u8, buffer: *[posix.PATH_MAX]u8) Dir.PathNameError![:0]u8` |
| `statusToTerm` | `pub fn statusToTerm(status: u32) process.Child.Term` |
| `posixExecveat` | `pub fn posixExecveat( dir: posix.fd_t, path: ?[*:0]const u8, argv: [*:null]const ?[*:0]const u8, env_block: process.Environ.PosixBlock, ) process.ReplaceError` |
| `windowsCreatePipe` | `pub fn windowsCreatePipe(t: *Threaded, options: CreatePipeOptions) ![2]windows.HANDLE` |
| `environString` | `pub fn environString(t: *Threaded, comptime name: []const u8) ?[:0]const u8` |
| `fallbackSeed` | `pub fn fallbackSeed(aslr_addr: ?*anyopaque, seed: *[Csprng.seed_len]u8) void` |
| `pipe2` | `pub fn pipe2(flags: posix.O) PipeError![2]posix.fd_t` |
| `dup2` | `pub fn dup2(old_fd: posix.fd_t, new_fd: posix.fd_t) DupError!void` |
| `fchdir` | `pub fn fchdir(fd: posix.fd_t) FchdirError!void` |
| `chdir` | `pub fn chdir(dir_path: []const u8) ChdirError!void` |
| `mutexLock` | `pub fn mutexLock(m: *Io.Mutex) Io.Cancelable!void` |
| `mutexLockUncancelable` | `pub fn mutexLockUncancelable(m: *Io.Mutex) void` |
| `mutexUnlock` | `pub fn mutexUnlock(m: *Io.Mutex) void` |
| `closeFd` | `pub fn closeFd(fd: posix.fd_t) void` |

## Io / Uring

| Function | Signature |
|----------|-----------|
| `allocator` | `pub fn allocator(ev: *Evented) std.mem.Allocator` |
| `io` | `pub fn io(ev: *Evented) Io` |
| `init` | `pub fn init(ev: *Evented, backing_allocator: Allocator, options: InitOptions) !void` |
| `deinit` | `pub fn deinit(ev: *Evented) void` |
| `pipe2` | `pub fn pipe2(flags: linux.O) PipeError![2]fd_t` |
| `dup2` | `pub fn dup2(sync: *CancelRegion.Sync, old_fd: fd_t, new_fd: fd_t) DupError!void` |

## Io / Writer

| Function | Signature |
|----------|-----------|
| `fixed` | `pub fn fixed(buffer: []u8) Writer` |
| `hashed` | `pub fn hashed(w: *Writer, hasher: anytype, buffer: []u8) Hashed(@TypeOf(hasher))` |
| `buffered` | `pub fn buffered(w: *const Writer) []u8` |
| `countSplat` | `pub fn countSplat(data: []const []const u8, splat: usize) usize` |
| `countSendFileLowerBound` | `pub fn countSendFileLowerBound(n: usize, file_reader: *File.Reader, limit: Limit) ?usize` |
| `writeVec` | `pub fn writeVec(w: *Writer, data: []const []const u8) Error!usize` |
| `writeSplat` | `pub fn writeSplat(w: *Writer, data: []const []const u8, splat: usize) Error!usize` |
| `writeSplatHeader` | `pub fn writeSplatHeader( w: *Writer, header: []const u8, data: []const []const u8, splat: usize, ) Error!usize` |
| `writeSplatHeaderLimit` | `pub fn writeSplatHeaderLimit( w: *Writer, header: []const u8, data: []const []const u8, splat: usize, limit: Limit, ) Error!usize` |
| `flush` | `pub fn flush(w: *Writer) Error!void` |
| `defaultFlush` | `pub fn defaultFlush(w: *Writer) Error!void` |
| `noopFlush` | `pub fn noopFlush(w: *Writer) Error!void` |
| `rebase` | `pub fn rebase(w: *Writer, preserve: usize, unused_capacity_len: usize) Error!void` |
| `defaultRebase` | `pub fn defaultRebase(w: *Writer, preserve: usize, minimum_len: usize) Error!void` |
| `unusedCapacitySlice` | `pub fn unusedCapacitySlice(w: *const Writer) []u8` |
| `unusedCapacityLen` | `pub fn unusedCapacityLen(w: *const Writer) usize` |
| `writableArray` | `pub fn writableArray(w: *Writer, comptime len: usize) Error!*[len]u8` |
| `writableSlice` | `pub fn writableSlice(w: *Writer, len: usize) Error![]u8` |
| `writableSliceGreedy` | `pub fn writableSliceGreedy(w: *Writer, minimum_len: usize) Error![]u8` |
| `writableSliceGreedyPreserve` | `pub fn writableSliceGreedyPreserve(w: *Writer, preserve: usize, minimum_len: usize) Error![]u8` |
| `writableSlicePreserve` | `pub fn writableSlicePreserve(w: *Writer, preserve: usize, len: usize) Error![]u8` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity(w: *Writer, n: usize) Error!void` |
| `undo` | `pub fn undo(w: *Writer, n: usize) void` |
| `advance` | `pub fn advance(w: *Writer, n: usize) void` |
| `writeVecAll` | `pub fn writeVecAll(w: *Writer, data: [][]const u8) Error!void` |
| `writeSplatAll` | `pub fn writeSplatAll(w: *Writer, data: [][]const u8, splat: usize) Error!void` |
| `write` | `pub fn write(w: *Writer, bytes: []const u8) Error!usize` |
| `writeAll` | `pub fn writeAll(w: *Writer, bytes: []const u8) Error!void` |
| `print` | `pub fn print(w: *Writer, comptime fmt: []const u8, args: anytype) Error!void` |
| `writeByte` | `pub fn writeByte(w: *Writer, byte: u8) Error!void` |
| `writeBytePreserve` | `pub fn writeBytePreserve(w: *Writer, preserve: usize, byte: u8) Error!void` |
| `splatByteAll` | `pub fn splatByteAll(w: *Writer, byte: u8, n: usize) Error!void` |
| `splatBytePreserve` | `pub fn splatBytePreserve(w: *Writer, preserve: usize, byte: u8, n: usize) Error!void` |
| `splatByte` | `pub fn splatByte(w: *Writer, byte: u8, n: usize) Error!usize` |
| `splatBytesAll` | `pub fn splatBytesAll(w: *Writer, bytes: []const u8, splat: usize) Error!void` |
| `splatBytes` | `pub fn splatBytes(w: *Writer, bytes: []const u8, n: usize) Error!usize` |
| `writeInt` | `pub inline fn writeInt(w: *Writer, comptime T: type, value: T, endian: std.lang.Endian) Error!void` |
| `writeStruct` | `pub inline fn writeStruct(w: *Writer, value: anytype, endian: std.lang.Endian) Error!void` |
| `writeSliceEndian` | `pub inline fn writeSliceEndian( w: *Writer, Elem: type, slice: []const Elem, endian: std.lang.Endian, ) Error!void` |
| `writeSliceSwap` | `pub fn writeSliceSwap(w: *Writer, Elem: type, slice: []const Elem) Error!void` |
| `sendFile` | `pub fn sendFile(w: *Writer, file_reader: *File.Reader, limit: Limit) FileError!usize` |
| `sendFileHeader` | `pub fn sendFileHeader( w: *Writer, header: []const u8, file_reader: *File.Reader, limit: Limit, ) FileError!usize` |
| `sendFileReading` | `pub fn sendFileReading(w: *Writer, file_reader: *File.Reader, limit: Limit) FileReadingError!usize` |
| `sendFileAll` | `pub fn sendFileAll(w: *Writer, file_reader: *File.Reader, limit: Limit) FileAllError!usize` |
| `sendFileReadingAll` | `pub fn sendFileReadingAll(w: *Writer, file_reader: *File.Reader, limit: Limit) FileAllError!usize` |
| `alignBuffer` | `pub fn alignBuffer( w: *Writer, buffer: []const u8, width: usize, alignment: std.fmt.Alignment, fill: u8, ) Error!void` |
| `alignBufferOptions` | `pub fn alignBufferOptions(w: *Writer, buffer: []const u8, options: std.fmt.Options) Error!void` |
| `printAddress` | `pub fn printAddress(w: *Writer, value: anytype) Error!void` |
| `printValue` | `pub fn printValue( w: *Writer, comptime fmt: []const u8, options: std.fmt.Options, value: anytype, max_depth: usize, ) Error!void` |
| `printStringEscaped` | `pub fn printStringEscaped(w: *Writer, bytes: []const u8) Error!void` |
| `printVector` | `pub fn printVector( w: *Writer, comptime fmt: []const u8, options: std.fmt.Options, value: anytype, max_depth: usize, ) Error!void` |
| `printArray` | `pub fn printArray( w: *Writer, comptime fmt: []const u8, options: std.fmt.Options, ptr_to_array: anytype, max_depth: usize, ) Error!void` |
| `printInt` | `pub inline fn printInt( w: *Writer, value: anytype, base: u8, case: std.fmt.Case, options: std.fmt.Options, ) Error!void` |
| `printIntAny` | `pub fn printIntAny( w: *Writer, value: anytype, base: u8, case: std.fmt.Case, options: std.fmt.Options, ) Error!void` |
| `printAsciiChar` | `pub fn printAsciiChar(w: *Writer, c: u8, options: std.fmt.Options) Error!void` |
| `printAscii` | `pub fn printAscii(w: *Writer, bytes: []const u8, options: std.fmt.Options) Error!void` |
| `printUnicodeCodepoint` | `pub fn printUnicodeCodepoint(w: *Writer, c: u21) Error!void` |
| `printFloat` | `pub fn printFloat(w: *Writer, value: anytype, options: std.fmt.Number) Error!void` |
| `printByteSize` | `pub fn printByteSize( w: *Writer, value: u64, comptime units: ByteSizeUnits, options: std.fmt.Options, ) Error!void` |
| `invalidFmtError` | `pub fn invalidFmtError(comptime fmt: []const u8, value: anytype) noreturn` |
| `printHex` | `pub fn printHex(w: *Writer, bytes: []const u8, case: std.fmt.Case) Error!void` |
| `printBase64` | `pub fn printBase64(w: *Writer, bytes: []const u8) Error!void` |
| `writeUleb128` | `pub fn writeUleb128(w: *Writer, value: anytype) Error!void` |
| `writeSleb128` | `pub fn writeSleb128(w: *Writer, value: anytype) Error!void` |
| `writeLeb128` | `pub fn writeLeb128(w: *Writer, value: anytype) Error!void` |
| `format` | `pub fn format(self: SelfType, w: *Writer) Error!void` |
| `failingDrain` | `pub fn failingDrain(w: *Writer, data: []const []const u8, splat: usize) Error!usize` |
| `failingSendFile` | `pub fn failingSendFile(w: *Writer, file_reader: *File.Reader, limit: Limit) FileError!usize` |
| `failingRebase` | `pub fn failingRebase(w: *Writer, preserve: usize, capacity: usize) Error!void` |
| `init` | `pub fn init(buffer: []u8) Discarding` |
| `fullCount` | `pub fn fullCount(d: *const Discarding) u64` |
| `drain` | `pub fn drain(w: *Writer, data: []const []const u8, splat: usize) Error!usize` |
| `sendFile` | `pub fn sendFile(w: *Writer, file_reader: *File.Reader, limit: Limit) FileError!usize` |
| `consume` | `pub fn consume(w: *Writer, n: usize) usize` |
| `consumeAll` | `pub fn consumeAll(w: *Writer) usize` |
| `unimplementedSendFile` | `pub fn unimplementedSendFile(w: *Writer, file_reader: *File.Reader, limit: Limit) FileError!usize` |
| `fixedDrain` | `pub fn fixedDrain(w: *Writer, data: []const []const u8, splat: usize) Error!usize` |
| `unreachableDrain` | `pub fn unreachableDrain(w: *Writer, data: []const []const u8, splat: usize) Error!usize` |
| `unreachableRebase` | `pub fn unreachableRebase(w: *Writer, preserve: usize, capacity: usize) Error!void` |
| `fromArrayList` | `pub fn fromArrayList(array_list: *ArrayList(u8)) Writer` |
| `toArrayList` | `pub fn toArrayList(w: *Writer) ArrayList(u8)` |
| `Hashed` | `pub fn Hashed(comptime Hasher: type) type` |
| `init` | `pub fn init(out: *Writer, buffer: []u8) @This()` |
| `initHasher` | `pub fn initHasher(out: *Writer, hasher: Hasher, buffer: []u8) @This()` |
| `Hashing` | `pub fn Hashing(comptime Hasher: type) type` |
| `init` | `pub fn init(buffer: []u8) @This()` |
| `initHasher` | `pub fn initHasher(hasher: Hasher, buffer: []u8) @This()` |
| `init` | `pub fn init(allocator: Allocator) Allocating` |
| `initAligned` | `pub fn initAligned(allocator: Allocator, alignment: std.mem.Alignment) Allocating` |
| `initCapacity` | `pub fn initCapacity(allocator: Allocator, capacity: usize) error` |
| `initOwnedSlice` | `pub fn initOwnedSlice(allocator: Allocator, slice: []u8) Allocating` |
| `initOwnedSliceAligned` | `pub fn initOwnedSliceAligned( allocator: Allocator, comptime alignment: std.mem.Alignment, slice: []align(alignment.toByteUnits()) u8, ) Allocating` |
| `fromArrayList` | `pub fn fromArrayList(allocator: Allocator, array_list: *ArrayList(u8)) Allocating` |
| `fromArrayListAligned` | `pub fn fromArrayListAligned( allocator: Allocator, comptime alignment: std.mem.Alignment, array_list: *std.array_list.Aligned(u8, alignment), ) Allocating` |
| `deinit` | `pub fn deinit(a: *Allocating) void` |
| `toArrayList` | `pub fn toArrayList(a: *Allocating) ArrayList(u8)` |
| `toArrayListAligned` | `pub fn toArrayListAligned( a: *Allocating, comptime alignment: std.mem.Alignment, ) std.array_list.Aligned(u8, alignment)` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity(a: *Allocating, additional_count: usize) Allocator.Error!void` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(a: *Allocating, new_capacity: usize) Allocator.Error!void` |
| `ensureTotalCapacityPrecise` | `pub fn ensureTotalCapacityPrecise(a: *Allocating, new_capacity: usize) Allocator.Error!void` |
| `toOwnedSlice` | `pub fn toOwnedSlice(a: *Allocating) Allocator.Error![]u8` |
| `toOwnedSliceSentinel` | `pub fn toOwnedSliceSentinel(a: *Allocating, comptime sentinel: u8) Allocator.Error![:sentinel]u8` |
| `written` | `pub fn written(a: *Allocating) []u8` |
| `shrinkRetainingCapacity` | `pub fn shrinkRetainingCapacity(a: *Allocating, new_len: usize) void` |
| `clearRetainingCapacity` | `pub fn clearRetainingCapacity(a: *Allocating) void` |

## json

| Function | Signature |
|----------|-----------|
| `fmt` | `pub fn fmt(value: anytype, options: Stringify.Options) Formatter(@TypeOf(value))` |
| `Formatter` | `pub fn Formatter(comptime T: type) type` |
| `format` | `pub fn format(self: @This(), writer: *std.Io.Writer) std.Io.Writer.Error!void` |

## json / dynamic

| Function | Signature |
|----------|-----------|
| `parseFromNumberSlice` | `pub fn parseFromNumberSlice(s: []const u8) Value` |
| `dump` | `pub fn dump(v: Value) void` |
| `jsonStringify` | `pub fn jsonStringify(value: @This(), jws: anytype) !void` |
| `jsonParse` | `pub fn jsonParse(allocator: Allocator, source: anytype, options: ParseOptions) ParseError(@TypeOf(source.*))!@This()` |
| `jsonParseFromValue` | `pub fn jsonParseFromValue(allocator: Allocator, source: Value, options: ParseOptions) !@This()` |

## json / hashmap

| Function | Signature |
|----------|-----------|
| `ArrayHashMap` | `pub fn ArrayHashMap(comptime T: type) type` |
| `deinit` | `pub fn deinit(self: *@This(), allocator: Allocator) void` |
| `jsonParse` | `pub fn jsonParse(allocator: Allocator, source: anytype, options: ParseOptions) !@This()` |
| `jsonParseFromValue` | `pub fn jsonParseFromValue(allocator: Allocator, source: Value, options: ParseOptions) !@This()` |
| `jsonStringify` | `pub fn jsonStringify(self: @This(), jws: anytype) !void` |

## json / Scanner

| Function | Signature |
|----------|-----------|
| `initStreaming` | `pub fn initStreaming(allocator: Allocator) @This()` |
| `initCompleteInput` | `pub fn initCompleteInput(allocator: Allocator, complete_input: []const u8) @This()` |
| `deinit` | `pub fn deinit(self: *@This()) void` |
| `enableDiagnostics` | `pub fn enableDiagnostics(self: *@This(), diagnostics: *Diagnostics) void` |
| `saveDiagnostics` | `pub fn saveDiagnostics(self: *const @This()) void` |
| `feedInput` | `pub fn feedInput(self: *@This(), input: []const u8) void` |
| `endInput` | `pub fn endInput(self: *@This()) void` |
| `nextAlloc` | `pub fn nextAlloc(self: *@This(), allocator: Allocator, when: AllocWhen) AllocError!Token` |
| `nextAllocMax` | `pub fn nextAllocMax(self: *@This(), allocator: Allocator, when: AllocWhen, max_value_len: usize) AllocError!Token` |
| `allocNextIntoArrayList` | `pub fn allocNextIntoArrayList(self: *@This(), allocator: Allocator, value_list: *std.ArrayList(u8), when: AllocWhen) AllocIntoArrayListError!?[]const u8` |
| `allocNextIntoArrayListMax` | `pub fn allocNextIntoArrayListMax(self: *@This(), allocator: Allocator, value_list: *std.ArrayList(u8), when: AllocWhen, max_value_len: usize) AllocIntoArrayListError!?[]const u8` |
| `skipValue` | `pub fn skipValue(self: *@This()) SkipError!void` |
| `skipUntilStackHeight` | `pub fn skipUntilStackHeight(self: *@This(), terminal_stack_height: usize) NextError!void` |
| `stackHeight` | `pub fn stackHeight(self: *const @This()) usize` |
| `ensureTotalStackCapacity` | `pub fn ensureTotalStackCapacity(self: *@This(), height: usize) Allocator.Error!void` |
| `next` | `pub fn next(self: *@This()) NextError!Token` |
| `peekNextTokenType` | `pub fn peekNextTokenType(self: *@This()) PeekError!TokenType` |
| `validate` | `pub fn validate(allocator: Allocator, s: []const u8) Allocator.Error!bool` |
| `getLine` | `pub fn getLine(self: *const @This()) u64` |
| `getColumn` | `pub fn getColumn(self: *const @This()) u64` |
| `getByteOffset` | `pub fn getByteOffset(self: *const @This()) u64` |
| `setMessage` | `pub fn setMessage(self: *@This(), message: []const u8) void` |
| `setMessageFmt` | `pub fn setMessageFmt(self: *@This(), comptime fmt: []const u8, args: anytype) void` |
| `recordContext` | `pub fn recordContext(self: *@This(), context: []const u8) void` |
| `dump` | `pub fn dump(self: *const @This(), writer: *std.Io.Writer, err: anyerror, displayed_file_name: ?[]const u8) !void` |
| `writeContext` | `pub fn writeContext(self: *const @This(), writer: *std.Io.Writer) !void` |
| `init` | `pub fn init(allocator: Allocator, io_reader: *std.Io.Reader) @This()` |
| `deinit` | `pub fn deinit(self: *@This()) void` |
| `enableDiagnostics` | `pub fn enableDiagnostics(self: *@This(), diagnostics: *Diagnostics) void` |
| `nextAlloc` | `pub fn nextAlloc(self: *@This(), allocator: Allocator, when: AllocWhen) Reader.AllocError!Token` |
| `nextAllocMax` | `pub fn nextAllocMax(self: *@This(), allocator: Allocator, when: AllocWhen, max_value_len: usize) Reader.AllocError!Token` |
| `allocNextIntoArrayList` | `pub fn allocNextIntoArrayList(self: *@This(), allocator: Allocator, value_list: *std.ArrayList(u8), when: AllocWhen) Reader.AllocIntoArrayListError!?[]const u8` |
| `allocNextIntoArrayListMax` | `pub fn allocNextIntoArrayListMax( self: *@This(), allocator: Allocator, value_list: *std.ArrayList(u8), when: AllocWhen, max_value_len: usize, ) Reader.AllocIntoArrayListError!?[]const u8` |
| `skipValue` | `pub fn skipValue(self: *@This()) Reader.SkipError!void` |
| `skipUntilStackHeight` | `pub fn skipUntilStackHeight(self: *@This(), terminal_stack_height: usize) Reader.NextError!void` |
| `stackHeight` | `pub fn stackHeight(self: *const @This()) usize` |
| `ensureTotalStackCapacity` | `pub fn ensureTotalStackCapacity(self: *@This(), height: usize) Allocator.Error!void` |
| `next` | `pub fn next(self: *@This()) Reader.NextError!Token` |
| `peekNextTokenType` | `pub fn peekNextTokenType(self: *@This()) Reader.PeekError!TokenType` |
| `saveDiagnostics` | `pub fn saveDiagnostics(self: *const @This()) void` |
| `isNumberFormattedLikeAnInteger` | `pub fn isNumberFormattedLikeAnInteger(value: []const u8) bool` |

## json / static

| Function | Signature |
|----------|-----------|
| `Parsed` | `pub fn Parsed(comptime T: type) type` |
| `deinit` | `pub fn deinit(self: @This()) void` |
| `parseFromSlice` | `pub fn parseFromSlice( comptime T: type, gpa: Allocator, s: []const u8, options: ParseOptions, ) ParseError(Scanner)!Parsed(T)` |
| `parseFromSliceLeaky` | `pub fn parseFromSliceLeaky( comptime T: type, arena: Allocator, s: []const u8, options: ParseOptions, ) ParseError(Scanner)!T` |
| `parseFromTokenSource` | `pub fn parseFromTokenSource( comptime T: type, gpa: Allocator, scanner_or_reader: anytype, options: ParseOptions, ) ParseError(@TypeOf(scanner_or_reader.*))!Parsed(T)` |
| `parseFromTokenSourceLeaky` | `pub fn parseFromTokenSourceLeaky( comptime T: type, arena: Allocator, scanner_or_reader: anytype, options: ParseOptions, ) ParseError(@TypeOf(scanner_or_reader.*))!T` |
| `parseFromValue` | `pub fn parseFromValue( comptime T: type, gpa: Allocator, source: Value, options: ParseOptions, ) ParseFromValueError!Parsed(T)` |
| `parseFromValueLeaky` | `pub fn parseFromValueLeaky( comptime T: type, arena: Allocator, source: Value, options: ParseOptions, ) ParseFromValueError!T` |
| `ParseError` | `pub fn ParseError(comptime Source: type) type` |
| `innerParse` | `pub fn innerParse( comptime T: type, arena: Allocator, source: anytype, options: ParseOptions, ) ParseError(@TypeOf(source.*))!T` |
| `typeError` | `pub fn typeError( diagnostics: ?*Diagnostics, token: anytype, comptime expected: []const u8, ) error` |
| `innerParseFromValue` | `pub fn innerParseFromValue( comptime T: type, arena: Allocator, source: Value, options: ParseOptions, ) ParseFromValueError!T` |

## json / Stringify

| Function | Signature |
|----------|-----------|
| `beginArray` | `pub fn beginArray(self: *Stringify) Error!void` |
| `beginObject` | `pub fn beginObject(self: *Stringify) Error!void` |
| `endArray` | `pub fn endArray(self: *Stringify) Error!void` |
| `endObject` | `pub fn endObject(self: *Stringify) Error!void` |
| `print` | `pub fn print(self: *Stringify, comptime fmt: []const u8, args: anytype) Error!void` |
| `beginWriteRaw` | `pub fn beginWriteRaw(self: *Stringify) !void` |
| `endWriteRaw` | `pub fn endWriteRaw(self: *Stringify) void` |
| `objectField` | `pub fn objectField(self: *Stringify, key: []const u8) Error!void` |
| `objectFieldRaw` | `pub fn objectFieldRaw(self: *Stringify, quoted_key: []const u8) Error!void` |
| `beginObjectFieldRaw` | `pub fn beginObjectFieldRaw(self: *Stringify) !void` |
| `endObjectFieldRaw` | `pub fn endObjectFieldRaw(self: *Stringify) void` |
| `jsonStringify` | `pub fn jsonStringify(self: *@This(), jw: anytype) !void`, it is called to do the serialization instead of the default behavior. The given `jw` is a pointer to this `Stringify`. See `std.json.Value` for an example. /// * See `Options.emit_null_optional_fields`. /// * Zig `union(enum)` -> JSON object with one field named for the active tag and a value representing the payload. /// * If the payload is `void`, then the emitted value is `` |
| `jsonStringify` | `pub fn jsonStringify(self: *@This(), jw: anytype) !void`, it is called to do the serialization instead of the default behavior. The given `jw` is a pointer to this `Stringify`. /// * Zig `enum` -> JSON string naming the active tag. /// * If the enum declares a method `pub fn jsonStringify(self: *@This(), jw: anytype) !void`, it is called to do the serialization instead of the default behavior. The given `jw` is a pointer to this `Stringify`. /// * If the enum is non-exhaustive, unnamed values are rendered as integers. /// * Zig untyped enum literal -> JSON string naming the active tag. /// * Zig error -> JSON string naming the error. /// * Zig `*T` -> the rendering of `T`. Note there is no guard against circular-reference infinite recursion. /// /// See also alternative functions `print` and `beginWriteRaw`. /// For writing object field names, use `objectField` instead. pub fn write(self: *Stringify, v: anytype) Error!void` |
| `jsonStringify` | `pub fn jsonStringify(self: *@This(), jw: anytype) !void`, it is called to do the serialization instead of the default behavior. The given `jw` is a pointer to this `Stringify`. /// * If the enum is non-exhaustive, unnamed values are rendered as integers. /// * Zig untyped enum literal -> JSON string naming the active tag. /// * Zig error -> JSON string naming the error. /// * Zig `*T` -> the rendering of `T`. Note there is no guard against circular-reference infinite recursion. /// /// See also alternative functions `print` and `beginWriteRaw`. /// For writing object field names, use `objectField` instead. pub fn write(self: *Stringify, v: anytype) Error!void` |
| `write` | `pub fn write(self: *Stringify, v: anytype) Error!void` |
| `value` | `pub fn value(v: anytype, options: Options, writer: *Writer) Error!void` |
| `valueAlloc` | `pub fn valueAlloc(gpa: Allocator, v: anytype, options: Options) error` |
| `encodeJsonString` | `pub fn encodeJsonString(string: []const u8, options: Options, writer: *Writer) Error!void` |
| `encodeJsonStringChars` | `pub fn encodeJsonStringChars(chars: []const u8, options: Options, writer: *Writer) Error!void` |
| `jsonStringify` | `pub fn jsonStringify(v: @This(), jws: anytype) !void` |

## lang

| Function | Signature |
|----------|-----------|
| `fromString` | `pub fn fromString(s: []const u8) ?@This()` |
| `runtimeSafety` | `pub fn runtimeSafety(o: @This()) bool` |
| `archs` | `pub fn archs(cc: CallingConvention) []const std.Target.Cpu.Arch` |
| `eql` | `pub fn eql(a: CallingConvention, b: CallingConvention) bool` |
| `withStackAlign` | `pub fn withStackAlign(cc: CallingConvention, incoming_stack_alignment: u64) CallingConvention` |
| `sentinel` | `pub inline fn sentinel(comptime ptr: Pointer) ?ptr.child` |
| `alignment` | `pub inline fn alignment(comptime ptr: Pointer) std.mem.Alignment` |
| `sentinel` | `pub inline fn sentinel(comptime arr: Array) ?arr.child` |
| `defaultValue` | `pub inline fn defaultValue(comptime attrs: FieldAttributes, comptime FieldType: type) ?FieldType` |

## leb128

| Function | Signature |
|----------|-----------|
| `neededBytes` | `pub fn neededBytes(comptime signedness: std.lang.Signedness, value: anytype) usize` |
| `writeFixed` | `pub fn writeFixed( comptime len: usize, ptr: *[len]u8, comptime signedness: std.lang.Signedness, int: @Int(signedness, 7 * len), ) void` |
| `writeExtended` | `pub fn writeExtended(slice: []u8, comptime signedness: std.lang.Signedness, value: anytype) void` |
| `writeUnsignedFixed` | `pub fn writeUnsignedFixed(comptime len: usize, ptr: *[len]u8, value: @Int(.unsigned, 7 * len)) void` |
| `writeUnsignedExtended` | `pub fn writeUnsignedExtended(slice: []u8, value: anytype) void` |
| `writeSignedFixed` | `pub fn writeSignedFixed(comptime len: usize, ptr: *[len]u8, value: @Int(.signed, 7 * len)) void` |

## log

| Function | Signature |
|----------|-----------|
| `asText` | `pub fn asText(comptime self: Level) []const u8` |
| `logEnabled` | `pub fn logEnabled(comptime level: Level, comptime scope: @EnumLiteral()) bool` |
| `defaultTerminalMode` | `pub fn defaultTerminalMode() std.Io.Terminal.Mode` |
| `defaultLog` | `pub fn defaultLog( comptime level: Level, comptime scope: @EnumLiteral(), comptime format: []const u8, args: anytype, ) void` |
| `defaultLogFileTerminal` | `pub fn defaultLogFileTerminal( comptime level: Level, comptime scope: @EnumLiteral(), comptime format: []const u8, args: anytype, t: std.Io.Terminal, ) std.Io.Writer.Error!void` |
| `scoped` | `pub fn scoped(comptime scope: @EnumLiteral()) type` |
| `err` | `pub fn err( comptime format: []const u8, args: anytype, ) void` |
| `warn` | `pub fn warn( comptime format: []const u8, args: anytype, ) void` |
| `info` | `pub fn info( comptime format: []const u8, args: anytype, ) void` |
| `debug` | `pub fn debug( comptime format: []const u8, args: anytype, ) void` |

## macho

| Function | Signature |
|----------|-----------|
| `segName` | `pub fn segName(seg: *const segment_command_64) []const u8` |
| `isWriteable` | `pub fn isWriteable(seg: segment_command_64) bool` |
| `sectName` | `pub fn sectName(sect: *const section_64) []const u8` |
| `segName` | `pub fn segName(sect: *const section_64) []const u8` |
| `attrs` | `pub fn attrs(sect: section_64) u32` |
| `isCode` | `pub fn isCode(sect: section_64) bool` |
| `isZerofill` | `pub fn isZerofill(sect: section_64) bool` |
| `isSymbolStubs` | `pub fn isSymbolStubs(sect: section_64) bool` |
| `isDebug` | `pub fn isDebug(sect: section_64) bool` |
| `isDontDeadStrip` | `pub fn isDontDeadStrip(sect: section_64) bool` |
| `isDontDeadStripIfReferencesLive` | `pub fn isDontDeadStripIfReferencesLive(sect: section_64) bool` |
| `tentative` | `pub fn tentative(sym: nlist_64) bool` |
| `cast` | `pub fn cast(lc: LoadCommand, comptime Cmd: type) ?Cmd` |
| `getSections` | `pub fn getSections(lc: LoadCommand) []align(1) const section_64` |
| `getDylibPathName` | `pub fn getDylibPathName(lc: LoadCommand) []const u8` |
| `getRpathPathName` | `pub fn getRpathPathName(lc: LoadCommand) []const u8` |
| `getBuildVersionTools` | `pub fn getBuildVersionTools(lc: LoadCommand) []align(1) const build_tool_version` |
| `next` | `pub fn next(it: *LoadCommandIterator) error` |
| `init` | `pub fn init(hdr: *const mach_header_64, cmds_buf_overlong: []const u8) error` |
| `date` | `pub fn date(hdr: *const ar_hdr) std.fmt.ParseIntError!u64` |
| `size` | `pub fn size(hdr: *const ar_hdr) std.fmt.ParseIntError!u32` |
| `name` | `pub fn name(hdr: *const ar_hdr) []const u8` |
| `nameLength` | `pub fn nameLength(hdr: *const ar_hdr) ?u32` |

## math

| Function | Signature |
|----------|-----------|
| `inf` | `pub inline fn inf(comptime Type: type) Type` |
| `nan` | `pub inline fn nan(comptime Type: type) Type` |
| `approxEqAbs` | `pub fn approxEqAbs(comptime T: type, x: T, y: T, tolerance: T) bool` |
| `approxEqRel` | `pub fn approxEqRel(comptime T: type, x: T, y: T, tolerance: T) bool` |
| `sin` | `pub inline fn sin(value: anytype) @TypeOf(value)` |
| `cos` | `pub inline fn cos(value: anytype) @TypeOf(value)` |
| `tan` | `pub inline fn tan(value: anytype) @TypeOf(value)` |
| `radiansToDegrees` | `pub fn radiansToDegrees(ang: anytype) if (@TypeOf(ang) == comptime_int) comptime_float else @TypeOf(ang)` |
| `degreesToRadians` | `pub fn degreesToRadians(ang: anytype) if (@TypeOf(ang) == comptime_int) comptime_float else @TypeOf(ang)` |
| `exp` | `pub inline fn exp(value: anytype) @TypeOf(value)` |
| `exp2` | `pub inline fn exp2(value: anytype) @TypeOf(value)` |
| `Min` | `pub fn Min(comptime A: type, comptime B: type) type` |
| `wrap` | `pub fn wrap(x: anytype, r: anytype) @TypeOf(x)` |
| `clamp` | `pub fn clamp(val: anytype, lower: anytype, upper: anytype) @TypeOf(val, lower, upper)` |
| `mul` | `pub fn mul(comptime T: type, a: T, b: T) (error` |
| `add` | `pub fn add(comptime T: type, a: T, b: T) (error` |
| `sub` | `pub fn sub(comptime T: type, a: T, b: T) (error` |
| `negate` | `pub fn negate(x: anytype) !@TypeOf(x)` |
| `shlExact` | `pub fn shlExact(comptime T: type, a: T, shift_amt: Log2Int(T)) !T` |
| `shl` | `pub fn shl(comptime T: type, a: T, shift_amt: anytype) T` |
| `shr` | `pub fn shr(comptime T: type, a: T, shift_amt: anytype) T` |
| `rotr` | `pub fn rotr(comptime T: type, x: T, r: anytype) T` |
| `rotl` | `pub fn rotl(comptime T: type, x: T, r: anytype) T` |
| `Log2Int` | `pub fn Log2Int(comptime T: type) type` |
| `Log2IntCeil` | `pub fn Log2IntCeil(comptime T: type) type` |
| `IntFittingRange` | `pub fn IntFittingRange(comptime from: comptime_int, comptime to: comptime_int) type` |
| `divTrunc` | `pub fn divTrunc(comptime T: type, numerator: T, denominator: T) !T` |
| `divFloor` | `pub fn divFloor(comptime T: type, numerator: T, denominator: T) !T` |
| `divCeil` | `pub fn divCeil(comptime T: type, numerator: T, denominator: T) !T` |
| `divExact` | `pub fn divExact(comptime T: type, numerator: T, denominator: T) !T` |
| `mod` | `pub fn mod(comptime T: type, numerator: T, denominator: T) !T` |
| `rem` | `pub fn rem(comptime T: type, numerator: T, denominator: T) !T` |
| `negateCast` | `pub fn negateCast(x: anytype) !@Int(.signed, @bitSizeOf(@TypeOf(x)))` |
| `cast` | `pub fn cast(comptime T: type, x: anytype) ?T` |
| `alignCast` | `pub fn alignCast(comptime alignment: Alignment, ptr: anytype) AlignCastError!AlignCastResult(alignment, @TypeOf(ptr))` |
| `isPowerOfTwo` | `pub fn isPowerOfTwo(int: anytype) bool` |
| `ByteAlignedInt` | `pub fn ByteAlignedInt(comptime T: type) type` |
| `round` | `pub inline fn round(value: anytype) @TypeOf(value)` |
| `trunc` | `pub inline fn trunc(value: anytype) @TypeOf(value)` |
| `floor` | `pub inline fn floor(value: anytype) @TypeOf(value)` |
| `floorPowerOfTwo` | `pub fn floorPowerOfTwo(comptime T: type, value: T) T` |
| `ceil` | `pub inline fn ceil(value: anytype) @TypeOf(value)` |
| `ceilPowerOfTwoPromote` | `pub fn ceilPowerOfTwoPromote(comptime T: type, value: T) @Int(@typeInfo(T).int.signedness, @typeInfo(T).int.bits + 1)` |
| `ceilPowerOfTwo` | `pub fn ceilPowerOfTwo(comptime T: type, value: T) (error` |
| `ceilPowerOfTwoAssert` | `pub fn ceilPowerOfTwoAssert(comptime T: type, value: T) T` |
| `log2_int` | `pub fn log2_int(comptime T: type, x: T) Log2Int(T)` |
| `log2_int_ceil` | `pub fn log2_int_ceil(comptime T: type, x: T) Log2IntCeil(T)` |
| `lossyCast` | `pub fn lossyCast(comptime T: type, value: anytype) T` |
| `lerp` | `pub fn lerp(a: anytype, b: anytype, t: anytype) @TypeOf(a, b, t)` |
| `maxInt` | `pub fn maxInt(comptime T: type) comptime_int` |
| `minInt` | `pub fn minInt(comptime T: type) comptime_int` |
| `mulWide` | `pub fn mulWide(comptime T: type, a: T, b: T) @Int( @typeInfo(T).int.signedness, @typeInfo(T).int.bits * 2, )` |
| `invert` | `pub fn invert(self: Order) Order` |
| `differ` | `pub fn differ(self: Order) ?Order` |
| `compare` | `pub fn compare(self: Order, op: CompareOperator) bool` |
| `order` | `pub fn order(a: anytype, b: anytype) Order` |
| `reverse` | `pub fn reverse(op: CompareOperator) CompareOperator` |
| `compare` | `pub fn compare(a: anytype, op: CompareOperator, b: anytype) bool` |
| `boolMask` | `pub inline fn boolMask(comptime MaskInt: type, value: bool) MaskInt` |
| `comptimeMod` | `pub fn comptimeMod(num: anytype, comptime denom: comptime_int) IntFittingRange(0, denom - 1)` |
| `sign` | `pub inline fn sign(n: anytype) SignOf(@TypeOf(n))` |
| `signExtend` | `pub fn signExtend(To: type, n: anytype) To` |
| `copysign` | `pub fn copysign(magnitude: anytype, sign_to_copy: @TypeOf(magnitude)) @TypeOf(magnitude)` |
| `log` | `pub fn log(comptime T: type, base: T, x: T) T` |
| `log2` | `pub fn log2(x: anytype) @TypeOf(x)` |
| `sqrt` | `pub fn sqrt(x: anytype) Sqrt(@TypeOf(x))` |
| `Sqrt` | `pub fn Sqrt(comptime T: type) type` |
| `nextAfter` | `pub fn nextAfter(comptime T: type, x: T, y: T) T` |
| `log10` | `pub fn log10(x: anytype) @TypeOf(x)` |
| `log10_int` | `pub fn log10_int(x: anytype) Log2Int(@TypeOf(x))` |
| `log_int` | `pub fn log_int(comptime T: type, base: T, x: T) Log2Int(T)` |
| `signbit` | `pub fn signbit(x: anytype) bool` |

## math / acos

| Function | Signature |
|----------|-----------|
| `acos` | `pub fn acos(x: anytype) @TypeOf(x)` |

## math / acosh

| Function | Signature |
|----------|-----------|
| `acosh` | `pub fn acosh(x: anytype) @TypeOf(x)` |

## math / asin

| Function | Signature |
|----------|-----------|
| `asin` | `pub fn asin(x: anytype) @TypeOf(x)` |

## math / asinh

| Function | Signature |
|----------|-----------|
| `asinh` | `pub fn asinh(x: anytype) @TypeOf(x)` |

## math / atan

| Function | Signature |
|----------|-----------|
| `atan` | `pub fn atan(x: anytype) @TypeOf(x)` |

## math / atan2

| Function | Signature |
|----------|-----------|
| `atan2` | `pub fn atan2(y: anytype, x: anytype) @TypeOf(x, y)` |

## math / atanh

| Function | Signature |
|----------|-----------|
| `atanh` | `pub fn atanh(x: anytype) @TypeOf(x)` |

## math / big / int

| Function | Signature |
|----------|-----------|
| `calcLimbLen` | `pub fn calcLimbLen(scalar: anytype) usize` |
| `calcLog10LimbsBufferLen` | `pub fn calcLog10LimbsBufferLen(a_len: usize) usize` |
| `calcToStringLimbsBufferLen` | `pub fn calcToStringLimbsBufferLen(a_len: usize, base: u8) usize` |
| `calcDivLimbsBufferLen` | `pub fn calcDivLimbsBufferLen(a_len: usize, b_len: usize) usize` |
| `calcMulLimbsBufferLen` | `pub fn calcMulLimbsBufferLen(a_len: usize, b_len: usize, aliases: usize) usize` |
| `calcMulWrapLimbsBufferLen` | `pub fn calcMulWrapLimbsBufferLen(bit_count: usize, a_len: usize, b_len: usize, aliases: usize) usize` |
| `calcSetStringLimbsBufferLen` | `pub fn calcSetStringLimbsBufferLen(base: u8, string_len: usize) usize` |
| `calcSetStringLimbCount` | `pub fn calcSetStringLimbCount(base: u8, string_len: usize) usize` |
| `calcPowLimbsBufferLen` | `pub fn calcPowLimbsBufferLen(a_bit_count: usize, y: usize) usize` |
| `calcSqrtLimbsBufferLen` | `pub fn calcSqrtLimbsBufferLen(a_bit_count: usize) usize` |
| `calcNonZeroTwosCompLimbCount` | `pub fn calcNonZeroTwosCompLimbCount(bit_count: usize) usize` |
| `calcTwosCompLimbCount` | `pub fn calcTwosCompLimbCount(bit_count: usize) usize` |
| `addMulLimbWithCarry` | `pub fn addMulLimbWithCarry(a: Limb, b: Limb, c: Limb, carry: *Limb) Limb` |
| `toConst` | `pub fn toConst(self: Mutable) Const` |
| `toInt` | `pub fn toInt(self: Mutable, comptime Int: type) ConvertError!Int` |
| `toFloat` | `pub fn toFloat(self: Mutable, comptime Float: type, round: Round) struct` |
| `eqlZero` | `pub fn eqlZero(self: Mutable) bool` |
| `toManaged` | `pub fn toManaged(self: Mutable, allocator: Allocator) Managed` |
| `init` | `pub fn init(limbs_buffer: []Limb, value: anytype) Mutable` |
| `copy` | `pub fn copy(self: *Mutable, other: Const) void` |
| `swap` | `pub fn swap(self: *Mutable, other: *Mutable) void` |
| `dump` | `pub fn dump(self: Mutable) void` |
| `clone` | `pub fn clone(other: Mutable, limbs: []Limb) Mutable` |
| `negate` | `pub fn negate(self: *Mutable) void` |
| `abs` | `pub fn abs(self: *Mutable) void` |
| `set` | `pub fn set(self: *Mutable, value: anytype) void` |
| `setString` | `pub fn setString( self: *Mutable, base: u8, value: []const u8, ) error` |
| `setTwosCompIntLimit` | `pub fn setTwosCompIntLimit( r: *Mutable, limit: TwosCompIntLimit, signedness: Signedness, bit_count: usize, ) void` |
| `setFloat` | `pub fn setFloat(self: *Mutable, value: anytype, round: Round) Exactness` |
| `addScalar` | `pub fn addScalar(r: *Mutable, a: Const, scalar: anytype) void` |
| `add` | `pub fn add(r: *Mutable, a: Const, b: Const) void` |
| `addWrap` | `pub fn addWrap(r: *Mutable, a: Const, b: Const, signedness: Signedness, bit_count: usize) bool` |
| `addSat` | `pub fn addSat(r: *Mutable, a: Const, b: Const, signedness: Signedness, bit_count: usize) void` |
| `sub` | `pub fn sub(r: *Mutable, a: Const, b: Const) void` |
| `subWrap` | `pub fn subWrap(r: *Mutable, a: Const, b: Const, signedness: Signedness, bit_count: usize) bool` |
| `subSat` | `pub fn subSat(r: *Mutable, a: Const, b: Const, signedness: Signedness, bit_count: usize) void` |
| `mul` | `pub fn mul(rma: *Mutable, a: Const, b: Const, limbs_buffer: []Limb, allocator: ?Allocator) void` |
| `mulNoAlias` | `pub fn mulNoAlias(rma: *Mutable, a: Const, b: Const, allocator: ?Allocator) void` |
| `mulWrap` | `pub fn mulWrap( rma: *Mutable, a: Const, b: Const, signedness: Signedness, bit_count: usize, limbs_buffer: []Limb, allocator: ?Allocator, ) void` |
| `mulWrapNoAlias` | `pub fn mulWrapNoAlias( rma: *Mutable, a: Const, b: Const, signedness: Signedness, bit_count: usize, allocator: ?Allocator, ) void` |
| `bitReverse` | `pub fn bitReverse(r: *Mutable, a: Const, signedness: Signedness, bit_count: usize) void` |
| `byteSwap` | `pub fn byteSwap(r: *Mutable, a: Const, signedness: Signedness, byte_count: usize) void` |
| `popCount` | `pub fn popCount(r: *Mutable, a: Const, bit_count: usize) void` |
| `sqrNoAlias` | `pub fn sqrNoAlias(rma: *Mutable, a: Const, opt_allocator: ?Allocator) void` |
| `divFloor` | `pub fn divFloor( q: *Mutable, r: *Mutable, a: Const, b: Const, limbs_buffer: []Limb, ) void` |
| `divCeil` | `pub fn divCeil( q: *Mutable, r: *Mutable, a: Const, b: Const, limbs_buffer: []Limb, ) void` |
| `divTrunc` | `pub fn divTrunc( q: *Mutable, r: *Mutable, a: Const, b: Const, limbs_buffer: []Limb, ) void` |
| `shiftLeft` | `pub fn shiftLeft(r: *Mutable, a: Const, shift: usize) void` |
| `shiftLeftSat` | `pub fn shiftLeftSat(r: *Mutable, a: Const, shift: usize, signedness: Signedness, bit_count: usize) void` |
| `shiftRight` | `pub fn shiftRight(r: *Mutable, a: Const, shift: usize) void` |
| `bitNotWrap` | `pub fn bitNotWrap(r: *Mutable, a: Const, signedness: Signedness, bit_count: usize) void` |
| `bitOr` | `pub fn bitOr(r: *Mutable, a: Const, b: Const) void` |
| `bitAnd` | `pub fn bitAnd(r: *Mutable, a: Const, b: Const) void` |
| `bitXor` | `pub fn bitXor(r: *Mutable, a: Const, b: Const) void` |
| `gcd` | `pub fn gcd(rma: *Mutable, allocator: Allocator, x: Const, y: Const) !void` |
| `pow` | `pub fn pow(r: *Mutable, a: Const, b: u32, limbs_buffer: []Limb) void` |
| `sqrt` | `pub fn sqrt( r: *Mutable, a: Const, limbs_buffer: []Limb, ) void` |
| `gcdNoAlias` | `pub fn gcdNoAlias(rma: *Mutable, allocator: Allocator, x: Const, y: Const) !void` |
| `truncate` | `pub fn truncate(r: *Mutable, a: Const, signedness: Signedness, bit_count: usize) void` |
| `saturate` | `pub fn saturate(r: *Mutable, a: Const, signedness: Signedness, bit_count: usize) void` |
| `readTwosComplement` | `pub fn readTwosComplement( x: *Mutable, buffer: []const u8, bit_count: usize, endian: Endian, signedness: Signedness, ) void` |
| `readPackedTwosComplement` | `pub fn readPackedTwosComplement( x: *Mutable, buffer: []const u8, bit_offset: usize, bit_count: usize, endian: Endian, signedness: Signedness, ) void` |
| `normalize` | `pub fn normalize(r: *Mutable, length: usize) void` |
| `format` | `pub fn format(self: Mutable, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `formatNumber` | `pub fn formatNumber(self: Mutable, w: *std.Io.Writer, n: std.fmt.Number) std.Io.Writer.Error!void` |
| `toManaged` | `pub fn toManaged(self: Const, allocator: Allocator) Allocator.Error!Managed` |
| `toMutable` | `pub fn toMutable(self: Const, limbs: []Limb) Mutable` |
| `dump` | `pub fn dump(self: Const) void` |
| `abs` | `pub fn abs(self: Const) Const` |
| `negate` | `pub fn negate(self: Const) Const` |
| `isOdd` | `pub fn isOdd(self: Const) bool` |
| `isEven` | `pub fn isEven(self: Const) bool` |
| `bitCountAbs` | `pub fn bitCountAbs(self: Const) usize` |
| `bitCountTwosComp` | `pub fn bitCountTwosComp(self: Const) usize` |
| `bitCountTwosCompForSignedness` | `pub fn bitCountTwosCompForSignedness(self: Const, signedness: std.builtin.Signedness) usize` |
| `popCount` | `pub fn popCount(self: Const, bit_count: usize) usize` |
| `fitsInTwosComp` | `pub fn fitsInTwosComp(self: Const, signedness: Signedness, bit_count: usize) bool` |
| `fits` | `pub fn fits(self: Const, comptime T: type) bool` |
| `sizeInBaseUpperBound` | `pub fn sizeInBaseUpperBound(self: Const, base: usize) usize` |
| `toInt` | `pub fn toInt(self: Const, comptime Int: type) ConvertError!Int` |
| `toFloat` | `pub fn toFloat(self: Const, comptime Float: type, round: Round) struct` |
| `format` | `pub fn format(self: Const, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `formatNumber` | `pub fn formatNumber(self: Const, w: *std.Io.Writer, number: std.fmt.Number) std.Io.Writer.Error!void` |
| `toStringAlloc` | `pub fn toStringAlloc(self: Const, allocator: Allocator, base: u8, case: std.fmt.Case) Allocator.Error![]u8` |
| `toString` | `pub fn toString(self: Const, string: []u8, base: u8, case: std.fmt.Case, limbs_buffer: []Limb) usize` |
| `writeTwosComplement` | `pub fn writeTwosComplement(x: Const, buffer: []u8, endian: Endian) void` |
| `writePackedTwosComplement` | `pub fn writePackedTwosComplement(x: Const, buffer: []u8, bit_offset: usize, bit_count: usize, endian: Endian) void` |
| `orderAbs` | `pub fn orderAbs(a: Const, b: Const) math.Order` |
| `order` | `pub fn order(a: Const, b: Const) math.Order` |
| `orderAgainstScalar` | `pub fn orderAgainstScalar(lhs: Const, scalar: anytype) math.Order` |
| `eqlZero` | `pub fn eqlZero(a: Const) bool` |
| `eqlAbs` | `pub fn eqlAbs(a: Const, b: Const) bool` |
| `eql` | `pub fn eql(a: Const, b: Const) bool` |
| `clz` | `pub fn clz(a: Const, bits: Limb) Limb` |
| `ctz` | `pub fn ctz(a: Const, bits: Limb) Limb` |
| `log2` | `pub fn log2(a: Const) Limb` |
| `log10Alloc` | `pub fn log10Alloc(a: Const, allocator: Allocator) Allocator.Error!Limb` |
| `log10` | `pub fn log10(a: Const, limbs_buffer: []Limb) Limb` |
| `init` | `pub fn init(allocator: Allocator) !Managed` |
| `toMutable` | `pub fn toMutable(self: Managed) Mutable` |
| `toConst` | `pub fn toConst(self: Managed) Const` |
| `initSet` | `pub fn initSet(allocator: Allocator, value: anytype) !Managed` |
| `initCapacity` | `pub fn initCapacity(allocator: Allocator, capacity: usize) !Managed` |
| `len` | `pub fn len(self: Managed) usize` |
| `isPositive` | `pub fn isPositive(self: Managed) bool` |
| `setSign` | `pub fn setSign(self: *Managed, positive: bool) void` |
| `setLen` | `pub fn setLen(self: *Managed, new_len: usize) void` |
| `setMetadata` | `pub fn setMetadata(self: *Managed, positive: bool, length: usize) void` |
| `ensureCapacity` | `pub fn ensureCapacity(self: *Managed, capacity: usize) !void` |
| `deinit` | `pub fn deinit(self: *Managed) void` |
| `clone` | `pub fn clone(other: Managed) !Managed` |
| `cloneWithDifferentAllocator` | `pub fn cloneWithDifferentAllocator(other: Managed, allocator: Allocator) !Managed` |
| `copy` | `pub fn copy(self: *Managed, other: Const) !void` |
| `swap` | `pub fn swap(self: *Managed, other: *Managed) void` |
| `dump` | `pub fn dump(self: Managed) void` |
| `negate` | `pub fn negate(self: *Managed) void` |
| `abs` | `pub fn abs(self: *Managed) void` |
| `isOdd` | `pub fn isOdd(self: Managed) bool` |
| `isEven` | `pub fn isEven(self: Managed) bool` |
| `bitCountAbs` | `pub fn bitCountAbs(self: Managed) usize` |
| `bitCountTwosComp` | `pub fn bitCountTwosComp(self: Managed) usize` |
| `fitsInTwosComp` | `pub fn fitsInTwosComp(self: Managed, signedness: Signedness, bit_count: usize) bool` |
| `fits` | `pub fn fits(self: Managed, comptime T: type) bool` |
| `sizeInBaseUpperBound` | `pub fn sizeInBaseUpperBound(self: Managed, base: usize) usize` |
| `set` | `pub fn set(self: *Managed, value: anytype) Allocator.Error!void` |
| `toInt` | `pub fn toInt(self: Managed, comptime Int: type) ConvertError!Int` |
| `toFloat` | `pub fn toFloat(self: Managed, comptime Float: type, round: Round) struct` |
| `setString` | `pub fn setString(self: *Managed, base: u8, value: []const u8) !void` |
| `setTwosCompIntLimit` | `pub fn setTwosCompIntLimit( r: *Managed, limit: TwosCompIntLimit, signedness: Signedness, bit_count: usize, ) !void` |
| `toString` | `pub fn toString(self: Managed, allocator: Allocator, base: u8, case: std.fmt.Case) ![]u8` |
| `format` | `pub fn format(self: Managed, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `formatNumber` | `pub fn formatNumber(self: Managed, w: *std.Io.Writer, n: std.fmt.Number) std.Io.Writer.Error!void` |
| `orderAbs` | `pub fn orderAbs(a: Managed, b: Managed) math.Order` |
| `order` | `pub fn order(a: Managed, b: Managed) math.Order` |
| `eqlZero` | `pub fn eqlZero(a: Managed) bool` |
| `eqlAbs` | `pub fn eqlAbs(a: Managed, b: Managed) bool` |
| `eql` | `pub fn eql(a: Managed, b: Managed) bool` |
| `normalize` | `pub fn normalize(r: *Managed, length: usize) void` |
| `addScalar` | `pub fn addScalar(r: *Managed, a: *const Managed, scalar: anytype) Allocator.Error!void` |
| `add` | `pub fn add(r: *Managed, a: *const Managed, b: *const Managed) Allocator.Error!void` |
| `addWrap` | `pub fn addWrap( r: *Managed, a: *const Managed, b: *const Managed, signedness: Signedness, bit_count: usize, ) Allocator.Error!bool` |
| `addSat` | `pub fn addSat(r: *Managed, a: *const Managed, b: *const Managed, signedness: Signedness, bit_count: usize) Allocator.Error!void` |
| `sub` | `pub fn sub(r: *Managed, a: *const Managed, b: *const Managed) !void` |
| `subWrap` | `pub fn subWrap( r: *Managed, a: *const Managed, b: *const Managed, signedness: Signedness, bit_count: usize, ) Allocator.Error!bool` |
| `subSat` | `pub fn subSat( r: *Managed, a: *const Managed, b: *const Managed, signedness: Signedness, bit_count: usize, ) Allocator.Error!void` |
| `mul` | `pub fn mul(rma: *Managed, a: *const Managed, b: *const Managed) !void` |
| `mulWrap` | `pub fn mulWrap( rma: *Managed, a: *const Managed, b: *const Managed, signedness: Signedness, bit_count: usize, ) !void` |
| `ensureTwosCompCapacity` | `pub fn ensureTwosCompCapacity(r: *Managed, bit_count: usize) !void` |
| `ensureAddScalarCapacity` | `pub fn ensureAddScalarCapacity(r: *Managed, a: *const Managed, scalar: anytype) !void` |
| `ensureAddCapacity` | `pub fn ensureAddCapacity(r: *Managed, a: *const Managed, b: *const Managed) !void` |
| `ensureMulCapacity` | `pub fn ensureMulCapacity(rma: *Managed, a: *const Managed, b: *const Managed) !void` |
| `divFloor` | `pub fn divFloor(q: *Managed, r: *Managed, a: *const Managed, b: *const Managed) !void` |
| `divCeil` | `pub fn divCeil(q: *Managed, r: *Managed, a: *const Managed, b: *const Managed) !void` |
| `divTrunc` | `pub fn divTrunc(q: *Managed, r: *Managed, a: *const Managed, b: *const Managed) !void` |
| `shiftLeft` | `pub fn shiftLeft(r: *Managed, a: *const Managed, shift: usize) !void` |
| `shiftLeftSat` | `pub fn shiftLeftSat(r: *Managed, a: *const Managed, shift: usize, signedness: Signedness, bit_count: usize) !void` |
| `shiftRight` | `pub fn shiftRight(r: *Managed, a: *const Managed, shift: usize) !void` |
| `bitNotWrap` | `pub fn bitNotWrap(r: *Managed, a: *const Managed, signedness: Signedness, bit_count: usize) !void` |
| `bitOr` | `pub fn bitOr(r: *Managed, a: *const Managed, b: *const Managed) !void` |
| `bitAnd` | `pub fn bitAnd(r: *Managed, a: *const Managed, b: *const Managed) !void` |
| `bitXor` | `pub fn bitXor(r: *Managed, a: *const Managed, b: *const Managed) !void` |
| `gcd` | `pub fn gcd(rma: *Managed, x: *const Managed, y: *const Managed) !void` |
| `sqr` | `pub fn sqr(rma: *Managed, a: *const Managed) !void` |
| `pow` | `pub fn pow(rma: *Managed, a: *const Managed, b: u32) !void` |
| `sqrt` | `pub fn sqrt(rma: *Managed, a: *const Managed) !void` |
| `truncate` | `pub fn truncate(r: *Managed, a: *const Managed, signedness: Signedness, bit_count: usize) !void` |
| `saturate` | `pub fn saturate(r: *Managed, a: *const Managed, signedness: Signedness, bit_count: usize) !void` |
| `popCount` | `pub fn popCount(r: *Managed, a: *const Managed, bit_count: usize) !void` |
| `llcmp` | `pub fn llcmp(a: []const Limb, b: []const Limb) i8` |

## math / cbrt

| Function | Signature |
|----------|-----------|
| `cbrt` | `pub fn cbrt(x: anytype) @TypeOf(x)` |

## math / complex

| Function | Signature |
|----------|-----------|
| `Complex` | `pub fn Complex(comptime T: type) type` |
| `init` | `pub fn init(re: T, im: T) Self` |
| `add` | `pub fn add(self: Self, other: Self) Self` |
| `sub` | `pub fn sub(self: Self, other: Self) Self` |
| `mul` | `pub fn mul(self: Self, other: Self) Self` |
| `div` | `pub fn div(self: Self, other: Self) Self` |
| `conjugate` | `pub fn conjugate(self: Self) Self` |
| `neg` | `pub fn neg(self: Self) Self` |
| `mulbyi` | `pub fn mulbyi(self: Self) Self` |
| `reciprocal` | `pub fn reciprocal(self: Self) Self` |
| `magnitude` | `pub fn magnitude(self: Self) T` |
| `squaredMagnitude` | `pub fn squaredMagnitude(self: Self) T` |

## math / complex / abs

| Function | Signature |
|----------|-----------|
| `abs` | `pub fn abs(z: anytype) @TypeOf(z.re, z.im)` |

## math / complex / acos

| Function | Signature |
|----------|-----------|
| `acos` | `pub fn acos(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / acosh

| Function | Signature |
|----------|-----------|
| `acosh` | `pub fn acosh(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / arg

| Function | Signature |
|----------|-----------|
| `arg` | `pub fn arg(z: anytype) @TypeOf(z.re, z.im)` |

## math / complex / asin

| Function | Signature |
|----------|-----------|
| `asin` | `pub fn asin(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / asinh

| Function | Signature |
|----------|-----------|
| `asinh` | `pub fn asinh(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / atan

| Function | Signature |
|----------|-----------|
| `atan` | `pub fn atan(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / atanh

| Function | Signature |
|----------|-----------|
| `atanh` | `pub fn atanh(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / conj

| Function | Signature |
|----------|-----------|
| `conj` | `pub fn conj(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / cos

| Function | Signature |
|----------|-----------|
| `cos` | `pub fn cos(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / cosh

| Function | Signature |
|----------|-----------|
| `cosh` | `pub fn cosh(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / exp

| Function | Signature |
|----------|-----------|
| `exp` | `pub fn exp(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / ldexp

| Function | Signature |
|----------|-----------|
| `ldexp_cexp` | `pub fn ldexp_cexp(z: anytype, expt: i32) Complex(@TypeOf(z.re, z.im))` |

## math / complex / log

| Function | Signature |
|----------|-----------|
| `log` | `pub fn log(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / pow

| Function | Signature |
|----------|-----------|
| `pow` | `pub fn pow(z: anytype, s: anytype) Complex(@TypeOf(z.re, z.im, s.re, s.im))` |

## math / complex / proj

| Function | Signature |
|----------|-----------|
| `proj` | `pub fn proj(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / sin

| Function | Signature |
|----------|-----------|
| `sin` | `pub fn sin(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / sinh

| Function | Signature |
|----------|-----------|
| `sinh` | `pub fn sinh(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / sqrt

| Function | Signature |
|----------|-----------|
| `sqrt` | `pub fn sqrt(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / tan

| Function | Signature |
|----------|-----------|
| `tan` | `pub fn tan(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / complex / tanh

| Function | Signature |
|----------|-----------|
| `tanh` | `pub fn tanh(z: anytype) Complex(@TypeOf(z.re, z.im))` |

## math / cosh

| Function | Signature |
|----------|-----------|
| `cosh` | `pub fn cosh(x: anytype) @TypeOf(x)` |

## math / egcd

| Function | Signature |
|----------|-----------|
| `Egcd` | `pub fn Egcd(comptime T: type) type` |
| `egcd` | `pub fn egcd(a: anytype, b: anytype) Egcd(@TypeOf(a, b))` |

## math / expm1

| Function | Signature |
|----------|-----------|
| `expm1` | `pub fn expm1(x: anytype) @TypeOf(x)` |

## math / expo2

| Function | Signature |
|----------|-----------|
| `expo2` | `pub fn expo2(x: anytype) @TypeOf(x)` |

## math / float

| Function | Signature |
|----------|-----------|
| `toFloat` | `pub fn toFloat(self: F80) f80` |
| `fromFloat` | `pub fn fromFloat(x: f80) F80` |
| `Repr` | `pub fn Repr(comptime Float: type) type` |
| `unbias` | `pub fn unbias(biased: BiasedExponent) Exponent` |
| `bias` | `pub fn bias(unbiased: Exponent) BiasedExponent` |
| `reconstruct` | `pub fn reconstruct(normalized: Normalized, sign: Sign) Float` |
| `construct` | `pub inline fn construct(comptime T: type, comptime exponent: comptime_int, comptime mantissa: comptime_int) T` |
| `exponentBits` | `pub inline fn exponentBits(comptime T: type) comptime_int` |
| `mantissaBits` | `pub inline fn mantissaBits(comptime T: type) comptime_int` |
| `fractionalBits` | `pub inline fn fractionalBits(comptime T: type) comptime_int` |
| `exponentMin` | `pub inline fn exponentMin(comptime T: type) comptime_int` |
| `exponentMax` | `pub inline fn exponentMax(comptime T: type) comptime_int` |
| `trueMin` | `pub inline fn trueMin(comptime T: type) T` |
| `min` | `pub inline fn min(comptime T: type) T` |
| `max` | `pub inline fn max(comptime T: type) T` |
| `epsilon` | `pub inline fn epsilon(comptime T: type) T` |
| `epsilonAt` | `pub inline fn epsilonAt(comptime T: type, x: T) T` |
| `raiseInvalid` | `pub fn raiseInvalid() void` |
| `raiseUnderflow` | `pub fn raiseUnderflow() void` |
| `raiseOverflow` | `pub fn raiseOverflow() void` |
| `raiseInexact` | `pub fn raiseInexact() void` |
| `raiseDivByZero` | `pub fn raiseDivByZero() void` |
| `inf` | `pub inline fn inf(comptime Float: type) Float` |
| `nan` | `pub inline fn nan(comptime Float: type) Float` |
| `invalid` | `pub inline fn invalid(comptime F: type) F` |
| `divByZero` | `pub inline fn divByZero(comptime F: type, sign: Sign) F` |
| `snan` | `pub inline fn snan(comptime Float: type) Float` |
| `isNan` | `pub fn isNan(x: anytype) bool` |
| `categorize` | `pub fn categorize(x: anytype) Category` |
| `isSignalNan` | `pub fn isSignalNan(x: anytype) bool` |
| `isInf` | `pub inline fn isInf(x: anytype) bool` |
| `isPositiveInf` | `pub inline fn isPositiveInf(x: anytype) bool` |
| `isNegativeInf` | `pub inline fn isNegativeInf(x: anytype) bool` |
| `isFinite` | `pub fn isFinite(x: anytype) bool` |
| `isPositiveZero` | `pub inline fn isPositiveZero(x: anytype) bool` |
| `isNegativeZero` | `pub inline fn isNegativeZero(x: anytype) bool` |
| `isNormal` | `pub fn isNormal(x: anytype) bool` |
| `nextAfter` | `pub fn nextAfter(comptime T: type, x: T, y: T) T` |
| `scalbn` | `pub fn scalbn(x: anytype, n: i32) @TypeOf(x)` |
| `signbit` | `pub fn signbit(x: anytype) bool` |

## math / frexp

| Function | Signature |
|----------|-----------|
| `Frexp` | `pub fn Frexp(comptime T: type) type` |
| `frexp` | `pub fn frexp(x: anytype) Frexp(@TypeOf(x))` |

## math / gamma

| Function | Signature |
|----------|-----------|
| `gamma` | `pub fn gamma(comptime T: type, x: T) T` |
| `lgamma` | `pub fn lgamma(comptime T: type, x: T) T` |

## math / gcd

| Function | Signature |
|----------|-----------|
| `gcd` | `pub fn gcd(a: anytype, b: anytype) @TypeOf(a, b)` |

## math / hypot

| Function | Signature |
|----------|-----------|
| `hypot` | `pub fn hypot(x: anytype, y: anytype) @TypeOf(x, y)` |

## math / ilogb

| Function | Signature |
|----------|-----------|
| `ilogb` | `pub fn ilogb(x: anytype) i32` |

## math / lcm

| Function | Signature |
|----------|-----------|
| `lcm` | `pub fn lcm(a: anytype, b: anytype) @TypeOf(a, b)` |

## math / ldexp

| Function | Signature |
|----------|-----------|
| `ldexp` | `pub fn ldexp(x: anytype, n: i32) @TypeOf(x)` |

## math / log1p

| Function | Signature |
|----------|-----------|
| `log1p` | `pub fn log1p(x: anytype) @TypeOf(x)` |

## math / modf

| Function | Signature |
|----------|-----------|
| `Modf` | `pub fn Modf(comptime T: type) type` |
| `modf` | `pub fn modf(x: anytype) Modf(@TypeOf(x))` |

## math / pow

| Function | Signature |
|----------|-----------|
| `pow` | `pub fn pow(comptime T: type, x: T, y: T) T` |

## math / powi

| Function | Signature |
|----------|-----------|
| `powi` | `pub fn powi(comptime T: type, x: T, y: T) (error` |

## math / sinh

| Function | Signature |
|----------|-----------|
| `sinh` | `pub fn sinh(x: anytype) @TypeOf(x)` |

## math / tanh

| Function | Signature |
|----------|-----------|
| `tanh` | `pub fn tanh(x: anytype) @TypeOf(x)` |

## mem

| Function | Signature |
|----------|-----------|
| `toByteUnits` | `pub fn toByteUnits(a: Alignment) usize` |
| `fromByteUnits` | `pub fn fromByteUnits(n: usize) Alignment` |
| `fromByteUnitsOptional` | `pub fn fromByteUnitsOptional(maybe_n: ?usize) ?Alignment` |
| `of` | `pub inline fn of(comptime T: type) Alignment` |
| `order` | `pub fn order(lhs: Alignment, rhs: Alignment) std.math.Order` |
| `compare` | `pub fn compare(lhs: Alignment, op: std.math.CompareOperator, rhs: Alignment) bool` |
| `max` | `pub fn max(lhs: Alignment, rhs: Alignment) Alignment` |
| `min` | `pub fn min(lhs: Alignment, rhs: Alignment) Alignment` |
| `forward` | `pub fn forward(a: Alignment, address: usize) usize` |
| `backward` | `pub fn backward(a: Alignment, address: usize) usize` |
| `check` | `pub fn check(a: Alignment, address: usize) bool` |
| `ValidationAllocator` | `pub fn ValidationAllocator(comptime T: type) type` |
| `init` | `pub fn init(underlying_allocator: T) @This()` |
| `allocator` | `pub fn allocator(self: *Self) Allocator` |
| `alloc` | `pub fn alloc( ctx: *anyopaque, n: usize, alignment: mem.Alignment, ret_addr: usize, ) ?[*]u8` |
| `resize` | `pub fn resize( ctx: *anyopaque, buf: []u8, alignment: Alignment, new_len: usize, ret_addr: usize, ) bool` |
| `remap` | `pub fn remap( ctx: *anyopaque, buf: []u8, alignment: Alignment, new_len: usize, ret_addr: usize, ) ?[*]u8` |
| `free` | `pub fn free( ctx: *anyopaque, buf: []u8, alignment: Alignment, ret_addr: usize, ) void` |
| `reset` | `pub fn reset(self: *Self) void` |
| `validationWrap` | `pub fn validationWrap(allocator: anytype) ValidationAllocator(@TypeOf(allocator))` |
| `copyForwards` | `pub fn copyForwards(comptime T: type, dest: []T, source: []const T) void` |
| `copyBackwards` | `pub fn copyBackwards(comptime T: type, dest: []T, source: []const T) void` |
| `copySentinel` | `pub fn copySentinel(comptime T: type, comptime s: T, dest: []T, source: [*:s]const T) usize` |
| `copySentinelInclusive` | `pub fn copySentinelInclusive(comptime T: type, comptime s: T, dest: []T, source: [*:s]const T) usize` |
| `zeroes` | `pub fn zeroes(comptime T: type) T` |
| `zeroInit` | `pub fn zeroInit(comptime T: type, init: anytype) T` |
| `sort` | `pub fn sort( comptime T: type, items: []T, context: anytype, comptime lessThanFn: fn (@TypeOf(context), lhs: T, rhs: T) bool, ) void` |
| `sortUnstable` | `pub fn sortUnstable( comptime T: type, items: []T, context: anytype, comptime lessThanFn: fn (@TypeOf(context), lhs: T, rhs: T) bool, ) void` |
| `sortContext` | `pub fn sortContext(a: usize, b: usize, context: anytype) void` |
| `sortUnstableContext` | `pub fn sortUnstableContext(a: usize, b: usize, context: anytype) void` |
| `order` | `pub fn order(comptime T: type, lhs: []const T, rhs: []const T) math.Order` |
| `orderZ` | `pub fn orderZ(comptime T: type, lhs: [*:0]const T, rhs: [*:0]const T) math.Order` |
| `boundedOrderZ` | `pub fn boundedOrderZ(comptime T: type, lhs: [*]const T, rhs: [*]const T, bound: usize) math.Order` |
| `lessThan` | `pub fn lessThan(comptime T: type, lhs: []const T, rhs: []const T) bool` |
| `lessThanZ` | `pub fn lessThanZ(comptime T: type, lhs: [*:0]const T, rhs: [*:0]const T) bool` |
| `eql` | `pub fn eql(comptime T: type, a: []const T, b: []const T) bool` |
| `isNotEqual` | `pub inline fn isNotEqual(chunk_a: Chunk, chunk_b: Chunk) bool` |
| `isNotEqual` | `pub inline fn isNotEqual(chunk_a: Chunk, chunk_b: Chunk) bool` |
| `findDiff` | `pub fn findDiff(comptime T: type, a: []const T, b: []const T) ?usize` |
| `span` | `pub fn span(ptr: anytype) Span(@TypeOf(ptr))` |
| `sliceTo` | `pub fn sliceTo(ptr: anytype, comptime end: std.meta.Elem(@TypeOf(ptr))) SliceTo(@TypeOf(ptr), end)` |
| `len` | `pub fn len(value: anytype) usize` |
| `findSentinel` | `pub fn findSentinel(comptime T: type, comptime sentinel: T, p: [*:sentinel]const T) usize` |
| `findScalarSentinel` | `pub fn findScalarSentinel(comptime T: type, comptime sentinel: T, p: [*:sentinel]const T, value: T) usize` |
| `findScalarLastSentinel` | `pub fn findScalarLastSentinel(comptime T: type, comptime sentinel: T, p: [*:sentinel]const T, value: T) usize` |
| `findDifferentSentinel` | `pub fn findDifferentSentinel(comptime T: type, comptime sentinel: T, p: [*:sentinel]const T, value: T) usize` |
| `findAnySentinel` | `pub fn findAnySentinel(comptime T: type, comptime sentinel: T, p: [*:sentinel]const T, values: [*:sentinel]const T) usize` |
| `findAnySentinelLinear` | `pub fn findAnySentinelLinear(comptime T: type, comptime sentinel: T, p: [*:sentinel]const T, values: [*:sentinel]const T) usize` |
| `findNoneSentinel` | `pub fn findNoneSentinel(comptime T: type, comptime sentinel: T, p: [*:sentinel]const T, values: [*:sentinel]const T) usize` |
| `findNoneSentinelLinear` | `pub fn findNoneSentinelLinear(comptime T: type, comptime sentinel: T, p: [*:sentinel]const T, values: [*:sentinel]const T) usize` |
| `allEqual` | `pub fn allEqual(comptime T: type, slice: []const T, scalar: T) bool` |
| `trimStart` | `pub fn trimStart(comptime T: type, slice: []const T, values_to_strip: []const T) []const T` |
| `trimEnd` | `pub fn trimEnd(comptime T: type, slice: []const T, values_to_strip: []const T) []const T` |
| `trim` | `pub fn trim(comptime T: type, slice: []const T, values_to_strip: []const T) []const T` |
| `findScalar` | `pub fn findScalar(comptime T: type, slice: []const T, value: T) ?usize` |
| `findScalarLast` | `pub fn findScalarLast(comptime T: type, slice: []const T, value: T) ?usize` |
| `findScalarPos` | `pub fn findScalarPos(comptime T: type, slice: []const T, start_index: usize, value: T) ?usize` |
| `findAny` | `pub fn findAny(comptime T: type, slice: []const T, values: []const T) ?usize` |
| `findLastAny` | `pub fn findLastAny(comptime T: type, slice: []const T, values: []const T) ?usize` |
| `findAnyPos` | `pub fn findAnyPos(comptime T: type, slice: []const T, start_index: usize, values: []const T) ?usize` |
| `findNone` | `pub fn findNone(comptime T: type, slice: []const T, values: []const T) ?usize` |
| `findLastNone` | `pub fn findLastNone(comptime T: type, slice: []const T, values: []const T) ?usize` |
| `findNonePos` | `pub fn findNonePos(comptime T: type, slice: []const T, start_index: usize, values: []const T) ?usize` |
| `find` | `pub fn find(comptime T: type, haystack: []const T, needle: []const T) ?usize` |
| `findLastLinear` | `pub fn findLastLinear(comptime T: type, haystack: []const T, needle: []const T) ?usize` |
| `findPosLinear` | `pub fn findPosLinear(comptime T: type, haystack: []const T, start_index: usize, needle: []const T) ?usize` |
| `findLast` | `pub fn findLast(comptime T: type, haystack: []const T, needle: []const T) ?usize` |
| `findPos` | `pub fn findPos(comptime T: type, haystack: []const T, start_index: usize, needle: []const T) ?usize` |
| `count` | `pub fn count(comptime T: type, haystack: []const T, needle: []const T) usize` |
| `countScalar` | `pub fn countScalar(comptime T: type, list: []const T, element: T) usize` |
| `containsAtLeast` | `pub fn containsAtLeast(comptime T: type, haystack: []const T, expected_count: usize, needle: []const T) bool` |
| `containsAtLeastScalar` | `pub fn containsAtLeastScalar(comptime T: type, list: []const T, element: T, minimum: usize) bool` |
| `readVarInt` | `pub fn readVarInt(comptime ReturnType: type, bytes: []const u8, endian: Endian) ReturnType` |
| `readVarPackedInt` | `pub fn readVarPackedInt( comptime T: type, bytes: []const u8, bit_offset: usize, bit_count: usize, endian: std.builtin.Endian, signedness: std.builtin.Signedness, ) T` |
| `readInt` | `pub inline fn readInt(comptime T: type, buffer: *const [@divExact(@typeInfo(T).int.bits, 8)]u8, endian: Endian) T` |
| `readPackedInt` | `pub fn readPackedInt(comptime T: type, bytes: []const u8, bit_offset: usize, endian: Endian) T` |
| `writeInt` | `pub inline fn writeInt(comptime T: type, buffer: *[@divExact(@typeInfo(T).int.bits, 8)]u8, value: T, endian: Endian) void` |
| `writePackedInt` | `pub fn writePackedInt(comptime T: type, bytes: []u8, bit_offset: usize, value: T, endian: Endian) void` |
| `writeVarPackedInt` | `pub fn writeVarPackedInt(bytes: []u8, bit_offset: usize, bit_count: usize, value: anytype, endian: std.builtin.Endian) void` |
| `byteSwap` | `pub fn byteSwap(comptime S: type, ptr: *S) void` |
| `byteSwapAligned` | `pub fn byteSwapAligned( comptime S: type, comptime a: Alignment, ptr: *align(a.toByteUnits()) S, ) void` |
| `byteSwapAllElements` | `pub fn byteSwapAllElements(comptime Elem: type, slice: []Elem) void` |
| `tokenizeAny` | `pub fn tokenizeAny(comptime T: type, buffer: []const T, delimiters: []const T) TokenIterator(T, .any)` |
| `tokenizeSequence` | `pub fn tokenizeSequence(comptime T: type, buffer: []const T, delimiter: []const T) TokenIterator(T, .sequence)` |
| `tokenizeScalar` | `pub fn tokenizeScalar(comptime T: type, buffer: []const T, delimiter: T) TokenIterator(T, .scalar)` |
| `splitSequence` | `pub fn splitSequence(comptime T: type, buffer: []const T, delimiter: []const T) SplitIterator(T, .sequence)` |
| `splitAny` | `pub fn splitAny(comptime T: type, buffer: []const T, delimiters: []const T) SplitIterator(T, .any)` |
| `splitScalar` | `pub fn splitScalar(comptime T: type, buffer: []const T, delimiter: T) SplitIterator(T, .scalar)` |
| `splitBackwardsSequence` | `pub fn splitBackwardsSequence(comptime T: type, buffer: []const T, delimiter: []const T) SplitBackwardsIterator(T, .sequence)` |
| `splitBackwardsAny` | `pub fn splitBackwardsAny(comptime T: type, buffer: []const T, delimiters: []const T) SplitBackwardsIterator(T, .any)` |
| `splitBackwardsScalar` | `pub fn splitBackwardsScalar(comptime T: type, buffer: []const T, delimiter: T) SplitBackwardsIterator(T, .scalar)` |
| `window` | `pub fn window(comptime T: type, buffer: []const T, size: usize, advance: usize) WindowIterator(T)` |
| `WindowIterator` | `pub fn WindowIterator(comptime T: type) type` |
| `next` | `pub fn next(self: *Self) ?[]const T` |
| `reset` | `pub fn reset(self: *Self) void` |
| `startsWith` | `pub fn startsWith(comptime T: type, haystack: []const T, needle: []const T) bool` |
| `endsWith` | `pub fn endsWith(comptime T: type, haystack: []const T, needle: []const T) bool` |
| `cutPrefix` | `pub fn cutPrefix(comptime T: type, slice: []const T, prefix: []const T) ?[]const T` |
| `cutSuffix` | `pub fn cutSuffix(comptime T: type, slice: []const T, suffix: []const T) ?[]const T` |
| `cut` | `pub fn cut(comptime T: type, haystack: []const T, needle: []const T) ?struct` |
| `cutLast` | `pub fn cutLast(comptime T: type, haystack: []const T, needle: []const T) ?struct` |
| `cutScalar` | `pub fn cutScalar(comptime T: type, haystack: []const T, needle: T) ?struct` |
| `cutScalarLast` | `pub fn cutScalarLast(comptime T: type, haystack: []const T, needle: T) ?struct` |
| `TokenIterator` | `pub fn TokenIterator(comptime T: type, comptime delimiter_type: DelimiterType) type` |
| `next` | `pub fn next(self: *Self) ?[]const T` |
| `peek` | `pub fn peek(self: *Self) ?[]const T` |
| `rest` | `pub fn rest(self: Self) []const T` |
| `reset` | `pub fn reset(self: *Self) void` |
| `SplitIterator` | `pub fn SplitIterator(comptime T: type, comptime delimiter_type: DelimiterType) type` |
| `first` | `pub fn first(self: *Self) []const T` |
| `next` | `pub fn next(self: *Self) ?[]const T` |
| `peek` | `pub fn peek(self: *const Self) ?[]const T` |
| `rest` | `pub fn rest(self: Self) []const T` |
| `reset` | `pub fn reset(self: *Self) void` |
| `SplitBackwardsIterator` | `pub fn SplitBackwardsIterator(comptime T: type, comptime delimiter_type: DelimiterType) type` |
| `first` | `pub fn first(self: *Self) []const T` |
| `next` | `pub fn next(self: *Self) ?[]const T` |
| `rest` | `pub fn rest(self: Self) []const T` |
| `reset` | `pub fn reset(self: *Self) void` |
| `join` | `pub fn join(allocator: Allocator, separator: []const u8, slices: []const []const u8) Allocator.Error![]u8` |
| `joinZ` | `pub fn joinZ(allocator: Allocator, separator: []const u8, slices: []const []const u8) Allocator.Error![:0]u8` |
| `concat` | `pub fn concat(allocator: Allocator, comptime T: type, slices: []const []const T) Allocator.Error![]T` |
| `concatWithSentinel` | `pub fn concatWithSentinel(allocator: Allocator, comptime T: type, slices: []const []const T, comptime s: T) Allocator.Error![:s]T` |
| `concatMaybeSentinel` | `pub fn concatMaybeSentinel(allocator: Allocator, comptime T: type, slices: []const []const T, comptime s: ?T) Allocator.Error![]T` |
| `min` | `pub fn min(comptime T: type, slice: []const T) T` |
| `max` | `pub fn max(comptime T: type, slice: []const T) T` |
| `minMax` | `pub fn minMax(comptime T: type, slice: []const T) struct` |
| `findMin` | `pub fn findMin(comptime T: type, slice: []const T) usize` |
| `findMax` | `pub fn findMax(comptime T: type, slice: []const T) usize` |
| `findMinMax` | `pub fn findMinMax(comptime T: type, slice: []const T) struct` |
| `swap` | `pub fn swap(comptime T: type, noalias a: *T, noalias b: *T) void` |
| `reverse` | `pub fn reverse(comptime T: type, items: []T) void` |
| `ReverseIterator` | `pub fn ReverseIterator(comptime T: type) type` |
| `next` | `pub fn next(self: *@This()) ?Element` |
| `nextPtr` | `pub fn nextPtr(self: *@This()) ?ElementPointer` |
| `reverseIterator` | `pub fn reverseIterator(slice: anytype) ReverseIterator(@TypeOf(slice))` |
| `rotate` | `pub fn rotate(comptime T: type, items: []T, amount: usize) void` |
| `replace` | `pub fn replace(comptime T: type, input: []const T, needle: []const T, replacement: []const T, output: []T) usize` |
| `replaceScalar` | `pub fn replaceScalar(comptime T: type, slice: []T, match: T, replacement: T) void` |
| `collapseRepeatsLen` | `pub fn collapseRepeatsLen(comptime T: type, slice: []T, elem: T) usize` |
| `collapseRepeats` | `pub fn collapseRepeats(comptime T: type, slice: []T, elem: T) []T` |
| `replacementSize` | `pub fn replacementSize(comptime T: type, input: []const T, needle: []const T, replacement: []const T) usize` |
| `replaceOwned` | `pub fn replaceOwned(comptime T: type, allocator: Allocator, input: []const T, needle: []const T, replacement: []const T) Allocator.Error![]T` |
| `littleToNative` | `pub fn littleToNative(comptime T: type, x: T) T` |
| `bigToNative` | `pub fn bigToNative(comptime T: type, x: T) T` |
| `toNative` | `pub fn toNative(comptime T: type, x: T, endianness_of_x: Endian) T` |
| `nativeTo` | `pub fn nativeTo(comptime T: type, x: T, desired_endianness: Endian) T` |
| `nativeToLittle` | `pub fn nativeToLittle(comptime T: type, x: T) T` |
| `nativeToBig` | `pub fn nativeToBig(comptime T: type, x: T) T` |
| `alignPointerOffset` | `pub fn alignPointerOffset(ptr: anytype, align_to: usize) ?usize` |
| `alignPointer` | `pub fn alignPointer(ptr: anytype, align_to: usize) ?@TypeOf(ptr)` |
| `asBytes` | `pub fn asBytes(ptr: anytype) AsBytesReturnType(@TypeOf(ptr))` |
| `toBytes` | `pub fn toBytes(value: anytype) [@sizeOf(@TypeOf(value))]u8` |
| `bytesAsValue` | `pub fn bytesAsValue(comptime T: type, bytes: anytype) BytesAsValueReturnType(T, @TypeOf(bytes))` |
| `bytesToValue` | `pub fn bytesToValue(comptime T: type, bytes: anytype) T` |
| `bytesAsSlice` | `pub fn bytesAsSlice(comptime T: type, bytes: anytype) BytesAsSliceReturnType(T, @TypeOf(bytes))` |
| `sliceAsBytes` | `pub fn sliceAsBytes(slice: anytype) SliceAsBytesReturnType(@TypeOf(slice))` |
| `absorbSentinel` | `pub fn absorbSentinel(slice: anytype) AbsorbSentinel(@TypeOf(slice))` |
| `alignForwardAnyAlign` | `pub fn alignForwardAnyAlign(comptime T: type, addr: T, alignment: T) T` |
| `alignForward` | `pub fn alignForward(comptime T: type, addr: T, alignment: T) T` |
| `alignForwardLog2` | `pub fn alignForwardLog2(addr: usize, log2_alignment: u8) usize` |
| `doNotOptimizeAway` | `pub fn doNotOptimizeAway(val: anytype) void` |
| `alignBackwardAnyAlign` | `pub fn alignBackwardAnyAlign(comptime T: type, addr: T, alignment: T) T` |
| `alignBackward` | `pub fn alignBackward(comptime T: type, addr: T, alignment: T) T` |
| `isValidAlign` | `pub fn isValidAlign(alignment: usize) bool` |
| `isValidAlignGeneric` | `pub fn isValidAlignGeneric(comptime T: type, alignment: T) bool` |
| `isAlignedAnyAlign` | `pub fn isAlignedAnyAlign(i: usize, alignment: usize) bool` |
| `isAlignedLog2` | `pub fn isAlignedLog2(addr: usize, log2_alignment: u8) bool` |
| `isAligned` | `pub fn isAligned(addr: usize, alignment: usize) bool` |
| `isAlignedGeneric` | `pub fn isAlignedGeneric(comptime T: type, addr: T, alignment: T) bool` |
| `alignInBytes` | `pub fn alignInBytes(bytes: []u8, comptime new_alignment: usize) ?[]align(new_alignment) u8` |
| `alignInSlice` | `pub fn alignInSlice(slice: anytype, comptime new_alignment: usize) ?AlignedSlice(@TypeOf(slice), new_alignment)` |
| `print` | `pub fn print(buffer: []u8, comptime format: []const u8, args: anytype) PrintError![]u8` |
| `printSentinel` | `pub fn printSentinel( buffer: []u8, comptime format: []const u8, args: anytype, comptime sentinel: u8, ) PrintError![:sentinel]u8` |

## mem / Allocator

| Function | Signature |
|----------|-----------|
| `noAlloc` | `pub fn noAlloc( self: *anyopaque, len: usize, alignment: Alignment, ret_addr: usize, ) ?[*]u8` |
| `noResize` | `pub fn noResize( self: *anyopaque, memory: []u8, alignment: Alignment, new_len: usize, ret_addr: usize, ) bool` |
| `noRemap` | `pub fn noRemap( self: *anyopaque, memory: []u8, alignment: Alignment, new_len: usize, ret_addr: usize, ) ?[*]u8` |
| `noFree` | `pub fn noFree( self: *anyopaque, memory: []u8, alignment: Alignment, ret_addr: usize, ) void` |
| `rawAlloc` | `pub inline fn rawAlloc(a: Allocator, len: usize, alignment: Alignment, ret_addr: usize) ?[*]u8` |
| `rawResize` | `pub inline fn rawResize(a: Allocator, memory: []u8, alignment: Alignment, new_len: usize, ret_addr: usize) bool` |
| `rawRemap` | `pub inline fn rawRemap(a: Allocator, memory: []u8, alignment: Alignment, new_len: usize, ret_addr: usize) ?[*]u8` |
| `rawFree` | `pub inline fn rawFree(a: Allocator, memory: []u8, alignment: Alignment, ret_addr: usize) void` |
| `create` | `pub fn create(a: Allocator, comptime T: type) Error!*T` |
| `alignedCreate` | `pub fn alignedCreate( self: Allocator, comptime T: type, /// null means naturally aligned comptime alignment: ?Alignment, ) Error!*align(if (alignment) |a| a.toByteUnits() else @alignOf(T)) T` |
| `createAdvancedWithRetAddr` | `pub inline fn createAdvancedWithRetAddr( self: Allocator, comptime T: type, /// null means naturally aligned comptime alignment: ?Alignment, return_address: usize, ) Error!*align(if (alignment) |a| a.toByteUnits() else @alignOf(T)) T` |
| `destroy` | `pub fn destroy(self: Allocator, ptr: anytype) void` |
| `alloc` | `pub fn alloc(self: Allocator, comptime T: type, n: usize) Error![]T` |
| `allocWithOptions` | `pub fn allocWithOptions( self: Allocator, comptime Elem: type, n: usize, /// null means naturally aligned comptime optional_alignment: ?Alignment, comptime optional_sentinel: ?Elem, ) Error!AllocWithOptionsPayload(Elem, optional_alignment, optional_sentinel)` |
| `allocWithOptionsRetAddr` | `pub fn allocWithOptionsRetAddr( self: Allocator, comptime Elem: type, n: usize, /// null means naturally aligned comptime optional_alignment: ?Alignment, comptime optional_sentinel: ?Elem, return_address: usize, ) Error!AllocWithOptionsPayload(Elem, optional_alignment, optional_sentinel)` |
| `allocSentinel` | `pub fn allocSentinel( self: Allocator, comptime Elem: type, n: usize, comptime sentinel: Elem, ) Error![:sentinel]Elem` |
| `alignedAlloc` | `pub fn alignedAlloc( self: Allocator, comptime T: type, /// null means naturally aligned comptime alignment: ?Alignment, n: usize, ) Error![]align(if (alignment) |a| a.toByteUnits() else @alignOf(T)) T` |
| `allocAdvancedWithRetAddr` | `pub inline fn allocAdvancedWithRetAddr( allocator: Allocator, comptime T: type, /// null means naturally aligned comptime alignment: ?Alignment, n: usize, return_address: usize, ) Error![]align(if (alignment) |a| a.toByteUnits() else @alignOf(T)) T` |
| `allocBytesAligned` | `pub fn allocBytesAligned( self: Allocator, comptime alignment: Alignment, byte_count: usize, return_address: usize, ) Error![*]align(alignment.toByteUnits()) u8` |
| `resize` | `pub fn resize(self: Allocator, allocation: anytype, new_len: usize) bool` |
| `remap` | `pub fn remap(self: Allocator, allocation: anytype, new_len: usize) ?Slice(AbsorbSentinel(@TypeOf(allocation)))` |
| `realloc` | `pub fn realloc(self: Allocator, old_mem: anytype, new_n: usize) Error!Slice(AbsorbSentinel(@TypeOf(old_mem)))` |
| `reallocAdvanced` | `pub fn reallocAdvanced( self: Allocator, old_mem: anytype, new_n: usize, return_address: usize, ) Error!Slice(AbsorbSentinel(@TypeOf(old_mem)))` |
| `free` | `pub fn free(self: Allocator, memory: anytype) void` |
| `dupe` | `pub fn dupe(allocator: Allocator, comptime T: type, m: []const T) Error![]T` |
| `dupeSentinel` | `pub fn dupeSentinel( allocator: Allocator, comptime T: type, m: []const T, comptime sentinel: T, ) Error![:sentinel]T` |
| `print` | `pub fn print(a: Allocator, comptime format: []const u8, args: anytype) Error![]u8` |
| `printSentinel` | `pub fn printSentinel( a: Allocator, comptime format: []const u8, args: anytype, comptime sentinel: u8, ) Allocator.Error![:sentinel]u8` |

## meta

| Function | Signature |
|----------|-----------|
| `stringToEnum` | `pub fn stringToEnum(comptime T: type, tag_name: []const u8) ?T` |
| `alignment` | `pub fn alignment(comptime T: type) comptime_int` |
| `Child` | `pub fn Child(comptime T: type) type` |
| `Elem` | `pub fn Elem(comptime T: type) type` |
| `sentinel` | `pub inline fn sentinel(comptime T: type) ?Elem(T)` |
| `Sentinel` | `pub fn Sentinel(comptime T: type, comptime sentinel_val: Elem(T)) type` |
| `containerLayout` | `pub fn containerLayout(comptime T: type) Type.ContainerLayout` |
| `declarations` | `pub fn declarations(comptime T: type) []const [:0]const u8` |
| `a` | `pub fn a() void` |
| `a` | `pub fn a() void` |
| `a` | `pub fn a() void` |
| `a` | `pub fn a() void` |
| `fieldInfo` | `pub fn fieldInfo(comptime T: type, comptime field: FieldEnum(T)) switch (@typeInfo(T))` |
| `fieldNames` | `pub fn fieldNames(comptime T: type) []const [:0]const u8` |
| `fieldTypes` | `pub fn fieldTypes(comptime T: type) []const type` |
| `tags` | `pub fn tags(comptime T: type) *const [fieldNames(T).len]T` |
| `FieldEnum` | `pub fn FieldEnum(comptime T: type) type` |
| `DeclEnum` | `pub fn DeclEnum(comptime T: type) type` |
| `BareUnion` | `pub fn BareUnion(comptime T: type) type` |
| `BackingInt` | `pub fn BackingInt(comptime T: type) type` |
| `Tag` | `pub fn Tag(comptime T: type) type` |
| `activeTag` | `pub fn activeTag(u: anytype) Tag(@TypeOf(u))` |
| `eql` | `pub fn eql(a: anytype, b: @TypeOf(a)) bool` |
| `fieldIndex` | `pub fn fieldIndex(comptime T: type, comptime name: []const u8) ?comptime_int` |
| `Float` | `pub fn Float(comptime bit_count: u8) type` |
| `ArgsTuple` | `pub fn ArgsTuple(comptime Function: type) type` |
| `isError` | `pub fn isError(error_union: anytype) bool` |
| `hasFn` | `pub inline fn hasFn(comptime T: type, comptime name: []const u8) bool` |
| `foo` | `pub fn foo() void` |
| `hasMethod` | `pub inline fn hasMethod(comptime T: type, comptime name: []const u8) bool` |
| `foo` | `pub fn foo() void` |
| `foo` | `pub fn foo() void` |
| `hasUniqueRepresentation` | `pub inline fn hasUniqueRepresentation(comptime T: type) bool` |
| `Slice` | `pub fn Slice(comptime Pointer: type) type` |
| `AbsorbSentinel` | `pub fn AbsorbSentinel(comptime Pointer: type) type` |
| `Const` | `pub fn Const(T: type) type` |
| `Mutable` | `pub fn Mutable(T: type) type` |

## meta / trailer_flags

| Function | Signature |
|----------|-----------|
| `TrailerFlags` | `pub fn TrailerFlags(comptime Fields: type) type` |
| `has` | `pub fn has(self: Self, comptime field: FieldEnum) bool` |
| `get` | `pub fn get(self: Self, p: [*]align(@alignOf(Fields)) const u8, comptime field: FieldEnum) ?Field(field)` |
| `setFlag` | `pub fn setFlag(self: *Self, comptime field: FieldEnum) void` |
| `init` | `pub fn init(fields: ActiveFields) Self` |
| `setMany` | `pub fn setMany(self: Self, p: [*]align(@alignOf(Fields)) u8, fields: FieldValues) void` |
| `set` | `pub fn set( self: Self, p: [*]align(@alignOf(Fields)) u8, comptime field: FieldEnum, value: Field(field), ) void` |
| `ptr` | `pub fn ptr(self: Self, p: [*]align(@alignOf(Fields)) u8, comptime field: FieldEnum) *Field(field)` |
| `ptrConst` | `pub fn ptrConst(self: Self, p: [*]align(@alignOf(Fields)) const u8, comptime field: FieldEnum) *const Field(field)` |
| `offset` | `pub fn offset(self: Self, comptime field: FieldEnum) usize` |
| `Field` | `pub fn Field(comptime field: FieldEnum) type` |
| `sizeInBytes` | `pub fn sizeInBytes(self: Self) usize` |

## multi_array_list

| Function | Signature |
|----------|-----------|
| `MultiArrayList` | `pub fn MultiArrayList(comptime T: type) type` |
| `initCapacity` | `pub fn initCapacity(gpa: Allocator, num: usize) Allocator.Error!Self` |
| `fromT` | `pub fn fromT(outer: T) @This()` |
| `toT` | `pub fn toT(tag: Tag, bare: Bare) T` |
| `items` | `pub fn items(self: Slice, comptime field: Field) []FieldType(field)` |
| `set` | `pub fn set(self: *Slice, index: usize, elem: T) void` |
| `get` | `pub fn get(self: Slice, index: usize) T` |
| `swap` | `pub fn swap(self: Slice, a: usize, b: usize) void` |
| `toMultiArrayList` | `pub fn toMultiArrayList(self: Slice) Self` |
| `deinit` | `pub fn deinit(self: *Slice, gpa: Allocator) void` |
| `subslice` | `pub fn subslice(s: Slice, off: usize, len: usize) Slice` |
| `lockPointers` | `pub fn lockPointers(self: *Slice) void` |
| `unlockPointers` | `pub fn unlockPointers(self: *Slice) void` |
| `deinit` | `pub fn deinit(self: *Self, gpa: Allocator) void` |
| `lockPointers` | `pub fn lockPointers(self: *Self) void` |
| `unlockPointers` | `pub fn unlockPointers(self: *Self) void` |
| `toOwnedSlice` | `pub fn toOwnedSlice(self: *Self) Slice` |
| `slice` | `pub fn slice(self: Self) Slice` |
| `items` | `pub fn items(self: Self, comptime field: Field) []FieldType(field)` |
| `set` | `pub fn set(self: *Self, index: usize, elem: T) void` |
| `get` | `pub fn get(self: Self, index: usize) T` |
| `swap` | `pub fn swap(self: Self, a: usize, b: usize) void` |
| `append` | `pub fn append(self: *Self, gpa: Allocator, elem: T) Allocator.Error!void` |
| `appendAssumeCapacity` | `pub fn appendAssumeCapacity(self: *Self, elem: T) void` |
| `appendBounded` | `pub fn appendBounded(self: *Self, elem: T) error` |
| `addOne` | `pub fn addOne(self: *Self, gpa: Allocator) Allocator.Error!usize` |
| `addOneAssumeCapacity` | `pub fn addOneAssumeCapacity(self: *Self) usize` |
| `addOneBounded` | `pub fn addOneBounded(self: *Self) error` |
| `pop` | `pub fn pop(self: *Self) ?T` |
| `insert` | `pub fn insert(self: *Self, gpa: Allocator, index: usize, elem: T) !void` |
| `insertAssumeCapacity` | `pub fn insertAssumeCapacity(self: *Self, index: usize, elem: T) void` |
| `insertBounded` | `pub fn insertBounded(self: *Self, index: usize, elem: T) error` |
| `swapRemove` | `pub fn swapRemove(self: *Self, index: usize) void` |
| `orderedRemove` | `pub fn orderedRemove(self: *Self, index: usize) void` |
| `orderedRemoveMany` | `pub fn orderedRemoveMany(self: *Self, sorted_indexes: []const usize) void` |
| `resize` | `pub fn resize(self: *Self, gpa: Allocator, new_len: usize) Allocator.Error!void` |
| `shrinkAndFree` | `pub fn shrinkAndFree(self: *Self, gpa: Allocator, new_len: usize) void` |
| `clearAndFree` | `pub fn clearAndFree(self: *Self, gpa: Allocator) void` |
| `shrinkRetainingCapacity` | `pub fn shrinkRetainingCapacity(self: *Self, new_len: usize) void` |
| `clearRetainingCapacity` | `pub fn clearRetainingCapacity(self: *Self) void` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(self: *Self, gpa: Allocator, new_capacity: usize) Allocator.Error!void` |
| `growCapacity` | `pub fn growCapacity(minimum: usize) usize` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity(self: *Self, gpa: Allocator, additional_count: usize) Allocator.Error!void` |
| `setCapacity` | `pub fn setCapacity(self: *Self, gpa: Allocator, new_capacity: usize) Allocator.Error!void` |
| `clone` | `pub fn clone(self: Self, gpa: Allocator) Allocator.Error!Self` |
| `swap` | `pub fn swap(sc: @This(), a_index: usize, b_index: usize) void` |
| `lessThan` | `pub fn lessThan(sc: @This(), a_index: usize, b_index: usize) bool` |
| `sort` | `pub fn sort(self: Self, ctx: anytype) void` |
| `sortSpan` | `pub fn sortSpan(self: Self, a: usize, b: usize, ctx: anytype) void` |
| `sortUnstable` | `pub fn sortUnstable(self: Self, ctx: anytype) void` |
| `sortSpanUnstable` | `pub fn sortSpanUnstable(self: Self, a: usize, b: usize, ctx: anytype) void` |
| `capacityInBytes` | `pub fn capacityInBytes(capacity: usize) usize` |
| `FieldType` | `pub fn FieldType(comptime field: Field) type` |

## os

| Function | Signature |
|----------|-----------|
| `targetRequiresLibC` | `pub fn targetRequiresLibC(target: *const std.Target) bool` |
| `requiresLibC` | `pub fn requiresLibC() bool` |

## os / emscripten

| Function | Signature |
|----------|-----------|
| `CPU_COUNT` | `pub fn CPU_COUNT(set: cpu_set_t) cpu_count_t` |
| `EXITSTATUS` | `pub fn EXITSTATUS(s: u32) u8` |
| `TERMSIG` | `pub fn TERMSIG(s: u32) SIG` |
| `STOPSIG` | `pub fn STOPSIG(s: u32) SIG` |
| `IFEXITED` | `pub fn IFEXITED(s: u32) bool` |
| `IFSTOPPED` | `pub fn IFSTOPPED(s: u32) bool` |
| `IFSIGNALED` | `pub fn IFSIGNALED(s: u32) bool` |
| `ISREG` | `pub fn ISREG(m: mode_t) bool` |
| `ISDIR` | `pub fn ISDIR(m: mode_t) bool` |
| `ISCHR` | `pub fn ISCHR(m: mode_t) bool` |
| `ISBLK` | `pub fn ISBLK(m: mode_t) bool` |
| `ISFIFO` | `pub fn ISFIFO(m: mode_t) bool` |
| `ISLNK` | `pub fn ISLNK(m: mode_t) bool` |
| `ISSOCK` | `pub fn ISSOCK(m: mode_t) bool` |
| `sigemptyset` | `pub fn sigemptyset() sigset_t` |
| `atime` | `pub fn atime(self: @This()) timespec` |
| `mtime` | `pub fn mtime(self: @This()) timespec` |
| `ctime` | `pub fn ctime(self: @This()) timespec` |

## os / linux

| Function | Signature |
|----------|-----------|
| `clone` | `pub fn clone( func: *const fn (arg: usize) callconv(.c) u8, stack: usize, flags: u32, arg: usize, ptid: ?*pid_t, tp: usize, // aka tls ctid: ?*pid_t, ) usize` |
| `getauxval` | `pub fn getauxval(index: usize) usize` |
| `errno` | `pub fn errno(r: anytype) E` |
| `brk` | `pub fn brk(addr: usize) usize` |
| `dup` | `pub fn dup(old: fd_t) usize` |
| `dup2` | `pub fn dup2(old: fd_t, new: fd_t) usize` |
| `dup3` | `pub fn dup3(old: fd_t, new: fd_t, flags: u32) usize` |
| `chdir` | `pub fn chdir(path: [*:0]const u8) usize` |
| `fchdir` | `pub fn fchdir(fd: fd_t) usize` |
| `chroot` | `pub fn chroot(path: [*:0]const u8) usize` |
| `execve` | `pub fn execve(path: [*:0]const u8, argv: [*:null]const ?[*:0]const u8, envp: [*:null]const ?[*:0]const u8) usize` |
| `execveat` | `pub fn execveat(dirfd: fd_t, path: [*:0]const u8, argv: [*:null]const ?[*:0]const u8, envp: [*:null]const ?[*:0]const u8, flags: EXECVEAT) usize` |
| `fork` | `pub fn fork() usize` |
| `futimens` | `pub fn futimens(fd: fd_t, times: ?*const [2]timespec) usize` |
| `utimensat` | `pub fn utimensat(dirfd: fd_t, path: ?[*:0]const u8, times: ?*const [2]timespec, flags: u32) usize` |
| `fallocate` | `pub fn fallocate(fd: fd_t, mode: mode_t, offset: off_t, length: off_t) usize` |
| `futex` | `pub fn futex(uaddr: *const anyopaque, futex_op: FUTEX_OP, val: u32, val2timeout: futex_param4, uaddr2: ?*const anyopaque, val3: u32) usize` |
| `futex_3arg` | `pub fn futex_3arg(uaddr: *const anyopaque, futex_op: FUTEX_OP, val: u32) usize` |
| `futex_4arg` | `pub fn futex_4arg(uaddr: *const anyopaque, futex_op: FUTEX_OP, val: u32, timeout: ?*const timespec) usize` |
| `futex2_waitv` | `pub fn futex2_waitv( futexes: [*]const futex2_waitone, /// Length of `futexes`. Max of FUTEX2_WAITONE_MAX. nr_futexes: u32, flags: FUTEX2_FLAGS_WAITV, /// Optional absolute timeout. Always 64-bit, even on 32-bit platforms. timeout: ?*const kernel_timespec, /// Clock to be used for the timeout, realtime or monotonic. clockid: clockid_t, ) usize` |
| `futex2_wait` | `pub fn futex2_wait( /// Address of the futex to wait on. uaddr: *const anyopaque, /// Value of `uaddr`. val: usize, /// Bitmask to match against incoming wakeup masks. Must not be zero. mask: usize, flags: FUTEX2_FLAGS, /// Optional absolute timeout. Always 64-bit, even on 32-bit platforms. timeout: ?*const kernel_timespec, /// Clock to be used for the timeout, realtime or monotonic. clockid: clockid_t, ) usize` |
| `futex2_wake` | `pub fn futex2_wake( /// Futex to wake uaddr: *const anyopaque, /// Bitmask to match against waiters. mask: usize, /// Maximum number of waiters on the futex to wake. nr_wake: i32, flags: FUTEX2_FLAGS, ) usize` |
| `futex2_requeue` | `pub fn futex2_requeue( /// The source and destination futexes. Must be a 2-element array. waiters: [*]const futex2_waitone, /// Currently unused. flags: FUTEX2_FLAGS_REQUEUE, /// Maximum number of waiters to wake on the source futex. nr_wake: i32, /// Maximum number of waiters to transfer to the destination futex. nr_requeue: i32, ) usize` |
| `getcwd` | `pub fn getcwd(buf: [*]u8, size: usize) usize` |
| `getdents` | `pub fn getdents(fd: fd_t, dirp: [*]u8, len: c_uint) usize` |
| `getdents64` | `pub fn getdents64(fd: fd_t, dirp: [*]u8, len: c_uint) usize` |
| `inotify_init1` | `pub fn inotify_init1(flags: u32) usize` |
| `inotify_add_watch` | `pub fn inotify_add_watch(fd: fd_t, pathname: [*:0]const u8, mask: u32) usize` |
| `inotify_rm_watch` | `pub fn inotify_rm_watch(fd: fd_t, wd: fd_t) usize` |
| `fanotify_init` | `pub fn fanotify_init(flags: fanotify.InitFlags, event_f_flags: u32) usize` |
| `fanotify_mark` | `pub fn fanotify_mark( fd: fd_t, flags: fanotify.MarkFlags, mask: fanotify.MarkMask, dirfd: fd_t, pathname: ?[*:0]const u8, ) usize` |
| `name_to_handle_at` | `pub fn name_to_handle_at( dirfd: fd_t, pathname: [*:0]const u8, handle: *file_handle, mount_id: *i32, flags: u32, ) usize` |
| `readlink` | `pub fn readlink(noalias path: [*:0]const u8, noalias buf_ptr: [*]u8, buf_len: usize) usize` |
| `readlinkat` | `pub fn readlinkat(dirfd: fd_t, noalias path: [*:0]const u8, noalias buf_ptr: [*]u8, buf_len: usize) usize` |
| `mkdir` | `pub fn mkdir(path: [*:0]const u8, mode: mode_t) usize` |
| `mkdirat` | `pub fn mkdirat(dirfd: fd_t, path: [*:0]const u8, mode: mode_t) usize` |
| `mknod` | `pub fn mknod(path: [*:0]const u8, mode: mode_t, dev: dev_t) usize` |
| `mknodat` | `pub fn mknodat(dirfd: fd_t, path: [*:0]const u8, mode: mode_t, dev: dev_t) usize` |
| `mount` | `pub fn mount(special: ?[*:0]const u8, dir: [*:0]const u8, fstype: ?[*:0]const u8, flags: u32, data: usize) usize` |
| `umount` | `pub fn umount(special: [*:0]const u8) usize` |
| `umount2` | `pub fn umount2(special: [*:0]const u8, flags: u32) usize` |
| `move_mount` | `pub fn move_mount(from_dirfd: fd_t, from_path: [*:0]const u8, to_dirfd: fd_t, to_path: [*:0]const u8, flags: MOVE_MOUNT) usize` |
| `mount_setattr` | `pub fn mount_setattr(dirfd: fd_t, path: [*:0]const u8, flags: MOUNT_ATTR) usize` |
| `fsopen` | `pub fn fsopen(fsname: [*:0]const u8, flags: FSOPEN) usize` |
| `fsconfig` | `pub fn fsconfig(fd: fd_t, cmd: FSCONFIG_CMD, key: ?[*:0]const u8, value: ?[*:0]const u8, aux: u32) usize` |
| `fsmount` | `pub fn fsmount(fsfd: fd_t, flags: FSMOUNT, attr_flags: MOUNT_ATTR) usize` |
| `fspick` | `pub fn fspick(dirfd: fd_t, path: [*:0]const u8, flags: FSPICK) usize` |
| `pivot_root` | `pub fn pivot_root(new_root: [*:0]const u8, put_old: [*:0]const u8) usize` |
| `mmap` | `pub fn mmap(address: ?[*]u8, length: usize, prot: PROT, flags: MAP, fd: fd_t, offset: off_t) usize` |
| `mprotect` | `pub fn mprotect(address: [*]const u8, length: usize, protection: PROT) usize` |
| `mremap` | `pub fn mremap(old_addr: ?[*]const u8, old_len: usize, new_len: usize, flags: MREMAP, new_addr: ?[*]const u8) usize` |
| `mseal` | `pub fn mseal(address: [*]const u8, length: usize, flags: usize) usize` |
| `msync` | `pub fn msync(address: [*]const u8, length: usize, flags: i32) usize` |
| `munmap` | `pub fn munmap(address: [*]const u8, length: usize) usize` |
| `mlock` | `pub fn mlock(address: [*]const u8, length: usize) usize` |
| `munlock` | `pub fn munlock(address: [*]const u8, length: usize) usize` |
| `mlock2` | `pub fn mlock2(address: [*]const u8, length: usize, flags: MLOCK) usize` |
| `mlockall` | `pub fn mlockall(flags: MCL) usize` |
| `munlockall` | `pub fn munlockall() usize` |
| `poll` | `pub fn poll(fds: [*]pollfd, n: nfds_t, timeout: i32) usize` |
| `ppoll` | `pub fn ppoll(fds: [*]pollfd, n: nfds_t, timeout: ?*timespec, sigmask: ?*const sigset_t) usize` |
| `read` | `pub fn read(fd: fd_t, buf: [*]u8, count: usize) usize` |
| `pread` | `pub fn pread(fd: fd_t, buf: [*]u8, count: usize, offset: off_t) usize` |
| `readv` | `pub fn readv(fd: fd_t, iov: [*]const iovec, count: usize) usize` |
| `preadv` | `pub fn preadv(fd: fd_t, iov: [*]const iovec, count: usize, offset: off_t) usize` |
| `preadv2` | `pub fn preadv2(fd: fd_t, iov: [*]const iovec, count: usize, offset: off_t, flags: kernel_rwf) usize` |
| `write` | `pub fn write(fd: fd_t, buf: [*]const u8, count: usize) usize` |
| `pwrite` | `pub fn pwrite(fd: fd_t, buf: [*]const u8, count: usize, offset: off_t) usize` |
| `writev` | `pub fn writev(fd: fd_t, iov: [*]const iovec_const, count: usize) usize` |
| `pwritev` | `pub fn pwritev(fd: fd_t, iov: [*]const iovec_const, count: usize, offset: off_t) usize` |
| `pwritev2` | `pub fn pwritev2(fd: fd_t, iov: [*]const iovec_const, count: usize, offset: off_t, flags: kernel_rwf) usize` |
| `rmdir` | `pub fn rmdir(path: [*:0]const u8) usize` |
| `symlink` | `pub fn symlink(existing: [*:0]const u8, new: [*:0]const u8) usize` |
| `symlinkat` | `pub fn symlinkat(existing: [*:0]const u8, newfd: fd_t, newpath: [*:0]const u8) usize` |
| `access` | `pub fn access(path: [*:0]const u8, mode: mode_t) usize` |
| `faccessat` | `pub fn faccessat(dirfd: fd_t, path: [*:0]const u8, mode: mode_t, flags: u32) usize` |
| `acct` | `pub fn acct(path: [*:0]const u8) usize` |
| `pipe` | `pub fn pipe(fd: *[2]fd_t) usize` |
| `pipe2` | `pub fn pipe2(fd: *[2]fd_t, flags: O) usize` |
| `ftruncate` | `pub fn ftruncate(fd: fd_t, length: off_t) usize` |
| `rename` | `pub fn rename(old: [*:0]const u8, new: [*:0]const u8) usize` |
| `renameat` | `pub fn renameat(oldfd: fd_t, oldpath: [*:0]const u8, newfd: fd_t, newpath: [*:0]const u8) usize` |
| `renameat2` | `pub fn renameat2(oldfd: fd_t, oldpath: [*:0]const u8, newfd: fd_t, newpath: [*:0]const u8, flags: RENAME) usize` |
| `open` | `pub fn open(path: [*:0]const u8, flags: O, perm: mode_t) usize` |
| `create` | `pub fn create(path: [*:0]const u8, perm: mode_t) usize` |
| `openat` | `pub fn openat(dirfd: fd_t, path: [*:0]const u8, flags: O, mode: mode_t) usize` |
| `clone5` | `pub fn clone5(flags: usize, child_stack_ptr: usize, parent_tid: *pid_t, child_tid: *pid_t, newtls: usize) usize` |
| `clone2` | `pub fn clone2(flags: u32, child_stack_ptr: usize) usize` |
| `set_tid_address` | `pub fn set_tid_address(tidptr: ?*pid_t) pid_t` |
| `close` | `pub fn close(fd: fd_t) usize` |
| `close_range` | `pub fn close_range(first: fd_t, last: fd_t, flags: CLOSE_RANGE) usize` |
| `fchmod` | `pub fn fchmod(fd: fd_t, mode: mode_t) usize` |
| `chmod` | `pub fn chmod(path: [*:0]const u8, mode: mode_t) usize` |
| `fchown` | `pub fn fchown(fd: fd_t, owner: uid_t, group: gid_t) usize` |
| `fchownat` | `pub fn fchownat(fd: fd_t, path: [*:0]const u8, owner: uid_t, group: gid_t, flags: u32) usize` |
| `chown` | `pub fn chown(path: [*:0]const u8, owner: uid_t, group: gid_t) usize` |
| `lchown` | `pub fn lchown(path: [*:0]const u8, owner: uid_t, group: gid_t) usize` |
| `fchmodat` | `pub fn fchmodat(fd: fd_t, path: [*:0]const u8, mode: mode_t) usize` |
| `fchmodat2` | `pub fn fchmodat2(fd: fd_t, path: [*:0]const u8, mode: mode_t, flags: u32) usize` |
| `llseek` | `pub fn llseek(fd: fd_t, offset: off_t, result: ?*off_t, whence: u32) u32` |
| `lseek` | `pub fn lseek(fd: fd_t, offset: off_t, whence: u32) u64` |
| `exit` | `pub fn exit(status: i32) noreturn` |
| `exit_group` | `pub fn exit_group(status: i32) noreturn` |
| `reboot` | `pub fn reboot(magic: LINUX_REBOOT.MAGIC1, magic2: LINUX_REBOOT.MAGIC2, cmd: LINUX_REBOOT.CMD, arg: ?*const anyopaque) usize` |
| `getrandom` | `pub fn getrandom(buf: [*]u8, count: usize, flags: u32) usize` |
| `kill` | `pub fn kill(pid: pid_t, sig: SIG) usize` |
| `tkill` | `pub fn tkill(tid: pid_t, sig: SIG) usize` |
| `tgkill` | `pub fn tgkill(tgid: pid_t, tid: pid_t, sig: SIG) usize` |
| `link` | `pub fn link(oldpath: [*:0]const u8, newpath: [*:0]const u8) usize` |
| `linkat` | `pub fn linkat(oldfd: fd_t, oldpath: [*:0]const u8, newfd: fd_t, newpath: [*:0]const u8, flags: u32) usize` |
| `unlink` | `pub fn unlink(path: [*:0]const u8) usize` |
| `unlinkat` | `pub fn unlinkat(dirfd: fd_t, path: [*:0]const u8, flags: u32) usize` |
| `waitpid` | `pub fn waitpid(pid: pid_t, status: *i32, flags: u32) usize` |
| `wait4` | `pub fn wait4(pid: pid_t, status: *i32, flags: u32, usage: ?*rusage) usize` |
| `waitid` | `pub fn waitid(id_type: P, id: pid_t, infop: *siginfo_t, flags: u32, usage: ?*rusage) usize` |
| `fcntl` | `pub fn fcntl(fd: fd_t, cmd: i32, arg: usize) usize` |
| `flock` | `pub fn flock(fd: fd_t, operation: i32) usize` |
| `clock_gettime` | `pub fn clock_gettime(clk_id: clockid_t, tp: *timespec) usize` |
| `clock_getres` | `pub fn clock_getres(clk_id: clockid_t, tp: *timespec) usize` |
| `clock_settime` | `pub fn clock_settime(clk_id: clockid_t, tp: *const timespec) usize` |
| `clock_nanosleep` | `pub fn clock_nanosleep(clockid: clockid_t, flags: TIMER, request: *const timespec, remain: ?*timespec) usize` |
| `gettimeofday` | `pub fn gettimeofday(tv: ?*timeval, tz: ?*timezone) usize` |
| `settimeofday` | `pub fn settimeofday(tv: *const timeval, tz: *const timezone) usize` |
| `nanosleep` | `pub fn nanosleep(req: *const timespec, rem: ?*timespec) usize` |
| `pause` | `pub fn pause() usize` |
| `setuid` | `pub fn setuid(uid: uid_t) usize` |
| `setgid` | `pub fn setgid(gid: gid_t) usize` |
| `setreuid` | `pub fn setreuid(ruid: uid_t, euid: uid_t) usize` |
| `setregid` | `pub fn setregid(rgid: gid_t, egid: gid_t) usize` |
| `getuid` | `pub fn getuid() uid_t` |
| `getgid` | `pub fn getgid() gid_t` |
| `geteuid` | `pub fn geteuid() uid_t` |
| `getegid` | `pub fn getegid() gid_t` |
| `seteuid` | `pub fn seteuid(euid: uid_t) usize` |
| `setegid` | `pub fn setegid(egid: gid_t) usize` |
| `getresuid` | `pub fn getresuid(ruid: *uid_t, euid: *uid_t, suid: *uid_t) usize` |
| `getresgid` | `pub fn getresgid(rgid: *gid_t, egid: *gid_t, sgid: *gid_t) usize` |
| `setresuid` | `pub fn setresuid(ruid: uid_t, euid: uid_t, suid: uid_t) usize` |
| `setresgid` | `pub fn setresgid(rgid: gid_t, egid: gid_t, sgid: gid_t) usize` |
| `setpgid` | `pub fn setpgid(pid: pid_t, pgid: pid_t) usize` |
| `getpgid` | `pub fn getpgid(pid: pid_t) usize` |
| `getgroups` | `pub fn getgroups(size: usize, list: ?[*]gid_t) usize` |
| `setgroups` | `pub fn setgroups(size: usize, list: [*]const gid_t) usize` |
| `setsid` | `pub fn setsid() usize` |
| `getsid` | `pub fn getsid(pid: pid_t) usize` |
| `getpid` | `pub fn getpid() pid_t` |
| `getppid` | `pub fn getppid() pid_t` |
| `gettid` | `pub fn gettid() pid_t` |
| `sigprocmask` | `pub fn sigprocmask(flags: u32, noalias set: ?*const sigset_t, noalias oldset: ?*sigset_t) usize` |
| `sigaction` | `pub fn sigaction(sig: SIG, noalias act: ?*const Sigaction, noalias oact: ?*Sigaction) usize` |
| `sigrtmin` | `pub fn sigrtmin() u8` |
| `sigrtmax` | `pub fn sigrtmax() u8` |
| `sigemptyset` | `pub fn sigemptyset() sigset_t` |
| `sigfillset` | `pub fn sigfillset() sigset_t` |
| `sigaddset` | `pub fn sigaddset(set: *sigset_t, sig: SIG) void` |
| `sigdelset` | `pub fn sigdelset(set: *sigset_t, sig: SIG) void` |
| `sigismember` | `pub fn sigismember(set: *const sigset_t, sig: SIG) bool` |
| `getsockname` | `pub fn getsockname(fd: fd_t, noalias addr: *sockaddr, noalias len: *socklen_t) usize` |
| `getpeername` | `pub fn getpeername(fd: fd_t, noalias addr: *sockaddr, noalias len: *socklen_t) usize` |
| `socket` | `pub fn socket(domain: u32, socket_type: u32, protocol: u32) usize` |
| `setsockopt` | `pub fn setsockopt(fd: fd_t, level: i32, optname: u32, optval: [*]const u8, optlen: socklen_t) usize` |
| `getsockopt` | `pub fn getsockopt(fd: fd_t, level: i32, optname: u32, noalias optval: [*]u8, noalias optlen: *socklen_t) usize` |
| `sendmsg` | `pub fn sendmsg(fd: fd_t, msg: *const msghdr_const, flags: u32) usize` |
| `sendmmsg` | `pub fn sendmmsg(fd: fd_t, msgvec: [*]mmsghdr, vlen: u32, flags: u32) usize` |
| `connect` | `pub fn connect(fd: fd_t, addr: *const anyopaque, len: socklen_t) usize` |
| `recvmsg` | `pub fn recvmsg(fd: fd_t, msg: *msghdr, flags: u32) usize` |
| `recvmmsg` | `pub fn recvmmsg(fd: fd_t, msgvec: ?[*]mmsghdr, vlen: u32, flags: u32, timeout: ?*timespec) usize` |
| `recvfrom` | `pub fn recvfrom( fd: fd_t, noalias buf: [*]u8, len: usize, flags: u32, noalias addr: ?*sockaddr, noalias alen: ?*socklen_t, ) usize` |
| `shutdown` | `pub fn shutdown(fd: fd_t, how: i32) usize` |
| `bind` | `pub fn bind(fd: fd_t, addr: *const sockaddr, len: socklen_t) usize` |
| `listen` | `pub fn listen(fd: fd_t, backlog: u32) usize` |
| `sendto` | `pub fn sendto(fd: i32, buf: [*]const u8, len: usize, flags: u32, addr: ?*const sockaddr, alen: socklen_t) usize` |
| `sendfile` | `pub fn sendfile(outfd: fd_t, infd: fd_t, offset: ?*off_t, count: usize) usize` |
| `socketpair` | `pub fn socketpair(domain: u32, socket_type: u32, protocol: u32, fd: *[2]fd_t) usize` |
| `accept` | `pub fn accept(fd: fd_t, noalias addr: ?*sockaddr, noalias len: ?*socklen_t) usize` |
| `accept4` | `pub fn accept4(fd: fd_t, noalias addr: ?*sockaddr, noalias len: ?*socklen_t, flags: u32) usize` |
| `statx` | `pub fn statx(dirfd: fd_t, path: [*:0]const u8, flags: u32, mask: STATX, statx_buf: *Statx) usize` |
| `listxattr` | `pub fn listxattr(path: [*:0]const u8, list: [*]u8, size: usize) usize` |
| `llistxattr` | `pub fn llistxattr(path: [*:0]const u8, list: [*]u8, size: usize) usize` |
| `flistxattr` | `pub fn flistxattr(fd: fd_t, list: [*]u8, size: usize) usize` |
| `getxattr` | `pub fn getxattr(path: [*:0]const u8, name: [*:0]const u8, value: [*]u8, size: usize) usize` |
| `lgetxattr` | `pub fn lgetxattr(path: [*:0]const u8, name: [*:0]const u8, value: [*]u8, size: usize) usize` |
| `fgetxattr` | `pub fn fgetxattr(fd: fd_t, name: [*:0]const u8, value: [*]u8, size: usize) usize` |
| `setxattr` | `pub fn setxattr(path: [*:0]const u8, name: [*:0]const u8, value: [*]const u8, size: usize, flags: usize) usize` |
| `lsetxattr` | `pub fn lsetxattr(path: [*:0]const u8, name: [*:0]const u8, value: [*]const u8, size: usize, flags: usize) usize` |
| `fsetxattr` | `pub fn fsetxattr(fd: fd_t, name: [*:0]const u8, value: [*]const u8, size: usize, flags: usize) usize` |
| `removexattr` | `pub fn removexattr(path: [*:0]const u8, name: [*:0]const u8) usize` |
| `lremovexattr` | `pub fn lremovexattr(path: [*:0]const u8, name: [*:0]const u8) usize` |
| `fremovexattr` | `pub fn fremovexattr(fd: fd_t, name: [*:0]const u8) usize` |
| `sched_setparam` | `pub fn sched_setparam(pid: pid_t, param: *const sched_param) usize` |
| `sched_getparam` | `pub fn sched_getparam(pid: pid_t, param: *sched_param) usize` |
| `sched_setscheduler` | `pub fn sched_setscheduler(pid: pid_t, policy: SCHED, param: *const sched_param) usize` |
| `sched_getscheduler` | `pub fn sched_getscheduler(pid: pid_t) usize` |
| `sched_get_priority_max` | `pub fn sched_get_priority_max(policy: SCHED) usize` |
| `sched_get_priority_min` | `pub fn sched_get_priority_min(policy: SCHED) usize` |
| `getcpu` | `pub fn getcpu(cpu: ?*usize, node: ?*usize) usize` |
| `sched_setattr` | `pub fn sched_setattr(pid: pid_t, attr: *const sched_attr, flags: u32) usize` |
| `sched_getattr` | `pub fn sched_getattr(pid: pid_t, attr: *sched_attr, size: u32, flags: u32) usize` |
| `sched_rr_get_interval` | `pub fn sched_rr_get_interval(pid: pid_t, tp: *timespec) usize` |
| `sched_yield` | `pub fn sched_yield() usize` |
| `sched_getaffinity` | `pub fn sched_getaffinity(pid: pid_t, size: u32, set: *cpu_set_t) usize` |
| `sched_setaffinity` | `pub fn sched_setaffinity(pid: pid_t, set: *const cpu_set_t) !void` |
| `epoll_create` | `pub fn epoll_create() usize` |
| `epoll_create1` | `pub fn epoll_create1(flags: u32) usize` |
| `epoll_ctl` | `pub fn epoll_ctl(epoll_fd: fd_t, op: u32, fd: fd_t, ev: ?*epoll_event) usize` |
| `epoll_wait` | `pub fn epoll_wait(epoll_fd: fd_t, events: [*]epoll_event, maxevents: u32, timeout: i32) usize` |
| `epoll_pwait` | `pub fn epoll_pwait(epoll_fd: fd_t, events: [*]epoll_event, maxevents: u32, timeout: i32, sigmask: ?*const sigset_t) usize` |
| `eventfd` | `pub fn eventfd(count: u32, flags: u32) usize` |
| `timerfd_create` | `pub fn timerfd_create(clockid: timerfd_clockid_t, flags: TFD) usize` |
| `timerfd_gettime` | `pub fn timerfd_gettime(fd: fd_t, curr_value: *itimerspec) usize` |
| `timerfd_settime` | `pub fn timerfd_settime(fd: fd_t, flags: TFD.TIMER, new_value: *const itimerspec, old_value: ?*itimerspec) usize` |
| `getitimer` | `pub fn getitimer(which: i32, curr_value: *itimerspec) usize` |
| `setitimer` | `pub fn setitimer(which: i32, new_value: *const itimerspec, old_value: ?*itimerspec) usize` |
| `unshare` | `pub fn unshare(flags: usize) usize` |
| `setns` | `pub fn setns(fd: fd_t, flags: u32) usize` |
| `capget` | `pub fn capget(hdrp: *cap_user_header_t, datap: *cap_user_data_t) usize` |
| `capset` | `pub fn capset(hdrp: *cap_user_header_t, datap: *const cap_user_data_t) usize` |
| `sigaltstack` | `pub fn sigaltstack(ss: ?*const stack_t, old_ss: ?*stack_t) usize` |
| `uname` | `pub fn uname(uts: *utsname) usize` |
| `io_uring_setup` | `pub fn io_uring_setup(entries: u32, p: *io_uring_params) usize` |
| `io_uring_enter` | `pub fn io_uring_enter(fd: fd_t, to_submit: u32, min_complete: u32, flags: u32, sig: ?*sigset_t) usize` |
| `io_uring_register` | `pub fn io_uring_register(fd: fd_t, opcode: IORING_REGISTER, arg: ?*const anyopaque, nr_args: u32) usize` |
| `memfd_create` | `pub fn memfd_create(name: [*:0]const u8, flags: u32) usize` |
| `getrusage` | `pub fn getrusage(who: i32, usage: *rusage) usize` |
| `tcgetattr` | `pub fn tcgetattr(fd: fd_t, termios_p: *termios) usize` |
| `tcsetattr` | `pub fn tcsetattr(fd: fd_t, optional_action: TCSA, termios_p: *const termios) usize` |
| `tcgetpgrp` | `pub fn tcgetpgrp(fd: fd_t, pgrp: *pid_t) usize` |
| `tcsetpgrp` | `pub fn tcsetpgrp(fd: fd_t, pgrp: *const pid_t) usize` |
| `tcdrain` | `pub fn tcdrain(fd: fd_t) usize` |
| `ioctl` | `pub fn ioctl(fd: fd_t, request: u32, arg: usize) usize` |
| `signalfd` | `pub fn signalfd(fd: fd_t, mask: *const sigset_t, flags: u32) usize` |
| `copy_file_range` | `pub fn copy_file_range(fd_in: fd_t, off_in: ?*off_t, fd_out: fd_t, off_out: ?*off_t, len: usize, flags: u32) usize` |
| `bpf` | `pub fn bpf(cmd: BPF.Cmd, attr: *BPF.Attr, size: u32) usize` |
| `sync` | `pub fn sync() void` |
| `syncfs` | `pub fn syncfs(fd: fd_t) usize` |
| `fsync` | `pub fn fsync(fd: fd_t) usize` |
| `fdatasync` | `pub fn fdatasync(fd: fd_t) usize` |
| `prctl` | `pub fn prctl(option: i32, arg2: usize, arg3: usize, arg4: usize, arg5: usize) usize` |
| `getrlimit` | `pub fn getrlimit(resource: rlimit_resource, rlim: *rlimit) usize` |
| `setrlimit` | `pub fn setrlimit(resource: rlimit_resource, rlim: *const rlimit) usize` |
| `prlimit` | `pub fn prlimit(pid: pid_t, resource: rlimit_resource, new_limit: ?*const rlimit, old_limit: ?*rlimit) usize` |
| `mincore` | `pub fn mincore(address: [*]u8, len: usize, vec: [*]u8) usize` |
| `madvise` | `pub fn madvise(address: [*]u8, len: usize, advice: u32) usize` |
| `pidfd_open` | `pub fn pidfd_open(pid: pid_t, flags: u32) usize` |
| `pidfd_getfd` | `pub fn pidfd_getfd(pidfd: fd_t, targetfd: fd_t, flags: u32) usize` |
| `pidfd_send_signal` | `pub fn pidfd_send_signal(pidfd: fd_t, sig: SIG, info: ?*siginfo_t, flags: u32) usize` |
| `process_vm_readv` | `pub fn process_vm_readv(pid: pid_t, local: []const iovec, remote: []const iovec_const, flags: usize) usize` |
| `process_vm_writev` | `pub fn process_vm_writev(pid: pid_t, local: []const iovec_const, remote: []const iovec_const, flags: usize) usize` |
| `fadvise` | `pub fn fadvise(fd: fd_t, offset: i64, len: i64, advice: usize) usize` |
| `perf_event_open` | `pub fn perf_event_open( attr: *perf_event_attr, pid: pid_t, cpu: i32, group_fd: fd_t, flags: usize, ) usize` |
| `seccomp` | `pub fn seccomp(operation: u32, flags: u32, args: ?*const anyopaque) usize` |
| `ptrace` | `pub fn ptrace( req: u32, pid: pid_t, addr: usize, data: usize, addr2: usize, ) usize` |
| `cachestat` | `pub fn cachestat( /// The open file descriptor to retrieve statistics from. fd: fd_t, /// The byte range in `fd` to query. /// When `len > 0`, the range is `[off..off + len]`. /// When `len` == 0, the range is from `off` to the end of `fd`. cstat_range: *const cache_stat_range, /// The structure where page cache statistics are stored. cstat: *cache_stat, /// Currently unused, and must be set to `0`. flags: u32, ) usize` |
| `map_shadow_stack` | `pub fn map_shadow_stack(addr: usize, size: usize, flags: u32) usize` |
| `tee` | `pub fn tee(src: fd_t, dest: fd_t, len: usize, flags: u32) usize` |
| `sysinfo` | `pub fn sysinfo(info: *Sysinfo) usize` |
| `sys_riscv_hwprobe` | `pub fn sys_riscv_hwprobe( pairs: [*]riscv_hwprobe, pair_count: usize, cpusetsize: usize, cpus: ?[*]cpu_set_t, flags: u32, ) usize` |
| `EXITSTATUS` | `pub fn EXITSTATUS(s: u32) u8` |
| `TERMSIG` | `pub fn TERMSIG(s: u32) SIG` |
| `STOPSIG` | `pub fn STOPSIG(s: u32) SIG` |
| `IFEXITED` | `pub fn IFEXITED(s: u32) bool` |
| `IFSTOPPED` | `pub fn IFSTOPPED(s: u32) bool` |
| `IFSIGNALED` | `pub fn IFSIGNALED(s: u32) bool` |
| `IFCONTINUED` | `pub fn IFCONTINUED(s: u32) bool` |
| `TOS` | `pub fn TOS(t: anytype) @TypeOf(t)` |
| `PREC` | `pub fn PREC(t: anytype) @TypeOf(t)` |
| `T` | `pub fn T(t: anytype) @TypeOf(t)` |
| `ISREG` | `pub fn ISREG(m: mode_t) bool` |
| `ISDIR` | `pub fn ISDIR(m: mode_t) bool` |
| `ISCHR` | `pub fn ISCHR(m: mode_t) bool` |
| `ISBLK` | `pub fn ISBLK(m: mode_t) bool` |
| `ISFIFO` | `pub fn ISFIFO(m: mode_t) bool` |
| `ISLNK` | `pub fn ISLNK(m: mode_t) bool` |
| `ISSOCK` | `pub fn ISSOCK(m: mode_t) bool` |
| `valid` | `pub fn valid(x: u8) bool` |
| `TO_MASK` | `pub fn TO_MASK(cap: u8) u32` |
| `TO_INDEX` | `pub fn TO_INDEX(cap: u8) u8` |
| `getName` | `pub fn getName(self: *const inotify_event) ?[:0]const u8` |
| `CPU_COUNT` | `pub fn CPU_COUNT(set: cpu_set_t) cpu_count_t` |
| `err` | `pub fn err(self: io_uring_cqe) E` |
| `buffer_id` | `pub fn buffer_id(self: io_uring_cqe) !u16` |
| `is_supported` | `pub fn is_supported(self: @This()) bool` |
| `is_supported` | `pub fn is_supported(self: @This(), op: IORING_OP) bool` |

## os / linux / aarch64

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u64` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u64` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u64` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u64` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u64` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u64` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u64` |
| `clone` | `pub fn clone() callconv(.naked) u64` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / alpha

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0(number: SYS) u64` |
| `syscall1` | `pub fn syscall1(number: SYS, arg1: u64) u64` |
| `syscall2` | `pub fn syscall2(number: SYS, arg1: u64, arg2: u64) u64` |
| `syscall3` | `pub fn syscall3(number: SYS, arg1: u64, arg2: u64, arg3: u64) u64` |
| `syscall4` | `pub fn syscall4(number: SYS, arg1: u64, arg2: u64, arg3: u64, arg4: u64) u64` |
| `syscall5` | `pub fn syscall5(number: SYS, arg1: u64, arg2: u64, arg3: u64, arg4: u64, arg5: u64) u64` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: u64, arg2: u64, arg3: u64, arg4: u64, arg5: u64, arg6: u64, ) u64` |
| `clone` | `pub fn clone() callconv(.naked) u64` |
| `restore` | `pub fn restore() noreturn` |
| `restore_rt` | `pub fn restore_rt() noreturn` |

## os / linux / arc

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / arm

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |
| `restore` | `pub fn restore() callconv(.naked) noreturn` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / bpf

| Function | Signature |
|----------|-----------|
| `alu` | `pub fn alu(comptime width: comptime_int, op: AluOp, dst: Reg, src: anytype) Insn` |
| `mov` | `pub fn mov(dst: Reg, src: anytype) Insn` |
| `add` | `pub fn add(dst: Reg, src: anytype) Insn` |
| `sub` | `pub fn sub(dst: Reg, src: anytype) Insn` |
| `mul` | `pub fn mul(dst: Reg, src: anytype) Insn` |
| `div` | `pub fn div(dst: Reg, src: anytype) Insn` |
| `alu_or` | `pub fn alu_or(dst: Reg, src: anytype) Insn` |
| `alu_and` | `pub fn alu_and(dst: Reg, src: anytype) Insn` |
| `lsh` | `pub fn lsh(dst: Reg, src: anytype) Insn` |
| `rsh` | `pub fn rsh(dst: Reg, src: anytype) Insn` |
| `neg` | `pub fn neg(dst: Reg) Insn` |
| `mod` | `pub fn mod(dst: Reg, src: anytype) Insn` |
| `xor` | `pub fn xor(dst: Reg, src: anytype) Insn` |
| `arsh` | `pub fn arsh(dst: Reg, src: anytype) Insn` |
| `jmp` | `pub fn jmp(op: JmpOp, dst: Reg, src: anytype, off: i16) Insn` |
| `ja` | `pub fn ja(off: i16) Insn` |
| `jeq` | `pub fn jeq(dst: Reg, src: anytype, off: i16) Insn` |
| `jgt` | `pub fn jgt(dst: Reg, src: anytype, off: i16) Insn` |
| `jge` | `pub fn jge(dst: Reg, src: anytype, off: i16) Insn` |
| `jlt` | `pub fn jlt(dst: Reg, src: anytype, off: i16) Insn` |
| `jle` | `pub fn jle(dst: Reg, src: anytype, off: i16) Insn` |
| `jset` | `pub fn jset(dst: Reg, src: anytype, off: i16) Insn` |
| `jne` | `pub fn jne(dst: Reg, src: anytype, off: i16) Insn` |
| `jsgt` | `pub fn jsgt(dst: Reg, src: anytype, off: i16) Insn` |
| `jsge` | `pub fn jsge(dst: Reg, src: anytype, off: i16) Insn` |
| `jslt` | `pub fn jslt(dst: Reg, src: anytype, off: i16) Insn` |
| `jsle` | `pub fn jsle(dst: Reg, src: anytype, off: i16) Insn` |
| `xadd` | `pub fn xadd(dst: Reg, src: Reg) Insn` |
| `ld_abs` | `pub fn ld_abs(size: Size, dst: Reg, src: Reg, imm: i32) Insn` |
| `ld_ind` | `pub fn ld_ind(size: Size, dst: Reg, src: Reg, imm: i32) Insn` |
| `ldx` | `pub fn ldx(size: Size, dst: Reg, src: Reg, off: i16) Insn` |
| `ld_dw1` | `pub fn ld_dw1(dst: Reg, imm: u64) Insn` |
| `ld_dw2` | `pub fn ld_dw2(imm: u64) Insn` |
| `ld_map_fd1` | `pub fn ld_map_fd1(dst: Reg, map_fd: fd_t) Insn` |
| `ld_map_fd2` | `pub fn ld_map_fd2(map_fd: fd_t) Insn` |
| `st` | `pub fn st(size: Size, dst: Reg, off: i16, imm: i32) Insn` |
| `stx` | `pub fn stx(size: Size, dst: Reg, off: i16, src: Reg) Insn` |
| `le` | `pub fn le(comptime size: Size, dst: Reg) Insn` |
| `be` | `pub fn be(comptime size: Size, dst: Reg) Insn` |
| `call` | `pub fn call(helper: Helper) Insn` |
| `exit` | `pub fn exit() Insn` |
| `map_create` | `pub fn map_create(map_type: MapType, key_size: u32, value_size: u32, max_entries: u32) !fd_t` |
| `map_lookup_elem` | `pub fn map_lookup_elem(fd: fd_t, key: []const u8, value: []u8) !void` |
| `map_update_elem` | `pub fn map_update_elem(fd: fd_t, key: []const u8, value: []const u8, flags: u64) !void` |
| `map_delete_elem` | `pub fn map_delete_elem(fd: fd_t, key: []const u8) !void` |
| `map_get_next_key` | `pub fn map_get_next_key(fd: fd_t, key: []const u8, next_key: []u8) !bool` |
| `prog_load` | `pub fn prog_load( prog_type: ProgType, insns: []const Insn, log: ?*Log, license: []const u8, kern_version: u32, flags: u32, ) !fd_t` |

## os / linux / csky

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |

## os / linux / hexagon

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5(number: SYS, arg1: u32, arg2: u32, arg3: u32, arg4: u32, arg5: u32) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |

## os / linux / io_uring_sqe

| Function | Signature |
|----------|-----------|
| `prep_nop` | `pub fn prep_nop(sqe: *linux.io_uring_sqe) void` |
| `prep_fsync` | `pub fn prep_fsync(sqe: *linux.io_uring_sqe, fd: linux.fd_t, flags: u32) void` |
| `prep_rw` | `pub fn prep_rw( sqe: *linux.io_uring_sqe, op: linux.IORING_OP, fd: linux.fd_t, addr: u64, len: usize, offset: u64, ) void` |
| `prep_read` | `pub fn prep_read(sqe: *linux.io_uring_sqe, fd: linux.fd_t, buffer: []u8, offset: u64) void` |
| `prep_write` | `pub fn prep_write(sqe: *linux.io_uring_sqe, fd: linux.fd_t, buffer: []const u8, offset: u64) void` |
| `prep_splice` | `pub fn prep_splice(sqe: *linux.io_uring_sqe, fd_in: linux.fd_t, off_in: u64, fd_out: linux.fd_t, off_out: u64, len: usize) void` |
| `prep_readv` | `pub fn prep_readv( sqe: *linux.io_uring_sqe, fd: linux.fd_t, iovecs: []const linux.iovec, offset: u64, ) void` |
| `prep_writev` | `pub fn prep_writev( sqe: *linux.io_uring_sqe, fd: linux.fd_t, iovecs: []const linux.iovec_const, offset: u64, ) void` |
| `prep_read_fixed` | `pub fn prep_read_fixed(sqe: *linux.io_uring_sqe, fd: linux.fd_t, buffer: *linux.iovec, offset: u64, buffer_index: u16) void` |
| `prep_write_fixed` | `pub fn prep_write_fixed(sqe: *linux.io_uring_sqe, fd: linux.fd_t, buffer: *linux.iovec, offset: u64, buffer_index: u16) void` |
| `prep_accept` | `pub fn prep_accept( sqe: *linux.io_uring_sqe, fd: linux.fd_t, addr: ?*linux.sockaddr, addrlen: ?*linux.socklen_t, flags: u32, ) void` |
| `prep_accept_direct` | `pub fn prep_accept_direct( sqe: *linux.io_uring_sqe, fd: linux.fd_t, addr: ?*linux.sockaddr, addrlen: ?*linux.socklen_t, flags: u32, file_index: u32, ) void` |
| `prep_multishot_accept_direct` | `pub fn prep_multishot_accept_direct( sqe: *linux.io_uring_sqe, fd: linux.fd_t, addr: ?*linux.sockaddr, addrlen: ?*linux.socklen_t, flags: u32, ) void` |
| `prep_connect` | `pub fn prep_connect( sqe: *linux.io_uring_sqe, fd: linux.fd_t, addr: *const linux.sockaddr, addrlen: linux.socklen_t, ) void` |
| `prep_epoll_ctl` | `pub fn prep_epoll_ctl( sqe: *linux.io_uring_sqe, epfd: linux.fd_t, fd: linux.fd_t, op: u32, ev: ?*linux.epoll_event, ) void` |
| `prep_recv` | `pub fn prep_recv(sqe: *linux.io_uring_sqe, fd: linux.fd_t, buffer: []u8, flags: u32) void` |
| `prep_recv_multishot` | `pub fn prep_recv_multishot( sqe: *linux.io_uring_sqe, fd: linux.fd_t, buffer: []u8, flags: u32, ) void` |
| `prep_recvmsg` | `pub fn prep_recvmsg( sqe: *linux.io_uring_sqe, fd: linux.fd_t, msg: *linux.msghdr, flags: u32, ) void` |
| `prep_recvmsg_multishot` | `pub fn prep_recvmsg_multishot( sqe: *linux.io_uring_sqe, fd: linux.fd_t, msg: *linux.msghdr, flags: u32, ) void` |
| `prep_send` | `pub fn prep_send(sqe: *linux.io_uring_sqe, fd: linux.fd_t, buffer: []const u8, flags: u32) void` |
| `prep_send_zc` | `pub fn prep_send_zc(sqe: *linux.io_uring_sqe, fd: linux.fd_t, buffer: []const u8, flags: u32, zc_flags: u16) void` |
| `prep_send_zc_fixed` | `pub fn prep_send_zc_fixed(sqe: *linux.io_uring_sqe, fd: linux.fd_t, buffer: []const u8, flags: u32, zc_flags: u16, buf_index: u16) void` |
| `prep_sendmsg_zc` | `pub fn prep_sendmsg_zc( sqe: *linux.io_uring_sqe, fd: linux.fd_t, msg: *const linux.msghdr_const, flags: u32, ) void` |
| `prep_sendmsg` | `pub fn prep_sendmsg( sqe: *linux.io_uring_sqe, fd: linux.fd_t, msg: *const linux.msghdr_const, flags: u32, ) void` |
| `prep_openat` | `pub fn prep_openat( sqe: *linux.io_uring_sqe, fd: linux.fd_t, path: [*:0]const u8, flags: linux.O, mode: linux.mode_t, ) void` |
| `prep_openat_direct` | `pub fn prep_openat_direct( sqe: *linux.io_uring_sqe, fd: linux.fd_t, path: [*:0]const u8, flags: linux.O, mode: linux.mode_t, file_index: u32, ) void` |
| `prep_close` | `pub fn prep_close(sqe: *linux.io_uring_sqe, fd: linux.fd_t) void` |
| `prep_close_direct` | `pub fn prep_close_direct(sqe: *linux.io_uring_sqe, file_index: u32) void` |
| `prep_timeout` | `pub fn prep_timeout( sqe: *linux.io_uring_sqe, ts: *const linux.kernel_timespec, count: u32, flags: u32, ) void` |
| `prep_timeout_remove` | `pub fn prep_timeout_remove(sqe: *linux.io_uring_sqe, timeout_user_data: u64, flags: u32) void` |
| `prep_link_timeout` | `pub fn prep_link_timeout( sqe: *linux.io_uring_sqe, ts: *const linux.kernel_timespec, flags: u32, ) void` |
| `prep_poll_add` | `pub fn prep_poll_add( sqe: *linux.io_uring_sqe, fd: linux.fd_t, poll_mask: u32, ) void` |
| `prep_poll_remove` | `pub fn prep_poll_remove( sqe: *linux.io_uring_sqe, target_user_data: u64, ) void` |
| `prep_poll_update` | `pub fn prep_poll_update( sqe: *linux.io_uring_sqe, old_user_data: u64, new_user_data: u64, poll_mask: u32, flags: u32, ) void` |
| `prep_fallocate` | `pub fn prep_fallocate( sqe: *linux.io_uring_sqe, fd: linux.fd_t, mode: i32, offset: u64, len: u64, ) void` |
| `prep_statx` | `pub fn prep_statx( sqe: *linux.io_uring_sqe, fd: linux.fd_t, path: [*:0]const u8, flags: u32, mask: linux.STATX, buf: *linux.Statx, ) void` |
| `prep_cancel` | `pub fn prep_cancel( sqe: *linux.io_uring_sqe, cancel_user_data: u64, flags: u32, ) void` |
| `prep_cancel_fd` | `pub fn prep_cancel_fd( sqe: *linux.io_uring_sqe, fd: linux.fd_t, flags: u32, ) void` |
| `prep_shutdown` | `pub fn prep_shutdown( sqe: *linux.io_uring_sqe, sockfd: linux.socket_t, how: u32, ) void` |
| `prep_renameat` | `pub fn prep_renameat( sqe: *linux.io_uring_sqe, old_dir_fd: linux.fd_t, old_path: [*:0]const u8, new_dir_fd: linux.fd_t, new_path: [*:0]const u8, flags: u32, ) void` |
| `prep_unlinkat` | `pub fn prep_unlinkat( sqe: *linux.io_uring_sqe, dir_fd: linux.fd_t, path: [*:0]const u8, flags: u32, ) void` |
| `prep_mkdirat` | `pub fn prep_mkdirat( sqe: *linux.io_uring_sqe, dir_fd: linux.fd_t, path: [*:0]const u8, mode: linux.mode_t, ) void` |
| `prep_symlinkat` | `pub fn prep_symlinkat( sqe: *linux.io_uring_sqe, target: [*:0]const u8, new_dir_fd: linux.fd_t, link_path: [*:0]const u8, ) void` |
| `prep_linkat` | `pub fn prep_linkat( sqe: *linux.io_uring_sqe, old_dir_fd: linux.fd_t, old_path: [*:0]const u8, new_dir_fd: linux.fd_t, new_path: [*:0]const u8, flags: u32, ) void` |
| `prep_files_update` | `pub fn prep_files_update( sqe: *linux.io_uring_sqe, fds: []const linux.fd_t, offset: u32, ) void` |
| `prep_files_update_alloc` | `pub fn prep_files_update_alloc( sqe: *linux.io_uring_sqe, fds: []linux.fd_t, ) void` |
| `prep_provide_buffers` | `pub fn prep_provide_buffers( sqe: *linux.io_uring_sqe, buffers: [*]u8, buffer_len: usize, num: usize, group_id: usize, buffer_id: usize, ) void` |
| `prep_remove_buffers` | `pub fn prep_remove_buffers( sqe: *linux.io_uring_sqe, num: usize, group_id: usize, ) void` |
| `prep_multishot_accept` | `pub fn prep_multishot_accept( sqe: *linux.io_uring_sqe, fd: linux.fd_t, addr: ?*linux.sockaddr, addrlen: ?*linux.socklen_t, flags: u32, ) void` |
| `prep_socket` | `pub fn prep_socket( sqe: *linux.io_uring_sqe, domain: u32, socket_type: u32, protocol: u32, flags: u32, ) void` |
| `prep_socket_direct` | `pub fn prep_socket_direct( sqe: *linux.io_uring_sqe, domain: u32, socket_type: u32, protocol: u32, flags: u32, file_index: u32, ) void` |
| `prep_socket_direct_alloc` | `pub fn prep_socket_direct_alloc( sqe: *linux.io_uring_sqe, domain: u32, socket_type: u32, protocol: u32, flags: u32, ) void` |
| `prep_waitid` | `pub fn prep_waitid( sqe: *linux.io_uring_sqe, id_type: linux.P, id: i32, infop: *linux.siginfo_t, options: u32, flags: u32, ) void` |
| `prep_bind` | `pub fn prep_bind( sqe: *linux.io_uring_sqe, fd: linux.fd_t, addr: *const linux.sockaddr, addrlen: linux.socklen_t, flags: u32, ) void` |
| `prep_listen` | `pub fn prep_listen( sqe: *linux.io_uring_sqe, fd: linux.fd_t, backlog: usize, flags: u32, ) void` |
| `prep_cmd_sock` | `pub fn prep_cmd_sock( sqe: *linux.io_uring_sqe, cmd_op: linux.IO_URING_SOCKET_OP, fd: linux.fd_t, level: u32, optname: u32, optval: u64, optlen: u32, ) void` |
| `set_flags` | `pub fn set_flags(sqe: *linux.io_uring_sqe, flags: u8) void` |
| `link_next` | `pub fn link_next(sqe: *linux.io_uring_sqe) void` |

## os / linux / ioctl

| Function | Signature |
|----------|-----------|
| `IO` | `pub fn IO(io_type: u8, nr: u8) u32` |
| `IOR` | `pub fn IOR(io_type: u8, nr: u8, comptime T: type) u32` |
| `IOW` | `pub fn IOW(io_type: u8, nr: u8, comptime T: type) u32` |
| `IOWR` | `pub fn IOWR(io_type: u8, nr: u8, comptime T: type) u32` |

## os / linux / IoUring

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(entries: u16, flags: u32) !IoUring` |
| `init_params` | `pub fn init_params(entries: u16, p: *linux.io_uring_params) !IoUring` |
| `deinit` | `pub fn deinit(self: *IoUring) void` |
| `io_uring_set_io_wait` | `pub fn io_uring_set_io_wait(self: *IoUring, enable_iowait: bool) !void` |
| `ring_enter_flags` | `pub fn ring_enter_flags(self: *IoUring) u32` |
| `get_sqe` | `pub fn get_sqe(self: *IoUring) !*linux.io_uring_sqe` |
| `submit` | `pub fn submit(self: *IoUring) !u32` |
| `submit_and_wait` | `pub fn submit_and_wait(self: *IoUring, wait_nr: u32) !u32` |
| `enter` | `pub fn enter(self: *IoUring, to_submit: u32, min_complete: u32, flags: u32) !u32` |
| `flush_sq` | `pub fn flush_sq(self: *IoUring) u32` |
| `sq_ring_needs_enter` | `pub fn sq_ring_needs_enter(self: *IoUring, flags: *u32) bool` |
| `sq_ready` | `pub fn sq_ready(self: *IoUring) u32` |
| `sq_space_left` | `pub fn sq_space_left(self: *IoUring) u32` |
| `cq_ready` | `pub fn cq_ready(self: *IoUring) u32` |
| `copy_cqes` | `pub fn copy_cqes(self: *IoUring, cqes: []linux.io_uring_cqe, wait_nr: u32) !u32` |
| `copy_cqe` | `pub fn copy_cqe(ring: *IoUring) !linux.io_uring_cqe` |
| `cq_ring_needs_flush` | `pub fn cq_ring_needs_flush(self: *IoUring) bool` |
| `cqe_seen` | `pub fn cqe_seen(self: *IoUring, cqe: *linux.io_uring_cqe) void` |
| `cq_advance` | `pub fn cq_advance(self: *IoUring, count: u32) void` |
| `fsync` | `pub fn fsync(self: *IoUring, user_data: u64, fd: linux.fd_t, flags: u32) !*linux.io_uring_sqe` |
| `nop` | `pub fn nop(self: *IoUring, user_data: u64) !*linux.io_uring_sqe` |
| `read` | `pub fn read( self: *IoUring, user_data: u64, fd: linux.fd_t, buffer: ReadBuffer, offset: u64, ) !*linux.io_uring_sqe` |
| `write` | `pub fn write( self: *IoUring, user_data: u64, fd: linux.fd_t, buffer: []const u8, offset: u64, ) !*linux.io_uring_sqe` |
| `splice` | `pub fn splice(self: *IoUring, user_data: u64, fd_in: linux.fd_t, off_in: u64, fd_out: linux.fd_t, off_out: u64, len: usize) !*linux.io_uring_sqe` |
| `read_fixed` | `pub fn read_fixed( self: *IoUring, user_data: u64, fd: linux.fd_t, buffer: *linux.iovec, offset: u64, buffer_index: u16, ) !*linux.io_uring_sqe` |
| `writev` | `pub fn writev( self: *IoUring, user_data: u64, fd: linux.fd_t, iovecs: []const linux.iovec_const, offset: u64, ) !*linux.io_uring_sqe` |
| `write_fixed` | `pub fn write_fixed( self: *IoUring, user_data: u64, fd: linux.fd_t, buffer: *linux.iovec, offset: u64, buffer_index: u16, ) !*linux.io_uring_sqe` |
| `accept` | `pub fn accept( self: *IoUring, user_data: u64, fd: linux.fd_t, addr: ?*posix.sockaddr, addrlen: ?*posix.socklen_t, flags: u32, ) !*linux.io_uring_sqe` |
| `accept_multishot` | `pub fn accept_multishot( self: *IoUring, user_data: u64, fd: linux.fd_t, addr: ?*posix.sockaddr, addrlen: ?*posix.socklen_t, flags: u32, ) !*linux.io_uring_sqe` |
| `accept_direct` | `pub fn accept_direct( self: *IoUring, user_data: u64, fd: linux.fd_t, addr: ?*posix.sockaddr, addrlen: ?*posix.socklen_t, flags: u32, ) !*linux.io_uring_sqe` |
| `accept_multishot_direct` | `pub fn accept_multishot_direct( self: *IoUring, user_data: u64, fd: linux.fd_t, addr: ?*posix.sockaddr, addrlen: ?*posix.socklen_t, flags: u32, ) !*linux.io_uring_sqe` |
| `connect` | `pub fn connect( self: *IoUring, user_data: u64, fd: linux.fd_t, addr: *const posix.sockaddr, addrlen: posix.socklen_t, ) !*linux.io_uring_sqe` |
| `epoll_ctl` | `pub fn epoll_ctl( self: *IoUring, user_data: u64, epfd: linux.fd_t, fd: linux.fd_t, op: u32, ev: ?*linux.epoll_event, ) !*linux.io_uring_sqe` |
| `recv` | `pub fn recv( self: *IoUring, user_data: u64, fd: linux.fd_t, buffer: RecvBuffer, flags: u32, ) !*linux.io_uring_sqe` |
| `send` | `pub fn send( self: *IoUring, user_data: u64, fd: linux.fd_t, buffer: []const u8, flags: u32, ) !*linux.io_uring_sqe` |
| `send_zc` | `pub fn send_zc( self: *IoUring, user_data: u64, fd: linux.fd_t, buffer: []const u8, send_flags: u32, zc_flags: u16, ) !*linux.io_uring_sqe` |
| `send_zc_fixed` | `pub fn send_zc_fixed( self: *IoUring, user_data: u64, fd: linux.fd_t, buffer: []const u8, send_flags: u32, zc_flags: u16, buf_index: u16, ) !*linux.io_uring_sqe` |
| `recvmsg` | `pub fn recvmsg( self: *IoUring, user_data: u64, fd: linux.fd_t, msg: *linux.msghdr, flags: u32, ) !*linux.io_uring_sqe` |
| `sendmsg` | `pub fn sendmsg( self: *IoUring, user_data: u64, fd: linux.fd_t, msg: *const linux.msghdr_const, flags: u32, ) !*linux.io_uring_sqe` |
| `sendmsg_zc` | `pub fn sendmsg_zc( self: *IoUring, user_data: u64, fd: linux.fd_t, msg: *const linux.msghdr_const, flags: u32, ) !*linux.io_uring_sqe` |
| `openat` | `pub fn openat( self: *IoUring, user_data: u64, fd: linux.fd_t, path: [*:0]const u8, flags: linux.O, mode: posix.mode_t, ) !*linux.io_uring_sqe` |
| `openat_direct` | `pub fn openat_direct( self: *IoUring, user_data: u64, fd: linux.fd_t, path: [*:0]const u8, flags: linux.O, mode: posix.mode_t, file_index: u32, ) !*linux.io_uring_sqe` |
| `close` | `pub fn close(self: *IoUring, user_data: u64, fd: linux.fd_t) !*linux.io_uring_sqe` |
| `close_direct` | `pub fn close_direct(self: *IoUring, user_data: u64, file_index: u32) !*linux.io_uring_sqe` |
| `timeout` | `pub fn timeout( self: *IoUring, user_data: u64, ts: *const linux.kernel_timespec, count: u32, flags: u32, ) !*linux.io_uring_sqe` |
| `timeout_remove` | `pub fn timeout_remove( self: *IoUring, user_data: u64, timeout_user_data: u64, flags: u32, ) !*linux.io_uring_sqe` |
| `link_timeout` | `pub fn link_timeout( self: *IoUring, user_data: u64, ts: *const linux.kernel_timespec, flags: u32, ) !*linux.io_uring_sqe` |
| `poll_add` | `pub fn poll_add( self: *IoUring, user_data: u64, fd: linux.fd_t, poll_mask: u32, ) !*linux.io_uring_sqe` |
| `poll_remove` | `pub fn poll_remove( self: *IoUring, user_data: u64, target_user_data: u64, ) !*linux.io_uring_sqe` |
| `poll_update` | `pub fn poll_update( self: *IoUring, user_data: u64, old_user_data: u64, new_user_data: u64, poll_mask: u32, flags: u32, ) !*linux.io_uring_sqe` |
| `fallocate` | `pub fn fallocate( self: *IoUring, user_data: u64, fd: linux.fd_t, mode: i32, offset: u64, len: u64, ) !*linux.io_uring_sqe` |
| `statx` | `pub fn statx( self: *IoUring, user_data: u64, fd: linux.fd_t, path: [:0]const u8, flags: u32, mask: linux.STATX, buf: *linux.Statx, ) !*linux.io_uring_sqe` |
| `cancel` | `pub fn cancel( self: *IoUring, user_data: u64, cancel_user_data: u64, flags: u32, ) !*linux.io_uring_sqe` |
| `cancel_fd` | `pub fn cancel_fd( self: *IoUring, user_data: u64, fd: linux.fd_t, flags: u32, ) !*linux.io_uring_sqe` |
| `shutdown` | `pub fn shutdown( self: *IoUring, user_data: u64, sockfd: posix.socket_t, how: u32, ) !*linux.io_uring_sqe` |
| `renameat` | `pub fn renameat( self: *IoUring, user_data: u64, old_dir_fd: linux.fd_t, old_path: [*:0]const u8, new_dir_fd: linux.fd_t, new_path: [*:0]const u8, flags: u32, ) !*linux.io_uring_sqe` |
| `unlinkat` | `pub fn unlinkat( self: *IoUring, user_data: u64, dir_fd: linux.fd_t, path: [*:0]const u8, flags: u32, ) !*linux.io_uring_sqe` |
| `mkdirat` | `pub fn mkdirat( self: *IoUring, user_data: u64, dir_fd: linux.fd_t, path: [*:0]const u8, mode: posix.mode_t, ) !*linux.io_uring_sqe` |
| `symlinkat` | `pub fn symlinkat( self: *IoUring, user_data: u64, target: [*:0]const u8, new_dir_fd: linux.fd_t, link_path: [*:0]const u8, ) !*linux.io_uring_sqe` |
| `linkat` | `pub fn linkat( self: *IoUring, user_data: u64, old_dir_fd: linux.fd_t, old_path: [*:0]const u8, new_dir_fd: linux.fd_t, new_path: [*:0]const u8, flags: u32, ) !*linux.io_uring_sqe` |
| `provide_buffers` | `pub fn provide_buffers( self: *IoUring, user_data: u64, buffers: [*]u8, buffer_size: usize, buffers_count: usize, group_id: usize, buffer_id: usize, ) !*linux.io_uring_sqe` |
| `remove_buffers` | `pub fn remove_buffers( self: *IoUring, user_data: u64, buffers_count: usize, group_id: usize, ) !*linux.io_uring_sqe` |
| `waitid` | `pub fn waitid( self: *IoUring, user_data: u64, id_type: linux.P, id: i32, infop: *linux.siginfo_t, options: u32, flags: u32, ) !*linux.io_uring_sqe` |
| `register_files` | `pub fn register_files(self: *IoUring, fds: []const linux.fd_t) !void` |
| `register_files_update` | `pub fn register_files_update(self: *IoUring, offset: u32, fds: []const linux.fd_t) !void` |
| `register_files_sparse` | `pub fn register_files_sparse(self: *IoUring, nr_files: u32) !void` |
| `register_file_alloc_range` | `pub fn register_file_alloc_range(self: *IoUring, offset: u32, len: u32) !void` |
| `register_eventfd` | `pub fn register_eventfd(self: *IoUring, fd: linux.fd_t) !void` |
| `register_eventfd_async` | `pub fn register_eventfd_async(self: *IoUring, fd: linux.fd_t) !void` |
| `unregister_eventfd` | `pub fn unregister_eventfd(self: *IoUring) !void` |
| `register_napi` | `pub fn register_napi(self: *IoUring, napi: *linux.io_uring_napi) !void` |
| `unregister_napi` | `pub fn unregister_napi(self: *IoUring, napi: *linux.io_uring_napi) !void` |
| `register_buffers` | `pub fn register_buffers(self: *IoUring, buffers: []const linux.iovec) !void` |
| `unregister_buffers` | `pub fn unregister_buffers(self: *IoUring) !void` |
| `get_probe` | `pub fn get_probe(self: *IoUring) !linux.io_uring_probe` |
| `unregister_files` | `pub fn unregister_files(self: *IoUring) !void` |
| `socket` | `pub fn socket( self: *IoUring, user_data: u64, domain: u32, socket_type: u32, protocol: u32, flags: u32, ) !*linux.io_uring_sqe` |
| `socket_direct` | `pub fn socket_direct( self: *IoUring, user_data: u64, domain: u32, socket_type: u32, protocol: u32, flags: u32, file_index: u32, ) !*linux.io_uring_sqe` |
| `socket_direct_alloc` | `pub fn socket_direct_alloc( self: *IoUring, user_data: u64, domain: u32, socket_type: u32, protocol: u32, flags: u32, ) !*linux.io_uring_sqe` |
| `bind` | `pub fn bind( self: *IoUring, user_data: u64, fd: linux.fd_t, addr: *const posix.sockaddr, addrlen: posix.socklen_t, flags: u32, ) !*linux.io_uring_sqe` |
| `listen` | `pub fn listen( self: *IoUring, user_data: u64, fd: linux.fd_t, backlog: usize, flags: u32, ) !*linux.io_uring_sqe` |
| `cmd_sock` | `pub fn cmd_sock( self: *IoUring, user_data: u64, cmd_op: linux.IO_URING_SOCKET_OP, fd: linux.fd_t, level: u32, // linux.SOL optname: u32, // linux.SO optval: u64, // pointer to the option value optlen: u32, // size of the option value ) !*linux.io_uring_sqe` |
| `setsockopt` | `pub fn setsockopt( self: *IoUring, user_data: u64, fd: linux.fd_t, level: u32, // linux.SOL optname: u32, // linux.SO opt: []const u8, ) !*linux.io_uring_sqe` |
| `getsockopt` | `pub fn getsockopt( self: *IoUring, user_data: u64, fd: linux.fd_t, level: u32, // linux.SOL optname: u32, // linux.SO opt: []u8, ) !*linux.io_uring_sqe` |
| `init` | `pub fn init(fd: linux.fd_t, p: linux.io_uring_params) !SubmissionQueue` |
| `deinit` | `pub fn deinit(self: *SubmissionQueue) void` |
| `init` | `pub fn init(fd: linux.fd_t, p: linux.io_uring_params, sq: SubmissionQueue) !CompletionQueue` |
| `deinit` | `pub fn deinit(self: *CompletionQueue) void` |
| `init` | `pub fn init( ring: *IoUring, allocator: Allocator, group_id: u16, buffer_size: u32, buffers_count: u16, ) !BufferGroup` |
| `deinit` | `pub fn deinit(self: *BufferGroup, allocator: Allocator) void` |
| `recv` | `pub fn recv(self: *BufferGroup, user_data: u64, fd: linux.fd_t, flags: u32) !*linux.io_uring_sqe` |
| `recv_multishot` | `pub fn recv_multishot(self: *BufferGroup, user_data: u64, fd: linux.fd_t, flags: u32) !*linux.io_uring_sqe` |
| `get_by_id` | `pub fn get_by_id(self: *BufferGroup, buffer_id: u16) []u8` |
| `get` | `pub fn get(self: *BufferGroup, cqe: linux.io_uring_cqe) ![]u8` |
| `put` | `pub fn put(self: *BufferGroup, cqe: linux.io_uring_cqe) !void` |
| `setup_buf_ring` | `pub fn setup_buf_ring( fd: linux.fd_t, entries: u16, group_id: u16, flags: linux.io_uring_buf_reg.Flags, ) !*align(page_size_min) linux.io_uring_buf_ring` |
| `free_buf_ring` | `pub fn free_buf_ring(fd: linux.fd_t, br: *align(page_size_min) linux.io_uring_buf_ring, entries: u32, group_id: u16) void` |
| `buf_ring_init` | `pub fn buf_ring_init(br: *linux.io_uring_buf_ring) void` |
| `buf_ring_mask` | `pub fn buf_ring_mask(entries: u16) u16` |
| `buf_ring_add` | `pub fn buf_ring_add( br: *linux.io_uring_buf_ring, buffer: []u8, buffer_id: u16, mask: u16, buffer_offset: u16, ) void` |
| `buf_ring_advance` | `pub fn buf_ring_advance(br: *linux.io_uring_buf_ring, count: u16) void` |

## os / linux / loongarch32

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |

## os / linux / loongarch64

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u64` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u64` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u64` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u64` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u64` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u64` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u64` |
| `clone` | `pub fn clone() callconv(.naked) u64` |

## os / linux / m68k

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / microblaze

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |
| `restore` | `pub fn restore() callconv(.naked) noreturn` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / mips

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `syscall7` | `pub fn syscall7( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, arg7: syscall_arg_t, ) u32` |
| `syscall_pipe` | `pub fn syscall_pipe( fd: *[2]std.os.linux.fd_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |

## os / linux / mips64

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u64` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u64` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u64` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u64` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u64` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u64` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u64` |
| `syscall_pipe` | `pub fn syscall_pipe( fd: *[2]std.os.linux.fd_t, ) u64` |
| `clone` | `pub fn clone() callconv(.naked) u64` |

## os / linux / mipsn32

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `syscall_pipe` | `pub fn syscall_pipe( fd: *[2]std.os.linux.fd_t, ) u32` |
| `syscall_lseek` | `pub fn syscall_lseek( fd: std.os.linux.fd_t, offset: std.os.linux.off_t, whence: u32, ) u64` |
| `clone` | `pub fn clone() callconv(.naked) u32` |

## os / linux / or1k

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |

## os / linux / powerpc

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |
| `restore` | `pub fn restore() callconv(.naked) noreturn` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / powerpc64

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u64` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u64` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u64` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u64` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u64` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u64` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u64` |
| `clone` | `pub fn clone() callconv(.naked) u64` |
| `restore` | `pub fn restore() callconv(.naked) noreturn` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / riscv32

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |

## os / linux / riscv64

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u64` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u64` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u64` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u64` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u64` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u64` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u64` |
| `clone` | `pub fn clone() callconv(.naked) u64` |

## os / linux / s390x

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u64` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u64` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u64` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u64` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u64` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u64` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u64` |
| `clone` | `pub fn clone() callconv(.naked) u64` |
| `restore` | `pub fn restore() callconv(.naked) noreturn` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / sh

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |
| `restore` | `pub fn restore() callconv(.naked) noreturn` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / sparc

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `syscall_pipe` | `pub fn syscall_pipe( fd: *[2]std.os.linux.fd_t, ) u32` |
| `syscall_fork` | `pub fn syscall_fork() u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / sparc64

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u64` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u64` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u64` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u64` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u64` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u64` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u64` |
| `syscall_pipe` | `pub fn syscall_pipe( fd: *[2]std.os.linux.fd_t, ) u64` |
| `syscall_fork` | `pub fn syscall_fork() u64` |
| `clone` | `pub fn clone() callconv(.naked) u64` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / thumb

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |

## os / linux / vdso

| Function | Signature |
|----------|-----------|
| `lookup` | `pub fn lookup(vername: []const u8, name: []const u8) usize` |

## os / linux / x32

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `syscall_lseek` | `pub fn syscall_lseek( fd: std.os.linux.fd_t, offset: std.os.linux.off_t, whence: u32, ) u64` |
| `clone` | `pub fn clone() callconv(.naked) u32` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / x86

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `socketcall` | `pub fn socketcall(call: u32, args: [*]const u32) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |
| `restore` | `pub fn restore() callconv(.naked) noreturn` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / x86_64

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u64` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u64` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u64` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u64` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u64` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u64` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u64` |
| `clone` | `pub fn clone() callconv(.naked) u64` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / linux / xtensa

| Function | Signature |
|----------|-----------|
| `syscall0` | `pub fn syscall0( number: SYS, ) u32` |
| `syscall1` | `pub fn syscall1( number: SYS, arg1: syscall_arg_t, ) u32` |
| `syscall2` | `pub fn syscall2( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, ) u32` |
| `syscall3` | `pub fn syscall3( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, ) u32` |
| `syscall4` | `pub fn syscall4( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, ) u32` |
| `syscall5` | `pub fn syscall5( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, ) u32` |
| `syscall6` | `pub fn syscall6( number: SYS, arg1: syscall_arg_t, arg2: syscall_arg_t, arg3: syscall_arg_t, arg4: syscall_arg_t, arg5: syscall_arg_t, arg6: syscall_arg_t, ) u32` |
| `clone` | `pub fn clone() callconv(.naked) u32` |
| `restore_rt` | `pub fn restore_rt() callconv(.naked) noreturn` |

## os / plan9

| Function | Signature |
|----------|-----------|
| `errno` | `pub fn errno(r: usize) E` |
| `errstr` | `pub fn errstr() []const u8` |
| `getpid` | `pub fn getpid() u32` |
| `sigemptyset` | `pub fn sigemptyset() sigset_t` |
| `sigaction` | `pub fn sigaction(sig: u6, noalias act: ?*const Sigaction, noalias oact: ?*Sigaction) usize` |
| `write` | `pub fn write(fd: i32, buf: [*]const u8, count: usize) usize` |
| `pwrite` | `pub fn pwrite(fd: i32, buf: [*]const u8, count: usize, offset: isize) usize` |
| `read` | `pub fn read(fd: i32, buf: [*]const u8, count: usize) usize` |
| `pread` | `pub fn pread(fd: i32, buf: [*]const u8, count: usize, offset: isize) usize` |
| `open` | `pub fn open(path: [*:0]const u8, flags: u32) usize` |
| `openat` | `pub fn openat(dirfd: i32, path: [*:0]const u8, flags: u32, _: mode_t) usize` |
| `fd2path` | `pub fn fd2path(fd: i32, buf: [*]u8, nbuf: usize) usize` |
| `create` | `pub fn create(path: [*:0]const u8, omode: mode_t, perms: usize) usize` |
| `exit` | `pub fn exit(status: u8) noreturn` |
| `exits` | `pub fn exits(status: ?[*:0]const u8) noreturn` |
| `close` | `pub fn close(fd: i32) usize` |
| `brk_` | `pub fn brk_(addr: usize) i32` |
| `sbrk` | `pub fn sbrk(n: usize) usize` |

## os / plan9 / x86_64

| Function | Signature |
|----------|-----------|
| `syscall1` | `pub fn syscall1(sys: plan9.SYS, arg0: usize) usize` |
| `syscall2` | `pub fn syscall2(sys: plan9.SYS, arg0: usize, arg1: usize) usize` |
| `syscall3` | `pub fn syscall3(sys: plan9.SYS, arg0: usize, arg1: usize, arg2: usize) usize` |
| `syscall4` | `pub fn syscall4(sys: plan9.SYS, arg0: usize, arg1: usize, arg2: usize, arg3: usize) usize` |

## os / uefi

| Function | Signature |
|----------|-----------|
| `format` | `pub fn format(self: Guid, writer: *std.Io.Writer) std.Io.Writer.Error!void` |
| `eql` | `pub fn eql(a: Guid, b: Guid) bool` |
| `toEpoch` | `pub fn toEpoch(self: std.os.uefi.Time) u64` |
| `unexpectedStatus` | `pub fn unexpectedStatus(status: Status) UnexpectedError` |

## os / uefi / device_path

| Function | Signature |
|----------|-----------|
| `adrs` | `pub fn adrs(self: *const AdrDevicePath) []align(1) const u32` |
| `serial_number` | `pub fn serial_number(self: *const UsbWwidDevicePath) []align(1) const u16` |
| `getPath` | `pub fn getPath(self: *const FilePathDevicePath) [*:0]align(1) const u16` |
| `getDescription` | `pub fn getDescription(self: *const BBS101DevicePath) [*:0]const u8` |

## os / uefi / hii

| Function | Signature |
|----------|-----------|
| `getNarrowGlyphs` | `pub fn getNarrowGlyphs(self: *SimplifiedFontPackage) []NarrowGlyph` |

## os / uefi / protocol / absolute_pointer

| Function | Signature |
|----------|-----------|
| `reset` | `pub fn reset(self: *AbsolutePointer, verify: bool) ResetError!void` |
| `getState` | `pub fn getState(self: *const AbsolutePointer) GetStateError!State` |

## os / uefi / protocol / block_io

| Function | Signature |
|----------|-----------|
| `reset` | `pub fn reset(self: *Self, extended_verification: bool) ResetError!void` |
| `readBlocks` | `pub fn readBlocks(self: *Self, media_id: u32, lba: u64, buf: []u8) ReadBlocksError!void` |
| `writeBlocks` | `pub fn writeBlocks(self: *Self, media_id: u32, lba: u64, buf: []const u8) WriteBlocksError!void` |
| `flushBlocks` | `pub fn flushBlocks(self: *Self) FlushBlocksError!void` |

## os / uefi / protocol / device_path

| Function | Signature |
|----------|-----------|
| `next` | `pub fn next(self: *const DevicePath) ?*const DevicePath` |
| `size` | `pub fn size(self: *const DevicePath) usize` |
| `createFileDevicePath` | `pub fn createFileDevicePath( self: *const DevicePath, allocator: Allocator, path: []const u16, ) CreateFileDevicePathError!*const DevicePath` |
| `getDevicePath` | `pub fn getDevicePath(self: *const DevicePath) ?uefi.DevicePath` |
| `initSubtype` | `pub fn initSubtype(self: *const DevicePath, comptime TUnion: type) ?TUnion` |

## os / uefi / protocol / edid

| Function | Signature |
|----------|-----------|
| `getEdid` | `pub fn getEdid(self: *const Override, handle: Handle) GetEdidError!Edid` |

## os / uefi / protocol / file

| Function | Signature |
|----------|-----------|
| `open` | `pub fn open( self: *const File, file_name: [*:0]const u16, mode: OpenMode, create_attributes: Attributes, ) OpenError!*File` |
| `close` | `pub fn close(self: *File) CloseError!void` |
| `delete` | `pub fn delete(self: *File) uefi.UnexpectedError!bool` |
| `readSize` | `pub fn readSize(self: *File) ReadError!usize` |
| `read` | `pub fn read(self: *File, buffer: []u8) ReadError!usize` |
| `write` | `pub fn write(self: *File, buffer: []const u8) WriteError!usize` |
| `getPosition` | `pub fn getPosition(self: *const File) SeekError!u64` |
| `setPosition` | `pub fn setPosition(self: *File, position: u64) SeekError!void` |
| `getInfoSize` | `pub fn getInfoSize(self: *const File, comptime info: std.meta.Tag(Info)) GetInfoError!usize` |
| `getInfo` | `pub fn getInfo( self: *const File, comptime info: std.meta.Tag(Info), buffer: []align(@alignOf(@FieldType(Info, @tagName(info)))) u8, ) GetInfoError!*@FieldType(Info, @tagName(info))` |
| `setInfo` | `pub fn setInfo( self: *File, comptime info: std.meta.Tag(Info), data: *const @FieldType(Info, @tagName(info)), ) SetInfoError!void` |
| `flush` | `pub fn flush(self: *File) FlushError!void` |
| `getFileName` | `pub fn getFileName(self: *const Info.File) [*:0]const u16` |
| `getVolumeLabel` | `pub fn getVolumeLabel(self: *const FileSystem) [*:0]const u16` |
| `getVolumeLabel` | `pub fn getVolumeLabel(self: *const VolumeLabel) [*:0]const u16` |

## os / uefi / protocol / graphics_output

| Function | Signature |
|----------|-----------|
| `queryMode` | `pub fn queryMode(self: *const GraphicsOutput, mode_id: u32) QueryModeError!*Mode.Info` |
| `setMode` | `pub fn setMode(self: *GraphicsOutput, mode_id: u32) SetModeError!void` |
| `blt` | `pub fn blt( self: *GraphicsOutput, blt_buffer: ?[*]BltPixel, blt_operation: BltOperation, source_x: usize, source_y: usize, destination_x: usize, destination_y: usize, width: usize, height: usize, delta: usize, ) BltError!void` |

## os / uefi / protocol / hii_database

| Function | Signature |
|----------|-----------|
| `removePackageList` | `pub fn removePackageList(self: *HiiDatabase, handle: hii.Handle) RemovePackageListError!void` |
| `updatePackageList` | `pub fn updatePackageList( self: *HiiDatabase, handle: hii.Handle, buffer: *const hii.PackageList, ) UpdatePackageListError!void` |
| `listPackageLists` | `pub fn listPackageLists( self: *const HiiDatabase, package_type: u8, package_guid: ?*const Guid, handles: []hii.Handle, ) ListPackageListsError![]hii.Handle` |
| `exportPackageLists` | `pub fn exportPackageLists( self: *const HiiDatabase, handle: ?hii.Handle, buffer: []hii.PackageList, ) ExportPackageListError![]hii.PackageList` |

## os / uefi / protocol / hii_popup

| Function | Signature |
|----------|-----------|
| `createPopup` | `pub fn createPopup( self: *const HiiPopup, style: PopupStyle, popup_type: PopupType, handle: hii.Handle, msg: u16, ) CreatePopupError!PopupSelection` |

## os / uefi / protocol / ip6

| Function | Signature |
|----------|-----------|
| `getModeData` | `pub fn getModeData(self: *const Ip6) GetModeDataError!ModeData` |
| `configure` | `pub fn configure(self: *Ip6, ip6_config_data: *const Config) ConfigureError!void` |
| `disable` | `pub fn disable(self: *Ip6) ConfigureError!void` |
| `leaveAllGroups` | `pub fn leaveAllGroups(self: *Ip6) GroupsError!void` |
| `groups` | `pub fn groups( self: *Ip6, join_flag: JoinFlag, group_address: *const Address, ) GroupsError!void` |
| `routes` | `pub fn routes( self: *Ip6, delete_route: DeleteFlag, destination: ?*const Address, prefix_length: u8, gateway_address: ?*const Address, ) RoutesError!void` |
| `neighbors` | `pub fn neighbors( self: *Ip6, delete_flag: DeleteFlag, target_ip6_address: *const Address, target_link_address: ?*const MacAddress, timeout: u32, override: bool, ) NeighborsError!void` |
| `transmit` | `pub fn transmit(self: *Ip6, token: *CompletionToken) TransmitError!void` |
| `receive` | `pub fn receive(self: *Ip6, token: *CompletionToken) ReceiveError!void` |
| `cancel` | `pub fn cancel(self: *Ip6, token: ?*CompletionToken) CancelError!void` |
| `poll` | `pub fn poll(self: *Ip6) PollError!bool` |

## os / uefi / protocol / ip6_config

| Function | Signature |
|----------|-----------|
| `setData` | `pub fn setData( self: *const Ip6Config, comptime data_type: std.meta.Tag(DataType), payload: *const @FieldType(DataType, @tagName(data_type)), ) SetDataError!void` |
| `getData` | `pub fn getData( self: *const Ip6Config, comptime data_type: std.meta.Tag(DataType), ) GetDataError!@FieldType(DataType, @tagName(data_type))` |
| `registerDataNotify` | `pub fn registerDataNotify( self: *const Ip6Config, data_type: DataType, event: Event, ) RegisterDataNotifyError!void` |
| `unregisterDataNotify` | `pub fn unregisterDataNotify( self: *const Ip6Config, data_type: DataType, event: Event, ) UnregisterDataNotifyError!void` |

## os / uefi / protocol / loaded_image

| Function | Signature |
|----------|-----------|
| `unload` | `pub fn unload(self: *LoadedImage, handle: Handle) UnloadError!void` |

## os / uefi / protocol / managed_network

| Function | Signature |
|----------|-----------|
| `getModeData` | `pub fn getModeData(self: *const ManagedNetwork) GetModeDataError!GetModeDataData` |
| `configure` | `pub fn configure(self: *ManagedNetwork, mnp_config_data: ?*const Config) ConfigureError!void` |
| `mcastIpToMac` | `pub fn mcastIpToMac( self: *ManagedNetwork, ipv6flag: bool, ipaddress: *const uefi.IpAddress, ) McastIpToMacError!MacAddress` |
| `groups` | `pub fn groups( self: *ManagedNetwork, join_flag: bool, mac_address: ?*const MacAddress, ) GroupsError!void` |
| `transmit` | `pub fn transmit(self: *ManagedNetwork, token: *CompletionToken) TransmitError!void` |
| `receive` | `pub fn receive(self: *ManagedNetwork, token: *CompletionToken) TransmitError!void` |
| `cancel` | `pub fn cancel(self: *ManagedNetwork, token: ?*const CompletionToken) CancelError!void` |
| `poll` | `pub fn poll(self: *ManagedNetwork) PollError!void` |
| `createChild` | `pub fn createChild(self: *const ServiceBinding, handle: *?Handle) Status` |
| `destroyChild` | `pub fn destroyChild(self: *const ServiceBinding, handle: Handle) Status` |
| `getFragments` | `pub fn getFragments(self: *TransmitData) []Fragment` |

## os / uefi / protocol / rng

| Function | Signature |
|----------|-----------|
| `getInfo` | `pub fn getInfo(self: *const Rng, list: []align(8) Guid) GetInfoError![]align(8) Guid` |
| `getRNG` | `pub fn getRNG(self: *const Rng, algo: ?*align(8) const Guid, value: []u8) GetRNGError!void` |

## os / uefi / protocol / serial_io

| Function | Signature |
|----------|-----------|
| `reset` | `pub fn reset(self: *SerialIo) ResetError!void` |
| `setAttribute` | `pub fn setAttribute( self: *SerialIo, baud_rate: u64, receiver_fifo_depth: u32, timeout: u32, parity: ParityType, data_bits: u8, stop_bits: StopBitsType, ) SetAttributeError!void` |
| `setControl` | `pub fn setControl(self: *SerialIo, control: u32) SetControlError!void` |
| `getControl` | `pub fn getControl(self: *SerialIo) GetControlError!u32` |
| `write` | `pub fn write(self: *SerialIo, buffer: []const u8) WriteError!usize` |
| `read` | `pub fn read(self: *SerialIo, buffer: []u8) ReadError!usize` |

## os / uefi / protocol / service_binding

| Function | Signature |
|----------|-----------|
| `ServiceBinding` | `pub fn ServiceBinding(service_guid: Guid) type` |
| `createChild` | `pub fn createChild(self: *Self) CreateChildError!Handle` |
| `addToHandle` | `pub fn addToHandle(self: *Self, handle: Handle) CreateChildError!void` |
| `destroyChild` | `pub fn destroyChild(self: *Self, handle: Handle) DestroyChildError!void` |

## os / uefi / protocol / simple_file_system

| Function | Signature |
|----------|-----------|
| `openVolume` | `pub fn openVolume(self: *const SimpleFileSystem) OpenVolumeError!*File` |

## os / uefi / protocol / simple_network

| Function | Signature |
|----------|-----------|
| `start` | `pub fn start(self: *SimpleNetwork) StartError!void` |
| `stop` | `pub fn stop(self: *SimpleNetwork) StopError!void` |
| `initialize` | `pub fn initialize( self: *SimpleNetwork, extra_rx_buffer_size: usize, extra_tx_buffer_size: usize, ) InitializeError!void` |
| `reset` | `pub fn reset(self: *SimpleNetwork, extended_verification: bool) ResetError!void` |
| `shutdown` | `pub fn shutdown(self: *SimpleNetwork) ShutdownError!void` |
| `receiveFilters` | `pub fn receiveFilters( self: *SimpleNetwork, enable: ReceiveFilter, disable: ReceiveFilter, reset_mcast_filter: bool, mcast_filter: ?[]const MacAddress, ) ReceiveFiltersError!void` |
| `stationAddress` | `pub fn stationAddress( self: *SimpleNetwork, reset_flag: bool, new: ?*const MacAddress, ) StationAddressError!void` |
| `resetStatistics` | `pub fn resetStatistics(self: *SimpleNetwork) StatisticsError!void` |
| `statistics` | `pub fn statistics(self: *SimpleNetwork, reset_flag: bool) StatisticsError!Statistics` |
| `mcastIpToMac` | `pub fn mcastIpToMac( self: *SimpleNetwork, ipv6: bool, ip: *const anyopaque, ) McastIpToMacError!MacAddress` |
| `nvData` | `pub fn nvData( self: *SimpleNetwork, read_write: NvDataOperation, offset: usize, buffer: []u8, ) NvDataError!void` |
| `getStatus` | `pub fn getStatus( self: *SimpleNetwork, interrupt_status: ?*InterruptStatus, recycled_tx_buf: ?*?[*]u8, ) GetStatusError!void` |
| `transmit` | `pub fn transmit( self: *SimpleNetwork, header_size: usize, buffer: []const u8, src_addr: ?*const MacAddress, dest_addr: ?*const MacAddress, protocol: ?*const u16, ) TransmitError!void` |
| `receive` | `pub fn receive(self: *SimpleNetwork, buffer: []u8) ReceiveError!Packet` |

## os / uefi / protocol / simple_pointer

| Function | Signature |
|----------|-----------|
| `reset` | `pub fn reset(self: *SimplePointer, verify: bool) ResetError!void` |
| `getState` | `pub fn getState(self: *const SimplePointer) GetStateError!State` |

## os / uefi / protocol / simple_text_input

| Function | Signature |
|----------|-----------|
| `reset` | `pub fn reset(self: *SimpleTextInput, verify: bool) ResetError!void` |
| `readKeyStroke` | `pub fn readKeyStroke(self: *SimpleTextInput) ReadKeyStrokeError!Key.Input` |

## os / uefi / protocol / simple_text_input_ex

| Function | Signature |
|----------|-----------|
| `reset` | `pub fn reset(self: *SimpleTextInputEx, verify: bool) ResetError!void` |
| `readKeyStroke` | `pub fn readKeyStroke(self: *SimpleTextInputEx) ReadKeyStrokeError!Key` |
| `setState` | `pub fn setState(self: *SimpleTextInputEx, state: *const Key.State.Toggle) SetStateError!void` |
| `registerKeyNotify` | `pub fn registerKeyNotify( self: *SimpleTextInputEx, key_data: *const Key, notify: *const fn (*const Key) callconv(cc) Status, ) RegisterKeyNotifyError!uefi.Handle` |
| `unregisterKeyNotify` | `pub fn unregisterKeyNotify( self: *SimpleTextInputEx, handle: uefi.Handle, ) UnregisterKeyNotifyError!void` |

## os / uefi / protocol / simple_text_output

| Function | Signature |
|----------|-----------|
| `reset` | `pub fn reset(self: *SimpleTextOutput, verify: bool) ResetError!void` |
| `outputString` | `pub fn outputString(self: *SimpleTextOutput, msg: [*:0]const u16) OutputStringError!bool` |
| `testString` | `pub fn testString(self: *const SimpleTextOutput, msg: [*:0]const u16) uefi.UnexpectedError!bool` |
| `queryMode` | `pub fn queryMode(self: *const SimpleTextOutput, mode_number: usize) QueryModeError!Geometry` |
| `setMode` | `pub fn setMode(self: *SimpleTextOutput, mode_number: usize) SetModeError!void` |
| `setAttribute` | `pub fn setAttribute(self: *SimpleTextOutput, attribute: Attribute) SetAttributeError!void` |
| `clearScreen` | `pub fn clearScreen(self: *SimpleTextOutput) ClearScreenError!void` |
| `setCursorPosition` | `pub fn setCursorPosition( self: *SimpleTextOutput, column: usize, row: usize, ) SetCursorPositionError!void` |
| `enableCursor` | `pub fn enableCursor(self: *SimpleTextOutput, visible: bool) EnableCursorError!void` |

## os / uefi / protocol / udp6

| Function | Signature |
|----------|-----------|
| `getModeData` | `pub fn getModeData(self: *const Udp6) GetModeDataError!ModeData` |
| `configure` | `pub fn configure(self: *Udp6, udp6_config_data: ?*const Config) ConfigureError!void` |
| `groups` | `pub fn groups( self: *Udp6, join_flag: JoinFlag, multicast_address: ?*const Ip6.Address, ) GroupsError!void` |
| `transmit` | `pub fn transmit(self: *Udp6, token: *CompletionToken) TransmitError!void` |
| `receive` | `pub fn receive(self: *Udp6, token: *CompletionToken) ReceiveError!void` |
| `cancel` | `pub fn cancel(self: *Udp6, token: ?*CompletionToken) CancelError!void` |
| `poll` | `pub fn poll(self: *Udp6) PollError!void` |
| `getFragments` | `pub fn getFragments(self: *ReceiveData) []Fragment` |
| `getFragments` | `pub fn getFragments(self: *TransmitData) []Fragment` |

## os / uefi / status

| Function | Signature |
|----------|-----------|
| `err` | `pub fn err(self: Status) Error!void` |
| `fromError` | `pub fn fromError(e: Error) Status` |

## os / uefi / tables

| Function | Signature |
|----------|-----------|
| `fromOem` | `pub fn fromOem(value: Oem) MemoryType` |
| `toOem` | `pub fn toOem(memtype: MemoryType) ?Oem` |
| `fromVendor` | `pub fn fromVendor(value: Vendor) MemoryType` |
| `toVendor` | `pub fn toVendor(memtype: MemoryType) ?Vendor` |
| `format` | `pub fn format(self: MemoryType, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `iterator` | `pub fn iterator(self: MemoryMapSlice) MemoryDescriptorIterator` |
| `get` | `pub fn get(self: MemoryMapSlice, index: usize) ?*MemoryDescriptor` |
| `getUnchecked` | `pub fn getUnchecked(self: MemoryMapSlice, index: usize) *MemoryDescriptor` |
| `next` | `pub fn next(self: *MemoryDescriptorIterator) ?*MemoryDescriptor` |
| `fromBits` | `pub fn fromBits(bits: Bits) OpenProtocolAttributes` |
| `toBits` | `pub fn toBits(self: OpenProtocolAttributes) Bits` |

## os / uefi / tables / boot_services

| Function | Signature |
|----------|-----------|
| `allocatePages` | `pub fn allocatePages( self: *BootServices, location: AllocateLocation, mem_type: MemoryType, pages: usize, ) AllocatePagesError![]align(4096) Page` |
| `freePages` | `pub fn freePages(self: *BootServices, pages: []align(4096) Page) FreePagesError!void` |
| `getMemoryMapInfo` | `pub fn getMemoryMapInfo(self: *const BootServices) uefi.UnexpectedError!MemoryMapInfo` |
| `getMemoryMap` | `pub fn getMemoryMap( self: *const BootServices, buffer: []align(@alignOf(MemoryDescriptor)) u8, ) GetMemoryMapError!MemoryMapSlice` |
| `allocatePool` | `pub fn allocatePool( self: *BootServices, pool_type: MemoryType, size: usize, ) AllocatePoolError![]align(8) u8` |
| `freePool` | `pub fn freePool(self: *BootServices, ptr: [*]align(8) u8) FreePoolError!void` |
| `createEvent` | `pub fn createEvent( self: *BootServices, event_type: uefi.EventType, notify_opts: NotifyOpts, ) CreateEventError!Event` |
| `setTimer` | `pub fn setTimer( self: *BootServices, event: Event, @"type": TimerDelay, trigger_time: u64, ) SetTimerError!void` |
| `waitForEvent` | `pub fn waitForEvent( self: *BootServices, events: []const Event, ) WaitForEventError!struct` |
| `signalEvent` | `pub fn signalEvent(self: *BootServices, event: Event) uefi.UnexpectedError!void` |
| `closeEvent` | `pub fn closeEvent(self: *BootServices, event: Event) uefi.UnexpectedError!void` |
| `checkEvent` | `pub fn checkEvent(self: *BootServices, event: Event) CheckEventError!bool` |
| `installProtocolInterface` | `pub fn installProtocolInterface( self: *BootServices, handle: ?Handle, interface: anytype, ) InstallProtocolInterfacesError!Handle` |
| `reinstallProtocolInterface` | `pub fn reinstallProtocolInterface( self: *BootServices, handle: Handle, Protocol: type, old: ?*const Protocol, new: ?*const Protocol, ) ReinstallProtocolInterfaceError!void` |
| `uninstallProtocolInterface` | `pub fn uninstallProtocolInterface( self: *BootServices, handle: Handle, interface: anytype, ) UninstallProtocolInterfacesError!void` |
| `handleProtocol` | `pub fn handleProtocol( self: *BootServices, Protocol: type, handle: Handle, ) HandleProtocolError!?*Protocol` |
| `registerProtocolNotify` | `pub fn registerProtocolNotify( self: *BootServices, Protocol: type, event: Event, ) RegisterProtocolNotifyError!EventRegistration` |
| `locateHandleLen` | `pub fn locateHandleLen(self: *const BootServices, search: LocateSearch) NumHandlesError!usize` |
| `locateHandle` | `pub fn locateHandle( self: *BootServices, search: LocateSearch, buffer: []Handle, ) LocateHandleError![]Handle` |
| `locateDevicePath` | `pub fn locateDevicePath( self: *const BootServices, device_path: *const DevicePathProtocol, Protocol: type, ) LocateHandleError!?struct` |
| `installConfigurationTable` | `pub fn installConfigurationTable( self: *BootServices, guid: *const Guid, table: *anyopaque, ) InstallConfigurationTableError!void` |
| `uninstallConfigurationTable` | `pub fn uninstallConfigurationTable( self: *BootServices, guid: *const Guid, ) UninstallConfigurationTableError!void` |
| `loadImage` | `pub fn loadImage( self: *BootServices, boot_policy: bool, parent_image: Handle, source: LoadImageSource, ) LoadImageError!Handle` |
| `startImage` | `pub fn startImage(self: *BootServices, image: Handle) StartImageError!ImageExitData` |
| `exit` | `pub fn exit( self: *BootServices, handle: Handle, status: Status, message: ?[:0]const u16, ) ExitError!void` |
| `exitWithData` | `pub fn exitWithData( self: *BootServices, handle: Handle, status: Status, data: []align(2) const u8, ) ExitError!void` |
| `unloadImage` | `pub fn unloadImage( self: *BootServices, image: Handle, ) Status.Error!Status` |
| `exitBootServices` | `pub fn exitBootServices( self: *BootServices, image: Handle, map_key: MemoryMapKey, ) ExitBootServicesError!void` |
| `getNextMonotonicCount` | `pub fn getNextMonotonicCount( self: *const BootServices, count: *u64, ) GetNextMonotonicCountError!void` |
| `stall` | `pub fn stall(self: *const BootServices, microseconds: usize) uefi.UnexpectedError!void` |
| `setWatchdogTimer` | `pub fn setWatchdogTimer( self: *BootServices, timeout: usize, watchdog_code: u64, data: ?[]const u16, ) SetWatchdogTimerError!void` |
| `connectController` | `pub fn connectController( self: *BootServices, controller: Handle, driver_image: ?[*:null]?Handle, remaining_device_path: ?*const DevicePathProtocol, recursive: bool, ) ConnectControllerError!void` |
| `disconnectController` | `pub fn disconnectController( self: *BootServices, controller: Handle, driver_image: ?Handle, child: ?Handle, ) DisconnectControllerError!void` |
| `openProtocol` | `pub fn openProtocol( self: *BootServices, Protocol: type, handle: Handle, attributes: OpenProtocolArgs, ) OpenProtocolError!?*Protocol` |
| `closeProtocol` | `pub fn closeProtocol( self: *BootServices, handle: Handle, Protocol: type, agent: Handle, controller: ?Handle, ) CloseProtocolError!void` |
| `openProtocolInformation` | `pub fn openProtocolInformation( self: *const BootServices, handle: Handle, Protocol: type, ) OpenProtocolInformationError!?[]ProtocolInformationEntry` |
| `protocolsPerHandle` | `pub fn protocolsPerHandle( self: *const BootServices, handle: Handle, ) ProtocolsPerHandleError![]*const Guid` |
| `locateHandleBuffer` | `pub fn locateHandleBuffer( self: *const BootServices, search: LocateSearch, ) LocateHandleBufferError!?[]Handle` |
| `locateProtocol` | `pub fn locateProtocol( self: *const BootServices, Protocol: type, registration: ?EventRegistration, ) LocateProtocolError!?*Protocol` |
| `installProtocolInterfaces` | `pub fn installProtocolInterfaces( self: *BootServices, handle: ?Handle, interfaces: anytype, ) InstallProtocolInterfacesError!Handle` |
| `uninstallProtocolInterfaces` | `pub fn uninstallProtocolInterfaces( self: *BootServices, handle: Handle, interfaces: anytype, ) UninstallProtocolInterfacesError!void` |
| `calculateCrc32` | `pub fn calculateCrc32( self: *const BootServices, data: []const u8, ) CalculateCrc32Error!u32` |

## os / uefi / tables / runtime_services

| Function | Signature |
|----------|-----------|
| `getTime` | `pub fn getTime( self: *const RuntimeServices, ) GetTimeError!struct` |
| `setTime` | `pub fn setTime(self: *RuntimeServices, time: *const Time) SetTimeError!void` |
| `getWakeupTime` | `pub fn getWakeupTime( self: *const RuntimeServices, ) GetWakeupTimeError!GetWakeupTime` |
| `setWakeupTime` | `pub fn setWakeupTime( self: *RuntimeServices, set: SetWakeupTime, ) SetWakeupTimeError!void` |
| `setVirtualAddressMap` | `pub fn setVirtualAddressMap( self: *RuntimeServices, map: MemoryMapSlice, ) SetVirtualAddressMapError!void` |
| `convertPointer` | `pub fn convertPointer( self: *const RuntimeServices, comptime disposition: DebugDisposition, cvt: @FieldType(PointerConversion, @tagName(disposition)), ) ConvertPointerError!?@FieldType(PointerConversion, @tagName(disposition))` |
| `getVariableSize` | `pub fn getVariableSize( self: *const RuntimeServices, name: [*:0]const u16, guid: *const Guid, ) GetVariableSizeError!?struct` |
| `getVariable` | `pub fn getVariable( self: *const RuntimeServices, name: [*:0]const u16, guid: *const Guid, buffer: []u8, ) GetVariableError!?struct` |
| `variableNameIterator` | `pub fn variableNameIterator( self: *const RuntimeServices, buffer: []u16, ) VariableNameIterator` |
| `setVariable` | `pub fn setVariable( self: *RuntimeServices, name: [*:0]const u16, guid: *const Guid, attributes: VariableAttributes, data: []const u8, ) SetVariableError!void` |
| `getNextHighMonotonicCount` | `pub fn getNextHighMonotonicCount(self: *const RuntimeServices) GetNextHighMonotonicCountError!u32` |
| `resetSystem` | `pub fn resetSystem( self: *RuntimeServices, reset_type: ResetType, reset_status: Status, data: ?[]align(2) const u8, ) noreturn` |
| `updateCapsule` | `pub fn updateCapsule( self: *RuntimeServices, capsules: []*const CapsuleHeader, scatter_gather_list: PhysicalAddress, ) UpdateCapsuleError!void` |
| `queryCapsuleCapabilities` | `pub fn queryCapsuleCapabilities( self: *const RuntimeServices, capsules: []*const CapsuleHeader, ) QueryCapsuleCapabilitiesError!struct` |
| `queryVariableInfo` | `pub fn queryVariableInfo( self: *const RuntimeServices, // Note: .append_write is ignored attributes: VariableAttributes, ) QueryVariableInfoError!VariableInfo` |
| `payloadConst` | `pub fn payloadConst(self: *const VariableAuthentication3) []const u8` |
| `payload` | `pub fn payload(self: *VariableAuthentication3) []u8` |
| `nextSize` | `pub fn nextSize(self: *VariableNameIterator) NextSizeError!?usize` |
| `next` | `pub fn next( self: *VariableNameIterator, ) IterateVariableNameError!?[:0]const u16` |

## os / windows

| Function | Signature |
|----------|-----------|
| `construct` | `pub fn construct(num: NUM, thread: bool, input: bool, additive: bool) ULONG_PTR` |
| `getVolumeLabel` | `pub fn getVolumeLabel(fvi: *const FS_VOLUME_INFORMATION) []const WCHAR` |
| `fileName` | `pub fn fileName(info: *INFORMATION) []WCHAR` |
| `fileName` | `pub fn fileName(info: *INFORMATION) []WCHAR` |
| `fileName` | `pub fn fileName(info: *INFORMATION) []WCHAR` |
| `init` | `pub fn init(opts: struct { Timeout: ?LARGE_INTEGER = null, Name: []const WCHAR, }) WAIT_FOR_BUFFER` |
| `getName` | `pub fn getName(fpwfb: *const WAIT_FOR_BUFFER) []const WCHAR` |
| `toBuffer` | `pub fn toBuffer(fpwfb: *const WAIT_FOR_BUFFER) []const u8` |
| `init` | `pub fn init(opts: struct { Flags: FLAGS = .{}, RootDirectory: ?HANDLE = null, FileName: []const WCHAR, }) RENAME_INFORMATION` |
| `getFileName` | `pub fn getFileName(ri: *const RENAME_INFORMATION) []const WCHAR` |
| `toBuffer` | `pub fn toBuffer(fri: *RENAME_INFORMATION) []u8` |
| `GET_CP` | `pub fn GET_CP(mode: INFO.CP.MODE) Header.With(INFO.CP)` |
| `SET_MODE` | `pub fn SET_MODE(mode: DWORD) Header.With(DWORD)` |
| `WRITE` | `pub fn WRITE(mode: INFO.WRITE.MODE) Header.With(INFO.WRITE)` |
| `FILL` | `pub fn FILL(with: INFO.FILL.WITH, len: DWORD, coord: COORD) Header.With(INFO.FILL)` |
| `SET_CP` | `pub fn SET_CP(mode: INFO.CP.MODE, cp: UINT) Header.With(INFO.CP)` |
| `SET_CURSOR_POSITION` | `pub fn SET_CURSOR_POSITION(coord: COORD) Header.With(COORD)` |
| `SET_TEXT_ATTRIBUTE` | `pub fn SET_TEXT_ATTRIBUTE(attribute: WORD) Header.With(WORD)` |
| `READ_OUTPUT_CHARACTER` | `pub fn READ_OUTPUT_CHARACTER( coord: COORD, mode: INFO.READ_OUTPUT_CHARACTER.MODE, ) Header.With(INFO.READ_OUTPUT_CHARACTER)` |
| `Request` | `pub fn Request(comptime in_len: u32, comptime out_len: u32) type` |
| `init` | `pub fn init( handle: ?HANDLE, in: [in_len]InputBuffer, out: [out_len]OutputBuffer, ) @This()` |
| `With` | `pub fn With(comptime Data: type) type` |
| `init` | `pub fn init(operation: Operation, data: Data) @This()` |
| `request` | `pub fn request( with: *@This(), file: ?Io.File, comptime in_len: u32, in: [in_len]InputBuffer, comptime out_len: u32, out: [out_len]OutputBuffer, ) Request(1 + in_len, 1 + out_len)` |
| `operate` | `pub fn operate(with: *@This(), io: Io, file: ?Io.File) Io.Cancelable!NTSTATUS` |
| `WSABUF` | `pub fn WSABUF(comptime mutability: Mutability) type` |
| `WCI` | `pub inline fn WCI(index: u1) IO_REPARSE_TAG` |
| `CLOUD` | `pub inline fn CLOUD(index: u4) IO_REPARSE_TAG` |
| `WCI_LINK` | `pub inline fn WCI_LINK(index: u1) IO_REPARSE_TAG` |
| `fromProtection` | `pub fn fromProtection(protection: std.process.MemoryProtection) ?PAGE` |
| `GetProcessHeap` | `pub fn GetProcessHeap() ?*HEAP` |
| `GetCurrentProcess` | `pub fn GetCurrentProcess() HANDLE` |
| `GetCurrentProcessId` | `pub fn GetCurrentProcessId() DWORD` |
| `GetCurrentThread` | `pub fn GetCurrentThread() HANDLE` |
| `GetCurrentThreadId` | `pub fn GetCurrentThreadId() DWORD` |
| `GetLastError` | `pub fn GetLastError() Win32Error` |
| `CloseHandle` | `pub fn CloseHandle(hObject: HANDLE) void` |
| `teb` | `pub fn teb() *TEB` |
| `peb` | `pub fn peb() *PEB` |
| `fromSysTime` | `pub fn fromSysTime(hns: i64) Io.Timestamp` |
| `toSysTime` | `pub fn toSysTime(ns: Io.Timestamp) i64` |
| `toUpperWtf16` | `pub inline fn toUpperWtf16(c: u16) u16` |
| `eqlIgnoreCaseWtf16` | `pub fn eqlIgnoreCaseWtf16(a: []const u16, b: []const u16) bool` |
| `eqlIgnoreCaseWtf8` | `pub fn eqlIgnoreCaseWtf8(a: []const u8, b: []const u8) bool` |
| `removeDotDirsSanitized` | `pub fn removeDotDirsSanitized(comptime T: type, path: []T) RemoveDotDirsError!usize` |
| `normalizePath` | `pub fn normalizePath(comptime T: type, path: []T) RemoveDotDirsError!usize` |
| `hasCommonNtPrefix` | `pub fn hasCommonNtPrefix(comptime T: type, path: []const T) bool` |
| `ntToWin32Namespace` | `pub fn ntToWin32Namespace(path: []const u16, out: []u16) error` |
| `unexpectedError` | `pub fn unexpectedError(err: Win32Error) UnexpectedError` |
| `unexpectedStatus` | `pub fn unexpectedStatus(status: NTSTATUS) UnexpectedError` |
| `statusBug` | `pub fn statusBug(status: NTSTATUS) UnexpectedError` |
| `errorBug` | `pub fn errorBug(err: Win32Error) UnexpectedError` |
| `init` | `pub fn init(string: []const C) @This()` |
| `initZ` | `pub fn initZ(string: [:0]const C) @This()` |
| `isEmpty` | `pub fn isEmpty(string: *const @This()) bool` |
| `slice` | `pub fn slice(string: *const @This()) []C` |
| `sliceZ` | `pub fn sliceZ(string: *const @This()) [:0]C` |
| `toBool` | `pub fn toBool(b: @This()) bool` |
| `fromBool` | `pub fn fromBool(b: bool) @This()` |
| `parse` | `pub fn parse(s: []const u8) GUID` |
| `parseNoBraces` | `pub fn parseNoBraces(s: []const u8) !GUID` |
| `format` | `pub fn format(self: GUID, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `data` | `pub fn data(info: *const PARTIAL_INFORMATION) []const UCHAR` |
| `getRegs` | `pub fn getRegs(ctx: *const CONTEXT) struct` |
| `getRegs` | `pub fn getRegs(ctx: *const CONTEXT) struct` |
| `setIp` | `pub fn setIp(ctx: *CONTEXT, ip: usize) void` |
| `setSp` | `pub fn setSp(ctx: *CONTEXT, sp: usize) void` |
| `getRegs` | `pub fn getRegs(ctx: *const CONTEXT) struct` |
| `setIp` | `pub fn setIp(ctx: *CONTEXT, ip: usize) void` |
| `setSp` | `pub fn setSp(ctx: *CONTEXT, sp: usize) void` |
| `getRegs` | `pub fn getRegs(ctx: *const CONTEXT) struct` |
| `setIp` | `pub fn setIp(ctx: *CONTEXT, ip: usize) void` |
| `setSp` | `pub fn setSp(ctx: *CONTEXT, sp: usize) void` |
| `FileInformationIterator` | `pub fn FileInformationIterator(comptime FileInformationType: type) type` |
| `next` | `pub fn next(self: *@This()) ?*FileInformationType` |
| `IsProcessorFeaturePresent` | `pub fn IsProcessorFeaturePresent(feature: PF) bool` |
| `wtf8ToWtf16Le` | `pub fn wtf8ToWtf16Le(wtf16le: []u16, wtf8: []const u8) error` |
| `getSystemDirectoryWtf16Le` | `pub fn getSystemDirectoryWtf16Le() [:0]const u16` |

## os / windows / crypt32

| Function | Signature |
|----------|-----------|
| `fromString` | `pub fn fromString(str: LPCSTR) PROV` |
| `fromHandle` | `pub fn fromHandle(handle: HANDLE) HCERTCHAINENGINE` |
| `fromString` | `pub fn fromString(str: LPCSTR) POLICY` |

## os / windows / nls

| Function | Signature |
|----------|-----------|
| `upcaseW` | `pub fn upcaseW(c: u16) u16` |

## pie

| Function | Signature |
|----------|-----------|
| `relocate` | `pub fn relocate(phdrs: []const elf.ElfN.Phdr) void` |

## posix

| Function | Signature |
|----------|-----------|
| `reboot` | `pub fn reboot(cmd: RebootCommand) RebootError!void` |
| `raise` | `pub fn raise(sig: SIG) RaiseError!void` |
| `kill` | `pub fn kill(pid: pid_t, sig: SIG) KillError!void` |
| `read` | `pub fn read(fd: fd_t, buf: []u8) ReadError!usize` |
| `openat` | `pub fn openat(dir_fd: fd_t, file_path: []const u8, flags: O, mode: mode_t) OpenError!fd_t` |
| `openatZ` | `pub fn openatZ(dir_fd: fd_t, file_path: [*:0]const u8, flags: O, mode: mode_t) OpenError!fd_t` |
| `getppid` | `pub fn getppid() pid_t` |
| `getpeername` | `pub fn getpeername(sock: socket_t, addr: *sockaddr, addrlen: *socklen_t) GetSockNameError!void` |
| `fanotify_init` | `pub fn fanotify_init(flags: std.os.linux.fanotify.InitFlags, event_f_flags: u32) FanotifyInitError!i32` |
| `fanotify_mark` | `pub fn fanotify_mark( fanotify_fd: fd_t, flags: std.os.linux.fanotify.MarkFlags, mask: std.os.linux.fanotify.MarkMask, dirfd: fd_t, pathname: ?[]const u8, ) FanotifyMarkError!void` |
| `fanotify_markZ` | `pub fn fanotify_markZ( fanotify_fd: fd_t, flags: std.os.linux.fanotify.MarkFlags, mask: std.os.linux.fanotify.MarkMask, dirfd: fd_t, pathname: ?[*:0]const u8, ) FanotifyMarkError!void` |
| `mmap` | `pub fn mmap( ptr: ?[*]align(page_size_min) u8, length: usize, prot: PROT, flags: MAP, fd: fd_t, offset: u64, ) MMapError![]align(page_size_min) u8` |
| `munmap` | `pub fn munmap(memory: []align(page_size_min) const u8) void` |
| `mremap` | `pub fn mremap( old_address: ?[*]align(page_size_min) u8, old_len: usize, new_len: usize, flags: system.MREMAP, new_address: ?[*]align(page_size_min) u8, ) MRemapError![]align(page_size_min) u8` |
| `msync` | `pub fn msync(memory: []align(page_size_min) u8, flags: i32) MSyncError!void` |
| `sysctl` | `pub fn sysctl( name: []const c_int, oldp: ?*anyopaque, oldlenp: ?*usize, newp: ?*anyopaque, newlen: usize, ) SysCtlError!void` |
| `getSelfPhdrs` | `pub fn getSelfPhdrs() []std.elf.ElfN.Phdr` |
| `dl_iterate_phdr` | `pub fn dl_iterate_phdr( context: anytype, comptime Error: type, comptime callback: fn (info: *dl_phdr_info, size: usize, context: @TypeOf(context)) Error!void, ) Error!void` |
| `sched_getaffinity` | `pub fn sched_getaffinity(pid: pid_t) SchedGetAffinityError!cpu_set_t` |
| `sigaltstack` | `pub fn sigaltstack(ss: ?*const stack_t, old_ss: ?*stack_t) SigaltstackError!void` |
| `sigfillset` | `pub fn sigfillset() sigset_t` |
| `sigemptyset` | `pub fn sigemptyset() sigset_t` |
| `sigaddset` | `pub fn sigaddset(set: *sigset_t, sig: SIG) void` |
| `sigdelset` | `pub fn sigdelset(set: *sigset_t, sig: SIG) void` |
| `sigismember` | `pub fn sigismember(set: *const sigset_t, sig: SIG) bool` |
| `sigaction` | `pub fn sigaction(sig: SIG, noalias act: ?*const Sigaction, noalias oact: ?*Sigaction) void` |
| `sigprocmask` | `pub fn sigprocmask(flags: u32, noalias set: ?*const sigset_t, noalias oldset: ?*sigset_t) void` |
| `gethostname` | `pub fn gethostname(name_buffer: *[HOST_NAME_MAX]u8) GetHostNameError![]u8` |
| `uname` | `pub fn uname() utsname` |
| `poll` | `pub fn poll(fds: []pollfd, timeout: i32) PollError!usize` |
| `ppoll` | `pub fn ppoll(fds: []pollfd, timeout: ?*const timespec, mask: ?*const sigset_t) PPollError!usize` |
| `setsockopt` | `pub fn setsockopt(fd: socket_t, level: i32, optname: u32, opt: []const u8) SetSockOptError!void` |
| `memfd_createZ` | `pub fn memfd_createZ(name: [*:0]const u8, flags: u32) MemFdCreateError!fd_t` |
| `memfd_create` | `pub fn memfd_create(name: []const u8, flags: u32) MemFdCreateError!fd_t` |
| `getrusage` | `pub fn getrusage(who: i32) rusage` |
| `tcgetattr` | `pub fn tcgetattr(handle: fd_t) TermiosGetError!termios` |
| `tcsetattr` | `pub fn tcsetattr(handle: fd_t, optional_action: TCSA, termios_p: termios) TermiosSetError!void` |
| `tcgetpgrp` | `pub fn tcgetpgrp(handle: fd_t) TermioGetPgrpError!pid_t` |
| `tcsetpgrp` | `pub fn tcsetpgrp(handle: fd_t, pgrp: pid_t) TermioSetPgrpError!void` |
| `signalfd` | `pub fn signalfd(fd: fd_t, mask: *const sigset_t, flags: u32) !fd_t` |
| `sync` | `pub fn sync() void` |
| `syncfs` | `pub fn syncfs(fd: fd_t) SyncError!void` |
| `fdatasync` | `pub fn fdatasync(fd: fd_t) SyncError!void` |
| `prctl` | `pub fn prctl(option: PR, args: anytype) PrctlError!u31` |
| `getrlimit` | `pub fn getrlimit(resource: rlimit_resource) GetrlimitError!rlimit` |
| `setrlimit` | `pub fn setrlimit(resource: rlimit_resource, limits: rlimit) SetrlimitError!void` |
| `mincore` | `pub fn mincore(ptr: [*]align(page_size_min) u8, length: usize, vec: [*]u8) MincoreError!void` |
| `madvise` | `pub fn madvise(ptr: [*]align(page_size_min) u8, length: usize, advice: u32) MadviseError!void` |
| `perf_event_open` | `pub fn perf_event_open( attr: *system.perf_event_attr, pid: pid_t, cpu: i32, group_fd: fd_t, flags: usize, ) PerfEventOpenError!fd_t` |
| `ptrace` | `pub fn ptrace(request: u32, pid: pid_t, addr: usize, data: usize) PtraceError!void` |
| `name_to_handle_at` | `pub fn name_to_handle_at( dirfd: fd_t, pathname: []const u8, handle: *std.os.linux.file_handle, mount_id: *i32, flags: u32, ) NameToFileHandleAtError!void` |
| `name_to_handle_atZ` | `pub fn name_to_handle_atZ( dirfd: fd_t, pathname_z: [*:0]const u8, handle: *std.os.linux.file_handle, mount_id: *i32, flags: u32, ) NameToFileHandleAtError!void` |
| `unexpectedErrno` | `pub fn unexpectedErrno(err: E) UnexpectedError` |
| `toPosixPath` | `pub fn toPosixPath(file_path: []const u8) error` |

## posix / wasi

| Function | Signature |
|----------|-----------|
| `fromTimestamp` | `pub fn fromTimestamp(tm: wasi.timestamp_t) @This()` |
| `toTimestamp` | `pub fn toTimestamp(ts: @This()) wasi.timestamp_t` |

## priority_dequeue

| Function | Signature |
|----------|-----------|
| `PriorityDequeue` | `pub fn PriorityDequeue(comptime T: type, comptime Context: type, comptime compareFn: fn (context: Context, a: T, b: T) Order) type` |
| `initContext` | `pub fn initContext(context: Context) Self` |
| `deinit` | `pub fn deinit(self: *Self, allocator: Allocator) void` |
| `push` | `pub fn push(self: *Self, allocator: Allocator, elem: T) !void` |
| `pushSlice` | `pub fn pushSlice(self: *Self, allocator: Allocator, items: []const T) !void` |
| `peekMin` | `pub fn peekMin(self: *const Self) ?T` |
| `peekMax` | `pub fn peekMax(self: *const Self) ?T` |
| `popMin` | `pub fn popMin(self: *Self) ?T` |
| `popMax` | `pub fn popMax(self: *Self) ?T` |
| `popIndex` | `pub fn popIndex(self: *Self, index: usize) T` |
| `count` | `pub fn count(self: *const Self) usize` |
| `capacity` | `pub fn capacity(self: *const Self) usize` |
| `fromOwnedSlice` | `pub fn fromOwnedSlice(items: []T, context: Context) Self` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(self: *Self, allocator: Allocator, new_capacity: usize) !void` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity(self: *Self, allocator: Allocator, additional_count: usize) !void` |
| `shrinkAndFree` | `pub fn shrinkAndFree(self: *Self, allocator: Allocator, new_len: usize) void` |
| `update` | `pub fn update(self: *Self, elem: T, new_elem: T) !void` |
| `next` | `pub fn next(it: *Iterator) ?T` |
| `reset` | `pub fn reset(it: *Iterator) void` |
| `iterator` | `pub fn iterator(self: *Self) Iterator` |

## priority_queue

| Function | Signature |
|----------|-----------|
| `PriorityQueue` | `pub fn PriorityQueue(comptime T: type, comptime Context: type, comptime compareFn: fn (context: Context, a: T, b: T) Order) type` |
| `initContext` | `pub fn initContext(context: Context) Self` |
| `deinit` | `pub fn deinit(self: *Self, allocator: Allocator) void` |
| `push` | `pub fn push(self: *Self, allocator: Allocator, elem: T) !void` |
| `pushSlice` | `pub fn pushSlice(self: *Self, allocator: Allocator, items: []const T) !void` |
| `peek` | `pub fn peek(self: *const Self) ?T` |
| `pop` | `pub fn pop(self: *Self) ?T` |
| `popIndex` | `pub fn popIndex(self: *Self, index: usize) T` |
| `count` | `pub fn count(self: *const Self) usize` |
| `capacity` | `pub fn capacity(self: *const Self) usize` |
| `fromOwnedSlice` | `pub fn fromOwnedSlice(items: []T, context: Context) Self` |
| `ensureTotalCapacity` | `pub fn ensureTotalCapacity(self: *Self, allocator: Allocator, new_capacity: usize) !void` |
| `ensureTotalCapacityPrecise` | `pub fn ensureTotalCapacityPrecise(self: *Self, allocator: Allocator, new_capacity: usize) !void` |
| `ensureUnusedCapacity` | `pub fn ensureUnusedCapacity(self: *Self, allocator: Allocator, additional_count: usize) !void` |
| `shrinkAndFree` | `pub fn shrinkAndFree(self: *Self, allocator: Allocator, new_capacity: usize) void` |
| `clearRetainingCapacity` | `pub fn clearRetainingCapacity(self: *Self) void` |
| `clearAndFree` | `pub fn clearAndFree(self: *Self, allocator: Allocator) void` |
| `update` | `pub fn update(self: *Self, elem: T, new_elem: T) !void` |
| `next` | `pub fn next(it: *Iterator) ?T` |
| `reset` | `pub fn reset(it: *Iterator) void` |
| `iterator` | `pub fn iterator(self: *Self) Iterator` |

## process

| Function | Signature |
|----------|-----------|
| `currentPath` | `pub fn currentPath(io: Io, buffer: []u8) CurrentPathError!usize` |
| `currentPathAlloc` | `pub fn currentPathAlloc(io: Io, allocator: Allocator) CurrentPathAllocError![:0]u8` |
| `getUserInfo` | `pub fn getUserInfo(io: Io, name: []const u8) !UserInfo` |
| `posixGetUserInfo` | `pub fn posixGetUserInfo(io: Io, name: []const u8) !UserInfo` |
| `getBaseAddress` | `pub fn getBaseAddress() usize` |
| `replace` | `pub fn replace(io: Io, options: ReplaceOptions) ReplaceError` |
| `spawn` | `pub fn spawn(io: Io, options: SpawnOptions) SpawnError!Child` |
| `run` | `pub fn run(gpa: Allocator, io: Io, options: RunOptions) RunError!RunResult` |
| `totalSystemMemory` | `pub fn totalSystemMemory() TotalSystemMemoryError!u64` |
| `cleanExit` | `pub fn cleanExit(io: Io) void` |
| `raiseFileDescriptorLimit` | `pub fn raiseFileDescriptorLimit() void` |
| `fatal` | `pub fn fatal(comptime format: []const u8, format_arguments: anytype) noreturn` |
| `executablePathAlloc` | `pub fn executablePathAlloc(io: Io, allocator: Allocator) ExecutablePathAllocError![:0]u8` |
| `executablePath` | `pub fn executablePath(io: Io, out_buffer: []u8) ExecutablePathError!usize` |
| `executableDirPath` | `pub fn executableDirPath(io: Io, out_buffer: []u8) ExecutablePathError!usize` |
| `executableDirPathAlloc` | `pub fn executableDirPathAlloc(io: Io, allocator: Allocator) ExecutablePathAllocError![]u8` |
| `openExecutable` | `pub fn openExecutable(io: Io, flags: Dir.OpenFileOptions) OpenExecutableError!File` |
| `abort` | `pub fn abort() noreturn` |
| `exit` | `pub fn exit(status: u8) noreturn` |
| `setCurrentDir` | `pub fn setCurrentDir(io: Io, dir: Io.Dir) !void` |
| `setCurrentPath` | `pub fn setCurrentPath(io: Io, path: []const u8) !void` |
| `lockMemory` | `pub fn lockMemory(memory: []align(std.heap.page_size_min) const u8, options: LockMemoryOptions) LockMemoryError!void` |
| `unlockMemory` | `pub fn unlockMemory(memory: []align(std.heap.page_size_min) const u8) UnlockMemoryError!void` |
| `lockMemoryAll` | `pub fn lockMemoryAll(options: LockMemoryAllOptions) LockMemoryError!void` |
| `unlockMemoryAll` | `pub fn unlockMemoryAll() UnlockMemoryError!void` |
| `protectMemory` | `pub fn protectMemory(memory: []align(std.heap.page_size_min) u8, protection: MemoryProtection) ProtectMemoryError!void` |

## process / Args

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(a: Args) Iterator` |
| `initAllocator` | `pub fn initAllocator(a: Args, gpa: Allocator) InitError!Iterator` |
| `next` | `pub fn next(it: *Iterator) ?[:0]const u8` |
| `skip` | `pub fn skip(it: *Iterator) bool` |
| `deinit` | `pub fn deinit(it: *Iterator) void` |
| `init` | `pub fn init(gpa: Allocator, cmd_line_w: []const u16) Windows.InitError!Windows` |
| `next` | `pub fn next(self: *Windows) ?[:0]const u8` |
| `skip` | `pub fn skip(self: *Windows) bool` |
| `deinit` | `pub fn deinit(self: *Windows) void` |
| `init` | `pub fn init(a: Args) Posix` |
| `next` | `pub fn next(it: *Posix) ?[:0]const u8` |
| `skip` | `pub fn skip(it: *Posix) bool` |
| `init` | `pub fn init(allocator: Allocator) Wasi.InitError!Wasi` |
| `next` | `pub fn next(self: *Wasi) ?[:0]const u8` |
| `skip` | `pub fn skip(self: *Wasi) bool` |
| `deinit` | `pub fn deinit(self: *Wasi) void` |
| `iterate` | `pub fn iterate(a: Args) Iterator` |
| `iterateAllocator` | `pub fn iterateAllocator(a: Args, gpa: Allocator) Iterator.InitError!Iterator` |
| `toSlice` | `pub fn toSlice(a: Args, arena: Allocator) ToSliceError![]const [:0]const u8` |
| `IteratorGeneral` | `pub fn IteratorGeneral(comptime options: IteratorGeneralOptions) type` |
| `init` | `pub fn init(allocator: Allocator, cmd_line_utf8: []const u8) InitError!Self` |
| `initTakeOwnership` | `pub fn initTakeOwnership(allocator: Allocator, cmd_line_utf8: []const u8) InitError!Self` |
| `skip` | `pub fn skip(self: *Self) bool` |
| `next` | `pub fn next(self: *Self) ?[:0]const u8` |
| `deinit` | `pub fn deinit(self: *Self) void` |

## process / Child

| Function | Signature |
|----------|-----------|
| `getMaxRss` | `pub inline fn getMaxRss(rus: ResourceUsageStatistics) ?usize` |
| `eql` | `pub fn eql(lhs: Term, rhs: Term) bool` |
| `format` | `pub fn format(t: Term, w: *Io.Writer) Io.Writer.Error!void` |
| `kill` | `pub fn kill(child: *Child, io: Io) void` |
| `wait` | `pub fn wait(child: *Child, io: Io) WaitError!Term` |

## process / Environ

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(_: GlobalBlock, _: Allocator) void` |
| `isEmpty` | `pub fn isEmpty(block: GlobalBlock) bool` |
| `deinit` | `pub fn deinit(block: PosixBlock, gpa: Allocator) void` |
| `isEmpty` | `pub fn isEmpty(block: PosixBlock) bool` |
| `isEmpty` | `pub fn isEmpty(v: View) bool` |
| `view` | `pub fn view(block: PosixBlock) View` |
| `deinit` | `pub fn deinit(block: WindowsBlock, gpa: Allocator) void` |
| `isEmpty` | `pub fn isEmpty(block: WindowsBlock) bool` |
| `isEmpty` | `pub fn isEmpty(v: View) bool` |
| `view` | `pub fn view(block: WindowsBlock) View` |
| `hash` | `pub fn hash(self: @This(), s: []const u8) u32` |
| `eql` | `pub fn eql(self: @This(), a: []const u8, b: []const u8, b_index: usize) bool` |
| `validateKeyForPut` | `pub fn validateKeyForPut(key: []const u8) bool` |
| `validateKeyForFetch` | `pub fn validateKeyForFetch(key: []const u8) bool` |
| `init` | `pub fn init(allocator: Allocator) Map` |
| `deinit` | `pub fn deinit(self: *Map) void` |
| `keys` | `pub fn keys(map: *const Map) [][]const u8` |
| `values` | `pub fn values(map: *const Map) [][]const u8` |
| `putPosixBlock` | `pub fn putPosixBlock(map: *Map, view: PosixBlock.View) Allocator.Error!void` |
| `putWindowsBlock` | `pub fn putWindowsBlock(map: *Map, view: WindowsBlock.View) Allocator.Error!void` |
| `putMove` | `pub fn putMove(self: *Map, key: []u8, value: []u8) Allocator.Error!void` |
| `put` | `pub fn put(self: *Map, key: []const u8, value: []const u8) Allocator.Error!void` |
| `getPtr` | `pub fn getPtr(self: Map, key: []const u8) ?*[]const u8` |
| `get` | `pub fn get(self: Map, key: []const u8) ?[]const u8` |
| `contains` | `pub fn contains(m: *const Map, key: []const u8) bool` |
| `swapRemove` | `pub fn swapRemove(self: *Map, key: []const u8) bool` |
| `orderedRemove` | `pub fn orderedRemove(self: *Map, key: []const u8) bool` |
| `count` | `pub fn count(self: Map) Size` |
| `iterator` | `pub fn iterator(self: *const Map) ArrayHashMap.Iterator` |
| `clone` | `pub fn clone(m: *const Map, gpa: Allocator) Allocator.Error!Map` |
| `putAll` | `pub fn putAll(m: *Map, other: *const Map) Allocator.Error!void` |
| `clearRetainingCapacity` | `pub fn clearRetainingCapacity(m: *Map) void` |
| `createPosixBlock` | `pub fn createPosixBlock( map: *const Map, gpa: Allocator, options: CreatePosixBlockOptions, ) Allocator.Error!PosixBlock` |
| `createWindowsBlock` | `pub fn createWindowsBlock( map: *const Map, gpa: Allocator, options: CreateWindowsBlockOptions, ) error` |
| `createMap` | `pub fn createMap(env: Environ, allocator: Allocator) CreateMapError!Map` |
| `contains` | `pub fn contains(environ: Environ, gpa: Allocator, key: []const u8) ContainsError!bool` |
| `containsUnempty` | `pub fn containsUnempty(environ: Environ, gpa: Allocator, key: []const u8) ContainsError!bool` |
| `containsConstant` | `pub inline fn containsConstant(environ: Environ, comptime key: []const u8) bool` |
| `containsUnemptyConstant` | `pub inline fn containsUnemptyConstant(environ: Environ, comptime key: []const u8) bool` |
| `getPosix` | `pub fn getPosix(environ: Environ, key: []const u8) ?[:0]const u8` |
| `getWindows` | `pub fn getWindows(environ: Environ, key: [*:0]const u16) ?[:0]const u16` |
| `getAlloc` | `pub fn getAlloc(environ: Environ, gpa: Allocator, key: []const u8) GetAllocError![]u8` |
| `createPosixBlock` | `pub fn createPosixBlock( existing: Environ, gpa: Allocator, options: CreatePosixBlockOptions, ) Allocator.Error!PosixBlock` |
| `createWindowsBlock` | `pub fn createWindowsBlock( existing: Environ, gpa: Allocator, options: CreateWindowsBlockOptions, ) Allocator.Error!WindowsBlock` |

## process / Preopens

| Function | Signature |
|----------|-----------|
| `get` | `pub fn get(p: *const Preopens, name: []const u8) ?Resource` |
| `init` | `pub fn init(arena: Allocator) InitError!Preopens` |

## Progress

| Function | Signature |
|----------|-----------|
| `unwrap` | `pub fn unwrap(i: @This()) ?Index` |
| `toOptional` | `pub fn toOptional(i: @This()) OptionalIndex` |
| `start` | `pub fn start(node: Node, name: []const u8, estimated_total_items: usize) Node` |
| `startFmt` | `pub fn startFmt(node: Node, estimated_total_items: usize, comptime format: []const u8, args: anytype) Node` |
| `completeOne` | `pub fn completeOne(n: Node) void` |
| `setName` | `pub fn setName(n: Node, new_name: []const u8) void` |
| `getName` | `pub fn getName(n: Node) [max_name_len]u8` |
| `setCompletedItems` | `pub fn setCompletedItems(n: Node, completed_items: usize) void` |
| `setEstimatedTotalItems` | `pub fn setEstimatedTotalItems(n: Node, count: usize) void` |
| `increaseEstimatedTotalItems` | `pub fn increaseEstimatedTotalItems(n: Node, count: usize) void` |
| `end` | `pub fn end(n: Node) void` |
| `setIpcFile` | `pub fn setIpcFile(node: Node, expected_io_userdata: ?*anyopaque, file: Io.File) void` |
| `setIpcIndex` | `pub fn setIpcIndex(node: Node, ipc_index: Ipc.Index) void` |
| `takeIpcIndex` | `pub fn takeIpcIndex(node: Node) ?Ipc.Index` |
| `start` | `pub fn start(io: Io, options: Options) Node` |
| `setStatus` | `pub fn setStatus(new_status: Status) void` |
| `clearWrittenWithEscapeCodes` | `pub fn clearWrittenWithEscapeCodes(file_writer: *Io.File.Writer) Io.Writer.Error!void` |

## Random

| Function | Signature |
|----------|-----------|
| `interface` | `pub fn interface(this: *const @This()) std.Random` |
| `init` | `pub fn init(pointer: anytype, comptime fillFn: fn (ptr: @TypeOf(pointer), buf: []u8) void) Random` |
| `bytes` | `pub fn bytes(r: Random, buf: []u8) void` |
| `array` | `pub fn array(r: Random, comptime E: type, comptime N: usize) [N]E` |
| `boolean` | `pub fn boolean(r: Random) bool` |
| `enumValue` | `pub inline fn enumValue(r: Random, comptime EnumType: type) EnumType` |
| `enumValueWithIndex` | `pub fn enumValueWithIndex(r: Random, comptime EnumType: type, comptime Index: type) EnumType` |
| `int` | `pub fn int(r: Random, comptime T: type) T` |
| `uintLessThanBiased` | `pub fn uintLessThanBiased(r: Random, comptime T: type, less_than: T) T` |
| `uintLessThan` | `pub fn uintLessThan(r: Random, comptime T: type, less_than: T) T` |
| `uintAtMostBiased` | `pub fn uintAtMostBiased(r: Random, comptime T: type, at_most: T) T` |
| `uintAtMost` | `pub fn uintAtMost(r: Random, comptime T: type, at_most: T) T` |
| `intRangeLessThanBiased` | `pub fn intRangeLessThanBiased(r: Random, comptime T: type, at_least: T, less_than: T) T` |
| `intRangeLessThan` | `pub fn intRangeLessThan(r: Random, comptime T: type, at_least: T, less_than: T) T` |
| `intRangeAtMostBiased` | `pub fn intRangeAtMostBiased(r: Random, comptime T: type, at_least: T, at_most: T) T` |
| `intRangeAtMost` | `pub fn intRangeAtMost(r: Random, comptime T: type, at_least: T, at_most: T) T` |
| `float` | `pub fn float(r: Random, comptime T: type) T` |
| `floatNorm` | `pub fn floatNorm(r: Random, comptime T: type) T` |
| `floatExp` | `pub fn floatExp(r: Random, comptime T: type) T` |
| `shuffle` | `pub inline fn shuffle(r: Random, comptime T: type, buf: []T) void` |
| `shuffleWithIndex` | `pub fn shuffleWithIndex(r: Random, comptime T: type, buf: []T, comptime Index: type) void` |
| `weightedIndex` | `pub fn weightedIndex(r: Random, comptime T: type, proportions: []const T) usize` |
| `limitRangeBiased` | `pub fn limitRangeBiased(comptime T: type, random_int: T, less_than: T) T` |

## Random / Ascon

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(secret_seed: [secret_seed_length]u8) Self` |
| `addEntropy` | `pub fn addEntropy(self: *Self, bytes: []const u8) void` |
| `random` | `pub fn random(self: *Self) std.Random` |
| `fill` | `pub fn fill(self: *Self, buf: []u8) void` |

## Random / benchmark

| Function | Signature |
|----------|-----------|
| `benchTime` | `pub fn benchTime(io: Io) i96` |
| `benchmark` | `pub fn benchmark(comptime H: anytype, io: Io, bytes: usize, comptime block_size: usize) !Result` |
| `main` | `pub fn main(init: std.process.Init) !void` |

## Random / ChaCha

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(secret_seed: [secret_seed_length]u8) Self` |
| `addEntropy` | `pub fn addEntropy(self: *Self, bytes: []const u8) void` |
| `random` | `pub fn random(self: *Self) std.Random` |
| `fill` | `pub fn fill(self: *Self, buf_: []u8) void` |

## Random / Isaac64

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(init_s: u64) Isaac64` |
| `random` | `pub fn random(self: *Isaac64) std.Random` |
| `fill` | `pub fn fill(self: *Isaac64, buf: []u8) void` |

## Random / lcg

| Function | Signature |
|----------|-----------|
| `Wrapping` | `pub fn Wrapping(comptime T: type) type` |
| `init` | `pub fn init(xi: T, a: T, c: T) LcgSelf` |
| `next` | `pub fn next(lcg: *LcgSelf) T` |

## Random / Pcg

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(init_s: u64) Pcg` |
| `random` | `pub fn random(self: *Pcg) std.Random` |
| `fill` | `pub fn fill(self: *Pcg, buf: []u8) void` |

## Random / RomuTrio

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(init_s: u64) RomuTrio` |
| `random` | `pub fn random(self: *RomuTrio) std.Random` |
| `seedWithBuf` | `pub fn seedWithBuf(self: *RomuTrio, buf: [24]u8) void` |
| `seed` | `pub fn seed(self: *RomuTrio, init_s: u64) void` |
| `fill` | `pub fn fill(self: *RomuTrio, buf: []u8) void` |

## Random / Sfc64

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(init_s: u64) Sfc64` |
| `random` | `pub fn random(self: *Sfc64) std.Random` |
| `fill` | `pub fn fill(self: *Sfc64, buf: []u8) void` |

## Random / SplitMix64

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(seed: u64) SplitMix64` |
| `next` | `pub fn next(self: *SplitMix64) u64` |

## Random / Xoroshiro128

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(init_s: u64) Xoroshiro128` |
| `random` | `pub fn random(self: *Xoroshiro128) std.Random` |
| `next` | `pub fn next(self: *Xoroshiro128) u64` |
| `jump` | `pub fn jump(self: *Xoroshiro128) void` |
| `seed` | `pub fn seed(self: *Xoroshiro128, init_s: u64) void` |
| `fill` | `pub fn fill(self: *Xoroshiro128, buf: []u8) void` |

## Random / Xoshiro256

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(init_s: u64) Xoshiro256` |
| `random` | `pub fn random(self: *Xoshiro256) std.Random` |
| `next` | `pub fn next(self: *Xoshiro256) u64` |
| `jump` | `pub fn jump(self: *Xoshiro256) void` |
| `seed` | `pub fn seed(self: *Xoshiro256, init_s: u64) void` |
| `fill` | `pub fn fill(self: *Xoshiro256, buf: []u8) void` |

## Random / ziggurat

| Function | Signature |
|----------|-----------|
| `next` | `pub fn next(comptime T: type, random: Random, comptime tables: Table(T)) T` |
| `Table` | `pub fn Table(comptime T: type) type` |
| `tableGen` | `pub fn tableGen( comptime T: type, comptime is_symmetric: bool, comptime r: T, comptime v: T, comptime f: fn (T) T, comptime fInv: fn (T) T, comptime zeroCase: fn (Random, T) T, ) Table(T)` |
| `distributions` | `pub fn distributions(comptime T: type) type` |
| `normF` | `pub fn normF(x: T) T` |
| `normFInv` | `pub fn normFInv(y: T) T` |
| `normZeroCase` | `pub fn normZeroCase(random: Random, u: T) T` |
| `expF` | `pub fn expF(x: T) T` |
| `expFInv` | `pub fn expFInv(y: T) T` |
| `expZeroCase` | `pub fn expZeroCase(random: Random, _: T) T` |
| `next_f64` | `pub fn next_f64(random: Random, comptime tables: Table(f64)) f64` |
| `ZigTableGen` | `pub fn ZigTableGen( comptime is_symmetric: bool, comptime r: f64, comptime v: f64, comptime f: fn (f64) f64, comptime f_inv: fn (f64) f64, comptime zero_case: fn (Random, f64) f64, ) Table(f64)` |

## safety

| Function | Signature |
|----------|-----------|
| `assert` | `pub fn assert(ok: bool) void` |
| `assertReadable` | `pub fn assertReadable(slice: []const volatile u8) void` |
| `assertAligned` | `pub fn assertAligned(ptr: anytype, comptime alignment: std.mem.Alignment) void` |
| `For` | `pub fn For(config: Config) type` |
| `lock` | `pub fn lock(ptr: *const anyopaque) void` |
| `unlock` | `pub fn unlock(ptr: *const anyopaque) void` |
| `ConfigurableState` | `pub fn ConfigurableState(States: type, config: Config, messages: StateMessages) type` |
| `init` | `pub fn init(initial_state: Enum) S` |
| `initTraced` | `pub fn initTraced(initial_state: Enum) S` |
| `initTracedAt` | `pub fn initTracedAt(initial_state: Enum, ret_addr: usize) S` |
| `transition` | `pub fn transition(self: *S, next_state: Enum) void` |
| `transitionAt` | `pub fn transitionAt(self: *S, next_state: Enum, ret_addr: usize) void` |
| `assertEql` | `pub fn assertEql(self: *const S, comptime expected: Enum) void` |
| `assertEqlAt` | `pub fn assertEqlAt(self: *const S, comptime expected: Enum, ret_addr: usize) void` |
| `assertOneOf` | `pub fn assertOneOf(self: *const S, comptime expected: []const Enum) void` |
| `assertOneOfAt` | `pub fn assertOneOfAt( self: *const S, comptime expected: []const Enum, ret_addr: usize, ) void` |
| `State` | `pub fn State(States: type) type` |
| `ConfigurableObligations` | `pub fn ConfigurableObligations(config: Config, messages: ObligationsMessages) type` |
| `incur` | `pub fn incur(self: *O) void` |
| `incurAt` | `pub fn incurAt(self: *O, ret_addr: usize) void` |
| `discharge` | `pub fn discharge(self: *O) void` |
| `dischargeAt` | `pub fn dischargeAt(self: *O, ret_addr: usize) void` |
| `assert` | `pub fn assert(self: *const O, op: std.math.CompareOperator, rhs: u32) void` |
| `assertAt` | `pub fn assertAt(self: *const O, op: std.math.CompareOperator, rhs: u32, ret_addr: usize) void` |
| `ConfigurableLock` | `pub fn ConfigurableLock(config: Config, messages: LockMessages) type` |
| `lock` | `pub fn lock(self: *L) void` |
| `unlock` | `pub fn unlock(self: *L) void` |
| `lockShared` | `pub fn lockShared(self: *L) void` |
| `unlockShared` | `pub fn unlockShared(self: *L) void` |
| `assertUnlocked` | `pub fn assertUnlocked(self: *const L) void` |
| `assertLocked` | `pub fn assertLocked(self: *const L) void` |
| `assertLockedShared` | `pub fn assertLockedShared(self: *const L) void` |
| `ConfigurableBoundTo` | `pub fn ConfigurableBoundTo( identityFn: anytype, config: Config, messages: BoundToMessages, ) type` |
| `init` | `pub fn init(identity: Identity) B` |
| `initTraced` | `pub fn initTraced(identity: Identity) B` |
| `initTracedAt` | `pub fn initTracedAt(identity: Identity, ret_addr: usize) B` |
| `bind` | `pub fn bind(self: *B) void` |
| `bindAt` | `pub fn bindAt(self: *B, ret_addr: usize) void` |
| `bindOrAssertUnchanged` | `pub fn bindOrAssertUnchanged(self: *B) void` |
| `bindOrAssertUnchangedAt` | `pub fn bindOrAssertUnchangedAt(self: *B, ret_addr: usize) void` |
| `assertUnchanged` | `pub fn assertUnchanged(self: *const B) void` |
| `assertUnchangedAt` | `pub fn assertUnchangedAt(self: *const B, ret_addr: usize) void` |
| `assertUnchangedOrUnbound` | `pub fn assertUnchangedOrUnbound(self: *const B) void` |
| `assertUnchangedOrUnboundAt` | `pub fn assertUnchangedOrUnboundAt(self: *const B, ret_addr: usize) void` |
| `assertEql` | `pub fn assertEql(self: *const B, identity: Identity) void` |
| `assertEqlAt` | `pub fn assertEqlAt(self: *const B, identity: Identity, ret_addr: usize) void` |
| `unbind` | `pub fn unbind(self: *B) void` |
| `unbindAt` | `pub fn unbindAt(self: *B, ret_addr: usize) void` |
| `rebind` | `pub fn rebind(self: *B) void` |
| `rebindAt` | `pub fn rebindAt(self: *B, ret_addr: usize) void` |
| `BoundTo` | `pub fn BoundTo(identityFn: anytype) type` |
| `addressOf` | `pub fn addressOf(self: anytype) *const anyopaque` |

## SemanticVersion

| Function | Signature |
|----------|-----------|
| `includesVersion` | `pub fn includesVersion(self: Range, ver: Version) bool` |
| `isAtLeast` | `pub fn isAtLeast(self: Range, ver: Version) ?bool` |
| `order` | `pub fn order(lhs: Version, rhs: Version) math.Order` |
| `parse` | `pub fn parse(text: []const u8) error` |
| `format` | `pub fn format(self: Version, w: *std.Io.Writer) std.Io.Writer.Error!void` |

## simd

| Function | Signature |
|----------|-----------|
| `suggestVectorLengthForCpu` | `pub fn suggestVectorLengthForCpu(comptime T: type, comptime cpu: std.Target.Cpu) ?comptime_int` |
| `suggestVectorLength` | `pub fn suggestVectorLength(comptime T: type) ?comptime_int` |
| `VectorIndex` | `pub fn VectorIndex(comptime VectorType: type) type` |
| `VectorCount` | `pub fn VectorCount(comptime VectorType: type) type` |
| `iota` | `pub inline fn iota(comptime T: type, comptime len: usize) @Vector(len, T)` |
| `repeat` | `pub fn repeat(comptime len: usize, vec: anytype) @Vector(len, std.meta.Child(@TypeOf(vec)))` |
| `join` | `pub fn join(a: anytype, b: anytype) @Vector(a.len + b.len, std.meta.Child(@TypeOf(a)))` |
| `interlace` | `pub fn interlace(vecs: anytype) @Vector(vecs[0].len * vecs.len, std.meta.Child(@TypeOf(vecs[0])))` |
| `deinterlace` | `pub fn deinterlace( comptime vec_count: usize, interlaced: anytype, ) [vec_count]@Vector( interlaced.len / vec_count, std.meta.Child(@TypeOf(interlaced)), )` |
| `extract` | `pub fn extract( vec: anytype, comptime first: VectorIndex(@TypeOf(vec)), comptime count: VectorCount(@TypeOf(vec)), ) @Vector(count, std.meta.Child(@TypeOf(vec)))` |
| `mergeShift` | `pub fn mergeShift(a: anytype, b: anytype, comptime shift: VectorCount(@TypeOf(a, b))) @TypeOf(a, b)` |
| `shiftElementsRight` | `pub fn shiftElementsRight(vec: anytype, comptime amount: VectorCount(@TypeOf(vec)), shift_in: std.meta.Child(@TypeOf(vec))) @TypeOf(vec)` |
| `shiftElementsLeft` | `pub fn shiftElementsLeft(vec: anytype, comptime amount: VectorCount(@TypeOf(vec)), shift_in: std.meta.Child(@TypeOf(vec))) @TypeOf(vec)` |
| `rotateElementsLeft` | `pub fn rotateElementsLeft(vec: anytype, comptime amount: VectorCount(@TypeOf(vec))) @TypeOf(vec)` |
| `rotateElementsRight` | `pub fn rotateElementsRight(vec: anytype, comptime amount: VectorCount(@TypeOf(vec))) @TypeOf(vec)` |
| `reverseOrder` | `pub fn reverseOrder(vec: anytype) @TypeOf(vec)` |
| `firstTrue` | `pub fn firstTrue(vec: anytype) ?VectorIndex(@TypeOf(vec))` |
| `lastTrue` | `pub fn lastTrue(vec: anytype) ?VectorIndex(@TypeOf(vec))` |
| `countTrues` | `pub fn countTrues(vec: anytype) VectorCount(@TypeOf(vec))` |
| `firstIndexOfValue` | `pub fn firstIndexOfValue(vec: anytype, value: std.meta.Child(@TypeOf(vec))) ?VectorIndex(@TypeOf(vec))` |
| `lastIndexOfValue` | `pub fn lastIndexOfValue(vec: anytype, value: std.meta.Child(@TypeOf(vec))) ?VectorIndex(@TypeOf(vec))` |
| `countElementsWithValue` | `pub fn countElementsWithValue(vec: anytype, value: std.meta.Child(@TypeOf(vec))) VectorCount(@TypeOf(vec))` |
| `prefixScanWithFunc` | `pub fn prefixScanWithFunc( comptime hop: isize, vec: anytype, /// The error type that `func` might return. Set this to `void` if `func` doesn't return an error union. comptime ErrorType: type, comptime func: fn (@TypeOf(vec), @TypeOf(vec)) if (ErrorType == void) @TypeOf(vec) else ErrorType!@TypeOf(vec), /// When one operand of the operation performed by `func` is this value, the result must equal the other operand. /// For example, this should be 0 for addition or 1 for multiplication. comptime identity: std.meta.Child(@TypeOf(vec)), ) if (ErrorType == void) @TypeOf(vec) else ErrorType!@TypeOf(vec) { if (hop == 0) @compileError("hop can not be 0; you'd be going nowhere forever!"); const abs_hop = if (hop < 0) -hop else hop; var acc = vec; comptime var i = 0; inline while ((abs_hop << i) < vec.len) : (i += 1) { const shifted = if (hop < 0) shiftElementsLeft(acc, abs_hop << i, identity) else shiftElementsRight(acc, abs_hop << i, identity); acc = if (ErrorType == void) func(acc, shifted) else try func(acc, shifted); } return acc; } /// Returns a vector whose elements are the result of performing the specified operation on the corresponding /// element of the input vector and every hop'th element that came before it (or after, if hop is negative). /// Supports the same operations as the @reduce() builtin. Takes O(logN) to compute. /// The scan is not linear, which may affect floating point errors. This may affect the determinism of /// algorithms that use this function. pub fn prefixScan(comptime op: std.builtin.ReduceOp, comptime hop: isize, vec: anytype) @TypeOf(vec) { const VecType = @TypeOf(vec); const Child = std.meta.Child(VecType); const identity = comptime switch (@typeInfo(Child)) { .bool => switch (op) { .Or, .Xor => false, .And => true, else => @compileError("Invalid prefixScan operation " ++ @tagName(op) ++ " for vector of booleans."), }, .int => switch (op) { .Max => std.math.minInt(Child), .Add, .Or, .Xor => 0, .Mul => 1, .And, .Min => std.math.maxInt(Child), }, .float => switch (op) { .Max => -std.math.inf(Child), .Add => 0, .Mul => 1, .Min => std.math.inf(Child), else => @compileError("Invalid prefixScan operation " ++ @tagName(op) ++ " for vector of floats."), }, else => @compileError("Invalid type " ++ @typeName(VecType) ++ " for prefixScan."), }; const fn_container = struct { fn opFn(a: VecType, b: VecType) VecType { return if (Child == bool) switch (op) { .And => @select(bool, a, b, @as(VecType, @splat(false))), .Or => @select(bool, a, @as(VecType, @splat(true)), b), .Xor => a != b, else => unreachable, } else switch (op) { .And => a & b, .Or => a | b, .Xor => a ^ b, .Add => a + b, .Mul => a * b, .Min => @min(a, b), .Max => @max(a, b), }; } }; return prefixScanWithFunc(hop, vec, void, fn_container.opFn, identity); } test "vector prefix scan" { const int_base = @Vector(4, i32){ 11, 23, 9, -21 }; const float_base = @Vector(4, f32){ 2, 0.5, -10, 6.54321 }; const bool_base = @Vector(4, bool){ true, false, true, false }; const ones: @Vector(32, u8) = @splat(1); try std.testing.expectEqual(iota(u8, 32) + ones, prefixScan(.Add, 1, ones)); try std.testing.expectEqual(@Vector(4, i32){ 11, 3, 1, 1 }, prefixScan(.And, 1, int_base)); try std.testing.expectEqual(@Vector(4, i32){ 11, 31, 31, -1 }, prefixScan(.Or, 1, int_base)); try std.testing.expectEqual(@Vector(4, i32){ 11, 28, 21, -2 }, prefixScan(.Xor, 1, int_base)); try std.testing.expectEqual(@Vector(4, i32){ 11, 34, 43, 22 }, prefixScan(.Add, 1, int_base)); try std.testing.expectEqual(@Vector(4, i32){ 11, 253, 2277, -47817 }, prefixScan(.Mul, 1, int_base)); try std.testing.expectEqual(@Vector(4, i32){ 11, 11, 9, -21 }, prefixScan(.Min, 1, int_base)); try std.testing.expectEqual(@Vector(4, i32){ 11, 23, 23, 23 }, prefixScan(.Max, 1, int_base)); // Trying to predict all inaccuracies when adding and multiplying floats with prefixScans would be a mess, so we don't test those. try std.testing.expectEqual(@Vector(4, f32){ 2, 0.5, -10, -10 }, prefixScan(.Min, 1, float_base)); try std.testing.expectEqual(@Vector(4, f32){ 2, 2, 2, 6.54321 }, prefixScan(.Max, 1, float_base)); try std.testing.expectEqual(@Vector(4, bool){ true, true, false, false }, prefixScan(.Xor, 1, bool_base)); try std.testing.expectEqual(@Vector(4, bool){ true, true, true, true }, prefixScan(.Or, 1, bool_base)); try std.testing.expectEqual(@Vector(4, bool){ true, false, false, false }, prefixScan(.And, 1, bool_base)); try std.testing.expectEqual(@Vector(4, i32){ 11, 23, 20, 2 }, prefixScan(.Add, 2, int_base)); try std.testing.expectEqual(@Vector(4, i32){ 22, 11, -12, -21 }, prefixScan(.Add, -1, int_base)); try std.testing.expectEqual(@Vector(4, i32){ 11, 23, 9, -10 }, prefixScan(.Add, 3, int_base)); }` |

## SinglyLinkedList

| Function | Signature |
|----------|-----------|
| `insertAfter` | `pub fn insertAfter(node: *Node, new_node: *Node) void` |
| `removeNext` | `pub fn removeNext(node: *Node) ?*Node` |
| `findLast` | `pub fn findLast(node: *Node) *Node` |
| `countChildren` | `pub fn countChildren(node: *const Node) usize` |
| `reverse` | `pub fn reverse(indirect: *?*Node) void` |
| `prepend` | `pub fn prepend(list: *SinglyLinkedList, new_node: *Node) void` |
| `remove` | `pub fn remove(list: *SinglyLinkedList, node: *const Node) void` |
| `popFirst` | `pub fn popFirst(list: *SinglyLinkedList) ?*Node` |
| `len` | `pub fn len(list: SinglyLinkedList) usize` |

## sort

| Function | Signature |
|----------|-----------|
| `insertion` | `pub fn insertion( comptime T: type, items: []T, context: anytype, comptime lessThanFn: fn (@TypeOf(context), lhs: T, rhs: T) bool, ) void` |
| `lessThan` | `pub fn lessThan(ctx: @This(), a: usize, b: usize) bool` |
| `swap` | `pub fn swap(ctx: @This(), a: usize, b: usize) void` |
| `insertionContext` | `pub fn insertionContext(a: usize, b: usize, context: anytype) void` |
| `heap` | `pub fn heap( comptime T: type, items: []T, context: anytype, comptime lessThanFn: fn (@TypeOf(context), lhs: T, rhs: T) bool, ) void` |
| `lessThan` | `pub fn lessThan(ctx: @This(), a: usize, b: usize) bool` |
| `swap` | `pub fn swap(ctx: @This(), a: usize, b: usize) void` |
| `heapContext` | `pub fn heapContext(a: usize, b: usize, context: anytype) void` |
| `asc` | `pub fn asc(comptime T: type) fn (void, T, T) bool` |
| `inner` | `pub fn inner(_: void, a: T, b: T) bool` |
| `desc` | `pub fn desc(comptime T: type) fn (void, T, T) bool` |
| `inner` | `pub fn inner(_: void, a: T, b: T) bool` |
| `lessThan` | `pub fn lessThan(ctx: @This(), a: usize, b: usize) bool` |
| `swap` | `pub fn swap(ctx: @This(), a: usize, b: usize) void` |
| `binarySearch` | `pub fn binarySearch( comptime T: type, items: []const T, context: anytype, comptime compareFn: fn (@TypeOf(context), T) std.math.Order, ) ?usize` |
| `lowerBound` | `pub fn lowerBound( comptime T: type, items: []const T, context: anytype, comptime compareFn: fn (@TypeOf(context), T) std.math.Order, ) usize` |
| `upperBound` | `pub fn upperBound( comptime T: type, items: []const T, context: anytype, comptime compareFn: fn (@TypeOf(context), T) std.math.Order, ) usize` |
| `partitionPoint` | `pub fn partitionPoint( comptime T: type, items: []const T, context: anytype, comptime predicate: fn (@TypeOf(context), T) bool, ) usize` |
| `equalRange` | `pub fn equalRange( comptime T: type, items: []const T, context: anytype, comptime compareFn: fn (@TypeOf(context), T) std.math.Order, ) struct` |
| `argMin` | `pub fn argMin( comptime T: type, items: []const T, context: anytype, comptime lessThan: fn (@TypeOf(context), lhs: T, rhs: T) bool, ) ?usize` |
| `min` | `pub fn min( comptime T: type, items: []const T, context: anytype, comptime lessThan: fn (context: @TypeOf(context), lhs: T, rhs: T) bool, ) ?T` |
| `argMax` | `pub fn argMax( comptime T: type, items: []const T, context: anytype, comptime lessThan: fn (context: @TypeOf(context), lhs: T, rhs: T) bool, ) ?usize` |
| `max` | `pub fn max( comptime T: type, items: []const T, context: anytype, comptime lessThan: fn (context: @TypeOf(context), lhs: T, rhs: T) bool, ) ?T` |
| `isSorted` | `pub fn isSorted( comptime T: type, items: []const T, context: anytype, comptime lessThan: fn (context: @TypeOf(context), lhs: T, rhs: T) bool, ) bool` |

## sort / block

| Function | Signature |
|----------|-----------|
| `block` | `pub fn block( comptime T: type, items: []T, context: anytype, comptime lessThanFn: fn (@TypeOf(context), lhs: T, rhs: T) bool, ) void` |

## sort / pdq

| Function | Signature |
|----------|-----------|
| `pdq` | `pub fn pdq( comptime T: type, items: []T, context: anytype, comptime lessThanFn: fn (context: @TypeOf(context), lhs: T, rhs: T) bool, ) void` |
| `lessThan` | `pub fn lessThan(ctx: @This(), a: usize, b: usize) bool` |
| `swap` | `pub fn swap(ctx: @This(), a: usize, b: usize) void` |
| `pdqContext` | `pub fn pdqContext(a: usize, b: usize, context: anytype) void` |
| `lessThan` | `pub fn lessThan(ctx: @This(), a: usize, b: usize) bool` |
| `swap` | `pub fn swap(ctx: @This(), a: usize, b: usize) void` |

## spirv

| Function | Signature |
|----------|-----------|
| `controlBarrier` | `pub fn controlBarrier( comptime execution: Scope, comptime memory: Scope, comptime semantics: MemorySemantics, ) void` |
| `memoryBarrier` | `pub fn memoryBarrier(comptime memory: Scope, comptime semantics: MemorySemantics) void` |
| `workgroupBarrier` | `pub fn workgroupBarrier() void` |
| `specConst` | `pub fn specConst(T: type, comptime default_value: T, comptime spec_id: u32) T` |
| `demote` | `pub fn demote() void` |
| `setMeshOutputs` | `pub fn setMeshOutputs(vertex_count: u32, primitive_count: u32) void` |
| `dot` | `pub fn dot(x: anytype, y: anytype) @typeInfo(@TypeOf(x, y)).vector.child` |
| `dPdx` | `pub fn dPdx(p: anytype) @TypeOf(p)` |
| `dPdy` | `pub fn dPdy(p: anytype) @TypeOf(p)` |
| `fwidth` | `pub fn fwidth(p: anytype) @TypeOf(p)` |

## spirv / glsl

| Function | Signature |
|----------|-----------|
| `sign` | `pub fn sign(v: anytype) @TypeOf(v)` |
| `fract` | `pub fn fract(v: anytype) @TypeOf(v)` |
| `asin` | `pub fn asin(v: anytype) @TypeOf(v)` |
| `acos` | `pub fn acos(v: anytype) @TypeOf(v)` |
| `atan` | `pub fn atan(v: anytype) @TypeOf(v)` |
| `atan2` | `pub fn atan2(y: anytype, x: anytype) @TypeOf(y, x)` |
| `pow` | `pub fn pow(x: anytype, y: anytype) @TypeOf(x, y)` |
| `clamp` | `pub fn clamp(v: anytype, min_v: anytype, max_v: anytype) @TypeOf(v, min_v, max_v)` |
| `mix` | `pub fn mix(a: anytype, b: anytype, t: @TypeOf(a, b)) @TypeOf(a, b)` |
| `step` | `pub fn step(edge: anytype, x: anytype) @TypeOf(edge, x)` |
| `smoothstep` | `pub fn smoothstep(edge0: anytype, edge1: anytype, x: anytype) @TypeOf(edge0, edge1, x)` |
| `length` | `pub fn length(v: anytype) @typeInfo(@TypeOf(v)).vector.child` |
| `distance` | `pub fn distance(p0: anytype, p1: anytype) @typeInfo(@TypeOf(p0, p1)).vector.child` |
| `cross` | `pub fn cross(x: anytype, y: anytype) @TypeOf(x, y)` |
| `normalize` | `pub fn normalize(v: anytype) @TypeOf(v)` |
| `reflect` | `pub fn reflect(i: anytype, n: anytype) @TypeOf(i, n)` |
| `refract` | `pub fn refract(i: anytype, n: anytype, eta: @typeInfo(@TypeOf(i, n)).vector.child) @TypeOf(i, n)` |
| `inverseSqrt` | `pub fn inverseSqrt(v: anytype) @TypeOf(v)` |
| `faceForward` | `pub fn faceForward( normal: anytype, incident: anytype, reference: anytype, ) @TypeOf(normal, incident, reference)` |

## spirv / image

| Function | Signature |
|----------|-----------|
| `read` | `pub fn read( image: anytype, T: type, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), T), ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `write` | `pub fn write( image: anytype, T: type, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), T), texel: @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image)))), ) void` |
| `fetch` | `pub fn fetch( image: anytype, T: type, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), T), lod: u32, ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `readSample` | `pub fn readSample( image: anytype, T: type, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), T), sample_index: u32, ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `writeSample` | `pub fn writeSample( image: anytype, T: type, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), T), sample_index: u32, texel: @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image)))), ) void` |
| `fetchSample` | `pub fn fetchSample( image: anytype, T: type, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), T), sample_index: u32, ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `sampleOffset` | `pub fn sampleOffset( image: anytype, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), f32), comptime offset: SamplingCoordinate(std.meta.Child(@TypeOf(image)), i32), ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `sampleMinLod` | `pub fn sampleMinLod( image: anytype, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), f32), min_lod: f32, ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `sample` | `pub fn sample( sampled_image: anytype, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(sampled_image)), f32), ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(sampled_image))))` |
| `sampleBias` | `pub fn sampleBias( image: anytype, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), f32), bias: f32, ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `sampleLod` | `pub fn sampleLod( image: anytype, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), f32), lod: f32, ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `sampleGrad` | `pub fn sampleGrad( image: anytype, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), f32), ddx: SamplingCoordinate(std.meta.Child(@TypeOf(image)), f32), ddy: SamplingCoordinate(std.meta.Child(@TypeOf(image)), f32), ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `sampleDref` | `pub fn sampleDref( image: anytype, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), f32), reference: f32, ) ImageSampledType(std.meta.Child(@TypeOf(image)))` |
| `sampleDrefLod` | `pub fn sampleDrefLod( image: anytype, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), f32), reference: f32, lod: f32, ) ImageSampledType(std.meta.Child(@TypeOf(image)))` |
| `gather` | `pub fn gather( image: anytype, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), f32), comptime component: u32, ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `drefGather` | `pub fn drefGather( image: anytype, coordinate: ImageCoordinate(std.meta.Child(@TypeOf(image)), f32), reference: f32, ) @Vector(4, ImageSampledType(std.meta.Child(@TypeOf(image))))` |
| `queryLod` | `pub fn queryLod( image: anytype, coordinate: SamplingCoordinate(std.meta.Child(@TypeOf(image)), f32), ) @Vector(2, f32)` |
| `queryLevels` | `pub fn queryLevels(image: anytype) u32` |
| `querySamples` | `pub fn querySamples(image: anytype) u32` |
| `querySize` | `pub fn querySize(image: anytype) ImageSize(std.meta.Child(@TypeOf(image)))` |
| `querySizeLod` | `pub fn querySizeLod(image: anytype, lod: u32) ImageSize(std.meta.Child(@TypeOf(image)))` |

## static_string_map

| Function | Signature |
|----------|-----------|
| `StaticStringMap` | `pub fn StaticStringMap(comptime V: type) type` |
| `defaultEql` | `pub fn defaultEql(a: []const u8, b: []const u8) bool` |
| `eqlAsciiIgnoreCase` | `pub fn eqlAsciiIgnoreCase(a: []const u8, b: []const u8) bool` |
| `StaticStringMapWithEql` | `pub fn StaticStringMapWithEql( comptime V: type, comptime eql: fn (a: []const u8, b: []const u8) bool, ) type` |
| `initComptime` | `pub inline fn initComptime(comptime kvs_list: anytype) Self` |
| `initEnum` | `pub inline fn initEnum() Self` |
| `init` | `pub fn init(kvs_list: anytype, allocator: mem.Allocator) !Self` |
| `deinit` | `pub fn deinit(self: Self, allocator: mem.Allocator) void` |
| `lessThan` | `pub fn lessThan(ctx: @This(), a: usize, b: usize) bool` |
| `swap` | `pub fn swap(ctx: @This(), a: usize, b: usize) void` |
| `has` | `pub fn has(self: Self, str: []const u8) bool` |
| `get` | `pub fn get(self: Self, str: []const u8) ?V` |
| `getIndex` | `pub fn getIndex(self: Self, str: []const u8) ?usize` |
| `getLongestPrefix` | `pub fn getLongestPrefix(self: Self, str: []const u8) ?KV` |
| `getLongestPrefixIndex` | `pub fn getLongestPrefixIndex(self: Self, str: []const u8) ?usize` |
| `keys` | `pub fn keys(self: Self) []const []const u8` |
| `values` | `pub fn values(self: Self) []const V` |

## tar

| Function | Signature |
|----------|-----------|
| `fullName` | `pub fn fullName(header: Header, buffer: []u8) ![]const u8` |
| `linkName` | `pub fn linkName(header: Header, buffer: []u8) LinkNameError![]const u8` |
| `name` | `pub fn name(header: Header) []const u8` |
| `mode` | `pub fn mode(header: Header) !u32` |
| `size` | `pub fn size(header: Header) SizeError!u64` |
| `chksum` | `pub fn chksum(header: Header) OctalError!u64` |
| `is_ustar` | `pub fn is_ustar(header: Header) bool` |
| `prefix` | `pub fn prefix(header: Header) []const u8` |
| `kind` | `pub fn kind(header: Header) Kind` |
| `computeChksum` | `pub fn computeChksum(header: Header) Chksums` |
| `checksum` | `pub fn checksum(header: Header) ChecksumError!u64` |
| `init` | `pub fn init(reader: *Io.Reader, options: Options) Iterator` |
| `next` | `pub fn next(it: *Iterator) NextError!?File` |
| `nextDiagnostics` | `pub fn nextDiagnostics(it: *Iterator, diagnostics: *Diagnostics) NextDiagosticsError!?File` |
| `streamRemaining` | `pub fn streamRemaining(it: *Iterator, file: File, w: *Io.Writer) Io.Reader.StreamError!void` |
| `value` | `pub fn value(attr: Attribute, buffer: []u8) ValueError![]const u8` |
| `next` | `pub fn next(self: *PaxIterator) NextError!?Attribute` |
| `extract` | `pub fn extract(io: Io, dir: Io.Dir, reader: *Io.Reader, options: ExtractOptions) ExtractError!void` |
| `extractDiagnostics` | `pub fn extractDiagnostics( io: Io, dir: Io.Dir, reader: *Io.Reader, diagnostics: *Diagnostics, options: ExtractOptions, ) ExtractDiagnosticsError!void` |

## tar / Writer

| Function | Signature |
|----------|-----------|
| `writeDir` | `pub fn writeDir( writer: *Writer, /// The file format uses '/' for path separators. '\\' is allowed in paths, however it is not /// considered a path separator, and may cause the archive to be inaccessible on some operating /// systems. /// /// Relative to `prefix`. entry_path: []const u8, options: WriteDirOptions, ) Io.Writer.Error!void` |
| `writeFile` | `pub fn writeFile( writer: *Writer, /// The file format uses '/' for path separators. '\\' is allowed in paths, however it is not /// considered a path separator, and may cause the archive to be inaccessible on some operating /// systems. /// /// Relative to `prefix`. entry_path: []const u8, file_reader: *Io.File.Reader, options: WriteFileOptions, ) WriteFileError!void` |
| `writeFileStream` | `pub fn writeFileStream( writer: *Writer, /// The file format uses '/' for path separators. '\\' is allowed in paths, however it is not /// considered a path separator, and may cause the archive to be inaccessible on some operating /// systems. /// /// Relative to `prefix`. entry_path: []const u8, size: u64, reader: *Io.Reader, options: WriteFileOptions, ) WriteFileStreamError!void` |
| `writeFileBytes` | `pub fn writeFileBytes( writer: *Writer, /// The file format uses '/' for path separators. '\\' is allowed in paths, however it is not /// considered a path separator, and may cause the archive to be inaccessible on some operating /// systems. /// /// Relative to `prefix`. entry_path: []const u8, content: []const u8, options: WriteFileOptions, ) Io.Writer.Error!void` |
| `writeLink` | `pub fn writeLink( writer: *Writer, /// The file format uses '/' for path separators. '\\' is allowed in paths, however it is not /// considered a path separator, and may cause the archive to be inaccessible on some operating /// systems. /// /// Relative to `prefix`. entry_path: []const u8, /// The contents of the link entry. Presumably a path that this link points to. link_name: []const u8, options: WriteLinkOptions, ) Io.Writer.Error!void` |
| `finishPedantically` | `pub fn finishPedantically(w: *Writer) Io.Writer.Error!void` |
| `init` | `pub fn init(integer: u32) error` |
| `init` | `pub fn init(integer: u64) error` |
| `fromTimestamp` | `pub fn fromTimestamp(timestamp: Io.Timestamp) error` |
| `initSize` | `pub fn initSize(size: u64) [11:0]u8` |
| `updateChecksum` | `pub fn updateChecksum(header: *Header) void` |
| `write` | `pub fn write(h: *Header, writer: *Io.Writer) Io.Writer.Error!void` |
| `setLinkname` | `pub fn setLinkname(w: *Header, link: []const u8) error` |
| `setPath` | `pub fn setPath(w: *Header, prefix: []const u8, sub_path: []const u8) error` |

## Target

| Function | Signature |
|----------|-----------|
| `isDarwin` | `pub inline fn isDarwin(tag: Tag) bool` |
| `exeFileExt` | `pub fn exeFileExt(tag: Tag, arch: Cpu.Arch) [:0]const u8` |
| `staticLibSuffix` | `pub fn staticLibSuffix(tag: Tag, abi: Abi) [:0]const u8` |
| `dynamicLibSuffix` | `pub fn dynamicLibSuffix(tag: Tag) [:0]const u8` |
| `libPrefix` | `pub fn libPrefix(tag: Os.Tag, abi: Abi) [:0]const u8` |
| `defaultVersionRange` | `pub fn defaultVersionRange(tag: Tag, arch: Cpu.Arch, abi: Abi) Os` |
| `versionRangeTag` | `pub inline fn versionRangeTag(tag: Tag) @typeInfo(TaggedVersionRange).@"union".tag_type.?` |
| `isAtLeast` | `pub inline fn isAtLeast(ver: WindowsVersion, min_ver: WindowsVersion) bool` |
| `includesVersion` | `pub inline fn includesVersion(range: Range, ver: WindowsVersion) bool` |
| `isAtLeast` | `pub inline fn isAtLeast(range: Range, min_ver: WindowsVersion) ?bool` |
| `parse` | `pub fn parse(str: []const u8) !WindowsVersion` |
| `format` | `pub fn format(wv: WindowsVersion, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `includesVersion` | `pub inline fn includesVersion(range: HurdVersionRange, ver: std.SemanticVersion) bool` |
| `isAtLeast` | `pub inline fn isAtLeast(range: HurdVersionRange, ver: std.SemanticVersion) ?bool` |
| `includesVersion` | `pub inline fn includesVersion(range: LinuxVersionRange, ver: std.SemanticVersion) bool` |
| `isAtLeast` | `pub inline fn isAtLeast(range: LinuxVersionRange, ver: std.SemanticVersion) ?bool` |
| `default` | `pub fn default(arch: Cpu.Arch, tag: Tag, abi: Abi) VersionRange` |
| `gnuLibCVersion` | `pub fn gnuLibCVersion(range: TaggedVersionRange) ?std.SemanticVersion` |
| `muslLibCVersion` | `pub fn muslLibCVersion(range: TaggedVersionRange) ?std.SemanticVersion` |
| `versionRange` | `pub inline fn versionRange(os: Os) TaggedVersionRange` |
| `isAtLeast` | `pub inline fn isAtLeast(os: Os, comptime tag: Tag, ver: switch (tag.versionRangeTag()) { .none => void, .semver, .hurd, .linux => std.SemanticVersion, .windows => WindowsVersion, }) ?bool` |
| `default` | `pub fn default(arch: Cpu.Arch, os_tag: Os.Tag) Abi` |
| `isGnu` | `pub inline fn isGnu(abi: Abi) bool` |
| `isMusl` | `pub inline fn isMusl(abi: Abi) bool` |
| `isOpenHarmony` | `pub inline fn isOpenHarmony(abi: Abi) bool` |
| `isAndroid` | `pub inline fn isAndroid(abi: Abi) bool` |
| `isN32` | `pub inline fn isN32(abi: Abi) bool` |
| `isX32` | `pub inline fn isX32(abi: Abi) bool` |
| `isIlp32` | `pub inline fn isIlp32(abi: Abi) bool` |
| `float` | `pub inline fn float(abi: Abi) Float` |
| `fileExt` | `pub fn fileExt(of: ObjectFormat, arch: Cpu.Arch) [:0]const u8` |
| `default` | `pub fn default(os_tag: Os.Tag, arch: Cpu.Arch) ObjectFormat` |
| `toElfMachine` | `pub fn toElfMachine(target: *const Target) std.elf.EM` |
| `toCoffMachine` | `pub fn toCoffMachine(target: *const Target) std.coff.IMAGE.FILE.MACHINE` |
| `isEmpty` | `pub fn isEmpty(set: Set) bool` |
| `count` | `pub fn count(set: Set) std.math.IntFittingRange(0, needed_bit_count)` |
| `isEnabled` | `pub fn isEnabled(set: Set, arch_feature_index: Index) bool` |
| `addFeature` | `pub fn addFeature(set: *Set, arch_feature_index: Index) void` |
| `addFeatureSet` | `pub fn addFeatureSet(set: *Set, other_set: Set) void` |
| `removeFeature` | `pub fn removeFeature(set: *Set, arch_feature_index: Index) void` |
| `removeFeatureSet` | `pub fn removeFeatureSet(set: *Set, other_set: Set) void` |
| `populateDependencies` | `pub fn populateDependencies(set: *Set, all_features_list: []const Cpu.Feature) void` |
| `populateDependents` | `pub fn populateDependents(set: *Set, all_features_list: []const Cpu.Feature) void` |
| `asBytes` | `pub fn asBytes(set: *const Set) *const [byte_count]u8` |
| `eql` | `pub fn eql(set: Set, other_set: Set) bool` |
| `isSuperSetOf` | `pub fn isSuperSetOf(set: Set, other_set: Set) bool` |
| `intersectWith` | `pub fn intersectWith(set: Set, other_set: Set) Set` |
| `FeatureSetFns` | `pub fn FeatureSetFns(comptime F: type) type` |
| `featureSet` | `pub fn featureSet(features: []const F) Set` |
| `featureSetHas` | `pub fn featureSetHas(set: Set, feature: F) bool` |
| `featureSetHasAny` | `pub fn featureSetHasAny(set: Set, features: anytype) bool` |
| `featureSetHasAll` | `pub fn featureSetHasAll(set: Set, features: anytype) bool` |
| `family` | `pub inline fn family(arch: Arch) Family` |
| `isX86` | `pub inline fn isX86(arch: Arch) bool` |
| `isX86_32` | `pub inline fn isX86_32(arch: Arch) bool` |
| `isArm` | `pub inline fn isArm(arch: Arch) bool` |
| `isThumb` | `pub inline fn isThumb(arch: Arch) bool` |
| `isAarch64` | `pub inline fn isAarch64(arch: Arch) bool` |
| `isArc` | `pub inline fn isArc(arch: Arch) bool` |
| `isHppa` | `pub inline fn isHppa(arch: Arch) bool` |
| `isWasm` | `pub inline fn isWasm(arch: Arch) bool` |
| `isLoongarch` | `pub inline fn isLoongarch(arch: Arch) bool` |
| `isRiscv` | `pub inline fn isRiscv(arch: Arch) bool` |
| `isRiscv32` | `pub inline fn isRiscv32(arch: Arch) bool` |
| `isRiscv64` | `pub inline fn isRiscv64(arch: Arch) bool` |
| `isMicroblaze` | `pub inline fn isMicroblaze(arch: Arch) bool` |
| `isMips` | `pub inline fn isMips(arch: Arch) bool` |
| `isMips32` | `pub inline fn isMips32(arch: Arch) bool` |
| `isMips64` | `pub inline fn isMips64(arch: Arch) bool` |
| `isMipsF32` | `pub inline fn isMipsF32(arch: Arch) bool` |
| `isMipsF64` | `pub inline fn isMipsF64(arch: Arch) bool` |
| `isMipsN8` | `pub inline fn isMipsN8(arch: Arch) bool` |
| `isMipsR6` | `pub inline fn isMipsR6(arch: Arch) bool` |
| `isPowerpc` | `pub inline fn isPowerpc(arch: Arch) bool` |
| `isPowerpc32` | `pub inline fn isPowerpc32(arch: Arch) bool` |
| `isPowerpc64` | `pub inline fn isPowerpc64(arch: Arch) bool` |
| `isSparc` | `pub inline fn isSparc(arch: Arch) bool` |
| `isSpirv` | `pub inline fn isSpirv(arch: Arch) bool` |
| `isSh` | `pub inline fn isSh(arch: Arch) bool` |
| `isBpf` | `pub inline fn isBpf(arch: Arch) bool` |
| `isNvptx` | `pub inline fn isNvptx(arch: Arch) bool` |
| `isXtensa` | `pub inline fn isXtensa(arch: Arch) bool` |
| `isZ80` | `pub inline fn isZ80(arch: Arch) bool` |
| `parseCpuModel` | `pub fn parseCpuModel(arch: Arch, cpu_name: []const u8) ?*const Cpu.Model` |
| `endian` | `pub fn endian(arch: Arch) std.builtin.Endian` |
| `allFeaturesList` | `pub fn allFeaturesList(arch: Arch) []const Cpu.Feature` |
| `allCpuModels` | `pub fn allCpuModels(arch: Arch) []const *const Cpu.Model` |
| `plan9Ext` | `pub fn plan9Ext(arch: Cpu.Arch) [:0]const u8` |
| `fromCallingConvention` | `pub fn fromCallingConvention(cc: std.builtin.CallingConvention.Tag) []const Arch` |
| `toCpu` | `pub fn toCpu(model: *const Model, arch: Arch) Cpu` |
| `generic` | `pub fn generic(arch: Arch) ?*const Model` |
| `baseline` | `pub fn baseline(arch: Arch, os: Os, abi: Abi) ?*const Model` |
| `baseline` | `pub fn baseline(arch: Arch, os: Os, abi: Abi) ?Cpu` |
| `has` | `pub fn has(cpu: Cpu, comptime family: Arch.Family, feature: @field(Target, @tagName(family)).Feature) bool` |
| `hasAny` | `pub fn hasAny(cpu: Cpu, comptime family: Arch.Family, features: []const @field(Target, @tagName(family)).Feature) bool` |
| `hasAll` | `pub fn hasAll(cpu: Cpu, comptime family: Arch.Family, features: []const @field(Target, @tagName(family)).Feature) bool` |
| `zigTriple` | `pub fn zigTriple(target: *const Target, gpa: Allocator) Allocator.Error![]u8` |
| `printZigTriple` | `pub fn printZigTriple(target: *const Target, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `exeFileExt` | `pub fn exeFileExt(target: *const Target) [:0]const u8` |
| `staticLibSuffix` | `pub fn staticLibSuffix(target: *const Target) [:0]const u8` |
| `dynamicLibSuffix` | `pub fn dynamicLibSuffix(target: *const Target) [:0]const u8` |
| `libPrefix` | `pub fn libPrefix(target: *const Target) [:0]const u8` |
| `isMinGW` | `pub inline fn isMinGW(target: *const Target) bool` |
| `isGnuLibC` | `pub inline fn isGnuLibC(target: *const Target) bool` |
| `isMuslLibC` | `pub inline fn isMuslLibC(target: *const Target) bool` |
| `isBionicLibC` | `pub inline fn isBionicLibC(target: *const Target) bool` |
| `isDarwinLibC` | `pub inline fn isDarwinLibC(target: *const Target) bool` |
| `isFreeBSDLibC` | `pub inline fn isFreeBSDLibC(target: *const Target) bool` |
| `isNetBSDLibC` | `pub inline fn isNetBSDLibC(target: *const Target) bool` |
| `isOpenBSDLibC` | `pub inline fn isOpenBSDLibC(target: *const Target) bool` |
| `requiresLibC` | `pub fn requiresLibC(target: *const Target) bool` |
| `supportsAddressSpace` | `pub fn supportsAddressSpace( target: Target, address_space: std.builtin.AddressSpace, context: ?AddressSpaceContext, ) bool` |
| `init` | `pub fn init(maybe_path: ?[]const u8) DynamicLinker` |
| `initFmt` | `pub fn initFmt(comptime fmt_str: []const u8, args: anytype) !DynamicLinker` |
| `get` | `pub fn get(dl: *const DynamicLinker) ?[]const u8` |
| `set` | `pub fn set(dl: *DynamicLinker, maybe_path: ?[]const u8) void` |
| `setFmt` | `pub fn setFmt(dl: *DynamicLinker, comptime fmt_str: []const u8, args: anytype) !void` |
| `eql` | `pub fn eql(lhs: DynamicLinker, rhs: DynamicLinker) bool` |
| `kind` | `pub fn kind(os: Os.Tag) Kind` |
| `standard` | `pub fn standard(arch: Cpu.Arch, os: Os.Tag, abi: Abi) DynamicLinker` |
| `standardDynamicLinkerPath` | `pub fn standardDynamicLinkerPath(target: *const Target) DynamicLinker` |
| `ptrBitWidth_cpu_abi` | `pub fn ptrBitWidth_cpu_abi(cpu: Cpu, abi: Abi) u16` |
| `ptrBitWidth_arch_abi` | `pub fn ptrBitWidth_arch_abi(cpu_arch: Cpu.Arch, abi: Abi) u16` |
| `ptrBitWidth` | `pub fn ptrBitWidth(target: *const Target) u16` |
| `stackAlignment` | `pub fn stackAlignment(target: *const Target) u16` |
| `stackGrowth` | `pub fn stackGrowth(target: *const Target) StackGrowth` |
| `cCharSignedness` | `pub fn cCharSignedness(target: *const Target) ?std.builtin.Signedness` |
| `cTypeByteSize` | `pub fn cTypeByteSize(t: *const Target, c_type: CType) ?u16` |
| `cTypeBitSize` | `pub fn cTypeBitSize(target: *const Target, c_type: CType) ?u16` |
| `cTypeAlignment` | `pub fn cTypeAlignment(target: *const Target, c_type: CType) ?u16` |
| `cMaxIntAlignment` | `pub fn cMaxIntAlignment(target: *const Target) u16` |
| `cCallingConvention` | `pub fn cCallingConvention(target: *const Target) ?std.builtin.CallingConvention` |

## Target / Query

| Function | Signature |
|----------|-----------|
| `eql` | `pub fn eql(a: CpuModel, b: CpuModel) bool` |
| `eql` | `pub fn eql(a: OsVersion, b: OsVersion) bool` |
| `eqlOpt` | `pub fn eqlOpt(a: ?OsVersion, b: ?OsVersion) bool` |
| `fromTarget` | `pub fn fromTarget(target: *const Target) Query` |
| `parse` | `pub fn parse(args: ParseOptions) !Query` |
| `parseCpuArch` | `pub fn parseCpuArch(args: ParseOptions) ?Target.Cpu.Arch` |
| `parseVersion` | `pub fn parseVersion(ver: []const u8) error` |
| `isNativeCpu` | `pub fn isNativeCpu(self: Query) bool` |
| `isNativeOs` | `pub fn isNativeOs(self: Query) bool` |
| `isNativeAbi` | `pub fn isNativeAbi(self: Query) bool` |
| `isNativeTriple` | `pub fn isNativeTriple(self: Query) bool` |
| `isNative` | `pub fn isNative(self: Query) bool` |
| `canDetectLibC` | `pub fn canDetectLibC(self: Query) bool` |
| `format` | `pub fn format(print: PrintVersion, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `printZigTriple` | `pub fn printZigTriple(query: *const Query, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `printCpu` | `pub fn printCpu(query: *const Query, w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `zigTriple` | `pub fn zigTriple(query: Query, gpa: Allocator) Allocator.Error![]u8` |
| `serializeCpu` | `pub fn serializeCpu(query: Query, gpa: Allocator, buffer: *std.ArrayList(u8)) Allocator.Error!void` |
| `serializeCpuAlloc` | `pub fn serializeCpuAlloc(query: Query, gpa: Allocator) Allocator.Error![]u8` |
| `allocDescription` | `pub fn allocDescription(query: Query, allocator: Allocator) ![]u8` |
| `setGnuLibCVersion` | `pub fn setGnuLibCVersion(query: *Query, major: u32, minor: u32, patch: u32) void` |
| `eql` | `pub fn eql(a: Query, b: Query) bool` |

## testing

| Function | Signature |
|----------|-----------|
| `failPrint` | `pub fn failPrint(comptime fmt: []const u8, args: anytype) void` |
| `expectEqual` | `pub inline fn expectEqual(expected: anytype, actual: anytype) !void` |
| `expectApproxEqAbs` | `pub inline fn expectApproxEqAbs(expected: anytype, actual: anytype, tolerance: anytype) !void` |
| `expectApproxEqRel` | `pub inline fn expectApproxEqRel(expected: anytype, actual: anytype, tolerance: anytype) !void` |
| `expectEqualSlices` | `pub fn expectEqualSlices(comptime T: type, expected: []const T, actual: []const T) !void` |
| `write` | `pub fn write(self: Self, writer: *Io.Writer) !void` |
| `write` | `pub fn write(self: BytesDiffer, writer: *Io.Writer) !void` |
| `expectEqualSentinel` | `pub fn expectEqualSentinel(comptime T: type, comptime sentinel: T, expected: [:sentinel]const T, actual: [:sentinel]const T) !void` |
| `expect` | `pub fn expect(ok: bool) !void` |
| `cleanup` | `pub fn cleanup(self: *TmpDir) void` |
| `tmpDir` | `pub fn tmpDir(opts: Io.Dir.OpenOptions) TmpDir` |
| `expectError` | `pub fn expectError(expected_error: anyerror, actual_error_union: anytype) !void` |
| `expectFmt` | `pub fn expectFmt(expected: []const u8, comptime template: []const u8, args: anytype) !void` |
| `expectEqualStrings` | `pub fn expectEqualStrings(expected: []const u8, actual: []const u8) !void` |
| `expectStringStartsWith` | `pub fn expectStringStartsWith(actual: []const u8, expected_starts_with: []const u8) !void` |
| `expectStringEndsWith` | `pub fn expectStringEndsWith(actual: []const u8, expected_ends_with: []const u8) !void` |
| `expectEqualDeep` | `pub inline fn expectEqualDeep(expected: anytype, actual: anytype) error` |
| `format` | `pub fn format(self: @This(), writer: *Io.Writer) !void` |
| `failPrintIndicatorLine` | `pub fn failPrintIndicatorLine(source: []const u8, indicator_index: usize) void` |
| `failPrintWithVisibleNewlines` | `pub fn failPrintWithVisibleNewlines(source: []const u8) void` |
| `failPrintLine` | `pub fn failPrintLine(line: []const u8) void` |
| `checkAllAllocationFailures` | `pub fn checkAllAllocationFailures( backing_allocator: std.mem.Allocator, comptime test_fn: anytype, extra_args: CheckAllAllocationFailuresExtraArgs(@TypeOf(test_fn)), ) !void` |
| `refAllDecls` | `pub fn refAllDecls(comptime T: type) void` |
| `fuzz` | `pub inline fn fuzz( context: anytype, comptime testOne: fn (context: @TypeOf(context), smith: *Smith) anyerror!void, options: FuzzInputOptions, ) anyerror!void` |
| `init` | `pub fn init(buffer: []u8, calls: []const Call) Reader` |
| `init` | `pub fn init(in: *Io.Reader, buffer: []u8) ReaderIndirect` |
| `init` | `pub fn init(out: *Io.Writer, buffer: []u8) WriterIndirect` |

## testing / FailingAllocator

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(internal_allocator: mem.Allocator, config: Config) FailingAllocator` |
| `allocator` | `pub fn allocator(self: *FailingAllocator) mem.Allocator` |
| `getStackTrace` | `pub fn getStackTrace(self: *FailingAllocator) std.debug.StackTrace` |

## testing / Smith

| Function | Signature |
|----------|-----------|
| `baselineWeights` | `pub inline fn baselineWeights(T: type) []const Weight` |
| `valueWithHash` | `pub fn valueWithHash(s: *Smith, T: type, hash: u32) T` |
| `valueWeightedWithHash` | `pub fn valueWeightedWithHash(s: *Smith, T: type, weights: []const Weight, hash: u32) T` |
| `valueRangeAtMostWithHash` | `pub fn valueRangeAtMostWithHash(s: *Smith, T: type, at_least: T, at_most: T, hash: u32) T` |
| `valueRangeLessThanWithHash` | `pub fn valueRangeLessThanWithHash(s: *Smith, T: type, at_least: T, less_than: T, hash: u32) T` |
| `indexWithHash` | `pub fn indexWithHash(s: *Smith, len: usize, hash: u32) usize` |
| `boolWeightedWithHash` | `pub fn boolWeightedWithHash(s: *Smith, false_weight: u64, true_weight: u64, hash: u32) bool` |
| `eosWithHash` | `pub fn eosWithHash(s: *Smith, hash: u32) bool` |
| `eosWeightedWithHash` | `pub fn eosWeightedWithHash(s: *Smith, weights: []const Weight, hash: u32) bool` |
| `eosWeightedSimpleWithHash` | `pub fn eosWeightedSimpleWithHash(s: *Smith, false_weight: u64, true_weight: u64, hash: u32) bool` |
| `bytesWithHash` | `pub fn bytesWithHash(s: *Smith, out: []u8, hash: u32) void` |
| `bytesWeightedWithHash` | `pub fn bytesWeightedWithHash(s: *Smith, out: []u8, weights: []const Weight, hash: u32) void` |
| `sliceWithHash` | `pub fn sliceWithHash(s: *Smith, buf: []u8, hash: u32) u32` |
| `sliceWeightedBytesWithHash` | `pub fn sliceWeightedBytesWithHash( s: *Smith, buf: []u8, byte_weights: []const Weight, hash: u32, ) u32` |
| `sliceWeightedWithHash` | `pub fn sliceWeightedWithHash( s: *Smith, buf: []u8, len_weights: []const Weight, byte_weights: []const Weight, hash: u32, ) u32` |

## Thread

| Function | Signature |
|----------|-----------|
| `setName` | `pub fn setName(self: Thread, io: Io, name: []const u8) SetNameError!void` |
| `getName` | `pub fn getName(self: Thread, buffer_ptr: *[max_name_len:0]u8) GetNameError!?[]const u8` |
| `getCurrentId` | `pub fn getCurrentId() Id` |
| `getCpuCount` | `pub fn getCpuCount() CpuCountError!usize` |
| `spawn` | `pub fn spawn(config: SpawnConfig, comptime function: anytype, args: anytype) SpawnError!Thread` |
| `getHandle` | `pub fn getHandle(self: Thread) Handle` |
| `detach` | `pub fn detach(self: Thread) void` |
| `join` | `pub fn join(self: Thread) void` |
| `yield` | `pub fn yield() YieldError!void` |
| `run` | `pub fn run(ctx: *@This()) !void` |
| `maybeAttachSignalStack` | `pub fn maybeAttachSignalStack() void` |

## time / epoch

| Function | Signature |
|----------|-----------|
| `isLeapYear` | `pub fn isLeapYear(year: Year) bool` |
| `getDaysInYear` | `pub fn getDaysInYear(year: Year) u9` |
| `numeric` | `pub fn numeric(self: Month) u4` |
| `getDaysInMonth` | `pub fn getDaysInMonth(year: Year, month: Month) u5` |
| `calculateMonthDay` | `pub fn calculateMonthDay(self: YearAndDay) MonthAndDay` |
| `calculateYearDay` | `pub fn calculateYearDay(self: EpochDay) YearAndDay` |
| `getHoursIntoDay` | `pub fn getHoursIntoDay(self: DaySeconds) u5` |
| `getMinutesIntoHour` | `pub fn getMinutesIntoHour(self: DaySeconds) u6` |
| `getSecondsIntoMinute` | `pub fn getSecondsIntoMinute(self: DaySeconds) u6` |
| `getEpochDay` | `pub fn getEpochDay(self: EpochSeconds) EpochDay` |
| `getDaySeconds` | `pub fn getDaySeconds(self: EpochSeconds) DaySeconds` |

## treap

| Function | Signature |
|----------|-----------|
| `Treap` | `pub fn Treap(comptime Key: type, comptime compareFn: anytype) type` |
| `next` | `pub fn next(node: *Node) ?*Node` |
| `prev` | `pub fn prev(node: *Node) ?*Node` |
| `getMin` | `pub fn getMin(self: Self) ?*Node` |
| `getMax` | `pub fn getMax(self: Self) ?*Node` |
| `getEntryFor` | `pub fn getEntryFor(self: *Self, key: Key) Entry` |
| `getEntryForExisting` | `pub fn getEntryForExisting(self: *Self, node: *Node) Entry` |
| `set` | `pub fn set(self: *Entry, new_node: ?*Node) void` |
| `next` | `pub fn next(it: *InorderIterator) ?*Node` |
| `inorderIterator` | `pub fn inorderIterator(self: *Self) InorderIterator` |
| `init` | `pub fn init(slice: []T, rng: std.Random) Self` |
| `reset` | `pub fn reset(self: *Self) void` |
| `next` | `pub fn next(self: *Self) ?*T` |

## tz

| Function | Signature |
|----------|-----------|
| `name` | `pub fn name(self: *const Timetype) [:0]const u8` |
| `isDst` | `pub fn isDst(self: Timetype) bool` |
| `standardTimeIndicator` | `pub fn standardTimeIndicator(self: Timetype) bool` |
| `utIndicator` | `pub fn utIndicator(self: Timetype) bool` |
| `parse` | `pub fn parse(allocator: Allocator, reader: *Reader) !Tz` |
| `deinit` | `pub fn deinit(self: *Tz) void` |

## unicode

| Function | Signature |
|----------|-----------|
| `utf8CodepointSequenceLength` | `pub fn utf8CodepointSequenceLength(c: u21) !u3` |
| `utf8ByteSequenceLength` | `pub fn utf8ByteSequenceLength(first_byte: u8) !u3` |
| `utf8Encode` | `pub fn utf8Encode(c: u21, out: []u8) error` |
| `utf8EncodeComptime` | `pub inline fn utf8EncodeComptime(comptime c: u21) [ utf8CodepointSequenceLength(c) catch |err| @compileError(@errorName(err)) ]u8` |
| `utf8Decode` | `pub fn utf8Decode(bytes: []const u8) Utf8DecodeError!u21` |
| `utf8Decode2` | `pub fn utf8Decode2(bytes: [2]u8) Utf8Decode2Error!u21` |
| `utf8Decode3` | `pub fn utf8Decode3(bytes: [3]u8) Utf8Decode3Error!u21` |
| `utf8Decode3AllowSurrogateHalf` | `pub fn utf8Decode3AllowSurrogateHalf(bytes: [3]u8) Utf8Decode3AllowSurrogateHalfError!u21` |
| `utf8Decode4` | `pub fn utf8Decode4(bytes: [4]u8) Utf8Decode4Error!u21` |
| `utf8ValidCodepoint` | `pub fn utf8ValidCodepoint(value: u21) bool` |
| `utf8CountCodepoints` | `pub fn utf8CountCodepoints(s: []const u8) !usize` |
| `utf8ValidateSlice` | `pub fn utf8ValidateSlice(input: []const u8) bool` |
| `init` | `pub fn init(s: []const u8) !Utf8View` |
| `initUnchecked` | `pub fn initUnchecked(s: []const u8) Utf8View` |
| `initComptime` | `pub inline fn initComptime(comptime s: []const u8) Utf8View` |
| `iterator` | `pub fn iterator(s: Utf8View) Utf8Iterator` |
| `nextCodepointSlice` | `pub fn nextCodepointSlice(it: *Utf8Iterator) ?[]const u8` |
| `nextCodepoint` | `pub fn nextCodepoint(it: *Utf8Iterator) ?u21` |
| `peek` | `pub fn peek(it: *Utf8Iterator, n: usize) []const u8` |
| `peekCodepoint` | `pub fn peekCodepoint(it: *Utf8Iterator) ?u21` |
| `utf16IsHighSurrogate` | `pub fn utf16IsHighSurrogate(c: u16) bool` |
| `utf16IsLowSurrogate` | `pub fn utf16IsLowSurrogate(c: u16) bool` |
| `utf16CodepointSequenceLength` | `pub fn utf16CodepointSequenceLength(c: u21) !u2` |
| `utf16CodeUnitSequenceLength` | `pub fn utf16CodeUnitSequenceLength(first_code_unit: u16) !u2` |
| `utf16DecodeSurrogatePair` | `pub fn utf16DecodeSurrogatePair(surrogate_pair: []const u16) !u21` |
| `init` | `pub fn init(s: []const u16) Utf16LeIterator` |
| `nextCodepoint` | `pub fn nextCodepoint(it: *Utf16LeIterator) NextCodepointError!?u21` |
| `utf16CountCodepoints` | `pub fn utf16CountCodepoints(utf16le: []const u16) !usize` |
| `fmtUtf8` | `pub fn fmtUtf8(utf8: []const u8) std.fmt.Alt([]const u8, formatUtf8)` |
| `utf16LeToUtf8ArrayList` | `pub fn utf16LeToUtf8ArrayList(allocator: Allocator, result: *std.ArrayList(u8), utf16le: []const u16) Utf16LeToUtf8AllocError!void` |
| `utf16LeToUtf8Alloc` | `pub fn utf16LeToUtf8Alloc(allocator: Allocator, utf16le: []const u16) Utf16LeToUtf8AllocError![]u8` |
| `utf16LeToUtf8AllocZ` | `pub fn utf16LeToUtf8AllocZ(allocator: Allocator, utf16le: []const u16) Utf16LeToUtf8AllocError![:0]u8` |
| `utf16LeToUtf8` | `pub fn utf16LeToUtf8(utf8: []u8, utf16le: []const u16) Utf16LeToUtf8Error!usize` |
| `utf8ToUtf16LeArrayList` | `pub fn utf8ToUtf16LeArrayList(allocator: Allocator, result: *std.ArrayList(u16), utf8: []const u8) error` |
| `utf8ToUtf16LeAlloc` | `pub fn utf8ToUtf16LeAlloc(allocator: Allocator, utf8: []const u8) error` |
| `utf8ToUtf16LeAllocZ` | `pub fn utf8ToUtf16LeAllocZ(allocator: Allocator, utf8: []const u8) error` |
| `utf8ToUtf16Le` | `pub fn utf8ToUtf16Le(utf16le: []u16, utf8: []const u8) error` |
| `utf8ToUtf16LeImpl` | `pub fn utf8ToUtf16LeImpl(utf16le: []u16, utf8: []const u8, comptime surrogates: Surrogates) !usize` |
| `utf8ToUtf16LeStringLiteral` | `pub fn utf8ToUtf16LeStringLiteral(comptime utf8: []const u8) *const [calcUtf16LeLen(utf8) catch |err| @compileError(err):0]u16` |
| `wtf8ToWtf16LeStringLiteral` | `pub fn wtf8ToWtf16LeStringLiteral(comptime wtf8: []const u8) *const [calcWtf16LeLen(wtf8) catch |err| @compileError(err):0]u16` |
| `calcUtf16LeLenImpl` | `pub fn calcUtf16LeLenImpl(utf8: []const u8, comptime surrogates: Surrogates) !usize` |
| `calcUtf16LeLen` | `pub fn calcUtf16LeLen(utf8: []const u8) CalcUtf16LeLenError!usize` |
| `calcWtf16LeLen` | `pub fn calcWtf16LeLen(wtf8: []const u8) CalcWtf16LeLenError!usize` |
| `fmtUtf16Le` | `pub fn fmtUtf16Le(utf16le: []const u16) std.fmt.Alt([]const u16, formatUtf16Le)` |
| `isSurrogateCodepoint` | `pub fn isSurrogateCodepoint(c: u21) bool` |
| `wtf8Encode` | `pub fn wtf8Encode(c: u21, out: []u8) error` |
| `wtf8Decode` | `pub fn wtf8Decode(bytes: []const u8) Wtf8DecodeError!u21` |
| `wtf8ValidateSlice` | `pub fn wtf8ValidateSlice(input: []const u8) bool` |
| `init` | `pub fn init(s: []const u8) error` |
| `initUnchecked` | `pub fn initUnchecked(s: []const u8) Wtf8View` |
| `initComptime` | `pub inline fn initComptime(comptime s: []const u8) Wtf8View` |
| `iterator` | `pub fn iterator(s: Wtf8View) Wtf8Iterator` |
| `nextCodepointSlice` | `pub fn nextCodepointSlice(it: *Wtf8Iterator) ?[]const u8` |
| `nextCodepoint` | `pub fn nextCodepoint(it: *Wtf8Iterator) ?u21` |
| `peek` | `pub fn peek(it: *Wtf8Iterator, n: usize) []const u8` |
| `peekCodepoint` | `pub fn peekCodepoint(it: *Wtf8Iterator) ?u21` |
| `wtf16LeToWtf8ArrayList` | `pub fn wtf16LeToWtf8ArrayList(allocator: Allocator, result: *std.ArrayList(u8), utf16le: []const u16) Allocator.Error!void` |
| `wtf16LeToWtf8Alloc` | `pub fn wtf16LeToWtf8Alloc(allocator: Allocator, wtf16le: []const u16) Allocator.Error![]u8` |
| `wtf16LeToWtf8AllocZ` | `pub fn wtf16LeToWtf8AllocZ(allocator: Allocator, wtf16le: []const u16) Allocator.Error![:0]u8` |
| `wtf16LeToWtf8` | `pub fn wtf16LeToWtf8(wtf8: []u8, wtf16le: []const u16) usize` |
| `wtf8ToWtf16LeArrayList` | `pub fn wtf8ToWtf16LeArrayList(allocator: Allocator, result: *std.ArrayList(u16), wtf8: []const u8) error` |
| `wtf8ToWtf16LeAlloc` | `pub fn wtf8ToWtf16LeAlloc(allocator: Allocator, wtf8: []const u8) error` |
| `wtf8ToWtf16LeAllocZ` | `pub fn wtf8ToWtf16LeAllocZ(allocator: Allocator, wtf8: []const u8) error` |
| `wtf8ToWtf16Le` | `pub fn wtf8ToWtf16Le(wtf16le: []u16, wtf8: []const u8) error` |
| `wtf8ToUtf8Lossy` | `pub fn wtf8ToUtf8Lossy(utf8: []u8, wtf8: []const u8) error` |
| `wtf8ToUtf8LossyAlloc` | `pub fn wtf8ToUtf8LossyAlloc(allocator: Allocator, wtf8: []const u8) error` |
| `wtf8ToUtf8LossyAllocZ` | `pub fn wtf8ToUtf8LossyAllocZ(allocator: Allocator, wtf8: []const u8) error` |
| `init` | `pub fn init(s: []const u16) Wtf16LeIterator` |
| `nextCodepoint` | `pub fn nextCodepoint(it: *Wtf16LeIterator) ?u21` |
| `calcWtf8Len` | `pub fn calcWtf8Len(wtf16le: []const u16) usize` |

## Uri

| Function | Signature |
|----------|-----------|
| `isEmpty` | `pub fn isEmpty(component: Component) bool` |
| `toRaw` | `pub fn toRaw(component: Component, buffer: []u8) error` |
| `toRawMaybeAlloc` | `pub fn toRawMaybeAlloc(component: Component, arena: Allocator) Allocator.Error![]const u8` |
| `formatRaw` | `pub fn formatRaw(component: Component, w: *Writer) Writer.Error!void` |
| `formatEscaped` | `pub fn formatEscaped(component: Component, w: *Writer) Writer.Error!void` |
| `formatUser` | `pub fn formatUser(component: Component, w: *Writer) Writer.Error!void` |
| `formatPassword` | `pub fn formatPassword(component: Component, w: *Writer) Writer.Error!void` |
| `formatHost` | `pub fn formatHost(component: Component, w: *Writer) Writer.Error!void` |
| `formatPath` | `pub fn formatPath(component: Component, w: *Writer) Writer.Error!void` |
| `formatQuery` | `pub fn formatQuery(component: Component, w: *Writer) Writer.Error!void` |
| `formatFragment` | `pub fn formatFragment(component: Component, w: *Writer) Writer.Error!void` |
| `percentEncode` | `pub fn percentEncode(w: *Writer, raw: []const u8, comptime isValidChar: fn (u8) bool) Writer.Error!void` |
| `percentDecodeBackwards` | `pub fn percentDecodeBackwards(output: []u8, input: []const u8) []u8` |
| `percentDecodeInPlace` | `pub fn percentDecodeInPlace(buffer: []u8) []u8` |
| `parseAfterScheme` | `pub fn parseAfterScheme(scheme: []const u8, text: []const u8) ParseError!Uri` |
| `format` | `pub fn format(uri: *const Uri, writer: *Writer) Writer.Error!void` |
| `writeToStream` | `pub fn writeToStream(uri: *const Uri, writer: *Writer, flags: Format.Flags) Writer.Error!void` |
| `default` | `pub fn default(f: Format, writer: *Writer) Writer.Error!void` |
| `fmt` | `pub fn fmt(uri: *const Uri, flags: Format.Flags) std.fmt.Alt(Format, Format.default)` |
| `parse` | `pub fn parse(text: []const u8) ParseError!Uri` |
| `resolveInPlace` | `pub fn resolveInPlace(base: Uri, new_len: usize, aux_buf: *[]u8) ResolveInPlaceError!Uri` |

## valgrind

| Function | Signature |
|----------|-----------|
| `doClientRequest` | `pub fn doClientRequest(default: usize, request: usize, a1: usize, a2: usize, a3: usize, a4: usize, a5: usize) usize` |
| `ToolBase` | `pub fn ToolBase(base: [2]u8) u32` |
| `IsTool` | `pub fn IsTool(base: [2]u8, code: usize) bool` |
| `runningOnValgrind` | `pub fn runningOnValgrind() usize` |
| `discardTranslations` | `pub fn discardTranslations(qzz: []const u8) void` |
| `innerThreads` | `pub fn innerThreads(qzz: [*]u8) void` |
| `nonSimdCall0` | `pub fn nonSimdCall0(func: fn (usize) usize) usize` |
| `nonSimdCall1` | `pub fn nonSimdCall1(func: fn (usize, usize) usize, a1: usize) usize` |
| `nonSimdCall2` | `pub fn nonSimdCall2(func: fn (usize, usize, usize) usize, a1: usize, a2: usize) usize` |
| `nonSimdCall3` | `pub fn nonSimdCall3(func: fn (usize, usize, usize, usize) usize, a1: usize, a2: usize, a3: usize) usize` |
| `countErrors` | `pub fn countErrors() usize` |
| `mallocLikeBlock` | `pub fn mallocLikeBlock(mem: []u8, rzB: usize, is_zeroed: bool) void` |
| `resizeInPlaceBlock` | `pub fn resizeInPlaceBlock(oldmem: []u8, newsize: usize, rzB: usize) void` |
| `freeLikeBlock` | `pub fn freeLikeBlock(addr: [*]u8, rzB: usize) void` |
| `createMempool` | `pub fn createMempool(pool: [*]u8, rzB: usize, is_zeroed: bool, flags: usize) void` |
| `destroyMempool` | `pub fn destroyMempool(pool: [*]u8) void` |
| `mempoolAlloc` | `pub fn mempoolAlloc(pool: [*]u8, mem: []u8) void` |
| `mempoolFree` | `pub fn mempoolFree(pool: [*]u8, addr: [*]u8) void` |
| `mempoolTrim` | `pub fn mempoolTrim(pool: [*]u8, mem: []u8) void` |
| `moveMempool` | `pub fn moveMempool(poolA: [*]u8, poolB: [*]u8) void` |
| `mempoolChange` | `pub fn mempoolChange(pool: [*]u8, addrA: [*]u8, mem: []u8) void` |
| `mempoolExists` | `pub fn mempoolExists(pool: [*]u8) bool` |
| `stackRegister` | `pub fn stackRegister(stack: []u8) usize` |
| `stackDeregister` | `pub fn stackDeregister(id: usize) void` |
| `stackChange` | `pub fn stackChange(id: usize, newstack: []u8) void` |
| `loadPdbDebuginfo` | `pub fn loadPdbDebuginfo(fd, ptr, total_size, delta) void` |
| `mapIpToSrcloc` | `pub fn mapIpToSrcloc(addr: *const u8, buf64: [64]u8) usize` |
| `disableErrorReporting` | `pub fn disableErrorReporting() void` |
| `enableErrorReporting` | `pub fn enableErrorReporting() void` |
| `monitorCommand` | `pub fn monitorCommand(command: [*]u8) bool` |

## valgrind / cachegrind

| Function | Signature |
|----------|-----------|
| `startInstrumentation` | `pub fn startInstrumentation() void` |
| `stopInstrumentation` | `pub fn stopInstrumentation() void` |

## valgrind / callgrind

| Function | Signature |
|----------|-----------|
| `dumpStats` | `pub fn dumpStats() void` |
| `dumpStatsAt` | `pub fn dumpStatsAt(pos_str: [*:0]const u8) void` |
| `zeroStats` | `pub fn zeroStats() void` |
| `toggleCollect` | `pub fn toggleCollect() void` |
| `startInstrumentation` | `pub fn startInstrumentation() void` |
| `stopInstrumentation` | `pub fn stopInstrumentation() void` |

## valgrind / memcheck

| Function | Signature |
|----------|-----------|
| `makeMemNoAccess` | `pub fn makeMemNoAccess(qzz: []const u8) void` |
| `makeMemUndefined` | `pub fn makeMemUndefined(qzz: []const u8) void` |
| `makeMemDefined` | `pub fn makeMemDefined(qzz: []const u8) void` |
| `makeMemDefinedIfAddressable` | `pub fn makeMemDefinedIfAddressable(qzz: []const u8) void` |
| `createBlock` | `pub fn createBlock(qzz: []const u8, desc: [*:0]const u8) usize` |
| `discard` | `pub fn discard(blkindex: usize) bool` |
| `checkMemIsAddressable` | `pub fn checkMemIsAddressable(qzz: []const u8) usize` |
| `checkMemIsDefined` | `pub fn checkMemIsDefined(qzz: []const u8) usize` |
| `doLeakCheck` | `pub fn doLeakCheck() void` |
| `doAddedLeakCheck` | `pub fn doAddedLeakCheck() void` |
| `doChangedLeakCheck` | `pub fn doChangedLeakCheck() void` |
| `doQuickLeakCheck` | `pub fn doQuickLeakCheck() void` |
| `countLeaks` | `pub fn countLeaks() CountResult` |
| `countLeakBlocks` | `pub fn countLeakBlocks() CountResult` |
| `getVbits` | `pub fn getVbits(zza: []u8, zzvbits: []u8) u2` |
| `setVbits` | `pub fn setVbits(zzvbits: []u8, zza: []u8) u2` |
| `disableAddrErrorReportingInRange` | `pub fn disableAddrErrorReportingInRange(qzz: []u8) usize` |
| `enableAddrErrorReportingInRange` | `pub fn enableAddrErrorReportingInRange(qzz: []u8) usize` |

## wasm

| Function | Signature |
|----------|-----------|
| `fromValtype` | `pub fn fromValtype(valtype: Valtype) BlockType` |

## zig / Ast

| Function | Signature |
|----------|-----------|
| `unwrap` | `pub fn unwrap(oti: OptionalTokenIndex) ?TokenIndex` |
| `fromToken` | `pub fn fromToken(ti: TokenIndex) OptionalTokenIndex` |
| `fromOptional` | `pub fn fromOptional(oti: ?TokenIndex) OptionalTokenIndex` |
| `init` | `pub fn init(base: TokenIndex, destination: TokenIndex) TokenOffset` |
| `toOptional` | `pub fn toOptional(to: TokenOffset) OptionalTokenOffset` |
| `toAbsolute` | `pub fn toAbsolute(offset: TokenOffset, base: TokenIndex) TokenIndex` |
| `unwrap` | `pub fn unwrap(oto: OptionalTokenOffset) ?TokenOffset` |
| `tokenTag` | `pub fn tokenTag(tree: *const Ast, token_index: TokenIndex) Token.Tag` |
| `tokenStart` | `pub fn tokenStart(tree: *const Ast, token_index: TokenIndex) ByteOffset` |
| `nodeTag` | `pub fn nodeTag(tree: *const Ast, node: Node.Index) Node.Tag` |
| `nodeMainToken` | `pub fn nodeMainToken(tree: *const Ast, node: Node.Index) TokenIndex` |
| `nodeData` | `pub fn nodeData(tree: *const Ast, node: Node.Index) Node.Data` |
| `isTokenPrecededByTags` | `pub fn isTokenPrecededByTags( tree: *const Ast, ti: TokenIndex, expected_token_tags: []const Token.Tag, ) bool` |
| `deinit` | `pub fn deinit(tree: *Ast, gpa: Allocator) void` |
| `parse` | `pub fn parse(gpa: Allocator, source: [:0]const u8, options: ParseOptions) Allocator.Error!Ast` |
| `parseTokens` | `pub fn parseTokens( gpa: Allocator, source: [:0]const u8, tokens: Ast.TokenList.Slice, options: ParseOptions, ) Allocator.Error!Ast` |
| `renderAlloc` | `pub fn renderAlloc(tree: Ast, gpa: Allocator) error` |
| `render` | `pub fn render(tree: Ast, gpa: Allocator, w: *Writer, fixups: Render.Fixups) Render.Error!void` |
| `errorOffset` | `pub fn errorOffset(tree: Ast, parse_error: Error) u32` |
| `tokenLocation` | `pub fn tokenLocation(self: Ast, start_offset: ByteOffset, token_index: TokenIndex) Location` |
| `tokenSlice` | `pub fn tokenSlice(tree: Ast, token_index: TokenIndex) []const u8` |
| `extraDataSlice` | `pub fn extraDataSlice(tree: Ast, range: Node.SubRange, comptime T: type) []const T` |
| `extraDataSliceWithLen` | `pub fn extraDataSliceWithLen(tree: Ast, start: ExtraIndex, len: u32, comptime T: type) []const T` |
| `extraData` | `pub fn extraData(tree: Ast, index: ExtraIndex, comptime T: type) T` |
| `rootDecls` | `pub fn rootDecls(tree: Ast) []const Node.Index` |
| `renderError` | `pub fn renderError(tree: Ast, parse_error: Error, w: *Writer) Writer.Error!void` |
| `firstToken` | `pub fn firstToken(tree: Ast, node: Node.Index) TokenIndex` |
| `lastToken` | `pub fn lastToken(tree: Ast, node: Node.Index) TokenIndex` |
| `tokensOnSameLine` | `pub fn tokensOnSameLine(tree: Ast, token1: TokenIndex, token2: TokenIndex) bool` |
| `getNodeSource` | `pub fn getNodeSource(tree: Ast, node: Node.Index) []const u8` |
| `globalVarDecl` | `pub fn globalVarDecl(tree: Ast, node: Node.Index) full.VarDecl` |
| `localVarDecl` | `pub fn localVarDecl(tree: Ast, node: Node.Index) full.VarDecl` |
| `simpleVarDecl` | `pub fn simpleVarDecl(tree: Ast, node: Node.Index) full.VarDecl` |
| `alignedVarDecl` | `pub fn alignedVarDecl(tree: Ast, node: Node.Index) full.VarDecl` |
| `assignDestructure` | `pub fn assignDestructure(tree: Ast, node: Node.Index) full.AssignDestructure` |
| `ifSimple` | `pub fn ifSimple(tree: Ast, node: Node.Index) full.If` |
| `ifFull` | `pub fn ifFull(tree: Ast, node: Node.Index) full.If` |
| `containerField` | `pub fn containerField(tree: Ast, node: Node.Index) full.ContainerField` |
| `containerFieldInit` | `pub fn containerFieldInit(tree: Ast, node: Node.Index) full.ContainerField` |
| `containerFieldAlign` | `pub fn containerFieldAlign(tree: Ast, node: Node.Index) full.ContainerField` |
| `fnProtoSimple` | `pub fn fnProtoSimple(tree: Ast, buffer: *[1]Node.Index, node: Node.Index) full.FnProto` |
| `fnProtoMulti` | `pub fn fnProtoMulti(tree: Ast, node: Node.Index) full.FnProto` |
| `fnProtoOne` | `pub fn fnProtoOne(tree: Ast, buffer: *[1]Node.Index, node: Node.Index) full.FnProto` |
| `fnProto` | `pub fn fnProto(tree: Ast, node: Node.Index) full.FnProto` |
| `structInitOne` | `pub fn structInitOne(tree: Ast, buffer: *[1]Node.Index, node: Node.Index) full.StructInit` |
| `structInitDotTwo` | `pub fn structInitDotTwo(tree: Ast, buffer: *[2]Node.Index, node: Node.Index) full.StructInit` |
| `structInitDot` | `pub fn structInitDot(tree: Ast, node: Node.Index) full.StructInit` |
| `structInit` | `pub fn structInit(tree: Ast, node: Node.Index) full.StructInit` |
| `arrayInitOne` | `pub fn arrayInitOne(tree: Ast, buffer: *[1]Node.Index, node: Node.Index) full.ArrayInit` |
| `arrayInitDotTwo` | `pub fn arrayInitDotTwo(tree: Ast, buffer: *[2]Node.Index, node: Node.Index) full.ArrayInit` |
| `arrayInitDot` | `pub fn arrayInitDot(tree: Ast, node: Node.Index) full.ArrayInit` |
| `arrayInit` | `pub fn arrayInit(tree: Ast, node: Node.Index) full.ArrayInit` |
| `arrayType` | `pub fn arrayType(tree: Ast, node: Node.Index) full.ArrayType` |
| `arrayTypeSentinel` | `pub fn arrayTypeSentinel(tree: Ast, node: Node.Index) full.ArrayType` |
| `ptrTypeAligned` | `pub fn ptrTypeAligned(tree: Ast, node: Node.Index) full.PtrType` |
| `ptrTypeSentinel` | `pub fn ptrTypeSentinel(tree: Ast, node: Node.Index) full.PtrType` |
| `ptrType` | `pub fn ptrType(tree: Ast, node: Node.Index) full.PtrType` |
| `ptrTypeBitRange` | `pub fn ptrTypeBitRange(tree: Ast, node: Node.Index) full.PtrType` |
| `sliceOpen` | `pub fn sliceOpen(tree: Ast, node: Node.Index) full.Slice` |
| `slice` | `pub fn slice(tree: Ast, node: Node.Index) full.Slice` |
| `sliceSentinel` | `pub fn sliceSentinel(tree: Ast, node: Node.Index) full.Slice` |
| `containerDeclTwo` | `pub fn containerDeclTwo(tree: Ast, buffer: *[2]Node.Index, node: Node.Index) full.ContainerDecl` |
| `containerDecl` | `pub fn containerDecl(tree: Ast, node: Node.Index) full.ContainerDecl` |
| `containerDeclArg` | `pub fn containerDeclArg(tree: Ast, node: Node.Index) full.ContainerDecl` |
| `containerDeclRoot` | `pub fn containerDeclRoot(tree: Ast) full.ContainerDecl` |
| `taggedUnionTwo` | `pub fn taggedUnionTwo(tree: Ast, buffer: *[2]Node.Index, node: Node.Index) full.ContainerDecl` |
| `taggedUnion` | `pub fn taggedUnion(tree: Ast, node: Node.Index) full.ContainerDecl` |
| `taggedUnionEnumTag` | `pub fn taggedUnionEnumTag(tree: Ast, node: Node.Index) full.ContainerDecl` |
| `switchFull` | `pub fn switchFull(tree: Ast, node: Node.Index) full.Switch` |
| `switchCaseOne` | `pub fn switchCaseOne(tree: Ast, node: Node.Index) full.SwitchCase` |
| `switchCase` | `pub fn switchCase(tree: Ast, node: Node.Index) full.SwitchCase` |
| `asmSimple` | `pub fn asmSimple(tree: Ast, node: Node.Index) full.Asm` |
| `asmFull` | `pub fn asmFull(tree: Ast, node: Node.Index) full.Asm` |
| `whileSimple` | `pub fn whileSimple(tree: Ast, node: Node.Index) full.While` |
| `whileCont` | `pub fn whileCont(tree: Ast, node: Node.Index) full.While` |
| `whileFull` | `pub fn whileFull(tree: Ast, node: Node.Index) full.While` |
| `forSimple` | `pub fn forSimple(tree: Ast, node: Node.Index) full.For` |
| `forFull` | `pub fn forFull(tree: Ast, node: Node.Index) full.For` |
| `callOne` | `pub fn callOne(tree: Ast, buffer: *[1]Node.Index, node: Node.Index) full.Call` |
| `callFull` | `pub fn callFull(tree: Ast, node: Node.Index) full.Call` |
| `fullVarDecl` | `pub fn fullVarDecl(tree: Ast, node: Node.Index) ?full.VarDecl` |
| `fullIf` | `pub fn fullIf(tree: Ast, node: Node.Index) ?full.If` |
| `fullWhile` | `pub fn fullWhile(tree: Ast, node: Node.Index) ?full.While` |
| `fullFor` | `pub fn fullFor(tree: Ast, node: Node.Index) ?full.For` |
| `fullContainerField` | `pub fn fullContainerField(tree: Ast, node: Node.Index) ?full.ContainerField` |
| `fullFnProto` | `pub fn fullFnProto(tree: Ast, buffer: *[1]Ast.Node.Index, node: Node.Index) ?full.FnProto` |
| `fullStructInit` | `pub fn fullStructInit(tree: Ast, buffer: *[2]Ast.Node.Index, node: Node.Index) ?full.StructInit` |
| `fullArrayInit` | `pub fn fullArrayInit(tree: Ast, buffer: *[2]Node.Index, node: Node.Index) ?full.ArrayInit` |
| `fullArrayType` | `pub fn fullArrayType(tree: Ast, node: Node.Index) ?full.ArrayType` |
| `fullPtrType` | `pub fn fullPtrType(tree: Ast, node: Node.Index) ?full.PtrType` |
| `fullSlice` | `pub fn fullSlice(tree: Ast, node: Node.Index) ?full.Slice` |
| `fullContainerDecl` | `pub fn fullContainerDecl(tree: Ast, buffer: *[2]Ast.Node.Index, node: Node.Index) ?full.ContainerDecl` |
| `fullSwitch` | `pub fn fullSwitch(tree: Ast, node: Node.Index) ?full.Switch` |
| `fullSwitchCase` | `pub fn fullSwitchCase(tree: Ast, node: Node.Index) ?full.SwitchCase` |
| `fullAsm` | `pub fn fullAsm(tree: Ast, node: Node.Index) ?full.Asm` |
| `fullCall` | `pub fn fullCall(tree: Ast, buffer: *[1]Ast.Node.Index, node: Node.Index) ?full.Call` |
| `builtinCallParams` | `pub fn builtinCallParams(tree: Ast, buffer: *[2]Ast.Node.Index, node: Ast.Node.Index) ?[]const Node.Index` |
| `blockStatements` | `pub fn blockStatements(tree: Ast, buffer: *[2]Ast.Node.Index, node: Ast.Node.Index) ?[]const Node.Index` |
| `firstToken` | `pub fn firstToken(var_decl: VarDecl) TokenIndex` |
| `firstToken` | `pub fn firstToken(cf: ContainerField) TokenIndex` |
| `convertToNonTupleLike` | `pub fn convertToNonTupleLike(cf: *ContainerField, tree: *const Ast) void` |
| `firstToken` | `pub fn firstToken(fn_proto: FnProto) TokenIndex` |
| `next` | `pub fn next(it: *Iterator) ?Param` |
| `iterate` | `pub fn iterate(fn_proto: *const FnProto, tree: *const Ast) Iterator` |
| `toOptional` | `pub fn toOptional(i: Index) OptionalIndex` |
| `toOffset` | `pub fn toOffset(base: Index, destination: Index) Offset` |
| `unwrap` | `pub fn unwrap(oi: OptionalIndex) ?Index` |
| `fromOptional` | `pub fn fromOptional(oi: ?Index) OptionalIndex` |
| `toOptional` | `pub fn toOptional(o: Offset) OptionalOffset` |
| `toAbsolute` | `pub fn toAbsolute(offset: Offset, base: Index) Index` |
| `unwrap` | `pub fn unwrap(oo: OptionalOffset) ?Offset` |
| `isContainerField` | `pub fn isContainerField(tag: Tag) bool` |
| `nodeToSpan` | `pub fn nodeToSpan(tree: *const Ast, node: Ast.Node.Index) Span` |
| `tokenToSpan` | `pub fn tokenToSpan(tree: *const Ast, token: Ast.TokenIndex) Span` |
| `tokensToSpan` | `pub fn tokensToSpan(tree: *const Ast, start: Ast.TokenIndex, end: Ast.TokenIndex, main: Ast.TokenIndex) Span` |

## zig / Ast / Render

| Function | Signature |
|----------|-----------|
| `count` | `pub fn count(f: Fixups) usize` |
| `clearRetainingCapacity` | `pub fn clearRetainingCapacity(f: *Fixups) void` |
| `deinit` | `pub fn deinit(f: *Fixups, gpa: Allocator) void` |
| `renderTree` | `pub fn renderTree(gpa: Allocator, w: *Writer, tree: Ast, fixups: Fixups) Error!void` |
| `init` | `pub fn init(w: *Writer, starting_indent_delta: usize) AutoIndentingStream` |
| `deinit` | `pub fn deinit(self: *AutoIndentingStream, gpa: Allocator) void` |
| `writeAll` | `pub fn writeAll(ais: *AutoIndentingStream, bytes: []const u8) Error!void` |
| `print` | `pub fn print(ais: *AutoIndentingStream, comptime format: []const u8, args: anytype) Error!void` |
| `writeByte` | `pub fn writeByte(ais: *AutoIndentingStream, byte: u8) Error!void` |
| `splatByteAll` | `pub fn splatByteAll(ais: *AutoIndentingStream, byte: u8, n: usize) Error!void` |
| `setIndentDelta` | `pub fn setIndentDelta(ais: *AutoIndentingStream, new_indent_delta: usize) void` |
| `insertNewline` | `pub fn insertNewline(ais: *AutoIndentingStream) Error!void` |
| `maybeInsertNewline` | `pub fn maybeInsertNewline(ais: *AutoIndentingStream) Error!void` |
| `isLineOverIndented` | `pub fn isLineOverIndented(ais: *AutoIndentingStream) bool` |
| `disableIndentCommitting` | `pub fn disableIndentCommitting(ais: *AutoIndentingStream) void` |
| `enableIndentCommitting` | `pub fn enableIndentCommitting(ais: *AutoIndentingStream) void` |
| `pushSpace` | `pub fn pushSpace(ais: *AutoIndentingStream, gpa: Allocator, space: Space) !void` |
| `popSpace` | `pub fn popSpace(ais: *AutoIndentingStream) void` |
| `enableSpaceMode` | `pub fn enableSpaceMode(ais: *AutoIndentingStream, space: Space) void` |
| `disableSpaceMode` | `pub fn disableSpaceMode(ais: *AutoIndentingStream) void` |
| `lastSpaceModeIndent` | `pub fn lastSpaceModeIndent(ais: *AutoIndentingStream) usize` |
| `pushIndent` | `pub fn pushIndent(ais: *AutoIndentingStream, gpa: Allocator, indent_type: IndentType) !void` |
| `forcePushIndent` | `pub fn forcePushIndent(ais: *AutoIndentingStream, gpa: Allocator, indent_type: IndentType) !void` |
| `popIndent` | `pub fn popIndent(ais: *AutoIndentingStream) void` |
| `forceLastIndent` | `pub fn forceLastIndent(ais: *AutoIndentingStream) void` |
| `indentStackEmpty` | `pub fn indentStackEmpty(ais: *AutoIndentingStream) bool` |

## zig / AstGen

| Function | Signature |
|----------|-----------|
| `generate` | `pub fn generate(gpa: Allocator, tree: Ast) Allocator.Error!Zir` |

## zig / AstRlAnnotate

| Function | Signature |
|----------|-----------|
| `annotate` | `pub fn annotate(gpa: Allocator, arena: Allocator, tree: Ast) Allocator.Error!RlNeededSet` |

## zig / c_translation / builtins

| Function | Signature |
|----------|-----------|
| `abs` | `pub inline fn abs(val: c_int) c_int` |
| `add_overflow` | `pub fn add_overflow(a: anytype, b: anytype, result: *@TypeOf(a, b)) bool` |
| `assume` | `pub inline fn assume(cond: bool) void` |
| `bswap16` | `pub inline fn bswap16(val: u16) u16` |
| `bswap32` | `pub inline fn bswap32(val: u32) u32` |
| `bswap64` | `pub inline fn bswap64(val: u64) u64` |
| `ceilf` | `pub inline fn ceilf(val: f32) f32` |
| `ceil` | `pub inline fn ceil(val: f64) f64` |
| `clz` | `pub inline fn clz(val: c_uint) c_int` |
| `constant_p` | `pub inline fn constant_p(expr: anytype) c_int` |
| `cosf` | `pub inline fn cosf(val: f32) f32` |
| `cos` | `pub inline fn cos(val: f64) f64` |
| `ctz` | `pub inline fn ctz(val: c_uint) c_int` |
| `exp2f` | `pub inline fn exp2f(val: f32) f32` |
| `exp2` | `pub inline fn exp2(val: f64) f64` |
| `expf` | `pub inline fn expf(val: f32) f32` |
| `exp` | `pub inline fn exp(val: f64) f64` |
| `expect` | `pub inline fn expect(expr: c_long, c: c_long) c_long` |
| `fabsf` | `pub inline fn fabsf(val: f32) f32` |
| `fabs` | `pub inline fn fabs(val: f64) f64` |
| `floorf` | `pub inline fn floorf(val: f32) f32` |
| `floor` | `pub inline fn floor(val: f64) f64` |
| `elementwise_clzg` | `pub inline fn elementwise_clzg(x: anytype, y: anytype) @TypeOf(x, y)` |
| `elementwise_ctzg` | `pub inline fn elementwise_ctzg(x: anytype, y: anytype) @TypeOf(x, y)` |
| `elementwise_fshl` | `pub inline fn elementwise_fshl(a: anytype, b: anytype, c: anytype) @TypeOf(a, b, c)` |
| `elementwise_fshr` | `pub inline fn elementwise_fshr(a: anytype, b: anytype, c: anytype) @TypeOf(a, b, c)` |
| `has_builtin` | `pub inline fn has_builtin(func: anytype) c_int` |
| `huge_valf` | `pub inline fn huge_valf() f32` |
| `inff` | `pub inline fn inff() f32` |
| `isinf_sign` | `pub inline fn isinf_sign(x: anytype) c_int` |
| `isinf` | `pub inline fn isinf(x: anytype) c_int` |
| `isnan` | `pub inline fn isnan(x: anytype) c_int` |
| `labs` | `pub inline fn labs(val: c_long) c_long` |
| `llabs` | `pub inline fn llabs(val: c_longlong) c_longlong` |
| `log10f` | `pub inline fn log10f(val: f32) f32` |
| `log10` | `pub inline fn log10(val: f64) f64` |
| `log2f` | `pub inline fn log2f(val: f32) f32` |
| `log2` | `pub inline fn log2(val: f64) f64` |
| `logf` | `pub inline fn logf(val: f32) f32` |
| `log` | `pub inline fn log(val: f64) f64` |
| `memcpy_chk` | `pub inline fn memcpy_chk( noalias dst: ?*anyopaque, noalias src: ?*const anyopaque, len: usize, remaining: usize, ) ?*anyopaque` |
| `memcpy` | `pub inline fn memcpy( noalias dst: ?*anyopaque, noalias src: ?*const anyopaque, len: usize, ) ?*anyopaque` |
| `memset_chk` | `pub inline fn memset_chk( dst: ?*anyopaque, val: c_int, len: usize, remaining: usize, ) ?*anyopaque` |
| `memset` | `pub inline fn memset(dst: ?*anyopaque, val: c_int, len: usize) ?*anyopaque` |
| `mul_overflow` | `pub fn mul_overflow(a: anytype, b: anytype, result: *@TypeOf(a, b)) bool` |
| `nanf` | `pub inline fn nanf(tagp: []const u8) f32` |
| `object_size` | `pub inline fn object_size(ptr: ?*const anyopaque, ty: c_int) usize` |
| `popcount` | `pub inline fn popcount(val: c_uint) c_int` |
| `roundf` | `pub inline fn roundf(val: f32) f32` |
| `round` | `pub inline fn round(val: f64) f64` |
| `signbitf` | `pub inline fn signbitf(val: f32) c_int` |
| `signbit` | `pub inline fn signbit(val: f64) c_int` |
| `sinf` | `pub inline fn sinf(val: f32) f32` |
| `sin` | `pub inline fn sin(val: f64) f64` |
| `sqrtf` | `pub inline fn sqrtf(val: f32) f32` |
| `sqrt` | `pub inline fn sqrt(val: f64) f64` |
| `strcmp` | `pub inline fn strcmp(s1: [*c]const u8, s2: [*c]const u8) c_int` |
| `strlen` | `pub inline fn strlen(s: [*c]const u8) usize` |
| `sub_overflow` | `pub fn sub_overflow(a: anytype, b: anytype, result: *@TypeOf(a, b)) bool` |
| `truncf` | `pub inline fn truncf(val: f32) f32` |
| `trunc` | `pub inline fn trunc(val: f64) f64` |

## zig / c_translation / helpers

| Function | Signature |
|----------|-----------|
| `ArithmeticConversion` | `pub fn ArithmeticConversion(comptime A: type, comptime B: type) type` |
| `FlexibleArrayType` | `pub fn FlexibleArrayType(comptime SelfType: type, comptime ElementType: type) type` |
| `promoteIntLiteral` | `pub inline fn promoteIntLiteral( comptime SuffixType: type, comptime number: comptime_int, comptime base: CIntLiteralBase, ) PromoteIntLiteralReturnType(SuffixType, number, base)` |
| `shuffleVectorIndex` | `pub fn shuffleVectorIndex(comptime this_index: c_int, comptime source_vector_len: usize) i32` |
| `signedRemainder` | `pub fn signedRemainder(numerator: anytype, denominator: anytype) @TypeOf(numerator, denominator)` |
| `cast` | `pub fn cast(comptime DestType: type, target: anytype) DestType` |
| `sizeof` | `pub fn sizeof(target: anytype) usize` |
| `div` | `pub fn div(a: anytype, b: anytype) ArithmeticConversion(@TypeOf(a), @TypeOf(b))` |
| `rem` | `pub fn rem(a: anytype, b: anytype) ArithmeticConversion(@TypeOf(a), @TypeOf(b))` |
| `CAST_OR_CALL` | `pub fn CAST_OR_CALL(a: anytype, b: anytype) switch (@typeInfo(@TypeOf(a)))` |
| `DISCARD` | `pub inline fn DISCARD(x: anytype) void` |
| `F_SUFFIX` | `pub fn F_SUFFIX(comptime f: comptime_float) f32` |
| `L_SUFFIX` | `pub inline fn L_SUFFIX(comptime number: anytype) L_SUFFIX_ReturnType(number)` |
| `LL_SUFFIX` | `pub inline fn LL_SUFFIX(comptime n: comptime_int) @TypeOf(promoteIntLiteral(c_longlong, n, .decimal))` |
| `U_SUFFIX` | `pub inline fn U_SUFFIX(comptime n: comptime_int) @TypeOf(promoteIntLiteral(c_uint, n, .decimal))` |
| `UL_SUFFIX` | `pub inline fn UL_SUFFIX(comptime n: comptime_int) @TypeOf(promoteIntLiteral(c_ulong, n, .decimal))` |
| `ULL_SUFFIX` | `pub inline fn ULL_SUFFIX(comptime n: comptime_int) @TypeOf(promoteIntLiteral(c_ulonglong, n, .decimal))` |
| `WL_CONTAINER_OF` | `pub fn WL_CONTAINER_OF(ptr: anytype, sample: anytype, comptime member: []const u8) @TypeOf(sample)` |

## zig / Cabir

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(gpa: Allocator) Allocator.Error!Cabir` |
| `deinit` | `pub fn deinit(cabir: *Cabir, gpa: Allocator) void` |
| `serialize` | `pub fn serialize(cabir: *const Cabir, writer: *Io.Writer) Io.Writer.Error!void` |
| `serializeFile` | `pub fn serializeFile(cabir: *const Cabir, io: Io, file: Io.File) Io.File.Writer.Error!void` |
| `deserialize` | `pub fn deserialize(gpa: Allocator, reader: *Io.Reader) DeserializeError!Cabir` |
| `deserializeFile` | `pub fn deserializeFile(io: Io, gpa: Allocator, file: Io.File) DeserializeFileError!Cabir` |
| `addSymbol` | `pub fn addSymbol( cabir: *Cabir, gpa: Allocator, symbol: Symbol, ) Allocator.Error!bool` |
| `fromExtra` | `pub fn fromExtra(cabir: *const Cabir, extra_index: u32) TypeFunc` |
| `eql` | `pub fn eql(adapt: Adapter, a_key: Key, _: void, b_index: usize) bool` |
| `toByteUnits` | `pub fn toByteUnits(a: Alignment) u64` |
| `fromByteUnits` | `pub fn fromByteUnits(n: u64) Alignment` |
| `slice` | `pub fn slice(s: Slice, cabir: *const Cabir) []const Index` |
| `indexToKey` | `pub fn indexToKey(cabir: *const Cabir, index: Index) Key` |
| `intern` | `pub fn intern(cabir: *Cabir, gpa: Allocator, key: Key) Allocator.Error!Index` |
| `internTypeStruct` | `pub fn internTypeStruct(cabir: *Cabir, gpa: Allocator, ini: InitTypeStruct) Allocator.Error!Index` |
| `internTypeFunc` | `pub fn internTypeFunc(cabir: *Cabir, gpa: Allocator, ini: InitTypeFunc) Allocator.Error!Index` |
| `eql` | `pub fn eql(_: @This(), a: String, b: String) bool` |
| `hash` | `pub fn hash(ctx: @This(), key: String) u64` |
| `eql` | `pub fn eql(ctx: @This(), a: []const u8, b: String) bool` |
| `hash` | `pub fn hash(_: @This(), key: []const u8) u64` |
| `slice` | `pub fn slice(index: String, cabir: *const Cabir) [:0]const u8` |
| `unwrap` | `pub fn unwrap(i: OptString) ?String` |
| `slice` | `pub fn slice(index: OptString, cabir: *const Cabir) ?[:0]const u8` |
| `internString` | `pub fn internString(cabir: *Cabir, gpa: Allocator, s: []const u8) Allocator.Error!String` |
| `getString` | `pub fn getString(cabir: *const Cabir, s: []const u8) ?String` |

## zig / Client

| Function | Signature |
|----------|-----------|
| `receiveMessage` | `pub fn receiveMessage(c: *const Client) Reader.Error!InMessage.Header` |
| `receiveMessageWithMultiReader` | `pub fn receiveMessageWithMultiReader( c: *Client, multi_reader: *Io.File.MultiReader, timeout: Io.Timeout, ) (Io.File.MultiReader.Error || Io.Timeout.Error)!InMessage.Header` |
| `serveMessageHeader` | `pub fn serveMessageHeader(c: *const Client, header: OutMessage.Header) Writer.Error!void` |
| `serveBodylessMessage` | `pub fn serveBodylessMessage(c: *const Client, tag: OutMessage.Tag) Writer.Error!void` |
| `serveRunTest` | `pub fn serveRunTest(c: *const Client, index: u32) !void` |
| `serveRunFuzzTestMessage` | `pub fn serveRunFuzzTestMessage( c: *const Client, test_names: []const []const u8, kind: std.Build.abi.fuzz.LimitKind, amount_or_instance: u64, ) !void` |
| `serveBuildSteps` | `pub fn serveBuildSteps( c: *const Client, steps: []const Configuration.Step.Index, flags: OutMessage.BuildSteps.Flags, ) !void` |

## zig / ErrorBundle

| Function | Signature |
|----------|-----------|
| `deinit` | `pub fn deinit(eb: *ErrorBundle, gpa: Allocator) void` |
| `errorMessageCount` | `pub fn errorMessageCount(eb: ErrorBundle) u32` |
| `getErrorMessageList` | `pub fn getErrorMessageList(eb: ErrorBundle) ErrorMessageList` |
| `getMessages` | `pub fn getMessages(eb: ErrorBundle) []const MessageIndex` |
| `getErrorMessage` | `pub fn getErrorMessage(eb: ErrorBundle, index: MessageIndex) ErrorMessage` |
| `getSourceLocation` | `pub fn getSourceLocation(eb: ErrorBundle, index: SourceLocationIndex) SourceLocation` |
| `getNotes` | `pub fn getNotes(eb: ErrorBundle, index: MessageIndex) []const MessageIndex` |
| `getCompileLogOutput` | `pub fn getCompileLogOutput(eb: ErrorBundle) [:0]const u8` |
| `nullTerminatedString` | `pub fn nullTerminatedString(eb: ErrorBundle, index: String) [:0]const u8` |
| `renderToStderr` | `pub fn renderToStderr(eb: ErrorBundle, io: Io, options: RenderOptions, color: std.zig.Color) RenderToStderrError!void` |
| `renderToWriter` | `pub fn renderToWriter(eb: ErrorBundle, options: RenderOptions, w: *Writer) Writer.Error!void` |
| `renderToTerminal` | `pub fn renderToTerminal(eb: ErrorBundle, options: RenderOptions, t: *Io.Terminal) Writer.Error!void` |
| `readAlloc` | `pub fn readAlloc( r: *Io.Reader, gpa: Allocator, extra_len: u32, string_bytes_len: u32, ) Io.Reader.ReadAllocError!ErrorBundle` |
| `init` | `pub fn init(gpa: Allocator) !Wip` |
| `deinit` | `pub fn deinit(wip: *Wip) void` |
| `toOwnedBundle` | `pub fn toOwnedBundle(wip: *Wip, compile_log_text: []const u8) !ErrorBundle` |
| `tmpBundle` | `pub fn tmpBundle(wip: Wip) ErrorBundle` |
| `addString` | `pub fn addString(wip: *Wip, s: []const u8) Allocator.Error!String` |
| `printString` | `pub fn printString(wip: *Wip, comptime fmt: []const u8, args: anytype) Allocator.Error!String` |
| `addRootErrorMessage` | `pub fn addRootErrorMessage(wip: *Wip, em: ErrorMessage) Allocator.Error!void` |
| `addRootErrorMessageWithNotes` | `pub fn addRootErrorMessageWithNotes( wip: *Wip, msg: ErrorMessage, notes: []const ErrorMessage, ) !void` |
| `addErrorMessage` | `pub fn addErrorMessage(wip: *Wip, em: ErrorMessage) Allocator.Error!MessageIndex` |
| `addErrorMessageAssumeCapacity` | `pub fn addErrorMessageAssumeCapacity(wip: *Wip, em: ErrorMessage) MessageIndex` |
| `addSourceLocation` | `pub fn addSourceLocation(wip: *Wip, sl: SourceLocation) Allocator.Error!SourceLocationIndex` |
| `addReferenceTrace` | `pub fn addReferenceTrace(wip: *Wip, rt: ReferenceTrace) Allocator.Error!void` |
| `addBundleAsNotes` | `pub fn addBundleAsNotes(wip: *Wip, other: ErrorBundle) Allocator.Error!void` |
| `addBundleAsRoots` | `pub fn addBundleAsRoots(wip: *Wip, other: ErrorBundle) !void` |
| `reserveNotes` | `pub fn reserveNotes(wip: *Wip, notes_len: u32) !u32` |
| `addZirErrorMessages` | `pub fn addZirErrorMessages( eb: *ErrorBundle.Wip, zir: std.zig.Zir, tree: std.zig.Ast, source: [:0]const u8, src_path: []const u8, ) !void` |
| `addZoirErrorMessages` | `pub fn addZoirErrorMessages( eb: *ErrorBundle.Wip, zoir: std.zig.Zoir, tree: std.zig.Ast, source: [:0]const u8, src_path: []const u8, ) !void` |

## zig / LibCDirs

| Function | Signature |
|----------|-----------|
| `detect` | `pub fn detect( arena: Allocator, io: Io, zig_lib_dir: Path, target: *const std.Target, is_native_abi: bool, link_libc: bool, libc_installation: ?*const LibCInstallation, environ_map: *const std.process.Environ.Map, ) LibCInstallation.FindError!LibCDirs` |
| `detectFromBuilding` | `pub fn detectFromBuilding(arena: Allocator, zig_lib_dir: Path, target: *const std.Target) !LibCDirs` |

## zig / LibCInstallation

| Function | Signature |
|----------|-----------|
| `parse` | `pub fn parse(allocator: Allocator, io: Io, libc_file: []const u8, target: *const std.Target) !LibCInstallation` |
| `render` | `pub fn render(self: LibCInstallation, out: *std.Io.Writer) !void` |
| `findNative` | `pub fn findNative(gpa: Allocator, io: Io, args: FindNativeOptions) FindError!LibCInstallation` |
| `deinit` | `pub fn deinit(self: *LibCInstallation, allocator: Allocator) void` |
| `get` | `pub fn get(args: GetArgs) CrtBasenames` |
| `resolveCrtPaths` | `pub fn resolveCrtPaths( lci: LibCInstallation, arena: Allocator, crt_basenames: CrtBasenames, target: *const std.Target, ) error` |
| `addToHash` | `pub fn addToHash(opt_lci: ?*const LibCInstallation, hh: *Cache.HashHelper, abi: std.Target.Abi) void` |

## zig / llvm / bitcode_writer

| Function | Signature |
|----------|-----------|
| `BitcodeWriter` | `pub fn BitcodeWriter(comptime types: []const type) type` |
| `getTypeWidth` | `pub fn getTypeWidth(self: BcWriter, comptime Type: type) u16` |
| `init` | `pub fn init(allocator: std.mem.Allocator, widths: [types.len]u16) BcWriter` |
| `deinit` | `pub fn deinit(self: *BcWriter) void` |
| `toOwnedSlice` | `pub fn toOwnedSlice(self: *BcWriter) Error![]const u32` |
| `length` | `pub fn length(self: BcWriter) usize` |
| `writeBits` | `pub fn writeBits(self: *BcWriter, value: anytype, bits: u16) Error!void` |
| `writeVbr` | `pub fn writeVbr(self: *BcWriter, value: anytype, comptime vbr_bits: usize) Error!void` |
| `bitsVbr` | `pub fn bitsVbr(value: anytype, comptime vbr_bits: usize) u16` |
| `write6BitChar` | `pub fn write6BitChar(self: *BcWriter, c: u8) Error!void` |
| `writeBlob` | `pub fn writeBlob(self: *BcWriter, blob: []const u8) Error!void` |
| `alignTo32` | `pub fn alignTo32(self: *BcWriter) Error!void` |
| `enterTopBlock` | `pub fn enterTopBlock(self: *BcWriter, comptime SubBlock: type) Error!BlockWriter(SubBlock)` |
| `init` | `pub fn init(bitcode: *BcWriter, comptime parent_abbrev_len: u6, comptime define_abbrevs: bool) Error!Self` |
| `enterSubBlock` | `pub fn enterSubBlock(self: Self, comptime SubBlock: type, comptime define_abbrevs: bool) Error!BlockWriter(SubBlock)` |
| `end` | `pub fn end(self: *Self) Error!void` |
| `writeUnabbrev` | `pub fn writeUnabbrev(self: *Self, code: u32, values: []const u64) Error!void` |
| `writeAbbrev` | `pub fn writeAbbrev(self: *Self, params: anytype) Error!void` |
| `get` | `pub fn get(_: @This(), param: anytype) @TypeOf(param)` |
| `abbrevId` | `pub fn abbrevId(comptime Abbrev: type) u32` |
| `writeAbbrevAdapted` | `pub fn writeAbbrevAdapted( self: *Self, params: anytype, adapter: anytype, ) Error!void` |
| `defineAbbrev` | `pub fn defineAbbrev(self: *Self, comptime ops: []const AbbrevOp) Error!void` |

## zig / llvm / BitcodeReader

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(allocator: std.mem.Allocator, options: InitOptions) BitcodeReader` |
| `deinit` | `pub fn deinit(bc: *BitcodeReader) void` |
| `checkMagic` | `pub fn checkMagic(bc: *BitcodeReader, magic: *const [4]u8) !void` |
| `next` | `pub fn next(bc: *BitcodeReader) !?Item` |
| `skipBlock` | `pub fn skipBlock(bc: *BitcodeReader, block: Block) !void` |

## zig / llvm / Builder

| Function | Signature |
|----------|-----------|
| `tripleForTarget` | `pub fn tripleForTarget(allocator: Allocator, target: *const std.Target) ![]const u8` |
| `hash` | `pub fn hash(_: Context, spec: PrimitiveSpec) u32` |
| `eql` | `pub fn eql(_: Context, lhs_spec: PrimitiveSpec, rhs_spec: PrimitiveSpec, _: usize) bool` |
| `stringForTarget` | `pub fn stringForTarget(target: *const std.Target) []const u8` |
| `parseString` | `pub fn parseString(string_repr: String, builder: *Builder) Allocator.Error!DataLayout` |
| `lessThan` | `pub fn lessThan(ctx: @This(), lhs_index: usize, rhs_index: usize) bool` |
| `lessThan` | `pub fn lessThan(ctx: @This(), lhs_index: usize, rhs_index: usize) bool` |
| `deinit` | `pub fn deinit(data_layout: *DataLayout, gpa: Allocator) void` |
| `getIntegerSpec` | `pub fn getIntegerSpec(data_layout: *const DataLayout, bit_width: Type.Size) PrimitiveSpec` |
| `getFloatSpec` | `pub fn getFloatSpec(data_layout: *const DataLayout, bit_width: Type.Size) PrimitiveSpec` |
| `getVectorSpec` | `pub fn getVectorSpec(data_layout: *const DataLayout, bit_width: Type.Size) PrimitiveSpec` |
| `getPointerSpec` | `pub fn getPointerSpec(data_layout: *const DataLayout, addr_space: AddrSpace) PointerSpec` |
| `isAnon` | `pub fn isAnon(self: String) bool` |
| `slice` | `pub fn slice(self: String, builder: *const Builder) ?[]const u8` |
| `fmt` | `pub fn fmt(self: String, builder: *const Builder) std.fmt.Alt(FormatData, format)` |
| `fmtQ` | `pub fn fmtQ(self: String, builder: *const Builder) std.fmt.Alt(FormatData, format)` |
| `fmtRaw` | `pub fn fmtRaw(self: String, builder: *const Builder) std.fmt.Alt(FormatData, format)` |
| `hash` | `pub fn hash(_: Adapter, key: []const u8) u32` |
| `eql` | `pub fn eql(ctx: Adapter, lhs_key: []const u8, _: void, rhs_index: usize) bool` |
| `tag` | `pub fn tag(self: Type, builder: *const Builder) Tag` |
| `unnamedTag` | `pub fn unnamedTag(self: Type, builder: *const Builder) Tag` |
| `scalarTag` | `pub fn scalarTag(self: Type, builder: *const Builder) Tag` |
| `isFloatingPoint` | `pub fn isFloatingPoint(self: Type) bool` |
| `isInteger` | `pub fn isInteger(self: Type, builder: *const Builder) bool` |
| `isPointer` | `pub fn isPointer(self: Type, builder: *const Builder) bool` |
| `pointerAddrSpace` | `pub fn pointerAddrSpace(self: Type, builder: *const Builder) AddrSpace` |
| `isFunction` | `pub fn isFunction(self: Type, builder: *const Builder) bool` |
| `functionKind` | `pub fn functionKind(self: Type, builder: *const Builder) Type.Function.Kind` |
| `functionParameters` | `pub fn functionParameters(self: Type, builder: *const Builder) []const Type` |
| `functionReturn` | `pub fn functionReturn(self: Type, builder: *const Builder) Type` |
| `isVector` | `pub fn isVector(self: Type, builder: *const Builder) bool` |
| `vectorKind` | `pub fn vectorKind(self: Type, builder: *const Builder) Type.Vector.Kind` |
| `isStruct` | `pub fn isStruct(self: Type, builder: *const Builder) bool` |
| `structKind` | `pub fn structKind(self: Type, builder: *const Builder) Type.Structure.Kind` |
| `isAggregate` | `pub fn isAggregate(self: Type, builder: *const Builder) bool` |
| `scalarBits` | `pub fn scalarBits(self: Type, builder: *const Builder) u24` |
| `childType` | `pub fn childType(self: Type, builder: *const Builder) Type` |
| `scalarType` | `pub fn scalarType(self: Type, builder: *const Builder) Type` |
| `changeScalar` | `pub fn changeScalar(self: Type, scalar: Type, builder: *Builder) Allocator.Error!Type` |
| `changeScalarAssumeCapacity` | `pub fn changeScalarAssumeCapacity(self: Type, scalar: Type, builder: *Builder) Type` |
| `vectorLen` | `pub fn vectorLen(self: Type, builder: *const Builder) u32` |
| `changeLength` | `pub fn changeLength(self: Type, len: u32, builder: *Builder) Allocator.Error!Type` |
| `changeLengthAssumeCapacity` | `pub fn changeLengthAssumeCapacity(self: Type, len: u32, builder: *Builder) Type` |
| `aggregateLen` | `pub fn aggregateLen(self: Type, builder: *const Builder) usize` |
| `structFields` | `pub fn structFields(self: Type, builder: *const Builder) []const Type` |
| `childTypeAt` | `pub fn childTypeAt(self: Type, indices: []const u32, builder: *const Builder) Type` |
| `targetLayoutType` | `pub fn targetLayoutType(self: Type, builder: *const Builder) Type` |
| `isSized` | `pub fn isSized(self: Type, builder: *const Builder) Allocator.Error!bool` |
| `fmt` | `pub fn fmt(self: Type, builder: *const Builder, mode: FormatData.Mode) std.fmt.Alt(FormatData, format)` |
| `bits` | `pub fn bits(ty: Type, builder: *const Builder) Size` |
| `storeSize` | `pub fn storeSize(ty: Type, builder: *const Builder) Size` |
| `allocSize` | `pub fn allocSize(ty: Type, builder: *const Builder) Size` |
| `alignment` | `pub fn alignment(ty: Type, kind: enum { abi, pref }, builder: *const Builder) Alignment` |
| `getKind` | `pub fn getKind(self: Index, builder: *const Builder) Kind` |
| `toAttribute` | `pub fn toAttribute(self: Index, builder: *const Builder) Attribute` |
| `fmt` | `pub fn fmt(self: Index, builder: *const Builder, flags: FormatData.Flags) std.fmt.Alt(FormatData, format)` |
| `fromString` | `pub fn fromString(str: String) Kind` |
| `getKind` | `pub fn getKind(self: Attribute) Kind` |
| `slice` | `pub fn slice(self: Attributes, builder: *const Builder) []const Attribute.Index` |
| `fmt` | `pub fn fmt(self: Attributes, builder: *const Builder, flags: FormatData.Flags) std.fmt.Alt(FormatData, format)` |
| `deinit` | `pub fn deinit(self: *Wip, builder: *const Builder) void` |
| `addFnAttr` | `pub fn addFnAttr(self: *Wip, attribute: Attribute, builder: *Builder) Allocator.Error!void` |
| `addFnAttrIndex` | `pub fn addFnAttrIndex( self: *Wip, attribute_index: Attribute.Index, builder: *const Builder, ) Allocator.Error!void` |
| `removeFnAttr` | `pub fn removeFnAttr(self: *Wip, attribute_kind: Attribute.Kind) Allocator.Error!bool` |
| `addRetAttr` | `pub fn addRetAttr(self: *Wip, attribute: Attribute, builder: *Builder) Allocator.Error!void` |
| `addRetAttrIndex` | `pub fn addRetAttrIndex( self: *Wip, attribute_index: Attribute.Index, builder: *const Builder, ) Allocator.Error!void` |
| `removeRetAttr` | `pub fn removeRetAttr(self: *Wip, attribute_kind: Attribute.Kind) Allocator.Error!bool` |
| `addParamAttr` | `pub fn addParamAttr( self: *Wip, param_index: usize, attribute: Attribute, builder: *Builder, ) Allocator.Error!void` |
| `addParamAttrIndex` | `pub fn addParamAttrIndex( self: *Wip, param_index: usize, attribute_index: Attribute.Index, builder: *const Builder, ) Allocator.Error!void` |
| `removeParamAttr` | `pub fn removeParamAttr( self: *Wip, param_index: usize, attribute_kind: Attribute.Kind, ) Allocator.Error!bool` |
| `finish` | `pub fn finish(self: *const Wip, builder: *Builder) Allocator.Error!FunctionAttributes` |
| `func` | `pub fn func(self: FunctionAttributes, builder: *const Builder) Attributes` |
| `ret` | `pub fn ret(self: FunctionAttributes, builder: *const Builder) Attributes` |
| `param` | `pub fn param(self: FunctionAttributes, param_index: usize, builder: *const Builder) Attributes` |
| `toWip` | `pub fn toWip(self: FunctionAttributes, builder: *const Builder) Allocator.Error!Wip` |
| `format` | `pub fn format(self: Linkage, w: *Writer) Writer.Error!void` |
| `fmtOptional` | `pub fn fmtOptional(self: ?Linkage) std.fmt.Alt(?Linkage, formatOptional)` |
| `format` | `pub fn format(self: Preemption, w: *Writer) Writer.Error!void` |
| `fromSymbolVisibility` | `pub fn fromSymbolVisibility(sv: std.lang.SymbolVisibility) Visibility` |
| `format` | `pub fn format(self: Visibility, writer: *Writer) Writer.Error!void` |
| `format` | `pub fn format(self: DllStorageClass, w: *Writer) Writer.Error!void` |
| `format` | `pub fn format(tl: ThreadLocal, w: *Writer) Writer.Error!void` |
| `format` | `pub fn format(p: Prefixed, w: *Writer) Writer.Error!void` |
| `fmt` | `pub fn fmt(tl: ThreadLocal, prefix: []const u8) Prefixed` |
| `format` | `pub fn format(self: UnnamedAddr, w: *Writer) Writer.Error!void` |
| `format` | `pub fn format(addr_space: AddrSpace, w: *Writer) Writer.Error!void` |
| `format` | `pub fn format(p: Prefixed, w: *Writer) Writer.Error!void` |
| `fmt` | `pub fn fmt(addr_space: AddrSpace, prefix: []const u8) Prefixed` |
| `format` | `pub fn format(self: ExternallyInitialized, w: *Writer) Writer.Error!void` |
| `wrap` | `pub fn wrap(a: Alignment) Lazy` |
| `resolve` | `pub fn resolve(l: Lazy, b: *const Builder) Alignment` |
| `fromByteUnits` | `pub fn fromByteUnits(bytes: u64) Alignment` |
| `toByteUnits` | `pub fn toByteUnits(self: Alignment) ?u64` |
| `forward` | `pub fn forward(a: Alignment, addr: u64) u64` |
| `check` | `pub fn check(a: Alignment, addr: u64) bool` |
| `max` | `pub fn max(lhs: Alignment, rhs: Alignment) Alignment` |
| `order` | `pub fn order(lhs: Alignment, rhs: Alignment) std.math.Order` |
| `toLlvm` | `pub fn toLlvm(self: Alignment) u6` |
| `format` | `pub fn format(p: Prefixed, w: *Writer) Writer.Error!void` |
| `fmt` | `pub fn fmt(alignment: Alignment, prefix: []const u8) Prefixed` |
| `format` | `pub fn format(self: CallConv, w: *Writer) Writer.Error!void` |
| `isAnon` | `pub fn isAnon(self: StrtabString) bool` |
| `slice` | `pub fn slice(self: StrtabString, builder: *const Builder) ?[]const u8` |
| `fmt` | `pub fn fmt( self: StrtabString, builder: *const Builder, quote_behavior: ?QuoteBehavior, ) std.fmt.Alt(FormatData, format)` |
| `hash` | `pub fn hash(_: Adapter, key: []const u8) u32` |
| `eql` | `pub fn eql(ctx: Adapter, lhs_key: []const u8, _: void, rhs_index: usize) bool` |
| `strtabString` | `pub fn strtabString(self: *Builder, bytes: []const u8) Allocator.Error!StrtabString` |
| `strtabStringIfExists` | `pub fn strtabStringIfExists(self: *const Builder, bytes: []const u8) ?StrtabString` |
| `strtabStringFmt` | `pub fn strtabStringFmt(self: *Builder, comptime fmt_str: []const u8, fmt_args: anytype) Allocator.Error!StrtabString` |
| `strtabStringFmtAssumeCapacity` | `pub fn strtabStringFmtAssumeCapacity(self: *Builder, comptime fmt_str: []const u8, fmt_args: anytype) StrtabString` |
| `trailingStrtabString` | `pub fn trailingStrtabString(self: *Builder) Allocator.Error!StrtabString` |
| `trailingStrtabStringAssumeCapacity` | `pub fn trailingStrtabStringAssumeCapacity(self: *Builder) StrtabString` |
| `unwrap` | `pub fn unwrap(orig_index: Index, builder: *const Builder) Index` |
| `eql` | `pub fn eql(self: Index, other: Index, builder: *const Builder) bool` |
| `ptr` | `pub fn ptr(self: Index, builder: *Builder) *Global` |
| `ptrConst` | `pub fn ptrConst(self: Index, builder: *const Builder) *const Global` |
| `name` | `pub fn name(self: Index, builder: *const Builder) StrtabString` |
| `strtab` | `pub fn strtab(self: Index, builder: *const Builder) struct` |
| `typeOf` | `pub fn typeOf(self: Index, builder: *const Builder) Type` |
| `toConst` | `pub fn toConst(global: Index) Constant` |
| `toValue` | `pub fn toValue(global: Index) Value` |
| `setLinkage` | `pub fn setLinkage(self: Index, linkage: Linkage, builder: *Builder) void` |
| `setVisibility` | `pub fn setVisibility(self: Index, visibility: Visibility, builder: *Builder) void` |
| `setDllStorageClass` | `pub fn setDllStorageClass(self: Index, class: DllStorageClass, builder: *Builder) void` |
| `setUnnamedAddr` | `pub fn setUnnamedAddr(self: Index, unnamed_addr: UnnamedAddr, builder: *Builder) void` |
| `setDebugMetadata` | `pub fn setDebugMetadata(self: Index, dbg: Metadata, builder: *Builder) void` |
| `getDebugMetadata` | `pub fn getDebugMetadata(self: Index, builder: *const Builder) Metadata.Optional` |
| `fmt` | `pub fn fmt(self: Index, builder: *const Builder) std.fmt.Alt(FormatData, format)` |
| `rename` | `pub fn rename(self: Index, new_name: StrtabString, builder: *Builder) Allocator.Error!void` |
| `takeName` | `pub fn takeName(self: Index, other: Index, builder: *Builder) Allocator.Error!void` |
| `replace` | `pub fn replace(self: Index, other: Index, builder: *Builder) Allocator.Error!void` |
| `delete` | `pub fn delete(self: Index, builder: *Builder) void` |
| `toNewFunction` | `pub fn toNewFunction(global: Index, builder: *Builder) Allocator.Error!Function.Index` |
| `toNewVariable` | `pub fn toNewVariable(global: Index, builder: *Builder) Allocator.Error!Variable.Index` |
| `toNewAlias` | `pub fn toNewAlias(global: Index, builder: *Builder) Allocator.Error!Alias.Index` |
| `ptr` | `pub fn ptr(self: Index, builder: *Builder) *Alias` |
| `ptrConst` | `pub fn ptrConst(self: Index, builder: *const Builder) *const Alias` |
| `name` | `pub fn name(self: Index, builder: *const Builder) StrtabString` |
| `rename` | `pub fn rename(self: Index, new_name: StrtabString, builder: *Builder) Allocator.Error!void` |
| `typeOf` | `pub fn typeOf(self: Index, builder: *const Builder) Type` |
| `toConst` | `pub fn toConst(self: Index, builder: *const Builder) Constant` |
| `toValue` | `pub fn toValue(self: Index, builder: *const Builder) Value` |
| `getAliasee` | `pub fn getAliasee(self: Index, builder: *const Builder) Global.Index` |
| `setAliasee` | `pub fn setAliasee(self: Index, aliasee: Constant, builder: *Builder) void` |
| `ptr` | `pub fn ptr(self: Index, builder: *Builder) *Variable` |
| `ptrConst` | `pub fn ptrConst(self: Index, builder: *const Builder) *const Variable` |
| `name` | `pub fn name(self: Index, builder: *const Builder) StrtabString` |
| `rename` | `pub fn rename(self: Index, new_name: StrtabString, builder: *Builder) Allocator.Error!void` |
| `typeOf` | `pub fn typeOf(self: Index, builder: *const Builder) Type` |
| `toConst` | `pub fn toConst(self: Index, builder: *const Builder) Constant` |
| `toValue` | `pub fn toValue(self: Index, builder: *const Builder) Value` |
| `setThreadLocal` | `pub fn setThreadLocal(self: Index, thread_local: ThreadLocal, builder: *Builder) void` |
| `setMutability` | `pub fn setMutability(self: Index, mutability: Mutability, builder: *Builder) void` |
| `setInitializer` | `pub fn setInitializer( self: Index, initializer: Constant, builder: *Builder, ) Allocator.Error!void` |
| `setSection` | `pub fn setSection(self: Index, section: String, builder: *Builder) void` |
| `setAlignment` | `pub fn setAlignment(self: Index, alignment: Alignment, builder: *Builder) void` |
| `getAlignment` | `pub fn getAlignment(self: Index, builder: *Builder) Alignment` |
| `setGlobalVariableExpression` | `pub fn setGlobalVariableExpression(self: Index, expression: Metadata, builder: *Builder) void` |
| `getGlobalVariableExpression` | `pub fn getGlobalVariableExpression(self: Index, builder: *Builder) Metadata.Optional` |
| `ptr` | `pub fn ptr(self: Index, builder: *Builder) *Function` |
| `ptrConst` | `pub fn ptrConst(self: Index, builder: *const Builder) *const Function` |
| `name` | `pub fn name(self: Index, builder: *const Builder) StrtabString` |
| `rename` | `pub fn rename(self: Index, new_name: StrtabString, builder: *Builder) Allocator.Error!void` |
| `typeOf` | `pub fn typeOf(self: Index, builder: *const Builder) Type` |
| `toConst` | `pub fn toConst(self: Index, builder: *const Builder) Constant` |
| `toValue` | `pub fn toValue(self: Index, builder: *const Builder) Value` |
| `setLinkage` | `pub fn setLinkage(self: Index, linkage: Linkage, builder: *Builder) void` |
| `setUnnamedAddr` | `pub fn setUnnamedAddr(self: Index, unnamed_addr: UnnamedAddr, builder: *Builder) void` |
| `setCallConv` | `pub fn setCallConv(self: Index, call_conv: CallConv, builder: *Builder) void` |
| `setAttributes` | `pub fn setAttributes( self: Index, new_function_attributes: FunctionAttributes, builder: *Builder, ) void` |
| `getAttributes` | `pub fn getAttributes(self: Index, builder: *Builder) FunctionAttributes` |
| `setSection` | `pub fn setSection(self: Index, section: String, builder: *Builder) void` |
| `setAlignment` | `pub fn setAlignment(self: Index, alignment: Alignment, builder: *Builder) void` |
| `setSubprogram` | `pub fn setSubprogram(self: Index, subprogram: Metadata, builder: *Builder) void` |
| `getSubprogram` | `pub fn getSubprogram(self: Index, builder: *const Builder) Metadata.Optional` |
| `toBinaryOpcode` | `pub fn toBinaryOpcode(self: Tag) BinaryOpcode` |
| `toCmpPredicate` | `pub fn toCmpPredicate(self: Tag) CmpPredicate` |
| `name` | `pub fn name(self: Instruction.Index, function: *const Function) String` |
| `valueIndex` | `pub fn valueIndex(self: Instruction.Index, function: *const Function) u32` |
| `toValue` | `pub fn toValue(self: Instruction.Index) Value` |
| `isTerminatorWip` | `pub fn isTerminatorWip(self: Instruction.Index, wip: *const WipFunction) bool` |
| `hasResultWip` | `pub fn hasResultWip(self: Instruction.Index, wip: *const WipFunction) bool` |
| `typeOfWip` | `pub fn typeOfWip(self: Instruction.Index, wip: *const WipFunction) Type` |
| `typeOf` | `pub fn typeOf( self: Instruction.Index, function_index: Function.Index, builder: *Builder, ) Type` |
| `fmt` | `pub fn fmt( self: Instruction.Index, function: Function.Index, builder: *Builder, flags: FormatFlags, ) std.fmt.Alt(FormatData, format)` |
| `fromMetadata` | `pub fn fromMetadata(metadata: Metadata) Weights` |
| `toMetadata` | `pub fn toMetadata(weights: Weights) Metadata` |
| `deinit` | `pub fn deinit(self: *Function, gpa: Allocator) void` |
| `arg` | `pub fn arg(self: *const Function, index: u32) Value` |
| `toMetadata` | `pub fn toMetadata(self: DebugLocation, builder: *Builder) Allocator.Error!Metadata.Optional` |
| `ptr` | `pub fn ptr(self: Index, wip: *WipFunction) *Block` |
| `ptrConst` | `pub fn ptrConst(self: Index, wip: *const WipFunction) *const Block` |
| `toInst` | `pub fn toInst(self: Index, function: *const Function) Instruction.Index` |
| `init` | `pub fn init(builder: *Builder, options: struct { function: Function.Index, strip: bool, }) Allocator.Error!WipFunction` |
| `arg` | `pub fn arg(self: *const WipFunction, index: u32) Value` |
| `block` | `pub fn block(self: *WipFunction, incoming: u32, name: []const u8) Allocator.Error!Block.Index` |
| `ret` | `pub fn ret(self: *WipFunction, val: Value) Allocator.Error!Instruction.Index` |
| `retVoid` | `pub fn retVoid(self: *WipFunction) Allocator.Error!Instruction.Index` |
| `br` | `pub fn br(self: *WipFunction, dest: Block.Index) Allocator.Error!Instruction.Index` |
| `brCond` | `pub fn brCond( self: *WipFunction, cond: Value, then: Block.Index, @"else": Block.Index, weights: enum { none, unpredictable, then_likely, else_likely }, ) Allocator.Error!Instruction.Index` |
| `addCase` | `pub fn addCase( self: *WipSwitch, val: Constant, dest: Block.Index, wip: *WipFunction, ) Allocator.Error!void` |
| `finish` | `pub fn finish(self: WipSwitch, wip: *WipFunction) void` |
| `indirectbr` | `pub fn indirectbr( self: *WipFunction, addr: Value, targets: []const Block.Index, ) Allocator.Error!Instruction.Index` |
| `un` | `pub fn un( self: *WipFunction, tag: Instruction.Tag, val: Value, name: []const u8, ) Allocator.Error!Value` |
| `not` | `pub fn not(self: *WipFunction, val: Value, name: []const u8) Allocator.Error!Value` |
| `neg` | `pub fn neg(self: *WipFunction, val: Value, name: []const u8) Allocator.Error!Value` |
| `bin` | `pub fn bin( self: *WipFunction, tag: Instruction.Tag, lhs: Value, rhs: Value, name: []const u8, ) Allocator.Error!Value` |
| `extractElement` | `pub fn extractElement( self: *WipFunction, val: Value, index: Value, name: []const u8, ) Allocator.Error!Value` |
| `insertElement` | `pub fn insertElement( self: *WipFunction, val: Value, elem: Value, index: Value, name: []const u8, ) Allocator.Error!Value` |
| `shuffleVector` | `pub fn shuffleVector( self: *WipFunction, lhs: Value, rhs: Value, mask: Value, name: []const u8, ) Allocator.Error!Value` |
| `splatVector` | `pub fn splatVector( self: *WipFunction, ty: Type, elem: Value, name: []const u8, ) Allocator.Error!Value` |
| `extractValue` | `pub fn extractValue( self: *WipFunction, val: Value, indices: []const u32, name: []const u8, ) Allocator.Error!Value` |
| `insertValue` | `pub fn insertValue( self: *WipFunction, val: Value, elem: Value, indices: []const u32, name: []const u8, ) Allocator.Error!Value` |
| `buildAggregate` | `pub fn buildAggregate( self: *WipFunction, ty: Type, elems: []const Value, name: []const u8, ) Allocator.Error!Value` |
| `alloca` | `pub fn alloca( self: *WipFunction, kind: Instruction.Alloca.Kind, ty: Type, len: Value, alignment: Alignment, addr_space: AddrSpace, name: []const u8, ) Allocator.Error!Value` |
| `load` | `pub fn load( self: *WipFunction, access_kind: MemoryAccessKind, ty: Type, ptr: Value, alignment: Alignment, name: []const u8, ) Allocator.Error!Value` |
| `loadAtomic` | `pub fn loadAtomic( self: *WipFunction, access_kind: MemoryAccessKind, ty: Type, ptr: Value, sync_scope: SyncScope, ordering: AtomicOrdering, alignment: Alignment, name: []const u8, ) Allocator.Error!Value` |
| `store` | `pub fn store( self: *WipFunction, kind: MemoryAccessKind, val: Value, ptr: Value, alignment: Alignment, ) Allocator.Error!Instruction.Index` |
| `storeAtomic` | `pub fn storeAtomic( self: *WipFunction, access_kind: MemoryAccessKind, val: Value, ptr: Value, sync_scope: SyncScope, ordering: AtomicOrdering, alignment: Alignment, ) Allocator.Error!Instruction.Index` |
| `fence` | `pub fn fence( self: *WipFunction, sync_scope: SyncScope, ordering: AtomicOrdering, ) Allocator.Error!Instruction.Index` |
| `cmpxchg` | `pub fn cmpxchg( self: *WipFunction, kind: Instruction.CmpXchg.Kind, access_kind: MemoryAccessKind, ptr: Value, cmp: Value, new: Value, sync_scope: SyncScope, success_ordering: AtomicOrdering, failure_ordering: AtomicOrdering, alignment: Alignment, name: []const u8, ) Allocator.Error!Value` |
| `atomicrmw` | `pub fn atomicrmw( self: *WipFunction, access_kind: MemoryAccessKind, operation: Instruction.AtomicRmw.Operation, ptr: Value, val: Value, sync_scope: SyncScope, ordering: AtomicOrdering, alignment: Alignment, name: []const u8, ) Allocator.Error!Value` |
| `gep` | `pub fn gep( self: *WipFunction, kind: Instruction.GetElementPtr.Kind, ty: Type, base: Value, indices: []const Value, name: []const u8, ) Allocator.Error!Value` |
| `gepStruct` | `pub fn gepStruct( self: *WipFunction, ty: Type, base: Value, index: usize, name: []const u8, ) Allocator.Error!Value` |
| `conv` | `pub fn conv( self: *WipFunction, val_signedness: Instruction.Cast.Signedness, val: Value, ty_signedness: Instruction.Cast.Signedness, ty: Type, name: []const u8, ) Allocator.Error!Value` |
| `cast` | `pub fn cast( self: *WipFunction, tag: Instruction.Tag, val: Value, ty: Type, name: []const u8, ) Allocator.Error!Value` |
| `icmp` | `pub fn icmp( self: *WipFunction, cond: IntegerCondition, lhs: Value, rhs: Value, name: []const u8, ) Allocator.Error!Value` |
| `fcmp` | `pub fn fcmp( self: *WipFunction, fast: FastMathKind, cond: FloatCondition, lhs: Value, rhs: Value, name: []const u8, ) Allocator.Error!Value` |
| `toValue` | `pub fn toValue(self: WipPhi) Value` |
| `finish` | `pub fn finish( self: WipPhi, vals: []const Value, blocks: []const Block.Index, wip: *WipFunction, ) void` |
| `phi` | `pub fn phi(self: *WipFunction, ty: Type, name: []const u8) Allocator.Error!WipPhi` |
| `phiFast` | `pub fn phiFast(self: *WipFunction, ty: Type, name: []const u8) Allocator.Error!WipPhi` |
| `select` | `pub fn select( self: *WipFunction, fast: FastMathKind, cond: Value, lhs: Value, rhs: Value, name: []const u8, ) Allocator.Error!Value` |
| `call` | `pub fn call( self: *WipFunction, kind: Instruction.Call.Kind, call_conv: CallConv, function_attributes: FunctionAttributes, ty: Type, callee: Value, args: []const Value, name: []const u8, ) Allocator.Error!Value` |
| `callAsm` | `pub fn callAsm( self: *WipFunction, function_attributes: FunctionAttributes, ty: Type, kind: Constant.Assembly.Info, assembly: String, constraints: String, args: []const Value, name: []const u8, ) Allocator.Error!Value` |
| `callIntrinsic` | `pub fn callIntrinsic( self: *WipFunction, fast: FastMathKind, function_attributes: FunctionAttributes, id: Intrinsic, overload: []const Type, args: []const Value, name: []const u8, ) Allocator.Error!Value` |
| `callIntrinsicAssumeCold` | `pub fn callIntrinsicAssumeCold(self: *WipFunction) Allocator.Error!Value` |
| `callMemCpy` | `pub fn callMemCpy( self: *WipFunction, dst: Value, dst_align: Alignment, src: Value, src_align: Alignment, len: Value, kind: MemoryAccessKind, @"inline": bool, ) Allocator.Error!Instruction.Index` |
| `callMemMove` | `pub fn callMemMove( self: *WipFunction, dst: Value, dst_align: Alignment, src: Value, src_align: Alignment, len: Value, kind: MemoryAccessKind, ) Allocator.Error!Instruction.Index` |
| `callMemSet` | `pub fn callMemSet( self: *WipFunction, dst: Value, dst_align: Alignment, val: Value, len: Value, kind: MemoryAccessKind, @"inline": bool, ) Allocator.Error!Instruction.Index` |
| `vaArg` | `pub fn vaArg(self: *WipFunction, list: Value, ty: Type, name: []const u8) Allocator.Error!Value` |
| `debugValue` | `pub fn debugValue(self: *WipFunction, value: Value) Allocator.Error!Metadata.Optional` |
| `finish` | `pub fn finish(self: *WipFunction) Allocator.Error!void` |
| `deinit` | `pub fn deinit(self: *WipFunction) void` |
| `format` | `pub fn format(memory_access_kind: MemoryAccessKind, w: *Writer) Writer.Error!void` |
| `format` | `pub fn format(p: Prefixed, w: *Writer) Writer.Error!void` |
| `fmt` | `pub fn fmt(memory_access_kind: MemoryAccessKind, prefix: []const u8) Prefixed` |
| `format` | `pub fn format(sync_scope: SyncScope, w: *Writer) Writer.Error!void` |
| `format` | `pub fn format(p: Prefixed, w: *Writer) Writer.Error!void` |
| `fmt` | `pub fn fmt(sync_scope: SyncScope, prefix: []const u8) Prefixed` |
| `format` | `pub fn format(atomic_ordering: AtomicOrdering, w: *Writer) Writer.Error!void` |
| `format` | `pub fn format(p: Prefixed, w: *Writer) Writer.Error!void` |
| `fmt` | `pub fn fmt(atomic_ordering: AtomicOrdering, prefix: []const u8) Prefixed` |
| `toCallKind` | `pub fn toCallKind(self: FastMathKind) Function.Instruction.Call.Kind` |
| `toBinaryOpcode` | `pub fn toBinaryOpcode(self: Tag) BinaryOpcode` |
| `toCastOpcode` | `pub fn toCastOpcode(self: Tag) CastOpcode` |
| `fromStdLang` | `pub fn fromStdLang(signedness: std.lang.Signedness) Signedness` |
| `unwrap` | `pub fn unwrap(self: Constant) union(enum)` |
| `toValue` | `pub fn toValue(self: Constant) Value` |
| `typeOf` | `pub fn typeOf(self: Constant, builder: *Builder) Type` |
| `isZeroInit` | `pub fn isZeroInit(self: Constant, builder: *const Builder) bool` |
| `getBase` | `pub fn getBase(self: Constant, builder: *const Builder) Global.Index` |
| `fmt` | `pub fn fmt(self: Constant, builder: *Builder, flags: FormatFlags) std.fmt.Alt(FormatData, format)` |
| `unwrap` | `pub fn unwrap(self: Value) union(enum)` |
| `typeOfWip` | `pub fn typeOfWip(self: Value, wip: *const WipFunction) Type` |
| `typeOf` | `pub fn typeOf(self: Value, function: Function.Index, builder: *Builder) Type` |
| `toConst` | `pub fn toConst(self: Value) ?Constant` |
| `fmt` | `pub fn fmt(self: Value, function: Function.Index, builder: *Builder, flags: FormatFlags) std.fmt.Alt(FormatData, format)` |
| `wrap` | `pub fn wrap(metadata: ?Metadata) Metadata.Optional` |
| `unwrap` | `pub fn unwrap(metadata: Metadata.Optional) ?Metadata` |
| `toValue` | `pub fn toValue(metadata: Metadata.Optional) Value` |
| `toString` | `pub fn toString(metadata: Metadata.Optional) Metadata.String.Optional` |
| `toOptional` | `pub fn toOptional(metadata: Metadata) Metadata.Optional` |
| `toValue` | `pub fn toValue(metadata: Metadata) Value` |
| `wrap` | `pub fn wrap(metadata: ?Metadata.String) Metadata.String.Optional` |
| `unwrap` | `pub fn unwrap(metadata: Metadata.String.Optional) ?Metadata.String` |
| `toMetadata` | `pub fn toMetadata(metadata: Metadata.String.Optional) Metadata.Optional` |
| `toOptional` | `pub fn toOptional(metadata: Metadata.String) Metadata.String.Optional` |
| `toMetadata` | `pub fn toMetadata(metadata: Metadata.String) Metadata` |
| `slice` | `pub fn slice(metadata: Metadata.String, builder: *const Builder) []const u8` |
| `hash` | `pub fn hash(_: Adapter, key: []const u8) u32` |
| `eql` | `pub fn eql(ctx: Adapter, lhs_key: []const u8, _: void, rhs_index: usize) bool` |
| `toString` | `pub fn toString(metadata: Metadata) Metadata.String` |
| `isInline` | `pub fn isInline(metadata_tag: Metadata.Tag) bool` |
| `tag` | `pub fn tag(metadata: Metadata, builder: *const Builder) Tag` |
| `item` | `pub fn item(metadata: Metadata, builder: *const Builder) Item` |
| `isInline` | `pub fn isInline(metadata: Metadata, builder: *const Builder) bool` |
| `unwrap` | `pub fn unwrap(metadata: Metadata, builder: *const Builder) Metadata` |
| `format` | `pub fn format(self: DIFlags, w: *Writer) Writer.Error!void` |
| `format` | `pub fn format(self: DISPFlags, w: *Writer) Writer.Error!void` |
| `getSubprogram` | `pub fn getSubprogram(metadata: Metadata, builder: *const Builder) Subprogram` |
| `bitSize` | `pub fn bitSize(self: BasicType) u64` |
| `bitSize` | `pub fn bitSize(self: CompositeType) u64` |
| `bitAlign` | `pub fn bitAlign(self: CompositeType) u64` |
| `bitSize` | `pub fn bitSize(self: DerivedType) u64` |
| `bitAlign` | `pub fn bitAlign(self: DerivedType) u64` |
| `bitOffset` | `pub fn bitOffset(self: DerivedType) u64` |
| `init` | `pub fn init(options: Options) Allocator.Error!Builder` |
| `clearAndFree` | `pub fn clearAndFree(self: *Builder) void` |
| `deinit` | `pub fn deinit(self: *Builder) void` |
| `finishModuleAsm` | `pub fn finishModuleAsm(self: *Builder, aw: *Writer.Allocating) Allocator.Error!void` |
| `string` | `pub fn string(self: *Builder, bytes: []const u8) Allocator.Error!String` |
| `stringNull` | `pub fn stringNull(self: *Builder, bytes: [:0]const u8) Allocator.Error!String` |
| `stringIfExists` | `pub fn stringIfExists(self: *const Builder, bytes: []const u8) ?String` |
| `fmt` | `pub fn fmt(self: *Builder, comptime fmt_str: []const u8, fmt_args: anytype) Allocator.Error!String` |
| `fmtAssumeCapacity` | `pub fn fmtAssumeCapacity(self: *Builder, comptime fmt_str: []const u8, fmt_args: anytype) String` |
| `trailingString` | `pub fn trailingString(self: *Builder) Allocator.Error!String` |
| `trailingStringAssumeCapacity` | `pub fn trailingStringAssumeCapacity(self: *Builder) String` |
| `fnType` | `pub fn fnType( self: *Builder, ret: Type, params: []const Type, kind: Type.Function.Kind, ) Allocator.Error!Type` |
| `intType` | `pub fn intType(self: *Builder, bits: u24) Allocator.Error!Type` |
| `ptrType` | `pub fn ptrType(self: *Builder, addr_space: AddrSpace) Allocator.Error!Type` |
| `vectorType` | `pub fn vectorType( self: *Builder, kind: Type.Vector.Kind, len: u32, child: Type, ) Allocator.Error!Type` |
| `arrayType` | `pub fn arrayType(self: *Builder, len: u64, child: Type) Allocator.Error!Type` |
| `structType` | `pub fn structType( self: *Builder, kind: Type.Structure.Kind, fields: []const Type, ) Allocator.Error!Type` |
| `opaqueType` | `pub fn opaqueType(self: *Builder, name: String) Allocator.Error!Type` |
| `targetType` | `pub fn targetType( self: *Builder, name: String, types: []const Type, ints: []const u32, ) Allocator.Error!Type` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `namedTypeSetBody` | `pub fn namedTypeSetBody( self: *Builder, named_type: Type, body_type: Type, ) void` |
| `attr` | `pub fn attr(self: *Builder, attribute: Attribute) Allocator.Error!Attribute.Index` |
| `attrs` | `pub fn attrs(self: *Builder, attributes: []Attribute.Index) Allocator.Error!Attributes` |
| `lessThan` | `pub fn lessThan(builder: *const Builder, lhs: Attribute.Index, rhs: Attribute.Index) bool` |
| `fnAttrs` | `pub fn fnAttrs(self: *Builder, fn_attributes: []const Attributes) Allocator.Error!FunctionAttributes` |
| `addGlobal` | `pub fn addGlobal(self: *Builder, name: StrtabString, global: Global) Allocator.Error!Global.Index` |
| `addGlobalAssumeCapacity` | `pub fn addGlobalAssumeCapacity(self: *Builder, name: StrtabString, global: Global) Global.Index` |
| `getGlobal` | `pub fn getGlobal(self: *const Builder, name: StrtabString) ?Global.Index` |
| `addAlias` | `pub fn addAlias( self: *Builder, name: StrtabString, ty: Type, addr_space: AddrSpace, aliasee: Constant, ) Allocator.Error!Alias.Index` |
| `addAliasAssumeCapacity` | `pub fn addAliasAssumeCapacity( self: *Builder, name: StrtabString, ty: Type, addr_space: AddrSpace, aliasee: Constant, ) Alias.Index` |
| `addVariable` | `pub fn addVariable( self: *Builder, name: StrtabString, ty: Type, addr_space: AddrSpace, ) Allocator.Error!Variable.Index` |
| `addVariableAssumeCapacity` | `pub fn addVariableAssumeCapacity( self: *Builder, ty: Type, name: StrtabString, addr_space: AddrSpace, ) Variable.Index` |
| `addFunction` | `pub fn addFunction( self: *Builder, ty: Type, name: StrtabString, addr_space: AddrSpace, ) Allocator.Error!Function.Index` |
| `addFunctionAssumeCapacity` | `pub fn addFunctionAssumeCapacity( self: *Builder, ty: Type, name: StrtabString, addr_space: AddrSpace, ) Function.Index` |
| `getIntrinsic` | `pub fn getIntrinsic( self: *Builder, id: Intrinsic, overload: []const Type, ) Allocator.Error!Function.Index` |
| `intConst` | `pub fn intConst(self: *Builder, ty: Type, value: anytype) Allocator.Error!Constant` |
| `intValue` | `pub fn intValue(self: *Builder, ty: Type, value: anytype) Allocator.Error!Value` |
| `bigIntConst` | `pub fn bigIntConst(self: *Builder, ty: Type, value: std.math.big.int.Const) Allocator.Error!Constant` |
| `bigIntValue` | `pub fn bigIntValue(self: *Builder, ty: Type, value: std.math.big.int.Const) Allocator.Error!Value` |
| `fpConst` | `pub fn fpConst(self: *Builder, ty: Type, comptime val: comptime_float) Allocator.Error!Constant` |
| `fpValue` | `pub fn fpValue(self: *Builder, ty: Type, comptime value: comptime_float) Allocator.Error!Value` |
| `nanConst` | `pub fn nanConst(self: *Builder, ty: Type) Allocator.Error!Constant` |
| `nanValue` | `pub fn nanValue(self: *Builder, ty: Type) Allocator.Error!Value` |
| `halfConst` | `pub fn halfConst(self: *Builder, val: f16) Allocator.Error!Constant` |
| `halfValue` | `pub fn halfValue(self: *Builder, value: f16) Allocator.Error!Value` |
| `bfloatConst` | `pub fn bfloatConst(self: *Builder, val: f32) Allocator.Error!Constant` |
| `bfloatValue` | `pub fn bfloatValue(self: *Builder, value: f32) Allocator.Error!Value` |
| `floatConst` | `pub fn floatConst(self: *Builder, val: f32) Allocator.Error!Constant` |
| `floatValue` | `pub fn floatValue(self: *Builder, value: f32) Allocator.Error!Value` |
| `doubleConst` | `pub fn doubleConst(self: *Builder, val: f64) Allocator.Error!Constant` |
| `doubleValue` | `pub fn doubleValue(self: *Builder, value: f64) Allocator.Error!Value` |
| `fp128Const` | `pub fn fp128Const(self: *Builder, val: f128) Allocator.Error!Constant` |
| `fp128Value` | `pub fn fp128Value(self: *Builder, value: f128) Allocator.Error!Value` |
| `x86_fp80Const` | `pub fn x86_fp80Const(self: *Builder, val: f80) Allocator.Error!Constant` |
| `x86_fp80Value` | `pub fn x86_fp80Value(self: *Builder, value: f80) Allocator.Error!Value` |
| `ppc_fp128Const` | `pub fn ppc_fp128Const(self: *Builder, val: [2]f64) Allocator.Error!Constant` |
| `ppc_fp128Value` | `pub fn ppc_fp128Value(self: *Builder, value: [2]f64) Allocator.Error!Value` |
| `nullConst` | `pub fn nullConst(self: *Builder, ty: Type) Allocator.Error!Constant` |
| `nullValue` | `pub fn nullValue(self: *Builder, ty: Type) Allocator.Error!Value` |
| `noneConst` | `pub fn noneConst(self: *Builder, ty: Type) Allocator.Error!Constant` |
| `noneValue` | `pub fn noneValue(self: *Builder, ty: Type) Allocator.Error!Value` |
| `structConst` | `pub fn structConst(self: *Builder, ty: Type, vals: []const Constant) Allocator.Error!Constant` |
| `structValue` | `pub fn structValue(self: *Builder, ty: Type, vals: []const Constant) Allocator.Error!Value` |
| `arrayConst` | `pub fn arrayConst(self: *Builder, ty: Type, vals: []const Constant) Allocator.Error!Constant` |
| `arrayValue` | `pub fn arrayValue(self: *Builder, ty: Type, vals: []const Constant) Allocator.Error!Value` |
| `stringConst` | `pub fn stringConst(self: *Builder, val: String) Allocator.Error!Constant` |
| `stringValue` | `pub fn stringValue(self: *Builder, val: String) Allocator.Error!Value` |
| `vectorConst` | `pub fn vectorConst(self: *Builder, ty: Type, vals: []const Constant) Allocator.Error!Constant` |
| `vectorValue` | `pub fn vectorValue(self: *Builder, ty: Type, vals: []const Constant) Allocator.Error!Value` |
| `splatConst` | `pub fn splatConst(self: *Builder, ty: Type, val: Constant) Allocator.Error!Constant` |
| `splatValue` | `pub fn splatValue(self: *Builder, ty: Type, val: Constant) Allocator.Error!Value` |
| `zeroInitConst` | `pub fn zeroInitConst(self: *Builder, ty: Type) Allocator.Error!Constant` |
| `zeroInitValue` | `pub fn zeroInitValue(self: *Builder, ty: Type) Allocator.Error!Value` |
| `undefConst` | `pub fn undefConst(self: *Builder, ty: Type) Allocator.Error!Constant` |
| `undefValue` | `pub fn undefValue(self: *Builder, ty: Type) Allocator.Error!Value` |
| `poisonConst` | `pub fn poisonConst(self: *Builder, ty: Type) Allocator.Error!Constant` |
| `poisonValue` | `pub fn poisonValue(self: *Builder, ty: Type) Allocator.Error!Value` |
| `blockAddrConst` | `pub fn blockAddrConst( self: *Builder, function: Function.Index, block: Function.Block.Index, ) Allocator.Error!Constant` |
| `blockAddrValue` | `pub fn blockAddrValue( self: *Builder, function: Function.Index, block: Function.Block.Index, ) Allocator.Error!Value` |
| `dsoLocalEquivalentConst` | `pub fn dsoLocalEquivalentConst(self: *Builder, function: Function.Index) Allocator.Error!Constant` |
| `dsoLocalEquivalentValue` | `pub fn dsoLocalEquivalentValue(self: *Builder, function: Function.Index) Allocator.Error!Value` |
| `noCfiConst` | `pub fn noCfiConst(self: *Builder, function: Function.Index) Allocator.Error!Constant` |
| `noCfiValue` | `pub fn noCfiValue(self: *Builder, function: Function.Index) Allocator.Error!Value` |
| `convConst` | `pub fn convConst( self: *Builder, val: Constant, ty: Type, ) Allocator.Error!Constant` |
| `convValue` | `pub fn convValue( self: *Builder, val: Constant, ty: Type, ) Allocator.Error!Value` |
| `castConst` | `pub fn castConst(self: *Builder, tag: Constant.Tag, val: Constant, ty: Type) Allocator.Error!Constant` |
| `castValue` | `pub fn castValue(self: *Builder, tag: Constant.Tag, val: Constant, ty: Type) Allocator.Error!Value` |
| `gepConst` | `pub fn gepConst( self: *Builder, comptime kind: Constant.GetElementPtr.Kind, ty: Type, base: Constant, inrange: ?u16, indices: []const Constant, ) Allocator.Error!Constant` |
| `gepValue` | `pub fn gepValue( self: *Builder, comptime kind: Constant.GetElementPtr.Kind, ty: Type, base: Constant, inrange: ?u16, indices: []const Constant, ) Allocator.Error!Value` |
| `binConst` | `pub fn binConst( self: *Builder, tag: Constant.Tag, lhs: Constant, rhs: Constant, ) Allocator.Error!Constant` |
| `binValue` | `pub fn binValue(self: *Builder, tag: Constant.Tag, lhs: Constant, rhs: Constant) Allocator.Error!Value` |
| `asmConst` | `pub fn asmConst( self: *Builder, ty: Type, info: Constant.Assembly.Info, assembly: String, constraints: String, ) Allocator.Error!Constant` |
| `asmValue` | `pub fn asmValue( self: *Builder, ty: Type, info: Constant.Assembly.Info, assembly: String, constraints: String, ) Allocator.Error!Value` |
| `alignmentForwardReference` | `pub fn alignmentForwardReference(b: *Builder) Allocator.Error!Alignment.Lazy` |
| `resolveAlignmentForwardReference` | `pub fn resolveAlignmentForwardReference(b: *Builder, fwd_ref: Alignment.Lazy, value: Alignment) void` |
| `format` | `pub fn format(p: *Print, w: *Writer) Writer.Error!void` |
| `printToFilePath` | `pub fn printToFilePath(b: *Builder, io: Io, dir: Io.Dir, path: []const u8) !void` |
| `printToFile` | `pub fn printToFile(b: *Builder, io: Io, file: Io.File, buffer: []u8) !void` |
| `print` | `pub fn print(self: *Builder, w: *Writer) (Writer.Error || Allocator.Error)!void` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Type.Vector) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Type.Vector, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Type.Vector) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Type.Vector, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Type.Array) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Type.Array, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: []const Type) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: []const Type, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: String) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: String, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Type.Item) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Type.Item, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: []const u32) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: []const u32, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: f64) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: f64, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: f128) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: f128, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: f80) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: f80, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: [2]f64) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: [2]f64, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Constant.Splat) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Constant.Splat, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Constant.BlockAddress) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Constant.BlockAddress, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Constant.Item) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Constant.Item, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `metadataString` | `pub fn metadataString(self: *Builder, bytes: []const u8) Allocator.Error!Metadata.String` |
| `metadataStringFromStrtabString` | `pub fn metadataStringFromStrtabString( self: *Builder, str: StrtabString, ) Allocator.Error!Metadata.String` |
| `metadataStringFmt` | `pub fn metadataStringFmt( self: *Builder, comptime fmt_str: []const u8, fmt_args: anytype, ) Allocator.Error!Metadata.String` |
| `metadataStringFmtAssumeCapacity` | `pub fn metadataStringFmtAssumeCapacity( self: *Builder, comptime fmt_str: []const u8, fmt_args: anytype, ) Metadata.String` |
| `trailingMetadataString` | `pub fn trailingMetadataString(self: *Builder) Allocator.Error!Metadata.String` |
| `trailingMetadataStringAssumeCapacity` | `pub fn trailingMetadataStringAssumeCapacity(self: *Builder) Metadata.String` |
| `addNamedMetadata` | `pub fn addNamedMetadata(self: *Builder, name: String, operands: []const Metadata) Allocator.Error!void` |
| `debugFile` | `pub fn debugFile( self: *Builder, filename: ?Metadata.String, directory: ?Metadata.String, ) Allocator.Error!Metadata` |
| `debugCompileUnit` | `pub fn debugCompileUnit( self: *Builder, file: ?Metadata, producer: ?Metadata.String, enums: ?Metadata, globals: ?Metadata, options: Metadata.CompileUnit.Options, ) Allocator.Error!Metadata` |
| `debugSubprogram` | `pub fn debugSubprogram( self: *Builder, file: ?Metadata, name: ?Metadata.String, linkage_name: ?Metadata.String, line: u32, scope_line: u32, ty: ?Metadata, options: Metadata.Subprogram.Options, compile_unit: ?Metadata, ) Allocator.Error!Metadata` |
| `debugLexicalBlock` | `pub fn debugLexicalBlock( self: *Builder, scope: ?Metadata, file: ?Metadata, line: u32, column: u32, ) Allocator.Error!Metadata` |
| `debugLocation` | `pub fn debugLocation( self: *Builder, line: u32, column: u32, scope: Metadata, inlined_at: ?Metadata, ) Allocator.Error!Metadata` |
| `debugBoolType` | `pub fn debugBoolType( self: *Builder, name: ?Metadata.String, size_in_bits: u64, ) Allocator.Error!Metadata` |
| `debugUnsignedType` | `pub fn debugUnsignedType( self: *Builder, name: ?Metadata.String, size_in_bits: u64, ) Allocator.Error!Metadata` |
| `debugSignedType` | `pub fn debugSignedType( self: *Builder, name: ?Metadata.String, size_in_bits: u64, ) Allocator.Error!Metadata` |
| `debugFloatType` | `pub fn debugFloatType( self: *Builder, name: ?Metadata.String, size_in_bits: u64, ) Allocator.Error!Metadata` |
| `debugForwardReference` | `pub fn debugForwardReference(self: *Builder) Allocator.Error!Metadata` |
| `debugStructType` | `pub fn debugStructType( self: *Builder, name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, underlying_type: ?Metadata, size_in_bits: u64, align_in_bits: u64, fields_tuple: ?Metadata, ) Allocator.Error!Metadata` |
| `debugUnionType` | `pub fn debugUnionType( self: *Builder, name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, underlying_type: ?Metadata, size_in_bits: u64, align_in_bits: u64, fields_tuple: ?Metadata, ) Allocator.Error!Metadata` |
| `debugEnumerationType` | `pub fn debugEnumerationType( self: *Builder, name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, underlying_type: ?Metadata, size_in_bits: u64, align_in_bits: u64, fields_tuple: ?Metadata, ) Allocator.Error!Metadata` |
| `debugArrayType` | `pub fn debugArrayType( self: *Builder, name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, underlying_type: ?Metadata, size_in_bits: u64, align_in_bits: u64, fields_tuple: ?Metadata, ) Allocator.Error!Metadata` |
| `debugVectorType` | `pub fn debugVectorType( self: *Builder, name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, underlying_type: ?Metadata, size_in_bits: u64, align_in_bits: u64, fields_tuple: ?Metadata, ) Allocator.Error!Metadata` |
| `debugPointerType` | `pub fn debugPointerType( self: *Builder, name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, underlying_type: ?Metadata, size_in_bits: u64, align_in_bits: u64, offset_in_bits: u64, ) Allocator.Error!Metadata` |
| `debugMemberType` | `pub fn debugMemberType( self: *Builder, name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, underlying_type: ?Metadata, size_in_bits: u64, align_in_bits: u64, offset_in_bits: u64, ) Allocator.Error!Metadata` |
| `debugTypedefType` | `pub fn debugTypedefType( self: *Builder, name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, underlying_type: ?Metadata, size_in_bits: u64, align_in_bits: u64, offset_in_bits: u64, ) Allocator.Error!Metadata` |
| `debugSubroutineType` | `pub fn debugSubroutineType(self: *Builder, types_tuple: ?Metadata) Allocator.Error!Metadata` |
| `debugEnumerator` | `pub fn debugEnumerator( self: *Builder, name: ?Metadata.String, unsigned: bool, bit_width: u32, value: std.math.big.int.Const, ) Allocator.Error!Metadata` |
| `debugSubrange` | `pub fn debugSubrange( self: *Builder, lower_bound: ?Metadata, count: ?Metadata, ) Allocator.Error!Metadata` |
| `debugExpression` | `pub fn debugExpression(self: *Builder, elements: []const u32) Allocator.Error!Metadata` |
| `metadataTuple` | `pub fn metadataTuple(self: *Builder, elements: []const Metadata) Allocator.Error!Metadata` |
| `metadataTupleOptionals` | `pub fn metadataTupleOptionals( self: *Builder, elements: []const Metadata.Optional, ) Allocator.Error!Metadata` |
| `debugLocalVar` | `pub fn debugLocalVar( self: *Builder, name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, ty: ?Metadata, ) Allocator.Error!Metadata` |
| `debugParameter` | `pub fn debugParameter( self: *Builder, name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, ty: ?Metadata, arg_no: u32, ) Allocator.Error!Metadata` |
| `debugGlobalVar` | `pub fn debugGlobalVar( self: *Builder, name: ?Metadata.String, linkage_name: ?Metadata.String, file: ?Metadata, scope: ?Metadata, line: u32, ty: ?Metadata, variable: Variable.Index, options: Metadata.GlobalVar.Options, ) Allocator.Error!Metadata` |
| `debugGlobalVarExpression` | `pub fn debugGlobalVarExpression( self: *Builder, variable: ?Metadata, expression: ?Metadata, ) Allocator.Error!Metadata` |
| `metadataConstant` | `pub fn metadataConstant(self: *Builder, value: Constant) Allocator.Error!Metadata` |
| `resolveDebugForwardReference` | `pub fn resolveDebugForwardReference(self: *Builder, fwd_ref: Metadata, value: Metadata) void` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `debugCompileUnitAssumeCapacity` | `pub fn debugCompileUnitAssumeCapacity( self: *Builder, file: ?Metadata, producer: ?Metadata.String, enums: ?Metadata, globals: ?Metadata, options: Metadata.CompileUnit.Options, ) Metadata` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Key) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Key, _: void, rhs_index: usize) bool` |
| `hash` | `pub fn hash(_: @This(), key: Constant) u32` |
| `eql` | `pub fn eql(ctx: @This(), lhs_key: Constant, _: void, rhs_index: usize) bool` |
| `toBitcode` | `pub fn toBitcode(self: *Builder, allocator: Allocator, producer: Producer) bitcode_writer.Error![]const u32` |
| `get` | `pub fn get(adapter: @This(), param: anytype) switch (@TypeOf(param))` |
| `getConstantIndex` | `pub fn getConstantIndex(adapter: @This(), constant: Constant) u32` |
| `numConstants` | `pub fn numConstants(adapter: @This()) u32` |
| `numGlobals` | `pub fn numGlobals(adapter: @This()) u32` |
| `get` | `pub fn get(adapter: @This(), param: anytype) switch (@TypeOf(param))` |
| `getMetadataIndex` | `pub fn getMetadataIndex(adapter: @This(), metadata: Metadata) u32` |
| `getOptionalMetadataIndex` | `pub fn getOptionalMetadataIndex(adapter: @This(), metadata: Metadata.Optional) u32` |
| `get` | `pub fn get(adapter: @This(), param: anytype) switch (@TypeOf(param))` |
| `getValueIndex` | `pub fn getValueIndex(adapter: @This(), value: Value) u32` |
| `getOffsetValueIndex` | `pub fn getOffsetValueIndex(adapter: @This(), value: Value) u32` |
| `getOffsetValueSignedIndex` | `pub fn getOffsetValueSignedIndex(adapter: @This(), value: Value) i32` |
| `getOffsetConstantIndex` | `pub fn getOffsetConstantIndex(adapter: @This(), constant: Constant) u32` |
| `offset` | `pub fn offset(adapter: @This()) u32` |

## zig / number_literal

| Function | Signature |
|----------|-----------|
| `parseNumberLiteral` | `pub fn parseNumberLiteral(bytes: []const u8) Result` |

## zig / Parse

| Function | Signature |
|----------|-----------|
| `parseRoot` | `pub fn parseRoot(p: *Parse) Allocator.Error!void` |
| `parseZon` | `pub fn parseZon(p: *Parse) Allocator.Error!void` |
| `cmp` | `pub fn cmp(lhs: PrecClass, rhs: PrecClass) ?Rel` |
| `v0_17_cmp` | `pub fn v0_17_cmp(lhs: PrecClass, rhs: PrecClass) Rel` |

## zig / parser_fuzz

| Function | Signature |
|----------|-----------|
| `logSource` | `pub fn logSource(source: []const u8) void` |

## zig / parser_generated_oracle

| Function | Signature |
|----------|-----------|
| `parse` | `pub fn parse(source: []const u8) Error!bool` |
| `parseRoot` | `pub fn parseRoot(p: *Parser) Error!bool` |
| `parseContainerMembers` | `pub fn parseContainerMembers(p: *Parser) Error!bool` |
| `parseContainerMembersRest` | `pub fn parseContainerMembersRest(p: *Parser) Error!bool` |
| `parseContainerDecl` | `pub fn parseContainerDecl(p: *Parser) Error!bool` |
| `parseContainerDeclPrefix` | `pub fn parseContainerDeclPrefix(p: *Parser) Error!bool` |
| `parseTestDecl` | `pub fn parseTestDecl(p: *Parser) Error!bool` |
| `parseComptimeDecl` | `pub fn parseComptimeDecl(p: *Parser) Error!bool` |
| `parseDecl` | `pub fn parseDecl(p: *Parser) Error!bool` |
| `parseDeclPrefix` | `pub fn parseDeclPrefix(p: *Parser) Error!bool` |
| `parseFnProto` | `pub fn parseFnProto(p: *Parser) Error!bool` |
| `parseVarDeclProto` | `pub fn parseVarDeclProto(p: *Parser) Error!bool` |
| `parseGlobalVarDecl` | `pub fn parseGlobalVarDecl(p: *Parser) Error!bool` |
| `parseContainerField` | `pub fn parseContainerField(p: *Parser) Error!bool` |
| `parseBlockStatement` | `pub fn parseBlockStatement(p: *Parser) Error!bool` |
| `parseStatement` | `pub fn parseStatement(p: *Parser) Error!bool` |
| `parseStatementPrefix` | `pub fn parseStatementPrefix(p: *Parser) Error!bool` |
| `parseIfStatement` | `pub fn parseIfStatement(p: *Parser) Error!bool` |
| `parseLabeledStatement` | `pub fn parseLabeledStatement(p: *Parser) Error!bool` |
| `parseLoopStatement` | `pub fn parseLoopStatement(p: *Parser) Error!bool` |
| `parseForStatement` | `pub fn parseForStatement(p: *Parser) Error!bool` |
| `parseWhileStatement` | `pub fn parseWhileStatement(p: *Parser) Error!bool` |
| `parseBlockExprStatement` | `pub fn parseBlockExprStatement(p: *Parser) Error!bool` |
| `parseBlockExprPrefix` | `pub fn parseBlockExprPrefix(p: *Parser) Error!bool` |
| `parseBlockExpr` | `pub fn parseBlockExpr(p: *Parser) Error!bool` |
| `parseVarAssignStatement` | `pub fn parseVarAssignStatement(p: *Parser) Error!bool` |
| `parseAssignExpr` | `pub fn parseAssignExpr(p: *Parser) Error!bool` |
| `parseSingleAssignExpr` | `pub fn parseSingleAssignExpr(p: *Parser) Error!bool` |
| `parseExpr` | `pub fn parseExpr(p: *Parser) Error!bool` |
| `parseOrElseExpr` | `pub fn parseOrElseExpr(p: *Parser) Error!bool` |
| `parseCatchExpr` | `pub fn parseCatchExpr(p: *Parser) Error!bool` |
| `parseRecoveryNonmixingOp` | `pub fn parseRecoveryNonmixingOp(p: *Parser) Error!bool` |
| `parseControlOp` | `pub fn parseControlOp(p: *Parser) Error!bool` |
| `parseBoolExpr` | `pub fn parseBoolExpr(p: *Parser) Error!bool` |
| `parseBoolAndExpr` | `pub fn parseBoolAndExpr(p: *Parser) Error!bool` |
| `parseBoolOrExpr` | `pub fn parseBoolOrExpr(p: *Parser) Error!bool` |
| `parseCompareExpr` | `pub fn parseCompareExpr(p: *Parser) Error!bool` |
| `parseCompareOperand` | `pub fn parseCompareOperand(p: *Parser) Error!bool` |
| `parseBitOp` | `pub fn parseBitOp(p: *Parser) Error!bool` |
| `parseBitwiseNonmixingOp` | `pub fn parseBitwiseNonmixingOp(p: *Parser) Error!bool` |
| `parseAdditionExpr` | `pub fn parseAdditionExpr(p: *Parser) Error!bool` |
| `parseMulOrModExpr` | `pub fn parseMulOrModExpr(p: *Parser) Error!bool` |
| `parseModExpr` | `pub fn parseModExpr(p: *Parser) Error!bool` |
| `parseMultiplyExpr` | `pub fn parseMultiplyExpr(p: *Parser) Error!bool` |
| `parseMultiplyNonmixingOp` | `pub fn parseMultiplyNonmixingOp(p: *Parser) Error!bool` |
| `parsePrefixExpr` | `pub fn parsePrefixExpr(p: *Parser) Error!bool` |
| `parsePrimaryExpr` | `pub fn parsePrimaryExpr(p: *Parser) Error!bool` |
| `parseIfExpr` | `pub fn parseIfExpr(p: *Parser) Error!bool` |
| `parseBlock` | `pub fn parseBlock(p: *Parser) Error!bool` |
| `parseLoopExpr` | `pub fn parseLoopExpr(p: *Parser) Error!bool` |
| `parseForExpr` | `pub fn parseForExpr(p: *Parser) Error!bool` |
| `parseWhileExpr` | `pub fn parseWhileExpr(p: *Parser) Error!bool` |
| `parseCurlySuffixExpr` | `pub fn parseCurlySuffixExpr(p: *Parser) Error!bool` |
| `parseInitList` | `pub fn parseInitList(p: *Parser) Error!bool` |
| `parseTypeExpr` | `pub fn parseTypeExpr(p: *Parser) Error!bool` |
| `parseErrorUnionExpr` | `pub fn parseErrorUnionExpr(p: *Parser) Error!bool` |
| `parseSuffixExpr` | `pub fn parseSuffixExpr(p: *Parser) Error!bool` |
| `parsePrimaryTypeExpr` | `pub fn parsePrimaryTypeExpr(p: *Parser) Error!bool` |
| `parseContainerType` | `pub fn parseContainerType(p: *Parser) Error!bool` |
| `parseErrorSetDecl` | `pub fn parseErrorSetDecl(p: *Parser) Error!bool` |
| `parseGroupedExpr` | `pub fn parseGroupedExpr(p: *Parser) Error!bool` |
| `parseIfTypeExpr` | `pub fn parseIfTypeExpr(p: *Parser) Error!bool` |
| `parseLabeledTypeExpr` | `pub fn parseLabeledTypeExpr(p: *Parser) Error!bool` |
| `parseLoopTypeExpr` | `pub fn parseLoopTypeExpr(p: *Parser) Error!bool` |
| `parseForTypeExpr` | `pub fn parseForTypeExpr(p: *Parser) Error!bool` |
| `parseWhileTypeExpr` | `pub fn parseWhileTypeExpr(p: *Parser) Error!bool` |
| `parseSwitchExpr` | `pub fn parseSwitchExpr(p: *Parser) Error!bool` |
| `parseAsmExpr` | `pub fn parseAsmExpr(p: *Parser) Error!bool` |
| `parseAsmOutput` | `pub fn parseAsmOutput(p: *Parser) Error!bool` |
| `parseAsmOutputItem` | `pub fn parseAsmOutputItem(p: *Parser) Error!bool` |
| `parseAsmInput` | `pub fn parseAsmInput(p: *Parser) Error!bool` |
| `parseAsmInputItem` | `pub fn parseAsmInputItem(p: *Parser) Error!bool` |
| `parseAsmClobbers` | `pub fn parseAsmClobbers(p: *Parser) Error!bool` |
| `parseBreakLabel` | `pub fn parseBreakLabel(p: *Parser) Error!bool` |
| `parseBlockLabel` | `pub fn parseBlockLabel(p: *Parser) Error!bool` |
| `parseFieldInit` | `pub fn parseFieldInit(p: *Parser) Error!bool` |
| `parseWhileContinueExpr` | `pub fn parseWhileContinueExpr(p: *Parser) Error!bool` |
| `parseLinkSection` | `pub fn parseLinkSection(p: *Parser) Error!bool` |
| `parseAddrSpace` | `pub fn parseAddrSpace(p: *Parser) Error!bool` |
| `parseCallConv` | `pub fn parseCallConv(p: *Parser) Error!bool` |
| `parseParamDecl` | `pub fn parseParamDecl(p: *Parser) Error!bool` |
| `parseParamType` | `pub fn parseParamType(p: *Parser) Error!bool` |
| `parseIfPrefix` | `pub fn parseIfPrefix(p: *Parser) Error!bool` |
| `parseWhilePrefix` | `pub fn parseWhilePrefix(p: *Parser) Error!bool` |
| `parseForPrefix` | `pub fn parseForPrefix(p: *Parser) Error!bool` |
| `parsePayload` | `pub fn parsePayload(p: *Parser) Error!bool` |
| `parsePtrPayload` | `pub fn parsePtrPayload(p: *Parser) Error!bool` |
| `parsePtrIndexPayload` | `pub fn parsePtrIndexPayload(p: *Parser) Error!bool` |
| `parsePtrListPayload` | `pub fn parsePtrListPayload(p: *Parser) Error!bool` |
| `parseSwitchProng` | `pub fn parseSwitchProng(p: *Parser) Error!bool` |
| `parseSwitchCase` | `pub fn parseSwitchCase(p: *Parser) Error!bool` |
| `parseSwitchItem` | `pub fn parseSwitchItem(p: *Parser) Error!bool` |
| `parseForArgumentsList` | `pub fn parseForArgumentsList(p: *Parser) Error!bool` |
| `parseForItem` | `pub fn parseForItem(p: *Parser) Error!bool` |
| `parseAssignOp` | `pub fn parseAssignOp(p: *Parser) Error!bool` |
| `parseOrOp` | `pub fn parseOrOp(p: *Parser) Error!bool` |
| `parseAndOp` | `pub fn parseAndOp(p: *Parser) Error!bool` |
| `parseCompareOp` | `pub fn parseCompareOp(p: *Parser) Error!bool` |
| `parseCompareOpTok` | `pub fn parseCompareOpTok(p: *Parser) Error!bool` |
| `parseBitwiseAndOp` | `pub fn parseBitwiseAndOp(p: *Parser) Error!bool` |
| `parseBitwiseAndOpTok` | `pub fn parseBitwiseAndOpTok(p: *Parser) Error!bool` |
| `parseBitwiseOrOp` | `pub fn parseBitwiseOrOp(p: *Parser) Error!bool` |
| `parseBitwiseOrOpTok` | `pub fn parseBitwiseOrOpTok(p: *Parser) Error!bool` |
| `parseBitwiseXorOp` | `pub fn parseBitwiseXorOp(p: *Parser) Error!bool` |
| `parseBitwiseXorOpTok` | `pub fn parseBitwiseXorOpTok(p: *Parser) Error!bool` |
| `parseCatchOp` | `pub fn parseCatchOp(p: *Parser) Error!bool` |
| `parseOrElseOp` | `pub fn parseOrElseOp(p: *Parser) Error!bool` |
| `parseBitShiftOp` | `pub fn parseBitShiftOp(p: *Parser) Error!bool` |
| `parseBitShiftOpTok` | `pub fn parseBitShiftOpTok(p: *Parser) Error!bool` |
| `parseAdditionOp` | `pub fn parseAdditionOp(p: *Parser) Error!bool` |
| `parseAdditionOpTok` | `pub fn parseAdditionOpTok(p: *Parser) Error!bool` |
| `parseMultiplyOp` | `pub fn parseMultiplyOp(p: *Parser) Error!bool` |
| `parseMultiplyOpTok` | `pub fn parseMultiplyOpTok(p: *Parser) Error!bool` |
| `parseModOp` | `pub fn parseModOp(p: *Parser) Error!bool` |
| `parsePrefixOp` | `pub fn parsePrefixOp(p: *Parser) Error!bool` |
| `parsePrefixTypeOp` | `pub fn parsePrefixTypeOp(p: *Parser) Error!bool` |
| `parsePtrMods` | `pub fn parsePtrMods(p: *Parser) Error!bool` |
| `parseSinglePtrMods` | `pub fn parseSinglePtrMods(p: *Parser) Error!bool` |
| `parsePtrMod` | `pub fn parsePtrMod(p: *Parser) Error!bool` |
| `parsePrefixTypeOpPrefix` | `pub fn parsePrefixTypeOpPrefix(p: *Parser) Error!bool` |
| `parseSuffixOp` | `pub fn parseSuffixOp(p: *Parser) Error!bool` |
| `parseSuffixOpPrefix` | `pub fn parseSuffixOpPrefix(p: *Parser) Error!bool` |
| `parseFnCallArguments` | `pub fn parseFnCallArguments(p: *Parser) Error!bool` |
| `parseSliceTypeStart` | `pub fn parseSliceTypeStart(p: *Parser) Error!bool` |
| `parseSinglePtrTypeStart` | `pub fn parseSinglePtrTypeStart(p: *Parser) Error!bool` |
| `parseManyPtrTypeStart` | `pub fn parseManyPtrTypeStart(p: *Parser) Error!bool` |
| `parseArrayTypeStart` | `pub fn parseArrayTypeStart(p: *Parser) Error!bool` |
| `parseContainerTypeAuto` | `pub fn parseContainerTypeAuto(p: *Parser) Error!bool` |
| `parseContainerTypeKind` | `pub fn parseContainerTypeKind(p: *Parser) Error!bool` |
| `parseByteAlign` | `pub fn parseByteAlign(p: *Parser) Error!bool` |
| `parseBitAlign` | `pub fn parseBitAlign(p: *Parser) Error!bool` |
| `parseIdentifierList` | `pub fn parseIdentifierList(p: *Parser) Error!bool` |
| `parseSwitchProngList` | `pub fn parseSwitchProngList(p: *Parser) Error!bool` |
| `parseAsmOutputList` | `pub fn parseAsmOutputList(p: *Parser) Error!bool` |
| `parseAsmInputList` | `pub fn parseAsmInputList(p: *Parser) Error!bool` |
| `parseParamDeclList` | `pub fn parseParamDeclList(p: *Parser) Error!bool` |
| `parseParamDeclListRest` | `pub fn parseParamDeclListRest(p: *Parser) Error!bool` |
| `parseExprList` | `pub fn parseExprList(p: *Parser) Error!bool` |
| `parseExprPrefix` | `pub fn parseExprPrefix(p: *Parser) Error!bool` |
| `parsebyte_order_mark` | `pub fn parsebyte_order_mark(p: *Parser) Error!bool` |
| `parsesof` | `pub fn parsesof(p: *Parser) Error!bool` |
| `parseeof` | `pub fn parseeof(p: *Parser) Error!bool` |
| `parseox80_oxBF` | `pub fn parseox80_oxBF(p: *Parser) Error!bool` |
| `parseoxF4` | `pub fn parseoxF4(p: *Parser) Error!bool` |
| `parseox80_ox8F` | `pub fn parseox80_ox8F(p: *Parser) Error!bool` |
| `parseoxF1_oxF3` | `pub fn parseoxF1_oxF3(p: *Parser) Error!bool` |
| `parseoxF0` | `pub fn parseoxF0(p: *Parser) Error!bool` |
| `parseox90_0xBF` | `pub fn parseox90_0xBF(p: *Parser) Error!bool` |
| `parseoxEE_oxEF` | `pub fn parseoxEE_oxEF(p: *Parser) Error!bool` |
| `parseoxED` | `pub fn parseoxED(p: *Parser) Error!bool` |
| `parseox80_ox9F` | `pub fn parseox80_ox9F(p: *Parser) Error!bool` |
| `parseoxE1_oxEC` | `pub fn parseoxE1_oxEC(p: *Parser) Error!bool` |
| `parseoxE0` | `pub fn parseoxE0(p: *Parser) Error!bool` |
| `parseoxA0_oxBF` | `pub fn parseoxA0_oxBF(p: *Parser) Error!bool` |
| `parseoxC2_oxDF` | `pub fn parseoxC2_oxDF(p: *Parser) Error!bool` |
| `parsemultibyte_utf8` | `pub fn parsemultibyte_utf8(p: *Parser) Error!bool` |
| `parsenon_control_ascii` | `pub fn parsenon_control_ascii(p: *Parser) Error!bool` |
| `parsenon_control_utf8` | `pub fn parsenon_control_utf8(p: *Parser) Error!bool` |
| `parsechar_char` | `pub fn parsechar_char(p: *Parser) Error!bool` |
| `parsestring_char` | `pub fn parsestring_char(p: *Parser) Error!bool` |
| `parsecontainer_doc_comment` | `pub fn parsecontainer_doc_comment(p: *Parser) Error!bool` |
| `parsedoc_comment` | `pub fn parsedoc_comment(p: *Parser) Error!bool` |
| `parseline_comment` | `pub fn parseline_comment(p: *Parser) Error!bool` |
| `parseline_string` | `pub fn parseline_string(p: *Parser) Error!bool` |
| `parsenewline` | `pub fn parsenewline(p: *Parser) Error!bool` |
| `parseskip` | `pub fn parseskip(p: *Parser) Error!bool` |
| `parseskip_require_newline` | `pub fn parseskip_require_newline(p: *Parser) Error!bool` |
| `parsepre_op_white` | `pub fn parsepre_op_white(p: *Parser) Error!bool` |
| `parsepost_op_white` | `pub fn parsepost_op_white(p: *Parser) Error!bool` |
| `parseCHAR_LITERAL` | `pub fn parseCHAR_LITERAL(p: *Parser) Error!bool` |
| `parsedigit` | `pub fn parsedigit(p: *Parser) Error!bool` |
| `parsedigit_int` | `pub fn parsedigit_int(p: *Parser) Error!bool` |
| `parsedigit_float` | `pub fn parsedigit_float(p: *Parser) Error!bool` |
| `parseNUMBERLITERAL` | `pub fn parseNUMBERLITERAL(p: *Parser) Error!bool` |
| `parsestring` | `pub fn parsestring(p: *Parser) Error!bool` |
| `parseSTRINGLITERALSINGLE` | `pub fn parseSTRINGLITERALSINGLE(p: *Parser) Error!bool` |
| `parseSTRINGLITERAL` | `pub fn parseSTRINGLITERAL(p: *Parser) Error!bool` |
| `parseIDENTIFIER` | `pub fn parseIDENTIFIER(p: *Parser) Error!bool` |
| `parseBUILTINIDENTIFIER` | `pub fn parseBUILTINIDENTIFIER(p: *Parser) Error!bool` |
| `parseAMPERSAND` | `pub fn parseAMPERSAND(p: *Parser) Error!bool` |
| `parseAMPERSANDEQUAL` | `pub fn parseAMPERSANDEQUAL(p: *Parser) Error!bool` |
| `parseASTERISK` | `pub fn parseASTERISK(p: *Parser) Error!bool` |
| `parseASTERISKEQUAL` | `pub fn parseASTERISKEQUAL(p: *Parser) Error!bool` |
| `parseASTERISKPERCENT` | `pub fn parseASTERISKPERCENT(p: *Parser) Error!bool` |
| `parseASTERISKPERCENTEQUAL` | `pub fn parseASTERISKPERCENTEQUAL(p: *Parser) Error!bool` |
| `parseASTERISKPIPE` | `pub fn parseASTERISKPIPE(p: *Parser) Error!bool` |
| `parseASTERISKPIPEEQUAL` | `pub fn parseASTERISKPIPEEQUAL(p: *Parser) Error!bool` |
| `parseCARET` | `pub fn parseCARET(p: *Parser) Error!bool` |
| `parseCARETEQUAL` | `pub fn parseCARETEQUAL(p: *Parser) Error!bool` |
| `parseCOLON` | `pub fn parseCOLON(p: *Parser) Error!bool` |
| `parseCOMMA` | `pub fn parseCOMMA(p: *Parser) Error!bool` |
| `parseDOT` | `pub fn parseDOT(p: *Parser) Error!bool` |
| `parseDOT2` | `pub fn parseDOT2(p: *Parser) Error!bool` |
| `parseDOT3` | `pub fn parseDOT3(p: *Parser) Error!bool` |
| `parseDOTASTERISK` | `pub fn parseDOTASTERISK(p: *Parser) Error!bool` |
| `parseEQUAL` | `pub fn parseEQUAL(p: *Parser) Error!bool` |
| `parseEQUALEQUAL` | `pub fn parseEQUALEQUAL(p: *Parser) Error!bool` |
| `parseEQUALRARROW` | `pub fn parseEQUALRARROW(p: *Parser) Error!bool` |
| `parseEXCLAMATIONMARK` | `pub fn parseEXCLAMATIONMARK(p: *Parser) Error!bool` |
| `parseEXCLAMATIONMARKEQUAL` | `pub fn parseEXCLAMATIONMARKEQUAL(p: *Parser) Error!bool` |
| `parseLARROW` | `pub fn parseLARROW(p: *Parser) Error!bool` |
| `parseLARROW2` | `pub fn parseLARROW2(p: *Parser) Error!bool` |
| `parseLARROW2EQUAL` | `pub fn parseLARROW2EQUAL(p: *Parser) Error!bool` |
| `parseLARROW2PIPE` | `pub fn parseLARROW2PIPE(p: *Parser) Error!bool` |
| `parseLARROW2PIPEEQUAL` | `pub fn parseLARROW2PIPEEQUAL(p: *Parser) Error!bool` |
| `parseLARROWEQUAL` | `pub fn parseLARROWEQUAL(p: *Parser) Error!bool` |
| `parseLBRACE` | `pub fn parseLBRACE(p: *Parser) Error!bool` |
| `parseLBRACKET` | `pub fn parseLBRACKET(p: *Parser) Error!bool` |
| `parseLPAREN` | `pub fn parseLPAREN(p: *Parser) Error!bool` |
| `parseMINUS` | `pub fn parseMINUS(p: *Parser) Error!bool` |
| `parseMINUSEQUAL` | `pub fn parseMINUSEQUAL(p: *Parser) Error!bool` |
| `parseMINUSPERCENT` | `pub fn parseMINUSPERCENT(p: *Parser) Error!bool` |
| `parseMINUSPERCENTEQUAL` | `pub fn parseMINUSPERCENTEQUAL(p: *Parser) Error!bool` |
| `parseMINUSPIPE` | `pub fn parseMINUSPIPE(p: *Parser) Error!bool` |
| `parseMINUSPIPEEQUAL` | `pub fn parseMINUSPIPEEQUAL(p: *Parser) Error!bool` |
| `parseMINUSRARROW` | `pub fn parseMINUSRARROW(p: *Parser) Error!bool` |
| `parsePERCENT` | `pub fn parsePERCENT(p: *Parser) Error!bool` |
| `parsePERCENTEQUAL` | `pub fn parsePERCENTEQUAL(p: *Parser) Error!bool` |
| `parsePIPE` | `pub fn parsePIPE(p: *Parser) Error!bool` |
| `parsePIPE2` | `pub fn parsePIPE2(p: *Parser) Error!bool` |
| `parsePIPEEQUAL` | `pub fn parsePIPEEQUAL(p: *Parser) Error!bool` |
| `parsePLUS` | `pub fn parsePLUS(p: *Parser) Error!bool` |
| `parsePLUS2` | `pub fn parsePLUS2(p: *Parser) Error!bool` |
| `parsePLUSEQUAL` | `pub fn parsePLUSEQUAL(p: *Parser) Error!bool` |
| `parsePLUSPERCENT` | `pub fn parsePLUSPERCENT(p: *Parser) Error!bool` |
| `parsePLUSPERCENTEQUAL` | `pub fn parsePLUSPERCENTEQUAL(p: *Parser) Error!bool` |
| `parsePLUSPIPE` | `pub fn parsePLUSPIPE(p: *Parser) Error!bool` |
| `parsePLUSPIPEEQUAL` | `pub fn parsePLUSPIPEEQUAL(p: *Parser) Error!bool` |
| `parseLETTERC` | `pub fn parseLETTERC(p: *Parser) Error!bool` |
| `parseQUESTIONMARK` | `pub fn parseQUESTIONMARK(p: *Parser) Error!bool` |
| `parseRARROW` | `pub fn parseRARROW(p: *Parser) Error!bool` |
| `parseRARROW2` | `pub fn parseRARROW2(p: *Parser) Error!bool` |
| `parseRARROW2EQUAL` | `pub fn parseRARROW2EQUAL(p: *Parser) Error!bool` |
| `parseRARROWEQUAL` | `pub fn parseRARROWEQUAL(p: *Parser) Error!bool` |
| `parseRBRACE` | `pub fn parseRBRACE(p: *Parser) Error!bool` |
| `parseRBRACKET` | `pub fn parseRBRACKET(p: *Parser) Error!bool` |
| `parseRPAREN` | `pub fn parseRPAREN(p: *Parser) Error!bool` |
| `parseSEMICOLON` | `pub fn parseSEMICOLON(p: *Parser) Error!bool` |
| `parseSLASH` | `pub fn parseSLASH(p: *Parser) Error!bool` |
| `parseSLASHEQUAL` | `pub fn parseSLASHEQUAL(p: *Parser) Error!bool` |
| `parseTILDE` | `pub fn parseTILDE(p: *Parser) Error!bool` |
| `parseend_of_word` | `pub fn parseend_of_word(p: *Parser) Error!bool` |
| `parseKEYWORD_addrspace` | `pub fn parseKEYWORD_addrspace(p: *Parser) Error!bool` |
| `parseKEYWORD_align` | `pub fn parseKEYWORD_align(p: *Parser) Error!bool` |
| `parseKEYWORD_allowzero` | `pub fn parseKEYWORD_allowzero(p: *Parser) Error!bool` |
| `parseKEYWORD_and` | `pub fn parseKEYWORD_and(p: *Parser) Error!bool` |
| `parseKEYWORD_anyframe` | `pub fn parseKEYWORD_anyframe(p: *Parser) Error!bool` |
| `parseKEYWORD_anytype` | `pub fn parseKEYWORD_anytype(p: *Parser) Error!bool` |
| `parseKEYWORD_asm` | `pub fn parseKEYWORD_asm(p: *Parser) Error!bool` |
| `parseKEYWORD_bitpack` | `pub fn parseKEYWORD_bitpack(p: *Parser) Error!bool` |
| `parseKEYWORD_break` | `pub fn parseKEYWORD_break(p: *Parser) Error!bool` |
| `parseKEYWORD_callconv` | `pub fn parseKEYWORD_callconv(p: *Parser) Error!bool` |
| `parseKEYWORD_catch` | `pub fn parseKEYWORD_catch(p: *Parser) Error!bool` |
| `parseKEYWORD_comptime` | `pub fn parseKEYWORD_comptime(p: *Parser) Error!bool` |
| `parseKEYWORD_const` | `pub fn parseKEYWORD_const(p: *Parser) Error!bool` |
| `parseKEYWORD_continue` | `pub fn parseKEYWORD_continue(p: *Parser) Error!bool` |
| `parseKEYWORD_defer` | `pub fn parseKEYWORD_defer(p: *Parser) Error!bool` |
| `parseKEYWORD_else` | `pub fn parseKEYWORD_else(p: *Parser) Error!bool` |
| `parseKEYWORD_enum` | `pub fn parseKEYWORD_enum(p: *Parser) Error!bool` |
| `parseKEYWORD_errdefer` | `pub fn parseKEYWORD_errdefer(p: *Parser) Error!bool` |
| `parseKEYWORD_error` | `pub fn parseKEYWORD_error(p: *Parser) Error!bool` |
| `parseKEYWORD_export` | `pub fn parseKEYWORD_export(p: *Parser) Error!bool` |
| `parseKEYWORD_extern` | `pub fn parseKEYWORD_extern(p: *Parser) Error!bool` |
| `parseKEYWORD_fn` | `pub fn parseKEYWORD_fn(p: *Parser) Error!bool` |
| `parseKEYWORD_for` | `pub fn parseKEYWORD_for(p: *Parser) Error!bool` |
| `parseKEYWORD_if` | `pub fn parseKEYWORD_if(p: *Parser) Error!bool` |
| `parseKEYWORD_inline` | `pub fn parseKEYWORD_inline(p: *Parser) Error!bool` |
| `parseKEYWORD_noalias` | `pub fn parseKEYWORD_noalias(p: *Parser) Error!bool` |
| `parseKEYWORD_nosuspend` | `pub fn parseKEYWORD_nosuspend(p: *Parser) Error!bool` |
| `parseKEYWORD_noinline` | `pub fn parseKEYWORD_noinline(p: *Parser) Error!bool` |
| `parseKEYWORD_opaque` | `pub fn parseKEYWORD_opaque(p: *Parser) Error!bool` |
| `parseKEYWORD_or` | `pub fn parseKEYWORD_or(p: *Parser) Error!bool` |
| `parseKEYWORD_orelse` | `pub fn parseKEYWORD_orelse(p: *Parser) Error!bool` |
| `parseKEYWORD_pub` | `pub fn parseKEYWORD_pub(p: *Parser) Error!bool` |
| `parseKEYWORD_resume` | `pub fn parseKEYWORD_resume(p: *Parser) Error!bool` |
| `parseKEYWORD_return` | `pub fn parseKEYWORD_return(p: *Parser) Error!bool` |
| `parseKEYWORD_linksection` | `pub fn parseKEYWORD_linksection(p: *Parser) Error!bool` |
| `parseKEYWORD_struct` | `pub fn parseKEYWORD_struct(p: *Parser) Error!bool` |
| `parseKEYWORD_suspend` | `pub fn parseKEYWORD_suspend(p: *Parser) Error!bool` |
| `parseKEYWORD_switch` | `pub fn parseKEYWORD_switch(p: *Parser) Error!bool` |
| `parseKEYWORD_test` | `pub fn parseKEYWORD_test(p: *Parser) Error!bool` |
| `parseKEYWORD_threadlocal` | `pub fn parseKEYWORD_threadlocal(p: *Parser) Error!bool` |
| `parseKEYWORD_try` | `pub fn parseKEYWORD_try(p: *Parser) Error!bool` |
| `parseKEYWORD_union` | `pub fn parseKEYWORD_union(p: *Parser) Error!bool` |
| `parseKEYWORD_unreachable` | `pub fn parseKEYWORD_unreachable(p: *Parser) Error!bool` |
| `parseKEYWORD_var` | `pub fn parseKEYWORD_var(p: *Parser) Error!bool` |
| `parseKEYWORD_volatile` | `pub fn parseKEYWORD_volatile(p: *Parser) Error!bool` |
| `parseKEYWORD_while` | `pub fn parseKEYWORD_while(p: *Parser) Error!bool` |
| `parsekeyword` | `pub fn parsekeyword(p: *Parser) Error!bool` |

## zig / PkgConfig

| Function | Signature |
|----------|-----------|
| `init` | `pub fn init(arena: Allocator, stdout: []const u8, diagnostic: ?*Diagnostic) InitError!PkgConfig` |
| `find` | `pub fn find(pc: *const PkgConfig, lib_name: []const u8) ?usize` |
| `exe` | `pub fn exe(environ_map: *const std.process.Environ.Map) []const u8` |
| `parse` | `pub fn parse(arena: Allocator, stdout: []const u8) ParseError!Parsed` |

## zig / primitives

| Function | Signature |
|----------|-----------|
| `isPrimitive` | `pub fn isPrimitive(name: []const u8) bool` |

## zig / Server

| Function | Signature |
|----------|-----------|
| `receiveMessage` | `pub fn receiveMessage(s: *Server) !InMessage.Header` |
| `receiveBody_u8` | `pub fn receiveBody_u8(s: *Server) !u8` |
| `receiveBody_u32` | `pub fn receiveBody_u32(s: *Server) !u32` |
| `receiveBody_u64` | `pub fn receiveBody_u64(s: *Server) !u64` |
| `serveStringMessage` | `pub fn serveStringMessage(s: *Server, tag: OutMessage.Tag, msg: []const u8) !void` |
| `serveMessageHeader` | `pub fn serveMessageHeader(s: *const Server, header: OutMessage.Header) !void` |
| `serveBodylessMessage` | `pub fn serveBodylessMessage(s: *const Server, tag: OutMessage.Tag) Writer.Error!void` |
| `serveU32Message` | `pub fn serveU32Message(s: *const Server, tag: OutMessage.Tag, int: u32) !void` |
| `serveU64Message` | `pub fn serveU64Message(s: *const Server, tag: OutMessage.Tag, int: u64) !void` |
| `serveCoverageIdMessage` | `pub fn serveCoverageIdMessage(s: *const Server, id: u64, runs: u64, unique: u64, cov: u64) !void` |
| `serveBroadcastFuzzInputMessage` | `pub fn serveBroadcastFuzzInputMessage(s: *const Server, test_i: u32, bytes: []const u8) !void` |
| `serveEmitDigest` | `pub fn serveEmitDigest( s: *Server, digest: *const [Cache.bin_digest_len]u8, header: OutMessage.EmitDigest, ) !void` |
| `serveTestResults` | `pub fn serveTestResults(s: *Server, msg: OutMessage.TestResults) !void` |
| `serveErrorBundle` | `pub fn serveErrorBundle(s: *Server, tag: Message.Tag, error_bundle: std.zig.ErrorBundle) !void` |
| `allocErrorBundle` | `pub fn allocErrorBundle(gpa: Allocator, body: []const u8) error` |
| `serveTestMetadata` | `pub fn serveTestMetadata(s: *Server, test_metadata: TestMetadata) !void` |
| `serveConfig` | `pub fn serveConfig(s: *Server, config: OutMessage.Config, root_name: []const u8) !void` |

## zig / string_literal

| Function | Signature |
|----------|-----------|
| `fmt` | `pub fn fmt(self: @This(), raw_string: []const u8) std.fmt.Alt(FormatMessage, formatMessage)` |
| `offset` | `pub fn offset(err: Error) usize` |
| `parseCharLiteral` | `pub fn parseCharLiteral(slice: []const u8) ParsedCharLiteral` |
| `parseEscapeSequence` | `pub fn parseEscapeSequence(slice: []const u8, offset: *usize) ParsedCharLiteral` |
| `parseWrite` | `pub fn parseWrite(writer: *Writer, bytes: []const u8) Writer.Error!Result` |
| `parseAlloc` | `pub fn parseAlloc(allocator: std.mem.Allocator, bytes: []const u8) ParseError![]u8` |

## zig / system

| Function | Signature |
|----------|-----------|
| `getExternalExecutor` | `pub fn getExternalExecutor(io: Io, candidate: *const std.Target, options: GetExternalExecutorOptions) Executor` |
| `format` | `pub fn format(diag: InvalidQuery, w: *Io.Writer) Io.Writer.Error!void` |
| `format` | `pub fn format(diag: OsVersion, w: *Io.Writer) Io.Writer.Error!void` |
| `format` | `pub fn format(diag: DynamicLinker, w: *Io.Writer) Io.Writer.Error!void` |
| `format` | `pub fn format(diag: LibcVersion, w: *Io.Writer) Io.Writer.Error!void` |
| `format` | `pub fn format(diag: AndroidApiLevel, w: *Io.Writer) Io.Writer.Error!void` |
| `isEmpty` | `pub fn isEmpty(self: *const ResolveTargetDiagnostics) bool` |
| `fmt` | `pub fn fmt( self: *const ResolveTargetDiagnostics, query: *const Target.Query, err: ?ResolveTargetError, ) Formatter` |
| `format` | `pub fn format(self: *const @This(), w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `log` | `pub fn log( self: *const ResolveTargetDiagnostics, query: *const Target.Query, ) void` |
| `fatal` | `pub fn fatal( self: *const ResolveTargetDiagnostics, query: *const Target.Query, err: ResolveTargetError, ) noreturn` |
| `resolveTargetQuery` | `pub fn resolveTargetQuery( io: Io, /// Used to allocate memory for `diags` data. arena: mem.Allocator, query: Target.Query, diags: *ResolveTargetDiagnostics, ) ResolveTargetError!Target` |

## zig / system / android

| Function | Signature |
|----------|-----------|
| `detectApiLevel` | `pub fn detectApiLevel( io: std.Io, arena: std.mem.Allocator, diags: *std.zig.system.ResolveTargetDiagnostics, ) std.zig.system.ResolveTargetError!?u32` |

## zig / system / arm

| Function | Signature |
|----------|-----------|
| `isKnown` | `pub fn isKnown(core: CoreInfo, is_64bit: bool) ?*const Target.Cpu.Model` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(arch: Target.Cpu.Arch, registers: [12]u64) Target.Cpu` |
| `detectFeatures` | `pub fn detectFeatures(arch: Target.Cpu.Arch, model: *const Target.Cpu.Model, registers: [11]u64) Target.Cpu` |

## zig / system / darwin

| Function | Signature |
|----------|-----------|
| `isSdkInstalled` | `pub fn isSdkInstalled(gpa: Allocator, io: Io) bool` |
| `getSdk` | `pub fn getSdk(gpa: Allocator, io: Io, target: *const Target) ?[]const u8` |

## zig / system / darwin / macos

| Function | Signature |
|----------|-----------|
| `detectVersion` | `pub fn detectVersion( io: Io, diags: *std.zig.system.ResolveTargetDiagnostics, ) std.zig.system.ResolveTargetError!?std.SemanticVersion` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures() ?Target.Cpu` |

## zig / system / freebsd

| Function | Signature |
|----------|-----------|
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures() ?std.Target.Cpu` |

## zig / system / glibc

| Function | Signature |
|----------|-----------|
| `verFromLinkName` | `pub fn verFromLinkName( link_name: []const u8, prefix: []const u8, ) error` |
| `verFromRPath` | `pub fn verFromRPath(io: std.Io, rpath: []const u8) VerError!std.SemanticVersion` |
| `verFromSoPath` | `pub fn verFromSoPath(io: std.Io, dir: std.Io.Dir, sub_path: []const u8) VerError!std.SemanticVersion` |
| `verFromSoFile` | `pub fn verFromSoFile(file_reader: *std.Io.File.Reader) !std.SemanticVersion` |

## zig / system / linux

| Function | Signature |
|----------|-----------|
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(io: Io, arch: Target.Cpu.Arch) ?Target.Cpu` |
| `detectCpu` | `pub fn detectCpu(io: Io, arch: Target.Cpu.Arch) ?*const Target.Cpu.Model` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(io: Io, arch: Target.Cpu.Arch) ?Target.Cpu` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(io: Io, arch: Target.Cpu.Arch) ?Target.Cpu` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(io: Io, arch: Target.Cpu.Arch) ?Target.Cpu` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(io: Io, arch: Target.Cpu.Arch) ?Target.Cpu` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(io: Io, arch: Target.Cpu.Arch) ?Target.Cpu` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(io: Io, arch: Target.Cpu.Arch) ?Target.Cpu` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(io: Io, arch: Target.Cpu.Arch) ?Target.Cpu` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(io: Io, arch: Target.Cpu.Arch) ?Target.Cpu` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(io: Io) ?Target.Cpu` |

## zig / system / loongarch

| Function | Signature |
|----------|-----------|
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(arch: std.Target.Cpu.Arch) ?std.Target.Cpu` |

## zig / system / musl

| Function | Signature |
|----------|-----------|
| `detectVersion` | `pub fn detectVersion( io: std.Io, arena: std.mem.Allocator, dynamic_linker: []const u8, diags: *std.zig.system.ResolveTargetDiagnostics, ) std.zig.system.ResolveTargetError!?std.SemanticVersion` |

## zig / system / NativePaths

| Function | Signature |
|----------|-----------|
| `detect` | `pub fn detect( arena: Allocator, io: Io, native_target: *const std.Target, environ_map: *const process.Environ.Map, ) !NativePaths` |
| `addIncludeDir` | `pub fn addIncludeDir(self: *NativePaths, s: []const u8) !void` |
| `addIncludeDirFmt` | `pub fn addIncludeDirFmt(self: *NativePaths, comptime fmt: []const u8, args: anytype) !void` |
| `addLibDir` | `pub fn addLibDir(self: *NativePaths, s: []const u8) !void` |
| `addLibDirFmt` | `pub fn addLibDirFmt(self: *NativePaths, comptime fmt: []const u8, args: anytype) !void` |
| `addWarning` | `pub fn addWarning(self: *NativePaths, s: []const u8) !void` |
| `addFrameworkDir` | `pub fn addFrameworkDir(self: *NativePaths, s: []const u8) !void` |
| `addFrameworkDirFmt` | `pub fn addFrameworkDirFmt(self: *NativePaths, comptime fmt: []const u8, args: anytype) !void` |
| `addWarningFmt` | `pub fn addWarningFmt(self: *NativePaths, comptime fmt: []const u8, args: anytype) !void` |
| `addRPath` | `pub fn addRPath(self: *NativePaths, s: []const u8) !void` |

## zig / system / netbsd

| Function | Signature |
|----------|-----------|
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures() ?std.Target.Cpu` |

## zig / system / openbsd

| Function | Signature |
|----------|-----------|
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures() ?std.Target.Cpu` |

## zig / system / windows

| Function | Signature |
|----------|-----------|
| `detectRuntimeVersion` | `pub fn detectRuntimeVersion() WindowsVersion` |
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures() ?Target.Cpu` |

## zig / system / x86

| Function | Signature |
|----------|-----------|
| `detectCpuAndFeatures` | `pub fn detectCpuAndFeatures(arch: Target.Cpu.Arch) Target.Cpu` |

## zig / target

| Function | Signature |
|----------|-----------|
| `canBuildLibC` | `pub fn canBuildLibC(target: *const std.Target) bool` |
| `hurdTuple` | `pub fn hurdTuple( allocator: Allocator, arch: std.Target.Cpu.Arch, abi: std.Target.Abi, ) ![]u8` |
| `linuxTriple` | `pub fn linuxTriple( allocator: Allocator, arch: std.Target.Cpu.Arch, os_tag: std.Target.Os.Tag, abi: std.Target.Abi, ) ![]u8` |
| `glibcRuntimeTriple` | `pub fn glibcRuntimeTriple( allocator: Allocator, arch: std.Target.Cpu.Arch, os: std.Target.Os.Tag, abi: std.Target.Abi, ) Allocator.Error![]const u8` |
| `muslRuntimeTriple` | `pub fn muslRuntimeTriple( allocator: Allocator, arch: std.Target.Cpu.Arch, abi: std.Target.Abi, ) Allocator.Error![]const u8` |
| `multiarchTriple` | `pub fn multiarchTriple(allocator: Allocator, target: *const std.Target) !?[]u8` |
| `osArchName` | `pub fn osArchName(target: *const std.Target) [:0]const u8` |
| `muslArchName` | `pub fn muslArchName(arch: std.Target.Cpu.Arch, abi: std.Target.Abi) [:0]const u8` |
| `muslArchNameHeaders` | `pub fn muslArchNameHeaders(arch: std.Target.Cpu.Arch) [:0]const u8` |
| `muslAbiNameHeaders` | `pub fn muslAbiNameHeaders(abi: std.Target.Abi) [:0]const u8` |
| `glibcArchNameHeaders` | `pub fn glibcArchNameHeaders(arch: std.Target.Cpu.Arch) [:0]const u8` |
| `glibcAbiNameHeaders` | `pub fn glibcAbiNameHeaders(abi: std.Target.Abi) [:0]const u8` |
| `freebsdArchNameHeaders` | `pub fn freebsdArchNameHeaders(arch: std.Target.Cpu.Arch) [:0]const u8` |
| `freebsdAbiNameHeaders` | `pub fn freebsdAbiNameHeaders(abi: std.Target.Abi) [:0]const u8` |
| `netbsdArchNameHeaders` | `pub fn netbsdArchNameHeaders(arch: std.Target.Cpu.Arch) [:0]const u8` |
| `netbsdAbiNameHeaders` | `pub fn netbsdAbiNameHeaders(abi: std.Target.Abi) [:0]const u8` |
| `openbsdArchNameHeaders` | `pub fn openbsdArchNameHeaders(arch: std.Target.Cpu.Arch) [:0]const u8` |
| `openbsdAbiNameHeaders` | `pub fn openbsdAbiNameHeaders(abi: std.Target.Abi) [:0]const u8` |
| `isLibCLibName` | `pub fn isLibCLibName(target: *const std.Target, name: []const u8) bool` |
| `isLibCxxLibName` | `pub fn isLibCxxLibName(target: *const std.Target, name: []const u8) bool` |
| `intByteSize` | `pub fn intByteSize(target: *const std.Target, bits: u16) u16` |
| `intAlignment` | `pub fn intAlignment(target: *const std.Target, bits: u16) u16` |
| `compilerRtFloatAbi` | `pub fn compilerRtFloatAbi(target: *const std.Target, bits: u16) enum` |
| `isNative` | `pub fn isNative(query: *const std.Target.Query, target: *const std.Target, host: *const std.Target) bool` |

## zig / tokenizer

| Function | Signature |
|----------|-----------|
| `getKeyword` | `pub fn getKeyword(bytes: []const u8) ?Tag` |
| `lexeme` | `pub fn lexeme(tag: Tag) ?[]const u8` |
| `symbol` | `pub fn symbol(tag: Tag) []const u8` |
| `dump` | `pub fn dump(self: *Tokenizer, token: *const Token) void` |
| `init` | `pub fn init(buffer: [:0]const u8) Tokenizer` |
| `next` | `pub fn next(self: *Tokenizer) Token` |

## zig / TokenSmith

| Function | Signature |
|----------|-----------|
| `gen` | `pub fn gen(smith: *Smith) TokenSmith` |
| `source` | `pub fn source(t: *TokenSmith) [:0]u8` |
| `list` | `pub fn list(t: *TokenSmith) TokenList.Slice` |

## zig / WindowsSdk

| Function | Signature |
|----------|-----------|
| `find` | `pub fn find( gpa: Allocator, io: Io, arch: std.Target.Cpu.Arch, environ_map: *const Environ.Map, ) error` |
| `free` | `pub fn free(sdk: WindowsSdk, gpa: Allocator) void` |
| `lessThan` | `pub fn lessThan(context: @This(), lhs: usize, rhs: usize) bool` |
| `swap` | `pub fn swap(context: @This(), lhs: usize, rhs: usize) void` |
| `deinit` | `pub fn deinit(self: Registry) void` |
| `find` | `pub fn find( gpa: Allocator, io: Io, registry: *Registry, arch: std.Target.Cpu.Arch, environ_map: *const Environ.Map, ) error` |

## zig / Zir

| Function | Signature |
|----------|-----------|
| `extraData` | `pub fn extraData(code: Zir, comptime T: type, index: usize) ExtraData(T)` |
| `nullTerminatedString` | `pub fn nullTerminatedString(code: Zir, index: NullTerminatedString) [:0]const u8` |
| `refSlice` | `pub fn refSlice(code: Zir, start: usize, len: usize) []Inst.Ref` |
| `bodySlice` | `pub fn bodySlice(zir: Zir, start: usize, len: usize) []Inst.Index` |
| `hasCompileErrors` | `pub fn hasCompileErrors(code: Zir) bool` |
| `loweringFailed` | `pub fn loweringFailed(code: Zir) bool` |
| `deinit` | `pub fn deinit(code: *Zir, gpa: Allocator) void` |
| `isNoReturn` | `pub fn isNoReturn(tag: Tag) bool` |
| `isAlwaysVoid` | `pub fn isAlwaysVoid(tag: Tag, data: Data) bool` |
| `toRef` | `pub fn toRef(i: Index) Inst.Ref` |
| `toOptional` | `pub fn toOptional(i: Index) OptionalIndex` |
| `unwrap` | `pub fn unwrap(oi: OptionalIndex) ?Index` |
| `toIndex` | `pub fn toIndex(inst: Ref) ?Index` |
| `toIndexAllowNone` | `pub fn toIndexAllowNone(inst: Ref) ?Index` |
| `get` | `pub fn get(self: @This(), code: Zir) []const u8` |
| `get` | `pub fn get(self: @This(), code: Zir) [:0]const u8` |
| `getStr` | `pub fn getStr(self: @This(), zir: Zir) [:0]const u8` |
| `hasName` | `pub fn hasName(id: Id) bool` |
| `hasLibName` | `pub fn hasLibName(id: Id) bool` |
| `hasTypeBody` | `pub fn hasTypeBody(id: Id) bool` |
| `hasValueBody` | `pub fn hasValueBody(id: Id) bool` |
| `hasSpecialBodies` | `pub fn hasSpecialBodies(id: Id) bool` |
| `linkage` | `pub fn linkage(id: Id) Declaration.Unwrapped.Linkage` |
| `kind` | `pub fn kind(id: Id) Declaration.Unwrapped.Kind` |
| `isPub` | `pub fn isPub(id: Id) bool` |
| `isThreadlocal` | `pub fn isThreadlocal(id: Id) bool` |
| `isNamedTest` | `pub fn isNamedTest(name: Name, zir: Zir) bool` |
| `toString` | `pub fn toString(name: Name, zir: Zir) ?NullTerminatedString` |
| `getBodies` | `pub fn getBodies(declaration: Declaration, extra_end: u32, zir: Zir) Bodies` |
| `wrap` | `pub fn wrap(unwrapped: ItemInfo.Unwrapped) ItemInfo` |
| `unwrap` | `pub fn unwrap(item_info: ItemInfo) ItemInfo.Unwrapped` |
| `bodyLen` | `pub fn bodyLen(item_info: ItemInfo) ?u32` |
| `wrap` | `pub fn wrap(cap: Unwrapped) Capture` |
| `unwrap` | `pub fn unwrap(cap: Capture) Unwrapped` |
| `needResultTypeBuiltinName` | `pub inline fn needResultTypeBuiltinName(flags: FullPtrCastFlags) []const u8` |
| `hasArgType` | `pub fn hasArgType(k: Kind) bool` |
| `layout` | `pub fn layout(k: Kind) std.lang.Type.ContainerLayout` |
| `get` | `pub fn get(self: Float128) f128` |
| `notesLen` | `pub fn notesLen(item: Item, zir: Zir) u32` |
| `clear` | `pub fn clear(contents: *DeclContents) void` |
| `deinit` | `pub fn deinit(contents: *DeclContents, gpa: Allocator) void` |
| `findTrackable` | `pub fn findTrackable(zir: Zir, gpa: Allocator, contents: *DeclContents, decl_inst: Zir.Inst.Index) !void` |
| `findTrackableFields` | `pub fn findTrackableFields( zir: *const Zir, gpa: Allocator, contents: *DeclContents, type_decl_inst: Zir.Inst.Index, ) Allocator.Error!void` |
| `getParamBody` | `pub fn getParamBody(zir: Zir, fn_inst: Inst.Index) []const Zir.Inst.Index` |
| `getParamName` | `pub fn getParamName(zir: Zir, param_inst: Inst.Index) ?NullTerminatedString` |
| `getFnInfo` | `pub fn getFnInfo(zir: Zir, fn_inst: Inst.Index) FnInfo` |
| `getDeclaration` | `pub fn getDeclaration(zir: Zir, inst: Zir.Inst.Index) Inst.Declaration.Unwrapped` |
| `getAssociatedSrcHash` | `pub fn getAssociatedSrcHash(zir: Zir, inst: Zir.Inst.Index) ?std.zig.SrcHash` |
| `getSwitchBlock` | `pub fn getSwitchBlock(zir: *const Zir, switch_inst: Inst.Index) UnwrappedSwitchBlock` |
| `anyRanges` | `pub fn anyRanges(unwrapped: *const UnwrappedSwitchBlock) bool` |
| `scalarCasesLen` | `pub fn scalarCasesLen(unwrapped: *const UnwrappedSwitchBlock) u32` |
| `multiCasesLen` | `pub fn multiCasesLen(unwrapped: *const UnwrappedSwitchBlock) u32` |
| `totalItemsLen` | `pub fn totalItemsLen(unwrapped: *const UnwrappedSwitchBlock) u32` |
| `next` | `pub fn next(it: *Iterator) ?Case` |
| `iterateCases` | `pub fn iterateCases(unwrapped: UnwrappedSwitchBlock) Case.Iterator` |
| `assertTrackable` | `pub fn assertTrackable(zir: Zir, inst_idx: Zir.Inst.Index) void` |
| `typeDecls` | `pub fn typeDecls(zir: Zir, type_decl: Inst.Index) []const Zir.Inst.Index` |
| `getStructDecl` | `pub fn getStructDecl(zir: *const Zir, struct_decl: Inst.Index) UnwrappedStructDecl` |
| `iterateFields` | `pub fn iterateFields(struct_decl: UnwrappedStructDecl) FieldIterator` |
| `next` | `pub fn next(it: *FieldIterator) ?Field` |
| `getUnionDecl` | `pub fn getUnionDecl(zir: *const Zir, union_decl: Inst.Index) UnwrappedUnionDecl` |
| `iterateFields` | `pub fn iterateFields(union_decl: UnwrappedUnionDecl) FieldIterator` |
| `next` | `pub fn next(it: *FieldIterator) ?Field` |
| `getEnumDecl` | `pub fn getEnumDecl(zir: *const Zir, enum_decl: Inst.Index) UnwrappedEnumDecl` |
| `iterateFields` | `pub fn iterateFields(enum_decl: UnwrappedEnumDecl) FieldIterator` |
| `next` | `pub fn next(it: *FieldIterator) ?Field` |
| `getOpaqueDecl` | `pub fn getOpaqueDecl(zir: *const Zir, opaque_decl: Inst.Index) UnwrappedOpaqueDecl` |

## zig / Zoir

| Function | Signature |
|----------|-----------|
| `hasCompileErrors` | `pub fn hasCompileErrors(zoir: *const Zoir) bool` |
| `deinit` | `pub fn deinit(zoir: *const Zoir, gpa: Allocator) void` |
| `get` | `pub fn get(idx: Index, zoir: *const Zoir) Node` |
| `getAstNode` | `pub fn getAstNode(idx: Index, zoir: *const Zoir) std.zig.Ast.Node.Index` |
| `at` | `pub fn at(r: Range, i: u32) Index` |
| `get` | `pub fn get(nts: NullTerminatedString, zoir: *const Zoir) [:0]const u8` |
| `getNotes` | `pub fn getNotes(err: CompileError, zoir: *const Zoir) []const Note` |

## zig / ZonGen

| Function | Signature |
|----------|-----------|
| `generate` | `pub fn generate(gpa: Allocator, tree: Ast, options: Options) Allocator.Error!Zoir` |
| `strLitSizeHint` | `pub fn strLitSizeHint(tree: *const Ast, node: Ast.Node.Index) usize` |
| `parseStrLit` | `pub fn parseStrLit( tree: *const Ast, node: Ast.Node.Index, writer: *Writer, ) Writer.Error!std.zig.string_literal.Result` |

## zip

| Function | Signature |
|----------|-----------|
| `need_zip64` | `pub fn need_zip64(self: EndRecord) bool` |
| `findBuffer` | `pub fn findBuffer(buffer: []const u8) FindBufferError!EndRecord` |
| `findFile` | `pub fn findFile(fr: *File.Reader) FindFileError!EndRecord` |
| `init` | `pub fn init(input: *File.Reader) !Iterator` |
| `next` | `pub fn next(self: *Iterator) !?Entry` |
| `getFilename` | `pub fn getFilename(self: Entry, stream: *File.Reader, filename_buf: []u8, options: ExtractOptions) ![]u8` |
| `extractTo` | `pub fn extractTo(self: Entry, stream: *File.Reader, w: *Writer) !void` |
| `extract` | `pub fn extract( self: Entry, stream: *File.Reader, options: ExtractOptions, filename_buf: []u8, dest: Io.Dir, ) !void` |
| `deinit` | `pub fn deinit(self: *Diagnostics) void` |
| `nextFilename` | `pub fn nextFilename(self: *Diagnostics, name: []const u8) error` |
| `extract` | `pub fn extract(dest: Io.Dir, fr: *File.Reader, options: ExtractOptions) !void` |

## zon

| Function | Signature |
|----------|-----------|
| `fmt` | `pub fn fmt(value: anytype, options: stringify.SerializeOptions) Formatter(@TypeOf(value))` |
| `Formatter` | `pub fn Formatter(comptime T: type) type` |
| `format` | `pub fn format(self: @This(), writer: *std.Io.Writer) std.Io.Writer.Error!void` |

## zon / parse

| Function | Signature |
|----------|-----------|
| `log` | `pub fn log(self: *const Diagnostics, path: []const u8) void` |
| `fatal` | `pub fn fatal(self: *const Diagnostics, path: []const u8) noreturn` |
| `fmt` | `pub fn fmt(self: *const Diagnostics, path: []const u8) Formatter` |
| `format` | `pub fn format(self: *const @This(), w: *std.Io.Writer) std.Io.Writer.Error!void` |
| `fromSlice` | `pub fn fromSlice(T: type, options: Options) error` |
| `fromSliceNoAlloc` | `pub fn fromSliceNoAlloc(T: type, options: Options) error` |
| `updateFromSlice` | `pub fn updateFromSlice( T: type, value: *T, options: Options, ) error` |
| `updateFromSliceNoAlloc` | `pub fn updateFromSliceNoAlloc( T: type, value: *T, options: Options, ) error` |
| `fromZoir` | `pub fn fromZoir(T: type, options: FromZoirOptions) error` |
| `fromZoirNoAlloc` | `pub fn fromZoirNoAlloc(T: type, options: FromZoirOptions) error` |
| `updateFromZoir` | `pub fn updateFromZoir( T: type, value: *T, options: FromZoirOptions, ) error` |
| `updateFromZoirNoAlloc` | `pub fn updateFromZoirNoAlloc( T: type, value: *T, options: FromZoirOptions, ) error` |

## zon / Serializer

| Function | Signature |
|----------|-----------|
| `value` | `pub fn value(self: *Serializer, val: anytype, options: ValueOptions) Error!void` |
| `valueMaxDepth` | `pub fn valueMaxDepth(self: *Serializer, val: anytype, options: ValueOptions, depth: usize) DepthError!void` |
| `valueArbitraryDepth` | `pub fn valueArbitraryDepth(self: *Serializer, val: anytype, options: ValueOptions) Error!void` |
| `int` | `pub fn int(self: *Serializer, val: anytype) Error!void` |
| `float` | `pub fn float(self: *Serializer, val: anytype) Error!void` |
| `ident` | `pub fn ident(self: *Serializer, name: []const u8) Error!void` |
| `codePoint` | `pub fn codePoint( self: *Serializer, val: u21, options: CodePointOptions, ) CodePointError!void` |
| `tuple` | `pub fn tuple(self: *Serializer, val: anytype, options: ValueOptions) Error!void` |
| `tupleMaxDepth` | `pub fn tupleMaxDepth( self: *Serializer, val: anytype, options: ValueOptions, depth: usize, ) DepthError!void` |
| `tupleArbitraryDepth` | `pub fn tupleArbitraryDepth( self: *Serializer, val: anytype, options: ValueOptions, ) Error!void` |
| `string` | `pub fn string(self: *Serializer, val: []const u8, options: StringOptions) Writer.Error!void` |
| `multilineString` | `pub fn multilineString( self: *Serializer, val: []const u8, options: MultilineStringOptions, ) MultilineStringError!void` |
| `beginStruct` | `pub fn beginStruct(self: *Serializer, options: ContainerOptions) Error!Struct` |
| `beginTuple` | `pub fn beginTuple(self: *Serializer, options: ContainerOptions) Error!Tuple` |
| `end` | `pub fn end(self: *Tuple) Error!void` |
| `field` | `pub fn field( self: *Tuple, val: anytype, options: ValueOptions, ) Error!void` |
| `fieldMaxDepth` | `pub fn fieldMaxDepth( self: *Tuple, val: anytype, options: ValueOptions, depth: usize, ) DepthError!void` |
| `fieldArbitraryDepth` | `pub fn fieldArbitraryDepth( self: *Tuple, val: anytype, options: ValueOptions, ) Error!void` |
| `beginStructField` | `pub fn beginStructField( self: *Tuple, options: ContainerOptions, ) Error!Struct` |
| `beginTupleField` | `pub fn beginTupleField( self: *Tuple, options: ContainerOptions, ) Error!Tuple` |
| `fieldPrefix` | `pub fn fieldPrefix(self: *Tuple) Error!void` |
| `end` | `pub fn end(self: *Struct) Error!void` |
| `field` | `pub fn field( self: *Struct, name: []const u8, val: anytype, options: ValueOptions, ) Error!void` |
| `fieldMaxDepth` | `pub fn fieldMaxDepth( self: *Struct, name: []const u8, val: anytype, options: ValueOptions, depth: usize, ) DepthError!void` |
| `fieldArbitraryDepth` | `pub fn fieldArbitraryDepth( self: *Struct, name: []const u8, val: anytype, options: ValueOptions, ) Error!void` |
| `beginStructField` | `pub fn beginStructField( self: *Struct, name: []const u8, options: ContainerOptions, ) Error!Struct` |
| `beginTupleField` | `pub fn beginTupleField( self: *Struct, name: []const u8, options: ContainerOptions, ) Error!Tuple` |
| `fieldPrefix` | `pub fn fieldPrefix(self: *Struct, name: []const u8) Error!void` |

## zon / stringify

| Function | Signature |
|----------|-----------|
| `serialize` | `pub fn serialize(val: anytype, options: SerializeOptions, writer: *Writer) Writer.Error!void` |
| `serializeMaxDepth` | `pub fn serializeMaxDepth( val: anytype, options: SerializeOptions, writer: *Writer, depth: usize, ) Serializer.DepthError!void` |
| `serializeArbitraryDepth` | `pub fn serializeArbitraryDepth( val: anytype, options: SerializeOptions, writer: *Writer, ) Serializer.Error!void` |
