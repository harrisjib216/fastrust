# GRIT (genomic interval toolkit)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust reimplementation of common bedtools commands that streams sorted input and runs 4-14x faster with near-constant memory.

| | |
|---|---|
| **Beats** | bedtools (intersect, merge, subtract, closest, coverage, window) with -sorted where available |
| **Claimed result** | 10M intervals: intersect 6.8s vs 1.5s, merge 3.7s vs 0.3s, subtract 9.5s vs 1.5s, closest 9.7s vs 2.0s; 50M x 25M: window 46.5s vs 10m46s (13.9x), intersect 14.3s vs 1m35s (6.7x) |
| **Workload** | Interval operations on synthetic sorted BED files (bedtools random) at 10M and 50M intervals |
| **Metric** | Median wall time of 3 runs (hyperfine) |
| **Hardware** | Apple M1 Pro, 16GB RAM |
| **OS** | macOS |
| **Toolchain** | hyperfine |
| **Last commit** | 2026-03-03 |
| **Platforms** | Linux, macOS (crates.io, Bioconda recipe, Homebrew) |
| **Install** | cargo install grit-genomics |
| **Links** | [repository](https://github.com/manish59/grit) · [documentation](https://docs.rs/grit-genomics) · [benchmark](https://github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf16c/README.md) |

## Verdict

On 10M synthetic intervals the README gives 1.5 s vs 6.8 s for intersect and 0.3 s vs 3.7 s for merge (median of 3, hyperfine, M1 Pro), and the benchmark doc reports 6.7x-13.9x at 50M with SHA256 output parity. GRIT is run with --streaming --assume-sorted, and some bedtools commands compared (window, coverage) have no sorted streaming mode, which inflates those ratios.

**Why tier C:** First-party, with scripts in benchmarks/ and hardware stated, but synthetic data, three runs and no versions.

## Use it when

- Your BED files are already sorted and large
- You want bedtools-compatible output with less memory

## Skip it when

- Unsorted input: the fast path needs --assume-sorted
- You rely on bedtools commands GRIT does not implement

## How it is fast

Streaming sweeps over pre-sorted input with O(k) memory, memory-mapped parsing with memchr, fast integer/float formatting (itoa, ryu) and rayon.

## What it costs

- Requires sorted input for the streaming mode

## Problems with the evidence

- Synthetic uniform data only
- Ratios for window and coverage compare streaming GRIT against non-streaming bedtools modes
- No tool versions

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> - **Hardware**: Apple M1 Pro, 16GB RAM
>
> — [github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf…](https://github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf16c/README.md)

> - **Methodology**: Median of 3 runs, hyperfine for timing
>
> — [github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf…](https://github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf16c/README.md)

> | intersect | 6.8s | 1.5s | With `--streaming --assume-sorted` | | merge | 3.7s | 0.3s | With `--assume-sorted` | | subtract | 9.5s | 1.5s | With `--streaming --assume-sorted` | | closest | 9.7s | 2.0s | With `--streaming --assume-sorted` |
>
> — [github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf…](https://github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf16c/README.md)

> ### Execution Time Comparison (50M x 25M intervals)
>
> — [github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf…](https://github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf16c/docs/benchmarks.md)

> | window | 46.5s | 10m46s | - | **13.9x** | | merge | 1.5s | 15.6s | 11.7s | **10.6x** | | coverage | 11.3s | 1m34s | - | **8.4x** | | intersect | 14.3s | 1m35s | 20.4s | **6.7x** |
>
> — [github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf…](https://github.com/manish59/grit/blob/5f59a8562b4b346dcd0f5f798422dea6baebf16c/docs/benchmarks.md)

</details>
