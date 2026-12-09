# resvg-js (SVG to PNG for Node.js, against sharp and svg2img)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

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

The only published comparison, from October 2021, has resvg-js at 12 ops/s against sharp's 9 and svg2img's 6 when rendering one SVG at 1200 px wide. That is 1.33x and 2x, measured in whole operations per second on unstated hardware, and the sharp task re-read the SVG from disk on every iteration while resvg-js got the bytes preloaded.

**Why tier C:** First-party benny run with the script in the repository, but no hardware, OS or Node.js version, a single SVG, and integer ops/s from 2021.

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

- The benchmark is from October 2021 (resvg-js 1.0.4) and has not been re-run
- No hardware, OS or Node.js version is stated, and ops/s are whole numbers, so small differences are not resolvable
- The sharp task passes a file path, so it reads and parses the file from disk on every iteration; resvg-js and svg2img are given the bytes in memory
- The README notes that calling the Wasm build from Node.js is slower than the native addon

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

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

</details>
