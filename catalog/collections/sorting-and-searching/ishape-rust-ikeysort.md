# i_key_sort (iKeySort bin sort)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Single-pass bin sort keyed by an extracted integer; 1.2x to 3.1x faster than std sort_unstable on the author's segment-sorting runs.

| | |
|---|---|
| **Beats** | slice::sort_unstable_by and slice::sort_by with a comparator (rayon's par_sort_unstable_by and par_sort_by for the parallel variant) |
| **Claimed result** | Seconds per sort of geometric segments keyed by start point (x, y). Random input, 16-byte elements: 100,000 elements bin_sort 0.002610 vs sort_unstable 0.003197; 1,000,000 elements 0.024275 vs 0.040153; 10,000,000 elements 0.244938 vs 0.603355. 40-byte elements, 10,000,000: 0.417369 vs 1.310609. Checkerboard, 64,000,000 16-byte elements: 1.626500 vs 3.330774. Parallel, random 100,000 16-byte: par_bin_sort 0.001300 vs rayon par_sort_unstable 0.001246. bin_sort is 1.2x to 3.1x faster than std sort_unstable (derived from page data). |
| **Workload** | Sorting copies of 2D line segments (16, 24 or 40 bytes each) by start point, for checkerboard, random and spiral layouts at 40,000 to 64,000,000 elements, averaged over repeated runs |
| **Metric** | wall time per sort (seconds) |
| **Last commit** | 2026-10-13 |
| **Platforms** | Any Rust target; parallel sorting needs the allow_multithreading feature |
| **Install** | cargo add i_key_sort |
| **Links** | [repository](https://github.com/ishape-rust/ikeysort) · [documentation](https://docs.rs/i_key_sort) · [benchmark](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md) |

## Verdict

In the author's tables the single-threaded bin sort beat std's sort_unstable_by in all 27 cells, by 1.2x on 100,000 random 16-byte elements up to 3.1x on 10 million random 40-byte elements (derived from page data). The parallel variant is not a clear win over rayon: rayon's par_sort_unstable was fastest in seven of the nine random-input cells (derived from page data).

**Why tier C:** The harness that prints these timings is in the repository, but the README gives no CPU, OS, rustc version, units or date; first-party.

## Use it when

- Elements can be ordered by one or two integer keys extracted cheaply, such as coordinates or IDs
- Large arrays sorted on one thread

## Skip it when

- The order needs a general comparator with no integer key
- You already sort in parallel with rayon on random data, where par_sort_unstable was usually as fast or faster

## How it is fast

Instead of comparing elements or making one counting pass per digit like a classic radix sort, it maps each element's integer key straight into one of a power-of-two number of buckets in a single pass, then finishes each bucket with a counting or comparison sort on the remaining key. Fewer passes over memory and no comparator calls on the first pass are where it gains on comparison sorts.

## What it costs

- Needs an integer key extractor, and the buffered variants need scratch memory

## Problems with the evidence

- No hardware, OS, rustc version or units in the README; the harness divides elapsed seconds by the repetition count
- Benchmarks by the crate's author on one workload (geometric segments)
- An independent single-threaded comparison by the author of the competing blazing-radix (Apple M4 Pro, Rust 1.98.1, October 2026, i_key_sort 0.12.0) sorted 1,048,576 random keys and had i_key_sort slowest of six radix sorts on u32, u64 and f32 (7.21, 7.62 and 11.1 ms, against 2.68 to 4.03, 3.90 to 6.23 and 3.74 to 5.13 ms for radsort, rdst, voracious_radix_sort and turbosort); std's sort was not in that table.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> It combines binning and counting sort ideas: instead of multiple digit passes, it maps elements directly into power-of-two buckets in a single step, with optional parallel execution.
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> | size         | sort_stable | sort_unstable | par_sort_stable | par_sort_unstable | bin_sort | par_bin_sort |
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> **Large N (64,000,000 elements)**
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> | 16 bytes     | *4.534396*  | *3.330774*    | *1.567763*      | *1.148979*        | *1.626500* | ***0.826504*** |
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> **Small N (100,000 elements)**
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> | 16 bytes     | *0.004663*  | *0.003197*    | *0.001784*      | ***0.001246***    | *0.002610* | *0.001300* |
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> **Medium N (1,000,000 elements)**
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> | 16 bytes     | *0.058683*  | *0.040153*    | *0.021345*      | *0.012079*        | *0.024275* | ***0.010760*** |
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> **Large N (10,000,000 elements)**
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> | 16 bytes     | *0.490327*  | *0.603355*    | *0.200557*      | *0.123935*        | *0.244938* | ***0.120322*** |
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> | 40 bytes     | *1.067161*  | *1.310609*    | *0.500217*      | ***0.294828***    | *0.417369* | *0.308985* |
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/iKeySort/README.md)

> data.sort_unstable_by(|s0, s1| s0.cmp_by_start(s1));
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/performance/rust_app/src/solver/sort.rs)

> let duration = start.elapsed().as_secs_f64() / (n as f64);
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/performance/rust_app/src/solver/sort.rs)

> data.sort_by_two_keys(false, |s| s.start().x, |s| s.start().y);
>
> — [github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d16…](https://github.com/ishape-rust/ikeysort/blob/688424e09b7758d04e62e350160d164c7384f54b/performance/rust_app/src/solver/sort.rs)

> Libraries: radsort 0.1.1, rdst 0.20.14, voracious_radix_sort 1.2.0, turbosort 0.2.1 and i_key_sort 0.12.0.
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

> Apple M4 Pro, Rust 1.98.1, measured 2026-10-17.
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

> | u32 | **2.03** | 3.02 | 2.89 | 4.03 | 2.68 | 7.21 |
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

> | u64 | **2.69** | 6.23 | 5.19 | 3.90 | 4.61 | 7.62 |
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

> | f32 | **2.34** | 3.99 | 3.94 | 5.13 | 3.74 | 11.1 |
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

</details>
