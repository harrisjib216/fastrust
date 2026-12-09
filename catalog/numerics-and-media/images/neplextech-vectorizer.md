# @neplex/vectorizer (VTracer raster-to-SVG for Node.js, against imagetracerjs and potrace)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> VTracer's Rust raster-to-SVG tracer for Node.js, 4.5x faster than imagetracerjs and 6.8x faster than potrace on the project's sample image.

| | |
|---|---|
| **Beats** | imagetracerjs (pure-JavaScript color tracer) and the potrace npm package (JavaScript port of Potrace) |
| **Claimed result** | Intel Core i7-14700K, Node 24.14.1 on Windows: raw sync vectorize 529.82 µs/iter against imagetracerjs 2.41 ms/iter and potrace trace 3.59 ms/iter, reported as 4.54x faster than imagetracerjs and 6.78x faster than potrace trace |
| **Workload** | Vectorizing the repository's benchmark/data/sample.png (decoded to raw pixels for the raw and imagetracerjs runs) |
| **Metric** | time per iteration (mitata) |
| **Hardware** | Intel Core i7-14700K (~5.32 GHz) |
| **OS** | Windows (x64-win32) |
| **Toolchain** | Node.js 24.14.1; visioncortex 0.8.10 through napi-rs 3 |
| **Measured** | 2026-05-31 |
| **Last commit** | 2026-07-17 |
| **Platforms** | Node.js addon (napi-rs) with a WASI build for browsers (synchronous APIs in a Web Worker) |
| **Install** | npm install @neplex/vectorizer |
| **Links** | [repository](https://github.com/neplextech/vectorizer) · [documentation](https://www.npmjs.com/package/@neplex/vectorizer) · [benchmark](https://github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d61109584a85c/README.md) |

## Verdict

On the repository's sample image the Rust VTracer binding traced in 530 µs against 2.41 ms for imagetracerjs and 3.59 ms for potrace, the 4.54x and 6.78x the summary reports.

**Why tier A:** mitata output with CPU, Node.js version and OS stated and the benchmark script in the repository; first-party, one small sample image.

## Use it when

- You convert raster images or icons to SVG in Node.js and are on imagetracerjs or potrace
- You need color tracing, which potrace doesn't do

## Skip it when

- You need Potrace's exact monochrome output
- You can't ship a native addon

## How it is fast

VTracer (the visioncortex crate) clusters colors hierarchically and fits curves to cluster outlines in one O(n) pass in Rust, and the raw-pixel API skips PNG decoding. imagetracerjs scans each palette layer for paths in JavaScript, and potrace builds and optimizes Bezier paths for a thresholded bitmap in JavaScript.

## What it costs

- Output SVGs are large; the README recommends optimizing them
- A native addon per platform

## Problems with the evidence

- One small sample image; timings on large photos are not given
- potrace produces a monochrome trace, so its row is not the same work
- First-party run on one Windows machine

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Node.js library to convert raster images to svg using [VTracer](https://github.com/visioncortex/vtracer), with time complexity of `O(n)`.
>
> — [github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d6…](https://github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d61109584a85c/README.md)

> clk: ~5.32 GHz cpu: Intel(R) Core(TM) i7-14700K runtime: node 24.14.1 (x64-win32)
>
> — [github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d6…](https://github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d61109584a85c/README.md)

> @neplex/vectorizer raw sync         529.82 µs/iter 533.70 µs
>
> — [github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d6…](https://github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d61109584a85c/README.md)

> imagetracerjs                         2.41 ms/iter   2.42 ms
>
> — [github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d6…](https://github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d61109584a85c/README.md)

> potrace trace                         3.59 ms/iter   4.45 ms
>
> — [github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d6…](https://github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d61109584a85c/README.md)

> 4.54x faster than imagetracerjs    6.78x faster than potrace trace
>
> — [github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d6…](https://github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d61109584a85c/README.md)

> visioncortex = "0.8.10"
>
> — [github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d6…](https://github.com/neplextech/vectorizer/blob/880a9e443051e518c256146e9c7d61109584a85c/Cargo.toml)

</details>
