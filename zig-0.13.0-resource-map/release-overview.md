# Zig 0.13.0 — Release Overview

## Release Facts

| Field | Value |
|-------|-------|
| Version | 0.13.0 |
| Release Date | 2024-06-07 |
| Headline | std.zip, StaticStringMap, process.Child rename, LLVM 18 |

## Highlights

- `std.ChildProcess` renamed to `std.process.Child`.
- `ComptimeStringMap` renamed to `std.StaticStringMap`.
- New `std.zip` module and ZIP-based packages in `build.zig.zon`.
- `zig-cache` renamed to `.zig-cache`.
- `PriorityQueue` stores capacity instead of length.
- `std.hash.crc` simplified; `std.posix.iovec` uses `.base` and `.len`.
- Reworked CLI progress reporting; BatBadBut mitigation.
- LLVM 18, musl 1.2.5, glibc 2.39.

## Links

- [0.13.0 Release Notes](https://ziglang.org/download/0.13.0/release-notes.html)
