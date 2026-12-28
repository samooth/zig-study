# Zig Study

Comprehensive reference materials, resource maps, and AI agent skill files for Zig.

## Contents

```
zig-study/
├── skills/                        # AI agent skills (SKILL.md each)
│   ├── zig-0.10/                  # skill for Zig 0.10.1   (SKILL.md + es/)
│   ├── zig-0.11/                  # skill for Zig 0.11.0   (SKILL.md + es/)
│   ├── zig-0.12/                  # skill for Zig 0.12.0   (SKILL.md + es/)
│   ├── zig-0.13/                  # skill for Zig 0.13.0   (SKILL.md + es/)
│   ├── zig-0.14/                  # skill for Zig 0.14.0   (SKILL.md + es/)
│   ├── zig/                       # skill for Zig 0.16.x / 0.17.x (SKILL.md + references/)
│   └── zig-multios/               # skill for cross-platform Zig (SKILL.md + es/)
├── zig-0.10.1-resource-map/       # Full reference for Zig 0.10.1
├── zig-0.11.0-resource-map/       # Full reference for Zig 0.11.0
├── zig-0.12.0-resource-map/       # Full reference for Zig 0.12.0
├── zig-0.13.0-resource-map/       # Full reference for Zig 0.13.0
├── zig-0.14.0-resource-map/       # Full reference for Zig 0.14.0
├── zig-0.16.0-resource-map/       # Full reference for Zig 0.16.0
├── zig-0.17.0-resource-map/       # Full reference for Zig 0.17.0
├── zig-0.18.0-resource-map/       # Full reference for Zig 0.18.0 (master/dev)
├── tools/                         # gen.py, verify.py, check-skill-examples.py
├── Makefile
└── README.md
```

### zig-0.16.0-resource-map

Deep-dive documentation for Zig 0.16.0 — release facts, std.Io architecture, language changes, stdlib modules, build system, migration cheat sheet, and extracted function signatures (~9,000 pub fn signatures).

### zig-0.17.0-resource-map

Documentation for the stable Zig 0.17.0 release — release overview, breaking changes from 0.16.0, stdlib changes, migration guide, API diff, and extracted function signatures.

### zig-0.18.0-resource-map

Generated reference for Zig 0.18.0 (master/dev line) — stdlib function signatures extracted from the installed master build.

### Versioned resource maps (zig-0.10.1 … zig-0.14.0)

Full reference for each older stable release, generated directly from the installed stdlib source:

| Version | Location | Functions |
|---------|----------|-----------|
| 0.10.1 | `zig-0.10.1-resource-map/` | 5,128 `pub fn` signatures |
| 0.11.0 | `zig-0.11.0-resource-map/` | 5,947 `pub fn` signatures |
| 0.12.0 | `zig-0.12.0-resource-map/` | 6,160 `pub fn` signatures |
| 0.13.0 | `zig-0.13.0-resource-map/` | 6,180 `pub fn` signatures |
| 0.14.0 | `zig-0.14.0-resource-map/` | 7,176 `pub fn` signatures |
| 0.18.0 | `zig-0.18.0-resource-map/` | 8,382 `pub fn` signatures (master/dev) |

Each contains prose documentation plus an `NN-function-signatures.md` table and an interactive `functions.html` viewer, both regenerated from the matching `<zig>/lib/std`.

### skills/zig/ (SKILL.md)

An AI coding agent skill (compatible with Claude Code, OpenCode, Codex) for mastering Zig 0.16 and stable 0.17.0. Lean entry point with 13 progressive-disclosure reference files covering critical patterns, language reference, std.Io, process, allocators, collections, encoding, crypto, build system, common errors, idioms, migration, and key function signatures. English-only (the versioned skills 0.10–0.14 include Spanish `es/SKILL.md` copies).

### skills/zig-multios/ (SKILL.md)

An AI coding agent skill for **cross-platform Zig** (Windows, Linux, macOS, Android, WASM) on 0.16.x / 0.17.x. Covers `build.zig` cross-compilation, platform detection via `@import("builtin")`, the injected-module architecture pattern, per-OS gotchas, and memory handling across targets.

