# Zig 0.14.0 — Release Overview

## Release Facts

| Field | Value |
|-------|-------|
| Version | 0.14.0 |
| Release Date | 2025-03-05 |
| Headline | Modules in std.Build, DebugAllocator, decl literals, ZON |

## Highlights

- Build system modules: `b.createModule`, `b.addLibrary`, `.root_module`.
- `build.zig.zon`: `.name` is an enum literal and `.fingerprint` is required;
  `.minimum_zig_version` is supported.
- Decl literals, labeled switch, `@branchHint` (replaces `@setCold`),
  `@FieldType`; anonymous struct types removed and tuples unified.
- `std.heap.DebugAllocator` (GPA alias/config kept) and `std.heap.SmpAllocator`.
- `std.zon` parsing/serialization and `std.crypto.tls`.
- Runtime page size support; new panic interface; `std.debug` stack APIs.
- `@ptrCast` may change slice length; packed struct equality/atomics.
- LLVM 19, musl 1.2.5, glibc 2.41.

## Links

- [0.14.0 Release Notes](https://ziglang.org/download/0.14.0/release-notes.html)
