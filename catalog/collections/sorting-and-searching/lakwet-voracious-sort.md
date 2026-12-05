# voracious_radix_sort (MSD/LSD radix sorts)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Radix sorts for Rust primitives; 2.x beats Rust 1.100's sort_unstable about 2.6x to 3.7x on random u32 and char and about 30x on u16 at a million keys.

| | |
|---|---|
| **Beats** | slice::sort_unstable of Rust 1.100.0 (ipnsort, std's unstable sort since 1.81); for bool also slice::sort (driftsort). The 1.x results were against the pre-1.81 std sorts (pdqsort and the TimSort-style merge sort). |
| **Claimed result** | Against slice::sort_unstable of Rust 1.100.0, uniform keys, AMD Ryzen 9 3950X, generic build, ns per key: u32 3.11 vs 11.28 at ten thousand keys, 5.62 vs 14.89 at a million and 6.75 vs 17.86 at 30 million; u16 0.63 vs 19.32 at a million; char 3.61 vs 13.20 at a million (about 3.6x, 2.6x, 2.6x, 31x and 3.7x; ratios derived from page data). Across four machines and both builds, sort_unstable wins at most 8 of 735 cells per u32/i32 run, 4 of 465 per u16/i16 run and 3 of 480 per char run; bool cells are a median 20 to 52 times faster than sort_unstable. Against the best rival in each cell, mostly blazing-radix, voracious wins 73% of u32/i32 cells, 75% of u16/i16 cells and 87% of char cells. |
| **Workload** | Single-threaded voracious_sort (2.1.2 for u16/i16, 2.1.3 for u32/i32 and bool, 2.1.4 for char) against std sort_unstable, voracious 1.2.2 and the fastest other crates (blazing-radix, turbosort, glidesort, radsort): 31 distributions per 16-bit type, 49 per 32-bit type, 13 for bool and 32 for char, at 15 sizes from 500 to 30 million keys. Cold calls (fresh arrays and fresh buffer pages, each array sorted once), median of 11 measurements; a cell is a tie within 3% or 2 ns per sort. Measured 27 November to 2 December 2026. |
| **Metric** | time (ns per key); cells won / tied / lost |
| **Hardware** | AMD Ryzen 9 3950X (Zen 2); Intel Core i5-4690K (Haswell); Intel Core Ultra 9 185H (no char run; generic build only for u32/i32); Qualcomm Snapdragon X Elite X1E80100; Apple M3 Pro (u16/i16 only, generic build of 2.1.1) |
| **OS** | Linux (Ubuntu 26.04.1 on the Ryzen, Ubuntu 18.04.4 on the i5-4690K); Windows 10.0.26200/26300 (Core Ultra, Snapdragon); macOS 26.7.3 (M3 Pro) |
| **Toolchain** | rustc 1.100.0 (0ef1bc386 2026-11-09), release; generic build (x86-64 baseline, or ARMv8 with NEON) and -C target-cpu=native (AVX2 and BMI2 on x86) |
| **Measured** | 2026-11 |
| **Adoption** | 78 stars |
| **Last commit** | 2026-12-02 |
| **Platforms** | All Rust targets (CI on Linux, Windows and macOS); SIMD paths use AVX2 (detected at run time) or NEON; the multithread sort uses rayon behind the voracious_multithread feature |
| **Install** | cargo add voracious_radix_sort (2.1.4; MSRV 1.88) |
| **Links** | [repository](https://github.com/lakwet/voracious_sort) · [documentation](https://docs.rs/voracious_radix_sort) · [benchmark](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md) |

## Verdict

Against the current std sort_unstable, the 2.x sort is about 2.6x to 3.7x faster on uniform u32 and char from ten thousand keys and about 30x on u16 at a million keys, and std wins at most a handful of cells per run, on four machines in both generic and native builds. The results cover only u16/i16, u32/i32, char and bool; 64- and 128-bit integers, u8, floats, sorts by key and the multithread sort have no published numbers against post-1.81 std.

**Why tier A:** The benchmark harness is in the repository (make bench-type, make bench-16) and every result file states the CPU, caches, OS, rustc version and target features; generic and target-cpu=native builds are both published. First-party, with no independent reproduction.

## Use it when

- Sorting arrays of u16/i16, u32/i32, char or bool from a few thousand keys up; the widest margins are on nearly sorted inputs, few distinct values and narrow ranges.
- Any array of 16-bit keys: a comparison sort was 4 to 30 times slower at every measured size.

## Skip it when

- You need measured evidence for u64, u128, floats or structs sorted by key: 2.x has published no results for them against the current std sorts.
- Small arrays (500 to 1,000 keys) dominated by one value: std's sort_unstable wins some of these, 1.3 to 2.4 times faster on the Intel machines for u16/i16.
- Sorting by very wide keys (random u128 such as UUIDs or hashes) whose range needs more than 128 - log2(n) bits: voracious_sort_by_key falls back to std's sort_by_key.
- Threads with small stacks: large u16/i16 arrays use up to 256 KiB of stack.
- Memory is tight: plan for a buffer as large as the array.
- Strings, or orders that can't be encoded as an unsigned integer key.

## How it is fast

Each key type has its own chain of decisions: very small arrays go to sorting networks (in SIMD registers for u32/i32) and merges; sorted or reversed arrays are found in one scan; then the shape of the array (nearly sorted, few distinct values, narrow range, heavy duplicates, long runs) picks a counting sort, an LSD, diverting-LSD or MSD radix sort, a merge of the runs, or std's sort where that is faster. Radix passes place keys by their bits in linear work instead of comparing them, and the thresholds follow the cache sizes read at run time.

## What it costs

- Some paths allocate a buffer as large as the array per call; the sort also uses up to 256 KiB of stack for u16/i16 arrays of 131,072 keys or more and a few tens of KiB for small u32, i32 and char arrays.
- Version 2.0 broke the API: Radixable is gone, structs sort with voracious_sort_by_key, custom keys implement SortKey, and the MSRV is 1.88.
- unsafe code and run-time CPU-feature dispatch (AVX2, NEON); the test suite runs it under Miri and fuzzing.
- 2.x is young (first released November 2026); the author points to 1.2.2 for those who prefer a version used for years.

## Problems with the evidence

- All 2.x numbers are the author's own, on a suite the author built and tuned against; most result files record "commit unknown", and the 32-bit and char files were written by release candidates whose headers read 2.1.2 and 2.1.3.
- Only u16/i16, u32/i32, char and bool have 2.x benchmark results. u8/i8, u64/i64, usize/isize, u128/i128, f32/f64, sorts by key and the multithread sort (still the unchanged 1.x code) have none against post-1.81 std.
- The old headline was against pre-1.81 std: voracious 1.2.0 (March 2023) sorted a million uniform u64 in 11.94 ns per item against 37.39 for the pdqsort-based sort_unstable and 58.89 for the old stable sort on the same Ryzen 3950X, with no rustc version or flags stated. Rust 1.81 replaced both with ipnsort and driftsort, and no u64 comparison against them has been published. On u32, voracious 1.2.2 still ran 7.85 against 14.89 ns per key for Rust 1.100.0's sort_unstable at a million keys.
- std is not the strongest rival: blazing-radix takes most of the cells voracious loses (1,132 of 1,642 on 32-bit keys), and on the 2014 Haswell voracious wins only 61% to 67% of 32-bit cells.
- The README's old line "It is way faster than Rust standard sort and Rust unstable sort" is gone; the 2.x README reports results per key family instead.

## Evidence

<details>
<summary>34 quotes from the sources, checked 2026-12-05</summary>

> | Ryzen | AMD Ryzen 9 3950X (Zen 2, 2019) | 32 KiB / 512 KiB / 16 MiB | Linux |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | Size | Machine | voracious generic | blazing-radix generic | turbosort generic | voracious native | blazing-radix native | voracious 1.2.2 | `sort_unstable` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | 10 000 | Ryzen | 3.11 | 3.42 | 5.56 | 2.79 | 3.53 | 4.44 | 11.28 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | 1 000 000 | Ryzen | 5.62 | 5.24 | 8.23 | 6.23 | 5.85 | 7.85 | 14.89 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | 30 000 000 | Ryzen | 6.75 | 10.47 | 11.42 | 7.69 | 10.78 | 9.61 | 17.86 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> A comparison sort is 2 to 4 times slower from 10 000 keys.
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> Against each rival alone, cells lost out of 735 (`u32` / `i32`):
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | `sort_unstable` | generic | 4 / 4 | 4 / 5 | 5 / 4 | 5 / 5 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | | native | 4 / 4 | 8 / 6 | - | 5 / 5 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> Over the 10 290 cells, voracious is the fastest on **7 502 (73 %)**, ties
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> blazing-radix is the rival that matters (1 132 of the 1 642 cells lost),
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> (195 / 195 each): the median cell is 20 to 52 times faster than
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> | Size | Machine | voracious 2.1.2 generic | blazing-radix generic | voracious 2.1.2 native | blazing-radix native | voracious 1.2.2 | `sort_unstable` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> | 1 000 000 | Ryzen | 0.63 | 0.86 | 0.61 | 0.85 | 1.69 | 19.32 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> A comparison sort is 4 to 30 times slower at every size: on 16-bit keys a radix sort is the right tool.
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> Against each rival alone, cells lost out of 465 (`u16` / `i16`):
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> | `sort_unstable` | generic | 3 / 3 | 4 / 4 | 4 / 4 | 2 / 4 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> | | native | 1 / 3 | 4 / 4 | 4 / 4 | 2 / 3 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> voracious is the fastest on **5 547 (75 %)**
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> `Sparse 90%` and `FakeZipf` at 500 and 1 000 keys: the standard library's sort (or voracious 1.2.2) is 1.3 to 2.4 times faster on the Intel machines
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_16_bits_keys_benchmark_results.md)

> | Size | Machine | voracious generic | blazing-radix generic | radsort | voracious native | blazing-radix native | voracious 1.2.2 | `sort_unstable` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> | 1 000 000 | Ryzen | 3.61 | 4.61 | 7.41 | 3.34 | 5.28 | 5.34 | 13.20 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> Against each rival alone, cells lost out of 480 (generic / native):
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> | `sort_unstable` | 1 / 1 | 3 / 1 | 3 / 3 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> Over the 2 880 cells, voracious is the fastest on **2 516 (87 %)**, ties on
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> All machines built with rustc 1.100.0 (0ef1bc386 2026-11-09).
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> | `slice::sort_unstable` (std) | Rust 1.100.0 | `u32`, `i32`, `bool` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> | `slice::sort` (std) | Rust 1.100.0 | `bool` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> Generic: the default build (`x86-64` baseline, or ARMv8 with NEON); native: `-C target-cpu=native`.
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> The multithread sort (`voracious_mt_sort`, peeka sort) has **not been reworked at all yet**: in 2.0 it is the code of 1.x, unchanged.
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> === Test u64 ===	Trait Vora Uns or stable		Trait Vora MT		Rust Uns		Rust Std		Rayon pll uns
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_1_2_0/benchmark_results_trait_u64)

> Array size: 1_000_000
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_1_2_0/benchmark_results_trait_u64)

> -- Unif       :11935us	5357ns	(11.94ns)	5938us	2690ns	(5.94ns)	37385us	17148ns	(37.39ns)	58894us	26339ns	(58.89ns)	6876us	3337ns	(6.88ns)
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_1_2_0/benchmark_results_trait_u64)

> CPU: AMD Ryzen 3950x 16c/32t
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_1_2_0/computer_spec)

</details>
