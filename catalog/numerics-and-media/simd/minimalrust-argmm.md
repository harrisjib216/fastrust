# argmm (SSE argmin/argmax for slices)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> SSE argmin/argmax that is 3.5x faster than a scalar loop for f32 but only 1.3-1.5x for i32 and u16, on 512 elements; superseded by argminmax.

| | |
|---|---|
| **Beats** | A plain scalar argmin/argmax loop (the crate's generic::simple_argmin/simple_argmax) left to the auto-vectorizer |
| **Claimed result** | 512 elements: argmax f32 555.29 ns scalar vs 158.02 ns SIMD; argmax i16 264.42 vs 102.69 ns; argmax u8 245.67 vs 115.21 ns; argmax i32 253.64 vs 191.92 ns; argmax u16 298.50 vs 207.79 ns |
| **Workload** | argmin/argmax over a 512-element slice of random f32, i32, i16, u16 or u8 values |
| **Metric** | Time per call (Criterion) |
| **Hardware** | MacBook Pro (Retina, 13-inch, Early 2015), 2.7 GHz Dual-Core Intel Core i5 |
| **OS** | macOS (implied) |
| **Measured** | 2020-07 |
| **Last commit** | 2024-07-02 |
| **Platforms** | x86/x86_64 with SSE enabled at compile time; scalar fallback otherwise |
| **Install** | cargo add argmm |
| **Links** | [repository](https://github.com/minimalrust/argmm) · [documentation](https://docs.rs/argmm) · [benchmark](https://github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8daa97542e/benches/results) |

## Verdict

On 512-element arrays the SSE kernels beat the scalar loop 3.5x for f32 (555.29 vs 158.02 ns) and 2.1-2.5x for i16 and u8. For i32 and u16 the gain is only 1.3-1.5x (253.64 vs 191.92 ns for i32 argmax). The results are from a 2015 dual-core laptop, with SSE only, no AVX and no runtime dispatch. The f32 kernel carries indices in f32 lanes, which cannot represent every index past 2^24 elements. The crate has had no release since July 2020; argminmax, which grew out of it, adds AVX2/AVX-512/NEON kernels and NaN handling.

**Why tier C:** Criterion output committed to the repository with the laptop named; one array size, toolchain not stated.

## Use it when

- Rarely: argminmax covers the same API with wider SIMD and NaN handling

## Skip it when

- Arrays may contain NaN (unsupported)
- f32 arrays longer than 2^24 elements (indices are kept in f32 lanes)
- Non-x86 targets, where only the scalar fallback runs

## How it is fast

Keeps four running minima and their indices in SSE registers, updating them with compare-and-blend per 4-lane chunk, then reduces the lanes at the end instead of branching per element.

## What it costs

- unsafe intrinsics with no runtime CPU detection

## Problems with the evidence

- Single 512-element size on a 2015 laptop
- SSE only, chosen at compile time
- Superseded by argminmax

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Using a MacBook Pro (Retina, 13-inch, Early 2015) Processor 2.7 GHz Dual-Core Intel Core i5 with an array size of 512.
>
> — [github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8da…](https://github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8daa97542e/README.md)

> simple_argmax_f32       time:   [553.67 ns 555.29 ns 556.94 ns] argmax_simd_f32         time:   [157.89 ns 158.02 ns 158.17 ns]
>
> — [github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8da…](https://github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8daa97542e/benches/results)

> simple_argmax_i16       time:   [263.69 ns 264.42 ns 265.22 ns] argmax_simd_i16         time:   [102.13 ns 102.69 ns 103.57 ns]
>
> — [github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8da…](https://github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8daa97542e/benches/results)

> simple_argmax_i32       time:   [253.35 ns 253.64 ns 253.99 ns] argmax_simd_i32         time:   [191.76 ns 191.92 ns 192.09 ns]
>
> — [github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8da…](https://github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8daa97542e/benches/results)

> simple_argmax_u16       time:   [298.31 ns 298.50 ns 298.71 ns] argmax_simd_u16         time:   [207.60 ns 207.79 ns 208.01 ns]
>
> — [github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8da…](https://github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8daa97542e/benches/results)

> simple_argmax_u8        time:   [245.48 ns 245.67 ns 245.87 ns] argmax_simd_u8          time:   [115.12 ns 115.21 ns 115.31 ns]
>
> — [github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8da…](https://github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8daa97542e/benches/results)

> let mut index_low = _mm_add_ps(_mm_set_ps(3.0, 2.0, 1.0, 0.0), offset);
>
> — [github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8da…](https://github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8daa97542e/src/simd/simd_f32.rs)

> NAN values are not supported.
>
> — [github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8da…](https://github.com/minimalrust/argmm/blob/08a09b6fa3b4e2322c59720404c12b8daa97542e/README.md)

</details>
