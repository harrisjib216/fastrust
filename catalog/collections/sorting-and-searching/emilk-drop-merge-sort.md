# dmsort (drop-merge sort for nearly sorted data)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Adaptive unstable sort for nearly sorted data: 2-5x faster than std's 2017 sorts with over 80% of elements in order, unmeasured against today's std sorts.

| | |
|---|---|
| **Beats** | Vec::sort of Rust 1.15 (std's stable merge sort before driftsort) and the pdqsort crate, which became slice::sort_unstable in Rust 1.20; quickersort was also charted |
| **Claimed result** | 1M i32 with scattered out-of-order elements (MacBook Pro Early 2013, rustc 1.15.0): about 5x the speed of the fastest competitor when 99% of the elements are in order and 2x at 85%; '2-5 times faster' on lists of 10k elements or more with over 80% in order. Above 30% disorder it is slower than its competitors, at worst about 30% slower than pdqsort. |
| **Workload** | Sorting 100 to 10M i32 values and 100 to 1M strings where a chosen fraction of elements is replaced by random values and the rest are in increasing order (the README's charts are for 1M), best of several runs per point. |
| **Metric** | time (ms); speedup over the fastest competitor |
| **Hardware** | MacBook Pro Retina (Early 2013) |
| **Toolchain** | rustc 1.15.0 (10893a9a3 2017-01-19), cargo test --release |
| **Measured** | 2017-02 |
| **Last commit** | 2022-06-19 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add dmsort (1.0.2) |
| **Links** | [repository](https://github.com/emilk/drop-merge-sort) · [documentation](https://docs.rs/dmsort) · [benchmark](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/README.md) |

## Verdict

The 2x to 5x lead on mostly sorted data was measured in early 2017 against std's old merge sort and the pdqsort crate, both since replaced by faster sorts (driftsort and ipnsort in Rust 1.81). Nobody has published dmsort against the current std sorts, and its own charts show it slower than its competitors once more than about 30% of the elements are out of place.

**Why tier C:** First-party. The README names the machine and rustc 1.15.0 and the harness is public (cargo test --release), but the numbers in text are rounded readings of its own 2017 chart images.

## Use it when

- Re-sorting long lists (10k elements or more) after a few scattered changes, with fewer than about 20-30% of the elements out of place and spread out rather than clumped.

## Skip it when

- More than about 30% of the elements are out of order: it was slower than its competitors there.
- Out-of-order elements come in clumps or long runs: it handles at most 8 outliers in a row, and std's driftsort detects existing runs.
- You need a stable sort, or the lists are short.

## How it is fast

One pass finds an approximate longest nondecreasing subsequence, Dropsort-style: in-order elements stay in place and outliers go to a side buffer, backtracking when 8 elements in a row are dropped. The outliers are sorted with sort_unstable and merged back, for O(N + K log K) comparisons with K out-of-order elements. If the input looks disordered it gives up and calls sort_unstable.

## What it costs

- Unstable: equal elements may be reordered.
- Allocates O(K) extra memory for the out-of-order elements instead of sorting in place.

## Problems with the evidence

- Measured in early 2017 against Vec::sort of Rust 1.15 and the pdqsort crate. std's sort is now driftsort and sort_unstable is ipnsort (Rust 1.81), and no comparison with either has been published.
- The numbers in text are rounded readings of chart images; the harness at HEAD compares only against sort and sort_unstable, not the crates in the charts.
- sort-research-rs found it loses changes a comparison made through interior mutability when that comparison panics (its second kind of 'observation safety'), reported as issue 23.
- The only outside numbers are from the author of count_sort, a u8 counting-sort crate, in February 2020 (criterion, no hardware or rustc stated): on uniformly random Vec<u8>, dmsort was about 10% to 14% slower than sort_unstable from 1024 elements up (85.214 against 77.200 us at 4096, 3.4867 against 3.1294 ms at 262144) but several times faster than the then-current merge-sort Vec::sort (derived from page data), consistent with the README's warning about heavily disordered input; mostly sorted data was not tested.
- Independent: Crate Race, Veniamin Ilmer's automated cross-crate benchmark (unaffiliated with any of the crates; bencher, Intel Core i5-6600, Windows 7, rustc 1.31.1, results committed January 2019), sorted 10,000 u32 with dmsort 1.0.0 and std's sort_unstable (then pdqsort): 239.727 vs 215.558 us on shuffled input, 50.285 vs 6.265 us already sorted and 22.778 vs 8.871 us reversed, so dmsort was slower in every case; partly sorted input, the case dmsort targets, was not tested.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> Drop-Merge sort is 2-5 times faster than quicksort when sorting long lists (10k elements or more) in cases where >80% of the data is already in order, while being considerably simpler to implement than other adaptive sorting algorithms.
>
> — [github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458…](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/README.md)

> The benchmark was run on an MacBook Pro Retina (Early 2013) using `rustc 1.15.0 (10893a9a3 2017-01-19)`.
>
> — [github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458…](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/README.md)

> !Comparing Drop-Merge sort
>
> — [github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458…](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/README.md)

> Here we can see that we get 5x speedup over quicksort when 99% of the elements are in order, and a 2x speedup when 85% of the elements are in order.
>
> — [github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458…](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/README.md)

> It also behaves well when the data becomes more random, and at its worst it is still only ~30% slower than pdqsort (which Drop-Merge sort uses as fallback).
>
> — [github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458…](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/README.md)

> When the disorder is above 30% (less than 70% of the elements are in order), Drop-Merge sort is slower than its competitors.
>
> — [github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458…](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/README.md)

> The algorithms uses `recency=8` which means it can handle no more than 8 outliers in a row.
>
> — [github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458…](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/README.md)

> Drop-Merge sort is not stable, which means it will not keep the order of equal elements.
>
> — [github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458…](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/README.md)

> time cargo test --release -- --nocapture --ignored
>
> — [github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458…](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/build_and_run.sh)

> Replace dependency on Crate [pdqsort](https://github.com/orlp/pdqsort) with [`sort_unstable`](https://doc.rust-lang.org/std/primitive.slice.html#method.sort_unstable).
>
> — [github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458…](https://github.com/emilk/drop-merge-sort/blob/ccef37cca71d2b538b1f17856a458f5cd74dfaf0/CHANGELOG.md)

> The current implementation is based on driftsort by Orson Peters and Lukas Bergdoll, which combines the fast average case of quicksort with the fast worst case and partial run detection of mergesort, achieving linear time on fully sorted and reversed inputs.
>
> — [doc.rust-lang.org/std/primitive.slice.html](https://doc.rust-lang.org/std/primitive.slice.html)

> rust_dmsort_unstable shows that even if exception safety and the first kind of observation safety are given, having the second kind of observation safety is not a guarantee.
>
> — [github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302d…](https://github.com/Voultapher/sort-research-rs/blob/8d3eae46244e527554a302dce8358966d1cf7f22/writeup/sort_safety/text.md)

> Time to clone and sort randomly generated Vec<u8> of length specified below.
>
> — [github.com/mkb2091/count-sort/blob/d9b7f270958a4a3097256f4be7dc3928…](https://github.com/mkb2091/count-sort/blob/d9b7f270958a4a3097256f4be7dc392819326de4/README.md)

> | length | sort_u8   | .sort()   | .sort_unstable() | dmsort    |
>
> — [github.com/mkb2091/count-sort/blob/d9b7f270958a4a3097256f4be7dc3928…](https://github.com/mkb2091/count-sort/blob/d9b7f270958a4a3097256f4be7dc392819326de4/README.md)

> | 4096   | 7.3327 us | 255.55 us | 77.200 us        | 85.214 us |
>
> — [github.com/mkb2091/count-sort/blob/d9b7f270958a4a3097256f4be7dc3928…](https://github.com/mkb2091/count-sort/blob/d9b7f270958a4a3097256f4be7dc392819326de4/README.md)

> | 262144 | 296.26 us | 19.938 ms | 3.1294 ms        | 3.4867 ms |
>
> — [github.com/mkb2091/count-sort/blob/d9b7f270958a4a3097256f4be7dc3928…](https://github.com/mkb2091/count-sort/blob/d9b7f270958a4a3097256f4be7dc392819326de4/README.md)

> dmsort = "1.0"
>
> — [github.com/mkb2091/count-sort/blob/d9b7f270958a4a3097256f4be7dc3928…](https://github.com/mkb2091/count-sort/blob/d9b7f270958a4a3097256f4be7dc392819326de4/Cargo.toml)

> | **std** | 0.037 | *6.265* | *8.871* | 215.558 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/README.md)

> | **[dmsort](https://crates.io/crates/dmsort)** | 0.036 | 50.285 | 22.778 | 239.727 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/README.md)

> Speed units are in microseconds per iteration. Less is better.
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/README.md)

> dmsort = "1.0.0"
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/README.md)

> rustc 1.31.1 (b6c32da9b 2018-12-18)
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/README.md)

> test_vec.sort_unstable();
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/_std.rs)

> dmsort::sort(&mut test_vec);
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/_dmsort.rs)

</details>
