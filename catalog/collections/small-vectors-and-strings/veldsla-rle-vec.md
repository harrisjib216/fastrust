# rle_vec (run-length encoded vector)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Vec-like container that stores runs of identical values to save memory; its own benchmarks show it slower than Vec for most operations.

| | |
|---|---|
| **Beats** | Vec<T> |
| **Claimed result** | Faster than Vec only in narrow cases: creating a long run of equal values from an iterator 15 vs 7,683 ns/iter; removing at run midpoints without breaking runs 184,023 vs 270,981 ns; inserting without breaking a run 171,507 vs 191,124 ns. Slower elsewhere, on 1000 runs of 10 values: random access 34,999 vs 499 ns; iteration 19,773 vs 4,981 ns; set at run midpoints 34,844 to 177,418 vs 908 ns; creation from a slice 6,076 vs 894 ns. |
| **Workload** | Create, iterate, randomly index, set, insert and remove on vectors of 1000 runs of 10 values and of 10,000 equal or unique values, RleVec vs Vec |
| **Metric** | time per benchmark iteration (ns/iter) |
| **Measured** | 2016-12 |
| **Last commit** | 2021-02-19 |
| **Platforms** | Any platform Rust targets |
| **Install** | cargo add rle_vec |
| **Links** | [repository](https://github.com/veldsla/rle_vec) · [documentation](https://docs.rs/rle_vec) · [benchmark](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md) |

## Verdict

Its own 2016 benchmarks show RleVec beating Vec only in narrow cases (building one long run of equal values from an iterator, removing or inserting inside runs without splitting them) and losing everywhere else: about 4x slower to iterate and 70x slower at random access. It is a memory-saving structure, not a speed-up.

**Why tier C:** First-party cargo bench output with the benchmarks in the repository; no hardware or toolchain stated.

## Use it when

- Data has long runs of identical values and memory matters more than access speed

## Skip it when

- You index randomly or mutate in place: random access and set were far slower than Vec in the README's run

## How it is fast

Each run of equal values is stored once with its extent, so long runs collapse to one entry and pushing a repeated value only extends a run; indexing becomes a binary search over the runs.

## What it costs

- Indexing is O(log n) in the number of runs instead of O(1)
- Setting or inserting a value that splits a run costs O(n) moves

## Problems with the evidence

- 2016 run with no hardware or toolchain
- The README warns that some benchmarks include reallocations

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> rle_create_10_000_equal_values_from_iter     ... bench:          15 ns/iter (+/- 1)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> vec_create_10_000_equal_values_from_iter     ... bench:       7,683 ns/iter (+/- 547)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> test rle_remove_runmids_non_breaking_1000_runs_of_10_values ... bench:     184,023 ns/iter (+/- 5,367)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> test vec_remove_runmids_1000_runs_of_10_values              ... bench:     270,981 ns/iter (+/- 6,258)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> rle_insert_runmids_non_breaking_1000_runs_of_10_values ... bench:     171,507 ns/iter (+/- 2,669)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> vec_insert_runmids_1000_runs_of_10_values              ... bench:     191,124 ns/iter (+/- 5,439)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> rle_random_access_1000_runs_of_10_values ... bench:      34,999 ns/iter (+/- 632)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> vec_random_access_1000_runs_of_10_values ... bench:         499 ns/iter (+/- 11)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> rle_iterate_1000_runs_of_10_values       ... bench:      19,773 ns/iter (+/- 481)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> vec_iterate_1000_runs_of_10_values       ... bench:       4,981 ns/iter (+/- 2,171)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> test rle_set_runmids_breaking_1000_runs_of_10_values     ... bench:     177,418 ns/iter (+/- 2,718)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> test rle_set_runmids_non_breaking_1000_runs_of_10_values ... bench:      34,844 ns/iter (+/- 528)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> test vec_set_runmids_1000_runs_of_10_values              ... bench:         908 ns/iter (+/- 11)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> rle_create_1000_runs_of_10_values_from_slice ... bench:       6,076 ns/iter (+/- 324)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> vec_create_1000_runs_of_10_values_from_slice ... bench:         894 ns/iter (+/- 45)
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

> Warning, some test involves reallocations.
>
> — [github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b834…](https://github.com/veldsla/rle_vec/blob/6f215bfb8501a905bfb142784196254b8346e15f/README.md)

</details>
