# mermaid-cli (Rust, @hao430/mermaid-cli)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Static site generators and docs builders](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Alpha Rust Mermaid renderer whose 3.7x-100x-faster-than-mmdc claims compare a real timing to estimated mmdc numbers it never ran.

| | |
|---|---|
| **Beats** | mmdc (@mermaid-js/mermaid-cli), which renders through Puppeteer and headless Chromium |
| **Claimed result** | Single diagram 2.9 s (mmdc, estimated) vs 791 ms (3.7x); cold start 400 ms vs 5 ms (80x); npm description '100x faster than mmdc' |
| **Workload** | One sequence diagram with 5 participants and 16 messages rendered to PNG |
| **Metric** | wall time (ms) |
| **Toolchain** | Rust 1.70+, resvg/tiny-skia 0.42/0.11 for PNG |
| **Last commit** | 2026-10-31 |
| **Platforms** | Native CLI; WebAssembly package on npm |
| **Install** | npm install @hao430/mermaid-cli |
| **Links** | [repository](https://github.com/hao430/mermaid-cli) · [documentation](https://www.npmjs.com/package/@hao430/mermaid-cli) · [benchmark](https://github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7d8a39ab3/README.md) |

## Verdict

The mmdc side was never measured: the project's own comparison document says the mmdc install ended without finding a working executable, and the README's mmdc figures are a breakdown of round estimates (~100 ms Node.js startup, ~2000 ms Chromium launch). Only the Rust timing (791 ms, 766 ms of it PNG rasterisation) was run. The npm package then advertises '100x faster than mmdc', a figure that appears nowhere in the data.

**Why tier D:** Estimated baseline, a single `time` of the Rust binary, no machine stated.

## Skip it when

- You need Mermaid's full syntax and rendering fidelity: this is an independent alpha reimplementation
- You want a measured comparison with mmdc: none was made

## How it is fast

It lays out supported diagram types natively and rasterises SVG with resvg, so there is no Chromium to start. That removes seconds of browser start-up per process, but the project's own PNG rasterisation took 766 ms for one diagram.

## What it costs

- Partial Mermaid coverage compared with the reference renderer

## Problems with the evidence

- mmdc could not be run by the authors; its timings are estimates
- Batch figures (1,000 diagrams, 50 workers) are arithmetic extrapolations
- The npm '100x' figure contradicts the README's 3.7x

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | **Single Diagram Render** | 2.9 s | 791 ms | **3.7x Faster** | | **Cold Start** | 400 ms | 5 ms | **80x Faster** |
>
> — [github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7…](https://github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7d8a39ab3/README.md)

>   SVG Generation : 25 ms   PNG Rasterize  : 766 ms   Total Runtime  : 791 ms
>
> — [github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7…](https://github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7d8a39ab3/README.md)

>   Node.js Startup   : ~100 ms   Chromium Launch   : ~2000 ms   Page Layout       : ~500 ms   Screenshot Capture: ~200 ms   Total Runtime     : ~2900 ms
>
> — [github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7…](https://github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7d8a39ab3/README.md)

> 最终无法找到正确的可执行入口点
>
> — [github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7…](https://github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7d8a39ab3/docs/COMPARISON_ACTUAL_TEST.md)

> "description": "High-performance Mermaid diagram renderer (WASM) - 100x faster than mmdc, zero browser dependency",
>
> — [github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7…](https://github.com/hao430/mermaid-cli/blob/90245bdf114536f8766ce132d21237f7d8a39ab3/wasm/package.json)

</details>
