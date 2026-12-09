# compdb-rs (compilation database tool, against Python compdb)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Parallel Rust rewrite of Python compdb for header-aware compile_commands.json; its 135x claim is a single informal measurement.

| | |
|---|---|
| **Beats** | compdb, the single-threaded Python tool that adds header entries to compile_commands.json |
| **Claimed result** | Time: Python compdb 12+ seconds vs compdb-rs 89 milliseconds; files found ~2,600 vs 3,200+; CPU cores 1 vs all; crates.io description: 135x faster than Python compdb |
| **Workload** | Generating a compilation database with header entries for a large C++ codebase (not named) |
| **Metric** | wall time |
| **Last commit** | 2025-10-06 |
| **Platforms** | Any platform Rust targets |
| **Install** | cargo install compdb |
| **Links** | [repository](https://github.com/patwie/compdb-rs) · [documentation](https://docs.rs/compdb) · [benchmark](https://github.com/patwie/compdb-rs/blob/218e18c86e0889d0c17bfab60a43593574ef4b97/README.md) |

## Verdict

The '135x' is '12+ seconds' against '89 milliseconds' (derived from page data) on an unnamed codebase and machine, with no harness, and the two runs did different work: compdb-rs used every core against Python's one, and it found 3,200+ files to compdb's ~2,600 because it resolves include paths per source file. A large speedup is plausible for a parallel native rewrite of a filesystem crawl, but the figure is anecdotal.

**Why tier D:** First-party, one informal table with no codebase, hardware, versions, run counts or benchmark script.

## Use it when

- Generating header entries for compile_commands.json on large C/C++ trees where Python compdb is slow

## Skip it when

- You need output identical to Python compdb: it resolves headers differently and finds more files

## How it is fast

Scans include directories in parallel with rayon's work-stealing scheduler, caches filesystem lookups and prunes system headers instead of re-walking them for every source file.

## What it costs

- Different header resolution from the Python tool, so outputs differ

## Problems with the evidence

- No harness, codebase, hardware or versions
- Parallel Rust vs single-threaded Python, and different file counts

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | **Time** | 12+ seconds | **89 milliseconds** | “Did it even run??” |
>
> — [github.com/patwie/compdb-rs/blob/218e18c86e0889d0c17bfab60a43593574…](https://github.com/patwie/compdb-rs/blob/218e18c86e0889d0c17bfab60a43593574ef4b97/README.md)

> | **Files found** | \~2,600 (The ones it felt like finding) | **3,200+ (All of them)** |
>
> — [github.com/patwie/compdb-rs/blob/218e18c86e0889d0c17bfab60a43593574…](https://github.com/patwie/compdb-rs/blob/218e18c86e0889d0c17bfab60a43593574ef4b97/README.md)

> | **CPU Cores** | 1 (The lonely one) | **ALL OF THEM** |
>
> — [github.com/patwie/compdb-rs/blob/218e18c86e0889d0c17bfab60a43593574…](https://github.com/patwie/compdb-rs/blob/218e18c86e0889d0c17bfab60a43593574ef4b97/README.md)

> description = "A blazingly fast compilation database manipulation tool - 135x faster than Python compdb"
>
> — [github.com/patwie/compdb-rs/blob/218e18c86e0889d0c17bfab60a43593574…](https://github.com/patwie/compdb-rs/blob/218e18c86e0889d0c17bfab60a43593574ef4b97/Cargo.toml)

</details>
