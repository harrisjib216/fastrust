# fastnoise2 (Rust bindings to the C++ FastNoise2 SIMD library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Procedural noise](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `C++ (FastNoise2) with Rust bindings` · `MIT` · 🟢 active

> Safe Rust wrapper for the C++ FastNoise2 SIMD node-graph noise library; 2.4x-14x faster than noise-rs in a third-party fBm benchmark.

| | |
|---|---|
| **Beats** | noise-rs (the noise crate) 0.9.0, sampled point by point with NoiseFn::get on f64 coordinates, in quick-noise's 3-octave fBm comparison |
| **Claimed result** | quick-noise's table, 3-octave fBm, ms, fastnoise2 vs noise-rs: 2D Perlin 4.30 vs 26.2, Value 3.67 vs 25.0, Simplex 5.15 vs 41.5, Cellular 16.2 vs 86.0; 3D Perlin 22.4 vs 80.5, Value 11.9 vs 167, Simplex 20.0 vs 153, Cellular 137 vs 328. FastNoise2's README (C++, AVX2), million points/s, 3D Perlin 261.10 vs FastNoise Lite 47.93 (2D: 6.1x, 6.8x, 8.1x, 5.3x; 3D: 3.6x, 14x, 7.7x, 2.4x; C++ 5.4x) (ratios derived from page data) |
| **Workload** | quick-noise's criterion comparison: 3 octaves of fBm over 1024x1024 and 128x128x128 grids, fastnoise2 through gen_uniform_grid_2d/3d on a node graph; FastNoise2's own table: C++ NoiseBenchmarking, million points per second. |
| **Metric** | time |
| **Hardware** | Not stated for quick-noise's table; Intel 7820X @ 4.9Ghz for FastNoise2's C++ table |
| **OS** | Win10 x64 for the C++ table |
| **Toolchain** | quick-noise: nightly with target-cpu=native, fastnoise2 0.4.0; C++ table: clang-cl 10.0.0 -m64 /O2 |
| **Measured** | 2026-10-04 |
| **Last commit** | 2026-01-21 |
| **Platforms** | x86/x86_64 (SSE2 to AVX-512 chosen at runtime), ARM NEON, WASM SIMD; Windows, Linux, macOS, Android, iOS. Builds the C++ library with CMake or links a prebuilt one |
| **Install** | cargo add fastnoise2 |
| **Links** | [repository](https://github.com/Lemonzyy/fastnoise2-rs) · [documentation](https://docs.rs/fastnoise2) · [benchmark](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md) |

## Verdict

Through its Rust bindings FastNoise2 is 5.3x to 8.1x faster than noise-rs on 2D fBm and 2.4x to 14x on 3D in a third-party benchmark, consistent with FastNoise2's own C++ table (5.4x over FastNoise Lite on 3D Perlin). It is no longer the fastest option in that table: quick-noise beats it.

**Why tier B:** The Rust numbers come from quick-noise's README, independent of FastNoise2's authors, with public code and target-cpu=native but no CPU stated; FastNoise2's own C++ comparison names CPU, OS and compiler.

## Use it when

- Bulk generation of complex noise graphs (fractals, domain warp, blends) over grids
- You want node graphs designed in FastNoise2's visual Node Editor and loaded by encoded string

## Skip it when

- You cannot build or ship a C++ library (CMake and a C++17 compiler are needed unless a prebuilt library is supplied)
- You want the fastest pure-Rust option: quick-noise was faster in the same table

## How it is fast

FastNoise2 compiles every node for several SIMD levels and picks the widest at runtime; a node graph (noise, fractal, blend, warp) runs fused in SIMD registers over a whole grid, so intermediate results never go to memory.

## What it costs

- A C++ dependency built from source
- Bindings are "mostly safe" per their README
- f32 only

## Problems with the evidence

- The Rust comparison is from quick-noise's README, a competing library, with no CPU stated
- FastNoise2's own library comparison is C++ only, run with clang-cl 10 on Windows
- noise-rs runs in f64, FastNoise2 in f32

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> Time taken to produce 3 octaves of FBM noise for 1024x1024 (1,048,576) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | Library              | Perlin  |  Value  | Simplex | Cellular |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | fastnoise2           | 4.30 ms | 3.67 ms | 5.15 ms | 16.2 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-rs             | 26.2 ms | 25.0 ms | 41.5 ms | 86.0 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> Time taken to produce 3 octaves of FBM noise for 128x128x128 (2,097,152) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | fastnoise2           | 22.4 ms | 11.9 ms | 20.0 ms | 137 ms   |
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

> fastnoise2 = "0.4.0"
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/quick-noise-benches/Cargo.toml)

> fastnoise2 provides an easy-to-use and mostly safe interface for the [FastNoise2](https://github.com/Auburn/FastNoise2) C++ library, which provides modular node graph-based noise generation using SIMD.
>
> — [github.com/Lemonzyy/fastnoise2-rs/blob/d6fc7a3b837fe21bd2e7e541f7eb…](https://github.com/Lemonzyy/fastnoise2-rs/blob/d6fc7a3b837fe21bd2e7e541f7eb996e11c5fab2/README.md)

> | FastNoise2 (AVX2)  | 494.49 | 261.10 | 268.44         | 52.43    |
>
> — [github.com/Auburn/FastNoise2/blob/c35d6041ce7efc05bc84e26d762f6a38d…](https://github.com/Auburn/FastNoise2/blob/c35d6041ce7efc05bc84e26d762f6a38d2dcc71e/README.md)

> | FastNoise Lite     | 64.13  | 47.93  | 36.83*         | 12.49    |
>
> — [github.com/Auburn/FastNoise2/blob/c35d6041ce7efc05bc84e26d762f6a38d…](https://github.com/Auburn/FastNoise2/blob/c35d6041ce7efc05bc84e26d762f6a38d2dcc71e/README.md)

> - CPU: Intel 7820X @ 4.9Ghz
>
> — [github.com/Auburn/FastNoise2/blob/c35d6041ce7efc05bc84e26d762f6a38d…](https://github.com/Auburn/FastNoise2/blob/c35d6041ce7efc05bc84e26d762f6a38d2dcc71e/README.md)

> - Compiler: clang-cl 10.0.0 -m64 /O2
>
> — [github.com/Auburn/FastNoise2/blob/c35d6041ce7efc05bc84e26d762f6a38d…](https://github.com/Auburn/FastNoise2/blob/c35d6041ce7efc05bc84e26d762f6a38d2dcc71e/README.md)

> - OS: Win10 x64
>
> — [github.com/Auburn/FastNoise2/blob/c35d6041ce7efc05bc84e26d762f6a38d…](https://github.com/Auburn/FastNoise2/blob/c35d6041ce7efc05bc84e26d762f6a38d2dcc71e/README.md)

</details>
