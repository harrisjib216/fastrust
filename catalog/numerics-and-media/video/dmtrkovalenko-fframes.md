# fframes (programmatic video rendering)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust framework for rendering video from code; its GPU backend exported a 99,000-circle stress scene about 27-32x faster than Remotion, its CPU backend about 1.6x.

| | |
|---|---|
| **Beats** | Remotion (React video rendering in headless Chrome), exporting through FFmpeg (renderMedia) or MediaBunny (renderMediaOnWeb) |
| **Claimed result** | "over 30x faster than remotion". One 300-frame H.264 export of a scene with 99,000 overlapping circles: fframes + Skia GPU 4.074 s (M4 Max); fframes CPU 69.740 s, Remotion + FFmpeg (18 tabs) 109.227 s, Remotion + MediaBunny 121.132 s (M5 Max), listed as 17.12×, 26.81× and 29.73× the GPU time. All on the M4 Max: fframes CPU 81.141 s, Remotion + FFmpeg 118.680 s, MediaBunny 131.637 s, about 29x and 32x behind the GPU run and 1.5x-1.6x behind the CPU run (ratios derived from page data). |
| **Workload** | A 1000x1000 SVG scene stretched to 3840x2160 with 99,000 moving, recolouring circles and 1,000 changing digits in 20 panels, exported as a complete 300-frame, 30 fps, 8 Mbps H.264 MP4 after a three-frame warm-up; build, bundling and browser launch excluded. |
| **Metric** | complete MP4 export time |
| **Hardware** | Apple M5 Max (CPU and Remotion runs); Apple M4 Max (Skia GPU run and a full repeat) |
| **OS** | macOS |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-07 |
| **Platforms** | CPU (tiny-skia) backend anywhere; Skia GPU backend on Metal (macOS) or Vulkan (Linux, Windows) |
| **Install** | cargo add fframes |
| **Links** | [repository](https://github.com/dmtrKovalenko/fframes) · [documentation](https://fframes.studio) · [benchmark](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md) |

## Verdict

The 'over 30x' comes from fframes' Skia GPU backend on one SVG overdraw stress scene (99,000 animated circles at 3840x2160), one run per pipeline; the main table tops out at 29.73x and mixes an M4 Max GPU run with M5 Max comparison runs, while the all-M4 Max numbers give about 29x and 32x. fframes' CPU backend was only 1.6-1.7x faster than Remotion, and the page itself says it is not a claim about all Remotion videos.

**Why tier C:** First-party; the runner script and raw JSON are in the repository with machines and settings stated, but there is one run per pipeline, no rustc version, and the scene is a stress test chosen by the author.

## Use it when

- Batch-rendering code-generated videos where export time is the cost
- Scenes with heavy vector overdraw and a GPU available

## Skip it when

- Your video components are React and your team works in web tooling: Remotion reuses it
- No GPU: the CPU backend's lead over Remotion was under 2x

## How it is fast

Each frame is an SVG tree returned by a Rust function and rasterized natively (tiny-skia on CPU, or Skia on the GPU with static subtrees cached as pictures) and handed straight to native encoders, instead of rendering React components in headless Chrome tabs and capturing every frame.

## What it costs

- Videos are written in Rust with the svgr! macro rather than React, HTML and CSS

## Problems with the evidence

- One stress scene and one run per pipeline
- The main table compares an M4 Max GPU run with M5 Max runs of the other pipelines
- Remotion + FFmpeg used Chrome's default software rasterization
- Equal bitrate targets do not guarantee equal output quality, as the page notes

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> fastest in industry rendering speed** (we are over 30x faster than remotion)
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/README.md)

> The scene has 99,000 overlapping circles and 1,000 changing DM Sans digits in
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

> Each pipeline exports one complete **300-frame, 10-second H.264 MP4**, without
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

> This is an SVG overdraw stress test, not a claim about all Remotion videos.
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

> Measured on an M5 Max, one run each, except fframes + Skia GPU, which is one run on an
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

> | fframes + Skia GPU         |             4.074 s |                   — |
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

> | fframes CPU (tiny-skia)    |            69.740 s |              17.12× |
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

> | Remotion + FFmpeg, 18 tabs |           109.227 s |              26.81× |
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

> | Remotion + MediaBunny      |           121.132 s |              29.73× |
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

> The M4 Max run measured every pipeline on the slower chip: fframes CPU 81.141 s,
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

> Remotion + FFmpeg 118.680 s and Remotion + MediaBunny 131.637 s, so the same-machine
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

> CPU uses software x264 encoding. The FFmpeg browser used default software
>
> — [github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a246…](https://github.com/dmtrkovalenko/fframes/blob/7be934292534c0e4c0e9deb44a2467dc935643d2/render-bench/vs-remotion/README.md)

</details>
