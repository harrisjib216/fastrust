# imgrs (Pillow-compatible image library for Python, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (PyO3)` · `Apache-2.0` · 🟡 stale

> Pillow-like Python image library in Rust; its 196x-faster-loading headline is a lazy open rounded to 0.00 ms, and Pillow still wins rotate, crop and several filters.

| | |
|---|---|
| **Beats** | Pillow 11.3.0 (0.1.0 run) and 12.0.0 (0.3.0 run) |
| **Claimed result** | Site and 0.1.0 results (1920x1080 JPEG, Pillow 11.3.0): Open 0.49 vs 0.00 ms ('196x'), Save PNG 134.11 vs 15.75 ms (8.5x), Resize 16.33 vs 10.59 ms (1.5x); Pillow faster on grayscale, rotate 90, flip, crop, split and composite (0.4-0.9x). 0.3.0 results (500x500 PNG, Pillow 12.0.0): Load 1.30 vs 0.37 ms (3.5x); Save PNG 7.06 vs 3.04 ms (2.3x); Chain Operations 7.63 vs 6.73 ms (1.13x); Rotate 45 0.44 vs 5.17 ms (0.08x); Crop 0.01 vs 0.13 ms (0.11x) |
| **Workload** | Single-image operations (open/load, save PNG, resize, colour adjustments, filters, rotate, crop, a chained pipeline) on one 1920x1080 JPEG or one 500x500 PNG |
| **Metric** | Mean milliseconds per operation |
| **Hardware** | Linux x86_64 (CPU not stated) |
| **OS** | Linux |
| **Toolchain** | Python 3.12; imgrs 0.1.0 and 0.3.0 |
| **Measured** | 2025-11-24 |
| **Last commit** | 2026-01-29 |
| **Platforms** | CPython 3.8+ wheels |
| **Install** | pip install imgrs |
| **Links** | [repository](https://github.com/grandpaej/imgrs) · [documentation](https://grandpaej.github.io/imgrs) · [benchmark](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/V0_3_0_RESULTS.md) |

## Verdict

The site's '196x faster image loading, 8.5x faster saving' comes from the 0.1.0 benchmark, where Pillow's open took 0.49 ms and imgrs's 0.00 ms because imgrs defers decoding: a rounding artefact on a lazy call, not a load. In the same run Pillow won six of nine tests. The project's own later 0.3.0 run (500x500 PNG, 2025-11-24) measured loading at 3.5x and saving at 2.3x, with Pillow 12x faster at rotating by 45 degrees and 9x faster at cropping, and a chain of operations only 1.13x faster in imgrs. Moderate wins on a few operations hold; the headline does not.

**Why tier C:** First-party scripts and results in the repository on 'Linux x86_64' with Python and Pillow versions stated, but no CPU, a single small test image, and 10-50 iterations.

## Use it when

- Resize, brightness/contrast and save-heavy pipelines where its own benchmarks show 1.5-5x over Pillow

## Skip it when

- Geometric transforms such as rotate and crop, where Pillow was 9-12x faster in its own 0.3.0 run
- You need Pillow's full API and plugin ecosystem

## How it is fast

Operations call Rust's image, imageproc and fast_image_resize crates (SIMD resize, separable Gaussian blur) through PyO3, and Image.open defers decoding until the pixels are needed.

## What it costs

- Pillow-compatible for common operations only

## Problems with the evidence

- The 196x figure is 0.49 ms against a rounded 0.00 ms for a call that does not decode
- Single test images, no CPU stated
- The README badge says MIT while Cargo.toml and PyPI say Apache-2.0

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> 196x faster image loading, 8.5x faster saving.
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/index.html)

> Imgrs provides a Pillow-compatible API while delivering significantly better performance for common image operations.
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/README.md)

> | **Open Image** | 0.49 | 0.00 | ⚡ **imgrs** | **196x** | | **Save PNG** | 134.11 | 15.75 | ⚡ **imgrs** | **8.5x** | | **Resize (BILINEAR)** | 16.33 | 10.59 | ⚡ **imgrs** | **1.5x** |
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/FINAL_RESULTS.md)

> - Lazy loading strategy - Defers actual decoding
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/FINAL_RESULTS.md)

> - **Pillow wins**: 6 tests (Transform operations)
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/FINAL_RESULTS.md)

> | **Composite Workflow** | 39.64 | 45.01 | Pillow | 0.9x |
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/FINAL_RESULTS.md)

> - **Pillow**: 11.3.0 - **imgrs**: 0.1.0 (with SIMD optimizations) - **Test Image**: 1920x1080 JPEG
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/FINAL_RESULTS.md)

> - **Pillow**: 12.0.0 - **imgrs**: 0.3.0 - **Test Image**: examples/img/geometric.png (500x500 PNG) - **Iterations**: 10 per test (with 2 warmup runs) - **Date**: 2025-11-24
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/V0_3_0_RESULTS.md)

> | **Load Image** | 1.30 | 0.37 | ⚡ **imgrs** | **3.5x** |
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/V0_3_0_RESULTS.md)

> | **Save PNG** | 7.06 | 3.04 | ⚡ **imgrs** | **2.3x** |
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/V0_3_0_RESULTS.md)

> | **Chain Operations** | 7.63 | 6.73 | ⚡ **imgrs** | **1.13x** 🏆 |
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/V0_3_0_RESULTS.md)

> | **Rotate 45°** | 0.44 | 5.17 | Pillow | 0.08x (12x slower) |
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/V0_3_0_RESULTS.md)

> | **Crop (200x200)** | 0.01 | 0.13 | Pillow | 0.11x (9x slower) |
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/V0_3_0_RESULTS.md)

> - **Platform**: Linux x86_64 - **Python**: 3.12
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/V0_3_0_RESULTS.md)

> [![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/README.md)

> | **Rotate 90°** | 4.83 | 9.11 | Pillow | 0.5x |
>
> — [github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e…](https://github.com/grandpaej/imgrs/blob/2af045d2e46e4cb0a5d1f3efb1f62fa946e0cdb8/benchmark/FINAL_RESULTS.md)

</details>
