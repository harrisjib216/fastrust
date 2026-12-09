# mocanvas

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (WebAssembly), TypeScript` · `Source-available (LicenseRef-mocanvas): free for non-commercial use, evaluation and non-profits; commercial use needs an agreement` · 🟢 active

> tldraw-compatible infinite canvas with a Rust/WebAssembly engine and WebGL2 renderer: 2.4x-3.1x faster shape creation and up to 2.3x faster drags than tldraw 5.4.

| | |
|---|---|
| **Beats** | tldraw 5.4.0 (the React infinite-canvas SDK whose API mocanvas mirrors) |
| **Claimed result** | Apple M3 Pro, headless Chromium 151, median of 3: create 1,000 geo shapes 17 ms vs 44 ms (2.6x), 20,000 geo 145 vs 387 ms (2.7x), 20,000 mixed 234 vs 609 ms (2.6x); drag selection 20,000 geo 233.3 vs 541.6 ms per frame (2.3x); 1,000 mixed 16.6 vs 16.8 ms (a tie) |
| **Workload** | createShapes of 1,000-20,000 hand-drawn geo or mixed shapes in one transaction; select-all drag frame times; driven through the same window.bench API for both libraries |
| **Metric** | median milliseconds (wall time of createShapes; per-frame time while dragging) |
| **Hardware** | Apple M3 Pro, 11 cores, 36 GB; GPU rasterisation through ANGLE Metal |
| **OS** | macOS (Darwin 25.5.0, arm64) |
| **Toolchain** | headless Chromium 151.0.7922.34 (Playwright 1.62.1), Node v25.9.0; production vite builds of tldraw 5.4.0 and mocanvas 4.0.1 |
| **Measured** | 2026-09-11 |
| **Last commit** | 2026-11-16 |
| **Platforms** | Browsers with WebGL2 (WebGPU planned); React |
| **Install** | npm install @mocanvas/mocanvas react react-dom |
| **Links** | [repository](https://github.com/SYMBIO/mocanvas) · [documentation](https://www.npmjs.com/package/@mocanvas/mocanvas) · [benchmark](https://github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068cca31/docs/BENCHMARK.md) |

## Verdict

On an M3 Pro with hardware WebGL, production builds of both and identical scripted workloads, mocanvas creates shapes 2.4x-3.1x faster and drags a selection 1.8x-2.3x faster per frame, with a tie at 1,000 mixed shapes; the gap to first paint and on large pan/zoom is wider. The authors flag their own earlier software-rasterised table as wrong and mark this run as from a dirty tree.

**Why tier C:** First-party Playwright harness in the repository with machine, OS, Chromium version, flags and medians of three repeats, but measured from an uncommitted working tree and not run by anyone else.

## Use it when

- Your tldraw canvases hold thousands of shapes and creation or dragging has become slow
- You can accept a source-available licence that requires an agreement for commercial use

## Skip it when

- You ship a commercial product and cannot sign a licence agreement
- Your scenes have a few hundred shapes: at 1,000 mixed shapes both hit the frame floor

## How it is fast

Geometry, hit-testing, the spatial index, culling and tessellation run in WebAssembly and write vertex data straight into GPU buffers in linear memory, drawn by WebGL2. tldraw renders shapes as DOM and SVG, so its per-shape cost grows with the scene.

## What it costs

- Not open source
- A clean-room reimplementation: rendering agrees with tldraw on 99.2-99.3% of shape interiors, not exactly

## Problems with the evidence

- Measured from a dirty working tree at c78401a; the authors call the numbers provisional
- Pan and zoom at small sizes sit at the browser's frame cadence for both libraries and cannot separate them
- First-party benchmark of the authors' own library against a competitor

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | 1,000 geo shapes | 17 ms | 44 ms | **2.6× faster** | | 5,000 geo shapes | 43 ms | 131 ms | **3.1× faster** | | 20,000 geo shapes | 145 ms | 387 ms | **2.7× faster** | | 1,000 mixed | 29 ms | 70 ms | **2.4× faster** | | 5,000 mixed | 80 ms | 191 ms | **2.4× faster** | | 20,000 mixed | 234 ms | 609 ms | **2.6× faster** |
>
> — [github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068…](https://github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068cca31/README.md)

> | 20,000 geo shapes | 233.3 ms | 541.6 ms | **2.3× faster** | | 1,000 mixed | 16.6 ms | 16.8 ms | a tie, at the frame floor |
>
> — [github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068…](https://github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068cca31/README.md)

> | Machine | Apple M3 Pro, 11 cores, 36 GB | | OS | Darwin 25.5.0 (arm64) | | Node | v25.9.0 | | Browser | headless Chromium 151.0.7922.34 (Playwright 1.62.1) |
>
> — [github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068…](https://github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068cca31/docs/BENCHMARK.md)

> | Matrix | N ∈ {1000, 5000, 20000} × kind ∈ {geo, mixed}, 3 repeats, medians reported |
>
> — [github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068…](https://github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068cca31/docs/BENCHMARK.md)

> _Measured from a **dirty working tree** at `c78401a`: the bundle under measurement was built from the files as they were when this run started, which are not any committed state. Treat these numbers as provisional until they are re-run on a clean tree._
>
> — [github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068…](https://github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068cca31/docs/BENCHMARK.md)

> An earlier version of this table was measured under software rasterisation and was wrong in both directions
>
> — [github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068…](https://github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068cca31/README.md)

> This software is source-available, not open source.
>
> — [github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068…](https://github.com/SYMBIO/mocanvas/blob/3132aa391dd16e31fb1ea9ec196b36f0068cca31/LICENSE)

</details>
