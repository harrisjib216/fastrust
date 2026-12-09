# fastnoise-lite (Rust port of FastNoise Lite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Procedural noise](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust (port of a C++ single-header library)` · `MIT` · 🟢 active

> Rust port of the portable FastNoise Lite library; not faster than noise-rs overall in two third-party benchmarks.

| | |
|---|---|
| **Beats** | noise-rs (the noise crate) 0.9.0, sampled point by point with NoiseFn::get on f64 coordinates |
| **Claimed result** | quick-noise's table, 3-octave fBm, ms, fastnoise-lite vs noise-rs: 2D Perlin 28.4 vs 26.2, Value 27.4 vs 25.0, Simplex 35.6 vs 41.5, Cellular 87.7 vs 86.0; 3D Perlin 102 vs 80.5, Value 83.7 vs 167, Simplex 133 vs 153, Cellular 545 vs 328. noiz book (M2 Max), ms, fastnoise_lite vs noise: 2D value 14.8 vs 3.1, perlin 8.1 vs 8.8, simplex 10.6 vs 8.6, worley 17.8 vs 24.5; 3D value 39.6 vs 11.4, perlin 13.8 vs 76.9. C++ (FastNoise Lite's README), million points/s, FastNoise Lite vs C++ libnoise, 3D Perlin 47.93 vs 27.35 (ratios: 1.17x, 2.0x, 1.15x faster and 1.02x to 1.66x slower in quick-noise's table) (derived from page data) |
| **Workload** | quick-noise: 3-octave fBm over 1024x1024 and 128x128x128 grids, fastnoise-lite through get_noise_2d/3d per point. noiz book: about 1M samples per dimension, single octave and fBm. FastNoise Lite's own table: C++ NoiseBenchmarking, million points per second. |
| **Metric** | time |
| **Hardware** | Not stated for quick-noise's table; Apple M2 Max (noiz book); Intel 7820X @ 4.9Ghz for the C++ table |
| **OS** | Win10 x64 for the C++ table; not stated otherwise |
| **Toolchain** | quick-noise: nightly with target-cpu=native; noiz book: lto = "fat" release profile; C++ table: clang-cl 10.0.0 -m64 /O2 |
| **Measured** | 2026-10-04 |
| **Last commit** | 2026-06-21 |
| **Platforms** | Portable, no_std (f32, or f64 with a feature); identical algorithms in many other languages |
| **Install** | cargo add fastnoise-lite |
| **Links** | [repository](https://github.com/Auburn/FastNoiseLite) · [documentation](https://docs.rs/fastnoise-lite) · [benchmark](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md) |

## Verdict

FastNoise Lite's performance table is for the C++ version against C++ libnoise. The Rust port is not faster than noise-rs overall: in quick-noise's 3-octave fBm table it is faster on 3 of 8 cases (2D Simplex, 3D Value and Simplex) and slower or level on the rest, up to 1.7x slower on 3D Cellular; in noiz's book it ranges from 5.6x faster (3D Perlin) to 4.8x slower (2D value).

**Why tier B:** Both Rust comparisons are independent of FastNoise Lite's authors (written by authors of competing crates) with public code; the noiz book names an M2 Max, quick-noise no CPU. The project's own table is C++ only (Intel 7820X, clang-cl 10).

## Use it when

- You need identical noise across languages and engines (C++, C#, GLSL/HLSL, JavaScript, Rust)
- OpenSimplex2 or domain-warp presets matching the FastNoise Lite preview app

## Skip it when

- You want speed over noise-rs: it wins only some cases in both benchmarks
- Bulk generation, where FastNoise2 (its SIMD successor) or quick-noise were 6x to 30x faster in the same table

## How it is fast

A single configurable struct with scalar, branch-light implementations of OpenSimplex2, Perlin, Value and Cellular noise, written to port cleanly to many languages rather than to use SIMD. Each sample call branches on the configured noise and fractal type.

## What it costs

- 2D and 3D only
- Configuration through a mutable struct branched on at every sample call

## Problems with the evidence

- The project's performance table measures the C++ version against C++ libnoise, not the Rust port or noise-rs
- noise-rs works in f64 and fastnoise-lite in f32 in both benchmarks
- Both Rust comparisons are from authors of competing libraries
- The noiz book's numbers date from June 2025

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-08</summary>

> Time taken to produce 3 octaves of FBM noise for 1024x1024 (1,048,576) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | Library              | Perlin  |  Value  | Simplex | Cellular |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | fastnoise-lite       | 28.4 ms | 27.4 ms | 35.6 ms | 87.7 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-rs             | 26.2 ms | 25.0 ms | 41.5 ms | 86.0 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> Time taken to produce 3 octaves of FBM noise for 128x128x128 (2,097,152) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | fastnoise-lite       | 102 ms  | 83.7 ms | 133 ms  | 545 ms   |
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

> fastnoise-lite = "1.1.1"
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/quick-noise-benches/Cargo.toml)

> All benchmarks are on a standard M2 Max with the same build configuration recommended above.
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | Noise Type            | noiz        | noise        | libnoise       | fastnoise_lite  |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | value                 | 1.7365   ✅ | 3.1          | 1.8831      ✅ | 14.8            |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | perlin                | 3.4      ✅ | 8.8          | 3.0         ✅ | 8.1             |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | simplex               | 7.0      ✅ | 8.6          | 8.1            | 10.6            |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | worley                | 5.7      ✅ | 24.5         | 11.8           | 17.8            |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | Noise Type            | noiz        | noiz `Vec3A` | noise          | libnoise        | fastnoise_lite  |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | value                 | 3.0         | 7.8          | 11.4           | 2.7          ✅ | 39.6            |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | perlin                | 7.1         | 11.4         | 76.9           | 6.4          ✅ | 13.8            |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> This library focuses on high performance while avoiding platform/language specific features, allowing for easy ports to as many possible languages.
>
> — [github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f…](https://github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f2063ae03f7/README.md)

> Benchmarked using C++ version with [NoiseBenchmarking](https://github.com/Auburn/NoiseBenchmarking)
>
> — [github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f…](https://github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f2063ae03f7/README.md)

> | FastNoise Lite     | 64.13  | 47.93  | 36.83*         | 12.49    |
>
> — [github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f…](https://github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f2063ae03f7/README.md)

> | libnoise           |        | 27.35  |                | 0.65     |
>
> — [github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f…](https://github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f2063ae03f7/README.md)

> - CPU: Intel 7820X @ 4.9Ghz
>
> — [github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f…](https://github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f2063ae03f7/README.md)

> - Compiler: clang-cl 10.0.0 -m64 /O2
>
> — [github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f…](https://github.com/Auburn/FastNoiseLite/blob/785f37a9ad76e283586a379675085f2063ae03f7/README.md)

</details>
