# resize (image resampling)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Simple pure-Rust resampler that is 1.3x-2.3x faster than the image crate's resize, but 4x-10x slower than fast_image_resize.

| | |
|---|---|
| **Beats** | image 0.25.6 resize (imageops) on the same images and filters |
| **Claimed result** | 4928x3279 -> 852x567, ms, image vs resize (single-threaded), Ryzen 9 5950X: RGB8 Lanczos3 176.09 vs 137.70, Bilinear 80.24 vs 48.57, Nearest 30.36 vs 8.50; L8 Lanczos3 116.76 vs 69.89; RGB32F Lanczos3 145.36 vs 72.48. Ratios 1.28x, 1.65x, 3.57x, 1.67x and 2.0x (derived from page data). Neoverse-N1: RGB8 Lanczos3 393.06 vs 270.53; L8 Lanczos3 214.51 vs 92.19. Ratios 1.45x and 2.33x (derived from page data). fast_image_resize on RGB8 Lanczos3: 37.26 ms without SIMD and 13.52 ms with AVX2, 3.7x and 10.2x faster than resize (ratios derived from page data) |
| **Workload** | Downscaling a 4928x3279 photo to 852x567, single-threaded, with nearest, box, bilinear, bicubic and Lanczos3 filters on RGB8, L8, 16-bit and f32 pixels; time per resize. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 5950X, DDR4-4000 (x86_64); Neoverse-N1 2GHz, Oracle Cloud VM.Standard.A1.Flex (ARM64) |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | Rust 1.97.1, criterion 0.7.0; resize 0.8.9 in single-threaded mode, image 0.25.6, fast_image_resize 6.0.1 |
| **Measured** | 2026-07 |
| **Last commit** | 2026-02-07 |
| **Platforms** | Any; pure Rust with no SIMD intrinsics; no_std with libm |
| **Install** | cargo add resize |
| **Links** | [repository](https://github.com/PistonDevelopers/resize) · [documentation](https://docs.rs/resize) · [benchmark](https://github.com/Cykooz/fast_image_resize/blob/main/benchmarks-x86_64.md) |

## Verdict

In fast_image_resize's independent benchmark, single-threaded resize 0.8.9 beats the image crate by 1.3x (RGB8 Lanczos3) to 2x (RGB32F Lanczos3) on x86_64 and 1.5x to 2.3x on ARM64, so it is faster than the default. But it has no SIMD and fast_image_resize's plain-Rust path alone is 3.7x faster than it, 10x with AVX2; and image's next major version switches to a much faster resizer.

**Why tier A:** Public criterion benchmarks run by a third party (fast_image_resize's author) with CPU, OS, rustc version and every crate version stated, on x86_64 and ARM64.

## Use it when

- You resize many images of the same dimensions and want a small, dependency-light, pure-Rust resizer that beats image 0.25's resize.
- You need alpha-correct RGBA resizing in pure Rust: its RGBA8P/RGBA16P formats premultiply during scaling, which image 0.25 does not do.
- You need no_std resizing.

## Skip it when

- Resize speed matters: fast_image_resize is 3.7x faster without SIMD and about 10x faster with AVX2 on the same benchmark.
- You need luma-with-alpha (LA) images: the benchmark notes resize does not support those pixel formats.

## How it is fast

A resizer is built once for a given source size, destination size, pixel format and filter, precomputing the convolution coefficients for the horizontal and vertical passes and allocating its scratch buffer, so repeated resizes do no allocation. The two separable passes run in f32 over typed rgb pixels and, with the default rayon feature, split rows across threads.

## What it costs

- No SIMD: performance relies on LLVM auto-vectorizing f32 loops.
- Resizer instances are tied to one source size, destination size and format.

## Problems with the evidence

- The numbers come from a competitor's benchmark; resize's own README just says Fast and publishes no numbers.
- resize runs single-threaded here, but its default features include rayon, so a default build may use several threads and finish faster in wall-clock time.
- image's development branch (the future 1.0) has replaced its resizer with pic-scale-safe; once released, the gap to the default will close or reverse.

## Evidence

<details>
<summary>30 quotes from the sources, checked 2026-12-08</summary>

> CPU: AMD Ryzen 9 5950X
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> Ubuntu 24.04 (linux 7.0.0)
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> Rust 1.97.1
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> image = "0.25.6"
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> resize = "0.8.9" (<https://crates.io/crates/resize>, single-threaded mode)
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> Resize RGB8 image (U8x3) 4928x3279 => 852x567
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> Numbers in the table mean the duration of the image resizing in milliseconds.
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> |            | Nearest |  Box  | Bilinear | Bicubic | Lanczos3 |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> | image      |  30.36  |   -   |  80.24   | 135.29  |  176.09  |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> | resize     |  8.50   | 24.37 |  48.57   |  92.43  |  137.70  |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> | fir rust   |  0.28   | 10.75 |  15.62   |  26.21  |  37.26   |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> | fir avx2   |  0.28   | 2.65  |   3.55   |  6.90   |  13.52   |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> | image      |  28.88  |   -   |  60.77   |  89.05  |  116.76  |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> | resize     |  7.07   | 11.83 |  21.53   |  44.31  |  69.89   |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> Resize RGB32F image (F32x3) 4928x3279 => 852x567
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> | image      |  28.91  |   -   |  62.84   | 102.42  |  145.36  |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> | resize     |  11.57  | 15.51 |  24.37   |  48.59  |  72.48   |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> The `image` crate does not support multiplying and dividing by alpha channel.
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> The `resize` crate does not support this pixel format.
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-x86_64.md)

> CPU: Neoverse-N1 2GHz (Oracle Cloud Compute, VM.Standard.A1.Flex)
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-arm64.md)

> | image    |  83.47  |   -    |  161.06  | 279.08  |  393.06  |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-arm64.md)

