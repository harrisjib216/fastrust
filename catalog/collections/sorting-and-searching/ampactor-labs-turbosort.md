# turbosort (radix sort with SIMD sorting networks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Radix sort with SIMD sorting networks for primitive numbers; 1.8x to 2.4x faster than Rust 1.100's sort_unstable on a million random u32, but slower on few distinct values.

| | |
|---|---|
| **Beats** | slice::sort_unstable (ipnsort, std's unstable sort since 1.81): Rust 1.97.0 in the README, Rust 1.100.0 in a third-party run. For sort_by_key, std's stable sort_by_key. |
| **Claimed result** | README (KVM guest, 4 vCPUs of an Intel Xeon at 2.80 GHz, Rust 1.97.0, code on main), random u32, ns per key for sort_unstable vs turbosort: 17.78 vs 10.02 at 1M and 21.49 vs 12.12 at 10M (1.77x), 7.63 vs 0.93 at 8 keys (8.18x). On the same VM the released 0.2.2 ran 1M u32 at 1.07x and 1M u64 at 0.64x of sort_unstable, before large passes streamed their writes (1.41x and 1.02x on main), and 65,536 copies of four random u64 values at 0.14x. Independent run of 0.2.2 against Rust 1.100.0's sort_unstable, generic build, a million uniform u32, ns per key: 8.23 vs 14.89 (Ryzen), 9.76 vs 17.70 (Haswell), 5.91 vs 14.24 (Core Ultra), 4.36 vs 9.32 (Snapdragon); uniform u16 4.486 vs 19.322 (Ryzen); four random u32 values 9.535 vs 1.730 (Ryzen) (about 1.8x to 2.4x, 4.3x and 0.18x; ratios derived from page data). turbosort is faster than sort_unstable in about 55% to 73% of the 735 cells per 32-bit run and 70% to 78% of the 465 cells per u16 run (derived from page data). |
| **Workload** | README: random u32, u64 and f32 cut into slices of 8 to 10M keys from about 4M keys (compare/, best of nine rounds), plus criterion groups for patterns, short-slice batches and sort_by_key on 32-byte records. Independent: turbosort::sort 0.2.2 in voracious_radix_sort's 2.x benchmark, u16 (31 distributions) and u32/i32 (49), at 15 sizes from 500 to 30 million keys; cold calls (fresh arrays and fresh buffer pages), median of 11 measurements; a cell is a tie within 3% or 2 ns per sort. Measured 27 to 30 November 2026. |
| **Metric** | time (ns per key); speed relative to sort_unstable; cells won / tied / lost |
| **Hardware** | README: KVM guest with 4 vCPUs of an Intel Xeon at 2.80 GHz (AVX2, AVX-512, 1 MiB L2 per core, 33 MiB L3); 0.2.1 tables on an Intel i7-8665U laptop. Independent: AMD Ryzen 9 3950X (Zen 2); Intel Core i5-4690K (Haswell); Intel Core Ultra 9 185H (generic build only for u32/i32); Qualcomm Snapdragon X Elite X1E80100; Apple M3 Pro (u16 only, generic build of the 2.1.1 harness). |
| **OS** | Independent: Linux (Ubuntu 26.04.1 on the Ryzen, Ubuntu 18.04.4 on the i5-4690K); Windows 10.0.26200/26300 (Core Ultra, Snapdragon); macOS 26.7.3 (M3 Pro). README: not stated. |
| **Toolchain** | README: Rust 1.97.0, cargo run --release. Independent: rustc 1.100.0 (0ef1bc386 2026-11-09), release; generic build (x86-64 baseline, or ARMv8 with NEON) and -C target-cpu=native. |
| **Measured** | 2026-10 |
| **Last commit** | 2026-10-26 |
| **Platforms** | All Rust targets; AVX2 networks on x86_64 (detected at run time with std), NEON on aarch64; no_std with sort_with_buffer |
| **Install** | cargo add turbosort (0.2.2; MSRV 1.75; the parallel feature adds rayon) |
| **Links** | [repository](https://github.com/ampactor-labs/turbosort) · [documentation](https://docs.rs/turbosort) · [benchmark](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md) |

## Verdict

The README measures against the post-1.81 sort_unstable and says where it loses. An independent run of the released 0.2.2 found a million uniform u32 sorted about 1.8x to 2.4x faster than Rust 1.100's sort_unstable on four machines, more than the README's own 1.07x for 0.2.2 on a Xeon VM. Both sources agree on the weak spots: few distinct values spread over the key range, where sort_unstable is about 4x to 7x faster (independent run and README), and random 64-bit keys, which only break even.

**Why tier A:** The benchmark code is in the repository (benches/sort_bench.rs, compare/, scripts/bench-machine.sh) and the README states the CPU, VM and Rust version. voracious_radix_sort's public harness, run by the author of a competing crate, measured the released 0.2.2 independently with CPU, OS, rustc and target features stated.

## Use it when

- Sorting slices of random u32, i32 or f32 from a few elements up: a million uniform u32 sorted 1.8 to 2.4 times faster than sort_unstable on four machines, and 8 to 16 keys about 7 to 8 times faster on the author's VM.
- Many short slices of 4-byte keys on x86_64 with AVX2 or on aarch64, where the SIMD networks run.
- Sorting records by an integer key with a reused SortByKeyBuffer, which the author measured faster than std's stable sort_by_key on random keys at every size.

## Skip it when

- Few distinct values spread over the key range (four or sixteen random values, 90% zeros, geometric duplicates): sort_unstable was about 4 to 6 times faster on a million such u32 on the Ryzen in the independent run and 7 times on 65,536 such u64 in the author's.
- Random 64-bit keys: at 1M they only break even with sort_unstable on the author's VM, and no independent run measured them.
- A CPU with AVX-512 where a C++ dependency is acceptable: vqsort was 1.6 to 2.4 times as fast as turbosort on random u32 from 128 elements up.
- x86 CPUs without AVX2: below 513 elements turbosort is core's sort_unstable there.

## How it is fast

It dispatches by length: 2 to 16 elements go through sorting networks in AVX2 or NEON registers, 17 to 128 through padded networks, 129 to 512 through 128-element network blocks merged with an 8-wide bitonic merge (4-byte keys with AVX2), and longer slices through an LSD radix sort. A first scan returns sorted input and reverses descending input; the radix sort builds the histograms of only the bytes that vary in one pass, uses 11-bit digits for large 8-byte keys, and for wide keys sorts only the top digits before finishing each run of equal top digits.

## What it costs

- sort allocates a scratch buffer the length of the slice for types wider than one byte; sort_with_buffer takes the caller's buffer but keeps 8-byte keys on byte digits, up to 2x slower on skewed keys.
- unsafe SIMD code (AVX2, NEON) with run-time detection; Miri checks the scalar paths but cannot run the AVX2 ones.
- Only the ten primitive number types (no usize, isize, u128, i128 or char) and no comparator; the API may change before 1.0.

## Problems with the evidence

- The README's headline (1.4x to 1.9x at 1M and 10M u32) is for unreleased code on main; on the same VM the released 0.2.2 ran 1M random u32 at 1.07x and 1M u64 at 0.64x of sort_unstable. The independent run measured 0.2.2 and found larger margins on four other machines.
- The author's numbers are single runs on shared cloud VMs and one laptop that is no longer available; a second VM gave random u32 at 1M anywhere from 1.62x to 0.86x across three runs.
- The independent numbers come from voracious_radix_sort's 2.x suite, run by the author of a competing crate who credits turbosort for ideas; turbosort is called through turbosort::sort as published. Most result files record "commit unknown". Only u16, u32 and i32 were measured: u8, u64, f32, f64, sort_by_key and sort_parallel have no independent numbers.
- Below 513 elements u16 and every type other than 4-byte keys go to std's sort_unstable, so turbosort ties it there.

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-05</summary>

> On a cloud VM with an Intel Xeon, the code on `main` sorts random 32-bit integers 1.4 to 1.9 times as fast as the standard library's unstable sort at 1M and 10M keys, and 7 to 10 times as fast in slices of 8 to 16; random 64-bit keys only break even with the standard library at 1M.
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> On a KVM guest with 4 vCPUs of an Intel Xeon at 2.80 GHz (AVX2 and AVX-512, 1 MiB of L2 per core, 33 MiB of L3), Rust 1.97.0, the code on `main` gave these figures for random `u32`, in nanoseconds per key:
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> | Length | std | turbosort | voracious | vqsort | turbosort vs std | turbosort vs vqsort |
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> | 8 | 7.63 | 0.93 | 8.20 | 1.72 | 8.18x | 1.85x |
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> | 1M | 17.78 | 10.02 | 24.08 | 4.15 | 1.77x | 0.41x |
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> | 10M | 21.49 | 12.12 | 25.75 | 4.96 | 1.77x | 0.41x |
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> On that machine, arrays larger than the caches were where turbosort lost most: 0.2.2 ran 1M random `u32` at 1.07x of `sort_unstable` and 1M `u64` at 0.64x.
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> | `u32`, 1M | 1.07x | 1.41x |
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> | `u64`, 1M | 0.64x | 1.02x |
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> Few distinct values whose bytes all vary (four random `u64` values repeated, say) still cost a full radix sort: 65,536 such keys ran at 0.14x of `sort_unstable` on the cloud VM, because the standard library partitions equal keys away.
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> random `u32` at 1M ranged from 1.62x to 0.86x across three runs.
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> Google's vqsort, a C++ library built on AVX-512 on that machine, is 1.6 to 2.4 times as fast as turbosort from 128 elements up
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> With a reused buffer, `sort_by_key_with_buffer` beat the standard library's stable `sort_by_key` on random keys at every size measured on the cloud VM
>
> — [github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2…](https://github.com/ampactor-labs/turbosort/blob/4307773449ebc63e5a0e75b20f2edb4570b7e613/README.md)

> | turbosort | 0.2.2 | `u32`, `i32` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> | turbosort | 0.2.2 | `u16` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> | `slice::sort_unstable` (std) | Rust 1.100.0 | `u32`, `i32`, `bool` |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> All machines built with rustc 1.100.0 (0ef1bc386 2026-11-09).
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

> | Ryzen | AMD Ryzen 9 3950X (Zen 2, 2019) | 32 KiB / 512 KiB / 16 MiB | Linux |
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

> | turbosort | generic | 1 / 1 | 86 / 70 | 41 / 32 | 19 / 21 |
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/articles/sorting_32_bits_keys_benchmark_results.md)

> cols,u32,size,gen,v2,std,v1,glidesort,blazing,turbosort
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_3/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-u32-generic-202611292323.csv)

> row,u32,1000000,Few 4,0.619,1.730,11.627,4.750,0.877,9.535
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_3/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-u32-generic-202611292323.csv)

> cols,u16,size,gen,v2,std,v1,blazing,turbosort
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_2/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-u16-generic-202611280426.csv)

> row,u16,1000000,Unif,0.628,19.322,1.690,0.859,4.486
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/resultsbenchs/benchmark_2_1_2/amd-ryzen-9-3950x-16-core/bench-amd-ryzen-9-3950x-16-core-u16-generic-202611280426.csv)

> - **turbosort**: sorted, reversed and constant arrays found in one scan;
>
> — [github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1…](https://github.com/lakwet/voracious_sort/blob/1a3d795cc39b7c827dacfa51cbcd1a1cfe339d02/README.md)

</details>
