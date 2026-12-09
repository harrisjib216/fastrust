# @toeverything/file-type (napi-rs binding of the file-format crate, against the file-type package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> AFFiNE's Rust file-type sniffer for Node and browsers, 2.3x faster than file-type on one JPEG, partly because it is synchronous.

| | |
|---|---|
| **Beats** | file-type 19 (Sindre Sorhus's magic-number detector, fileTypeFromBuffer) |
| **Claimed result** | One JPEG buffer: @toeverything/file-type 1,554,666 ops/sec (643.2 ns) vs file-type 664,314 ops/sec (1505.3 ns), 2.3x (ratio derived from page data) |
| **Workload** | Detecting the type of one in-memory sample.jpg buffer: new FileType(buf).extension() versus await fileTypeFromBuffer(buf) |
| **Metric** | operations per second and mean time (tinybench) |
| **Toolchain** | file-format 0.24 via napi-rs 2, LTO, codegen-units=1, mimalloc; file-type ^19.0.0; Node.js version not stated |
| **Measured** | 2024-04-24 |
| **Last commit** | 2024-04-24 |
| **Platforms** | Node.js addon (napi-rs) for 13 native targets plus wasm32-wasi for browsers |
| **Install** | npm install @toeverything/file-type |
| **Links** | [repository](https://github.com/toeverything/file-type) · [documentation](https://www.npmjs.com/package/@toeverything/file-type) · [benchmark](https://github.com/toeverything/file-type/blob/c37bee7dda36f19bf1ada75b511896b4b86a59d4/README.md) |

## Verdict

1,554,666 against 664,314 operations per second (2.3x) detecting one sample JPEG. The binding is called synchronously while fileTypeFromBuffer is awaited, so the gap includes a promise per call, and a JPEG is recognised from its first bytes; formats that file-type has to probe deeper (ZIP-based office files, for example) are not measured.

**Why tier C:** First-party tinybench run with the script in the repository; no hardware, OS or Node.js version, one input file.

## Use it when

- You sniff the type of many in-memory buffers and a synchronous API suits you

## Skip it when

- You need file-type's stream and tokenizer APIs or its exact detection results

## How it is fast

The file-format crate matches magic-number signatures in compiled code in one synchronous Node-API call. file-type's fileTypeFromBuffer wraps the buffer in a tokenizer and walks its checks through async reads, so each call pays at least one promise resolution.

## What it costs

- Detection follows the file-format crate's signature list, which differs from file-type's

## Problems with the evidence

- One JPEG input; formats needing deeper inspection not measured
- Sync call against an awaited async call
- Version 0.0.2, no commits since April 2024

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> │ 0       │ '@toeverything/file-type' │ '1,554,666' │ 643.2246344556239  │ '±2.01%' │ 777334  │ │ 1       │ 'file-type'               │ '664,314'   │ 1505.3104426207442 │ '±0.38%' │ 332158  │
>
> — [github.com/toeverything/file-type/blob/c37bee7dda36f19bf1ada75b5118…](https://github.com/toeverything/file-type/blob/c37bee7dda36f19bf1ada75b511896b4b86a59d4/README.md)

> b.add('@toeverything/file-type', () => {   const ft = new FileType(FIXTURE)   ft.extension() }).add('file-type', async () => {   await fileTypeFromBuffer(FIXTURE) })
>
> — [github.com/toeverything/file-type/blob/c37bee7dda36f19bf1ada75b5118…](https://github.com/toeverything/file-type/blob/c37bee7dda36f19bf1ada75b511896b4b86a59d4/benchmark/bench.ts)

> "file-type": "^19.0.0",
>
> — [github.com/toeverything/file-type/blob/c37bee7dda36f19bf1ada75b5118…](https://github.com/toeverything/file-type/blob/c37bee7dda36f19bf1ada75b511896b4b86a59d4/package.json)

> file-format = { version = "0.24", features = ["reader"] }
>
> — [github.com/toeverything/file-type/blob/c37bee7dda36f19bf1ada75b5118…](https://github.com/toeverything/file-type/blob/c37bee7dda36f19bf1ada75b511896b4b86a59d4/Cargo.toml)

</details>
