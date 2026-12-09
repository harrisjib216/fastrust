# noiz (configurable noise for Bevy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Procedural noise](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Composable, no_std noise library for Bevy; its own book shows 1.2x-11x over noise-rs, an independent fBm benchmark roughly parity.

| | |
|---|---|
| **Beats** | noise-rs (the noise crate) 0.9.0, sampled point by point with NoiseFn::get on f64 coordinates |
| **Claimed result** | noiz book (M2 Max), ms per ~1M samples, noiz vs noise: 2D value 1.7365 vs 3.1, perlin 3.4 vs 8.8, simplex 7.0 vs 8.6, simplex fbm 8 octave 57.8 vs 108.5, worley 5.7 vs 24.5; 3D perlin 7.1 vs 76.9, perlin fbm 8 octave 76.4 vs 368.9; 4D perlin fbm 8 octave 146.1 vs 824.2; 4D worley 186.8 vs 156.3. quick-noise's table, 3-octave fBm, ms, noiz vs noise-rs: 2D Perlin 25.4 vs 26.2, Value 20.9 vs 25.0, Simplex 36.3 vs 41.5, Cellular 74.0 vs 86.0; 3D Perlin 102 vs 80.5, Value 85.2 vs 167, Simplex 132 vs 153, Cellular 390 vs 328. Book: 1.2x to 10.8x faster, 1.2x slower on 4D worley; independent: 1.03x to 2.0x faster, 1.27x and 1.19x slower on 3D Perlin and Cellular (ratios derived from page data) |
| **Workload** | noiz book: criterion, roughly 1M samples per dimension (1024^2, 101^3, 32^4) of value, Perlin, Simplex and Worley noise, single octave and 2- and 8-octave fBm, smoothstep interpolation and default seeds. quick-noise: 3-octave fBm over 1024x1024 and 128x128x128 grids. |
| **Metric** | time |
| **Hardware** | Apple M2 Max (book); not stated for quick-noise's table |
| **Toolchain** | Book: noiz's release profile (lto = "fat", codegen-units = 1, opt-level 3), rustc not stated; quick-noise: nightly with target-cpu=native |
| **Measured** | 2025-06-05 |
| **Last commit** | 2026-10-12 |
| **Platforms** | Portable, no_std; built on bevy_math (glam) |
| **Install** | cargo add noiz |
| **Links** | [repository](https://github.com/ElliottjPierce/noiz) · [documentation](https://docs.rs/noiz) · [benchmark](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md) |

## Verdict

noiz's own book shows it 1.2x to 11x faster than noise-rs on most single-octave and fBm cases (slower only on 4D Worley), but an independent 3-octave fBm benchmark finds it only 1.03x to 2.0x faster on six cases and slower on 3D Perlin and 3D Cellular. It is roughly on par with noise-rs, not clearly faster.

**Why tier B:** An independent benchmark (quick-noise's README, public code, target-cpu=native but no CPU stated) contradicts part of the first-party book table, which names an M2 Max and has public criterion code but no rustc version.

## Use it when

- You use Bevy or glam types and want composable noise (derivatives, domain warping, many Worley variants)
- Simplex fBm at several octaves, where noiz won every row of its own table

## Skip it when

- Speed over noise-rs is the only reason to switch: the independent benchmark shows near parity
- You need the fastest bulk generation: SIMD libraries (quick-noise, FastNoise2, simdnoise) were 3x to 30x faster in the same independent table

## How it is fast

Noise functions are assembled from generic types, so the whole pipeline monomorphizes and inlines into one function; random values come from a hash function rather than a permutation table, and everything runs in f32. noise-rs works in f64 and its fBm holds a separate source per octave.

## What it costs

- f32 only
- Heavily generic types make configurations verbose and add compile time
- Ties the crate to bevy_math versions (one noiz release per Bevy release)

## Problems with the evidence

- The book's table dates from June 2025 (noiz 0.3) and was run on one Apple M2 Max; the crate is now 0.6
- noiz runs in f32, noise-rs in f64
- Some noise-rs figures in the book are irregular (single-octave 3D Perlin at 76.9 ms is slower than its 2-octave fBm at 28.5 ms), which inflates the largest ratios
- The independent numbers come from quick-noise's README, a competing library

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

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

> | simplex fbm 8 octave  | 57.8     ✅ | 108.5        | 89.2           | 116.0           |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | worley                | 5.7      ✅ | 24.5         | 11.8           | 17.8            |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | Noise Type            | noiz        | noiz `Vec3A` | noise          | libnoise        | fastnoise_lite  |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | perlin                | 7.1         | 11.4         | 76.9           | 6.4          ✅ | 13.8            |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | perlin fbm 8 octave   | 76.4        | 86.4         | 368.9          | 69.7         ✅ | 132.0           |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | perlin fbm 8 octave   | 146.1    ✅ | 824.2        | 203.1          | ---             |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | worley                | 186.8       | 156.3     ✅ | 205.8          | ---             |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | perlin fbm 2 octave   | 17.4        | 23.0         | 28.5           | 15.8         ✅ | 29.7            |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> - Noiz is faster than many other libraries (see the book for benchmarks).
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/README.md)

> lto = "fat"
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/Cargo.toml)

> Time taken to produce 3 octaves of FBM noise for 1024x1024 (1,048,576) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | Library              | Perlin  |  Value  | Simplex | Cellular |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noiz                 | 25.4 ms | 20.9 ms | 36.3 ms | 74.0 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-rs             | 26.2 ms | 25.0 ms | 41.5 ms | 86.0 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> Time taken to produce 3 octaves of FBM noise for 128x128x128 (2,097,152) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noiz                 | 102 ms  | 85.2 ms | 132 ms  | 390 ms   |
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

</details>
