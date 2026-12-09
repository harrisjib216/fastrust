# seams (sentence splitting for narrative text, against nupunkt)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Dialog-aware sentence splitter whose 59x over nupunkt is 32 threads against one; single-threaded it is 4x faster on an i9 and slower on an M1.

| | |
|---|---|
| **Beats** | nupunkt 0.5.1, a pure-Python Punkt sentence splitter, run single-threaded |
| **Claimed result** | i9-13900KF, 20,440 files: seams 32 cores 6 s (59x), single CPU 1 m 31 s (4x) vs nupunkt 6 m 23 s; sentence detection 450.6 MB/s vs 19.7 MB/s (23x). M1 Air, 39 files: 8 cores 4 s (3x), single CPU 19 s (0.81x) vs nupunkt 15 s |
| **Workload** | Splitting Project Gutenberg texts into sentences end to end (file discovery, reading, detection, writing), 39 files on the M1 and 20,440 files (7.4B characters) on the i9 |
| **Metric** | end-to-end wall time and throughput |
| **Hardware** | Intel i9-13900KF, 32 GB (WSL2); Apple M1 MacBook Air, 16 GB |
| **OS** | Linux 5.15 WSL2; macOS 15.5 |
| **Last commit** | 2026-07-11 |
| **Platforms** | Any Rust target; CLI |
| **Install** | cargo install seams |
| **Links** | [repository](https://github.com/knowseams/knowseams) · [documentation](https://docs.rs/seams) · [benchmark](https://github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c6878c24e8/benchmarks/performance-results.md) |

## Verdict

The headline 59x compares seams on 32 threads with single-threaded Python nupunkt over 20,440 Gutenberg files. On one core seams is 4x faster end to end on that i9-13900KF (WSL2), and on an M1 MacBook Air its single-core run was slower than nupunkt (19 s vs 15 s, 0.81x), with only 3x on 8 cores. The 23x figure counts sentence-detection throughput alone. The two tools also split differently by design, so outputs are not equivalent.

**Why tier C:** First-party; the comparison script and two machines are published, but the headline mixes thread counts and the runs are single passes.

## Use it when

- Batch-splitting large English fiction corpora where dialog structure matters and many cores are available

## Skip it when

- Single-file or single-core use, where the speed gain is small or negative

## How it is fast

A byte-level state machine for sentence and dialog boundaries in compiled Rust, run in parallel across files; the large ratios come from using every core against a single-threaded Python baseline.

## What it costs

- English narrative focus

## Problems with the evidence

- Headline compares 32 threads with 1
- Different segmentation rules from nupunkt
- Single runs

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | **seams** | 32 | **6 s** | **59 ×** | **8.6 M** | 105.4 MB/s | **1176.2 MB/s** | line offsets included | | seams-single-cpu | 1 | 1 m 31 s | 4 × | 611 k | **450.6 MB/s** | 90.4 MB/s | single-CPU baseline | | nupunkt (0.5.1) | 1 | 6 m 23 s | 1 × | 179 k | 19.7 MB/s | 19.3 MB/s | pure-Python |
>
> — [github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c…](https://github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c6878c24e8/README.md)

> **Test System:** Intel i9-13900KF (16 cores, 32 threads) running Linux 5.15 WSL2, 32GB RAM
>
> — [github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c…](https://github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c6878c24e8/README.md)

> **Performance:** 23× faster than nupunkt single-threaded (451 MB/s vs 20 MB/s sentence detection).
>
> — [github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c…](https://github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c6878c24e8/README.md)

> ### System: macOS 15.5 ARM64 (M1 Macbook Air 2020), 16 GB RAM
>
> — [github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c…](https://github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c6878c24e8/benchmarks/performance-results.md)

> | **seams** | 8 | **4 s** | **3 ×** | **53 k** | 118.2 MB/s | **8.0 MB/s** | line offsets included | | seams-single-cpu | 1 | 19 s | 0.81 × | 12 k | **163.0 MB/s** | 2.6 MB/s | single-CPU baseline | | nupunkt (0.5.1) | 1 | 15 s | 1 × | 17 k | 18.0 MB/s | 2.0 MB/s | pure-Python |
>
> — [github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c…](https://github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c6878c24e8/benchmarks/performance-results.md)

> **Test Corpus:** 20,440 Project Gutenberg files (7.4 billion characters, 56 million sentences)
>
> — [github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c…](https://github.com/knowseams/knowseams/blob/b0f2d29597aec4025d1b5a35829fe6c6878c24e8/README.md)

</details>
