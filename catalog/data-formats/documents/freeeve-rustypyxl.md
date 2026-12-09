# rustypyxl (Rust XLSX library with an openpyxl-compatible Python API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust XLSX reader and writer with an openpyxl-style API that streams large sheets out about 27x faster than openpyxl and reads them at python-calamine speed.

| | |
|---|---|
| **Beats** | openpyxl 3.1.5 (write_only and read-only modes) |
| **Claimed result** | Write 1M rows x 20 columns: WriteOnlyWorkbook ~4s vs openpyxl write_only ~112s (~27x); write_rows in memory ~29s (~4x). Read: 10k x 20 numeric 0.09s vs 0.73s, 100k x 20 numeric 1.02s vs 7.16s, 100k x 20 mixed 1.25s vs 11.9s (python-calamine 1.16s); summary 5-10x faster than openpyxl read-only |
| **Workload** | Writing a 1M x 20 mixed-type sheet, and reading 10k- and 100k-row sheets of numeric, string and mixed cells |
| **Metric** | minimum wall-clock time over several runs |
| **Hardware** | Apple Silicon (model not stated) |
| **OS** | macOS |
| **Toolchain** | openpyxl 3.1.5; release profile lto = true; pyo3 0.23 |
| **Last commit** | 2026-09-01 |
| **Platforms** | CPython 3.10+ abi3 wheels; also a Rust crate |
| **Install** | pip install rustypyxl |
| **Links** | [repository](https://github.com/freeeve/rustypyxl) · [documentation](https://pypi.org/project/rustypyxl/) · [benchmark](https://github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6b6b2e93/README.md) |

## Verdict

Streaming writes of a 1M x 20 sheet take about 4 s against 112 s for openpyxl's write_only mode, and reads are 7-10x faster than openpyxl and level with python-calamine; the README also reports the slower in-memory write path (about 4x) and higher read memory than calamine.

**Why tier C:** First-party; the scripts are in benchmarks/ and openpyxl's version is stated, but the hardware is only 'Apple Silicon' and there is no date or Python version.

## Use it when

- Exporting large data sets to .xlsx from Python
- You want openpyxl-like read/write in one library rather than python-calamine for reading plus another writer

## Skip it when

- Small workbooks where openpyxl is already fast enough
- Read-only workloads that are memory-bound: calamine used less memory in the README's own table

## How it is fast

Cells are serialized to sheet XML and zipped in Rust; the streaming WriteOnlyWorkbook writes rows straight to disk, and reads parse the XML in Rust and build Python values in bulk, instead of openpyxl creating a Python Cell object per value.

## What it costs

- A compiled wheel instead of pure Python
- Higher read memory than python-calamine at 10k rows (29 MB vs 9 MB)

## Problems with the evidence

- Minimum-of-runs timings on one unspecified Apple Silicon machine
- The write_rows path is only about 4x faster because every value crosses the Python/Rust boundary
- Not every openpyxl feature is implemented

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Apple Silicon, openpyxl 3.1.5. Times are the **minimum** wall-clock over several runs (the fastest run is the one least disturbed by other processes), measured on an otherwise-idle machine. Your results will vary with data and hardware.
>
> — [github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6…](https://github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6b6b2e93/README.md)

> | Method | Time | vs openpyxl | |--------|------|-------------| | rustypyxl `WriteOnlyWorkbook` (streaming) | ~4s | ~27x | | rustypyxl `write_rows` (build in memory, then save) | ~29s | ~4x | | openpyxl (`write_only`) | ~112s | — |
>
> — [github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6…](https://github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6b6b2e93/README.md)

> | Dataset | rustypyxl | calamine | openpyxl | |---------|-----------|----------|----------| | 10k × 20 (numeric) | 0.09s | 0.10s | 0.73s | | 10k × 20 (strings) | 0.11s | 0.11s | 1.55s | | 100k × 20 (numeric) | 1.02s | 1.01s | 7.16s | | 100k × 20 (mixed) | 1.25s | 1.16s | 11.9s |
>
> — [github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6…](https://github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6b6b2e93/README.md)

> reader, via python-calamine) are within noise of each other, both roughly 5-10x faster than openpyxl's read-only mode.
>
> — [github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6…](https://github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6b6b2e93/README.md)

> | 10k × 20 | 29 MB | 9 MB | 11 MB |
>
> — [github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6…](https://github.com/freeeve/rustypyxl/blob/d39fcc2bbf6cdac42b16b5159d4d552e6b6b2e93/README.md)

</details>
