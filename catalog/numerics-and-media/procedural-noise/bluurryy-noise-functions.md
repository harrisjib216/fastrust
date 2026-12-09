# noise-functions (static-table noise functions)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Procedural noise](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Lightweight f32 noise functions with static hashing; 2x-5x faster than noise-rs on 2D Perlin, Value and Cellular, slower on 3D Simplex, in a third-party benchmark.

| | |
|---|---|
| **Beats** | noise-rs (the noise crate) 0.9.0, sampled point by point with NoiseFn::get on f64 coordinates, in quick-noise's 3-octave fBm comparison |
| **Claimed result** | 3-octave fBm, ms, noise-functions vs noise-rs: 2D Perlin 7.70 vs 26.2, Value 4.69 vs 25.0, Simplex 35.2 vs 41.5, Cellular 41.6 vs 86.0; 3D Perlin 83.6 vs 80.5, Value 43.7 vs 167, Simplex 267 vs 153, Cellular 249 vs 328 (3.4x, 5.3x, 1.18x, 2.1x; 0.96x, 3.8x, 0.57x, 1.3x) (ratios derived from page data) |
| **Workload** | quick-noise's criterion comparison: 3 octaves of fBm over 1024x1024 and 128x128x128 grids, noise-functions sampled per point with its f32 API. |
| **Metric** | time |
| **Hardware** | Not stated |
| **Toolchain** | Nightly with RUSTFLAGS=-C target-cpu=native; rustc version not stated; noise-functions 0.8.5 |
| **Measured** | 2026-10-04 |
| **Last commit** | 2026-04-18 |
| **Platforms** | Portable, no_std (with libm); optional nightly portable-SIMD sampling |
| **Install** | cargo add noise-functions |
| **Links** | [repository](https://github.com/bluurryy/noise-functions) · [documentation](https://docs.rs/noise-functions) · [benchmark](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md) |

## Verdict

noise-functions publishes no numbers for its "fast" claim. In quick-noise's third-party table it is 2.1x to 5.3x faster than noise-rs on 2D Perlin, Value and Cellular and 3D Value, 1.18x and 1.3x faster on 2D Simplex and 3D Cellular, level on 3D Perlin, and 1.75x slower on 3D Simplex.

**Why tier B:** Independent of noise-functions' author, with public benchmark code and target-cpu=native stated, but no CPU or rustc version; written by a competing library's author.

## Use it when

- 2D Perlin, Value or Cellular fBm, and 3D Value noise
- You want noise as cheap, inlinable function calls in no_std code

## Skip it when

- 3D Simplex, where it was 1.75x slower than noise-rs
- You need f64 output

## How it is fast

Uses static permutation tables and hashing instead of building a table per noise instance, so noise values are plain zero-sized structs that inline fully, and works in f32. noise-rs builds a permutation table per source and works in f64.

## What it costs

- f32 only

## Problems with the evidence

- The only comparison comes from quick-noise's README, a competing library, which states no CPU
- noise-rs runs in f64, noise-functions in f32
- The optional nightly-simd feature was not part of the benchmark

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> A collection of fast and lightweight noise functions.
>
> — [github.com/bluurryy/noise-functions/blob/8a5df45989012d3cd13d8fcef2…](https://github.com/bluurryy/noise-functions/blob/8a5df45989012d3cd13d8fcef2b098e6861f6011/README.md)

> This library uses static permutation tables / hashing instead.
>
> — [github.com/bluurryy/noise-functions/blob/8a5df45989012d3cd13d8fcef2…](https://github.com/bluurryy/noise-functions/blob/8a5df45989012d3cd13d8fcef2b098e6861f6011/README.md)

> Time taken to produce 3 octaves of FBM noise for 1024x1024 (1,048,576) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | Library              | Perlin  |  Value  | Simplex | Cellular |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-functions      | 7.70 ms | 4.69 ms | 35.2 ms | 41.6 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-rs             | 26.2 ms | 25.0 ms | 41.5 ms | 86.0 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> Time taken to produce 3 octaves of FBM noise for 128x128x128 (2,097,152) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-functions      | 83.6 ms | 43.7 ms | 267 ms  | 249 ms   |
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

> noise-functions = "0.8.5"
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/quick-noise-benches/Cargo.toml)

</details>
