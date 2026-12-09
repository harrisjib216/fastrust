# Hypaxel (streaming XLSX writer and reader for Node.js and browsers, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (napi-rs for Node.js, WebAssembly for browsers), with TypeScript API` · `Apache-2.0` · 🟢 active

> Constant-memory XLSX writer and reader in Rust for Node and browsers: about 6x faster writes and 8x faster reads than ExcelJS's streaming API.

| | |
|---|---|
| **Beats** | ExcelJS 4.4.0 (streaming writer/reader and in-memory workbook) and SheetJS 0.20.3, the usual JavaScript xlsx libraries |
| **Claimed result** | Write 100k rows: 130 ms vs ExcelJS streaming writer 811 ms and in-memory workbook 3,830 ms; 1M rows 1.19 s vs 7.63 s. Read 100k rows: 163 ms vs ExcelJS streaming reader 1,297 ms and SheetJS 2,160 ms; 1M rows 1.57 s vs 13.05 s. Chrome, 100k rows: 145 ms vs SheetJS 1,653 ms and ExcelJS 2,816 ms (about 6.2x write and 8.0x read vs ExcelJS streaming, 11.4x vs SheetJS in Chrome; ratios derived from page data) |
| **Workload** | Writing and reading 10 columns per row (five numbers, three strings, a Date and a boolean) at 100k and 1M rows in Node.js, and building an XLSX Blob in headless Chrome |
| **Metric** | time and peak RSS |
| **Hardware** | Apple M1 Max |
| **OS** | macOS 26.6 |
| **Toolchain** | Node.js 22.23.2; Chrome 158.0.8127.36; hypaxel 0.5 (Rust via napi-rs, WebAssembly build for browsers) |
| **Last commit** | 2026-12-05 |
| **Platforms** | Node.js 22+; browsers via WebAssembly (Chrome/Edge 96+, Firefox 79+, Safari 15+); also Python, .NET, Go, Java and PHP bindings |
| **Install** | npm install hypaxel |
| **Links** | [repository](https://github.com/vensas/hypaxel) · [documentation](https://hypaxel.libs.vensas.de) · [benchmark](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md) |

## Verdict

Writing 100,000 rows x 10 columns took 130 ms against 811 ms for ExcelJS's streaming writer and 3,830 ms for an in-memory ExcelJS workbook; reading took 163 ms against 1,297 ms for ExcelJS's streaming reader, and 1M-row runs keep the same ratios with lower peak memory. In Chrome the WebAssembly build wrote 100k rows in 145 ms against 1,653 ms for SheetJS. Single runs, but the gaps are far larger than run-to-run noise.

**Why tier A:** First-party, but the benchmark scripts are in the repository and the machine, OS, Node.js, Chrome and competitor versions are stated; each case runs in its own process.

## Use it when

- Web services exporting or importing large spreadsheets
- Generating xlsx client-side in the browser

## Skip it when

- You need to edit existing workbooks or rich formatting ExcelJS offers
- Files that will be read by ExcelJS, unless cellReferences: true is set

## How it is fast

Rows are encoded to sheet XML and deflated in Rust as they arrive, without building a JavaScript object per cell; the reader streams rows in batches with memory bounded by the shared-string table.

## What it costs

- Native or WebAssembly binary instead of pure JavaScript

## Problems with the evidence

- First-party, single runs on one machine
- Benchmark date not stated

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Measured on an Apple M1 Max (macOS 26.6) with Node.js 22.23.2 against ExcelJS 4.4.0.
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> Writing 10 columns per row: five numbers, three strings (one unique per row), a `Date` and a boolean.
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> | Case | 100k rows | Peak RSS | 1M rows | Peak RSS |
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> | Hypaxel, arrays, streamed | 130 ms | 84 MB | 1.19 s | 101 MB |
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> | ExcelJS, streaming writer | 811 ms | 170 MB | 7.63 s | 604 MB |
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> | ExcelJS, in-memory workbook | 3,830 ms | 1,300 MB | not run | not run |
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> | Hypaxel, rows, sync | 163 ms | 108 MB | 1.57 s | 148 MB |
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> | ExcelJS, streaming reader | 1,297 ms | 275 MB | 13.05 s | 595 MB |
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> | SheetJS, read and sheet_to_json | 2,160 ms | 440 MB | not run | not run |
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> Measured on an Apple M1 Max (macOS 26.6) with Chrome 158.0.8127.36, SheetJS 0.20.3 and ExcelJS 4.4.0.
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> | Hypaxel (WebAssembly) | 145 ms | 5.0 MB | 455 ms | 15.2 MB |
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> | SheetJS | 1,653 ms | 15.1 MB | 6,502 ms | 45.5 MB |
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> | ExcelJS | 2,816 ms | 5.8 MB | 8,775 ms | 17.5 MB |
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

> These are single runs, so treat small differences as noise.
>
> — [github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c01…](https://github.com/vensas/hypaxel/blob/114824c5907879f5c77aba237d003d579c016dbc/node/README.md)

</details>
