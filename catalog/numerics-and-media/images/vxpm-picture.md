# picture (image buffers, views and processing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Image buffer and view crate that matched image 0.24 on three of five benchmarks and ran about 2x faster on pixel diffing and Lanczos upsampling.

| | |
|---|---|
| **Beats** | The image crate 0.24 (ImageBuffer, GenericImageView, imageops::resize) |
| **Claimed result** | Criterion [low estimate high], picture vs image: Diff 256x256 [377.45 µs 379.36 µs 381.44 µs] vs [735.66 µs 744.57 µs 753.50 µs]; Fractal 256x256 8.3979 ms vs 9.1315 ms; Match 16x16 in 256x256 184.11 ms vs 190.29 ms; Lanczos downsample 55.451 ms vs 56.024 ms; Lanczos upsample 401.48 ms vs 863.81 ms. That is 1.96x, 1.09x, 1.03x, 1.01x and 2.15x (derived from page data) |
| **Workload** | 256x256 RGB images: summing absolute pixel differences, drawing a fractal, brute-force 16x16 template matching, and Lanczos3 down- and upsampling |
| **Metric** | time (Criterion) |
| **Hardware** | AMD Ryzen 5 1600 |
| **Toolchain** | cargo bench with lto = "thin" (rustc version not stated) |
| **Measured** | 2023-03 |
| **Last commit** | 2024-01-29 |
| **Platforms** | Any Rust target |
| **Install** | cargo add picture |
| **Links** | [repository](https://github.com/vxpm/picture) · [documentation](https://docs.rs/picture) · [benchmark](https://github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c66/README.md) |

## Verdict

The author's Criterion run shows picture about 2x faster than image 0.24 on a pixel-difference loop (379 vs 745 µs) and on Lanczos3 upsampling (401 vs 864 ms), but within 1% to 9% on the other three cases (fractal drawing, template matching, Lanczos3 downsampling). The author asks readers to take the numbers "with a grain of salt", and the crate has had no commits since January 2024.

**Why tier C:** First-party; the Criterion benchmark is in the repository and the CPU (Ryzen 5 1600) and lto = "thin" are stated, but no OS or rustc version, measured in March 2023.

## Use it when

- You write your own per-pixel loops over views and sub-views and want slice-speed access with disjoint mutable views

## Skip it when

- You need decoding/encoding of many formats and a large ecosystem; image remains the default
- Your work is dominated by downsampling or drawing, where it measured the same as image

## How it is fast

Views and buffers expose pixels as contiguous slices with unchecked (unsafe) indexing and iterator-based access, avoiding the per-pixel bounds-checked get_pixel/pixels() path of image's GenericImageView.

## What it costs

- Heavy use of unsafe for indexing
- Small, unmaintained crate

## Problems with the evidence

- Two of five benchmarks show a real gap; the other three are within noise to 9%
- The image-side diff goes through GenericImageView::pixels(), which a hand-written slice loop over image's raw buffer would also avoid
- Measured against image 0.24 in March 2023; uses unsafe extensively

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> benchmarks were executed on my ryzen 5 1600 with `lto = "thin"`.
>
> — [github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c…](https://github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c66/README.md)

> | Diff 256x256/Picture/           | [377.45 µs 379.36 µs 381.44 µs] | | Diff 256x256/Image/             | [735.66 µs 744.57 µs 753.50 µs] | | Fractal 256x256/Picture/        | [8.2667 ms 8.3979 ms 8.5334 ms] | | Fractal 256x256/Image/          | [9.0005 ms 9.1315 ms 9.2613 ms] | | Match 16x16 in 256x256/Picture/ | [183.25 ms 184.11 ms 185.00 ms] | | Match 16x16 in 256x256/Image/   | [188.99 ms 190…
>
> — [github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c…](https://github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c66/README.md)

> so take these results with a grain of salt.
>
> — [github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c…](https://github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c66/README.md)

> image::imageops::FilterType::Lanczos3,
>
> — [github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c…](https://github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c66/benches/picture_bench.rs)

> image = { version = "0.24", features = ["png"] }
>
> — [github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c…](https://github.com/vxpm/picture/blob/54a6f2c935063502803fa1e99c35c7fd08e33c66/Cargo.toml)

</details>
