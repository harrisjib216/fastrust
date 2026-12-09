# dirdiff (OCamlPro, parallel directory comparison)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Multithreaded 'which files differ' comparison of two directory trees, 5.8-11.3x faster than diff -qNr on a Firefox checkout.

| | |
|---|---|
| **Beats** | GNU diff -qNr (diffutils) comparing two directory trees |
| **Claimed result** | README 'up to ten times faster than diff -qNr'; benchmark_results: 540.0 ms vs 6113.8 ms (11.32 ± 0.12x) and 576.9 ms vs 3324.8 ms (5.76 ± 0.06x) |
| **Workload** | Listing files that differ or exist on only one side between a mozilla-unified (Firefox) checkout and a backup copy or a git worktree |
| **Metric** | mean wall time (hyperfine) |
| **OS** | Linux |
| **Measured** | 2022-11-29 |
| **Last commit** | 2022-11-29 |
| **Platforms** | Linux/amd64 release binaries; builds with cargo elsewhere |
| **Install** | cargo install dirdiff-ocamlpro |
| **Links** | [repository](https://github.com/OCamlPro/dirdiff) · [benchmark](https://github.com/OCamlPro/dirdiff/blob/6e9201e9d4131f29f5c8ff4bde0e62881537f641/benchmark_results/mozilla.md) |

## Verdict

The committed hyperfine tables show dirdiff at 540.0 ms vs 6113.8 ms for diff -qNr (11.32x) when comparing a mozilla-unified checkout against a copy, and 576.9 ms vs 3324.8 ms (5.76x) against a worktree, which backs the README's 'up to ten times faster'. The speedup comes from threads and from not producing content diffs, so it holds for 'which files differ' questions only; the project has had no commits since November 2022.

**Why tier C:** First-party hyperfine tables are committed in the repository, but they give no hardware, disk, cache state or rustc version.

## Use it when

- Checking whether a large copy, backup or worktree matches its source
- Many-core machines with fast storage, where diff's single thread is the bottleneck

## Skip it when

- You need the actual line-level differences: use diff -r or git diff
- Slow or network storage, where I/O rather than CPU bounds both tools

## How it is fast

Walks both trees on a crossbeam work-stealing thread pool and compares files without computing or printing content diffs.

## What it costs

- Output is a list of differing paths only, not a diff
- Uses all cores by default (-j to limit)

## Problems with the evidence

- No hardware, disk or cache state is given; runs were presumably warm-cache
- Only two benchmarks, both on the same source tree
- Unmaintained since November 2022

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> It can be up to ten times faster than `diff -qNr`.
>
> — [github.com/OCamlPro/dirdiff/blob/6e9201e9d4131f29f5c8ff4bde0e628815…](https://github.com/OCamlPro/dirdiff/blob/6e9201e9d4131f29f5c8ff4bde0e62881537f641/README.md)

> Dirdiff is intended to work on large directories, thanks to multi-threading, and by not trying to display the diff of the files' content.
>
> — [github.com/OCamlPro/dirdiff/blob/6e9201e9d4131f29f5c8ff4bde0e628815…](https://github.com/OCamlPro/dirdiff/blob/6e9201e9d4131f29f5c8ff4bde0e62881537f641/README.md)

> | `target/release/dirdiff ~/mozilla-unified ~/mozilla-unified.bak` | 540.0 ± 3.9 | 533.3 | 546.6 | 1.00 | | ` diff -qNr ~/mozilla-unified ~/mozilla-unified.bak` | 6113.8 ± 50.5 | 6052.2 | 6193.5 | 11.32 ± 0.12 |
>
> — [github.com/OCamlPro/dirdiff/blob/6e9201e9d4131f29f5c8ff4bde0e628815…](https://github.com/OCamlPro/dirdiff/blob/6e9201e9d4131f29f5c8ff4bde0e62881537f641/benchmark_results/mozilla.md)

> | `target/release/dirdiff ~/mozilla-unified ~/worktrees/3-commands` | 576.9 ± 5.0 | 567.5 | 582.5 | 1.00 | | ` diff -qNr ~/mozilla-unified ~/worktrees/3-commands` | 3324.8 ± 14.1 | 3298.8 | 3347.8 | 5.76 ± 0.06 |
>
> — [github.com/OCamlPro/dirdiff/blob/6e9201e9d4131f29f5c8ff4bde0e628815…](https://github.com/OCamlPro/dirdiff/blob/6e9201e9d4131f29f5c8ff4bde0e62881537f641/benchmark_results/mozilla2.md)

</details>
