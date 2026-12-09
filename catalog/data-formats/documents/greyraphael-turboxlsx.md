# turboxlsx (data-only .xlsx reader/writer in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3 bindings, zlib-rs, rayon)` · `BSD-3-Clause` · 🟢 active

> Data-only .xlsx writer and reader in Rust for Python; 31-50x faster than xlsxwriter on writes and about 26x faster than openpyxl read_only on reads in its own benchmark.

| | |
|---|---|
| **Beats** | xlsxwriter 3.3.5 with constant_memory=True for writes; openpyxl 3.1.5 read_only for reads (fastexcel, python-calamine and the LibXL C library also measured) |
| **Claimed result** | Write 1,966,050 numeric cells: turboxlsx 0.086 s (Arrow, parallel, 50x vs xlsxwriter) to 0.140 s (streaming write_rows, 31x); LibXL C 2.560 s (1.7x); xlsxwriter constant_memory 4.336 s. Read 1,000,000 mixed cells: turboxlsx read_arrow 0.088 s vs openpyxl read_only 2.322 s ('26.4x slower') |
| **Workload** | Writing two numeric sheets (65,535 x 10 and 65,535 x 20) and a 100k x 10 mixed-type sheet; full reads of the same files |
| **Metric** | Wall-clock time (s) and cells per second |
| **Hardware** | AMD Ryzen 7 255 (8 vCPU) |
| **OS** | Linux |
| **Toolchain** | Python 3.13.5; turboxlsx 2.1.0 |
| **Measured** | 2026-12-10 |
| **Last commit** | 2026-12-10 |
| **Platforms** | CPython wheels; Rust crate |
| **Install** | pip install turboxlsx |
| **Links** | [repository](https://github.com/greyraphael/turboxlsx) · [documentation](https://pypi.org/project/turboxlsx/) · [benchmark](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/README-en.md) |

## Verdict

On the stated 8-vCPU Ryzen with Python 3.13.5, writing about 2 million numeric cells took 0.086-0.140 s across turboxlsx's modes against 4.336 s for xlsxwriter (31-50x), and reading 1 million mixed cells took 0.088 s against 2.322 s for openpyxl read_only. The ratios hold for data-only workbooks at turboxlsx's defaults. The fastest rows use parallel columnar writers, turboxlsx deflates at level 1 by default while xlsxwriter uses zlib's default level and output sizes are not reported, and turboxlsx writes no rich formatting.

**Why tier C:** First-party benchmark script in the repository with the CPU, Python and every compared library's version stated; no rustc version or build flags, and run by the authors.

## Use it when

- Exporting large data-only tables (DataFrames, Arrow, NumPy) to .xlsx from Python
- Bulk reads of .xlsx into Arrow

## Skip it when

- Workbooks that need fonts, borders, charts or formulas (use xlsxwriter or openpyxl)
- Editing existing workbooks in place or reading legacy .xls

## How it is fast

Columns from Arrow, NumPy or lists are serialized to sheet XML in Rust, in parallel across columns and sheets, and deflated with zlib-rs at level 1 by default, instead of xlsxwriter emitting each cell from Python; reads decode straight into Arrow arrays.

## What it costs

- No rich cell formatting on write
- Binary wheel dependency

## Problems with the evidence

- Fastest write modes are parallel on 8 vCPUs; xlsxwriter is single-threaded Python
- Compression level 1 against xlsxwriter's default; resulting file sizes not reported
- Commit and numbers are only days old; first-party

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Measured on **AMD Ryzen 7 255 (8 vCPU, Linux)** with **Python 3.13.5** (`turboxlsx 2.1.0`, `fastexcel 0.22.0`, `python-calamine 0.10.0`, `xlsxwriter 3.3.5`, `openpyxl 3.1.5`, `LibXL 5.3.0` pure C `-O3` baseline).
>
> — [github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1…](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/README-en.md)

> | **Multi-sheet Numeric**<br>(1,966,050 cells: 65,535×10 + 65,535×20) | **`turboxlsx` (Arrow Table, parallel)** | **0.086 s** | **22.77 M cells/s** | **50x** vs xlsxwriter / **30x** vs LibXL C |
>
> — [github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1…](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/README-en.md)

> | | **`turboxlsx` (Streaming `write_rows`)** | **0.140 s** | **14.09 M cells/s** | **31x** vs xlsxwriter |
>
> — [github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1…](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/README-en.md)

> | | `LibXL 5.3.0` (Pure C, zero Python overhead) | 2.560 s | 0.77 M cells/s | 1.7x |
>
> — [github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1…](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/README-en.md)

> | | `xlsxwriter` (`constant_memory=True`) | 4.336 s | 0.45 M cells/s | 1.0x |
>
> — [github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1…](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/README-en.md)

> | | `openpyxl` (`read_only=True`) | 2.322 s | 0.43 M cells/s | **26.4x slower** |
>
> — [github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1…](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/README-en.md)

> (1,000,000 cells: 100k×10, int/float/str/bool/None)
>
> — [github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1…](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/README-en.md)

> | **`turboxlsx` (`read_arrow` → PyArrow)** | **0.088 s** | **11.34 M cells/s** | **1.0x (fastest)** |
>
> — [github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1…](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/README-en.md)

> > Note: `turboxlsx` focuses on ultra-fast pure-data `.xlsx` I/O (no rich cell formatting on write)
>
> — [github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1…](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/README-en.md)

> with tx.Writer(p, compression_level=1) as wb:
>
> — [github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1…](https://github.com/greyraphael/turboxlsx/blob/ed60f7f9a90f0b5ca1dcf631399f1663d4038797/examples/bench.py)

</details>
