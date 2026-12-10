# calamine (Excel and OpenDocument spreadsheet reader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust reader for xlsx, xlsb, xls and ods files; read a 41-million-cell sheet 9.4x faster than openpyxl and 1.75x faster than Go's excelize.

| | |
|---|---|
| **Beats** | openpyxl 3.0.10 in read-only mode (Python); also excelize v2.8.0 (Go) and ClosedXML 0.102.1 (C#) |
| **Claimed result** | calamine is 1.75x faster than excelize, 7.05x faster than ClosedXML, and 9.43x faster than openpyxl. Hyperfine means: calamine 0.22.1 25.278 s, excelize v2.8.0 44.254 s, ClosedXML 0.102.1 178.343 s, openpyxl 3.0.10 238.554 s. Throughput: 1,122,279 vs 633,998, 157,320 and 117,612 cells per second over 28,056,975 non-empty cells |
| **Workload** | Open a 186 MB xlsx file (a 1-million-row sample of NYC 311 service requests, 41 columns, 28 million non-empty cells), load the one worksheet and iterate over every row without using the values; openpyxl in read_only mode, excelize with its row iterator, ClosedXML loading the workbook. |
| **Metric** | time (whole process, wall clock); cells per second |
| **Hardware** | AMD Ryzen 9 5900X @ 4.0GHz |
| **OS** | Windows 11 |
| **Toolchain** | calamine 0.22.1 and ClosedXML 0.102.1 built in release mode; excelize v2.8.0; openpyxl 3.0.10; rustc, Go, .NET and Python versions not stated; hyperfine --warmup 3, 10 runs |
| **Measured** | 2023-10-21 |
| **Last commit** | 2026-12-07 |
| **Platforms** | All Rust targets |
| **Install** | cargo add calamine |
| **Links** | [repository](https://github.com/tafia/calamine) · [documentation](https://docs.rs/calamine) · [benchmark](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md) |

## Verdict

In a hyperfine run published in calamine's README, reading every row of a 1,000,001-row by 41-column xlsx file took 25.278 s with calamine 0.22.1 against 238.554 s with openpyxl in read-only mode (9.43x), 178.343 s with ClosedXML (7.05x) and 44.254 s with excelize (1.75x). The workload, programs and machine are stated, but the run is from October 2023 and calamine is now at 0.40.0.

**Why tier B:** Besides the calamine README's hyperfine run, an independent January 2024 benchmark by Haki Benita, with published code and library versions, found calamine (through python-calamine) the fastest Excel reader tested, about 6.9x faster than read-only openpyxl on a 500K-row file; hardware for that run is not stated.

## Use it when

- Importing data from Excel or LibreOffice files into a Rust program or data pipeline
- Large sheets where openpyxl's per-cell Python objects make reading take minutes

## Skip it when

- You need to write or modify workbooks: calamine only reads (use rust_xlsxwriter or umya-spreadsheet)
- You need full cell formatting from xls, xlsb or ods files: style reading is limited to xlsx
- Memory is tight on very large sheets: worksheet_range loads the whole sheet into memory before you iterate

## How it is fast

calamine is read-only: it streams the worksheet XML out of the zip with quick-xml and decodes cells straight into a typed Range (a dense Vec of Data values) without building a document model or keeping styles, formulas and formatting unless asked. Shared strings are read once into a Vec and cells refer to them by index.

## What it costs

- The default worksheet_range API holds the whole sheet in memory; streaming readers exist but are lower level
- Read-only, with limited formatting support outside xlsx

## Problems with the evidence

- One run on one machine with one file, from calamine 0.22.1 in October 2023; calamine is now at 0.40.0 and the other libraries have also changed
- The README run is by a calamine contributor
- The programs do different amounts of work: excelize spilled the unzipped XML to a temporary file (1.5 GB read from disk) to save memory, and ClosedXML builds a full workbook model, so the comparison is of each library's natural read path rather than of identical work
- The memory, disk and CPU comparisons are published only as charts
- Independently, Haki Benita (a Python developer with no stake in any of the libraries) timed reading a 25 MB, 500K-row xlsx into Python dicts in January 2024: python-calamine 0.1.7 (calamine 0.22.1) took 3.58 s against 24.79 s for openpyxl 3.1.2 in read-only mode and 32.98 s for pandas 2.1.3, about 6.9x faster than read-only openpyxl (derived from page data), with the Python binding loading the whole sheet into memory.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-10</summary>

> The benchmarking was done using [`hyperfine`](https://github.com/sharkdp/hyperfine) with `--warmup 3` on an `AMD RYZEN 9 5900X @ 4.0GHz` running `Windows 11`. Both `calamine` and `ClosedXML` were built in release mode.
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md)

> 0.22.1 calamine.exe   Time (mean ± σ):     25.278 s ±  0.424 s    [User: 24.852 s, System: 0.470 s]
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md)

> v2.8.0 excelize.exe   Time (mean ± σ):     44.254 s ±  0.574 s    [User: 46.071 s, System: 7.754 s]
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md)

> 0.102.1 closedxml.exe   Time (mean ± σ):     178.343 s ±  3.673 s    [User: 177.442 s, System: 2.612 s]
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md)

> 3.0.10 openpyxl.py   Time (mean ± σ):     238.554 s ±  1.062 s    [User: 238.016 s, System: 0.661 s]
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md)

> `calamine` is 1.75x faster than `excelize`, 7.05x faster than `ClosedXML`, and 9.43x faster than `openpyxl`.
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md)

> The spreadsheet has a range of 1,000,001 rows and 41 columns, for a total of 41,000,041 cells in the range. Of those, 28,056,975 cells had values.
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md)

> - `calamine` =>  1,122,279 cells per second - `excelize` => 633,998 cells per second - `ClosedXML` => 157,320 cells per second - `openpyxl` => 117,612 cells per second
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md)

> wb = load_workbook(     filename=r'NYC_311_SR_2010-2020-sample-1M.xlsx', read_only=True)
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md)

> - `excelize` => `1.5GB`.
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/README.md)

> version = "0.40.0"
>
> — [github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53…](https://github.com/tafia/calamine/blob/89850f232f0128fb886dc82201f9bb2c7c53dfbf/Cargo.toml)

> We start by creating a 25MB Excel file containing 500K rows with various column types
>
> — [hakibenita.com/fast-excel-python](https://hakibenita.com/fast-excel-python)

> Openpyxl (readonly) 24.79 Yes 3.1.2
>
> — [hakibenita.com/fast-excel-python](https://hakibenita.com/fast-excel-python)

> Calamine (python-calamine) 3.58 Yes 0.22.1 (0.1.7)
>
> — [hakibenita.com/fast-excel-python](https://hakibenita.com/fast-excel-python)

> Using python-calamine we processed the entire file in just 3.5s - the fastest so far!
>
> — [hakibenita.com/fast-excel-python](https://hakibenita.com/fast-excel-python)

> The function CalamineWorkbook.from_filelike will load the entire dataset into memory
>
> — [hakibenita.com/fast-excel-python](https://hakibenita.com/fast-excel-python)

</details>
