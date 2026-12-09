# libnoise (Rust noise library inspired by libnoise for C++)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Procedural noise](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Generator-combinator noise library (1D-4D, f64); 1.6x-12x faster than noise-rs in noiz's book but on par or slower in quick-noise's fBm table.

| | |
|---|---|
| **Beats** | noise-rs (the noise crate) 0.9.0, sampled point by point with NoiseFn::get on f64 coordinates |
| **Claimed result** | noiz book (M2 Max), ms, libnoise vs noise: 2D value 1.8831 vs 3.1, perlin 3.0 vs 8.8, simplex 8.1 vs 8.6, worley 11.8 vs 24.5; 3D perlin 6.4 vs 76.9, perlin fbm 8 octave 69.7 vs 368.9; 4D value 3.9 vs 21.2. quick-noise's table, 3-octave fBm, ms, libnoise vs noise-rs: 2D Perlin 26.9 vs 26.2, Value 23.5 vs 25.0, Simplex 52.1 vs 41.5, Cellular 126 vs 86.0; 3D Perlin 100 vs 80.5, Value 74.8 vs 167, Simplex 155 vs 153, Cellular 406 vs 328. Book: 1.06x to 12x faster; quick-noise: 2.2x faster on 3D Value, 1.06x on 2D Value, and 1.01x to 1.47x slower on the other six (ratios derived from page data) |
| **Workload** | noiz book: about 1M samples per dimension of value, Perlin, Simplex and Worley noise, single octave and fBm. quick-noise: 3-octave fBm over 1024x1024 and 128x128x128 grids. |
| **Metric** | time |
| **Hardware** | Apple M2 Max (noiz book); not stated for quick-noise's table |
| **Toolchain** | noiz book: lto = "fat" release profile; quick-noise: nightly with target-cpu=native; rustc versions not stated |
| **Measured** | 2026-10-04 |
| **Last commit** | 2025-04-29 |
| **Platforms** | Portable (f64, 1D to 4D) |
| **Install** | cargo add libnoise |
| **Links** | [repository](https://github.com/cookiephone/libnoise-rs) · [documentation](https://docs.rs/libnoise) · [benchmark](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md) |

## Verdict

libnoise calls itself performant and publishes no numbers. Two third-party benchmarks disagree: noiz's book has it 1.6x to 12x faster than noise-rs on value and Perlin noise, but quick-noise's 3-octave fBm table has it within 6% of noise-rs on 2D Perlin and Value, 2.2x faster on 3D Value, and 1.2x to 1.5x slower on 2D Simplex and Cellular and 3D Perlin and Cellular.

**Why tier B:** Both benchmarks are by authors of competing libraries, independent of libnoise, with public code; the noiz book names an M2 Max, quick-noise names no CPU, and neither states a rustc version.

## Use it when

- You want noise-rs-style composable generators with competitive value and Perlin speed
- Small domains, where permutation-table tiling is not visible

## Skip it when

- Speed over noise-rs is the reason: the second benchmark finds no consistent win
- Large worlds: the noiz book shows libnoise's value noise tiling at frequency 200

## How it is fast

Generators and adapters are generic types resolved at compile time, and value and Perlin noise use a small permutation table, which the noiz book credits for libnoise's value-noise lead (at the cost of visible tiling at large coordinates).

## What it costs

- f64 only
- Not no_std
- Permutation-table noise repeats at large coordinates

## Problems with the evidence

- libnoise itself publishes no benchmark; both comparisons come from authors of competing crates
- The noiz book's numbers date from June 2025 (libnoise 1.1); quick-noise's from October 2026 (libnoise 1.2.0)
- Some noise-rs figures in the noiz book are irregular (single-octave 3D Perlin slower than its 2-octave fBm), inflating the largest ratios

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> A simple, performant, and customizable procedural noise generation library
>
> — [github.com/cookiephone/libnoise-rs/blob/41ac16c660afaffa09466e87aab…](https://github.com/cookiephone/libnoise-rs/blob/41ac16c660afaffa09466e87aab74a1dcec544d7/README.md)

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

> | perlin                | 7.1         | 11.4         | 76.9           | 6.4          ✅ | 13.8            |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | perlin fbm 8 octave   | 76.4        | 86.4         | 368.9          | 69.7         ✅ | 132.0           |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> | value                 | 13.8        | 21.2         | 3.9         ✅ | ---             |
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

> Time taken to produce 3 octaves of FBM noise for 1024x1024 (1,048,576) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | Library              | Perlin  |  Value  | Simplex | Cellular |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | libnoise             | 26.9 ms | 23.5 ms | 52.1 ms | 126 ms   |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-rs             | 26.2 ms | 25.0 ms | 41.5 ms | 86.0 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> Time taken to produce 3 octaves of FBM noise for 128x128x128 (2,097,152) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | libnoise             | 100 ms  | 74.8 ms | 155 ms  | 406 ms   |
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

> libnoise = "1.2.0"
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/quick-noise-benches/Cargo.toml)

> Second, `libnoise` will produce repeating noise from far away.
>
> — [github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a15976…](https://github.com/ElliottjPierce/noiz/blob/a955147c11869a7f27bc62214a1597630f5a1286/book/src/more-info/comparing-to-other-libraries.md)

</details>
