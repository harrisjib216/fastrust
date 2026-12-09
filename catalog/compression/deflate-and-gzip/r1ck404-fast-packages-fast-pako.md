# @r1ck404/fast-pako (pako's zlib ported to Rust/WebAssembly, against pako)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (compiled to WebAssembly) with a TypeScript/JavaScript wrapper` · `MIT AND Zlib` · 🟢 active

> pako's zlib ported to Rust/WebAssembly with byte-identical output; ungzip 5-6x, inflate 4x and level-1 deflate 3x faster than pako, default-level deflate about 2x.

| | |
|---|---|
| **Beats** | pako 2.1.0, the pure-JavaScript zlib port used for gzip and deflate in browsers and bundled code |
| **Claimed result** | Ryzen 7 7800X3D, Node 24.16, pako vs fast-pako: ungzip of the typescript 5.9.3 tarball (4.4 MB) 99.8 vs 17.3 ms (5.8x), react-dom tarball (1.4 MB) 33.0 vs 5.6 ms (5.9x), three tarball (4.6 MB) 95.9 vs 18.4 ms (5.2x); inflate 9 MB of JavaScript 28.1 vs 6.7 ms (4.2x); streaming Inflate 98.3 vs 23.5 ms (4.2x); deflateRaw level 1 on 1 MB 9.9 vs 3.2 ms (3.0x); deflate level 6 on 1 MB 32.8 vs 15.7 ms (2.1x), level 9 140.2 vs 64.3 ms (2.2x); gzip of 300 B 39.9 vs 6.1 µs (6.5x). Import plus first ungzip of a 1.4 MB tarball 49.7 vs 12.2 ms |
| **Workload** | pako's one-shot and streaming calls on npm tarballs (1.4-4.6 MB), 1-9 MB of JavaScript and small inputs of 75 B to 1 KB, each implementation alternating in fresh processes |
| **Metric** | time per call (best of 3 rounds; lower is better) |
| **Hardware** | AMD Ryzen 7 7800X3D |
| **Toolchain** | Node 24.16 (and Chromium 149 for the browser suites); pako 2.1.0; @r1ck404/fast-pako 2.1.x |
| **Measured** | 2026-09-28 |
| **Last commit** | 2026-10-01 |
| **Platforms** | WebAssembly; Node.js and browsers (ESM and CommonJS); needs WebAssembly, with no JavaScript fallback |
| **Install** | npm install pako@npm:@r1ck404/fast-pako (alias it under the name "pako") |
| **Links** | [repository](https://github.com/R1ck404/fast-packages) · [documentation](https://www.npmjs.com/package/@r1ck404/fast-pako) · [benchmark](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md) |

## Verdict

A function-by-function Rust port of pako's zlib, compiled to WebAssembly and wrapped in pako's own JavaScript option handling, produces byte-identical output and ran ungzip 5.2-5.9x, inflate 4.2x and level-1 deflateRaw 3.0x faster than pako on real npm tarballs and JavaScript. Default-level deflate gains only about 2x because zlib's match search has to stay identical to keep the bytes the same.

**Why tier A:** First-party, but the benchmark harness (bench/interleave.mjs, alternating fresh processes, best of 3 rounds), raw result files and differential test suites are in the repository, with the CPU and Node and Chromium versions stated.

## Use it when

- You gunzip or inflate npm tarballs, archives or compressed payloads in the browser or in an in-browser runtime that uses pako
- You need pako's exact bytes and API but less time per call, including on small inputs

## Skip it when

- You run on Node.js and can call the built-in node:zlib, which is native and was not compared
- The target may lack WebAssembly: the package throws instead of falling back to JavaScript
- Bundle size matters more than speed: its gzipped bundle is about twice pako's

## How it is fast

The deflate and inflate state machines run as Rust compiled to WebAssembly instead of JavaScript: a libdeflate-style fast inflate loop, a table-free folding CRC-32, SIMD Adler-32 and precomputed codes for level-1 blocks. pako's option handling, chunking and error behaviour are reproduced in a thin JavaScript layer around it, and streaming sessions are pooled.

## What it costs

- The browser bundle is 45.6 KB minified but 30.6 KB gzipped, against pako's 15.1 KB, because compiled WebAssembly compresses worse than JavaScript
- Requires WebAssembly support
- pako's lib/* and dist/* subpaths are not provided

## Problems with the evidence

- First-party numbers on one desktop CPU; the OS isn't stated
- Default-level (6) and level-9 deflate stay near 2x because the port keeps zlib's match finder to produce identical bytes
- Node's native zlib is not in the comparison

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Measured on a Ryzen 7 7800X3D with Node 24.16 and Chromium 149. The implementations alternate in fresh processes and each row keeps the best of 3 rounds.
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `ungzip` | typescript 5.9.3 npm tarball (4.4 MB) | 99.8 ms | 17.3 ms | **5.8x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `ungzip` | react-dom npm tarball (1.4 MB) | 33.0 ms | 5.6 ms | **5.9x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `ungzip` | three npm tarball (4.6 MB) | 95.9 ms | 18.4 ms | **5.2x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `inflate` | 9 MB of JavaScript | 28.1 ms | 6.7 ms | **4.2x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `Inflate` stream, 16 KB pushes | typescript tarball | 98.3 ms | 23.5 ms | **4.2x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `deflateRaw`, level 1 | 1 MB of JavaScript | 9.9 ms | 3.2 ms | **3.0x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `deflate`, level 6 (default) | 1 MB of JavaScript | 32.8 ms | 15.7 ms | **2.1x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `deflate`, level 9 | 1 MB of JavaScript | 140.2 ms | 64.3 ms | **2.2x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `gzip` | 300 B | 39.9 µs | 6.1 µs | **6.5x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `import "pako"` + first `ungzip` of a 1.4 MB tarball | 49.7 ms | 12.2 ms |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `pako` (default import) | 47.3 / 15.1 / 13.6 KB | **45.6** / 30.6 / 29.2 KB |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> * pako deflate at level 6-9 is bounded by zlib's match finder, which must visit   the same candidates for identical output (~2x at L6, ~1.7-2x at L9,   native-zlib speed).
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> pako's zlib (deflate/inflate state machines, trees, checksums) ported to Rust/WebAssembly with **byte-identical output**, the same API, results, errors and streaming callbacks.
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/packages/fast-pako/README.md)

> with a libdeflate-style fast inflate loop, a table-free folding crc32, SIMD   adler32 and precomputed codes for level-1 block emission.
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/packages/fast-pako/README.md)

</details>
