# ajv-napi (Ajv-compatible JSON Schema validator on the Rust jsonschema crate via napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Schema validation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Ajv's API on Rust's jsonschema crate: more spec-compliant, but 61% slower than Ajv on small payloads and only ~10% faster on large Buffer batches.

| | |
|---|---|
| **Beats** | Ajv (the standard JavaScript JSON Schema validator), timed as JSON.parse plus validate from a Buffer |
| **Claimed result** | Buffer validation, Apple M5, Node v26: simple schema (39 bytes) ~2.40M vs ~6.11M ops/sec (-61%); complex (489 bytes) ~730K vs ~799K (-9%); batch 100 items (~50KB) ~9.65K vs ~8.71K (+11%); 500 items +10% |
| **Workload** | Validating JSON payloads from 39 bytes to ~240 KB arriving as Buffers |
| **Metric** | operations per second |
| **Hardware** | Apple M5 |
| **OS** | macOS |
| **Toolchain** | Node.js v26; jsonschema crate 0.29.0 via napi-rs |
| **Last commit** | 2026-06-06 |
| **Platforms** | Prebuilt binaries for macOS (x64, arm64) and Windows (x64, arm64); Linux binaries temporarily unavailable |
| **Install** | npm install ajv-napi |
| **Links** | [repository](https://github.com/gauravsaini/ajv-napi) · [documentation](https://www.npmjs.com/package/ajv-napi) · [benchmark](https://github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf8facffd192/README.md) |

## Verdict

The README pitches a "high-performance drop-in replacement" for Ajv, but its own table shows near-parity at best. Validating straight from a Buffer is 61% slower than Ajv on a 39-byte payload (2.40M against 6.11M ops/sec) and 9% slower at 489 bytes. It wins by only 10-11% on 10-240 KB batches, and only because Ajv's side includes JSON.parse. On objects that are already parsed, the README itself recommends sticking with Ajv. The stronger claim is spec compliance: 2 failing Draft-7 tests against Ajv's 103.

**Why tier C:** First-party; benchmark.js is committed and the README names Node v26 and an Apple M5, but gives approximate figures with no run counts.

## Use it when

- You need stricter Draft 6/7 compliance than Ajv gives
- You validate large raw JSON bodies you would not otherwise parse

## Skip it when

- You want speed: Ajv is faster on small payloads and on parsed objects
- You deploy on Linux and need prebuilt binaries

## How it is fast

It parses and validates a raw Buffer in one native call (SIMD JSON parsing plus the jsonschema crate), so large payloads skip JSON.parse and V8 object allocation. Small payloads lose because the N-API call costs more than Ajv's JIT-compiled validator.

## What it costs

- Custom JS keywords and formats pay an FFI cost per call

## Problems with the evidence

- Approximate first-party figures
- Error objects lack Ajv's keyword and params fields

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> a high-performance **drop-in replacement** for [Ajv](https://github.com/ajv-validator/ajv).
>
> — [github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf…](https://github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf8facffd192/README.md)

> ### Buffer-to-Validation Pipeline (Node.js v26, Apple M5)
>
> — [github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf…](https://github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf8facffd192/README.md)

> | **Simple Schema** (39 bytes)               | ~2.40M ops/sec              | ~6.11M ops/sec              | -61% (V8 wins small payloads) | | **Complex Schema** (489 bytes)             | ~730K ops/sec               | ~799K ops/sec               | -9%        |
>
> — [github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf…](https://github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf8facffd192/README.md)

> | **Batch 100 items** (~50KB)                | ~9.65K ops/sec              | ~8.71K ops/sec              | **+11%**   | | **Large Batch 500 items** (~240KB)         | ~1.93K ops/sec              | ~1.75K ops/sec              | **+10%**   |
>
> — [github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf…](https://github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf8facffd192/README.md)

> | JSON Schema Draft-07    | ✅          | **#1 most compliant** (2 failing tests vs ajv's 103) |
>
> — [github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf…](https://github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf8facffd192/README.md)

> jsonschema = "0.29.0"
>
> — [github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf…](https://github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf8facffd192/Cargo.toml)

> "license": "MIT"
>
> — [github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf…](https://github.com/gauravsaini/ajv-napi/blob/e5d819bbd2648867eea03530ce0ebf8facffd192/package.json)

</details>
