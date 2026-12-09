# lazysort (lazily sorted iterators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> Iterator adaptor that sorts lazily with a depth-first quicksort, so taking the first k of n items skips most of the sort; slower than slice::sort for a full sort.

| | |
|---|---|
| **Beats** | slice::sort on the whole Vec followed by take(k), and std::collections::BinaryHeap; std now has select_nth_unstable (Rust 1.49), which was not compared |
| **Claimed result** | 50,000 random integers: first 1,000 - lazy 171,923 ns/iter vs std sort 3,055,734 and BinaryHeap 366,767; first 10,000 - lazy 993,954 vs std sort 3,054,598 and BinaryHeap 1,126,774; full sort - lazy 3,961,047 vs std sort 3,093,873. That is 17.8x faster for the first 1,000, 3.1x for the first 10,000 and 1.28x slower for a full sort (derived from page data). |
| **Workload** | Sorting 50,000 random integers in 0..1,000,000 and taking the first 1,000, the first 10,000, or all of them |
| **Metric** | time (ns/iter) |
| **Toolchain** | libtest #[bench] (nightly), 2018 |
| **Measured** | 2018-10 |
| **Last commit** | 2018-10-16 |
| **Platforms** | Any Rust target |
| **Install** | cargo add lazysort |
| **Links** | [repository](https://github.com/benashford/rust-lazysort) · [documentation](https://docs.rs/lazysort) · [benchmark](https://github.com/benashford/rust-lazysort/blob/be2db80af0759f02019c5246edf855ce0b8bdf7f/README.md) |

## Verdict

Its 2018 numbers hold only for top-k: taking the first 1,000 of 50,000 is about 18x faster than a full std sort, but a full sort through it is about 28% slower than slice::sort. The baseline is a full sort; std's select_nth_unstable followed by sorting the prefix, the standard way to get the k smallest today, was not measured.

**Why tier C:** First-party libtest bench output from 2018 with the bench code in the crate, but no hardware or rustc version.

## Use it when

- You need the first k items in order from a large unsorted iterator and want an iterator API

## Skip it when

- You will consume all items: slice::sort_unstable is faster
- You can use std's select_nth_unstable plus sorting the prefix, or a BinaryHeap, without a dependency

## How it is fast

It collects the input, then runs quicksort depth-first and pauses after each element is placed, so partitions beyond the items you consume are never sorted.

## What it costs

- Holds the whole input in memory before yielding the first item
- Quicksort worst case is quadratic on adversarial input

## Problems with the evidence

- 2018 numbers on an old nightly; std sort has been replaced (driftsort and ipnsort in Rust 1.81) since
- Compared against a full sort, not against select_nth_unstable (stable since Rust 1.49)
- No hardware stated

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-08</summary>

> To test performance we compare it against sorting the full vector, using the `sort` function from the standard library, and also against `std::collections::BinaryHeap`.  First we compare what happens when sorting the entire vector:  ``` test benches::c_heap_bench     ... bench:   3,703,166 ns/iter (+/- 454,189) test benches::c_lazy_bench     ... bench:   3,961,047 ns/iter (+/- 603,083) test benche…
>
> — [github.com/benashford/rust-lazysort/blob/be2db80af0759f02019c5246ed…](https://github.com/benashford/rust-lazysort/blob/be2db80af0759f02019c5246edf855ce0b8bdf7f/README.md)

> The first 1,000 out of 50,000:  ``` test benches::a_heap_bench     ... bench:     366,767 ns/iter (+/- 55,393) test benches::a_lazy_bench     ... bench:     171,923 ns/iter (+/- 52,784) test benches::a_standard_bench ... bench:   3,055,734 ns/iter (+/- 348,407) ```  The lazy approach is quite a bit faster; this is due to the 50,000 only being sorted enough to identify the first 1,000, the rest rem…
>
> — [github.com/benashford/rust-lazysort/blob/be2db80af0759f02019c5246ed…](https://github.com/benashford/rust-lazysort/blob/be2db80af0759f02019c5246edf855ce0b8bdf7f/README.md)

</details>
