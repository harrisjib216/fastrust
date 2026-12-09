# wasm-fast-compress (@addmaple/gzip, lz4 and brotli in Rust/WebAssembly, against pako, lz4js and brotli)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (compiled to WebAssembly, with and without SIMD128)` · `MIT` · 🟢 active

> Rust/WebAssembly gzip, LZ4 and Brotli for the browser: gzip 3.1-5.0x faster than pako and LZ4 2.9x faster than lz4js on 1.28 MB of JSON; its 90x Brotli claim doesn't add up.

| | |
|---|---|
| **Beats** | pako (gzip/deflate), lz4js (LZ4) and the brotli npm package, the JavaScript compressors used in browsers |
| **Claimed result** | M4 Mac, 1.28 MB JSON: gzip vs pako level 1 ~3.8 ms vs ~14 ms (3.7x), level 6 ~7.0 vs ~22 ms (3.1x), level 9 ~11.7 vs ~58 ms (5.0x); LZ4 vs lz4js level 1 ~1.4 vs ~4.0 ms (2.9x), level 9 ~1.5 vs ~4.4 ms (2.9x); Brotli vs the brotli npm package level 9 ~36 vs ~48.6 ms, level 11 ~30 ms vs ~2.7 s (90x) |
| **Workload** | One-shot compression of a 1.28 MB JSON file at several levels |
| **Metric** | time per compression call (approximate; lower is better) |
| **Hardware** | Apple M4 Mac (model not stated) |
| **Toolchain** | flate2 with the zlib-rs backend, lz4_flex and brotli (forks with wasm SIMD paths); simd128 and baseline builds chosen at runtime; JavaScript library versions not stated |
| **Last commit** | 2026-01-19 |
| **Platforms** | WebAssembly; browsers and Node.js |
| **Install** | npm install @addmaple/gzip (or @addmaple/lz4, @addmaple/brotli) |
| **Links** | [repository](https://github.com/addmaple/wasm-fast-compress) · [documentation](https://www.npmjs.com/package/@addmaple/gzip) · [benchmark](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md) |

## Verdict

On a 1.28 MB JSON file the zlib-rs-based gzip compressed 3.1-5.0x faster than pako and the lz4_flex build 2.9x faster than lz4js, which is plausible. But the README's Brotli figures are self-contradictory: quality 11 is reported faster (~30 ms) than quality 9 (~36 ms), and the '90x faster' at level 11 rests on that number, which suggests level 11 was not actually run at full strength. The figures are approximate, from one file on one machine, with no versions.

**Why tier C:** First-party; benchmark scripts are in the repository, but the README gives only approximate times on an 'M4 Mac' for one file, with no Node, browser or library versions and no run counts.

## Use it when

- You gzip or LZ4-compress hundreds of KB or more in the browser and pako or lz4js is a bottleneck
- Byte-identical output to pako is not required

## Skip it when

- Your payloads are under about 50 KB, where the README says pure-JavaScript libraries may be faster
- You need output identical to pako's (zlib-rs output can differ)

## How it is fast

Each codec is a Rust crate (flate2 on zlib-rs, lz4_flex, brotli) compiled to WebAssembly twice, with and without SIMD128, and the loader picks the SIMD build where the engine supports it, so match finding and checksums run as compiled, vectorised code instead of JavaScript.

## What it costs

- Two Wasm binaries per codec to ship or host
- Async init before first use in the standard build

## Problems with the evidence

- Brotli level 11 is reported faster than level 9, so the 90x figure is suspect
- Approximate times from one 1.28 MB JSON file on one machine
- The summary table and the detailed section disagree (3.5x-5.5x vs 3x to 5x for gzip)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks on M4 Mac, compressing 1.28MB JSON file:
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

> - Level 1: ~3.8ms vs ~14ms (**3.7x faster**)
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

> - Level 6: ~7.0ms vs ~22ms (**3.1x faster**)
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

> - Level 9: ~11.7ms vs ~58ms (**5.0x faster**)
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

> - Level 1: ~1.4ms vs ~4.0ms (**2.9x faster**)
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

> - Level 9: ~1.5ms vs ~4.4ms (**2.9x faster**)
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

> - Level 9: ~36ms vs ~48.6ms
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

> - Level 11: ~30ms vs ~2.7s (**90x faster**)
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

> | [`@addmaple/gzip`](https://www.npmjs.com/package/@addmaple/gzip) | Gzip/Deflate | **3.5x-5.5x faster** than `pako` |
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

> > **Note**: For small datasets (< 50KB), pure JS libraries may be faster due to WASM boundary overhead.
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

> - **Gzip (`@addmaple/gzip`)**: `flate2` + `zlib-rs` backend (WASM SIMD128 intrinsics enabled in the SIMD build)
>
> — [github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597a…](https://github.com/addmaple/wasm-fast-compress/blob/313ceda0e01346eaa56597aad5dc8110ce069672/README.md)

</details>
