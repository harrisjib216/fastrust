# Jetxl (XLSX writer for Python, against XlsxWriter and openpyxl)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `Apache-2.0` · 🟢 active

> Rust XLSX writer for Python DataFrames: 31x faster than XlsxWriter and 54x faster than openpyxl on a 1M-row sheet, at about 1 GB of extra memory.

| | |
|---|---|
| **Beats** | XlsxWriter 3.3.1 (constant_memory, write_row) and openpyxl 3.1.5 (write_only), plus pandas.to_excel and polars.write_excel |
| **Claimed result** | AMD Ryzen 9 7900X, Windows 10, Python 3.13.1, 1M rows x 10 columns, median of 5: jetxl (arrow) 1.18s, jetxl (dict) 2.50s, rustpy_xlsxwriter 6.31s, xlsxwriter 35.89s (31x slower), polars.write_excel 47.28s (40x slower), openpyxl 63.51s (54x slower), pandas+openpyxl 112.36s (96x slower). Write memory 939 MB vs 7 MB (xlsxwriter) and 8 MB (openpyxl) |
| **Workload** | Writing one sheet of a header plus 10K, 100K or 1M rows by 10 columns (three string, three integer, two float, a date and a datetime column) to an .xlsx file, from input already in each library's native form |
| **Metric** | wall time (median of 5 after one warm-up, fresh process per library and size) |
| **Hardware** | AMD Ryzen 9 7900X (12 cores, 24 threads), 64 GB RAM |
| **OS** | Windows 10 |
| **Toolchain** | Python 3.13.1; Jetxl 0.3.3, XlsxWriter 3.3.1, openpyxl 3.1.5, Polars 2.1.0, pandas 3.1.1, PyArrow 26.0.1 |
| **Measured** | 2026-11-09 |
| **Last commit** | 2026-11-08 |
| **Platforms** | CPython 3.10+ wheels for Linux x86_64, macOS (x86_64 and arm64) and Windows x86_64 |
| **Install** | pip install jetxl |
| **Links** | [repository](https://github.com/omarirfa/Jetxl) · [documentation](https://jetxl.mintlify.site/) · [benchmark](https://github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961af675/README.md) |

## Verdict

Writing a 1M-row, 10-column sheet took 1.18 s from an Arrow table against 35.89 s for XlsxWriter in constant_memory mode (31x) and 63.51 s for write-only openpyxl (54x); from plain Python dicts it is still 2.50 s. Every library used its fastest documented path and each output was read back cell by cell. The speed is bought with memory: Jetxl builds the whole sheet in one buffer, using 939 MB extra at 1M rows against 7-8 MB for the streaming writers.

**Why tier A:** First-party, but the harness (benchmark/bench.py, libs.py) is in the repository with stated fairness rules and a cell-by-cell read-back check, and the CPU, OS, Python and every library version are listed.

## Use it when

- Exporting large Polars, pandas or Arrow tables to .xlsx from Python
- Report generation where XlsxWriter or openpyxl dominate the runtime

## Skip it when

- Memory is tight: XlsxWriter's constant_memory and openpyxl's write_only stream rows with a few MB
- You need to read or modify existing workbooks: Jetxl only writes

## How it is fast

It reads Arrow column buffers directly instead of iterating Python objects cell by cell, generates the sheet XML in Rust into one pre-sized buffer, and builds multiple sheets on parallel threads.

## What it costs

- About 0.9 GB extra memory per million rows, since each sheet is built in memory

## Problems with the evidence

- One Windows machine; single-sheet numbers, ten columns
- Input conversion to each library's native form happens before the timer

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Benchmark environment: Python 3.13.1, AMD Ryzen 9 7900X 12-Core Processor, 24 logical CPUs, 64 GB RAM, Windows 10. Run on 2026-11-09 with `benchmark/bench.py`: each library and size in its own fresh process, median of 5 timed writes after one warmup, every output file read back and checked cell by cell.
>
> — [github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961a…](https://github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961af675/README.md)

> | **jetxl (arrow)** | **1.18s** | **1.0x** | **851K rows/s** | **939 MB** | | jetxl (dict) | 2.50s | 2.1x slower | 401K rows/s | 1021 MB | | rustpy_xlsxwriter | 6.31s | 5.4x slower | 159K rows/s | 2 MB | | pyexcelerate | 29.53s | **25x slower** | 34K rows/s | 175 MB | | xlsxwriter | 35.89s | **31x slower** | 28K rows/s | 7 MB | | polars.write_excel | 47.28s | **40x slower** | 21K rows/s | 2.53 GB …
>
> — [github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961a…](https://github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961af675/README.md)

> - Openpyxl: 3.1.5 - Xlsxwriter: 3.3.1
>
> — [github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961a…](https://github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961af675/README.md)

> **Pre-sized buffers**: Each sheet is built in memory in one pre-sized allocation, trading memory for speed
>
> — [github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961a…](https://github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961af675/README.md)

> wb = xlsxwriter.Workbook(path, {"constant_memory": True,
>
> — [github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961a…](https://github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961af675/benchmark/libs.py)

> * every library uses its fastest documented way of writing a plain sheet
>
> — [github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961a…](https://github.com/omarirfa/Jetxl/blob/eb393e9f9d2aeacbdfc8f3a05b12f7cd961af675/benchmark/libs.py)

</details>
