# simdnoise (SIMD Simplex and Cellular noise)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Procedural noise](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> SIMD block generator for Simplex and Cellular noise with runtime CPU detection; 4.2x-7.6x faster than noise-rs in a third-party benchmark.

| | |
|---|---|
| **Beats** | noise-rs (the noise crate) 0.9.0, sampled point by point with NoiseFn::get on f64 coordinates, in quick-noise's 3-octave fBm comparison |
| **Claimed result** | quick-noise's table, 3-octave fBm, ms, simdnoise vs noise-rs: 2D (1024x1024) Simplex 7.79 vs 41.5, Cellular 11.3 vs 86.0; 3D (128x128x128) Simplex 22.0 vs 153, Cellular 78.0 vs 328 (5.3x, 7.6x, 7.0x, 4.2x). simdnoise's README, i7-6700: 4K 2D fBm scalar 888 ms vs avx2 108 ms; 3D cell noise scalar 1,400 ms vs avx2 47 ms (ratios derived from page data) |
| **Workload** | quick-noise's criterion comparison: 3 octaves of fBm over 1024x1024 (2D) and 128x128x128 (3D) grids, simdnoise through its NoiseBuilder block API; simdnoise's README: single-threaded criterion runs of 3840x2160 2D fBm and 128^3 3D cellular noise per instruction set. |
| **Metric** | time |
| **Hardware** | Not stated for quick-noise's table; Intel Core i7-6700 @ 3.40GHz for simdnoise's own engine comparison |
| **Toolchain** | quick-noise's table: nightly, RUSTFLAGS=-C target-cpu=native, rustc version not stated; simdnoise 3.1.6 from crates.io |
| **Measured** | 2026-10-04 |
| **Last commit** | 2026-10-28 |
| **Platforms** | x86/x86_64 (SSE2, SSE4.1, AVX2, AVX-512 with runtime detection), aarch64 NEON, wasm32 SIMD128, scalar fallback |
| **Install** | cargo add simdnoise |
| **Links** | [repository](https://github.com/verpeteren/rust-simd-noise) · [documentation](https://docs.rs/simdnoise) · [benchmark](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md) |

## Verdict

In a third-party benchmark simdnoise 3.1.6 is 5.3x faster than noise-rs on 2D Simplex fBm, 7.6x on 2D Cellular, 7.0x on 3D Simplex and 4.2x on 3D Cellular. simdnoise's own README only compares its SIMD engines with its scalar fallback (8.2x for AVX2 on 2D fBm), not with noise-rs.

**Why tier B:** The noise-rs comparison comes from quick-noise's README, independent of simdnoise's authors, with public benchmark code; that table states target-cpu=native but no CPU or rustc version. simdnoise's own 2019 numbers name an i7-6700 but compare only its own engines.

## Use it when

- You fill 2D or 3D blocks with Simplex fBm, ridge, turbulence or Cellular noise
- You want SIMD speed without compiling for a specific CPU (runtime detection)

## Skip it when

- You need classic Perlin or Value noise; simdnoise offers gradient (Simplex) and Cellular noise, plus Gabor and steerable Perlin in 4.0
- You sample scattered single points; the block API is where the speed is (4.0 adds a point API that the benchmark did not test)
- You need the fastest option: quick-noise and FastNoise2 beat it in the same table

## How it is fast

Generates whole blocks of noise with SSE2, SSE4.1, AVX2 (with FMA) or AVX-512 through simdeez, computing 4 to 16 f32 samples per instruction and choosing the widest instruction set at runtime. noise-rs computes one f64 sample per call.

## What it costs

- f32 block API; f64 variants exist but SIMD width halves
- Under rustc_codegen_cranelift the SIMD engines panic at runtime unless the scalar feature is enabled
- wasm32 builds require SIMD128 support unless built with the scalar feature

## Problems with the evidence

- The third-party numbers are for simdnoise 3.1.6 (May 2020), the last crates.io release; the repository's 4.0 rewrite has no published numbers
- noise-rs is driven with f64 coordinates and output, simdnoise with f32
- The table is from quick-noise's README, written by a competing library's author
- simdnoise's own benchmark numbers date from 2019 and compare its engines with its scalar fallback, not with another crate

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Time taken to produce 3 octaves of FBM noise for 1024x1024 (1,048,576) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | Library              | Perlin  |  Value  | Simplex | Cellular |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | simd-noise           |    X    |    X    | 7.79 ms | 11.3 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-rs             | 26.2 ms | 25.0 ms | 41.5 ms | 86.0 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> Time taken to produce 3 octaves of FBM noise for 128x128x128 (2,097,152) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | simd-noise           |    X    |    X    | 22.0 ms | 78.0 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-rs             | 80.5 ms | 167 ms  | 153 ms  | 328 ms   |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> This performance is achieved with static dispatch using the `target-cpu=native` flag.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> noise = "0.9.0"
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/quick-noise-benches/Cargo.toml)

> let mut result = vec![0.0f64; GRID_2D_AREA];
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/quick-noise-benches/benches/perlin.rs)

> simdnoise = "3.1.6"
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/quick-noise-benches/Cargo.toml)

> Super fast SIMD noise library for Rust. PRs welcome!
>
> — [github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f…](https://github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f1181fc754e0a6311/README.md)

> *Intel(R) Core(TM) i7-6700 CPU @ 3.40GHz*
>
> — [github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f…](https://github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f1181fc754e0a6311/README.md)

> | scalar|  888 ms|
>
> — [github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f…](https://github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f1181fc754e0a6311/README.md)

> | avx2  |  108 ms|
>
> — [github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f…](https://github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f1181fc754e0a6311/README.md)

> | scalar|  1,400 ms|
>
> — [github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f…](https://github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f1181fc754e0a6311/README.md)

> | avx2  |     47 ms|
>
> — [github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f…](https://github.com/verpeteren/rust-simd-noise/blob/5eaed8158e05b9b6227e1f2f1181fc754e0a6311/README.md)

</details>
