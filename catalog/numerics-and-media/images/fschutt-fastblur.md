# fastblur (box-blur approximation of Gaussian blur)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Linear-time Gaussian blur approximation (three box blurs) whose cost is independent of radius: 8 ms where imageproc took 4 ms at 3 px and 28 ms at 10 px.

| | |
|---|---|
| **Beats** | imageproc's Gaussian blur (version not stated) |
| **Claimed result** | fastblur 8ms regardless of radius; imageproc 4ms at a 3px blur and 28ms at a 10px blur. fastblur is 2x slower at 3 px and 3.5x faster at 10 px (derived from page data). |
| **Workload** | Gaussian blur of an RGB image (size not stated) at radius 3 and 10 |
| **Metric** | time per blur (ms) |
| **Measured** | 2019-07 |
| **Last commit** | 2026-07-29 |
| **Platforms** | Any Rust target |
| **Install** | cargo add fastblur (crates.io 0.1.1; newer changes are git-only) |
| **Links** | [repository](https://github.com/fschutt/fastblur) · [documentation](https://docs.rs/fastblur) · [benchmark](https://github.com/fschutt/fastblur/blob/3c3b9db112ad463a8d401fbca4b4f896feb8d5e1/README.md) |

## Verdict

The README's only numbers, from 2019, put fastblur at a constant 8 ms against imageproc's 4 ms at a 3 px blur and 28 ms at 10 px: faster only for larger radii, half as fast for small ones. Image size, hardware and versions are not given, and the author says it is not the fastest Gaussian blur.

**Why tier D:** Single figures in prose from the author, with no image size, hardware, harness or versions.

## Use it when

- Large blur radii, such as UI shadows or backgrounds, where a direct kernel gets expensive

## Skip it when

- Small radii, where imageproc was twice as fast
- You need an exact Gaussian rather than a box-blur approximation

## How it is fast

It approximates the Gaussian with three successive box blurs computed with running sums (after Ivan Kutskir's 'fastest Gaussian blur' write-up), so each pass costs the same per pixel whatever the radius, while a direct kernel grows with the radius.

## What it costs

- Box-blur approximation, not an exact Gaussian kernel
- Fixed per-pixel cost even for tiny radii

## Problems with the evidence

- 2019 prose figures with no image size, hardware or imageproc version
- imageproc's blur implementation has changed since 2019
- The published crate (0.1.1, 2020) predates the 2026 rewrite in the repository

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> __NOTE__: This is not "the fastest" Gaussian blur. It currently takes 8ms - but it is independent of the blur size. A regular Gaussian blur depends on the size of the blur. At a 3px blur, the example from the `imageproc` library needs 4ms. At a 10px blur, it already needs 28ms. And so on. This library always needs 8ms, no matter of the size of the blur.
>
> — [github.com/fschutt/fastblur/blob/3c3b9db112ad463a8d401fbca4b4f896fe…](https://github.com/fschutt/fastblur/blob/3c3b9db112ad463a8d401fbca4b4f896feb8d5e1/README.md)

> Fast (linear time) implementation of the Gaussian Blur algorithm in Rust. Original taken from http://blog.ivank.net/fastest-gaussian-blur.html
>
> — [github.com/fschutt/fastblur/blob/3c3b9db112ad463a8d401fbca4b4f896fe…](https://github.com/fschutt/fastblur/blob/3c3b9db112ad463a8d401fbca4b4f896feb8d5e1/README.md)

</details>
