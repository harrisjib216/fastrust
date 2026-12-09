# @fengmk2/iconv (encoding_rs charset conversion for Node.js via napi-rs, against iconv-lite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> encoding_rs charset conversion for Node.js: ~9x faster than iconv-lite on long single-byte text, but 20-68x slower encoding GBK/Big5 and slower on short strings.

| | |
|---|---|
| **Beats** | iconv-lite (the pure-JS charset converter most npm packages use), with the node-iconv C binding also measured |
| **Claimed result** | Windows-1251 long string: 9.3x faster encode and 9.4x faster decode than iconv-lite (193,253 vs 20,685 and 285,551 vs 30,426 ops/sec); but GBK long encode 217 vs 14,744 ops/sec and Big5 long encode 277 vs 5,650 ops/sec, with iconv-lite also ahead on all short-string encodes |
| **Workload** | Encoding and decoding short and long sample strings in Windows-1251, GBK, UTF-8 and Big5 |
| **Metric** | operations per second (bench-node) |
| **Hardware** | Apple M4 Max |
| **OS** | macOS (darwin 24.4.0) |
| **Toolchain** | Node.js v22.18.0, bench-node ^0.13.0 with V8NeverOptimizePlugin; encoding_rs 0.8 via napi 3, release LTO; iconv-lite ^0.7.0 |
| **Measured** | 2025-08-24 |
| **Last commit** | 2025-12-07 |
| **Platforms** | Prebuilt napi-rs binaries for Windows (x64, x86, arm64), macOS (x64, arm64), Linux (glibc and musl, x64 and arm64, armv7), Android and FreeBSD |
| **Install** | npm i @fengmk2/iconv |
| **Links** | [repository](https://github.com/fengmk2/iconv) · [documentation](https://www.npmjs.com/package/@fengmk2/iconv) · [benchmark](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md) |

## Verdict

The README says 'Significantly faster than iconv-lite', but its own bench-node output only supports that for long single-byte text (Windows-1251 long encode 193,253 vs 20,685 ops/sec, decode 285,551 vs 30,426, about 9.3x); iconv-lite wins every short-string encode (Windows-1251 7,288,284 vs 2,658,913) and is far faster encoding CJK (GBK long 14,744 vs 217 ops/sec, about 68x; Big5 long 5,650 vs 277, about 20x; ratios derived from page data).

**Why tier C:** First-party bench-node output with hardware and Node.js version stated and the benchmark script in the repo, but run with V8NeverOptimizePlugin (which keeps V8 from optimizing the measured JS), no repeat runs or variance beyond min..max, and single sample texts.

## Use it when

- You decode or encode large buffers in single-byte legacy encodings such as Windows-1251
- You want WHATWG Encoding Standard behaviour for decoding

## Skip it when

- You encode to GBK or Big5, where the README's own numbers have iconv-lite 20-68x faster
- Your strings are short: iconv-lite is faster on every short encode measured
- Your data is UTF-8, where Node's built-in decoder was faster on short input

## How it is fast

It hands whole buffers to Rust's encoding_rs, whose SIMD fast paths make long single-byte and ASCII-heavy conversions cheap; the napi call overhead dominates short strings, and encoding_rs's CJK encoders are built for compactness, not speed.

## What it costs

- A native addon per platform
- Encoding coverage follows the WHATWG standard, not iconv-lite's longer list

## Problems with the evidence

- Run with V8NeverOptimizePlugin, which handicaps the JavaScript libraries
- One machine, one sample text per case
- Version 0.0.x

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-09</summary>

> Significantly faster than iconv-lite with support for streaming and extensive charset compatibility.
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

>   Node.js: v22.18.0   OS: darwin 24.4.0   CPU: Apple M4 Max
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> Plugins enabled: V8NeverOptimizePlugin
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> iconv-lite                                    7,288,284 ops/sec (12 runs sampled)
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> iconv-rust                                    2,658,913 ops/sec (12 runs sampled)
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> iconv-lite                                    20,685 ops/sec (9 runs sampled)
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> iconv-rust                                    193,253 ops/sec (10 runs sampled)
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> iconv-lite                                    30,426 ops/sec (14817 runs sampled)
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> iconv-rust                                    285,551 ops/sec (139748 runs sampled)
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> iconv-lite                                    14,744 ops/sec (12 runs sampled)
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> iconv-rust                                    217 ops/sec (11 runs sampled)
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> iconv-lite                                    5,650 ops/sec (11 runs sampled)
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> iconv-rust                                    277 ops/sec (11 runs sampled)
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

>   - **9.4x faster** than iconv-lite for Windows-1251 long string decoding
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

>   - **9.3x faster** than iconv-lite for Windows-1251 long string encoding
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> While iconv-lite generally leads in encoding operations
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/README.md)

> "iconv-lite": "^0.7.0",
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/package.json)

> "bench-node": "^0.13.0",
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/package.json)

> encoding_rs = "0.8"
>
> — [github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f…](https://github.com/fengmk2/iconv/blob/4fa3dac2b2546f480992b1172bfb060bd0d8f3f1/Cargo.toml)

</details>
