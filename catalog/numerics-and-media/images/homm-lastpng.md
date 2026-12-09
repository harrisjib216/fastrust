# LastPNG (lossless PNG encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Fast lossless PNG encoder: about 16x libpng at level 6 and 1.65x to 2.8x the png crate's fast presets.

| | |
|---|---|
| **Beats** | Rust's png crate 0.18.1 (what the image crate uses); libpng 1.6.59 with zlib 1.4 or zlib-ng; oxipng 10.2.1 |
| **Claimed result** | README: up to 16 times faster than libpng with zlib and up to 5 times faster than the png crate. Level 1: 1.65x as fast as png's fastest preset, almost 10% smaller files; whole corpus 2.43 s (1280 MB) vs png fast 6.81 s (1167 MB). Level 2 nearly 16x as fast as libpng+zlib level 6; level 3 about 11x faster than libpng+zlib-ng level 9 with roughly 6% smaller files. Fastest preset 4.34 GB/s on one core |
| **Workload** | In-memory encoding of a 1 GB corpus of 4,079 PNG images, each decoded and verified after encoding. |
| **Metric** | total encoding time (s) and output size (MB) |
| **Hardware** | Apple M4 Pro (one core per encoder) |
| **OS** | macOS (implied by the M4 Pro; not stated) |
| **Measured** | 2026 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Rust crate, C API and a Pillow plugin |
| **Install** | cargo add lastpng (or pip install lastpng for the Pillow plugin) |
| **Links** | [repository](https://github.com/homm/lastpng) · [documentation](https://docs.rs/lastpng) · [benchmark](https://github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd23c/README.md) |

## Verdict

Against libpng the claim holds: level 2 is nearly 16x as fast as libpng with zlib at level 6 at comparable size, and level 3 about 11x faster than libpng with zlib-ng at level 9 with 6% smaller files. Against the png crate, the default for Rust, the text supports less than the headline 5x: level 1 is 1.65x as fast as png's fastest preset with files almost 10% smaller, and 2.43 s against 6.81 s for png's fast preset at 10% larger output (2.8x, derived from page data); the 5x is visible only in the chart. OxiPNG is beaten on both time and size only at its level 0.

**Why tier C:** First-party, with the benchmark harness and corpus in the repository and the machine stated (Apple M4 Pro, single-threaded encoders), but no compiler versions or flags; some comparisons are only in a chart image.

## Use it when

- Encoding many PNGs where encode time dominates, such as screenshots, thumbnails or image pipelines
- Replacing libpng/zlib level 6 in Pillow through the plugin

## Skip it when

- You need the smallest PNGs: OxiPNG above level 0 still wins on size
- You need RGB values in fully transparent pixels preserved: the README says they may change

## How it is fast

Its own DEFLATE encoder with fast match finding and automatic choice of palette, bit depth and color type, tuned on a large image corpus, where libpng drives general-purpose zlib.

## What it costs

- May rewrite color values of fully transparent pixels

## Problems with the evidence

- The crates.io description calls it vibe-coded
- The png-crate 5x headline is backed only by a chart image; the text supports 1.65x to 2.8x
- First-party, one machine, toolchain not stated
- MaxEffort (level 6) is marked experimental

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> It is up to 16 times faster than `libpng` with `zlib` and up to 5 times faster than Rust's `png` crate, with comparable output sizes. The fastest preset achieves a throughput of 4.34 GB/s on a single Apple M4 Pro core
>
> — [github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd2…](https://github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd23c/README.md)

> The benchmark measures in-memory PNG encoding on an Apple M4 Pro using a 1 GB test corpus of 4,079 images. Each encoded image is decoded and verified against the original.
>
> — [github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd2…](https://github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd23c/README.md)

> - **rust-png** is the Rust `png` crate (0.18.1).
>
> — [github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd2…](https://github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd23c/README.md)

> On this corpus, LastPNG level 1 is 1.65× as fast as Rust's `png` fastest preset and produces files that are almost 10% smaller. Level 2 is nearly 16× as fast as `libpng` with `zlib` at level 6, with comparable output size. Level 3 is about 11× faster than `libpng` with `zlib-ng` at level 9, producing roughly 6% smaller files. LastPNG outperforms OxiPNG on both time and size only at OxiPNG level 0.
>
> — [github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd2…](https://github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd23c/README.md)

> | lastpng  | 1      |       2.43 | 1280 |
>
> — [github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd2…](https://github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd23c/README.md)

> | rust-png | fast   |       6.81 | 1167 |
>
> — [github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd2…](https://github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd23c/README.md)

> RGB values in fully transparent pixels may change.
>
> — [github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd2…](https://github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd23c/README.md)

> Each encoder is single-threaded;
>
> — [github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd2…](https://github.com/homm/lastpng/blob/f2223fc61f5da1df813a3554952697c3c2fdd23c/bench/README.md)

> A vibe-coded, blazingly fast PNG compressor
>
> — [crates.io/api/v1/crates/lastpng](https://crates.io/api/v1/crates/lastpng)

</details>
