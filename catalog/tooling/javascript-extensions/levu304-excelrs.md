# excelrs (Rust port of exceljs for Node.js, calamine + quick-xml via napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (calamine reader, quick-xml writer) with napi-rs bindings and a TypeScript API` · `MIT OR Apache-2.0` · 🟢 active

> An exceljs-compatible XLSX library for Node.js on a Rust core, advertised as 10-100x faster than exceljs with no benchmark published.

| | |
|---|---|
| **Beats** | exceljs, the usual pure-JavaScript XLSX library for Node.js |
| **Claimed result** | README: '10–100× faster than exceljs for read/write' |
| **Workload** | None published |
| **Metric** | time |
| **Last commit** | 2026-10-07 |
| **Platforms** | Node.js with prebuilt napi binaries (glibc, musl, macOS, Windows, WASM fallback) |
| **Install** | npm install @levu304/excelrs |
| **Links** | [repository](https://github.com/levu304/excelrs) · [documentation](https://www.npmjs.com/package/@levu304/excelrs) · [benchmark](https://github.com/levu304/excelrs/blob/a86f6daaa018505f0cdee268eea2b449b2ab345e/README.md) |

## Verdict

The README's '10–100× faster than exceljs for read/write' has no measurement behind it: the repository contains no benchmark code, results, workloads or machine details, and its own architecture review lists 'Benchmarks' (Criterion + vitest bench) as planned work. A native calamine reader plausibly beats exceljs on large files, but the stated range is unsupported.

**Why tier D:** A bare range in the README with no published benchmark, code, workload or hardware.

## Skip it when

- You are choosing it for speed without measuring your own workbooks: no comparison with exceljs is published

## How it is fast

Reading goes through the calamine crate and writing through quick-xml in native code, instead of exceljs's JavaScript SAX parsing and object model; whether that wins once cells cross the napi boundary is unmeasured.

## What it costs

- Native addon (about 17 MB on darwin-arm64 per the project's notes)
- API mirrors exceljs but differs in places (images, column setters)

## Problems with the evidence

- No benchmark code or results in the repository
- Per-cell access crosses the napi boundary, which can erase native parsing gains for small or cell-by-cell workloads

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> **10–100× faster** than exceljs for read/write, with a **drop-in compatible API**.
>
> — [github.com/levu304/excelrs/blob/a86f6daaa018505f0cdee268eea2b449b2a…](https://github.com/levu304/excelrs/blob/a86f6daaa018505f0cdee268eea2b449b2ab345e/README.md)

> | Benchmarks | 2 days | Criterion + vitest bench |
>
> — [github.com/levu304/excelrs/blob/a86f6daaa018505f0cdee268eea2b449b2a…](https://github.com/levu304/excelrs/blob/a86f6daaa018505f0cdee268eea2b449b2ab345e/docs/architecture-review.md)

</details>
