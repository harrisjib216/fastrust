# rdxsort (LSD radix sort)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> LSD radix sort for primitive types; 3x to 22x faster than std's 2016 stable sort on 100k narrow keys, but slower than pdqsort on 64-bit keys.

| | |
|---|---|
| **Beats** | std's sort_by of 2016 (the stable merge sort; std had no unstable sort until Rust 1.20) |
| **Claimed result** | ns per sort of uniform random data, rdxsort vs std, 100k elements: bool 216,809 vs 4,900,426, u8 367,240 vs 7,816,775, u16 866,833 vs 6,291,101, u32 2,051,413 vs 6,395,163 and u64 4,393,579 vs 7,216,868 (about 22.6x, 21.3x, 7.3x, 3.1x and 1.6x); 1k elements, u64 47,739 vs 33,204 (std about 1.4x faster). Ratios derived from page data. pdqsort crate README, 10 million u64: rdxsort 602 ms, pdqsort 370 ms, slice::sort 668 ms. |
| **Workload** | Sorting a fresh clone of 1k, 10k or 100k uniformly random values of each primitive type (bool, char, f32, f64, 8- to 64-bit integers) with rdxsort, the quicksort crate and std's sort_by, under nightly #[bench]. |
| **Metric** | time (ns per sort) |
| **Toolchain** | nightly rustc (version not stated), cargo bench --features unstable |
| **Measured** | 2016-08 |
| **Last commit** | 2016-10-09 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add rdxsort (0.3.0) |
| **Links** | [repository](https://github.com/crepererum/rdxsort-rs) · [documentation](https://docs.rs/rdxsort) · [benchmark](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs) |

## Verdict

Its own 2016 tables show it beating std's stable sort of the time by about 22x on bool and 7x on u16 at 100k elements, but losing on 64-bit integers at 1k. In the pdqsort crate's 2017 table rdxsort took 602 ms for 10 million u64 against 370 ms for pdqsort, the algorithm std adopted as sort_unstable in Rust 1.20. Nothing has been published against the current std sorts, and the crate has been unmaintained since 2016.

**Why tier C:** First-party tables in the crate docs, from #[bench] code in the repository, with no hardware, toolchain or date; the one outside data point is a line in the pdqsort crate's README.

## Use it when

- Large slices of bools or 8- and 16-bit integers, where its 2016 tables show a 7x to 22x lead over the stable sort of the time.

## Skip it when

- 64-bit keys: std's sort was faster at 1k elements, and pdqsort, which became sort_unstable, beat it 370 ms to 602 ms on 10 million u64.
- Floats that may be NaN: they are not supported.
- You want a maintained radix sort: radsort and voracious_radix_sort publish numbers against the current sort_unstable.

## How it is fast

A least-significant-digit radix sort: each round distributes the elements into buckets by one digit, so the cost grows with the number of rounds a type needs rather than with n log n comparisons. Signed integers and floats are split into negative and positive parts and sorted as unsigned values, and tuples and arrays chain the rounds of their fields.

## What it costs

- Allocates two sets of bucket vectors for every sort.
- Custom types need a hand-written Rdx implementation (bucket count, round count and bucket function).

## Problems with the evidence

- All numbers are from 2016-2017, against std's stable merge sort and the pdqsort crate, with no hardware or toolchain stated; std's sort_unstable is now ipnsort (Rust 1.81).
- Each benchmark iteration clones the input Vec, and that time is included for every algorithm.
- Unmaintained since 2016.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> //! ### Large (100'000 elements)
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs)

> //! | `bool` | `815,653` | **`216,809`** | `4,900,426` |
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs)

> //! | `u8` | `3,681,361` | **`367,240`** | `7,816,775` |
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs)

> //! | `u16` | `8,272,903` | **`866,833`** | `6,291,101` |
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs)

> //! | `u32` | `8,193,408` | **`2,051,413`** | `6,395,163` |
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs)

> //! | `u64` | `8,179,078` | **`4,393,579`** | `7,216,868` |
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs)

> //! | `u64` | **`32,986`** | `47,739` | `33,204` |
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs)

> //! For small data sets Radix Sort can be an advantage for data types with up to 32 bits size. For //! 64 bits, standard library sorting should be preferred.
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs)

> //! - [standard library](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.sort_by)
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs)

> //! - **floats:** splitting of data into positive and negative numbers and treating the two //!   ranges as unsigned integer values. `NaN`s are not supported!
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/src/lib.rs)

> let data2 = data.clone();
>
> — [github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101d…](https://github.com/crepererum/rdxsort-rs/blob/c6549712cb893cd8a7e4ad24f101db06e186ed7e/benches/sort.rs)

> Sorting 10 million random numbers of type u64: Sort Time pdqsort 370 ms slice::sort 668 ms quickersort 777 ms rdxsort 602 ms
>
> — [docs.rs/crate/pdqsort/1.0.3](https://docs.rs/crate/pdqsort/1.0.3)

> We've added a new trio of sorting functions to the standard library:
>
> — [blog.rust-lang.org/2017/08/31/Rust-1.20/](https://blog.rust-lang.org/2017/08/31/Rust-1.20/)

</details>
