# WolfXL (openpyxl-compatible Excel library with a Rust backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> An openpyxl-compatible XLSX reader, writer and in-place editor with a Rust engine, about 8-11x faster than openpyxl on large sheets but not on every workload.

| | |
|---|---|
| **Beats** | openpyxl 3.1.5 |
| **Claimed result** | Write 1.6M plain cells: 0.7449 s vs openpyxl 8.1507 s (pandas+openpyxl 10.6173 s, XlsxWriter 4.6574 s). Read 1.6M plain values: 0.475 s vs 5.386 s (11.3x); multi-sheet formula fixture 0.747 s vs 5.970 s (8.0x); fastexcel 0.466 s and 0.560 s. Headline: 6.7-12.0x faster than openpyxl. Sparse read-only styled workload: 0.840991 s vs openpyxl 0.294885 s (2.85x slower) |
| **Workload** | Writing and reading 1.6-million-cell workbooks (plain values, mixed types, unique strings, multi-sheet cached formulas) through each library's Python API, plus styled read and two-cell edit workloads in separate runs |
| **Metric** | median wall-clock time of 5 rounds after one warmup |
| **Hardware** | AMD EPYC 9655 (16 vCPUs); historical run on Apple M5 Pro |
| **OS** | Linux x86_64; historical run macOS 26.5.1 |
| **Toolchain** | Python 3.13.15; WolfXL 2.0.21 (writes) and 2.0.26 (reads); openpyxl 3.1.5, fastexcel 0.20.2 |
| **Measured** | 2026-10-29 |
| **Last commit** | 2026-11-11 |
| **Platforms** | CPython 3.11+ wheels |
| **Install** | pip install wolfxl |
| **Links** | [repository](https://github.com/SynthGL/wolfxl-oss) · [documentation](https://pypi.org/project/wolfxl/) · [benchmark](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/README.md#performance) |

## Verdict

On the committed ecosystem benchmark (AMD EPYC 9655, Python 3.13.15) WolfXL writes a 1.6-million-cell sheet in 0.74 s against 8.15 s for openpyxl and reads plain values in 0.475 s against 5.386 s (11.3x). The README also publishes its losses: a sparse read-only styled workload stays 2.85x slower than openpyxl, read-only specialists such as fastexcel read slightly faster, and DuckDB wrote the mixed-type file faster.

**Why tier A:** First-party but unusually complete: CPU, Python and library versions, median of five rounds after a warmup, raw JSON samples, fixture hashes and the harness command are committed, and regressions are reported alongside wins.

## Use it when

- An openpyxl script spends its time reading, writing or editing large workbooks and you want to change only the import
- Editing styled templates in place without losing charts, conditional formats or data validation

## Skip it when

- Read-only value extraction into DataFrames, where fastexcel, python-calamine or Polars are as fast or faster
- Sparse styled sheets in read-only mode, which the README measures as slower than openpyxl

## How it is fast

Workbook XML is parsed and serialized by a native Rust worksheet model, and bulk reads and writes cross into Python once per batch instead of building an openpyxl Cell object per value; modify mode patches the existing package rather than rebuilding it.

## What it costs

- Community edition lacks rendering and Excel-matched formula evaluation, which are commercial
- Native wheel rather than pure Python

## Problems with the evidence

- The headline 6.7-12.0x comes from a run of WolfXL 2.0.21; read figures are from 2.0.26, and the two runs must not be combined
- Different runs used different machines (EPYC Linux, GitHub-hosted Ubuntu, Apple M5 Pro)
- Bulk write APIs differ in shape from openpyxl's per-cell calls

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> WolfXL 2.0.21 measured 6.7-12.0x faster than openpyxl 3.1.5 on the committed read/write benchmark (small-file gains vary).
>
> — [github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865…](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/README.md)

> Five measured rounds follow one discarded warmup per engine and case on an AMD EPYC 9655, Linux, Python 3.13.15.
>
> — [github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865…](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/README.md)

> | WolfXL 2.0.26 | 0.475 s | 0.747 s | | openpyxl 3.1.5 | 5.386 s | 5.970 s | | fastexcel 0.20.2 | 0.466 s | 0.560 s |
>
> — [github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865…](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/README.md)

> Both fixtures contain 1.6 million cells.
>
> — [github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865…](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/README.md)

> WolfXL is 11.3x faster than openpyxl on plain values and 8.0x on formulas.
>
> — [github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865…](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/README.md)

> | Sparse 25,000 × 32, 7,816 stored values | 3.279210 | 0.840991 | 0.294885 | 3.899× |
>
> — [github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865…](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/README.md)

> Sparse elapsed time falls 74.4%, but remains **2.85× slower than openpyxl**.
>
> — [github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865…](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/README.md)

> | wolfxl | full read/write | 0.7449 | 2,148,061 | | openpyxl | full read/write | 8.1507 | 196,303 | | xlsxwriter | write-only | 4.6574 | 343,536 |
>
> — [github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865…](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/benchmarks/results/2026-10-27-ecosystem-full-linux-epyc.md)

> | pandas_openpyxl | DataFrame I/O, openpyxl engine | 10.6173 | 150,697 |
>
> — [github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865…](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/benchmarks/results/2026-10-27-ecosystem-full-linux-epyc.md)

> DuckDB wrote the mixed-type file faster than WolfXL.
>
> — [github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865…](https://github.com/SynthGL/wolfxl-oss/blob/cd640cf7817f7f03d358acd3a0046865c6706a13/README.md)

</details>
