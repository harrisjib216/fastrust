# yuv (yuvutils-rs, YUV and RGB conversion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause OR Apache-2.0` · 🟢 active

> Pure-Rust YUV/RGB conversion that matches or beats libyuv: 1.2x-2.4x faster on Apple M3 and roughly at parity (0.88x-1.9x) on AVX2/AVX-512 Linux, without a C build.

| | |
|---|---|
| **Beats** | libyuv (Google's C/assembly YUV library) called through the yuv-sys 0.3.7 bindings, on the same 1997x1331 image |
| **Claimed result** | 1997x1331 image, yuvutils vs libyuv, Apple M3 NEON: RGB->YUV 4:2:0 255.25 vs 306.80 µs; RGBA->YUV 4:2:0 257.02 vs 429.36 µs; NV12->RGB 273.38 vs 621.11 µs; YUV 4:2:0->RGB 346.13 vs 675.72 µs; YUV 4:0:0->RGBA 220.67 vs 522.71 µs. Ratios 1.2x, 1.67x, 2.27x, 1.95x and 2.37x (derived from page data). AVX2 on AWS m4.large: RGB->YUV 4:2:0 973.17 µs vs 1.10 ms; NV12->RGB 817.71 vs 979.96 µs; YUV 4:2:0->RGB 923.83 µs vs 1.42 ms; YUV 4:4:4->RGBA 1.10 ms vs 963.66 µs. Ratios 1.13x, 1.2x, 1.54x and 0.88x (derived from page data). AVX-512 on AWS c5.large: RGBA->YUV 4:2:0 785.93 vs 707.33 µs; YUV 4:2:0->RGB 614.19 µs vs 1.16 ms. Ratios 0.9x and 1.89x (derived from page data). Windows, i9-14900HX: RGB->YUV 4:2:0 354.25 µs vs 3.62 ms but YUV 4:2:0->RGBA 380.13 vs 557.44 µs (10.2x and 1.47x) (derived from page data) |
| **Workload** | Converting one 1997x1331 photo between 8-bit RGB/RGBA and planar or biplanar YUV (4:2:0, 4:2:2, 4:4:4, 4:0:0, NV12) in BT.601-style limited range, single-threaded, timed with criterion; the README also has 10-bit and rotation tables. |
| **Metric** | time |
| **Hardware** | Apple M3 (NEON); AWS m4.large (AVX2, Linux); Intel Core i9-14900HX (AVX2, Windows 11); AWS c5.large (AVX-512) |
| **OS** | macOS; Ubuntu 24.04; Windows 11 |
| **Toolchain** | Rust nightly (rust-toolchain.toml; version not stated); criterion; features fast_mode, professional_mode, rdm, plus nightly_avx512 for the AVX-512 column; libyuv through yuv-sys 0.3.7, version and build flags not stated |
| **Measured** | 2025-01 |
| **Last commit** | 2026-11-23 |
| **Platforms** | x86_64 (SSE4.1, AVX2, AVX-512 on nightly, runtime dispatch), aarch64 NEON (RDM, i8mm), wasm32 simd128, scalar fallback |
| **Install** | cargo add yuv |
| **Links** | [repository](https://github.com/awxkee/yuvutils-rs) · [documentation](https://docs.rs/yuv) · [benchmark](https://github.com/awxkee/yuvutils-rs/blob/master/README.md) |

## Verdict

The README only claims parity with libyuv or slightly better where it has SIMD, and its own table bears that out: on an Apple M3 the 8-bit conversions run 1.2x to 2.4x faster than libyuv, while on AVX2 and AVX-512 Linux machines they range from about 12% slower to 1.9x faster, mostly within 20% either way. The 10x-15x wins in the Windows column come from libyuv paths that look unvectorized in that build, not from a like-for-like comparison.

**Why tier C:** First-party criterion benchmarks with public code, the cargo commands and features, and every machine named, but no rustc version beyond nightly, no libyuv build details, no date, and the README does not say which of the crate's three precision modes its rows use.

## Use it when

- You convert video frames or camera buffers between YUV and RGB in Rust and want to drop the libyuv C/assembly build, especially on aarch64 where it measured faster.
- You need formats libyuv lacks, such as 10- and 12-bit RGB to YUV encoding, YCgCo-R or Sharp YUV.

## Skip it when

- You already link libyuv on x86_64 Linux: the measured gap is within about 20% either way and some rows (YUV 4:4:4->RGBA, 4:0:0->RGBA) are slower.
- You need bit-exact agreement with libyuv's output; the fixed-point paths and rounding differ.

## How it is fast

Hand-written SIMD kernels for each pixel layout and chroma subsampling (SSE4.1, AVX2, AVX-512, NEON with RDM and i8mm, wasm simd128), chosen at runtime, working in fixed-point arithmetic. You pick the precision: Fast uses libyuv's level of precision, Balanced (the default) and Professional are more exact and, per the docs, each step costs at least 30%.

## What it costs

- AVX-512 paths need the nightly_avx512 feature and a nightly compiler.
- Lots of unsafe SIMD intrinsics; the crate is fuzzed but large.
- Lower-precision Fast mode trades accuracy for speed if you opt into it.

## Problems with the evidence

- First-party numbers; no independent comparison was found.
- The tables were filled in between December 2024 and January 2025 and have not been rerun since, while the crate has had many releases (0.8.21 in November 2026).
- The README rows say only utils; the benchmark runs Fast, Balanced and Professional variants of each conversion, so which precision mode is compared to libyuv is not stated. If the rows are Fast mode, the default Balanced mode would be slower by the docs' own estimate of at least 30% per step.
- The Windows column has libyuv taking 3.62 to 5.82 ms for RGB24 paths but 557 µs for RGBA, a sign that its RGB24 code ran without SIMD in that build (an inference; build flags are not given). Treat the 10x Windows ratios as a build artifact, not as the general gap.
- The libyuv version behind yuv-sys 0.3.7 is not stated.

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-08</summary>

> Performance will be equal to libyuv or slightly higher on platforms where SIMD is implemented. Otherwise, equal or slower.
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> Tests performed on the image 1997x1331
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> `aarch64` tested on Mac Pro M3.
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> AVX2 tests performed on `m4.large` with Ubuntu 24.04 droplet.
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> AVX2 Win test performed on Windows 11 Intel Core i9-14900HX.
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> AVX-512 tests performed on `AWS c5.large` with Ubuntu 24.04 instance with command
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> cargo bench --bench yuv8 --manifest-path ./app/Cargo.toml --features fast_mode,professional_mode,rdm
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | Conversion             | time(NEON) | Time(AVX2 Win) | Time(AVX2) | Time(AVX-512) |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | utils RGB->YUV 4:2:0   |  255.25µs  |    354.25µs    |  973.17µs  |   722.87µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | libyuv RGB->YUV 4:2:0  |  306.80µs  |     3.62ms     |   1.10ms   |   972.52µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | utils RGBA->YUV 4:2:0  |  257.02µs  |    367.47µs    |  781.54µs  |   785.93µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | libyuv RGBA->YUV 4:2:0 |  429.36µs  |     2.70ms     |  846.69µs  |   707.33µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | utils YUV NV12->RGB    |  273.38µs  |    339.53µs    |  817.71µs  |   654.37µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | libyuv YUV NV12->RGB   |  621.11µs  |     5.46ms     |  979.96µs  |   800.85µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | utils YUV 4:2:0->RGB   |  346.13µs  |    375.34µs    |  923.83µs  |   614.19µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | libyuv YUV 4:2:0->RGB  |  675.72µs  |    5.8231ms    |   1.42ms   |    1.16ms     |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | utils YUV 4:2:0->RGBA  |  396.58µs  |    380.13µs    |  942.92µs  |   733.88µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | libyuv YUV 4:2:0->RGBA |  710.88µs  |    557.44µs    |   1.03ms   |   870.64µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | utils YUV 4:4:4->RGBA  |  429.60µs  |    366.85µs    |   1.10ms   |   819.17µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | libyuv YUV 4:4:4->RGBA |  596.55µs  |    525.90µs    |  963.66µs  |   803.62µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | utils YUV 4:0:0->RGBA  |  220.67µs  |    254.83µs    |  651.88µs  |   600.43µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> | libyuv YUV 4:0:0->RGBA |  522.71µs  |    1.8204ms    |  635.61µs  |   525.56µs    |
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/README.md)

> yuv-sys = "0.3.7"
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/app/Cargo.toml)

> c.bench_function("yuvutils RGB -> YUV 4:2:0 Fast", |b| {
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/app/benches/yuv8/main.rs)

> c.bench_function("yuvutils RGB -> YUV 4:2:0 Professional", |b| {
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/app/benches/yuv8/main.rs)

> c.bench_function("libyuv RGB -> YUV 4:2:0", |b| unsafe {
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/app/benches/yuv8/main.rs)

> /// In common case, each step for increasing accuracy have at least 30% slowdown.
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/src/yuv_support.rs)

> /// Minimal precision, but the fastest option. Same as libyuv does use.
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/src/yuv_support.rs)

> channel = "nightly"
>
> — [github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc…](https://github.com/awxkee/yuvutils-rs/blob/d29194cdf5708c4b828c756d46c3fffc996a61a9/rust-toolchain.toml)

</details>
