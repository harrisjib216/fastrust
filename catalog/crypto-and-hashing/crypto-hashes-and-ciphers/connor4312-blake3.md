# blake3 and blake3-wasm 2.x (BLAKE3 for Node.js via Rust WebAssembly and neon, against node:crypto)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (2.x builds); C from 3.0.0` · `MIT` · 🔴 abandoned

> BLAKE3 for JavaScript from Rust via wasm-bindgen and neon; the native build hashes large buffers about 7x faster than node:crypto sha256, the WebAssembly build that most installs use does not.

| | |
|---|---|
| **Beats** | node:crypto createHash with md5, sha1 and sha256 (OpenSSL), the hashes Node.js ships |
| **Claimed result** | Node 12 on a MacBook, ops/s: at 64 B, blake3 wasm 1,040,000 and native 625,000 against sha256 271,000; at 64 KB, wasm 6,410 and native 48,900 against sha256 6,470; at 6 MB, wasm 65.2 and native 502 against sha256 69.2 and md5 106. The WebAssembly build is 3.8x sha256 at 64 B but 0.99x at 64 KB and 0.94x at 6 MB, while the native build is 7.6x and 7.3x sha256 at 64 KB and 6 MB (derived from page data) |
| **Workload** | One-shot hash of zero-filled 64 B, 64 KB and 6 MB Buffers, blake3 (wasm and native) against createHash(alg).update(data).digest() |
| **Metric** | operations per second (matcha) |
| **Hardware** | A MacBook (model and CPU not stated) |
| **OS** | macOS |
| **Toolchain** | Node.js 12; blake3 crate 0.3 compiled to wasm32 with wasm-bindgen 0.2 and natively through neon 0.3 |
| **Measured** | 2020-07-27 |
| **Last commit** | 2022-10-08 |
| **Platforms** | Node.js and browsers through WebAssembly; the blake3 package adds prebuilt native Node.js bindings where available |
| **Install** | npm install blake3-wasm (WebAssembly only) or npm install blake3 |
| **Links** | [repository](https://github.com/connor4312/blake3) · [documentation](https://www.npmjs.com/package/blake3-wasm) · [benchmark](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/readme.md) |

## Verdict

The README says BLAKE3 is significantly faster than Node's built-in hashing, and its own table bears that out only for the native neon build (about 7.5x sha256 on 64 KB and 6 MB inputs). The WebAssembly build, which is what the heavily downloaded blake3-wasm package ships, is faster only on 64-byte inputs and runs level with or slightly behind sha256 on 64 KB and 6 MB.

**Why tier C:** First-party table with the benchmark script in the repository; only 'Node 12 on my MacBook' for hardware and runtime, no CPU model, and the numbers date from mid-2020.

## Use it when

- You need BLAKE3 specifically (a protocol or content-addressing format that uses it) in a browser or a Node.js runtime without native addons
- You hash many small messages, where the WebAssembly call overhead is lower than node:crypto's per-hash setup

## Skip it when

- You want a faster general-purpose hash of large buffers in Node.js through the WebAssembly package: sha256 or sha1 from node:crypto were as fast or faster at 64 KB and 6 MB
- You need an actively maintained package: the repository has had no commit since October 2022

## How it is fast

BLAKE3 has fewer rounds than SHA-256 and a tree mode that lets an implementation compress many 1 KiB chunks at once with SIMD; the native neon build gets the blake3 crate's SSE4.1/AVX2 code paths, which is where the 7x over OpenSSL's SHA-256 comes from. The 2020 WebAssembly build had no SIMD to use, so on large inputs it falls back to portable scalar code and ends up level with OpenSSL's SHA-256. On 64-byte inputs it wins because a call into WebAssembly costs less than creating a node:crypto Hash object (an inference from the numbers, not something the project measured).

## What it costs

- The WebAssembly module must be loaded (asynchronously in browsers) before the first hash
- BLAKE3 output is not interchangeable with SHA-2, so switching changes every stored digest

## Problems with the evidence

- The table is from July 2020 on Node 12 and an unspecified MacBook; V8, OpenSSL and WebAssembly (which now has SIMD) have all changed since
- The README itself says the native Node.js bindings were a work in progress, and its 64 B row shows the native build slower than the WebAssembly one
- Version 3.0.0 (October 2022) replaced the Rust builds with the C reference implementation compiled to WebAssembly and a node-gyp addon; npm download counts by version show nearly all blake3-wasm installs are still the Rust-based 2.1.5
- Inputs are zero-filled buffers; only one-shot hashing is measured, not the streaming Hasher API

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> running in JavaScript (node.js and browsers) via native bindings, where available, or WebAssembly.
>
> — [github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1…](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/readme.md)

> Additionally, there's a flavor of the package which is identical except that it will not download native Node.js bindings and use only WebAssembly:
>
> — [github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1…](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/readme.md)

> > Native Node.js bindings are a work in progress.
>
> — [github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1…](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/readme.md)

> These are the results running on Node 12 on my MacBook. Blake3 is significantly faster than Node's built-in hashing.
>
> — [github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1…](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/readme.md)

> 276,000 ops/sec > 64B#md5 (4,240x)         263,000 ops/sec > 64B#sha1 (4,040x)         271,000 ops/sec > 64B#sha256 (4,160x)       1,040,000 ops/sec > 64B#blake3 wasm (15,900x)         625,000 ops/sec > 64B#blake3 native (9,590x)
>
> — [github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1…](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/readme.md)

> 9,900 ops/sec > 64KB#md5 (152x)          13,900 ops/sec > 64KB#sha1 (214x)           6,470 ops/sec > 64KB#sha256 (99.2x)           6,410 ops/sec > 64KB#blake3 wasm (98.4x)          48,900 ops/sec > 64KB#blake3 native (750x)
>
> — [github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1…](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/readme.md)

> 106 ops/sec > 6MB#md5 (1.63x)             150 ops/sec > 6MB#sha1 (2.3x)            69.2 ops/sec > 6MB#sha256 (1.06x)            65.2 ops/sec > 6MB#blake3 wasm (1x)             502 ops/sec > 6MB#blake3 native (7.7x)
>
> — [github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1…](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/readme.md)

> blake3 = "0.3" wasm-bindgen = "0.2"
>
> — [github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1…](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/rs/wasm/Cargo.toml)

> neon = "0.3"
>
> — [github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1…](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/rs/native/Cargo.toml)

> createHash(alg)           .update(data)           .digest(),
>
> — [github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1…](https://github.com/connor4312/blake3/blob/ad6509b7174d4d6960a707f48974efdc1fd5cf65/benchmark.js)

</details>
