# blake3-wasm-rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (WebAssembly)` · `MIT OR Apache-2.0` · 🟢 active

> The blake3 crate compiled to WebAssembly with SIMD: about 20x-35x the throughput of @noble/hashes on large inputs, level with awasm-noble single-threaded.

| | |
|---|---|
| **Beats** | @noble/hashes blake3 (pure JavaScript); awasm-noble (auditable hand-written WebAssembly), single-threaded and threaded |
| **Claimed result** | Apple M4, Node.js v24: 10 MB 2,185 MB/s vs @noble/hashes 101 MB/s, awasm-noble 1,911 MB/s, threaded awasm-noble 6,456 MB/s; 32 B 129 vs 28 MB/s. Ryzen 7 5800X: 10 MB 1,776 vs 50 MB/s (threaded awasm-noble 4,946); 1 KB 919 vs 56 MB/s. That is about 21.6x and 35.5x over noble at 10 MB (derived from page data) |
| **Workload** | BLAKE3 hashing of 32 B, 1 KB, 64 KB, 1 MB and 10 MB buffers |
| **Metric** | throughput (MB/s) |
| **Hardware** | Apple M4; AMD Ryzen 7 5800X |
| **Toolchain** | Node.js v24; blake3 crate 1.x with wasm32_simd, wasm-bindgen 0.2.123 |
| **Last commit** | 2026-09-18 |
| **Platforms** | WebAssembly: Node.js (CJS and ESM), browsers and bundlers |
| **Install** | npm install blake3-wasm-rs |
| **Links** | [repository](https://github.com/UneBaguette/blake3.wasm) · [documentation](https://www.npmjs.com/package/blake3-wasm-rs) · [benchmark](https://github.com/UneBaguette/blake3.wasm/blob/f6dcba45ee122d1f311bdccf70a3eb9070fd3fcb/README.md) |

## Verdict

Against the pure-JS default the gain is large on both machines: about 20x on an Apple M4 and 35x on a Ryzen 7 5800X for 1 MB to 10 MB inputs, and 4.6x-8x at 32 bytes. Against the other WebAssembly option it is mixed: it wins at 32 B and 64 KB, loses at 1 KB on the M4, and threaded awasm-noble is 2.5x-3x faster from 1 MB up.

**Why tier C:** First-party tables with CPU and Node.js major version stated; no benchmark script in the repository, no date, and no per-run variance.

## Use it when

- You hash in the browser or need one package that works in Node.js, browsers and bundlers without a native addon
- Your inputs are small to medium and you want far more than pure-JS speed

## Skip it when

- You hash large files in Node.js: the author's own native blake3-napi or a threaded WebAssembly build is faster there
- You need an audited implementation: awasm-noble is built for auditability

## How it is fast

It compiles the official blake3 crate with its wasm32 SIMD128 backend, so the compression function runs four lanes at a time, while @noble/hashes runs scalar JavaScript on 32-bit integers. It is single-threaded; awasm-noble's threaded mode splits the BLAKE3 tree across workers, which is why it pulls ahead from 1 MB.

## What it costs

- Single-threaded
- WASM memory must be freed (automatically through weak references, or with using/free())

## Problems with the evidence

- No benchmark script is published, so the tables cannot be rerun from the repository
- awasm-noble beats it at 1 KB on the M4 (843 vs 568 MB/s)
- The README warns that the JavaScript boundary makes constant-time guarantees uncertain

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Tested on **Apple M4**, Node.js v24.  | Size  | @noble/hashes | awasm-noble | awasm-noble (threads) | blake3-wasm | |-------|---------------|-------------|-----------------------|-------------| | 32 B  | 28 MB/s       | 105 MB/s    | 94 MB/s               | 129 MB/s    | | 1 KB  | 105 MB/s      | 843 MB/s    | 819 MB/s              | 568 MB/s    | | 64 KB | 102 MB/s      | 1,898 MB/s  | 1,855 MB/s…
>
> — [github.com/UneBaguette/blake3.wasm/blob/f6dcba45ee122d1f311bdccf70a…](https://github.com/UneBaguette/blake3.wasm/blob/f6dcba45ee122d1f311bdccf70a3eb9070fd3fcb/README.md)

> Tested on **Ryzen 7 5800X**, Node.js v24.  | Size  | @noble/hashes | awasm-noble | awasm-noble (threads) | blake3-wasm | |-------|---------------|-------------|-----------------------|-------------| | 32 B  | 11 MB/s       | 34 MB/s     | 45 MB/s               | 86 MB/s     | | 1 KB  | 56 MB/s       | 499 MB/s    | 526 MB/s              | 919 MB/s    | | 64 KB | 52 MB/s       | 1,729 MB/s  | 1,684…
>
> — [github.com/UneBaguette/blake3.wasm/blob/f6dcba45ee122d1f311bdccf70a…](https://github.com/UneBaguette/blake3.wasm/blob/f6dcba45ee122d1f311bdccf70a3eb9070fd3fcb/README.md)

> blake3 = { version = "1", features = ["wasm32_simd"] }
>
> — [github.com/UneBaguette/blake3.wasm/blob/f6dcba45ee122d1f311bdccf70a…](https://github.com/UneBaguette/blake3.wasm/blob/f6dcba45ee122d1f311bdccf70a3eb9070fd3fcb/Cargo.toml)

> - [blake3-napi](https://github.com/UneBaguette/blake3-napi)  | native Node.js addon, faster for large inputs
>
> — [github.com/UneBaguette/blake3.wasm/blob/f6dcba45ee122d1f311bdccf70a…](https://github.com/UneBaguette/blake3.wasm/blob/f6dcba45ee122d1f311bdccf70a3eb9070fd3fcb/README.md)

</details>
