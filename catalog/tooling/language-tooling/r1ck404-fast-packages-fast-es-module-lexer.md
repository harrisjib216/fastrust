# @r1ck404/fast-es-module-lexer (SIMD Rust/WebAssembly port of es-module-lexer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (compiled to WebAssembly, no_std) with a TypeScript/JavaScript wrapper` · `MIT` · 🟢 active

> SIMD Rust/WebAssembly port of es-module-lexer with identical output; 6-18x faster in Node and 4-7x in Chromium on modules from 1.6 KB to 9 MB.

| | |
|---|---|
| **Beats** | es-module-lexer 1.7.0, the import/export lexer used by Vite and other bundlers (C compiled to WebAssembly) |
| **Claimed result** | Ryzen 7 7800X3D, Node 24.16 (Chromium 149 in the last column), es-module-lexer vs fast: 1.6 KB module 4.6 vs 0.7 µs (6.6x Node, 3.9x Chromium); 51 KB module with non-ASCII text 153.6 vs 25.5 µs (6.0x, 4.4x); react-dom (536 KB) 2.11 vs 0.12 ms (18.1x, 7.1x); three.module (1.2 MB) 2.15 vs 0.19 ms (11.4x, 5.4x); typescript.js (9 MB) 34.6 vs 4.7 ms (7.4x); 644 lodash-es modules 2.51 vs 0.32 ms (7.9x, 4.2x); 753 three/src modules 15.6 vs 2.2 ms (7.2x, 4.2x) |
| **Workload** | parse() of single modules from 1.6 KB to 9 MB and of batches of 644 and 753 package source files |
| **Metric** | time per parse (best of 3 rounds; lower is better) |
| **Hardware** | AMD Ryzen 7 7800X3D |
| **Toolchain** | Node 24.16 and Chromium 149; es-module-lexer 1.7.0; @r1ck404/fast-es-module-lexer 1.7.x |
| **Measured** | 2026-09-28 |
| **Last commit** | 2026-10-01 |
| **Platforms** | WebAssembly with SIMD; Node.js and browsers (Chromium, Firefox and WebKit tested) |
| **Install** | npm install es-module-lexer@npm:@r1ck404/fast-es-module-lexer (alias it under the original name) |
| **Links** | [repository](https://github.com/R1ck404/fast-packages) · [documentation](https://www.npmjs.com/package/@r1ck404/fast-es-module-lexer) · [benchmark](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md) |

## Verdict

A Rust port of es-module-lexer's lexer.c with SIMD scanning, a cheaper way of getting the source into Wasm memory and results returned as one integer array gave identical results and ran 6.0-18.1x faster in Node and 3.9-7.1x faster in Chromium on modules from 1.6 KB to 9 MB and on batches of real package files.

**Why tier A:** First-party, with the benchmark harness, raw result files and differential suites (158,904 inputs against the original) in the repository, and the CPU and Node and Chromium versions stated.

## Use it when

- A bundler, dev server or in-browser runtime spends noticeable time in es-module-lexer's parse() on large bundles or many modules

## Skip it when

- Your engine lacks WebAssembly SIMD
- Startup dominates: import and first parse cost the same as the original (about 2.4 ms)

## How it is fast

The lexer's main loop stops only at the few characters that matter, found with a SIMD nibble-table classifier over 64-character blocks, and strings, comments and templates are skipped with SIMD. The source is copied into Wasm one byte per UTF-16 unit through the fastest path each engine offers, results come back as one integer array, and specifiers without escapes are sliced rather than evaluated.

## What it costs

- The browser bundle of { initSync, parse } is 9.3 KB gzipped against 6.5 KB for es-module-lexer
- The /js subpath of es-module-lexer is not provided

## Problems with the evidence

- The baseline is itself C compiled to WebAssembly, so the gain is from SIMD and data transfer, not from leaving JavaScript
- Gains in Chromium are about half of those in Node
- The published tables predate the 1.7.2 change that reuses the last scan when the same source is parsed again; a benchmark that reparses one input would now measure that cache
- First-party numbers on one desktop CPU

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Measured on a Ryzen 7 7800X3D with Node 24.16 and Chromium 149. The implementations alternate in fresh processes and each row keeps the best of 3 rounds.
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | 1.6 KB module | 4.6 µs | 0.7 µs | **6.6x** | **3.9x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | 51 KB module with non-ASCII text | 153.6 µs | 25.5 µs | **6.0x** | **4.4x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | react-dom (536 KB) | 2.11 ms | 0.12 ms | **18.1x** | **7.1x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | three.module (1.2 MB) | 2.15 ms | 0.19 ms | **11.4x** | **5.4x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | typescript.js (9 MB) | 34.6 ms | 4.7 ms | **7.4x** | |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | 644 lodash-es modules | 2.51 ms | 0.32 ms | **7.9x** | **4.2x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | 753 three/src modules | 15.6 ms | 2.2 ms | **7.2x** | **4.2x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | 3-18x (Node), 2.3-7.4x (Chromium) | SIMD Rust/wasm port of lexer.c |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> **fast-es-module-lexer**: `test/diff.mjs` 158,904 inputs x 4 source-copy   modes
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> Repeated parsing of the same source of 4,096–1,048,576 UTF-16 code units reuses the most recent successful WASM scan.
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/packages/fast-es-module-lexer/README.md)

> the main loop only   stops at the few characters that matter (SIMD nibble-table classifier over   64-char blocks), strings/comments/templates/import clauses are skipped with   SIMD.
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/packages/fast-es-module-lexer/README.md)

> 21.6 KB / 9.3 KB gzip / 8.5 KB brotli (es-module-lexer: 14.1 / 6.5 / 5.8 KB)
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/packages/fast-es-module-lexer/README.md)

</details>
