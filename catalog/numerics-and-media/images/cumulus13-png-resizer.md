# png-resizer (PNG resizing CLI on fast_image_resize)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Small PNG resizing CLI over fast_image_resize; its 3-5x-faster-than-ImageMagick figure is not backed by any published measurement.

| | |
|---|---|
| **Beats** | ImageMagick (also Pillow and Go's standard library), versions not stated |
| **Claimed result** | vs ImageMagick ~3-5x faster; vs Pillow (Python) ~4-6x faster; vs Go standard library ~2-3x faster (no measurements published) |
| **Workload** | Resizing PNG files (unspecified) |
| **Metric** | Not stated |
| **Last commit** | 2026-01-12 |
| **Platforms** | Any platform with a Rust toolchain |
| **Install** | cargo install png-resizer |
| **Links** | [repository](https://github.com/cumulus13/png-resizer) · [documentation](https://docs.rs/png-resizer) · [benchmark](https://github.com/cumulus13/png-resizer/blob/356c9b1ac49ee5e7835ffd7728c99e5c9d492074/README.md) |

## Verdict

The README's '~3-5x faster' than ImageMagick, '~4-6x' than Pillow and '~2-3x' than Go come with no measurement, machine, image or command; the repository has no benchmark code, and the page it cites for performance, fast_image_resize's benchmarks, compares the library against the image and resize crates and libvips, not against ImageMagick, Pillow or Go. A whole-file CLI run also includes PNG decoding and encoding, which that library-level comparison leaves out.

**Why tier D:** Unsourced ranges in a README, with no harness or data.

## Use it when

- You want a single-purpose PNG resize command with correct sRGB-linear conversion and no C dependencies

## Skip it when

- You need formats other than PNG or ImageMagick's broader operations
- You chose it for speed: measure against ImageMagick or libvips (vipsthumbnail) on your own images first

## How it is fast

Resizing is done by fast_image_resize, which uses SIMD convolution kernels (SSE4.1, AVX2, NEON) and rayon threads; decoding and encoding go through the image crate.

## What it costs

- PNG only

## Problems with the evidence

- No benchmark code, data or machine; the cited library benchmarks do not include ImageMagick, Pillow or Go

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> - **vs ImageMagick**: ~3-5x faster - **vs Pillow (Python)**: ~4-6x faster - **vs Go standard library**: ~2-3x faster
>
> — [github.com/cumulus13/png-resizer/blob/356c9b1ac49ee5e7835ffd7728c99…](https://github.com/cumulus13/png-resizer/blob/356c9b1ac49ee5e7835ffd7728c99e5c9d492074/README.md)

> This tool uses `fast_image_resize`, which is one of the fastest image resizing libraries available:
>
> — [github.com/cumulus13/png-resizer/blob/356c9b1ac49ee5e7835ffd7728c99…](https://github.com/cumulus13/png-resizer/blob/356c9b1ac49ee5e7835ffd7728c99e5c9d492074/README.md)

> - [Performance comparison of image libraries](https://github.com/Cykooz/fast_image_resize#benchmarks)
>
> — [github.com/cumulus13/png-resizer/blob/356c9b1ac49ee5e7835ffd7728c99…](https://github.com/cumulus13/png-resizer/blob/356c9b1ac49ee5e7835ffd7728c99e5c9d492074/README.md)

> - libvips (single-threaded mode)
>
> — [github.com/Cykooz/fast_image_resize/blob/e1e579831465b98a2e0e0b3835…](https://github.com/Cykooz/fast_image_resize/blob/e1e579831465b98a2e0e0b3835556a3bd1c2f97a/README.md)

> ### Resize RGB8 image (U8x3) 4928x3279 => 852x567
>
> — [github.com/Cykooz/fast_image_resize/blob/e1e579831465b98a2e0e0b3835…](https://github.com/Cykooz/fast_image_resize/blob/e1e579831465b98a2e0e0b3835556a3bd1c2f97a/README.md)

</details>
