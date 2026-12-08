# moxcms (ICC color management)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause OR Apache-2.0` · 🟢 active

> Pure-Rust ICC color management that its author measured 3x-7x faster than Little CMS, on a benchmark that mostly gives lcms2 a different destination profile and is no longer published.

| | |
|---|---|
| **Beats** | Little CMS 2 through the lcms2 6.1.0 bindings; also Firefox's qcms 0.3.0 |
| **Claimed result** | 1997×1331 image, ms, NEON / AVX2: RGB⮕RGB moxcms 2.68 / 4.52 vs lcms2 13.1 / 27.73 vs qcms 6.47 / 4.59; RGBA⮕RGBA moxcms 2.96 / 4.83 vs lcms2 21.97 / 35.70 vs qcms 6.83 / 4.99; LUT RGB⮕RGB moxcms 7.18 / 17.50 vs lcms2 27.60 / 58.26; CMYK⮕RGBA moxcms 11.86 / 27.98 vs lcms2 39.71 / 79.40. Over lcms2: 4.9x / 6.1x, 7.4x / 7.4x, 3.8x / 3.3x, 3.3x / 2.8x; over qcms on RGB: 2.4x / 1.02x (derived from page data) |
| **Workload** | 8-bit ICC transforms of one 1997x1331 JPEG with an embedded profile: matrix-shaper RGB to RGB and RGBA to RGBA, a LUT-based RGB profile, and CMYK (US SWOP) to RGBA, single-threaded, transform built once outside the timed loop. |
| **Metric** | time |
| **Toolchain** | criterion 0.7.0; lcms2 crate 6.1.0, qcms 0.3.0; rustc and CPU not stated |
| **Measured** | 2025-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | x86_64 (SSE4.1, AVX2, AVX-512 shaper and LUT paths), aarch64 NEON, scalar fallback |
| **Install** | cargo add moxcms |
| **Links** | [repository](https://github.com/awxkee/moxcms) · [documentation](https://docs.rs/moxcms) · [benchmark](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md) |

## Verdict

The author's table had moxcms 2.8x to 7.4x faster than lcms2 on 8-bit transforms, but only the CMYK row (2.8x to 3.3x) compares the same transform: in the RGB rows moxcms converts to its built-in sRGB profile while lcms2 and qcms convert to a BT.2020 ICC profile read from a file. The table never named a machine and was deleted from the README in April 2026 without replacement. Against qcms on AVX2 the RGB transform was a tie (4.52 vs 4.59 ms).

**Why tier C:** First-party criterion benchmark with public code, but no CPU, OS, rustc version or date beyond the commit history, and the compared transforms differ in destination profile.

## Use it when

- You need ICC conversions (embedded camera or print profiles, CMYK to RGB) in Rust without linking Little CMS.
- You already depend on the image crate: since 0.25.8 it depends on moxcms for its CICP color-space support.

## Skip it when

- You need Little CMS's full feature set or output identical to it; moxcms is a separate implementation with its own rounding and fixed-point paths.
- Your profiles are plain matrix-shaper RGB on x86_64 and you already use qcms: the table showed the two tied on AVX2.

## How it is fast

Matrix-shaper profiles are reduced to linearization tables, one 3x3 matrix and output gamma tables, run in fixed-point or float SIMD (SSE, AVX2, AVX-512, NEON). LUT-based and CMYK profiles are baked into a 3D or 4D grid sampled with a choice of tetrahedral, pyramid, prism or trilinear interpolation, also in SIMD.

## What it costs

- Fixed-point paths trade a little precision for speed unless you turn them off in TransformOptions.
- Narrower feature set than Little CMS, and a younger codebase (fuzzed, with frequent changes to its LUT code).

## Problems with the evidence

- First-party, with no machine named for either the NEON or the AVX2 column.
- Not like for like in the RGB rows: moxcms converts to ColorProfile::new_srgb() while lcms2 and qcms convert to bt_2020.icc loaded from disk, so the destination curves and matrix differ. The CMYK row is fair: both libraries convert US SWOP CMYK to their built-in sRGB.
- The README rows do not say which of the benchmark's interpolation variants (tetrahedral, pyramid, prism, linear, each in float and fixed point) the moxcms LUT and CMYK rows are.
- The rows were last updated in September 2025 (most of them in March 2025), and the README's Benchmarks section was deleted in April 2026; the current README has no numbers.
- Little CMS is run through the lcms2 crate with default settings; nothing in the harness enables Little CMS's fast-float plugin, which targets exactly these 8-bit transforms.
- No independent comparison was found.

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> Fast and safe conversion between ICC profiles; in pure Rust.
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> Tests were ran with a 1997×1331 resolution image.
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | Conversion         | time(NEON) | Time(AVX2) |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | moxcms RGB⮕RGB     |   2.68ms   |   4.52ms   |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | moxcms LUT RGB⮕RGB |   7.18ms   |  17.50ms   |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | moxcms RGBA⮕RGBA   |   2.96ms   |   4.83ms   |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | moxcms CMYK⮕RGBA   |  11.86ms   |  27.98ms   |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | lcms2 RGB⮕RGB      |   13.1ms   |  27.73ms   |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | lcms2 LUT RGB⮕RGB  |  27.60ms   |  58.26ms   |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | lcms2 RGBA⮕RGBA    |  21.97ms   |  35.70ms   |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | lcms2 CMYK⮕RGBA    |  39.71ms   |  79.40ms   |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | qcms RGB⮕RGB       |   6.47ms   |   4.59ms   |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> | qcms RGBA⮕RGBA     |   6.83ms   |   4.99ms   |
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/README.md)

> c.bench_function("moxcms: RGB -> RGB", |b| {
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/benches/icc/main.rs)

> let dest_profile = ColorProfile::new_srgb();
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/benches/icc/main.rs)

> c.bench_function("lcms2: RGB -> RGB", |b| {
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/benches/icc/main.rs)

> let profile_bytes = fs::read("../assets/bt_2020.icc").unwrap();
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/benches/icc/main.rs)

> srgb_profile.precache_output_transform();
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/benches/icc/main.rs)

> lcms2 = "6.1.0"
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/Cargo.toml)

> qcms = "0.3.0"
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/Cargo.toml)

> c.bench_function("lcms2: CMYK -> RGBA", |b| {
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/benches/lut/main.rs)

> let dest_profile = Profile::new_srgb();
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/benches/lut/main.rs)

> c.bench_function("moxcms: CMYK Fixed Tetrahedral -> RGBA", |b| {
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/benches/lut/main.rs)

> let profile_bytes = fs::read("../assets/bt_2020.icc").unwrap();
>
> — [github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb…](https://github.com/awxkee/moxcms/blob/178e732ec1829e2b2477dc2b7536338f107bb9b1/app/benches/lut/main.rs)

> moxcms = "0.8.0"
>
> — [github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406…](https://github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406b15e/Cargo.toml)

> awarenes via [moxcms](https://crates.io/crates/moxcms) to support color spaces (#2531).
>
> — [github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406…](https://github.com/image-rs/image/blob/76e57184f22772dad1138e96954e57945406b15e/CHANGES.md)

</details>
