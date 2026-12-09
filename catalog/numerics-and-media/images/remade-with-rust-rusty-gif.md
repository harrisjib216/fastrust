# rusty_gif (GIF codec fork of image-gif with content-routed quantization, against FFmpeg palettegen)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Fork of the gif crate that picks a quantizer per frame by colour count; its 1.5-2.5x-faster-than-FFmpeg claim is a bare range with no data, hardware or harness.

| | |
|---|---|
| **Beats** | FFmpeg 8.1.2's palettegen/paletteuse (dither=none) path for GIF palette generation; the upstream gif crate with color_quant's NeuQuant for Rust users |
| **Claimed result** | README: 1.5–2.5× faster encode than FFmpeg 8.1.2 palettegen/paletteuse at higher PSNR on 8/8 frames (0.40–0.67× its CPU, +0.2 to +4.1 dB), decode up to 2.5× faster (baseline not named) |
| **Workload** | Single-frame true-colour to indexed GIF encoding of eight real-content frames from CIF to 1080p |
| **Metric** | CPU time (interleaved A/B, 15 rounds) and PSNR |
| **Toolchain** | FFmpeg 8.1.2 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any Rust target (forbid(unsafe_code), MSRV 1.85) |
| **Install** | cargo add rusty_gif |
| **Links** | [repository](https://github.com/Remade-With-Rust/rusty_gif) · [documentation](https://docs.rs/rusty_gif) · [benchmark](https://github.com/Remade-With-Rust/rusty_gif/blob/d22da88745022103ddc7801e34be430ff414c051/README.md) |

## Verdict

The README's '1.5-2.5x faster encode at higher PSNR' against FFmpeg's palettegen comes as one range over eight frames, with no per-frame times, hardware, FFmpeg invocation or timing script in the repository (the changelog points to 'repo bench notes' that are not there), and 'decode up to 2.5x faster' names no baseline at all. There is no published comparison with the upstream gif crate it forks, the default for Rust users, nor with gifski.

**Why tier D:** First-party summary ranges only: no per-frame data, hardware, or harness in the repository; the encode bench example times only rusty_gif.

## Use it when

- You build GIFs from raw frames in Rust and the upstream crate's full-pixel NeuQuant is your bottleneck
- You want a forbid(unsafe_code) GIF decoder for untrusted input

## Skip it when

- You need a measured speedup before switching: none is published in reproducible form
- You want the highest-quality animated GIFs: gifski is the usual choice

## How it is fast

Palette building is priced by the frame's unique-colour count rather than its pixel count: frames with at most 256 colours get an exact palette, up to 65,536 colours get frequency-weighted k-means over the unique colours, and larger ones train NeuQuant on a fixed 125k-sample budget instead of every pixel; palette lookups are memoized per unique colour.

## What it costs

- Quantizer choice changes output relative to the upstream gif crate

## Problems with the evidence

- No per-frame figures, hardware or FFmpeg command line are published
- The 'decode up to 2.5x faster' claim names no baseline
- Output changes from upstream except under RUSTY_GIF_Q_POLICY=upstream

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> > Measured against FFmpeg 8.1.2's `palettegen`/`paletteuse` best path: > **1.5–2.5× faster encode at higher PSNR on 8/8 benchmark frames**, decode > up to 2.5× faster.
>
> — [github.com/Remade-With-Rust/rusty_gif/blob/d22da88745022103ddc7801e…](https://github.com/Remade-With-Rust/rusty_gif/blob/d22da88745022103ddc7801e34be430ff414c051/README.md)

> Benchmarked on 8 real-content frames (CIF→1080p, pinned CPU time, interleaved A/B, 15 rounds) against FFmpeg 8.1.2's high-quality `palettegen`/`paletteuse dither=none` path: **0.40–0.67× its CPU with PSNR above it on every frame** (+0.2 to +4.1 dB), 15/15 paired wins per frame.
>
> — [github.com/Remade-With-Rust/rusty_gif/blob/d22da88745022103ddc7801e…](https://github.com/Remade-With-Rust/rusty_gif/blob/d22da88745022103ddc7801e34be430ff414c051/README.md)

> encode CPU vs the `palettegen` arm measured with the pinned ABBA harness (see repo bench notes).
>
> — [github.com/Remade-With-Rust/rusty_gif/blob/d22da88745022103ddc7801e…](https://github.com/Remade-With-Rust/rusty_gif/blob/d22da88745022103ddc7801e34be430ff414c051/UPSTREAM-CHANGES.md)

> `rusty_gif` is a performance fork of [image-rs/image-gif](https://github.com/image-rs/image-gif)
>
> — [github.com/Remade-With-Rust/rusty_gif/blob/d22da88745022103ddc7801e…](https://github.com/Remade-With-Rust/rusty_gif/blob/d22da88745022103ddc7801e34be430ff414c051/README.md)

</details>
