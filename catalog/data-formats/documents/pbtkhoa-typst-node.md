# typst-node (in-memory Typst compiler for Node.js via napi-rs, for PDF/SVG/PNG generation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Typst compiled in-process from Node: invoice PDFs in 12-60 ms, 12-17x faster than a warm Puppeteer page, if you can write your templates in Typst.

| | |
|---|---|
| **Beats** | Puppeteer driving headless Chromium (setContent + page.pdf, the usual way Node services turn HTML templates into PDFs); PDFKit is also measured |
| **Claimed result** | Apple M2: 1-page receipt 12.28 ms (P99) vs Puppeteer ~210 ms and PDFKit ~34 ms; 3-page invoice 17.24 ms vs ~260 ms; 20-page report 58.60 ms vs ~750 ms; README headline 10–15× faster than Chromium/Puppeteer, >220 req/s on 8 cores |
| **Workload** | Rendering receipt, invoice and 20-page report templates with JSON inputs to PDF |
| **Metric** | latency per document (P99 for typst-node); throughput under concurrency |
| **Hardware** | Apple M2 (8 cores) |
| **OS** | macOS |
| **Toolchain** | Node.js v26.13; typst 0.14 via napi-rs |
| **Last commit** | 2026-11-22 |
| **Platforms** | Prebuilt napi-rs binaries for macOS, Linux (glibc and musl, x64 and arm64) and Windows x64 |
| **Install** | npm install typst-node |
| **Links** | [repository](https://github.com/pbtkhoa/typst-node) · [documentation](https://www.npmjs.com/package/typst-node) · [benchmark](https://github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a874b5f18/README.md) |

## Verdict

The table supports the 10-15x headline against Puppeteer, even with a warm, reused browser page: 1-page receipt 12.28 ms against ~210 ms (17x), 20-page report 58.60 ms against ~750 ms (12.8x, derived from page data). Against PDFKit, a pure-JS PDF generator, the gap is only about 3x. The weaknesses are in the reporting. typst-node's figures are P99 while the competitors' are rounded "~" values with no statistic named, and the concurrency table (224 req/s at 4.45 ms average) sits oddly beside the "~11ms P50" headline. Moving from HTML templates to Typst markup is also a rewrite, not a drop-in swap.

**Why tier C:** Benchmark scripts for all three tools are committed and the machine (Apple M2, 8 cores, Node v26.13) is stated, but competitor numbers are approximate, percentiles are mixed and no raw output is published. First-party.

## Use it when

- You generate invoices, receipts or reports server-side and Chromium start-up, memory or latency hurts
- You run in Lambda or containers where shipping Chromium is painful

## Skip it when

- Your templates are HTML/CSS you cannot rewrite in Typst
- You need full web rendering (JS charts, arbitrary CSS)

## How it is fast

Typst typesets and writes PDF directly in Rust, with no browser engine, DOM layout or IPC to a Chromium process. Parsed templates are cached and compiles run on libuv worker threads.

## What it costs

- Templates must be rewritten in Typst markup
- A native addon per platform

## Problems with the evidence

- Competitor numbers are rounded and their statistic is not named
- Mixed P50/P99 and average figures
- First-party, one machine

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - ⚡ **Fast:** ~11ms P50 latency for invoices, >220 req/s on 8 cores (10–15× faster than Chromium/Puppeteer).
>
> — [github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a…](https://github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a874b5f18/README.md)

> Tested on Apple M2 (8 cores, Node.js v26.13):
>
> — [github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a…](https://github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a874b5f18/README.md)

> | 1-page Receipt | **12.28 ms**     | ~34 ms  | ~210 ms              | | 3-page Invoice | **17.24 ms**     | ~48 ms  | ~260 ms              | | 20-page Report | **58.60 ms**     | ~180 ms | ~750 ms              |
>
> — [github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a…](https://github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a874b5f18/README.md)

> | Scenario       | typst-node (P99) | PDFKit  | Puppeteer (Chromium) |
>
> — [github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a…](https://github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a874b5f18/README.md)

> | 50 requests  | 224.7 req/s     | 4.45 ms     | **0.79 ms**    |
>
> — [github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a…](https://github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a874b5f18/README.md)

> const pdf = await this.page.pdf({ format: 'A4' })
>
> — [github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a…](https://github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a874b5f18/benchmark/competitors.ts)

> typst = "0.14"
>
> — [github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a…](https://github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a874b5f18/Cargo.toml)

> "license": "MIT"
>
> — [github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a…](https://github.com/pbtkhoa/typst-node/blob/0684dad0dd8fe1ff764c6f60a4f9de4a874b5f18/package.json)

</details>
