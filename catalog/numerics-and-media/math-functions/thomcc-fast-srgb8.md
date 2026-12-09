# fast-srgb8 (linear f32 to and from 8-bit sRGB)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Elementary math functions](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0 OR CC0-1.0` · ⚪ finished

> Table-driven linear-float/sRGB-u8 conversion that skips powf; 6.7x to about 50x faster than the naive formula in its own benchmarks, and spec-exact.

| | |
|---|---|
| **Beats** | The textbook conversion with std's f32::powf (x^(1/2.4) to sRGB, ((c+0.055)/1.055)^2.4 back), as in the crate's reference functions |
| **Claimed result** | Nightly #[bench], ns per iteration of the bench loop: f32_to_srgb8 144 vs naive 971; f32x4_to_srgb8 440 (482 without SIMD) vs 3,625 for four naive calls; srgb8_to_f32 81 vs 4,026. The README rounds these to ~5x for f32->srgb8 and ~20x for srgb8->f32. Ratios: 6.7x, 8.2x and 49.7x (derived from page data). |
| **Workload** | Converting 51 evenly spaced linear values in [0, 1] to sRGB u8 per iteration (scalar and 4-wide), and converting all 256 sRGB bytes to linear f32 |
| **Metric** | time |
| **Toolchain** | Nightly rustc with #[bench] (version not stated) |
| **Measured** | 2021-05 |
| **Last commit** | 2021-05-09 |
| **Platforms** | Any Rust target, no_std without libm; SSE2 for the 4-wide path on x86/x86-64 |
| **Install** | cargo add fast-srgb8 |
| **Links** | [repository](https://github.com/thomcc/fast-srgb8) · [documentation](https://docs.rs/fast-srgb8) · [benchmark](https://github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa1e12d95/README.md) |

## Verdict

The README's ~5x and ~20x are, if anything, understated by its own bench output: 144 vs 971 ns for f32 to sRGB (6.7x), 440 vs 3,625 ns for the 4-wide SSE2 path (8.2x) and 81 vs 4,026 ns for sRGB to f32 (about 50x). The results are exact to the D3D spec, so this is not an approximation trade.

**Why tier C:** First-party nightly #[bench] output; the bench code is public in src/lib.rs, but no CPU, OS or rustc version is given.

## Use it when

- Converting pixels between linear float and 8-bit sRGB in a hot loop (blending, resampling, color pipelines)
- no_std targets where powf is unavailable without libm

## Skip it when

- You need 16-bit or float sRGB output; it only produces and reads u8
- Your image library already does the conversion with its own LUTs

## How it is fast

f32 to sRGB uses ryg's method: the float's exponent and top mantissa bits index a small table of linear segments, so one multiply-add replaces powf; the 4-wide version does the same with SSE2. sRGB to f32 is a 256-entry lookup table.

## What it costs

- Only 8-bit sRGB on the encoded side
- Small static tables (a 104-entry u32 table for encoding and a 256-entry f32 table for decoding)

## Problems with the evidence

- Microbenchmarks from 2021 with no hardware or rustc stated
- The baseline is the crate's own powf reference, not another crate's optimized conversion

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Huge performance improvments over the naive implementation — ~5x for conversion to f32->srgb8, ~20x for srgb8->f32.
>
> — [github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa…](https://github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa1e12d95/README.md)

> test tests::bench::fast_scalar       ... bench:         144 ns/iter (+/- 11) test tests::bench::naive_scalar      ... bench:         971 ns/iter (+/- 48)
>
> — [github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa…](https://github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa1e12d95/README.md)

> test tests::bench::fast_f32x4        ... bench:         440 ns/iter (+/- 29) test tests::bench::naive_f32x4       ... bench:       3,625 ns/iter (+/- 282) test tests::bench::fast_f32x4_nosimd ... bench:         482 ns/iter (+/- 27)
>
> — [github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa…](https://github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa1e12d95/README.md)

> test tests::bench::fast_from_srgb8   ... bench:          81 ns/iter (+/- 6) test tests::bench::naive_from_srgb8  ... bench:       4,026 ns/iter (+/- 282)
>
> — [github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa…](https://github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa1e12d95/README.md)

> (Note that the `ns/iter` time is not for a single invocation of these function, it's for several)
>
> — [github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa…](https://github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa1e12d95/README.md)

> 1.055 * f.powf(1.0 / 2.4) - 0.055
>
> — [github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa…](https://github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa1e12d95/src/lib.rs)

> const BENCH_SUBDIV: usize = 50;
>
> — [github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa…](https://github.com/thomcc/fast-srgb8/blob/3e430039d5f252e896a174ebc7d8eb3aa1e12d95/src/lib.rs)

</details>
