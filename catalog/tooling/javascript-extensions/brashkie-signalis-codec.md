# signalis-codec (protobuf wire codec with a Rust core, for Node.js via NAPI-RS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust with NAPI-RS bindings and a TypeScript layer` · `Apache-2.0` · 🟢 active

> A Rust protobuf wire codec for Node.js that its own benchmarks show losing to protobuf.js on small messages and winning 1.3-2.7x only on lazy partial reads of messages over 1 KB.

| | |
|---|---|
| **Beats** | protobuf.js, the common pure-JavaScript Protocol Buffers library |
| **Claimed result** | README and CHANGELOG 0.4.0: large and sparse messages (>1 KB, reading a few fields) lazy 1.3×–2.7× faster than protobuf.js; small 1-4 field messages (~88 B): eager decode / protobuf.js is faster. |
| **Workload** | Encode and decode of the same protobuf messages with signalis-codec and protobuf.js, asserting byte-identical output, reporting ops/sec; partial reads of large messages via lazyIndex. |
| **Metric** | operations per second (relative) |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-19 |
| **Platforms** | Node.js 18+ on Linux x64 glibc, macOS x64/arm64, Windows x64 |
| **Install** | npm install @brashkie/signalis-codec |
| **Links** | [repository](https://github.com/brashkie/signalis-codec) · [benchmark](https://github.com/brashkie/signalis-codec/blob/91cd6800e66c8dc3b35aa0b3768c7140bb08c1f2/CHANGELOG.md) |

## Verdict

The project's own measurements say the Rust path does not win on the messages it targets: for small 1-4 field messages (about 88 B, typical chat and signalling) eager decoding or protobuf.js is faster. Its only stated win is the lazy index (a Rust pass that builds an offset table, then JavaScript decodes fields on demand), at 1.3x-2.7x over protobuf.js for messages over 1 KB when only a few fields are read. No ops/sec figures, hardware or Node version are published.

**Why tier D:** First-party ranges only; the benchmark script is in the repository but no raw results, hardware or versions are published.

## Use it when

- You route or filter large protobuf payloads by reading a few fields
- You want hardened decoding of untrusted protobuf input (depth limits, no unsafe Rust)

## Skip it when

- Your messages are small: protobuf.js or eager decoding is faster
- You need schema-aware decoding: this is a wire-level codec only

## How it is fast

lazyIndex scans the buffer once in Rust into a flat Uint32Array offset table that crosses the N-API boundary once; fields are then decoded on demand in JavaScript, so unread fields cost nothing and no per-field objects are allocated.

## What it costs

- Native addon with prebuilt binaries for four platforms only
- Wire-level API: type interpretation lives in your schema code

## Problems with the evidence

- No absolute numbers, hardware or Node version published
- The speedup applies to the lazy partial-read path, not full decoding

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> | Small (1–4 fields, ~88 B — typical chat/signalling) | eager decode / protobuf.js is faster | | Large & sparse (>1 KB, read a few of many fields) | **lazy: 1.3×–2.7× faster, zero GC churn** |
>
> — [github.com/brashkie/signalis-codec/blob/91cd6800e66c8dc3b35aa0b3768…](https://github.com/brashkie/signalis-codec/blob/91cd6800e66c8dc3b35aa0b3768c7140bb08c1f2/README.md)

> Benchmarked head-to-head against protobuf.js:  - **Large / sparse messages (>1KB, many fields, reading a few):** lazy wins   **1.3×–2.7×** and avoids GC churn — the more you skip, the bigger the win. - **Small WhatsApp-typical messages (1–4 fields):** eager decoding / protobuf.js   is faster; the fixed cost of building the index isn't amortized at that size.
>
> — [github.com/brashkie/signalis-codec/blob/91cd6800e66c8dc3b35aa0b3768…](https://github.com/brashkie/signalis-codec/blob/91cd6800e66c8dc3b35aa0b3768c7140bb08c1f2/CHANGELOG.md)

> for very small messages the NAPI boundary crossing means a tuned pure-JS decoder can be competitive. Run them on your own hardware — numbers vary by CPU.
>
> — [github.com/brashkie/signalis-codec/blob/91cd6800e66c8dc3b35aa0b3768…](https://github.com/brashkie/signalis-codec/blob/91cd6800e66c8dc3b35aa0b3768c7140bb08c1f2/README.md)

</details>