> | resize   |  17.85  | 57.03  |  99.40   | 181.91  |  270.53  |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-arm64.md)

> | image    |  75.08  |   -   |  107.05  | 159.00  |  214.51  |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-arm64.md)

> | resize   |  10.58  | 25.99 |  39.19   |  69.52  |  92.19   |
>
> — [github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff…](https://github.com/Cykooz/fast_image_resize/blob/ce36aeb20ed4a33805baa3c0ff4caff7cf163e19/benchmarks-arm64.md)

> * Fast, with support for many pixel formats
>
> — [github.com/PistonDevelopers/resize/blob/d4a9403b344a66d85512709c2f9…](https://github.com/PistonDevelopers/resize/blob/d4a9403b344a66d85512709c2f9c06522d2bbbdf/README.md)

> * Tuned for resizing to the same dimensions multiple times: uses preallocated buffers and matrixes
>
> — [github.com/PistonDevelopers/resize/blob/d4a9403b344a66d85512709c2f9…](https://github.com/PistonDevelopers/resize/blob/d4a9403b344a66d85512709c2f9c06522d2bbbdf/README.md)

> default = ["std", "rayon"]
>
> — [github.com/PistonDevelopers/resize/blob/d4a9403b344a66d85512709c2f9…](https://github.com/PistonDevelopers/resize/blob/d4a9403b344a66d85512709c2f9c06522d2bbbdf/Cargo.toml)

> /// RGBA, 8-bit per component. RGB components will be converted to premultiplied during scaling, and then converted back to uncorrelated.
>
> — [github.com/PistonDevelopers/resize/blob/d4a9403b344a66d85512709c2f9…](https://github.com/PistonDevelopers/resize/blob/d4a9403b344a66d85512709c2f9c06522d2bbbdf/src/lib.rs)

> pic-scale-safe = "0.1.5"
>
> — [github.com/image-rs/image/blob/e70e9fe5073f4b298a33b72993847241a8ea…](https://github.com/image-rs/image/blob/e70e9fe5073f4b298a33b72993847241a8eaaca6/Cargo.toml)

> # we are already working on 1.0.0 in git, but we're keeping the old version here
>
> — [github.com/image-rs/image/blob/e70e9fe5073f4b298a33b72993847241a8ea…](https://github.com/image-rs/image/blob/e70e9fe5073f4b298a33b72993847241a8eaaca6/Cargo.toml)

</details>
