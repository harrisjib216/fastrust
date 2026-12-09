# jpeg-lossless-wasm (DICOM JPEG Lossless decoder in Rust/WebAssembly, against jpeg-lossless-decoder-js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (compiled to WebAssembly with wasm-bindgen)` · `MIT` · 🟢 active

> Rust/WebAssembly DICOM JPEG Lossless decoder, a drop-in for jpeg-lossless-decoder-js that decoded 5.2-9.8x faster in Node and 6.6-11.2x in Chromium with identical output.

| | |
|---|---|
| **Beats** | jpeg-lossless-decoder-js 2.1.2, the pure-JavaScript JPEG Lossless (Process 14) decoder used by DICOM viewers such as Cornerstone |
| **Claimed result** | Apple M1 Pro, Node 22.22, jpeg-lossless-decoder-js vs jpeg-lossless-wasm per image: 512x512 8-bit 8.15 vs 1.56 ms (5.2x); 3072x2048 RGB 945 vs 109 ms (8.7x); 256x256 16-bit predictor 1 3.25 vs 0.48 ms (6.8x), predictor 7 4.59 vs 0.47 ms (9.8x); synthetic CT 512x512 12-bit 12.5 vs 1.69 ms (7.4x); synthetic CR 3000x3000 16-bit 467 vs 68.3 ms (6.8x) and 649 vs 69.3 ms (9.4x, predictor 7); synthetic DX with restarts 411 vs 61.7 ms (6.7x). Chromium 156: 6.6x to 11.2x |
| **Workload** | Decoding JPEG Lossless streams: the sel1-sel7 test files of jpeg-lossless-decoder-js and synthetic CT, CR and DX images (12- and 16-bit, up to 3000x3000) from the repository's test encoder |
| **Metric** | decode time per image, including copies into and out of WebAssembly memory (lower is better) |
| **Hardware** | Apple M1 Pro |
| **Toolchain** | Node 22.22.3 (arm64) and Chromium 156; jpeg-lossless-decoder-js 2.1.2; built with wasm-pack |
| **Last commit** | 2026-12-08 |
| **Platforms** | WebAssembly; browsers, Web Workers and Node.js (ESM only) |
| **Install** | npm install jpeg-lossless-wasm |
| **Links** | [repository](https://github.com/arifsisman/jpeg-lossless-wasm) · [documentation](https://www.npmjs.com/package/jpeg-lossless-wasm) · [benchmark](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md) |

## Verdict

On the reference decoder's own test files and synthetic 12- and 16-bit radiographs up to 3000x3000, the Rust decoder compiled to WebAssembly decoded 5.2-9.8x faster than jpeg-lossless-decoder-js in Node, copies in and out of Wasm memory included, with identical output on every comparable sample; Chromium speedups were 6.6-11.2x.

**Why tier A:** First-party, with the benchmark and sample generator in the repository, full per-sample results files for Node and Chromium, and the machine (Apple M1 Pro) and Node version stated.

## Use it when

- You decode JPEG Lossless (transfer syntax 1.2.840.10008.1.2.4.57 or .70) DICOM frames in a browser viewer or in Node
- Large CR/DX/CT studies where decode time is visible to the user

## Skip it when

- You need lossy, arithmetic-coded or hierarchical JPEG: those throw an error here
- Bundle size is tight: 20 KB of gzipped Wasm plus glue against 4.3 KB for the JavaScript decoder

## How it is fast

A decoder written only for lossless JPEG (Huffman decoding plus the seven predictors) runs as compiled Rust over typed buffers in Wasm memory, where the JavaScript decoder works sample by sample with JavaScript numbers. The copies into and out of Wasm memory are timed and take 1-3% of the total.

## What it costs

- About five times the download of the JavaScript decoder
- Needs an async init() outside Node
- Stricter: damaged or unsupported streams throw where the JavaScript decoder returned partial pixels

## Problems with the evidence

- Single machine (Apple M1 Pro), first-party
- The large images are synthetic, from the project's own encoder, because no large free 16-bit lossless DICOM image was at hand
- Output is not compared on restart-interval streams, where jpeg-lossless-decoder-js decodes some predictors wrongly

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> It is a drop-in replacement for [`jpeg-lossless-decoder-js`](https://www.npmjs.com/package/jpeg-lossless-decoder-js) and **5 to 11 times faster**.
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> Decode time per image, Apple M1 Pro. "jpeg-lossless-wasm ms" is everything a caller pays (`decode()`), including the two copies, which are also shown on their own: the input stream into WebAssembly memory and the decoded samples back out. The copies take 1-3% of the time.
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> | sel1-8bit | 512×512 8-bit | 72 | 8.15 | 1.56 | 5.2x | 0.00 | 0.01 |
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> | sel1-rgb | 3072×2048 RGB 8-bit | 4572 | 945 | 109 | 8.7x | 0.10 | 0.60 |
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> | sel1 (predictor 1) | 256×256 16-bit | 48 | 3.25 | 0.48 | 6.8x | 0.00 | 0.00 |
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> | sel7 (predictor 7) | 256×256 16-bit | 44 | 4.59 | 0.47 | 9.8x | 0.00 | 0.00 |
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> | synthetic CT, predictor 1 | 512×512 12-bit | 214 | 12.5 | 1.69 | 7.4x | 0.00 | 0.02 |
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> | synthetic CR, predictor 1 | 3000×3000 16-bit | 11320 | 467 | 68.3 | 6.8x | 0.25 | 0.58 |
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> | synthetic CR, predictor 7 | 3000×3000 16-bit | 11060 | 649 | 69.3 | 9.4x | 0.24 | 0.62 |
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> | synthetic DX, predictor 1, restarts | 3000×3000 12-bit | 6947 | 411 | 61.7 | 6.7x | 0.15 | 0.58 |
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> Node 22.22, arm64. In Chromium 156 the results are within a few percent (speedups 6.6x to 11.2x;
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> as no large free 16-bit lossless DICOM image was at hand.
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> | jpeg-lossless-wasm (WebAssembly + glue + wrapper) | 20 KB + 2.6 KB + 2 KB |
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> | jpeg-lossless-decoder-js | 4.3 KB |
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/README.md)

> ### Node v22.22.3, arm64
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/bench/results-node.md)

> "jpeg-lossless-decoder-js": "2.1.2",
>
> — [github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598…](https://github.com/arifsisman/jpeg-lossless-wasm/blob/cf0854b922e5a4838b598a9a0f663a6809039e2a/package.json)

</details>
