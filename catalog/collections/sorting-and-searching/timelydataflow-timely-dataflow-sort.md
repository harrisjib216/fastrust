# timely_sort (LSB radix sort)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Frank McSherry's cache-aware LSB radix sorter from timely dataflow; 1.6x to 1.7x faster than 2016's Vec::sort() on u32 in its README, against a baseline that sorted pre-sorted input.

| | |
|---|---|
| **Beats** | Rust's default Vec::sort() (the 2016 stable merge sort) |
| **Claimed result** | README, 2^20 to 2^25 u32 values: sort() 19,182,135 ns/iter (218 MB/s) at 2^20 and 672,753,001 ns/iter (199 MB/s) at 2^25; plain LSB radix 19,704,006 and 458,974,307 ns/iter; software write-combining radix 11,996,260 (349 MB/s) and 395,547,731 ns/iter (339 MB/s). About 1.6x to 1.7x faster with write-combining; the plain radix sorter is about even at 2^20 and 1.5x faster at 2^25 (derived from page data). |
| **Workload** | Sorting 2^20 to 2^25 u32 keys (random for the radix sorters, an ascending range for sort() in the 2016 bench) |
| **Metric** | time per sort (ns/iter) and MB/s |
| **Toolchain** | Rust nightly (#![feature(test)]); version not stated |
| **Measured** | 2016-02 |
| **Last commit** | 2021-03-10 |
| **Platforms** | Any Rust target |
| **Install** | cargo add timely_sort (last release 0.1.6, April 2017) |
| **Links** | [repository](https://github.com/TimelyDataflow/timely-dataflow) · [documentation](https://docs.rs/timely_sort) · [benchmark](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/README.md) |

## Verdict

The README shows the write-combining radix sorter 1.6x to 1.7x faster than sort() in early 2016, but the bench that produced the sort() numbers sorted an already-ascending range (0..n) and timed a clone, not random data; the plain radix sorter only broke even at 2^20 elements; and std's sorts have been rewritten since (stable sort in Rust 1.15 and again as driftsort in 1.81, plus sort_unstable from 1.20, now ipnsort).

**Why tier C:** First-party README with libtest output and public benchmark code at the same commit; no CPU, OS or compiler version.

## Use it when

- Historical reference for cache-aware radix sorting of integer keys; for new code, compare a maintained radix sort against sort_unstable on your data

## Skip it when

- You need a maintained crate; it was removed from timely-dataflow in 2021
- Keys are not fixed-width integers or you need a comparison-based or stable general sort

## How it is fast

Elements are pushed into per-byte buckets as they arrive and sorted by least-significant byte first; the software write-combining variant keeps each bucket's head on its own cache line, spread over a few pages, so scattering writes stay in L1 instead of evicting cache lines.

## What it costs

- Extra buffers roughly the size of the input
- Only for keys that map to unsigned integers

## Problems with the evidence

- The sort() baseline in the bench at the README commit sorted 0..n (already ascending) and included a Vec clone, while the radix benches sorted random values
- The README says 2 << 20 to 2 << 25 elements, but the benches use 1 << 20 to 1 << 25
- Measured against the 2016 merge sort; std's stable sort was rewritten in 1.15 and 1.81 (driftsort), and sort_unstable (pdqsort from 1.20, ipnsort from 1.81) is much faster on random integers
- Machine and compiler not stated; the author warns the cache-line logic may be broken for untested cases

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> For performance, consider sorting increasing numbers of random `u32` data. Here we go from `2 << 20` to `2 << 25` elements, using Rust's default `sort()`:
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/README.md)

> test msort_u32_20    ... bench:  19,182,135 ns/iter (+/- 1,022,566) = 218 MB/s
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/README.md)

> test msort_u32_25    ... bench: 672,753,001 ns/iter (+/- 11,634,847) = 199 MB/s
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/README.md)

> test rsort_u32_20    ... bench:  19,704,006 ns/iter (+/- 1,643,605) = 212 MB/s
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/README.md)

> test rsort_u32_25    ... bench: 458,974,307 ns/iter (+/- 17,849,213) = 292 MB/s
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/README.md)

> test rsortswc_u32_20 ... bench:  11,996,260 ns/iter (+/- 1,615,053) = 349 MB/s
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/README.md)

> test rsortswc_u32_25 ... bench: 395,547,731 ns/iter (+/- 19,570,709) = 339 MB/s
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/README.md)

> When we go to software write-combining, which keeps the heads of each of the buffers on their own cache line, spread across just a few pages to avoid eviction, we get even better numbers:
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/README.md)

> #[bench] fn msort_u32_20(bencher: &mut Bencher) { merge_sort(bencher, 0u32..(1<<20)); }
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/benches/benches.rs)

> #[bench] fn rsortswc_u32_20(bencher: &mut Bencher) { radix_sort_swc::<u32,_,_>(bencher, 1 << 20, &|&x| x); }
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/benches/benches.rs)

> let mut data = vector.clone();         data.sort();
>
> — [github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9…](https://github.com/TimelyDataflow/timely-dataflow/blob/5ed884c41217c7f015c9c1a4e4376eb20f57c6c8/sort/benches/benches.rs)

</details>
