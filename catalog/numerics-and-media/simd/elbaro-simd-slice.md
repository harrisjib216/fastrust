# simd-slice (std::simd reductions and math on slices)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Extension trait adding std::simd reductions and elementwise math to slices; its 4.8x over a naive sum comes from an unpublished baseline loop.

| | |
|---|---|
| **Beats** | A naive scalar reduce-sum loop left to LLVM's auto-vectorizer, and rayon |
| **Claimed result** | reduce-sum on a Vec<i32> with 1000000 items: naive 251.136µs, rayon 108.663µs, simd-slice 52.341µs, rayon chunks(4096) + std::simd 61.943µs. |
| **Workload** | Summing a Vec<i32> of 1,000,000 elements |
| **Metric** | time per call |
| **Toolchain** | nightly (std::simd) |
| **Last commit** | 2025-04-28 |
| **Platforms** | Nightly Rust only (portable_simd) |
| **Install** | cargo add simd-slice (nightly toolchain) |
| **Links** | [repository](https://github.com/elbaro/simd-slice) · [documentation](https://docs.rs/simd-slice) · [benchmark](https://github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154be6c4707/README.md) |

## Verdict

The README's one benchmark shows a 1M-element i32 sum taking 52.3 µs with simd-slice against 251.1 µs naive and 108.7 µs with rayon. The naive loop's code, compiler flags and hardware are not published, and a release-mode iter().sum() over i32 normally auto-vectorizes, so the 4.8x likely reflects a loop LLVM did not vectorize rather than a general gain. The crate needs nightly (std::simd) and has one 0.1.0 release.

**Why tier D:** A single result block in the README with no benchmark code, hardware, flags or toolchain version.

## Use it when

- Nightly-only code where a reduction demonstrably fails to auto-vectorize (floating-point sums, min/max with NaN handling)

## Skip it when

- Stable Rust
- Integer sums, which LLVM already vectorizes in release builds; check the assembly first

## How it is fast

Splits the slice into aligned std::simd vector lanes with scalar head and tail handling, so reductions such as sum, min and max run as explicit SIMD instead of relying on the auto-vectorizer.

## What it costs

- Nightly-only API that can break as portable_simd changes

## Problems with the evidence

- No benchmark code in the repository; the naive loop and build flags are unknown
- No hardware stated
- Requires nightly std::simd

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Relying on auto-vectorization by compiler might fail for various reasons.
>
> — [github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154b…](https://github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154be6c4707/README.md)

> reduce-sum on a `Vec<i32>` with 1000000 items
>
> — [github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154b…](https://github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154be6c4707/README.md)

> naive:   251.136µs (R²=1.000, 4039 iterations in 62 samples) rayon:   108.663µs (R²=0.997, 9542 iterations in 71 samples) simd :    52.341µs (R²=0.998, 20470 iterations in 79 samples)
>
> — [github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154b…](https://github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154be6c4707/README.md)

> both2:    61.943µs (R²=0.992, 16915 iterations in 77 samples)
>
> — [github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154b…](https://github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154be6c4707/README.md)

> - both2 = rayon chunks(4096) + std::simd
>
> — [github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154b…](https://github.com/elbaro/simd-slice/blob/a5c40d8e9d73802fc4bfee1e0db84154be6c4707/README.md)

</details>
