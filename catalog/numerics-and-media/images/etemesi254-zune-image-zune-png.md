# zune-png (PNG decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0 OR Zlib` · 🟢 active

> Pure-Rust PNG/APNG decoder; faster than the png crate on 8-bit interlaced images, but png 0.18 is faster on average across a 2,848-image corpus.

| | |
|---|---|
| **Beats** | png 0.18 (image-rs/png), the image crate's PNG decoder |
| **Claimed result** | Decode time, image-rs/png vs zune-png: baseline 149.3 ms vs 135.0 ms, interlaced 8bpp 232.8 ms vs 139.7 ms (zune-png 1.11x and 1.67x faster); 16 bpp 163.7 ms vs 186.3 ms, palette 28.31 ms vs 35.21 ms (png 1.14x and 1.24x faster). Across the 2848-image QOI corpus (image-rs blog, June 2026, zune-png 0.5.0-rc1): png 410.8 vs zune-png 394.6 MP/s average on a Ryzen 9 7950X and 387.7 vs 327.6 MP/s on an Apple M4 (png about 1.04x and 1.18x faster, derived from page data). |
| **Workload** | Decoding PNG files: 8-bit baseline, 8-bit Adam7 interlaced, 16-bit and palette images; criterion time per image. |
| **Metric** | time |
| **Hardware** | Not stated (Darwin) |
| **OS** | Darwin (macOS) |
| **Measured** | 2026-09-21 |
| **Adoption** | 505 stars |
| **Last commit** | 2026-10-24 |
| **Platforms** | Any; SSE and NEON intrinsics for unfiltering, scalar fallback |
| **Install** | cargo add zune-png |
| **Links** | [repository](https://github.com/etemesi254/zune-image) · [documentation](https://docs.rs/zune-png) · [benchmark](https://github.com/etemesi254/zune-image/blob/dev/benchmarks/benchmark-results.md) |

## Verdict

zune-png still wins on some image types in its author's run (1.11x on a baseline 8-bit image, 1.67x on interlaced 8-bit), but png is faster on 16-bit (1.14x) and palette images (1.24x), and across a 2,848-image corpus png 0.18 is faster on average on both x86_64 (1.04x) and Apple M4 (1.18x). The default has caught up; zune-png only pays off for workloads dominated by the image types it wins.

**Why tier B:** The per-image-type numbers are first-party (zune-image's author, Darwin, no CPU or rustc stated); the corpus-wide comparison comes from the png crate's maintainers, independent of zune-png's author, with CPUs stated and a public harness but no rustc version.

## Use it when

- You decode many interlaced or 8-bit RGB/RGBA PNGs and PNG decoding shows up in profiles.

## Skip it when

- Your images are mostly 16-bit or palette-based; the png crate was faster there.
- You decode through the image crate and do not want a second PNG decoder.

## How it is fast

zune-png pairs its own inflate implementation (zune-inflate) with SSE and NEON intrinsics for PNG unfiltering, the two stages that dominate PNG decode time.

## What it costs

- Expands images below 8 bits per pixel to 8 bits automatically.
- Smaller user base than the png crate, which the image crate uses.

## Problems with the evidence

- Single first-party run on an unspecified Darwin machine; no x86_64 numbers are published alongside.
- The png crate has itself become much faster: in the same run it decodes 1.6x to 3.3x faster than spng, while Google's 2022 benchmark had png slower than spng on large images.
- The zune-image README says its decoders are "some of the fastest" without per-format qualifiers.
- The corpus comparison tested zune-png 0.5.0-rc1 (April 2024) and was published by the png crate's maintainers; no corpus run of zune-png 0.5.1 or later has been published.
- The zune-image run's Cargo.lock resolves png to 0.18.1, not the 0.18.0-rc.3 its Cargo.toml names.

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-05</summary>

> | **PNG decoding baseline**        | image-rs/png | 149.3 ms    | 40.12 MiB/s       | 1.11× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                  | zune-png     | 135.0 ms    | 44.38 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **PNG decoding interlaced 8bpp** | image-rs/png | 232.8 ms    | 43.33 MiB/s       | 1.67× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                  | zune-png     | 139.7 ms    | 72.22 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **PNG decoding  16 bpp**         | image-rs/png | 163.7 ms    | 46.92 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                  | zune-png     | 186.3 ms    | 41.23 MiB/s       | 1.14× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | **PNG decoding palette image**   | image-rs/png | 28.31 ms    | 184.1 MiB/s       | **Winner**        |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                  | zune-png     | 35.21 ms    | 148.0 MiB/s       | 1.24× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> |                                  | spng         | 297.4 ms    | 20.15 MiB/s       | 2.20× slower      |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | Benchmark | Library | Darwin Time | Darwin Throughput | Darwin Comparison |
>
> — [github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d31…](https://github.com/etemesi254/zune-image/blob/2f9086b07cdf5a36621ce18f79d310f99b751de9/benchmarks/benchmark-results.md)

> | venice-2000x3000.png | 128.9 | 102.4 | 126% |
>
> — [github.com/google/decoder-benchmarks-for-rust](https://github.com/google/decoder-benchmarks-for-rust)

> Fast image decoders and encoders: `zune-*` image decoders are some of the fastest,
>
> — [github.com/etemesi254/zune-image](https://github.com/etemesi254/zune-image)

> To avoid bias, we compare performance across all 2848 images from the independent, third-party QOI benchmark corpus that contains many different kinds of images.
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Ryzen 9 7950X image-png: 410.8 MP/s (average) 339.9 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> zune-png: 394.6 MP/s (average) 313.2 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> Apple M4 image-png: 387.7 MP/s (average) 310.5 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

> zune-png: 327.6 MP/s (average) 253.7 MP/s (geomean)
>
> — [blog.image-rs.org/2026/06/18/png-adoption.html](https://blog.image-rs.org/2026/06/18/png-adoption.html)

</details>
