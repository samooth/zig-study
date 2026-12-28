# Zig 0.17.0 — Release Overview

## Release Facts

| Field | Value |
|-------|-------|
| Version | `0.17.0` (stable release; `zig version` prints `0.17.0`) |
| Release Date | 2026-10-01 |
| Development Cycle | 5 months |
| Contributors | 206 |
| Commits | 925 |
| Based on | Zig 0.16.0 |
| Bundled LLVM / Clang | LLVM 22.1.8 / Clang 22.1.8 |

## Key Themes

### 1. Language Stability Progress

Language design moved closer to 1.0: around 25 proposals were accepted and about
125 rejected during the cycle. At the time of writing, 23 undecided language
proposals remained open on Codeberg and 61 on the legacy GitHub tracker.
Several remaining changes are source-breaking; see
[02-breaking-changes.md](02-breaking-changes.md).

### 2. `@cImport` Removed and C Translation Externalized

`@cImport` was deprecated in 0.16.0 and is removed in 0.17.0. In addition,
`std.Build.Step.TranslateC` (and `b.addTranslateC`) is deprecated in favor of
the official external `translate-c` package, which offers more configuration
options and an independent release cadence:

```bash
zig fetch --save git+https://codeberg.org/ziglang/translate-c#zig-0.17.x
```

The translator is used from `build.zig` via `@import("translate_c").Translator`
and exposes the translated module as `translator.mod`. See
[04-migration-from-0.16.md](04-migration-from-0.16.md) for the build.zig diff.

### 3. Build System Reworked

- **Configurer/maker split**: `build.zig` configuration now runs in a separate
  process from the build graph executor, allowing configuration caching and
  faster builds. The old "override the build runner" mechanism is removed.
- **Build Server Protocol**: `zig build --listen=-` serves the build graph to
  IDEs and tooling; `--print-configuration` prints the serialized configuration
  as ZON. The split is a breaking change that prevents ZLS from working with
  0.17.0 at release time; work continues with the ZLS team.
- **New cache system**: binary cache format (~25% smaller), directory and
  metadata-aware caching, cache-miss explanations, and `zig cache-cat`.
- **Configure cache poisoning**: functions such as `findProgram` have
  configure-time side effects and poison the configuration cache; new
  `dependOnFileContents` / `dependOnDirectory*` APIs declare configuration
  dependencies explicitly.
- **Package management moved out of the compiler** into the build system
  (`zig build`, `zig fetch`, `zig init`, `zig libc`, `zig cache-cat`).

### 4. Incremental Compilation and Linkers

The new ELF linker gained broad x86_64-linux support and now enables
incremental compilation for most x86_64-linux projects using:

```bash
zig build -fincremental --watch
```

The new ELF linker is enabled by default when incremental compilation is on,
but is still not the default for non-incremental builds. COFF linker support
improved substantially (objects, archives, import libraries, TLS, COMDAT,
`gnu`/`msvc` libc), and a snapshot-based linker testing framework was added.

### 5. SPIR-V Backend, `@SpirvType`, and `std.spirv`

The self-hosted SPIR-V backend is now multi-threaded, derives execution modes
from calling conventions, adds `spirv_task` and `spirv_mesh` calling
conventions, and fixed 22 bugs. The `@SpirvType` builtin creates SPIR-V types
that have no Zig equivalent (samplers, images, sampled images, runtime arrays),
and `std.gpu` was renamed to `std.spirv` with new image and barrier helpers.

### 6. Language and Stdlib Cleanups

- `@backingInt` and `@fromBackingInt` replace the now-deprecated
  `@intFromEnum` and `@enumFromInt` (`zig fmt` performs the upgrade).
- `std.builtin` was renamed to `std.lang` (deprecated alias kept).
- `std.lang.OptimizeMode` was renamed to `std.lang.Optimize`, with lowercase
  tags (`.debug`, `.safe`, `.fast`, `.small`).
- `std.heap.SafeAllocator` was introduced as the thread-safe replacement for
  `DebugAllocator` (which remains as a separate deprecated type).
- `StackFallbackAllocator` was reworked and renamed to `BufferFirstAllocator`.
- `@typeInfo` container data switched to struct-of-arrays style.
- `std.zon.parse` was reworked around struct arguments.

### 7. Toolchain

- LLVM 22.1.8 (also Clang, libc++, libc++abi, libunwind, libtsan).
- Loop vectorization remains disabled as a workaround for an LLVM 22
  miscompilation; re-enabling is planned for 0.18.0 with LLVM 23.
- musl 1.2.5, glibc 2.44, Linux 7.2 headers, macOS 27.0 headers, MinGW-w64,
  NetBSD 11.0 libc, OpenBSD 7.9 libc, WASI libc; many libc functions now come
  from zig libc.
- `zig libc.txt`: `gcc_dir` renamed to `cc_dir` (old name still accepted);
  `cc_dir` is required on Linux targets.
- `zig cc` / `zig c++` based on Clang 22.1.8.
- `zig objdump` added for ELF/COFF inspection and linker snapshot tests.
- Windows resource compilation (`zig rc` / `addWin32ResourceFile`) is moving
  to an external package; the build-system API is deprecated in 0.17.0.
- `zig fmt --complexity` reports token/AST node counts.

## Known Issues / Regressions

The release notes list known regressions, including compiler-rt soft-float
issues on x86, `std.debug.simple_panic` failing to compile, weak zig libc
symbol overriding, response-file use cases broken by the maker/configurer
split, and SPIR-V backend regressions. Check the official 0.17.0 release notes
for the current list before relying on affected features.

## Quick Pointers

- Language and stdlib breaks: [02-breaking-changes.md](02-breaking-changes.md)
- API additions/renames: [03-stdlib-changes.md](03-stdlib-changes.md)
- Migration recipes: [04-migration-from-0.16.md](04-migration-from-0.16.md)
- Generated signatures: [05-function-signatures.md](05-function-signatures.md)
- Function-level diff from 0.16: [06-api-diff-from-0.16.md](06-api-diff-from-0.16.md)
