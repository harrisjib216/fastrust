# @dimcher/neon-text-formatter (Neon CSV/TSV/PSV reader and converter, against pure-JavaScript parsers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Neon CSV/TSV/PSV addon that converts files about 10x faster than JS parsers but reads into arrays slower than uDSV, d3-dsv and papaparse.

| | |
|---|---|
| **Beats** | Pure-JavaScript CSV parsers in Node.js: uDSV, d3-dsv, papaparse and csv-parse |
| **Claimed result** | 2 million rows x 5 columns (113 MB): read into arrays 1.74 s vs uDSV 1.24 s, d3-dsv 1.46 s, papaparse 1.69 s, csv-parse 3.79 s; CSV to TSV convFile 0.26 s vs uDSV 2.46 s and d3-dsv 2.80 s. Conversion 9.5x to 10.8x faster, reading 0.71x of uDSV (derived from page data) |
| **Workload** | Reading, and converting to TSV, a 2-million-row, 5-column CSV with commas, doubled quotes and quoted cells, including the file read |
| **Metric** | wall-clock time, median of 3 runs after a warm-up |
| **Hardware** | Unnamed 12-core laptop |
| **Toolchain** | Neon; Node.js and rustc versions not stated |
| **Measured** | 2026-11-22 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Node.js 16+ addon (Neon) |
| **Install** | npm install @dimcher/neon-text-formatter |
| **Links** | [repository](https://github.com/dimcher/neon-text-formatter) · [documentation](https://www.npmjs.com/package/@dimcher/neon-text-formatter) · [benchmark](https://github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a6b2b826cfdf904d60/README.md) |

## Verdict

Only file-to-file conversion wins: convFile turned a 113 MB CSV into TSV in 0.26 s against 2.46 s for uDSV read-join-write and 2.80 s for d3-dsv, about 9.5x to 10.8x. Reading into JavaScript arrays, the common use, took 1.74 s, slower than uDSV (1.24 s), d3-dsv (1.46 s) and papaparse (1.69 s) and faster only than csv-parse (3.79 s). The README says this itself and attributes 78% of read time to building JavaScript strings.

**Why tier C:** First-party medians of 3 runs on an unnamed 12-core laptop; the benchmark script is not in the repository.

## Use it when

- You convert large delimited files between CSV, TSV and PSV in Node.js without touching the rows in JavaScript

## Skip it when

- You parse CSV into JavaScript arrays or objects: uDSV, d3-dsv and papaparse were faster
- You need streaming parsing of inputs larger than memory

## How it is fast

convFile keeps the data in Rust from read to write and splits large inputs across cores for writing, so no JavaScript strings are created. readArray has to materialise every cell as a V8 string inside arrays, which the README says is about 78% of the read time; that is why it does not beat the fastest JavaScript parsers.

## What it costs

- A native addon per platform instead of a dependency-free JavaScript parser

## Problems with the evidence

- One machine and one file shape, as the README says; no benchmark script published
- Conversion uses several threads against single-threaded JavaScript baselines
- A new project (0.2.0) with few users

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Where it helps most is converting: `convFile` is about 10 times faster than reading and writing with a pure-JS parser (see [Performance](#performance)).
>
> — [github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a…](https://github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a6b2b826cfdf904d60/README.md)

> Measured on a 12-core laptop, 2 million rows of 5 columns with commas, doubled quotes and quoted cells (113 MB), with the file read included. Each number is the median of 3 runs after a warm-up run.
>
> — [github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a…](https://github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a6b2b826cfdf904d60/README.md)

> | uDSV (pure JS) | 1.24 s | | d3-dsv (pure JS) | 1.46 s | | papaparse (pure JS) | 1.69 s | | **this addon, `readArray`** | **1.74 s** | | csv-parse (pure JS) | 3.79 s |
>
> — [github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a…](https://github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a6b2b826cfdf904d60/README.md)

> | **this addon, `convFile`** | **0.26 s** | | uDSV read + join and write | 2.46 s | | d3-dsv parse + `tsvFormatRows` | 2.80 s |
>
> — [github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a…](https://github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a6b2b826cfdf904d60/README.md)

> Plain reading is not faster than the best JS parsers. About 78% of a read goes to building JS strings and arrays, which every Node addon pays, and only about 14% to parsing in Rust.
>
> — [github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a…](https://github.com/dimcher/neon-text-formatter/blob/de62a1058072d3474fd413a6b2b826cfdf904d60/README.md)

</details>
