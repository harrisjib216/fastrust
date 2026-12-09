# branca-rs (Branca tokens for JavaScript on a Rust core compiled to WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Branca tokens for JS from a Rust/wasm core: 5-100x faster than branca-js, mostly because base62 runs in Rust.

| | |
|---|---|
| **Beats** | branca-js (the original Branca implementation, npm package branca, using libsodium.js and base-x) |
| **Claimed result** | Node.js 24.22.0, Apple M4 Pro: encode 16 B 2.21 µs vs 29.09 µs (13.2×), decode 16 B 5.5×, encode 128 B 3.77 µs vs 68.85 µs (18.3×), decode 1 KiB 40.4×, decode 4 KiB 320.50 µs vs 16.20 ms (50.5×); Bun up to 99.9× (decode 4 KiB) |
| **Workload** | Encoding and decoding Branca tokens (XChaCha20-Poly1305 plus base62) with 16 B to 4 KiB ASCII payloads |
| **Metric** | mean time per operation (mitata) |
| **Hardware** | Apple M4 Pro |
| **OS** | macOS (arm64-darwin) |
| **Toolchain** | Bun 1.3.10 and Node.js 24.22.0; Rust core compiled to wasm |
| **Last commit** | 2026-12-07 |
| **Platforms** | WebAssembly: Node.js, Bun, Deno, browsers, Cloudflare Workers and Vercel Edge |
| **Install** | npm install branca-rs |
| **Links** | [repository](https://github.com/Gomah/branca-rs) · [documentation](https://www.npmjs.com/package/branca-rs) · [benchmark](https://github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f1e815/README.md) |

## Verdict

Its mitata tables back the "5 to 95 times" headline, and in fact run to 99.9x. Node 24: 128-byte tokens encode in 3.77 µs against 68.85 µs (18.3x), and 4 KiB tokens decode in 320.50 µs against 16.20 ms (50.5x). The README is open that the cryptography costs the same on both sides, since libsodium.js is also WebAssembly. Most of the gap is base62 encoding, which is quadratic in token length and slow in JavaScript, plus copying through libsodium's Emscripten heap.

**Why tier A:** Benchmark scripts and bench:report commands are committed; hardware (Apple M4 Pro) and runtime versions (Bun 1.3.10, Node.js 24.22.0) stated; mitata means. First-party.

## Use it when

- You issue or verify Branca tokens at high rates, or with payloads over a few hundred bytes
- You need one package that runs on edge runtimes without native addons

## Skip it when

- You only verify a few tokens per request: branca-js already takes tens of microseconds

## How it is fast

The quadratic base62 conversion and the XChaCha20-Poly1305 AEAD run together inside one wasm call, so no data is copied in and out of libsodium.js's Emscripten heap between steps.

## What it costs

- A wasm module in the bundle

## Problems with the evidence

- First-party, one machine
- The gain is mostly algorithmic (base62), not cryptographic
- String keys are treated as UTF-8, not hex as in branca-js

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> - **Fast.** 5 to 95 times faster than branca-js depending on payload size and runtime
>
> — [github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f…](https://github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f1e815/README.md)

> **Node.js 24.22.0 (Apple M4 Pro, arm64-darwin)**
>
> — [github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f…](https://github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f1e815/README.md)

> | encode 16 B  |   2.21 µs |  29.09 µs |   13.2× | | decode 16 B  |   1.55 µs |   8.50 µs |    5.5× | | encode 128 B |   3.77 µs |  68.85 µs |   18.3× |
>
> — [github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f…](https://github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f1e815/README.md)

> | decode 1 KiB |  27.60 µs |   1.12 ms |   40.4× |
>
> — [github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f…](https://github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f1e815/README.md)

> | decode 4 KiB | 320.50 µs |  16.20 ms |   50.5× |
>
> — [github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f…](https://github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f1e815/README.md)

> | decode 4 KiB | 312.19 µs |  31.18 ms |   99.9× |
>
> — [github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f…](https://github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f1e815/README.md)

> Both libraries do the same cryptographic work, and libsodium.js is WebAssembly too. The gap comes mostly from base62, which is quadratic in the token length and runs in Rust here instead of JavaScript
>
> — [github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f…](https://github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f1e815/README.md)

> **Bun 1.3.10 (Apple M4 Pro, arm64-darwin)**
>
> — [github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f…](https://github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f1e815/README.md)

> "license": "MIT"
>
> — [github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f…](https://github.com/Gomah/branca-rs/blob/d2b7c32fbbf373beb3ba628c9e56570386f1e815/package.json)

</details>
