# radsort (stable LSD radix sort by scalar keys)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Stable LSD radix sort for scalar keys; about 1.8x to 4x faster than Rust 1.100's sort_unstable on random i16 and char, but far slower on sorted, few-valued and bool input.

| | |
|---|---|
| **Beats** | slice::sort_unstable of Rust 1.100.0 (ipnsort, std's unstable sort since 1.81). The README's claim and its 2020 charts were against the pre-1.81 slice::sort and sort_unstable. |
| **Claimed result** | Against slice::sort_unstable of Rust 1.100.0, generic build, ns per key at a million keys (voracious_sort's 2.x suite): uniform i16 4.817 vs 19.021 on the Ryzen, 3.792 vs 15.500 on the Haswell and 2.255 vs 8.240 on the Snapdragon; uniform char 7.41 vs 13.20, 7.35 vs 17.70 and 3.14 vs 9.32 on the same machines (about 3.7x to 4.1x and 1.8x to 3.0x; ratios derived from page data). Slower where sort_unstable adapts to the input: sorted i16 6.117 vs 0.211, ASCII-like text as char 4.959 vs 3.137 and uniform bool 3.068 vs 2.412 on the Ryzen, and uniform bool 3.247 vs 0.873 on the Snapdragon. Across all runs radsort is faster than sort_unstable in 58% to 74% of the 465 i16 cells per run, 36% to 51% of the 480 char cells, and in none of the 195 bool cells on the Ryzen and the Snapdragon (derived from page data). |
| **Workload** | Single-threaded radsort::sort 0.1.1 against std sort_unstable in voracious_radix_sort's 2.x benchmark: i16 (31 distributions, harness 2.1.2), char (32 distributions, 2.1.4) and bool (13 distributions, 2.1.3), at 15 sizes from 500 to 30 million keys. Cold calls (fresh arrays and fresh buffer pages, each array sorted once), median of 11 measurements; a cell is a tie within 3% or 2 ns per sort. Measured 27 November to 2 December 2026. radsort's own charts (2020): random keys of every width, sorted with radsort::unopt::sort. |
| **Metric** | time (ns per key); cells won / tied / lost against sort_unstable |
| **Hardware** | AMD Ryzen 9 3950X (Zen 2); Intel Core i5-4690K (Haswell); Qualcomm Snapdragon X Elite X1E80100; Intel Core Ultra 9 185H and Apple M3 Pro (i16 only; the M3 Pro ran the generic build of the 2.1.1 harness). radsort's own charts: Intel i7-8750H at 2.2 GHz, Turbo Boost off. |
| **OS** | Linux (Ubuntu 26.04.1 on the Ryzen, Ubuntu 18.04.4 on the i5-4690K); Windows 10.0.26200/26300 (Core Ultra, Snapdragon); macOS 26.7.3 (M3 Pro). radsort's own charts: Windows 10. |
| **Toolchain** | rustc 1.100.0 (0ef1bc386 2026-11-09), release; generic build (x86-64 baseline, or ARMv8 with NEON) and -C target-cpu=native |
| **Measured** | 2026-11 |
| **Last commit** | 2024-08-19 |
| **Platforms** | All Rust targets; no_std, but needs an allocator |
| **Install** | cargo add radsort (0.1.1; MSRV 1.60) |
| **Links** | [repository](https://github.com/JakubValtar/radsort) · [documentation](https://docs.rs/radsort) · [benchmark](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md) |

## Verdict

Against the current sort_unstable, radsort is about 3.7x to 4.1x faster on uniform i16 and 1.8x to 3x on uniform char at a million keys, but it has no path for sorted or few-valued input: sort_unstable sorts a million sorted i16 about 29x faster, wins most text-like char inputs, and beats radsort on every bool cell on the Ryzen and the Snapdragon. Only i16, char and bool have been measured against post-1.81 std; the README's 'several times faster' rests on 2020 chart images against the old std sorts.

**Why tier A:** The numbers against std come from voracious_radix_sort's public benchmark harness (make bench-type, make bench-16), whose result files state the CPU, caches, OS, rustc version and target features. It is independent of radsort's author but run by the author of a competing radix sort. radsort's own benchmarks are chart images only.

## Use it when

- Large slices of random or widely spread 16-bit integers or code points: it was about 3.7 to 4.1 times faster than sort_unstable on uniform i16 and 1.8 to 3 times on uniform char at a million keys.
- You need a stable sort of structs by an integer, float or char key (or a tuple of them) in no_std code with an allocator.

## Skip it when

- The input is often sorted, nearly constant or has few distinct values: it has no presorted or counting path, and sort_unstable sorted a million sorted i16 about 29 times faster and won most text-like char inputs.
- Sorting bool: sort_unstable was faster in every cell on the Ryzen and the Snapdragon.
- Short slices, where its fixed cost per key byte dominates.
- You want the fastest radix sort: voracious_radix_sort, blazing-radix and turbosort were faster on nearly every input where they were measured side by side.

## How it is fast

An LSD radix sort with one-byte digits: for each byte of the key, a counting pass and a scatter into a buffer as large as the slice, so the work is linear in the length instead of n log n comparisons. Bytes that are the same in every key are skipped. Signed integers, floats, chars and bools are mapped to unsigned keys with the same order, and a tuple of keys sorts as one wider key.

## What it costs

- Allocates a buffer as large as the slice on every call (sort_by_cached_key allocates the keys and indices instead).
- No small-slice or presorted path: every call pays a fixed cost per key byte, about 452 ns to sort three u32 on an Apple M4 Pro in blazing-radix's run, and sorted input costs as much as random.
- Keys are limited to scalars and tuples of them; there is no comparator. Floats sort by bit order, with NaNs at either end depending on their sign bit.

## Problems with the evidence

- The numbers against std come from voracious_radix_sort's 2.x suite, built, tuned and run by the author of a competing crate whose sort beats radsort in nearly every cell; radsort is called through radsort::sort as published. Most result files record "commit unknown".
- Only i16, char and bool were measured against post-1.81 std. The harness keeps the fastest rivals per type from an earlier, unpublished run, and radsort was not among them for u8, u16, u32/i32 or 64-bit keys, so those, u128, floats and sort_by_key have no published numbers against the current std sorts.
- radsort's own evidence is seven chart images from 2020 (Criterion, Windows 10, i7-8750H) of radsort::unopt::sort on random keys against the pre-1.81 slice::sort and sort_unstable, with no numbers in text.
- On the Haswell, radsort was faster than sort_unstable on about half the char cells and even beat voracious on some wide code points; on the Ryzen and the Snapdragon it lost about 60% of the char cells to sort_unstable (derived from the result files).

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-05</summary>

> This sort can be several times faster than `slice::sort` and `slice::sort_unstable`, typically on large slices (hundreds of elements or more). It performs worse on short slices and when using wide keys (16 bytes).
>
> — [github.com/JakubValtar/radsort/blob/d073001916a6a3bce23d0ef89ea378d…](https://github.com/JakubValtar/radsort/blob/d073001916a6a3bce23d0ef89ea378d8e4f0ae40/README.md)

> As an optimization, the slice is sorted only by digits which differ between the keys.
>
> — [github.com/JakubValtar/radsort/blob/d073001916a6a3bce23d0ef89ea378d…](https://github.com/JakubValtar/radsort/blob/d073001916a6a3bce23d0ef89ea378d8e4f0ae40/README.md)

> Benchmarked with Criterion on Windows 10, i7-8750H @ 2.2 GHz (disabled Turbo Boost)
>
> — [raw.githubusercontent.com/wiki/JakubValtar/radsort/Benchmarks.md](https://raw.githubusercontent.com/wiki/JakubValtar/radsort/Benchmarks.md)

> ![Sorting random u16/i16](https://i.imgur.com/ocWalyT.png)
>
> — [raw.githubusercontent.com/wiki/JakubValtar/radsort/Benchmarks.md](https://raw.githubusercontent.com/wiki/JakubValtar/radsort/Benchmarks.md)

> | `slice::sort_unstable` (std) | Rust 1.100.0 | `u16`, `i16` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> | radsort | 0.1.1 | `i16` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> | radsort | 0.1.1 | `bool` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> All machines built with rustc 1.100.0 (0ef1bc386 2026-11-09).
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> cols,i16,size,gen,v2,std,v1,glidesort,blazing,radsort
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_2/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-i16-generic-202611280456.csv)

> row,i16,1000000,Unif,0.639,19.021,1.698,23.137,0.763,4.817
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_2/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-i16-generic-202611280456.csv)

> row,i16,1000000,Sorted,0.022,0.211,1.786,0.437,0.048,6.117
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_2/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-i16-generic-202611280456.csv)

> row,i16,1000000,Unif,1.551,15.500,2.661,27.246,1.886,3.792
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_2/intel-core-i5-4690k/bench-intel-core-i5-4690k-i16-generic-202611280237.csv)

> row,i16,1000000,Unif,0.503,8.240,1.362,13.727,0.631,2.255
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_2/snapdragon-x-12-core-x1e80100/bench-snapdragon-x-12-core-x1e80100-i16-generic-202611280309.csv)

> | Ryzen | AMD Ryzen 9 3950X (Zen 2, 2019) | 32 KiB / 512 KiB / 16 MiB | Linux |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> | Haswell | Intel Core i5-4690K (2014) | 32 KiB / 256 KiB / 6 MiB | Linux |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> | Snapdragon | Qualcomm Snapdragon X Elite X1E80100 (laptop, ARM, 2024) | 96 KiB / 12 MiB / - | Windows |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> | Size | Machine | voracious generic | blazing-radix generic | radsort | voracious native | blazing-radix native | voracious 1.2.2 | `sort_unstable` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> | 1 000 000 | Ryzen | 3.61 | 4.61 | 7.41 | 3.34 | 5.28 | 5.34 | 13.20 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> | | Haswell | 6.20 | 9.39 | 7.35 | 6.35 | 8.64 | 9.07 | 17.70 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> | | Snapdragon | 1.84 | 3.30 | 3.14 | 1.83 | 3.33 | 3.44 | 9.32 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> (radsort, voracious 1.2.2 and `sort_unstable`: generic build.)
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> radsort beats us from 1 000 to 10 000 keys on uniform and wide code points (1.34 to 1.65)
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_char_benchmark_results.md)

> row,char,1000000,ASCII text,0.438,3.137,0.665,6.818,0.539,4.959
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_4/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-char-generic-202612020330.csv)

> cols,bool,size,gen,v2,v1,std,std unstable,glidesort,radsort
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_3/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-bool-generic-202611301146.csv)

> row,bool,1000000,Unif,0.039,0.036,1.672,2.412,2.956,3.068
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_3/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-bool-generic-202611301146.csv)

> row,bool,1000000,Unif,0.040,0.029,1.488,0.873,1.954,3.247
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_3/snapdragon-x-12-core-x1e80100/bench-snapdragon-x-12-core-x1e80100-bool-generic-202611301056.csv)

> "u32" | "i32" => &["blazing", "turbosort", "glidesort"],
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/src/tests/bench/bench_cpu.rs)

> | u32 | 3 | **1.26** | 452 | 5.09 | 4.25 | 6.87 | 3.50 |
>
> — [github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a314…](https://github.com/metacircu1ar/blazing-radix/blob/016dd0c0dd02dcc7e762a3145a6bac2fd2f18a8b/README.md)

</details>
