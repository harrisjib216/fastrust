# webcola-wasm (WebCola graph layout with a Rust/WebAssembly core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Graph data structures and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (WebAssembly) and TypeScript` · `MIT` · 🟢 active

> Fork of the WebCola graph-layout library with its force computation in Rust/Wasm; 2x faster on the layout step in the author's profile, 'up to 4x' unbenchmarked.

| | |
|---|---|
| **Beats** | WebCola, the JavaScript constraint-based graph layout library, running its force step in JavaScript |
| **Claimed result** | Blog: rungeKutta step ~18ms to 9ms after the initial Wasm port, 'a 2x speedup'; whole frame ~125ms at the start to about 7.25ms at the end, mostly from renderer changes. README: 'up to 4x performance gains compared to just JavaScript code' |
| **Workload** | Force-directed layout of the author's Spotify related-artists graph in the browser, measured per animation frame in Chrome's profiler |
| **Metric** | Milliseconds per frame and per layout step (browser profiler) |
| **Measured** | 2021-05-24 |
| **Last commit** | 2026-07-25 |
| **Platforms** | Browsers with WebAssembly (and Wasm SIMD for the tuned build) |
| **Install** | Script tag from webcola-wasm.ameo.design, or build from source with Rust and wasm-bindgen (npm install webcola installs the original JavaScript library) |
| **Links** | [repository](https://github.com/Ameobea/webcola) · [documentation](https://cprimozic.net/blog/speeding-up-webcola-with-webassembly/) · [benchmark](https://cprimozic.net/blog/speeding-up-webcola-with-webassembly/) |

## Verdict

The only measurement of the Wasm port itself is in the author's May 2021 post: the rungeKutta layout step went from ~18ms to 9ms per frame, 'a 2x speedup', before further SIMD and assembly-level tuning whose gains are shown only in profiler screenshots. The README's 'up to 4x' has no benchmark behind it. The post's larger frame-time drop (about 125ms to 7.25ms) mostly came from removing getBBox calls and moving rendering to a PixiJS canvas, not from Rust, and the port still lacks constraints and flowLayout.

**Why tier C:** First-party profiling of one visualization in Chrome, with timings read from flame charts; no hardware or browser version given.

## Use it when

- You already use WebCola for force-directed layout and the layout step dominates your frame time
- You can ship WebAssembly with SIMD

## Skip it when

- You use constraints or flowLayout, which the port does not support
- You install from npm: the published webcola package is the original JavaScript

## How it is fast

computeDerivatives and the step-size computation run in Rust compiled to WebAssembly, with the layout dimension as a const generic so buffer sizes and loops are fixed at compile time, distances precomputed into flat arrays, and Wasm SIMD for distance and dot-product loops.

## What it costs

- start() becomes asynchronous because the Wasm module must be compiled first
- API differs slightly from upstream WebCola

## Problems with the evidence

- Only one before/after number (the rungeKutta step) isolates the Wasm port; later gains are shown as profiler screenshots
- The README's 'up to 4x' figure is not tied to any measurement
- One graph, one machine and one browser, none specified

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> It uses Rust compiled to WebAssembly to speed up the performance of the library leading to up to 4x performance gains compared to just JavaScript code.
>
> — [github.com/Ameobea/webcola/blob/8d553a8a83972435a9f1ccfc62b5a437d42…](https://github.com/Ameobea/webcola/blob/8d553a8a83972435a9f1ccfc62b5a437d422d66d/README.md)

> * Some features involving constraints are not yet ported to Wasm.
>
> — [github.com/Ameobea/webcola/blob/8d553a8a83972435a9f1ccfc62b5a437d42…](https://github.com/Ameobea/webcola/blob/8d553a8a83972435a9f1ccfc62b5a437d422d66d/README.md)

> * The `.flowLayout()` function doesn't work, and there may be others as well.
>
> — [github.com/Ameobea/webcola/blob/8d553a8a83972435a9f1ccfc62b5a437d42…](https://github.com/Ameobea/webcola/blob/8d553a8a83972435a9f1ccfc62b5a437d422d66d/README.md)

> function which spends the vast majority of its time calling
>
> — [cprimozic.net/blog/speeding-up-webcola-with-webassembly/](https://cprimozic.net/blog/speeding-up-webcola-with-webassembly/)

> went from taking ~18ms to just 9ms - a 2x speedup!
>
> — [cprimozic.net/blog/speeding-up-webcola-with-webassembly/](https://cprimozic.net/blog/speeding-up-webcola-with-webassembly/)

> The whole frame took ~125ms, miles away from the 16.5ms required for 60 FPS.
>
> — [cprimozic.net/blog/speeding-up-webcola-with-webassembly/](https://cprimozic.net/blog/speeding-up-webcola-with-webassembly/)

> Although frame times vary, they are almost always below 8 milliseconds and average something like 7.25ms.
>
> — [cprimozic.net/blog/speeding-up-webcola-with-webassembly/](https://cprimozic.net/blog/speeding-up-webcola-with-webassembly/)

</details>
