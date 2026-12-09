# node-xlsxwriter (Neon binding of rust_xlsxwriter, against SheetJS xlsx)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `ISC` · 🟢 active

> A Neon binding of rust_xlsxwriter whose sync writer is slower than SheetJS in its own charts; only the async writer is ahead, by about 1.3-1.6x.

| | |
|---|---|
| **Beats** | SheetJS xlsx 0.18 (XLSX.write to a buffer), the most used pure-JavaScript spreadsheet writer |
| **Claimed result** | Three bar charts of ops/sec writing an xlsx buffer, SheetJS vs node-xlsxwriter sync vs async, at 100, 1000 and 10_000 rows x 7 columns; no numbers given as text |
| **Workload** | Serialising a prepared workbook of 100, 1,000 or 10,000 rows x 7 columns of faker data to an xlsx Buffer |
| **Metric** | operations per second (benchmarkify), charts only |
| **Hardware** | AMD Ryzen 7 5800X (8 cores, 16 threads), 16 GB |
| **OS** | Linux 5.15 (WSL2) |
| **Toolchain** | Node.js 20.12.2 (V8 11.3); rust_xlsxwriter 0.64.2 via Neon 1; xlsx ^0.18.5 |
| **Measured** | 2024-05-10 |
| **Last commit** | 2026-10-01 |
| **Platforms** | Node.js addon (Neon) with downloaded prebuilt binaries |
| **Install** | npm install node-xlsxwriter |
| **Links** | [repository](https://github.com/VictorRibeiroLima/node-xlsxwriter) · [documentation](https://www.npmjs.com/package/node-xlsxwriter) · [benchmark](https://github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f006149794b87ef1ca024a5f5c/README.md) |

## Verdict

The README's three charts (100, 1,000 and 10,000 rows of 7 columns) show the synchronous saveToBufferSync at roughly 0.5x to 0.65x of SheetJS's ops/sec, and only the async saveToBuffer ahead, by roughly 1.3x to 1.6x as read from the bars. The numbers exist only as chart images and time serialising an already-built workbook, not building it from data.

**Why tier D:** Benchmark scripts and machine are published, but the results are only bar-chart images.

## Use it when

- You generate large spreadsheets on a Node.js server and need the write off the event loop

## Skip it when

- You need reading, formulas round-tripping or browser support: SheetJS covers those
- You call the synchronous API: it was slower than SheetJS

## How it is fast

rust_xlsxwriter writes the worksheet XML and zips it natively; the async API runs that on a worker thread so the event loop is not blocked. Cell data still has to be converted from JavaScript values, which the author names as the main remaining cost.

## What it costs

- Write-only, with a subset of rust_xlsxwriter's features exposed

## Problems with the evidence

- Numbers only in chart images
- Times serialisation of a prepared workbook, not data conversion
- Run under WSL2

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> - Linux 5.15.146.1-microsoft-standard-WSL2 x64 - Node.JS: 20.12.2
>
> — [github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f00…](https://github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f006149794b87ef1ca024a5f5c/README.md)

> - CPU: AMD Ryzen 7 5800X 8-Core Processor × 16
>
> — [github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f00…](https://github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f006149794b87ef1ca024a5f5c/README.md)

> 10_000 rows x 7 columns: !alt text
>
> — [github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f00…](https://github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f006149794b87ef1ca024a5f5c/README.md)

> 1000 rows x 7 columns: !alt text
>
> — [github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f00…](https://github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f006149794b87ef1ca024a5f5c/README.md)

> 100 rows x 7 columns: !alt text
>
> — [github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f00…](https://github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f006149794b87ef1ca024a5f5c/README.md)

> .add('node-xlsxwritter (sync)', () => {     t.nodeXlsxwritter.saveToBufferSync();   })
>
> — [github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f00…](https://github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f006149794b87ef1ca024a5f5c/benchmark/bench_10_000.js)

> There are a lot of room for improvement, on the performance too,especially on the serialization of the data
>
> — [github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f00…](https://github.com/VictorRibeiroLima/node-xlsxwriter/blob/a5abc1424b6436f006149794b87ef1ca024a5f5c/README.md)

</details>
