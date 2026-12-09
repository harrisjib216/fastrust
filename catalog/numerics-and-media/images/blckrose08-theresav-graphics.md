# @theresav/graphics (TheresaV Graphics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> One-week-old Rust image and canvas addon whose 2.5x-over-sharp and 14.6x-over-Skia claims compare bilinear to Lanczos3 and a near-empty canvas.

| | |
|---|---|
| **Beats** | sharp 0.35 (libvips) for resize, crop, blur, sharpen and PNG round trips; Jimp 2.x; @napi-rs/canvas (Skia) for Canvas 2D |
| **Claimed result** | Linux x86_64, Node.js v26.13.0, 500x500 image: resize 468.9 op/s vs sharp 186.9 and Jimp 151.0 (claimed 2.5x and 3.1x); crop 2,524.5 vs 710.8 op/s (claimed 3.5x); PNG decode+encode 1,110.8 vs 460.4 op/s (claimed 2.4x); Canvas 2D 1,076.4 op/s vs 73.5 for @napi-rs/canvas (claimed 14.6x). The resize filters differ and the canvas scene is not the one described |
| **Workload** | Per-call latency of decode, one operation and PNG re-encode on a single 500x500 RGBA PNG (resize to 250x250, 200x200 crop, Gaussian blur radius 2, sharpen, plain round trip); an 800x600 canvas with two fillRects, one arc, one fillText and PNG encode |
| **Metric** | operations per second over 30-50 sequential awaited calls after one warm-up call |
| **OS** | Linux (x86_64) |
| **Toolchain** | Node.js v26.13.0 (Bun 1.4.4 also listed); sharp ^0.35.5, jimp ^2.2.1, @napi-rs/canvas ^1.2.1; Rust image 0.25, fontdue 0.9, napi 3 |
| **Measured** | 2026-12-02 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Node.js and Bun native addon (napi-rs); the published 0.2.6 tarball contains one theresav_graphics.node built for Linux x86-64 and no per-platform packages |
| **Install** | npm install @theresav/graphics |
| **Links** | [repository](https://github.com/Blckrose08/theresav-graphics) · [documentation](https://www.npmjs.com/package/@theresav/graphics) · [benchmark](https://github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd945855b5973dbf04d8/benchmarks/benchmark_results.md) |

## Verdict

The two headline ratios compare different work. The 2.5x resize win pits TheresaV's default bilinear filter against sharp's default Lanczos3 kernel, and the 14.6x 'faster than Skia' canvas run draws two rectangles, one circle and one line of text, not the Bezier, gradient and shadow scene the report describes; TheresaV's fillText silently draws nothing when none of three hard-coded Linux font paths exists. Everything runs on a 500x500 image with no CPU named, and the npm package ships a single Linux x86-64 binary.

**Why tier C:** First-party script in the repository and Node.js version stated, but no CPU, one small input image, 30-50 sequential iterations, unequal settings between libraries and no output sizes or pixel checks.

## Skip it when

- You need output equivalent to sharp: its default resize is Lanczos3, TheresaV's is bilinear
- You deploy to macOS, Windows, ARM or musl: the npm package carries only a Linux x86-64 binary
- You rely on text in canvas drawings without registering a font: fillText draws nothing if no system font is found

## How it is fast

Operations run in Rust on Rayon-parallel rows over an RGBA8 buffer and encode PNG through the image crate. On a 500x500 image most of each measured call is per-call overhead and codec work, so the comparison mainly reflects each library's fixed costs and defaults (resize kernel, PNG compression) rather than a faster algorithm.

## What it costs

- A single-platform native binary in the npm package
- Far smaller format and operation coverage than libvips

## Problems with the evidence

- Resize compares bilinear (TheresaV default) with Lanczos3 (sharp default); a fair run would pass the same kernel to both
- The report describes the canvas test as Bezier curves, gradients, typography and shadows; the script draws two rectangles, a circle and one text call
- TheresaV loads fonts only from three Linux paths (DejaVu, FreeSans, Ubuntu); without them its fillText returns early, so the canvas run may skip text that Skia renders
- PNG output sizes and compression levels are not reported, so faster encoding may mean larger files
- One 500x500 image and 30-50 iterations; no CPU or core count stated

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | **Canvas 2D Rendering** | **1,076.4 op/s** (0.93 ms) | N/A | N/A | **14.6x Faster than @napi-rs/canvas** (73.5 op/s) |
>
> — [github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd…](https://github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd945855b5973dbf04d8/README.md)

> | **Resize** | **468.9 op/s** (2.13 ms) | 186.9 op/s (5.35 ms) | 151.0 op/s (6.62 ms) | **2.5x Faster than Sharp** (3.1x faster than Jimp) | | **Crop** | **2,524.5 op/s** (0.40 ms) | 710.8 op/s (1.41 ms) | 466.6 op/s (2.14 ms) | **3.5x Faster than Sharp** (5.4x faster than Jimp) | | **PNG Codec Pipeline** | **1,110.8 op/s** (0.90 ms) | 460.4 op/s (2.17 ms) | 218.8 op/s (4.57 ms) | **2.4x Faster th…
>
> — [github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd…](https://github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd945855b5973dbf04d8/README.md)

> *Benchmarked on Linux x86_64, Node.js v26.13.0, 500x500 RGBA8 test image, 800x600 Canvas (50 iterations).*
>
> — [github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd…](https://github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd945855b5973dbf04d8/README.md)

> resize(width: number, height: number, filter: ResizeFilter = "bilinear"): this {
>
> — [github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd…](https://github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd945855b5973dbf04d8/src/image.ts)

> Use a Lanczos kernel with a=3 (the default).
>
> — [sharp.pixelplumbing.com/api-resize/](https://sharp.pixelplumbing.com/api-resize/)

> - **Test Canvas**: 800 x 600 pixels (Vector Paths, Bézier Curves, Linear Gradients, Font Typography, Shadows).
>
> — [github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd…](https://github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd945855b5973dbf04d8/benchmarks/benchmark_results.md)

> ctx.fillStyle = "#ff0000";         ctx.fillRect(50, 50, 200, 150);         ctx.beginPath();         ctx.arc(400, 300, 50, 0, Math.PI * 2);         ctx.fillStyle = "#0000ff";         ctx.fill();         ctx.fillStyle = "#111111";         ctx.fillText("Benchmark Text", 100, 500);         await canvas.toBuffer("png");
>
> — [github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd…](https://github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd945855b5973dbf04d8/benchmarks/comparative_benchmark.mjs)

> Err(_) => return Ok(()), // Abaikan gracefully jika font tidak ditemukan
>
> — [github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd…](https://github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd945855b5973dbf04d8/crates/graphics-canvas/src/context2d.rs)

> "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf",
>
> — [github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd…](https://github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd945855b5973dbf04d8/crates/graphics-font/src/manager.rs)

> "files": [     "dist",     "theresav_graphics.node",     "README.md"   ],
>
> — [github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd…](https://github.com/Blckrose08/theresav-graphics/blob/e7fdf88fd3b2ae5e1fc6cd945855b5973dbf04d8/package.json)

</details>
