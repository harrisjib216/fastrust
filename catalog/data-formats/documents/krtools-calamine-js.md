# @krllc/calamine-wasm (Rust calamine xlsx reader compiled to WebAssembly, with a streaming worker client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> calamine in wasm for reading big xlsx files from JS: about 2.5x faster and 5x less memory than SheetJS on one 96 MB workbook.

| | |
|---|---|
| **Beats** | SheetJS xlsx 0.20.3 (read + sheet_to_json), the standard JavaScript spreadsheet reader |
| **Claimed result** | 96 MB xlsx, 1.02M rows: worker client 8.0 s / 586 MB and same-thread readSheetStream 6.9 s / 539 MB vs SheetJS read + sheet_to_json 18.3 s / 2,980 MB |
| **Workload** | Reading a 96 MB xlsx (1.02M rows, one mostly-unique text column) to JSON rows in a fresh process |
| **Metric** | wall time and peak RSS |
| **Toolchain** | calamine compiled to wasm; SheetJS xlsx 0.20.3; Node version not stated |
| **Last commit** | 2026-07-15 |
| **Platforms** | WebAssembly for Node.js and browsers (worker-first client); optional NAPI addon for the current platform only |
| **Install** | npm install @krllc/calamine-wasm |
| **Links** | [repository](https://github.com/krtools/calamine-js) · [documentation](https://www.npmjs.com/package/@krllc/calamine-wasm) · [benchmark](https://github.com/krtools/calamine-js/blob/e493a50e4027481095031378321ce9b05d206675/packages/calamine-wasm/README.md) |

## Verdict

One measurement, but a meaningful one. On a 96 MB xlsx with 1.02M rows and a huge shared-strings table, the streamed wasm reader takes 6.9-8.0 s against SheetJS's 18.3 s, about 2.3-2.7x (derived from page data). Peak RSS is 539-586 MB against 2,980 MB, about 5x less. The memory saving is the bigger win: calamine streams cells instead of building the whole sheet as JS objects. No hardware is stated, and the comparison harness lives in a separate repository.

**Why tier C:** First-party single workload in the package README; no hardware or Node version; the comparative harness ("excelperf") is a separate repository not linked to a commit.

## Use it when

- You read large xlsx exports in Node or the browser and SheetJS runs out of memory

## Skip it when

- You need to write or edit spreadsheets: it is a reader
- Your files are small, where SheetJS's simplicity wins

## How it is fast

calamine's Rust cell reader decodes the zip and XML without materializing the sheet, and rows reach JS in streamed batches from a worker. SheetJS builds the whole workbook as JS objects and then converts it again with sheet_to_json.

## What it costs

- Async worker-based API
- Native addon has no prebuild matrix yet

## Problems with the evidence

- One workload, no hardware stated
- Benchmark harness in a separate repository
- The whole file must still be in memory (xlsx central directory is at the end)

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Measured on a 96 MB xlsx (1.02M rows, one mostly-unique text column, i.e. a huge sharedStrings table), fresh process, vs SheetJS `xlsx` 0.20.3:
>
> — [github.com/krtools/calamine-js/blob/e493a50e4027481095031378321ce9b…](https://github.com/krtools/calamine-js/blob/e493a50e4027481095031378321ce9b05d206675/packages/calamine-wasm/README.md)

> | client (worker + streamed batches) | 8.0 s | 586 MB | | raw `readSheetStream`, same thread | 6.9 s | 539 MB | | SheetJS read + sheet_to_json | 18.3 s | 2,980 MB |
>
> — [github.com/krtools/calamine-js/blob/e493a50e4027481095031378321ce9b…](https://github.com/krtools/calamine-js/blob/e493a50e4027481095031378321ce9b05d206675/packages/calamine-wasm/README.md)

> The comparative benchmark harness (vs SheetJS, 1 MB–100 MB corpora) lives in a separate repo (`excelperf`)
>
> — [github.com/krtools/calamine-js/blob/e493a50e4027481095031378321ce9b…](https://github.com/krtools/calamine-js/blob/e493a50e4027481095031378321ce9b05d206675/README.md)

> "license": "MIT"
>
> — [github.com/krtools/calamine-js/blob/e493a50e4027481095031378321ce9b…](https://github.com/krtools/calamine-js/blob/e493a50e4027481095031378321ce9b05d206675/packages/calamine-wasm/package.json)

</details>
