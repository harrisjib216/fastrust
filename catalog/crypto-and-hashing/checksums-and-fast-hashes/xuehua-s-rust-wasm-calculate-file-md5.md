# fast-md5-web (browser file MD5 via the RustCrypto md-5 crate in WebAssembly, with a Web Worker pool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> WebAssembly MD5 for browser uploads that claims ~8x over spark-md5 on one thread and ~16x with a worker pool, shown only in a screenshot.

| | |
|---|---|
| **Beats** | spark-md5 (the incremental pure-JavaScript MD5 most browser upload libraries use for file fingerprints) |
| **Claimed result** | README: ~8x faster than spark-md5 single-threaded and ~16x with multi-thread workers, "in specific scenarios" |
| **Workload** | MD5 of a batch of files in the browser (174 files in the screenshot) |
| **Metric** | total hashing time |
| **Toolchain** | md-5 0.10.6 compiled to wasm; browser and version not stated |
| **Last commit** | 2026-03-15 |
| **Platforms** | WebAssembly in modern browsers (Chrome 68+, Firefox 79+, Safari 15.2+); SharedArrayBuffer optional |
| **Install** | npm install fast-md5-web |
| **Links** | [repository](https://github.com/XueHua-s/rust-wasm-calculate-file-md5) · [documentation](https://www.npmjs.com/package/fast-md5-web) · [benchmark](https://github.com/XueHua-s/rust-wasm-calculate-file-md5/blob/eb9b27cb3f2dccbd57a949736de06b3c471e7b68/README.md) |

## Verdict

The "8x faster single-thread, 16x with workers" claim is backed only by a screenshot of the demo page: 174 files, 109,271.5 ms for SparkMD5 against 6,329.5 ms (read from the image, not quotable). The README qualifies the claim with "in specific scenarios" and states no hardware, browser, file sizes or worker count. The 16x figure also compares a pool of parallel workers with single-threaded spark-md5, so part of it is parallelism, not Rust. A WebAssembly MD5 beating spark-md5 by several times is plausible; the exact ratios are not established.

**Why tier D:** First-party; the numbers are rounded README statements and a screenshot, with a demo page but no reproducible benchmark script, hardware or browser version.

## Use it when

- You fingerprint large or many files in the browser before upload and spark-md5 blocks the UI

## Skip it when

- You need a cryptographic hash: MD5 is broken for that
- You can use a faster non-crypto hash or SubtleCrypto SHA-256 instead

## How it is fast

MD5 runs in compiled Rust (RustCrypto md-5) inside WebAssembly, avoiding spark-md5's 32-bit JS arithmetic and string handling. Files are streamed in chunks, and several files are hashed at once in a pool of Web Workers, optionally sharing memory through SharedArrayBuffer.

## What it costs

- Wasm module plus worker setup
- SharedArrayBuffer mode needs cross-origin isolation headers

## Problems with the evidence

- Only rounded README figures and a screenshot
- Multi-worker figure includes parallelism
- No hardware, browser or file sizes

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> **8x faster** in single-thread mode and **16x faster** with multi-thread workers than spark-md5 in specific scenarios.
>
> — [github.com/XueHua-s/rust-wasm-calculate-file-md5/blob/eb9b27cb3f2dc…](https://github.com/XueHua-s/rust-wasm-calculate-file-md5/blob/eb9b27cb3f2dccbd57a949736de06b3c471e7b68/README.md)

> - **Single-thread mode**: ~8x faster than spark-md5 ⚡ - **Multi-thread workers**: ~16x faster than spark-md5 🚀
>
> — [github.com/XueHua-s/rust-wasm-calculate-file-md5/blob/eb9b27cb3f2dc…](https://github.com/XueHua-s/rust-wasm-calculate-file-md5/blob/eb9b27cb3f2dccbd57a949736de06b3c471e7b68/README.md)

> md5 = { version = "0.10.6", package = "md-5" }
>
> — [github.com/XueHua-s/rust-wasm-calculate-file-md5/blob/eb9b27cb3f2dc…](https://github.com/XueHua-s/rust-wasm-calculate-file-md5/blob/eb9b27cb3f2dccbd57a949736de06b3c471e7b68/wasm/Cargo.toml)

> "license": "MIT"
>
> — [github.com/XueHua-s/rust-wasm-calculate-file-md5/blob/eb9b27cb3f2dc…](https://github.com/XueHua-s/rust-wasm-calculate-file-md5/blob/eb9b27cb3f2dccbd57a949736de06b3c471e7b68/package.json)

</details>
