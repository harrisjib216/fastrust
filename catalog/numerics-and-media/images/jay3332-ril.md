# ril (Rust Imaging Library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> High-level Rust imaging crate with animation and text support; 902 vs 940 ms against image-rs on a GIF benchmark, 1.53 vs 2.43 ms rendering text.

| | |
|---|---|
| **Beats** | The image crate (image-rs), with imageproc for text; Python Wand (ImageMagick) |
| **Claimed result** | GIF decode + invert + encode (600x600, 77 frames): ril 902.54 ms vs image-rs 940.42 ms vs Python Wand 1049.09 ms; text rendering (1715 glyphs): ril 1.5317 ms vs image-rs + imageproc 2.4332 ms. About 1.04x and 1.59x (derived from page data). |
| **Workload** | Decoding, inverting and re-encoding a 77-frame 600x600 GIF; rasterizing 1,715 glyphs of Inter at 20 px |
| **Metric** | Mean time over 10 seconds of runs |
| **Hardware** | Unnamed 10-core machine |
| **Measured** | 2022-08 |
| **Last commit** | 2025-08-22 |
| **Platforms** | Any; WebP needs native libwebp |
| **Install** | cargo add ril --features all-pure |
| **Links** | [repository](https://github.com/jay3332/ril) · [documentation](https://docs.rs/ril) · [benchmark](https://github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb11721/README.md) |

## Verdict

The GIF benchmark (decode, invert and re-encode 77 frames) is 902.54 ms for ril against 940.42 ms for image-rs, about 4%, and both sides use the gif crate for coding, so this is mostly the same work. The text-rendering case is a real gap, 1.5317 ms against 2.4332 ms for image-rs plus imageproc, but it compares fontdue with rusttype rasterizers more than the imaging libraries. "Usually even faster" overstates two benchmarks on an unnamed 10-core machine, and the project has been quiet since August 2025.

**Why tier C:** First-party; benchmark sources are in the repository, but the machine is only "10-cores" and no toolchain or date is given.

## Use it when

- Animated GIF/APNG processing with a simple high-level API
- Rendering text onto images

## Skip it when

- Raw codec speed: GIF coding goes through the same gif crate as image-rs
- Formats it lacks (BMP, TIFF) or 16-bit pixels, which it downscales to 8 bits

## How it is fast

Lazy frame-by-frame decoding and encoding of animated images, fontdue for glyph rasterization, and fast_image_resize for resizing.

## What it costs

- Smaller format coverage than image
- WebP depends on libwebp (C)

## Problems with the evidence

- Two benchmarks, unnamed 10-core machine, no toolchain
- GIF gain is about 4%, within what a different machine could change

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Even better, benchmarks prove that RIL, even with its high-level interface, is as performant and usually even faster than leading imaging crates such as `image-rs`.
>
> — [github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb1172…](https://github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb11721/README.md)

> ### Decode GIF + Invert each frame + Encode GIF (600x600, 77 frames) Performed locally (10-cores)
>
> — [github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb1172…](https://github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb11721/README.md)

> | ril (combinator)                              | 902.54 ms                                             |
>
> — [github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb1172…](https://github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb11721/README.md)

> | image-rs (low-level hardcoded GIF en/decoder) | 940.42 ms                                             |
>
> — [github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb1172…](https://github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb11721/README.md)

> | Python, wand (ImageMagick)                    | 1049.09 ms                                            |
>
> — [github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb1172…](https://github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb11721/README.md)

> ### Rasterize and render text (Inter font, 20px, 1715 glyphs)
>
> — [github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb1172…](https://github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb11721/README.md)

> | ril (combinator)                              | 1.5317 ms                                             |
>
> — [github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb1172…](https://github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb11721/README.md)

> | image-rs + imageproc                          | 2.4332 ms                                             |
>
> — [github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb1172…](https://github.com/jay3332/ril/blob/3587fa44985ad7ad35bb1ecf63d3b24bdfb11721/README.md)

</details>
