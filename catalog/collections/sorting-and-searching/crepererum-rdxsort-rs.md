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

**Why tier C:** First-party tables in the crate docs, from #[bench] code in the repository, with no hardware, toolchain or date; the outside data points are a line in the pdqsort crate's README and the voracious_radix_sort docs' one-run 2019 tables.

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
- Independent: the voracious_radix_sort 0.1.0 docs (November 2019, a competing radix sort; one run per test on an Intel i5-7500 with target-cpu=native) sorted 100 million u64 with rdxsort 0.3.0 in 2.84 s against 3.37 s for sort_unstable and 10.12 s for the stable sort on uniform data, but rdxsort was 1.6x slower than sort_unstable on normally distributed data and 16.9x slower on Zipf data (5.59 s vs 0.33 s) (derived from page data).
- Independent: Crate Race (Veniamin Ilmer, unaffiliated; bencher, Intel Core i5-6600, Windows 7, rustc 1.31.1, results committed January 2019) sorted 10,000 u32 with rdxsort 0.3.0 against std's sort_unstable: 164.252 vs 215.558 us on shuffled input, the fastest crate in that column, but 201.081 vs 6.265 us on already sorted and 201.035 vs 8.871 us on reversed input, and 1.466 vs 0.037 us for a single element.

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-10</summary>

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

> All tests have been done on a i5 7500 3.4GHz 6MB cache L3 with 40GB DDR4 RAM (november 2019) with RUSTFLAGS="-C target-cpu=native".
>
> — [docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html](https://docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html)

> Only one run has been done by test.
>
> — [docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html](https://docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html)

> RdxSort version 0.3.0
>
> — [docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html](https://docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html)

> For u64 100_000_000 integers
>
> — [docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html](https://docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html)

> Distribution Voracious DLSD Rust Std Rust Unstable RdxSort* AFSort*
>
> — [docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html](https://docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html)

> Uniform 1_969_984 1_393_206 10_124_103 3_372_091 2_842_670 4_060_710
>
> — [docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html](https://docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html)

> Zipf 352_684 1_315_713 5_584_313 331_330 5_587_266 2_155_202
>
> — [docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html](https://docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html)

> Normal (SD 10^6) 1_863_536 3_008_335 9_675_911 2_454_208 3_874_521 4_482_161
>
> — [docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html](https://docs.rs/voracious_radix_sort/0.1.0/voracious_radix_sort/index.html)

> | **std** | 0.037 | *6.265* | *8.871* | 215.558 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/README.md)

> | **[rdxsort](https://crates.io/crates/rdxsort)** | 1.466 | 201.081 | 201.035 | *164.252* |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/README.md)

> Speed units are in microseconds per iteration. Less is better.
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/README.md)

> rdxsort = "0.3.0"
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/README.md)

> rustc 1.31.1 (b6c32da9b 2018-12-18)
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/README.md)

> test_vec.sort_unstable();
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/_std.rs)

> test_vec.rdxsort();
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/vec_intsort/_rdxsort.rs)

</details>
