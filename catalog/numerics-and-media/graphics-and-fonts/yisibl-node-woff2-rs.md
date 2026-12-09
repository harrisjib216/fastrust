# @woff2/woff2-rs (pure-Rust WOFF2 to TTF/OTF decoder for Node.js via napi-rs, against wawoff2 and Google's C++ woff2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> A pure-Rust WOFF2 decoder for Node.js: about 1.3x faster than the wawoff2 WebAssembly package but 35% slower than a native binding of Google's C++ woff2.

| | |
|---|---|
| **Beats** | wawoff2 (Google's C++ woff2 compiled to WebAssembly, the common install-anywhere npm package), with woff2-next (a node-gyp binding of the same C++) and @napi-rs/ttf2woff2 also measured |
| **Claimed result** | Font Awesome WOFF2 to TTF: woff2-rs 1 934 ops/s (35.32% slower than woff2-next's 2 990 ops/s; @napi-rs/ttf2woff2 2 396 ops/s) against wawoff 1 501 ops/s (49.8% slower than the fastest) |
| **Workload** | Decoding one Font Awesome WOFF2 font (fa-regular-400 v5.15.4) to TTF |
| **Metric** | operations per second (benny) |
| **Hardware** | not stated |
| **Toolchain** | woff2 crate 0.3 (Cimpress woff2-rs, a fork pinned by git) through napi-rs; wawoff2 ^2.0.1, woff2-next ^0.0.2, @napi-rs/ttf2woff2 ^0.0.5 |
| **Measured** | 2023-02-05 |
| **Last commit** | 2023-05-10 |
| **Platforms** | Prebuilt napi-rs binaries for Windows, macOS (including Apple silicon), Linux and Android; also loadable from Deno |
| **Install** | npm i @woff2/woff2-rs |
| **Links** | [repository](https://github.com/yisibl/node-woff2-rs) · [documentation](https://www.npmjs.com/package/@woff2/woff2-rs) · [benchmark](https://github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba8149f4e6c1e0/README.md) |

## Verdict

The README makes no speed claim beyond 'quick to install', and its own benchmark puts the pure-Rust decoder third of four: 1,934 ops/s, ahead of wawoff2's WebAssembly at 1,501 (about 1.29x, derived from page data) but 35.32% slower than the node-gyp binding of Google's C++ (2,990) and behind @napi-rs/ttf2woff2 (2,396).

**Why tier C:** First-party benny output with the benchmark script committed, but no hardware, OS or Node.js version, and one font file.

## Use it when

- You need WOFF2 decoding in Node.js without node-gyp and want something faster than wawoff2

## Skip it when

- You can install a native binding of Google's woff2 (woff2-next or @napi-rs/ttf2woff2), which the README measured faster
- You also need WOFF2 encoding: this package only decodes

## How it is fast

It runs the pure-Rust woff2 crate natively through napi-rs, which beats the same C++ algorithm compiled to WebAssembly in wawoff2, but the Rust Brotli and glyf reconstruction path is slower than Google's native C++ decoder.

## What it costs

- Decode only
- A native addon per platform

## Problems with the evidence

- No hardware or Node.js version stated
- One font file
- Benchmark from 2023; the woff2 crate is pinned to a fork branch

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> A WOFF2 decompressor converts WOFF2 to TTF or OTF, powered by Rust based [woff2-rs](https://github.com/Cimpress-MCP/woff2-rs) and [napi-rs](https://github.com/napi-rs/napi-rs).
>
> — [github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba81…](https://github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba8149f4e6c1e0/README.md)

> - Quick to install, no need for node-gyp and postinstall.
>
> — [github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba81…](https://github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba8149f4e6c1e0/README.md)

> Running "WOFF2 to TTF (Use Font Awesome)" suite...
>
> — [github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba81…](https://github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba8149f4e6c1e0/README.md)

>   woff2-next(node-gyp binding):     2 990 ops/s, ±0.30%   | fastest    @napi-rs/ttf2woff2(Rust binding):     2 396 ops/s, ±0.66%   | 19.87% slower    @woff2/woff2-rs(Pure Rust):     1 934 ops/s, ±0.30%   | 35.32% slower    wawoff(Wasm):     1 501 ops/s, ±0.75%   | slowest, 49.8% slower
>
> — [github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba81…](https://github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba8149f4e6c1e0/README.md)

> const font1 = await fs.readFile(join(__dirname, '../__test__/fa-regular-400-v5.15.4.woff2'))
>
> — [github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba81…](https://github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba8149f4e6c1e0/benchmark/bench.mjs)

> "wawoff2": "^2.0.1",
>
> — [github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba81…](https://github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba8149f4e6c1e0/package.json)

> "license": "MIT",
>
> — [github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba81…](https://github.com/yisibl/node-woff2-rs/blob/ed4b46358b02e6ac9a2852c025ba8149f4e6c1e0/package.json)

</details>
