# svg2png-wasm (resvg compiled to WebAssembly, against sharp)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> resvg as a portable Wasm module: 5.4x faster than sharp on a tiny icon, 1.3x to 3.4x slower on real drawings, slower than resvg-js throughout.

| | |
|---|---|
| **Beats** | sharp 0.32 (libvips with librsvg), the usual way to rasterise SVG to PNG in Node.js |
| **Claimed result** | ops/s, svg2png-wasm vs sharp (vs resvg-js): icon 4046 vs 748 (6059); tiger 22 vs 28 (46); text 3.9 vs 13.2 (13.8); animeGirl 0.11 vs 0.209 (0.21). That is 5.4x faster on the icon and 0.79x, 0.30x and 0.53x of sharp on the other three (derived from page data) |
| **Workload** | Rendering four SVGs to PNG (the project logo, the SVG tiger, resvg-js's text example, and a large Wikimedia illustration), one call at a time |
| **Metric** | operations per second (benny) |
| **Hardware** | Intel Xeon Platinum 8370C @ 2.80GHz, 2 vCPUs (GitHub Actions runner) |
| **OS** | Ubuntu 22.04.2 LTS (Linux 5.15) |
| **Toolchain** | Node.js 18.16.0; resvg 0.33 compiled with wasm-bindgen; sharp 0.32.1, svg2img 1.0.0-beta.2 |
| **Measured** | 2023-05-20 |
| **Last commit** | 2025-03-02 |
| **Platforms** | Any WebAssembly host: browsers, Node.js, Deno, Cloudflare Workers |
| **Install** | npm install svg2png-wasm |
| **Links** | [repository](https://github.com/ssssota/svg2png-wasm) · [documentation](https://www.npmjs.com/package/svg2png-wasm) · [benchmark](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md) |

## Verdict

In the project's last published benchmark (May 2023, GitHub Actions) the Wasm build beat sharp only on the small logo icon (4046 against 748 ops/s, 5.4x), where sharp's per-call setup dominates. On the three real drawings it was slower: tiger 22 against 28 ops/s, a text-heavy SVG 3.9 against 13.2, and a large illustration 0.11 against 0.209. The native resvg-js binding beat it everywhere. The maintainer removed the benchmark in October 2023.

**Why tier A:** Benchmark code in the repository at that commit, with CPU, OS, Node.js and package versions recorded by envinfo on the CI runner; first-party, on a 2-vCPU cloud VM.

## Use it when

- You need SVG rasterisation where native addons cannot run: browsers, edge workers, Deno
- You render many tiny icons and per-call setup dominates

## Skip it when

- You run on Node.js and can install native code: @resvg/resvg-js was faster on every image and sharp on all but the icon

## How it is fast

resvg parses SVG with usvg and rasterises with tiny-skia, compiled to WebAssembly, so a small SVG is rendered with no native library setup. On larger images Wasm's lack of native SIMD and threads, and text layout in Wasm, leave it behind librsvg/libvips and native resvg.

## What it costs

- Portable single Wasm file in exchange for speed on non-trivial images

## Problems with the evidence

- A 2-vCPU CI virtual machine, one run per image
- The benchmark was removed in October 2023 and not rerun since
- Fonts must be supplied explicitly; text rendering speed depends on them

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> CPU: (2) x64 Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> OS: Linux 5.15 Ubuntu 22.04.2 LTS 22.04.2 LTS (Jammy Jellyfish)
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> Node: 18.16.0 - /opt/hostedtoolcache/node/18.16.0/x64/bin/node
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> sharp: ^0.32.1 => 0.32.1
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |svg2png-wasm|4046 ops/s, ±7.02%|!svg2png-wasm output| |resvg-js|**6059 ops/s, ±0.47%**|!resvg-js output| |resvg|162 ops/s, ±1.25%|!resvg output| |sharp|748 ops/s, ±1.74%|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |svg2png-wasm|22 ops/s, ±0.13%|!svg2png-wasm output| |resvg-js|**46 ops/s, ±0.33%**|!resvg-js output| |resvg|37 ops/s, ±1.08%|!resvg output| |sharp|28 ops/s, ±0.26%|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |svg2png-wasm|3.9 ops/s, ±0.18%|!svg2png-wasm output| |resvg-js|**13.8 ops/s, ±0.12%**|!resvg-js output| |resvg|12.2 ops/s, ±0.39%|!resvg output| |sharp|13.2 ops/s, ±0.99%|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |svg2png-wasm|0.11 ops/s, ±0.23%|!svg2png-wasm output| |resvg-js|0.21 ops/s, ±0.08%|!resvg-js output| |resvg|**0.243 ops/s, ±0.6%**|!resvg output| |sharp|0.209 ops/s, ±21.22%|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> render: (svg: string) => sharp(Buffer.from(svg)).png().toBuffer(),
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/src/renderer/sharp.ts)

> resvg = { version = "0.33.0"
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/Cargo.toml)

</details>
