# blazing-radix (adaptive hybrid radix sort)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Adaptive radix sort for integers and f32; about 1.5x to 2.8x faster than Rust 1.100's sort_unstable on a million random u32 and 9x to 22x on u16, slower on skewed duplicates.

| | |
|---|---|
| **Beats** | slice::sort_unstable of Rust 1.100.0 (ipnsort, std's unstable sort since 1.81), in a third-party run. The crate's own README compares it only with other radix-sort crates (radsort, rdst, voracious_radix_sort 1.2.0, turbosort 0.2.1, i_key_sort), never with std. |
| **Claimed result** | Against slice::sort_unstable of Rust 1.100.0, uniform keys, generic build, ns per key at a million keys: u32 5.24 vs 14.89 (Ryzen), 11.51 vs 17.70 (Haswell), 6.30 vs 14.24 (Core Ultra) and 5.33 vs 9.32 (Snapdragon); u16 0.86 vs 19.32 (Ryzen) and 1.85 vs 16.24 (Haswell); char sorted as u32 code points 4.61 vs 13.20 (Ryzen) (about 1.5x to 2.8x, 8.8x to 22x and 2.9x; ratios derived from page data). Slower on skewed duplicates: a million u32 with 90% zeros 6.454 vs 2.297 and with geometric duplicates (FakeZipf) 6.099 vs 1.579 (Ryzen). Across all runs blazing-radix is faster than sort_unstable in about 88% to 95% of the 16-bit cells, 80% to 87% of the 32-bit cells and 74% to 81% of the char cells (derived from page data). README, Apple M4 Pro, Rust 1.98.1: 1,374 wins in 1,374 workloads against five radix-sort crates, none of them std. |
| **Workload** | Single-threaded blazing_radix::radix_sort 0.1.0 (the allocating API; no reused scratch) against std sort_unstable in voracious_radix_sort's 2.x benchmark: u16/i16 (31 distributions), u32/i32 (49) and char (32, sorted by reinterpreting the slice as u32 code points), at 15 sizes from 500 to 30 million keys. Cold calls (fresh arrays and fresh buffer pages, each array sorted once), median of 11 measurements; a cell is a tie within 3% or 2 ns per sort. Measured 27 November to 2 December 2026. The README's suite: 1,374 workloads per build from 2 to 16,777,216 elements over nine types, against other radix-sort crates only. |
| **Metric** | time (ns per key); cells won / tied / lost against sort_unstable |
| **Hardware** | AMD Ryzen 9 3950X (Zen 2); Intel Core i5-4690K (Haswell); Intel Core Ultra 9 185H (no char run; generic build only for u32/i32); Qualcomm Snapdragon X Elite X1E80100; Apple M3 Pro (u16/i16 only, generic build of the 2.1.1 harness). README: Apple M4 Pro. |
| **OS** | Linux (Ubuntu 26.04.1 on the Ryzen, Ubuntu 18.04.4 on the i5-4690K); Windows 10.0.26200/26300 (Core Ultra, Snapdragon); macOS 26.7.3 (M3 Pro) |
| **Toolchain** | rustc 1.100.0 (0ef1bc386 2026-11-09), release; generic build (x86-64 baseline, or ARMv8 with NEON) and -C target-cpu=native. README: Rust 1.98.1, default release and -C target-cpu=native. |
| **Measured** | 2026-11 |
| **Last commit** | 2026-10-17 |
| **Platforms** | All Rust targets (CI on Linux, macOS and Windows); no dependencies |
| **Install** | cargo add blazing-radix (0.1.0; MSRV 1.88) |
| **Links** | [repository](https://github.com/metacircu1ar/blazing-radix) · [documentation](https://docs.rs/blazing-radix) · [benchmark](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md) |

## Verdict

Against the current sort_unstable it holds up: in voracious_sort's 2.x suite blazing-radix 0.1.0 is faster on most cells, about 1.5x to 2.8x on a million uniform u32 and about 9x to 22x on u16, though sort_unstable is about 2.8x to 3.9x faster on skewed duplicates. The README's own claim, the 'fastest single-threaded sorter in the galaxy' with 1,374 wins in 1,374 workloads, was measured against voracious 1.2.0 on one machine with no published benchmark code; voracious 2.x beats it on most cells in its author's suite.

**Why tier A:** The numbers against std come from voracious_radix_sort's public benchmark harness (make bench-type, make bench-16), whose result files state the CPU, caches, OS, rustc version and target features. That run is independent of blazing-radix's author but made by the author of a competing crate. The README's own tables state the machine and rustc version, but the repository has no benchmark code.

## Use it when

- Large slices of 16-bit integers: it was about 9 to 22 times faster than sort_unstable on a million uniform u16.
- Random or widely spread u32/i32 keys (or char, cast to u32 code points) from a few hundred keys up, on one thread.
- Repeated sorts: radix_sort_with_scratch reuses one buffer; the numbers above include the allocation inside each call.

## Skip it when

- The input is dominated by one or a few values (90% zeros, geometric duplicates, a few values with a late outlier): sort_unstable was about 2.8 to 3.9 times faster on a million such u32 on the Ryzen.
- You need measured evidence for u8, u64, i64 or f32 against std: only 16- and 32-bit integers and char were measured, and the README compares against other radix crates only.
- Sorting structs, u128, f64 or by a comparator: it sorts slices of primitive integers and f32 only.

## How it is fast

It picks among five techniques by size, key width, value range and existing order: an LSD radix sort with adaptive digit widths that skips bytes constant in every key, counting sorts for bytes, compact ranges and few distinct values, sorting networks for small arrays, merges of existing sorted runs, and insertion-based repair of nearly sorted input. Sorted, reversed and all-equal inputs are detected up front; the scratch buffer is left uninitialized.

## What it costs

- radix_sort allocates a buffer as large as the slice on every call; radix_sort_with_scratch takes a caller's buffer of at least the slice's length instead.
- Supports i8, u8, i16, u16, i32, u32, i64, u64 and f32 only (floats in total_cmp order); no u128, f64, char, structs or comparator.
- unsafe code inside a safe API; MSRV 1.88.

## Problems with the evidence

- The comparison with std comes from voracious_radix_sort's 2.x suite, run by the author of a competing crate who credits blazing-radix for several of voracious 2.1's ideas; blazing-radix is called through its plain radix_sort, as published. Most result files record "commit unknown".
- The README's 1,374 wins in 1,374 workloads are against voracious 1.2.0, turbosort 0.2.1, radsort, rdst and i_key_sort on one Apple M4 Pro, and the repository has no benchmark code to rerun them. In the 2.x suite voracious 2.x lost only 39 to 115 of 735 cells per 32-bit run, and 12 to 95 of 465 per 16-bit run, to blazing-radix.
- blazing-radix has no char API; the char numbers sort the slice reinterpreted as u32 code points.
- Only u16/i16, u32/i32 and char have numbers against post-1.81 std; u8/i8, u64/i64 and f32 have none.
- A new crate: one commit and one release (0.1.0) on 17 October 2026.

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-05</summary>

> *The fastest single-threaded sorter in the galaxy.*
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

> Apple M4 Pro, Rust 1.98.1, measured 2026-10-17.
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

> | Default release | 1,374 | 1,374 | 0 | 0 |
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

> Libraries: radsort 0.1.1, rdst 0.20.14, voracious_radix_sort 1.2.0, turbosort 0.2.1 and i_key_sort 0.12.0.
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

> Already-sorted, reversed and all-equal inputs are detected up front and finish early.
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

> | `slice::sort_unstable` (std) | Rust 1.100.0 | `u32`, `i32`, `bool` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> | blazing-radix | 0.1.0 | `u32`, `i32` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> | blazing-radix | 0.1.0 | `u16`, `i16` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> All machines built with rustc 1.100.0 (0ef1bc386 2026-11-09).
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> | Ryzen | AMD Ryzen 9 3950X (Zen 2, 2019) | 32 KiB / 512 KiB / 16 MiB | Linux |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | Core Ultra | Intel Core Ultra 9 185H (laptop, 2023) | 32 KiB / 2 MiB / 24 MiB | Windows |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | Size | Machine | voracious generic | blazing-radix generic | turbosort generic | voracious native | blazing-radix native | voracious 1.2.2 | `sort_unstable` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | 1 000 000 | Ryzen | 5.62 | 5.24 | 8.23 | 6.23 | 5.85 | 7.85 | 14.89 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | | Haswell | 9.74 | 11.51 | 9.76 | 10.02 | 11.38 | 12.89 | 17.70 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | | Core Ultra | 5.94 | 6.30 | 5.91 | - | - | 7.26 | 14.24 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | | Snapdragon | 4.05 | 5.33 | 4.36 | 3.49 | 3.99 | 4.71 | 9.32 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | blazing-radix | generic | 61 / 69 | 97 / 85 | 114 / 105 | 75 / 96 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | | native | 39 / 54 | 115 / 96 | - | 87 / 103 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> cols,u32,size,gen,v2,std,v1,glidesort,blazing,turbosort
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_3/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-u32-generic-202611292323.csv)

> row,u32,1000000,Sparse 90%,1.558,2.297,12.020,5.835,6.454,9.725
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_3/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-u32-generic-202611292323.csv)

> row,u32,1000000,FakeZipf,0.774,1.579,11.790,3.961,6.099,9.554
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_3/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-u32-generic-202611292323.csv)

> | Size | Machine | voracious 2.1.2 generic | blazing-radix generic | voracious 2.1.2 native | blazing-radix native | voracious 1.2.2 | `sort_unstable` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> | 1 000 000 | Ryzen | 0.63 | 0.86 | 0.61 | 0.85 | 1.69 | 19.32 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> | | Haswell | 1.55 | 1.85 | 1.50 | 1.84 | 2.65 | 16.24 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> | blazing-radix | generic | 12 / 35 | 62 / 67 | 59 / 76 | 46 / 59 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> | | native | 17 / 48 | 64 / 56 | 95 / 85 | 37 / 56 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> it is a recent radix sort with the same kind of engineering (several of its ideas are in voracious 2.1, with credit in the code).
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> | 1 000 000 | Ryzen | 3.61 | 4.61 | 7.41 | 3.34 | 5.28 | 5.34 | 13.20 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> // blazing takes no char: it sorts the code points (u32, same
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/src/tests/bench/bench_cpu.rs)

</details>
