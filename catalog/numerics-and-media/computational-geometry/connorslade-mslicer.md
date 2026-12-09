# mslicer (open-source MSLA resin printer slicer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Polygon clipping and triangulation](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `GPL-3.0` · 🟢 active

> An open-source resin-printer slicer that slices test models in well under a second to a few seconds, where vendor slicers take tens of seconds to minutes.

| | |
|---|---|
| **Beats** | ChituBox, Lychee (free and beta) and Anycubic Photon Workshop, the common vendor resin slicers |
| **Claimed result** | 'Often 20× to 120× faster than competing slicers' (per-model times are in charts only) |
| **Workload** | Slice three meshes (318k, 2.6M and 29k faces; 242 to about 2k layers) at 50 µm for an 11520x5120 printer, with and without anti-aliasing |
| **Metric** | slice time per model |
| **Hardware** | Framework 13, Intel Core Ultra 7 165H |
| **Measured** | 2026-04-15 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, Windows, macOS (GitHub releases, Flathub, nixpkgs) |
| **Install** | Download a release, or flatpak install com.connorcode.mslicer, or nixpkgs mslicer |
| **Links** | [repository](https://github.com/connorslade/mslicer) · [documentation](https://mslicer.com/docs/getting-started) · [benchmark](https://mslicer.com/docs/benchmark) |

## Verdict

The benchmark page slices three models (Stanford Dragon, 318k faces; a 2.6M-face wave-simulation mesh; a 29k-face, 2k-layer stress test) at 50 µm for a Saturn 3 Ultra on an Intel Core Ultra 7 165H laptop, with and without anti-aliasing. The numbers are only in the bar charts. Read from them, mslicer takes 146 ms, 270 ms and 1.3 s without anti-aliasing, against 33.9 s, 10.3 s and 51.3 s for the fastest competitor, Photon Workshop, and 52.3 s, 18.1 s and 4m 44s for ChituBox; with anti-aliasing it is 478 ms, 529 ms and 4.3 s against 31.1 s, 7.9 s and 47.0 s for Photon Workshop. That is roughly 11x-230x against the fastest rival and more against ChituBox and Lychee (read from charts), so 'often 20x to 120x' is a fair summary, and the page notes mslicer is the only one doing 3D anti-aliasing. How the closed-source GUI slicers were timed is not described, and Lychee's free-tier 20-second wait was excluded.

**Why tier D:** First-party; hardware and settings stated, but results are chart-only and the timing method for the GUI competitors is not described.

## Use it when

- You slice large or detailed models for Chitu, Elegoo, NanoDLP or SVG output and wait on slicing

## Skip it when

- Your printer's format is not supported, or you rely on vendor features such as automatic supports and hollowing beyond what mslicer offers

## How it is fast

Partitions mesh segments by layer band and slices layers in parallel with rayon, writing output formats directly instead of going through a GUI-bound pipeline.

## What it costs

- Fewer printer formats and less ecosystem polish than vendor slicers

## Problems with the evidence

- Chart-only numbers; competitor timing method not described
- One laptop and one printer profile

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Often 20× to 120× faster than competing slicers; see the [benchmark results].
>
> — [github.com/connorslade/mslicer/blob/675e23a1aee877781d2266061beba4b…](https://github.com/connorslade/mslicer/blob/675e23a1aee877781d2266061beba4b8c27270d9/Readme.md)

> so lets do some comparisons with other slicers: ChituBox, Lychee, Lychee Beta, and Photon Workshop.
>
> — [mslicer.com/docs/benchmark](https://mslicer.com/docs/benchmark)

> All of the tests were performed on an my Framework 13 with the Intel® Core™ Ultra 7 165H for the Saturn 3 Ultra
>
> — [mslicer.com/docs/benchmark](https://mslicer.com/docs/benchmark)

> Note that mslicer is the only slicer in this comparison that supports
>
> — [mslicer.com/docs/benchmark](https://mslicer.com/docs/benchmark)

> Each test was performed with and without anti-aliasing at 50μm layer heights.
>
> — [mslicer.com/docs/benchmark](https://mslicer.com/docs/benchmark)

> Also note that the free version of Lychee has a 20 second waiting period for each slice operation that is not counted here.
>
> — [mslicer.com/docs/benchmark](https://mslicer.com/docs/benchmark)

> Updated April 15th, 2026
>
> — [mslicer.com/docs/benchmark](https://mslicer.com/docs/benchmark)

> .map(|x| Segments1D::from_mesh(&x.mesh, &x.bounds, SEGMENT_LAYERS))
>
> — [github.com/connorslade/mslicer/blob/675e23a1aee877781d2266061beba4b…](https://github.com/connorslade/mslicer/blob/675e23a1aee877781d2266061beba4b8c27270d9/slicer/src/slicer/vector.rs)

</details>
