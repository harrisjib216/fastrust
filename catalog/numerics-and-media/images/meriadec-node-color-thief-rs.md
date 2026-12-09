# color-thief-rs for Node (Neon binding of color-thief-rs, against the color-thief npm package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-2-Clause` · 🔴 abandoned

> A 2018 Neon binding of color-thief-rs, 3x faster than the color-thief npm package on one gradient JPEG.

| | |
|---|---|
| **Beats** | color-thief 2.2 for Node.js (Lokesh Dhakar's JavaScript MMCQ palette extractor, reading pixels through node-canvas) |
| **Claimed result** | getDominantColor on one gradient JPEG: rust color thief 186 ops/sec vs node color thief 62.46 ops/sec (3.0x) (ratio derived from page data) |
| **Workload** | Decoding __tests__/images/gradient.jpg and extracting its dominant colour (palette of 10 at quality 10) |
| **Metric** | operations per second (Benchmark.js) |
| **Toolchain** | Neon 0.1.22, color-thief crate 0.1, image 0.18; color-thief ^2.2.2; Node.js version not stated |
| **Measured** | 2018-03-27 |
| **Last commit** | 2018-03-27 |
| **Platforms** | Node.js addon (Neon 0.1), built from source |
| **Install** | npm install color-thief-rs (needs a Rust toolchain) |
| **Links** | [repository](https://github.com/meriadec/node-color-thief-rs) · [documentation](https://www.npmjs.com/package/color-thief-rs) · [benchmark](https://github.com/meriadec/node-color-thief-rs/blob/261c354d3a58a91ea5fbdc19b233bd04f6c5592d/README.md) |

## Verdict

186 against 62.46 operations per second (3x) for finding the dominant colour of one test gradient JPEG, including decoding the file. That is one small image, measured in March 2018 with Neon 0.1 and image 0.18 against a JavaScript package that has since been rewritten; the binding was never published beyond 0.1.0 and its output colours differ from the JavaScript version (the underlying crate says so).

**Why tier C:** First-party Benchmark.js run with the script in the repository; no hardware, OS or Node.js version, and the numbers are from 2018.

## Use it when

- You are studying old Neon bindings; for new code a maintained binding is a better start

## Skip it when

- You need a maintained package or current Node.js: it targets Neon 0.1 and has not been touched since 2018
- You need colours identical to color-thief's JavaScript output

## How it is fast

The image crate decodes the JPEG and color-thief-rs runs modified median-cut quantisation natively, while the JavaScript package draws the image into a node-canvas and quantises the pixel array in V8.

## What it costs

- Builds from source with an ancient Neon and image crate

## Problems with the evidence

- One small gradient image
- No machine or Node.js version; numbers from 2018
- Palette output differs from the JavaScript color-thief

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> rust color thief x 186 ops/sec ±0.75% (85 runs sampled) node color thief x 62.46 ops/sec ±2.83% (67 runs sampled) Fastest is rust color thief
>
> — [github.com/meriadec/node-color-thief-rs/blob/261c354d3a58a91ea5fbdc…](https://github.com/meriadec/node-color-thief-rs/blob/261c354d3a58a91ea5fbdc19b233bd04f6c5592d/README.md)

> const p = path.resolve(__dirname, '../__tests__/images/gradient.jpg')
>
> — [github.com/meriadec/node-color-thief-rs/blob/261c354d3a58a91ea5fbdc…](https://github.com/meriadec/node-color-thief-rs/blob/261c354d3a58a91ea5fbdc19b233bd04f6c5592d/bench/vs-color-thief.js)

> let colors = color_thief::get_palette(&img.raw_pixels(), color_type, 10, 10).unwrap();
>
> — [github.com/meriadec/node-color-thief-rs/blob/261c354d3a58a91ea5fbdc…](https://github.com/meriadec/node-color-thief-rs/blob/261c354d3a58a91ea5fbdc19b233bd04f6c5592d/native/src/lib.rs)

> "color-thief": "^2.2.2",
>
> — [github.com/meriadec/node-color-thief-rs/blob/261c354d3a58a91ea5fbdc…](https://github.com/meriadec/node-color-thief-rs/blob/261c354d3a58a91ea5fbdc19b233bd04f6c5592d/package.json)

</details>
