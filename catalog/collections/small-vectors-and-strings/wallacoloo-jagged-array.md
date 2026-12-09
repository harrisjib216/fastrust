# jagged_array (flat jagged 2D array, against Vec<Vec<T>>)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> A jagged 2D array stored in one flat buffer with row offsets that was 1.1x to 1.4x faster than Vec<Vec<u32>> in its own 2017 benchmarks.

| | |
|---|---|
| **Beats** | Vec<Vec<u32>> |
| **Claimed result** | cargo bench, Jagged2<u32> vs Vec<Vec<u32>>: element access 109 vs 122 ns/iter, collect 2,619 vs 3,638 ns/iter, flat_len 0 vs 50 ns/iter, serde round trip 343,839 vs 378,089 ns/iter; about 1.1x to 1.4x outside flat_len (derived from page data) |
| **Workload** | Building from an iterator of rows, indexed element access, total element count and serde serialization of the same jagged data |
| **Metric** | time per iteration (libtest #[bench], ns/iter) |
| **Measured** | 2017-05-23 |
| **Last commit** | 2017-05-27 |
| **Platforms** | Any target Rust supports |
| **Install** | cargo add jagged_array |
| **Links** | [repository](https://github.com/wallacoloo/jagged_array) · [documentation](https://docs.rs/jagged_array) · [benchmark](https://github.com/wallacoloo/jagged_array/blob/e7d5d37ec37c1d0998b82b48cd55583eba57431b/Readme.md) |

## Verdict

The README's benchmarks show Jagged2 ahead of Vec<Vec<u32>> on every operation measured, but by only 1.1x to 1.4x apart from flat_len, which it stores rather than computes. That is the size of win expected from one allocation instead of one per row, and nothing contradicts it.

**Why tier C:** First-party cargo bench output with the benchmark file in the repository, but no hardware or compiler version.

## Use it when

- You build a ragged table once and then read it many times
- Per-row allocation shows up in profiles

## Skip it when

- Rows grow or shrink after construction; the layout is fixed once built
- The gain of 10% to 40% doesn't justify an unmaintained dependency

## How it is fast

All elements live in one contiguous allocation with a table of row boundaries, so building needs two allocations instead of one per row, rows sit next to each other in memory, and the total length is stored instead of summed.

## What it costs

- Row lengths are fixed after building
- A builder or iterator is needed to construct it

## Problems with the evidence

- Small benchmarks from 2017 with no hardware or compiler stated
- Unmaintained since May 2017

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> test bench_access_jag   ... bench:         109 ns/iter (+/- 4) test bench_access_vec   ... bench:         122 ns/iter (+/- 4) test bench_collect_jag  ... bench:       2,619 ns/iter (+/- 177) test bench_collect_vec  ... bench:       3,638 ns/iter (+/- 854) test bench_flat_len_jag ... bench:           0 ns/iter (+/- 0) test bench_flat_len_vec ... bench:          50 ns/iter (+/- 5) test bench_serde_j…
>
> — [github.com/wallacoloo/jagged_array/blob/e7d5d37ec37c1d0998b82b48cd5…](https://github.com/wallacoloo/jagged_array/blob/e7d5d37ec37c1d0998b82b48cd55583eba57431b/Readme.md)

> `*_jag` indicates runtime for the `Jagged2<u32>` implementation, `*_vec` indicates runtime for `Vec<Vec<u32>>`.
>
> — [github.com/wallacoloo/jagged_array/blob/e7d5d37ec37c1d0998b82b48cd5…](https://github.com/wallacoloo/jagged_array/blob/e7d5d37ec37c1d0998b82b48cd55583eba57431b/Readme.md)

> This crate provides a jagged array, i.e. a type that is semantically equivalent to `Box<[Box<[T]>]>`, but implemented with better memory locality and fewer heap allocations.
>
> — [github.com/wallacoloo/jagged_array/blob/e7d5d37ec37c1d0998b82b48cd5…](https://github.com/wallacoloo/jagged_array/blob/e7d5d37ec37c1d0998b82b48cd55583eba57431b/Readme.md)

</details>
