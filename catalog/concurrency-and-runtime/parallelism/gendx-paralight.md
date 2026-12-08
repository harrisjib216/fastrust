# Paralight (parallel iterators over indexed sources)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Data parallelism](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Lightweight parallel iterators for slices, ranges and Vecs; its rayon comparison was run on the precursor inside the author's vote counter, not on the crate.

| | |
|---|---|
| **Beats** | rayon 1.x parallel iterators in the author's STV-rs vote counter; the catalog default (std::thread with hand-split work) was not measured |
| **Claimed result** | Measured on STV-rs's in-tree precursor of Paralight on a 4-core Intel laptop: fixed partitioning with CPU pinning was up to 10% faster than Rayon with 4 threads and up to 20% faster with 8 threads; with work stealing, never slower than Rayon; on the final build Rayon was up to 20% slower in wall time and twice as slow in user time. Before CPU pinning the same design was up to 50% slower than Rayon. Exact values are only in chart images. |
| **Workload** | Counting votes with the Meek single-transferable-vote method in STV-rs: a parallel map-reduce over a slice of ballots, on random, hypergeometric and deliberately skewed ballot files, with 1 to 8 threads. |
| **Metric** | time |
| **Hardware** | Six-year-old 4-core / 8-thread Intel laptop (32 KB L1d, 256 KB L2 per core, 8 MB L3) |
| **OS** | Linux |
| **Measured** | 2024-11 |
| **Last commit** | 2026-11-20 |
| **Platforms** | All std targets with threads; CPU pinning on platforms that support it |
| **Install** | cargo add paralight |
| **Links** | [repository](https://github.com/gendx/paralight) · [documentation](https://docs.rs/paralight) · [benchmark](https://gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html) |

## Verdict

The benchmarks the README points to were measured on the hand-rolled thread pool inside STV-rs, before it became a library, not on Paralight. On that one vote-counting workload it was up to 10-20% faster than rayon, and rayon up to 20% slower in wall time and twice as slow in user time; the author's own conclusion is that the choice of parallelism framework mattered less than other optimizations. No numbers have been published for the crate itself.

**Why tier D:** First-party blog posts with only rounded 'up to' percentages in text and the measurements in chart images, on code that predates the crate; the crate's own divan and criterion benchmarks against rayon have no published results.

## Use it when

- Map-reduce over a slice, range or Vec with a fixed thread count, where you want control over pinning and work distribution
- Uneven per-item cost where rayon's leaf jobs stay coarse, and you have measured rayon's with_max_len not helping

## Skip it when

- You need recursion (join, scope) or parallel iterators over non-indexed sources; Paralight handles only indexed sources
- You rely on rayon's ecosystem or par_sort and have no benchmark of your own workload showing a gain
- MSRV below 1.91, which the current release requires

## How it is fast

A fixed pool of worker threads, optionally pinned one per CPU, each takes a contiguous range of the input. With work stealing, an idle thread scans all ranges and steals the second half of the largest, so the victim keeps reading sequentially and the split adapts down to single items. Rayon instead builds a tree of jobs whose leaves can be large sub-slices and coordinates through futex and sched_yield calls, which the author measured as growing system time with more threads.

## What it costs

- Pre-1.0 (0.0.x) API that has changed between releases.
- Thread pools are explicit and passed to each iterator, rather than one global pool.
- Work-stealing mode processes items in arbitrary order, so reductions must be commutative as well as associative.

## Problems with the evidence

- The published numbers are for STV-rs's own parallelism module (commit 473bcd6, September 2024); the blog post says turning it into a library was still being explored, and current STV-rs still depends on rayon, not Paralight.
- One workload on one 4-core laptop, reported as rounded 'up to' percentages with the data only in charts; no rustc version stated.
- The author's own summary is that the choice of parallelism framework was not the most important factor for performance.
- The repository ships divan and criterion benchmarks comparing sums and element-wise addition with rayon, but no results are published.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> It is designed to be as lightweight as possible, following the principles outlined in the blog post
>
> — [github.com/gendx/paralight/blob/574c08be77893a30da6242e0ef9dc80016e…](https://github.com/gendx/paralight/blob/574c08be77893a30da6242e0ef9dc80016e0bcc0/README.md)

> Benchmarks on a real-world use case can be seen
>
> — [github.com/gendx/paralight/blob/574c08be77893a30da6242e0ef9dc80016e…](https://github.com/gendx/paralight/blob/574c08be77893a30da6242e0ef9dc80016e0bcc0/README.md)

> a reduction operation must be both
>
> — [github.com/gendx/paralight/blob/574c08be77893a30da6242e0ef9dc80016e…](https://github.com/gendx/paralight/blob/574c08be77893a30da6242e0ef9dc80016e0bcc0/README.md)

> rust-version = "1.91.0"
>
> — [github.com/gendx/paralight/blob/574c08be77893a30da6242e0ef9dc80016e…](https://github.com/gendx/paralight/blob/574c08be77893a30da6242e0ef9dc80016e0bcc0/Cargo.toml)

> my 6-year-old 4-core Intel-based laptop
>
> — [gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html](https://gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html)

> With this basic design, my code worked but was up to 50% slower than Rayon, especially when using more threads.
>
> — [gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html](https://gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html)

> Depending on the scenario, my code was now up to 10% faster than Rayon with 4 threads, and up to 20% faster with 8 threads.
>
> — [gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html](https://gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html)

> Even in the worst case, my implementation performed as fast as Rayon.
>
> — [gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html](https://gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html)

> I'm still exploring turning my custom parallelism into a library
>
> — [gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html](https://gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html)

> Rayon’s work stealing doesn’t go down to the granularity of individual items, but creates a binary tree whose leaves can be large sub-slices.
>
> — [gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html](https://gendignoux.com/blog/2024/11/18/rust-rayon-optimized.html)

> Rayon can be 20% slower in wall time and twice slower in user time than custom parallelism on my workload.
>
> — [gendignoux.com/blog/2024/12/02/rust-data-oriented-design.html](https://gendignoux.com/blog/2024/12/02/rust-data-oriented-design.html)

> In the end, the choice of the parallelism framework wasn’t the most important for performance.
>
> — [gendignoux.com/blog/2024/12/02/rust-data-oriented-design.html](https://gendignoux.com/blog/2024/12/02/rust-data-oriented-design.html)

> The system time overhead grows significantly with the number of threads using Rayon, while it stays stable and minimal using my custom parallelism implementation.
>
> — [gendignoux.com/blog/2024/12/02/rust-data-oriented-design.html](https://gendignoux.com/blog/2024/12/02/rust-data-oriented-design.html)

</details>
