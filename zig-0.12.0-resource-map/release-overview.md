# Zig 0.12.0 — Release Overview

## Release Facts

| Field | Value |
|-------|-------|
| Version | 0.12.0 |
| Release Date | 2024-04-20 |
| Headline | Build-system system integration, std.posix, new HTTP |

## Highlights

- `b.path()` added; `LazyPath.relative` deprecated.
- System package mode and optional system library integration.
- Lazy dependencies (`lazy = true`) in `build.zig.zon`.
- `std.os` renamed to `std.posix`.
- `std.builtin` enums (`AtomicOrder`, `ContainerLayout`, `Endian`, `FloatMode`,
  `GlobalLinkage`, `LinkMode`) use snake_case fields.
- `std_options` is an instance of `std.Options`.
- `std.http` reworked; `std.http.Headers` removed.
- Ryu floating-point formatting; `std.posix` APIs gain type safety.
- LLVM 17, musl 1.2.4, glibc 2.38.

## Links

- [0.12.0 Release Notes](https://ziglang.org/download/0.12.0/release-notes.html)
