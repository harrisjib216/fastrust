# @niivue/zarrita-rs (drop-in zarrita.js with Rust/WebAssembly chunk decoding in worker pools)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Scientific data formats (HDF5, NetCDF)](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> zarrita.js with chunk decoding moved to Rust/WebAssembly workers: a sharded zstd volume reads in 96 ms instead of 177 ms in the one case the README measures.

| | |
|---|---|
| **Beats** | zarrita.js 0.7.5 (the JavaScript Zarr v2/v3 reader it wraps, decoding chunks with its own JavaScript and WebAssembly codec modules) |
| **Claimed result** | Node, in memory, 2 cores, 256^3 int16 volume in 128^3 shards of 32^3 blosc-zstd-bitshuffle chunks: full read 96 ms (84 ms shared) against 177 ms in zarrita.js; a 160^3 region 33 against 63 ms; single planes 7-9 against 10-16 ms; gzip in wasm about 1.8x faster decoding |
| **Workload** | Reading a sharded 256^3 int16 Zarr volume (blosc-zstd-bitshuffle chunks) from memory: full array, a 160^3 region and single planes |
| **Metric** | wall time per read |
| **Hardware** | 2 cores (CPU not stated) |
| **Toolchain** | Node.js (version not stated); Rust decoders (zstd, zlib-rs, lz4_flex) compiled to WebAssembly |
| **Measured** | 2026-11-10 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Browsers (Web Workers) and Node.js (worker_threads); WebAssembly |
| **Install** | npm install @niivue/zarrita-rs |
| **Links** | [repository](https://github.com/niivue/zarrita-rs) · [documentation](https://www.npmjs.com/package/@niivue/zarrita-rs) · [benchmark](https://github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f207447c/README.md) |

## Verdict

The README makes a modest claim and backs it with one measurement: a full read of a 256^3 sharded blosc-zstd volume in Node on 2 cores takes 96 ms (84 ms with shared output) against 177 ms in zarrita.js, a region 33 vs 63 ms and single planes 7-9 vs 10-16 ms, with all 764 zarrita.js tests passing.

**Why tier D:** A single first-party data point in a status list, with the core count but no CPU, Node.js version or run count; a comparison app lives in another repository.

## Use it when

- You read large compressed or sharded Zarr arrays in the browser or Node with zarrita.js (for example neuroimaging volumes)
- You can serve pages cross-origin isolated to enable shared output

## Skip it when

- Your arrays are uncompressed or small: those stay on zarrita.js's path
- You cannot afford the 166 KB gzip wasm download for gzip-only arrays

## How it is fast

Compressed chunks over 64 KiB are decoded by Rust codecs (zstd, zlib-rs, blosc with lz4_flex) compiled to WebAssembly in a pool of workers, so decoding runs in parallel off the main thread; with shared output the workers write straight into a SharedArrayBuffer and the main thread does no copying.

## What it costs

- zarrita.wasm is 405 KB raw, 166 KB gzip
- Shared output gives SharedArrayBuffer-backed results that some APIs reject

## Problems with the evidence

- One measurement, 2 cores, no CPU or Node.js version
- Pre-release version (0.7.5-rc.1)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> A drop-in replacement for [zarrita.js](https://github.com/manzt/zarrita.js) that decodes chunks with Rust compiled to WebAssembly, in a pool of Web Workers (browsers) or `worker_threads` (Node).
>
> — [github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f…](https://github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f207447c/README.md)

> On a 256^3 int16 volume in 128^3 shards   of 32^3 blosc-zstd-bitshuffle chunks (Node, in memory, 2 cores), a full   read takes 96 ms (84 ms shared) vs 177 ms in zarrita.js; a 160^3 region 33   vs 63 ms; single planes 7-9 vs 10-16 ms.
>
> — [github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f…](https://github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f207447c/README.md)

> `gzip: "wasm"` always uses wasm (about 1.8x faster decoding for a 166 KB download)
>
> — [github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f…](https://github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f207447c/README.md)

> All 764 zarrita.js 0.7.5 tests pass
>
> — [github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f…](https://github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f207447c/README.md)

> `zarrita.wasm` is 405 KB raw, 166 KB gzip, 137 KB brotli
>
> — [github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f…](https://github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f207447c/README.md)

> "version": "0.7.5-rc.1",
>
> — [github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f…](https://github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f207447c/package.json)

> "license": "MIT",
>
> — [github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f…](https://github.com/niivue/zarrita-rs/blob/6e378efb344aaa8b80b4b2cb1a7608d4f207447c/package.json)

</details>
