# slipstream

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (stable; relies on the auto-vectorizer)` · `Apache-2.0 OR MIT` · 🔴 abandoned

> Stable-Rust "vector" array types that steer LLVM's auto-vectorizer; a float sum ran about 3.7x faster than the plain iterator and near hand-written SSE.

| | |
|---|---|
| **Beats** | A plain iterator sum over &[f32] (d.iter().sum()), which LLVM cannot auto-vectorize because float addition is not associative |
| **Claimed result** | Sum: 3,141,834 ns/iter with vectorize_pad vs 11,707,693 ns/iter for the scalar sum and 3,000,906 ns/iter for manual SSE; about 3.7x over scalar (derived from page data) |
| **Workload** | Sum a large array of f32 |
| **Metric** | Time per iteration (libtest bench) |
| **Hardware** | Intel Core i5-8265U |
| **Measured** | 2020-06 |
| **Last commit** | 2023-08-27 |
| **Platforms** | Any target; speedups depend on the target's vector units |
| **Install** | cargo add slipstream |
| **Links** | [repository](https://github.com/vorner/slipstream) · [documentation](https://docs.rs/slipstream) · [benchmark](https://github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc8547305e0/README.md) |

## Verdict

Summing floats in f32x4 lanes took 3.14 ms per iteration against 11.71 ms for the scalar iterator, close to hand-written SSE at 3.00 ms. The gain is real for float reductions, where the scalar loop is serial by definition; for integer loops LLVM already vectorizes and the README itself warns the optimizations are not guaranteed.

**Why tier C:** First-party libtest numbers with the CPU named (i5-8265U) and the bench in the repository; no rustc version or flags.

## Use it when

- You want portable, stable-Rust SIMD-friendly code for tight float loops and accept that the speedup is not guaranteed

## Skip it when

- The loop is over integers or already vectorizes
- You need guaranteed instructions: use core::arch, the wide crate or pulp, or std::simd on nightly

## How it is fast

Types like f32x4 are aligned fixed-size arrays with element-wise arithmetic. Splitting a slice into such chunks and accumulating lane-wise changes the reduction order, which frees LLVM to emit SIMD adds it may not use for a serial float sum.

## What it costs

- Performance depends on the optimizer seeing through the abstraction; small code changes can lose it
- Uses unsafe internally

## Problems with the evidence

- Results change the float summation order, so sums can differ slightly
- Single benchmark from 2020 with no toolchain stated
- The README notes vectorize_pad is slower than it should be

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Corresponding benchmarks on i5-8265U suggest that this version comes close to the manual one.
>
> — [github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc85…](https://github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc8547305e0/README.md)

> test sum::basic ... bench: 11,707,693 ns/iter (+/- 261,428)
>
> — [github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc85…](https://github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc8547305e0/README.md)

> test sum::manual_sse_convert ... bench: 3,000,906 ns/iter (+/- 535,041)
>
> — [github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc85…](https://github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc8547305e0/README.md)

> test sum::vectorize_pad_default ... bench: 3,141,834 ns/iter (+/- 81,376)
>
> — [github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc85…](https://github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc8547305e0/README.md)

> The downside is the optimizations are not *guaranteed*.
>
> — [github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc85…](https://github.com/vorner/slipstream/blob/0b6bc1ab879a2ef0cd28200d9c0d6bc8547305e0/README.md)

</details>
