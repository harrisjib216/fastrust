# fastqrjs (napi-rs and wasm QR code generator built on the fast_qr crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [QR code generation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> QR codes for Node and browsers from Rust (fast_qr): 2.3x faster SVG and 6-31x faster PNG than the qrcode npm package.

| | |
|---|---|
| **Beats** | qrcode (npm, pure JavaScript) for SVG/PNG; @loskir/styled-qr-code-node for styled SVG |
| **Claimed result** | SVG 45 µs vs 102 µs (2.3× faster); PNG buffer 359 µs vs 2.85 ms (7.9× faster); PNG scales 6.1×-31× faster; styled SVG 41×-790× vs styled-qr-code-node; headline "Up to 50×" |
| **Workload** | Generating QR codes for a short URL as SVG, PNG buffers and data URIs at several scales, plus styled SVGs |
| **Metric** | mean time per generation (mitata) |
| **Hardware** | Apple M1 Pro |
| **Toolchain** | Bun 1.3.14; napi-rs and wasm-bindgen builds |
| **Last commit** | 2026-08-20 |
| **Platforms** | Node.js native bindings; WebAssembly for browsers and edge runtimes |
| **Install** | npm install fastqrjs |
| **Links** | [repository](https://github.com/SebbeBroman/fastqrjs) · [benchmark](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/README.md) |

## Verdict

Committed mitata scripts compare it against qrcode on a stated M1 Pro under Bun. Results: SVG 45 vs 102 µs (2.3x), PNG buffer 359 µs vs 2.85 ms (7.9x), and 6.1-31x across PNG scales. The feature-list headline "Up to 50× faster ... for PNG generation" is not in the PNG tables, which top out at 31x. The 41-790x styled-SVG figures are measured against a canvas-based library, and the script calls the wasm build although the table labels it NAPI. The scale-1 row also uses margin 1 for qrcode against quietZone 4.

**Why tier A:** Benchmark scripts committed (benchmark/*.ts), hardware and runtime stated. First-party; no date.

## Use it when

- QR generation, especially PNG output, is a hot path on a server

## Skip it when

- You need a stable API: the README marks it experimental and not production-ready

## How it is fast

Matrix generation uses the fast_qr crate and PNGs come from a small built-in encoder that writes 1-bit grayscale where possible, instead of qrcode's pure-JS pipeline.

## What it costs

- Native binary per platform; the wasm build is up to 3.7x slower for PNG than the native one

## Problems with the evidence

- Self-described experimental
- The "Up to 50x" headline is not backed by the PNG tables (max 31x)
- Styled comparison runs the wasm build against a canvas-based library

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> All benchmarks run on Apple M1 Pro, Bun 1.3.14 runtime.
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/README.md)

> | **SVG**        | 45 µs             | 102 µs       | **2.3× faster** | | **PNG Buffer** | 359 µs            | 2.85 ms      | **7.9× faster** |
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/README.md)

> | 1 (29×29px)    | 42 µs             | 1.29 ms      | **31× faster**  | | 4 (116×116px)  | 264 µs            | 1.61 ms      | **6.1× faster** |
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/README.md)

> | Square dots    | 74 µs           | 3.01 ms             | **41× faster** |
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/README.md)

> | Circular dots  | 68 µs           | 53.24 ms            | **790× faster** |
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/README.md)

> Up to 50× faster than pure JavaScript alternatives for PNG generation
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/README.md)

> This library is under active development. APIs may change between versions, and edge cases may not be handled correctly. Not recommended for production use yet.
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/README.md)

> await QRCode.toBuffer(testContent, { type: "png", width: 29, margin: 1 });
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/benchmark/benchmark-scale-comparison.ts)

> return () => wasm.generate_qr_styled_svg(testContent, options);
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/benchmark/benchmark-styled-comparison.ts)

> fast_qr = { version = "0.13" }
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/fast-qr-core/Cargo.toml)

> "license": "MIT",
>
> — [github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac3…](https://github.com/SebbeBroman/fastqrjs/blob/94a8789054b20997d0436845b86ac357f36b52f8/package.json)

</details>
