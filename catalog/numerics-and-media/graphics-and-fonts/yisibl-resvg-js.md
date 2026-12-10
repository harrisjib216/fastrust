# resvg-js (SVG to PNG for Node.js, against sharp and svg2img)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Node.js and Wasm binding of the resvg SVG renderer; its single 2021 benchmark has it 1.33x faster than sharp and 2x faster than svg2img on one SVG.

| | |
|---|---|
| **Beats** | sharp 0.29 (librsvg through libvips) and svg2img 0.9 (canvg on node-canvas), the usual ways to rasterise SVG in Node.js |
| **Claimed result** | benny, 'resize width' suite: resvg-js 12 ops/s, sharp 9 ops/s, skr-canvas (@napi-rs/canvas) 7 ops/s, svg2img (canvg + node-canvas) 6 ops/s, so 1.33x over sharp and 2x over svg2img (derived from page data) |
| **Workload** | Render example/text.svg (a text-heavy 1324 x 687 SVG) to a 1200-px-wide PNG with a background fill; system fonts not loaded for resvg-js |
| **Metric** | operations per second (benny) |
| **Toolchain** | @resvg/resvg-js 1.0.4, sharp ^0.29.2, svg2img ^0.9.4, @napi-rs/canvas ^0.1.13, benny 3; Node.js version not stated |
| **Measured** | 2021-10-21 |
| **Last commit** | 2026-03-26 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Windows, macOS, Linux (glibc and musl) and Android; @resvg/resvg-wasm for browsers, Deno and edge runtimes |
| **Install** | npm install @resvg/resvg-js |
| **Links** | [repository](https://github.com/yisibl/resvg-js) · [documentation](https://www.npmjs.com/package/@resvg/resvg-js) · [benchmark](https://github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba992f23/README.md) |

## Verdict

The project's own comparison, from October 2021, has resvg-js at 12 ops/s against sharp's 9 and svg2img's 6 when rendering one SVG at 1200 px wide. That is 1.33x and 2x, measured in whole operations per second on unstated hardware, and the sharp task re-read the SVG from disk on every iteration while resvg-js got the bytes preloaded. An independent 2023 run found the lead depends on the image: 8.1x over sharp on a small icon, 1.6x on a mid-size drawing, and none on a large illustration.

**Why tier B:** Besides the first-party 2021 run (no hardware or versions), an independent 2023 benchmark by a competing renderer's author, with machine, Node.js and sharp versions stated, measured resvg-js against sharp and svg2img on four SVGs.

## Use it when

- You render SVG to PNG server-side or at build time (social cards, icons) and want consistent output without system libraries
- You need the same renderer in Node.js and in browsers or edge runtimes through the Wasm build

## Skip it when

- You already use sharp for other image work and render SVG occasionally: the measured gain was a third, not multiples
- You need speed numbers for your workload; the published run is one file on unknown hardware

## How it is fast

resvg parses the SVG into a simplified render tree (usvg) and rasterises it with tiny-skia, a CPU-only Skia subset, all in one native call with no external libraries. sharp goes through libvips and librsvg (with cairo and pango for text), and svg2img parses and draws in JavaScript through canvg before node-canvas rasterises, so both carry more layers per render.

## What it costs

- MPL-2.0 licence
- Text rendering uses fonts you load explicitly (system fonts optional), so output can differ from browser rendering if fonts are missing

## Problems with the evidence

- The project's benchmark is from October 2021 (resvg-js 1.0.4) and has not been re-run by the project
- No hardware, OS or Node.js version is stated, and ops/s are whole numbers, so small differences are not resolvable
- The sharp task passes a file path, so it reads and parses the file from disk on every iteration; resvg-js and svg2img are given the bytes in memory
- The README notes that calling the Wasm build from Node.js is slower than the native addon
- An independent benchmark by the author of the competing svg2png-wasm (May 2023, 2-core Xeon Platinum 8370C, Node.js 18, sharp 0.32.1) rendered four SVGs: resvg-js was 8.1x faster than sharp on a small icon (6059 vs 748 ops/s), 1.64x on the tiger (46 vs 28), 1.05x on a text sample (13.8 vs 13.2) and level on a large illustration (0.21 vs 0.209), and 1.31x faster than svg2img on the tiger (derived from page data).

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-10</summary>

> Running "resize width" suite...   resvg-js(Rust):     12 ops/s    sharp:     9 ops/s    skr-canvas(Rust):     7 ops/s    svg2img(canvg and node-canvas):     6 ops/s
>
> — [github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba9…](https://github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba992f23/README.md)

> Original SVG Size: 1324 x 687 Output PNG Size  : 1200 x 623
>
> — [github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba9…](https://github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba992f23/README.md)

> it is also possible to call Wasm in Node.js, but it is slower.
>
> — [github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba9…](https://github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba992f23/README.md)

> await sharp('example/text.svg').flatten({ background: '#eeebe6' }).resize(1200).toBuffer()
>
> — [github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba9…](https://github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba992f23/benchmark/bench.ts)

> const svg1 = await fs.readFile(join(__dirname, '../example/text.svg'))
>
> — [github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba9…](https://github.com/yisibl/resvg-js/blob/9de8ddd9dd62293006d849dd846a3b91ba992f23/benchmark/bench.ts)

> "sharp": "^0.29.2",
>
> — [github.com/yisibl/resvg-js/blob/9701711d6e9b6d026f2f61c85cda5d4ba6a…](https://github.com/yisibl/resvg-js/blob/9701711d6e9b6d026f2f61c85cda5d4ba6a872a9/package.json)

> "svg2img": "^0.9.4",
>
> — [github.com/yisibl/resvg-js/blob/9701711d6e9b6d026f2f61c85cda5d4ba6a…](https://github.com/yisibl/resvg-js/blob/9701711d6e9b6d026f2f61c85cda5d4ba6a872a9/package.json)

> "version": "1.0.4",
>
> — [github.com/yisibl/resvg-js/blob/9701711d6e9b6d026f2f61c85cda5d4ba6a…](https://github.com/yisibl/resvg-js/blob/9701711d6e9b6d026f2f61c85cda5d4ba6a872a9/package.json)

> CPU: (2) x64 Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> sharp: ^0.32.1 => 0.32.1
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> _Sat May 20 2023 04:28:18 GMT+0000 (Coordinated Universal Time)_
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |resvg-js|**6059 ops/s, ±0.47%**|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |sharp|748 ops/s, ±1.74%|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |resvg-js|**46 ops/s, ±0.33%**|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |sharp|28 ops/s, ±0.26%|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |resvg-js|**13.8 ops/s, ±0.12%**|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |sharp|13.2 ops/s, ±0.99%|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |resvg-js|0.21 ops/s, ±0.08%|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |sharp|0.209 ops/s, ±21.22%|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

> |svg2img|35 ops/s, ±0.28%|
>
> — [github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef44…](https://github.com/ssssota/svg2png-wasm/blob/acb16084e7fbe3d93f9e196044ef4450cbb10fe8/benchmark/README.md)

</details>