### Versioned skills (skills/zig-0.10 … skills/zig-0.14)

One skill per older stable release (0.10.1–0.14.0) for toolchains installed under
`<zvm-root>/` (note: these are managed by **zvm**, not nvm). Each skill
is a lean `SKILL.md` entry point with version-pinned `references/` covering
language and standard library notes plus `build.zig`/`build.zig.zon` and
cross-compilation. English default; Spanish copies live in each skill's `es/`
directory.

## Purpose

- **Resource maps**: Comprehensive, grep-friendly documentation of each covered Zig release (0.10.1–0.14.0, 0.16.0, 0.17.0, plus the 0.18.0 master line), with function signatures extracted directly from the installed stdlib source
- **Skill files**: Enable LLM coding agents to write correct, idiomatic Zig code by providing version-pinned patterns, WRONG→CORRECT code examples, error→fix tables, and best practices

## Usage

### As reference documentation

Browse the markdown files in each resource-map directory. Each file covers a specific topic (I/O, language changes, build system, etc.).

### As an LLM agent skill

Copy any skill folder from `skills/` to your agent's skills path:

| Agent | Destination |
|-------|-------------|
| OpenCode | `.opencode/skills/<skill-name>/` or `~/.config/opencode/skills/<skill-name>/` |
| Claude Code | `.claude/skills/<skill-name>/` |
| Codex | `.agents/skills/<skill-name>/` |

Example:

```bash
cp -r skills/zig ~/.config/opencode/skills/zig
cp -r skills/zig-multios ~/.config/opencode/skills/zig-multios
cp -r skills/zig-0.14 ~/.config/opencode/skills/zig-0.14
```

### Zig versions covered

| Version | Status | Location |
|---------|--------|----------|
| 0.10.1 | Stable release | `skills/zig-0.10/` |
| 0.11.0 | Stable release | `skills/zig-0.11/` |
| 0.12.0 | Stable release | `skills/zig-0.12/` |
| 0.13.0 | Stable release | `skills/zig-0.13/` |
| 0.14.0 | Stable release | `skills/zig-0.14/` |
| 0.16.0 | Stable release | `skills/zig/` + `zig-0.16.0-resource-map/` |
| 0.17.0 | Stable release | `skills/zig/` + `zig-0.17.0-resource-map/` |
| 0.18.0 | Master/dev | `zig-0.18.0-resource-map/` |
| multi-OS | Cross-platform (0.16/0.17) | `skills/zig-multios/` |

## Stats

- Dozens of markdown reference files across 8 Zig versions (0.10.1–0.17.0 plus master)
- Function signatures generated from actual installed stdlib source (`tools/gen.py`)
- Skills and resource maps verified against real Zig compilers (`tools/verify.py`)

## Regenerating the signature tables & HTML

The function-signature tables (`NN-function-signatures.md`) and `functions.html`
viewers are **generated**, not hand-written, and are git-ignored. They are
produced directly from the installed Zig standard library so they can never
drift from the compiler.

Each resource map is pinned to the exact Zig build it was generated against
(the version is stamped into the generated files). Stable resource maps target
the corresponding release (for example, `0.17.0`), while the `0.18.0` map
targets the current master/dev build.

```bash
# regenerate 0.16.0 and 0.17.0 (override Z16/Z17 or ZVM_ROOT for your install)
make gen

# regenerate + verify every listed function exists in the installed stdlib
make check

# regenerate/verify all versioned installs (0.10.1–0.17.0)
make gen-all
make verify-all

# regenerate/verify master (0.18.0 dev line)
make gen-master Z18=<zvm-root>/master/zig
make verify-master Z18=<zvm-root>/master/zig
```

`tools/gen.py` extracts every `pub fn` from `<zig>/lib/std` and writes the
markdown table + HTML viewer; `tools/verify.py` parses those artifacts and
fails if any listed function is missing from (or any forbidden term appears
in) the installed stdlib. Run `make verify` in CI / pre-commit to catch
drift automatically.

## License

MIT
