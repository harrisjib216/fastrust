# Skia Canvas (Canvas API for Node.js, against node-canvas)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust/Skia implementation of the browser Canvas API for Node.js that ran 1.3x-9.3x faster than Cairo-based node-canvas one operation at a time, and up to 39.5x with its multi-threaded async rendering.

| | |
|---|---|
| **Beats** | canvas 3.2.3 (node-canvas, the Cairo-based Canvas implementation for Node.js) |
| **Claimed result** | Apple M3 MacBook Air, Node 24.6.0, mean per run, node-canvas vs Skia Canvas serial vs async: Path2D 133 ms vs 45 ms (3.0×) vs 20 ms (6.7×); Bezier curves 418 vs 45 (9.3×) vs 11 ms (39.5×); dense line chart 135 vs 25 (5.5×) vs 7 ms (20.4×); SVG to PNG 163 vs 33 (4.9×) vs 13 ms (12.8×); SVG to SVG 34 vs 4 (9.3×) vs 3 ms (10.7×); SVG to PDF 27 vs 5 (5.6×) vs 2 ms (17.0×); PDF.js to PNG 768 vs 458 (1.7×) vs 253 ms (3.0×); scale/rotate images 819 vs 124 (6.6×) vs 24 ms (33.5×); get/put ImageData 272 vs 212 (1.3×) vs 174 ms (1.6×); gradients 57 vs 7 (7.8×) vs 3 ms (16.3×); text 24 vs 14 (1.7×) vs 4 ms (5.7×). Startup 108 ms vs 7 ms |
| **Workload** | Eleven canvas-benchmarks tests (Path2D, Bezier curves, dense line chart, SVG import and export, PDF.js page rendering, image blits, ImageData round trips, gradients, text) repeated 20-250 times and encoded to PNG, SVG or PDF, plus cold-start latency |
| **Metric** | mean time per run (relative speed against node-canvas) |
| **Hardware** | MacBook Air (13-inch, M3, 2024), Apple M3 8 cores, 24 GB |
| **OS** | macOS 15.7.5 (Sequoia) |
| **Toolchain** | Node 24.6.0; skia-canvas 4.0.0-rc6; canvas 3.2.3; @napi-rs/canvas 1.0.10; canvaskit-wasm 0.42.0 |
| **Measured** | 2026-10-01 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Node.js addon (Neon) with prebuilt binaries for macOS, Linux (glibc and musl, x64 and arm64) and Windows; optional Metal and Vulkan GPU rendering |
| **Install** | npm install skia-canvas |
| **Links** | [repository](https://github.com/samizdatco/skia-canvas) · [documentation](https://skia-canvas.org/) · [benchmark](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md) |

## Verdict

In the October 2026 canvas-benchmarks run on an M3 MacBook Air, Skia Canvas awaited one operation at a time and was still 1.3x-9.3x faster than node-canvas across eleven drawing and export tests, and 1.6x-39.5x when iterations ran in parallel on its worker threads. The same run had @napi-rs/canvas, another Rust/Skia binding, at 1.0x-4.2x.

**Why tier A:** Public benchmark repository with per-test scripts, a stated machine (Apple M3, macOS 15.7.5), Node.js 24.6.0 and every library version; it is run and published by Skia Canvas's author.

## Use it when

- You render charts, images, social cards or PDFs server-side with the Canvas API and node-canvas is the bottleneck
- You export many images in parallel and can use the async API

## Skip it when

- Your workload is ImageData pixel round trips: the gain there was 1.3x
- You need node-canvas's exact Cairo output or its specific extensions

## How it is fast

Drawing goes through Skia (via rust-skia) instead of Cairo, so paths, gradients and image transforms use Skia's faster rasteriser and optional GPU backends, and PDF and SVG export are native Skia document backends rather than Cairo surfaces or bitmaps. Rendering and encoding run on Rust worker threads, so the async mode overlaps many renders, and its PNG encoder picks adaptive filters per image, which also shrinks output.

## What it costs

- A larger native binary (Skia) than node-canvas's Cairo build
- Font handling and text metrics follow Skia's shaping, so pixel output differs from node-canvas

## Problems with the evidence

- The benchmark is run and published by Skia Canvas's author; the scripts are public but no independent rerun is cited
- Skia Canvas was a 4.0.0 release candidate in that run
- Output files differ between libraries (Skia Canvas's Path2D PNG was 331 KB against 506 KB), so encoding work is not identical
- The async figures run all iterations at once across threads, while node-canvas runs them one after another

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> - **System**: MacBook Air (13-inch, M3, 2024) / Apple Inc. Mac15,12 - **CPU**: Apple M3 (2.4 GHz, 8 cores)
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> - **OS**: macOS 15.7.5 (Sequoia) - **Node**: 24.6.0
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> - [`canvas`](https://www.npmjs.com/package/canvas): v3.2.3 - [`@napi-rs/canvas`](https://www.npmjs.com/package/@napi-rs/canvas): v1.0.10
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> - [`skia-canvas`](https://www.npmjs.com/package/skia-canvas): v4.0.0-rc6
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> For each drawing test, the Cairo-based `canvas` library’s time is used as a baseline measurement and the other libraries’ **Relative Speed** values are presented as ‘*n* times faster’ multiples (e.g., `2×` means it ran in half the time).
>
> — [github.com/samizdatco/skia-canvas/blob/b967be5da47ad2a3653bd715b5b9…](https://github.com/samizdatco/skia-canvas/blob/b967be5da47ad2a3653bd715b5b9c36bfa11de47/README.md)

> When running asynchronously, all the test iterations are begun simultaneously and are executed in parallel using the library’s multi-threading support.
>
> — [github.com/samizdatco/skia-canvas/blob/b967be5da47ad2a3653bd715b5b9…](https://github.com/samizdatco/skia-canvas/blob/b967be5da47ad2a3653bd715b5b9c36bfa11de47/README.md)

> | *canvas*          | ` 108 ms` !     | | *@napi-rs/canvas* | `  71 ms` !       | | *skia-canvas*     | `   7 ms` !  |
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | ` 133 ms` | ` 1.0×` !      | ` 506 KB`     | | *@napi-rs/canvas*      | `  99 ms` | ` 1.3×` !        | ` 501 KB`       | | *skia-canvas (serial)* | `  45 ms` | ` 3.0×` !   | ` 331 KB`  | | *skia-canva…
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | ` 418 ms` | ` 1.0×` !      | ` 561 KB`     | | *@napi-rs/canvas*      | ` 181 ms` | ` 2.3×` !        | ` 559 KB`       | | *skia-canvas (serial)* | `  45 ms` | ` 9.3×` !   | ` 559 KB`  | | *skia…
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | ` 135 ms` | ` 1.0×` !      | ` 339 KB`     | | *@napi-rs/canvas*      | `  79 ms` | ` 1.7×` !        | ` 314 KB`       | | *skia-canvas (serial)* | `  25 ms` | ` 5.5×` !   | [` 141 KB`](snapshots/line-chart_skia-sy…
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | ` 163 ms` | ` 1.0×` !      | ` 494 KB`     | | *@napi-rs/canvas*      | ` 113 ms` | ` 1.4×` !        | ` 498 KB`       | | *skia-canvas (serial)* | `  33 ms` | ` 4.9×` !   | ` 394 KB`  | |…
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | `  34 ms` | ` 1.0×` !      | ` 255 KB`     | | *@napi-rs/canvas*      | `  35 ms` | ` 1.0×` !        | ` 453 KB`       | | *skia-canvas (serial)* | `   4 ms` | ` 9.3×` !   | ` 174 KB`  | | *skia-canva…
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | `  27 ms` | ` 1.0×` !      | ` 142 KB`     | | *@napi-rs/canvas*      | `  28 ms` | ` 1.0×` !        | ` 272 KB`       | | *skia-canvas (serial)* | `   5 ms` | ` 5.6×` !   | `  52 KB`  | | *skia-canva…
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | ` 768 ms` | ` 1.0×` !      | ` 3.1 MB`     | | *@napi-rs/canvas*      | ` 674 ms` | ` 1.1×` !        | ` 3.4 MB`       | | *skia-canvas (serial)* | ` 458 ms` | ` 1.7×` !   | ` 1.9 MB`  | |…
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | ` 819 ms` | ` 1.0×` !      | ` 1.9 MB`     | | *@napi-rs/canvas*      | ` 193 ms` | ` 4.2×` !        | ` 2.1 MB`       | | *skia-canvas (serial)* | ` 124 ms` | ` 6.6×` !   | [` 2.0 MB`](snapshots/image-blit_skia-sy…
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | ` 272 ms` | ` 1.0×` !      | ` 220 KB`     | | *@napi-rs/canvas*      | ` 283 ms` | ` 1.0×` !        | ` 228 KB`       | | *skia-canvas (serial)* | ` 212 ms` | ` 1.3×` !   | ` 175 KB`  | |…
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | `  57 ms` | ` 1.0×` !      | ` 133 KB`     | | *@napi-rs/canvas*      | `  25 ms` | ` 2.3×` !        | ` 130 KB`       | | *skia-canvas (serial)* | `   7 ms` | ` 7.8×` !   | [` 130 KB`](snapshots/gradients_skia-sync.jpg…
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

> | *canvas*               | `  24 ms` | ` 1.0×` !      | ` 161 KB`     | | *@napi-rs/canvas*      | `  19 ms` | ` 1.2×` !        | ` 155 KB`       | | *skia-canvas (serial)* | `  14 ms` | ` 1.7×` !   | ` 127 KB`  | | *skia-canvas (async)*  …
>
> — [github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab0…](https://github.com/samizdatco/canvas-benchmarks/blob/97227430c638abe4002ab028fcf7d84dec60475f/results/darwin-arm64/2026-10-01/index.md)

</details>
