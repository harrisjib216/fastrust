# argminmax (SIMD argmin and argmax)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> SIMD argmin/argmax for slices, ndarray and arrow; 3x to 20x over a scalar loop for 32-bit and smaller types, little or nothing for 64-bit types on older CPUs and ARM.

| | |
|---|---|
| **Beats** | The crate's own scalar argmin/argmax loop (one pass tracking the min and max index) |
| **Claimed result** | Criterion medians on a long random array, scalar vs the auto-selected SIMD implementation: Ryzen 7 4800U i16 74.039 vs 4.4617 µs, f32 65.058 vs 11.186 µs, f64 66.831 vs 22.857 µs, i64 74.110 vs 29.317 µs; i7-1185G7 f32 55.549 vs 6.9749 µs, u8 76.177 vs 6.9675 µs; Xeon E5-2650 v2 i64 98.203 vs 95.583 µs, u64 124.12 vs 123.92 µs; Raspberry Pi 4B f64 240.90 vs 241.82 µs. The README says 3-20x faster than the scalar implementation. Ratios: 16.6x, 5.8x, 2.9x, 2.5x, 8.0x, 10.9x, 1.03x, 1.0x and 1.0x (derived from page data). |
| **Workload** | Finding the index of the minimum and maximum of a long random array (the benches' ARRAY_LENGTH_LONG) of each primitive type |
| **Metric** | time |
| **Hardware** | AMD Ryzen 7 4800U laptop (16 GB); also Intel i7-1185G7, Ryzen 5 2600X, Xeon E5-2650 v2, Raspberry Pi 3B and 4B |
| **Toolchain** | criterion; rustc version not stated |
| **Measured** | 2023-02 |
| **Last commit** | 2026-10-24 |
| **Platforms** | x86/x86-64 (SSE, AVX2, AVX-512 by runtime detection), aarch64 NEON, 32-bit ARM NEON on nightly; scalar fallback elsewhere |
| **Install** | cargo add argminmax |
| **Links** | [repository](https://github.com/jvdd/argminmax) · [documentation](https://docs.rs/argminmax) · [benchmark](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results) |

## Verdict

The 3-20x holds for 8-, 16- and 32-bit types on AVX2 and AVX-512 machines (e.g. i16 74.039 vs 4.4617 µs on the Ryzen 7 4800U). For 64-bit types it is 1.5x to 5.8x on the AVX2 and AVX-512 machines and no faster at all on an older Xeon E5-2650 v2 and on Raspberry Pi 3 and 4 (i64 98.203 vs 95.583 µs; 1.1595 vs 1.1518 ms). The published results are from 2023, three minor versions back.

**Why tier C:** First-party criterion output for six machines with public bench code, but no rustc version or flags, and the results file predates the current bench names.

## Use it when

- argmin/argmax over large f32, f16 or 8/16/32-bit integer arrays on x86 with AVX2 or AVX-512, including ndarray and arrow arrays through the optional features

## Skip it when

- Your data is i64, u64 or f64 on ARM or pre-AVX2 x86: the results show no gain there
- Arrays are short, where a plain iterator loop is simpler

## How it is fast

It compares a full SIMD register of values per step, keeping running min/max values and their indices in vector lanes, and reduces the lanes at the end; narrower types fit more lanes, which is why 8- and 16-bit types gain most and 64-bit types least. The best instruction set is picked at runtime.

## What it costs

- unsafe SIMD intrinsics per instruction set
- Separate NaN-handling variants (NaNArgMinMax) that the README says are 5-30% slower than ArgMinMax

## Problems with the evidence

- The baseline is the crate's own scalar implementation, not std's Iterator::min_by or another crate
- Results file last updated in 2023-02, before the bench functions were renamed; the crate is now 0.7.1
- No rustc version or target-cpu flags stated

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> Benchmarks on my laptop *(AMD Ryzen 7 4800U, 1.8 GHz, 16GB RAM)* using [criterion](https://github.com/bheisler/criterion.rs) show that the function is 3-20x faster than the scalar implementation (depending of data type).
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/README.md)

> ### Laptop: AMD Ryzen 7 4800U with Radeon Graphics (16)
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> scalar_random_long_i16  time:   [74.008 µs 74.039 µs 74.067 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> impl_random_long_i16    time:   [4.4607 µs 4.4617 µs 4.4628 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> scalar_random_long_f32  time:   [64.929 µs 65.058 µs 65.199 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> impl_random_long_f32    time:   [11.179 µs 11.186 µs 11.194 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> scalar_random_long_f64  time:   [66.821 µs 66.831 µs 66.842 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> impl_random_long_f64    time:   [22.826 µs 22.857 µs 22.882 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> scalar_random_long_i64  time:   [74.100 µs 74.110 µs 74.120 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> impl_random_long_i64    time:   [29.297 µs 29.317 µs 29.339 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> ### Laptop: 11th Gen Intel i7-1185G7 (8) @ 4.800GHz
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> scalar_random_long_f32  time:   [55.163 µs 55.549 µs 55.954 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> impl_random_long_f32    time:   [6.9732 µs 6.9749 µs 6.9766 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> scalar_random_long_u8   time:   [76.127 µs 76.177 µs 76.232 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> impl_random_long_u8     time:   [6.9655 µs 6.9675 µs 6.9697 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> ### Server: Intel Xeon E5-2650 v2 (32) @ 3.400GHz
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> scalar_random_long_i64  time:   [98.152 µs 98.203 µs 98.257 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> impl_random_long_i64    time:   [95.483 µs 95.583 µs 95.699 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> scalar_random_long_u64  time:   [124.06 µs 124.12 µs 124.18 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> impl_random_long_u64    time:   [123.85 µs 123.92 µs 124.00 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> ### Raspberry Pi 4B v1.1 (AArch64 Processor rev 4 (aarch64))
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> scalar_random_long_f64  time:   [240.64 µs 240.90 µs 241.16 µs] impl_random_long_f64    time:   [241.56 µs 241.82 µs 242.07 µs]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> scalar_random_long_i64  time:   [1.1587 ms 1.1595 ms 1.1605 ms] impl_random_long_i64    time:   [1.1515 ms 1.1518 ms 1.1521 ms]
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/benches/results)

> if you know that there are no NaNs in your the array, we advise you to use `ArgMinMax` as this should be 5-30% faster than `NaNArgMinMax`.
>
> — [github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd6…](https://github.com/jvdd/argminmax/blob/0910e37186ffc4ce5bc709d6906aaf292bd66f61/README.md)

</details>
