# @node-rs/crc32 (CRC-32 and CRC-32C for Node.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust CRC-32/CRC-32C for Node.js whose published 2020 lead over a C++ addon and JavaScript code predates Node.js's own native zlib.crc32() and zlib.crc32c(), against which no numbers are published.

| | |
|---|---|
| **Beats** | node:zlib crc32() (built into Node.js since v22.2.0 and v20.15.0) and crc32c() (since v26.14.0); the published numbers are against sse4_crc32 6 (C++ addon) and pure-JavaScript CRC code |
| **Claimed result** | 1 KB input: @node-rs/crc32 5,108,123 ops/s against sse4_crc32c_hw 3,543,443, sse4_crc32c_sw 1,460,284, js_crc32c 464,681 and js_crc32 442,272. 16,931,844 bytes in 2,066-byte average chunks: 271 ops/s against 209, 93.50, 28.25 and 22.12. That is 1.44x over the hardware C++ addon and 11.0x over JavaScript CRC-32C on 1 KB (derived from page data) |
| **Workload** | CRC-32C (and CRC-32) over a 1,024-byte buffer and over a 16.9 MB set of variable-size buffers, one call at a time |
| **Metric** | operations per second (benchmark.js) |
| **Toolchain** | @node-rs/crc32 0.1.4, sse4_crc32 ^6.0.1, crc ^3.8.0; Node.js version not stated |
| **Measured** | 2020-04-30 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Linux (glibc and musl), macOS, Windows, FreeBSD and Android, plus a wasm32-wasi build for browsers |
| **Install** | npm install @node-rs/crc32 |
| **Links** | [repository](https://github.com/napi-rs/node-rs) · [documentation](https://www.npmjs.com/package/@node-rs/crc32) · [benchmark](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/crc32/README.md) |

## Verdict

The README's 2020 numbers have it 1.4x faster than the sse4_crc32 C++ addon and 11x faster than JavaScript CRC-32C on 1 KB inputs, but Node.js now ships zlib.crc32() and zlib.crc32c() natively. The current benchmark script compares against node:zlib and publishes no results, so the advantage over today's default is unmeasured.

**Why tier C:** First-party numbers in the README with no hardware, OS or Node.js version, in a benchmark.js output format the committed script does not produce; the newer comparison with node:zlib has no published output.

## Use it when

- You support Node.js versions older than 20.15 or 22.2, which lack zlib.crc32()
- You need CRC-32C on Node.js before 26.14, which lacks zlib.crc32c()

## Skip it when

- You run a current Node.js: zlib.crc32() and zlib.crc32c() are built in and need no native dependency
- You haven't measured it against node:zlib on your inputs; the project publishes no such numbers

## How it is fast

crc32c uses the SSE4.2 crc32 instruction (or ARMv8 CRC) and crc32fast uses PCLMULQDQ folding, so each call is a short native loop over the Buffer with no copying. Pure-JavaScript CRC code does a table lookup per byte. Node.js's zlib.crc32() calls its bundled zlib's native crc32 in the same way, which is why the old comparison no longer describes the default.

## What it costs

- A native addon per platform for something current Node.js does natively

## Problems with the evidence

- The numbers date from April 2020 and record no hardware, OS or Node.js version
- The README's output format (sse4_crc32c_hw/sw rows, 16931844B input) matches sse4_crc32's own benchmark rather than the committed benchmark/crc32.js, so how the @node-rs rows were produced is unclear
- The README says the CRC-32C path comes from crc32fast, which implements CRC-32; CRC-32C comes from the crc32c crate
- The current benchmark imports crc32 from node:zlib but its results are not published

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Fastest `crc32` implement in `Node.js`
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/crc32/README.md)

> | @node-rs/crc32      │ 5,108,123 ops/sec │ 271 ops/sec          |
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/crc32/README.md)

> | sse4_crc32c_hw      │ 3,543,443 ops/sec │ 209 ops/sec          |
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/crc32/README.md)

> | sse4_crc32c_sw      │ 1,460,284 ops/sec │ 93.50 ops/sec        |
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/crc32/README.md)

> | js_crc32c           │ 464,681 ops/sec   │ 28.25 ops/sec        |
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/crc32/README.md)

> | js_crc32            │ 442,272 ops/sec   │ 22.12 ops/sec        |
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/crc32/README.md)

> @node-rs/crc32 for inputs 16931844B, avg 2066B x 271 ops/sec ±1.15% (85 runs sampled)
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/crc32/README.md)

> - **@node-rs/crc32** Hardware accelerated CRC-32C from [crc32fast](https://crates.io/crates/crc32fast)
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/crc32/README.md)

> "sse4_crc32": "^6.0.1"
>
> — [github.com/napi-rs/node-rs/blob/7e9be66bb158b641949f64473cbc0df8ca1…](https://github.com/napi-rs/node-rs/blob/7e9be66bb158b641949f64473cbc0df8ca13b837/packages/crc32/package.json)

> import { crc32 as crc32NodeZlib } from 'node:zlib'
>
> — [github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b6700…](https://github.com/napi-rs/node-rs/blob/c60e08c5fc4dbb4b264493a2c148f6b67004cbe2/packages/crc32/benchmark/crc32.ts)

> zlib.crc32(data[, value]) # Added in: v22.2.0, v20.15.0
>
> — [nodejs.org/api/zlib.html](https://nodejs.org/api/zlib.html)

> zlib.crc32c(data[, value]) # Added in: v26.14.0
>
> — [nodejs.org/api/zlib.html](https://nodejs.org/api/zlib.html)

</details>
