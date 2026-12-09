# @r1ck404/fast-brotli-wasm (rewritten Rust brotli hot paths, against brotli-wasm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (compiled to WebAssembly)` · `Apache-2.0` · 🟢 active

> The Rust brotli crates with rewritten encoder hot paths and a new decoder, as a byte-identical brotli-wasm drop-in: compression 2.4-3.4x and decompression 2.0-2.3x faster.

| | |
|---|---|
| **Beats** | brotli-wasm 3.0.1, the common Brotli package for browsers (the Rust brotli crates compiled to WebAssembly) |
| **Claimed result** | Ryzen 7 7800X3D, Node 24.16, brotli-wasm vs fast-brotli-wasm: compress quality 11 (default) 70 B 2.31 vs 0.18 ms (13.2x), 8 KB of JSON 11.4 vs 3.3 ms (3.4x), 51 KB 56.9 vs 19.0 ms (3.0x), 536 KB 686.0 vs 236.8 ms (2.9x); quality 5 on 1 MB 30.8 vs 12.7 ms (2.4x); quality 1 on 1 MB 16.0 vs 5.9 ms (2.7x); decompress 51 KB 113.8 vs 56.3 µs (2.0x), 1 MB 2.21 vs 0.96 ms (2.3x); DecompressStream 1 MB 2.27 vs 1.55 ms (1.5x) |
| **Workload** | One-shot and streaming compress/decompress of 70 B to 1 MB inputs at qualities 1, 5 and 11 |
| **Metric** | time per call (best of 3 rounds; lower is better) |
| **Hardware** | AMD Ryzen 7 7800X3D |
| **Toolchain** | Node 24.16; brotli-wasm 3.0.1; brotli 5.0.0 and brotli-decompressor 4.0.0 crates |
| **Measured** | 2026-09-28 |
| **Last commit** | 2026-10-01 |
| **Platforms** | WebAssembly; Node.js 20.19+ and browsers |
| **Install** | npm install brotli-wasm@npm:@r1ck404/fast-brotli-wasm (alias it under the original name) |
| **Links** | [repository](https://github.com/R1ck404/fast-packages) · [documentation](https://www.npmjs.com/package/@r1ck404/fast-brotli-wasm) · [benchmark](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md) |

## Verdict

Built from the same Rust brotli crates with the encoder's hot paths rewritten so every decision is unchanged, it produced byte-identical output and compressed 2.4-3.4x faster than brotli-wasm on 1 MB at qualities 1 and 5 and on 8 KB-536 KB at the default quality 11, and decompressed 2.0-2.3x faster. The 13.2x on 70 bytes is mostly fixed setup cost.

**Why tier A:** First-party, with the harness, raw result files and byte-equivalence suites in the repository, and the CPU and Node version stated.

## Use it when

- You compress at Brotli's default quality 11 in a browser or Worker with brotli-wasm
- You need the same bytes as brotli-wasm, for caching or content hashes

## Skip it when

- You are on Node.js and can use node:zlib's native Brotli, which was not compared
- Your decompression is streamed: DecompressStream gained only 1.5x

## How it is fast

The vendored encoder keeps every decision of the original (including floating-point costs and tie-breaks) but computes them more cheaply: Zopfli relaxation with per-insert-code length-cost tables, per-position distance-cache tables and dominated start positions skipped. Decompression uses a new decoder, and large one-shot inputs avoid a second allocation and copy.

## What it costs

- Apache-2.0 like brotli-wasm
- Its wasm is about a third smaller than brotli-wasm's, so there is no size penalty

## Problems with the evidence

- The baseline is itself Rust compiled to WebAssembly; the gain is algorithmic work in the encoder, not leaving JavaScript
- The largest ratio (13.2x on 70 bytes) is fixed per-call setup
- First-party numbers on one desktop CPU

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Measured on a Ryzen 7 7800X3D with Node 24.16 and Chromium 149. The implementations alternate in fresh processes and each row keeps the best of 3 rounds.
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `compress`, quality 11 (default) | 70 B | 2.31 ms | 0.18 ms | **13.2x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `compress`, quality 11 (default) | 8 KB of JSON | 11.4 ms | 3.3 ms | **3.4x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `compress`, quality 11 (default) | 51 KB | 56.9 ms | 19.0 ms | **3.0x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `compress`, quality 11 (default) | 536 KB | 686.0 ms | 236.8 ms | **2.9x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `compress`, quality 5 | 1 MB | 30.8 ms | 12.7 ms | **2.4x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `compress`, quality 1 | 1 MB | 16.0 ms | 5.9 ms | **2.7x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `decompress` | 51 KB | 113.8 µs | 56.3 µs | **2.0x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `decompress` | 1 MB | 2.21 ms | 0.96 ms | **2.3x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `DecompressStream` | 1 MB | 2.27 ms | 1.55 ms | **1.5x** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> | `brotli-wasm` (JS + wasm) | 1.06 MB / 576.5 / 395.8 KB | **713.7 / 309.4 / 235.8 KB** |
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/README.md)

> **byte-identical compressed output** at every quality, identical decompression results and errors.
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/packages/fast-brotli-wasm/README.md)

> * The same Rust crates (brotli 5.0.0, brotli-decompressor 4.0.0), vendored in   `rust/vendor` with the encoder's hot paths rewritten so that every decision,   including floating-point costs and tie-breaks, is unchanged
>
> — [github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cf…](https://github.com/R1ck404/fast-packages/blob/19c4e1b9652389c3892dded8673cfaf55c868be2/packages/fast-brotli-wasm/README.md)

</details>
