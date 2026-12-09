# GRanges (Rust genomic-range library and granges CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Rust genomic-ranges library whose proof-of-concept CLI beat bedtools on all ten timed operations, from 1.2x on map to 5.6x on windows.

| | |
|---|---|
| **Beats** | bedtools2 (C++), the default command-line genome-arithmetic tool |
| **Claimed result** | README: '10%-30% faster' than bedtools; run 1 (100,000 ranges, n = 100 samples): map_sum 108.43 s vs 93.35 s, map_mean 107.05 s vs 81.89 s, map_multiple 270.21 s vs 112.66 s (2.4x, derived from page data), windows 408.03 s vs 72.58 s (5.6x, derived from page data) |
| **Workload** | bedtools slop, intersect (filter), flank, makewindows and map (min/max/mean/median/sum/multiple) equivalents on random BED files of 100,000 ranges, repeated over 100 samples. |
| **Metric** | total wall time over 100 samples (Criterion), two runs |
| **Measured** | 2024 |
| **Last commit** | 2024-05-28 |
| **Platforms** | Linux, macOS (cargo) |
| **Install** | cargo install granges (CLI) or cargo add granges |
| **Links** | [repository](https://github.com/vsbuffalo/granges) · [documentation](https://doi.org/10.1101/2024.05.24.595786) · [benchmark](https://github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9f68c092/README.md) |

## Verdict

The README's 'honest and transparent' preliminary benchmark timed ten bedtools-equivalent operations (slop, intersect-style filter, flank, makewindows, map) on 100,000 ranges over 100 samples, two runs, with outputs validated against bedtools in the test suite. Every operation was faster; the 'speedup (%)' column is the percentage of time saved, 13.9% (map_sum) to 84.5% (windows). The headline '10%-30% faster' is conservative: the map operations save about 14-32% (1.2-1.5x), adjust and flank about half (2x), and windows 5.6x. The machine is unnamed and the library has not changed since May 2024.

**Why tier C:** First-party; the Criterion harness is in benches/, but the machine ("our lab server"), versions and toolchain are not stated.

## Use it when

- Writing your own Rust genomics tools over BED/GTF/VCF ranges
- bedtools map/windows/flank-style steps are a bottleneck

## Skip it when

- You need the breadth of bedtools subcommands: the CLI covers a subset
- You want an actively maintained dependency

## How it is fast

Overlaps through the coitrees cache-oblivious interval tree and typed, in-memory range containers compiled into each pipeline, instead of bedtools' general per-record parsing.

## What it costs

- Loads ranges into memory rather than streaming

## Problems with the evidence

- Preliminary first-party benchmark on an unnamed server
- Last commit May 2024

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> The GRanges library outperforms established tools like plyranges and bedtools.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR858676%…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR858676%20AND%20SRC:PPR&format=json&resultType=core)

> benchmarks, GRanges tools can be 10%-30% faster than similar functionality in
>
> — [github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9…](https://github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9f68c092/README.md)

> some preliminary benchmarks in an honest and transparent way. On our lab server, here are two runs with 100,000 ranges per operation, and n = 100 samples:
>
> — [github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9…](https://github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9f68c092/README.md)

> command       bedtools time    granges time      granges speedup (%)
>
> — [github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9…](https://github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9f68c092/README.md)

> map_multiple  270.21 s         112.66 s                      58.3073
>
> — [github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9…](https://github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9f68c092/README.md)

> map_mean      107.05 s         81.89 s                       23.5073
>
> — [github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9…](https://github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9f68c092/README.md)

> map_sum       108.43 s         93.35 s                       13.9083
>
> — [github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9…](https://github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9f68c092/README.md)

> windows       408.03 s         72.58 s                       82.2121
>
> — [github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9…](https://github.com/vsbuffalo/granges/blob/e5b19eb43f74f8af4dff2288c89ff4ec9f68c092/README.md)

</details>
