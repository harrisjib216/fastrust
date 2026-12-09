# rflate (@deandret/rflate: fflate's API on zlib-rs compiled to WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> fflate's exact API over zlib-rs in wasm: about 3x faster compression and 5-10x faster decompression than fflate, at six times the bundle size.

| | |
|---|---|
| **Beats** | fflate 0.8.3 (the fastest widely used pure-JavaScript DEFLATE/gzip/zip library, used in browsers and Node) |
| **Claimed result** | Geometric mean speedup over fflate 0.8.3, Node 22.23: deflateSync L6 2.9× (min 1.72×), inflateSync 5.9× (min 1.48×), gunzipSync 3.8× (min 0.70×), Inflate stream 4K chunks 10.2×, zipSync 2.0×; Chromium inflateSync 5.2×, Firefox 5.1× |
| **Workload** | One-shot and streaming deflate/inflate/gzip/zlib/zip over the Canterbury and large corpora, synthetic JSON (128 B to 1 MiB) and random bytes |
| **Metric** | speedup over fflate per input, geometric mean across inputs |
| **Hardware** | AMD Ryzen 7 5800X3D (shared, heavily loaded host) |
| **Toolchain** | Node 22.23, Chromium 153, Firefox 156; zlib-rs 0.6.8 compiled to wasm32 with SIMD |
| **Last commit** | 2026-11-10 |
| **Platforms** | WebAssembly with SIMD: Chrome 91+, Firefox 89+, Safari 16.4+, Node 16.4+ |
| **Install** | npm install @deandret/rflate |
| **Links** | [repository](https://github.com/DeandreT/rflate) · [documentation](https://www.npmjs.com/package/@deandret/rflate) · [benchmark](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/README.md) |

## Verdict

A careful benchmark with the caveats spelled out. The geometric means over 19 corpus and JSON inputs are 2.9x to 3.2x for deflate, 5.9x for inflate and 10.2x for small-chunk inflate streams in Node, with similar figures in Chromium and Firefox, including copying in and out of wasm. The README states that the host was heavily loaded (±30%). It explains that the few minimums below 1x did not reproduce in isolated reruns, and that compression levels are remapped so each one compresses at least as well as fflate's. The price is bundle size: 80 kB gzipped against 13 kB.

**Why tier A:** Benchmark, corpus download and summary scripts are committed; CPU (Ryzen 7 5800X3D), Node 22.23, Chromium 153, Firefox 156, input set and aggregation method stated. First-party, on a loaded host.

## Use it when

- You compress or decompress megabytes in the browser or Node with fflate and CPU time matters

## Skip it when

- Bundle size matters more than speed (80 kB vs 13 kB gzipped)
- You need byte-identical output to fflate

## How it is fast

zlib-rs's SIMD-accelerated deflate and inflate run in WebAssembly instead of fflate's JavaScript bit-twiddling. Incompressible data is copied as stored blocks in JS to avoid wasm copies, and the levels are remapped to zlib-rs's faster equivalents.

## What it costs

- Larger bundle; strict CSPs need wasm-unsafe-eval

## Problems with the evidence

- Measured on a shared, heavily loaded host
- Compression levels are remapped, not identical

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | `deflateSync L6` | 2.9× (min 1.72×) | 2.9× (min 1.54×) | 2.5× (min 1.25×) |
>
> — [github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f125…](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/README.md)

> | `inflateSync` | 5.9× (min 1.48×) | 5.2× (min 1.55×) | 5.1× (min 1.80×) |
>
> — [github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f125…](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/README.md)

> | `gunzipSync` | 3.8× (min 0.70×) | 3.3× (min 1.24×) | 2.6× (min 0.96×) |
>
> — [github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f125…](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/README.md)

> | `Inflate stream 4K chunks` | 10.2× (min 3.16×) | – | – |
>
> — [github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f125…](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/README.md)

> | `zipSync` | 2.0× | – | – |
>
> — [github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f125…](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/README.md)

> Measured on an AMD Ryzen 7 5800X3D with Node 22.23, Chromium 153 and Firefox 156. Each cell is rflate's speedup over fflate 0.8.3: the geometric mean over the inputs (19 for one-shot calls; the 11 of 64 KiB or more for streams)
>
> — [github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f125…](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/README.md)

> The host was shared and heavily loaded during these runs, so single inputs vary by about ±30% between runs.
>
> — [github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f125…](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/README.md)

> The UMD bundle is about 190 kB (80 kB gzipped) against fflate's 33 kB (13 kB gzipped)
>
> — [github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f125…](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/README.md)

> zlib-rs = { version = "=0.6.8"
>
> — [github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f125…](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/rust/Cargo.toml)

> "license": "MIT"
>
> — [github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f125…](https://github.com/DeandreT/rflate/blob/2c2062da3182a1a852c0b0a4f7bf610f1254e8e8/package.json)

</details>
