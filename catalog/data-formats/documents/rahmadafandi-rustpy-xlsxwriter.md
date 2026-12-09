# rustpy-xlsxwriter (Excel and CSV writing, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3, rust_xlsxwriter) with a Python API` · `MIT` · 🟢 active

> Python bindings over rust_xlsxwriter; writes large .xlsx files 7-9x faster than XlsxWriter and record CSV 4.8x faster than the csv module in its own benchmark.

| | |
|---|---|
| **Beats** | XlsxWriter (pure Python, constant_memory mode) for .xlsx; the csv module for record CSV; DataFrame.to_csv for pandas CSV |
| **Claimed result** | Excel, records 500K: ~2.99s vs ~26.72s (8.9x); 1M: ~5.94s vs ~51.92s (8.7x); pandas DataFrame 1M ~2.41s vs ~18.17s (7.5x); Polars DataFrame 1M ~2.42s vs ~17.07s (7.1x). CSV records 1M ~0.32s vs ~1.53s (4.8x). Pandas DataFrame CSV ~12x (ratio only). Concurrent 1M records, Python 3.14 standard build: 1 worker 8.88s vs 65.40s (7.4x), 8 workers 5.26s vs 159.41s (30.3x); free-threaded 3.14t, 8 workers 1.63s vs 19.72s (12.1x) |
| **Workload** | Write 500K or 1M rows of records (list of dicts), pandas or Polars DataFrames to .xlsx, and records or DataFrames to CSV; plus 1M records split across 1-8 worker threads on CPython 3.14 and 3.14t. |
| **Metric** | time |
| **Hardware** | 8 physical cores (16 threads), 16 GB for the concurrency table; not stated for the main table |
| **Toolchain** | CPython 3.14 and 3.14t (concurrency table) |
| **Last commit** | 2026-12-06 |
| **Platforms** | CPython wheels for Linux (glibc and musl), macOS and Windows, including free-threaded 3.14t |
| **Install** | pip install rustpy-xlsxwriter |
| **Links** | [repository](https://github.com/rahmadafandi/rustpy-xlsxwriter) · [documentation](https://rahmadafandi.github.io/rustpy-xlsxwriter/) · [benchmark](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md) |

## Verdict

The README's table supports ~7x-9x over XlsxWriter: 500K and 1M records write in 2.99 s and 5.94 s against 26.72 s and 51.92 s (8.9x, 8.7x), and pandas or Polars DataFrames 7.1x-7.6x faster. Record CSV is 4.8x faster than the csv module. The ~12x pandas CSV figure has no published times (only a ratio from a different machine), and the 30.3x at eight GIL-bound threads reflects XlsxWriter slowing down under contention rather than extra speed from Rust.

**Why tier C:** First-party; benchmark.py is public and XlsxWriter is run in its fair constant_memory mode, but the main table states no CPU, OS or versions.

## Use it when

- You export hundreds of thousands of rows to .xlsx from Python (reports, data dumps)
- You run many exports concurrently, especially on free-threaded Python

## Skip it when

- You need XlsxWriter's full feature set (charts, rich formatting APIs) through its Python object model
- You write CSV from Polars, whose native write_csv is already faster

## How it is fast

Cells are written by rust_xlsxwriter in constant-memory mode, with formats created once and column types detected from the first row; DataFrames are read through the Arrow C Data Interface without per-cell Python objects, and the XML assembly and zlib compression in save run with the GIL released. XlsxWriter does all of this in Python, one write call per cell.

## What it costs

- A narrower, data-export-oriented API than XlsxWriter
- A compiled dependency

## Problems with the evidence

- No CPU, OS or versions for the main table; the concurrency table is from a different machine
- The ~12x pandas CSV figure is a ratio only, from another machine
- The 30.3x at eight threads on the standard build comes from XlsxWriter getting slower past two threads (65.40s to 159.41s), not from rustpy-xlsxwriter

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> **~7x-9x faster** than [XlsxWriter](https://github.com/jmcnamara/XlsxWriter), **~5x faster** CSV (records) than Python's `csv` module, and **~12x faster** Pandas DataFrame → CSV than `pandas.to_csv` via zero-copy Arrow.
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> | **Excel** | Records (list of dicts) | 500K | ~2.99s | ~26.72s | **8.9x** |
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> | | | 1M | ~5.94s | ~51.92s | **8.7x** |
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> | | | 1M | ~2.41s | ~18.17s | **7.5x** |
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> | | | 1M | ~2.42s | ~17.07s | **7.1x** |
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> | | | 1M | ~0.32s | ~1.53s | **4.8x** |
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> | | Pandas DataFrame | 1M | — | — | **~12x**† |
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> *Baselines: Excel → Python `xlsxwriter`; Records CSV → Python `csv` module; Pandas DataFrame CSV → `DataFrame.to_csv()`.*
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> † *DataFrame → CSV rows measured on a separate machine — only speedup ratio shown.
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> **Python 3.14 — standard build**
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> **Python 3.14t — free-threaded**
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> | 1 | 8.88s | 65.40s | 7.4x |
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> | 8 | **5.26s** | 159.41s | **30.3x** |
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> | 8 | **1.63s** | 19.72s | **12.1x** |
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> Measured on 8 physical cores (16 threads), 16 GB, on a different machine than the table above
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/README.md)

> wb = xlsxwriter.Workbook(path, {"constant_memory": True})
>
> — [github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66…](https://github.com/rahmadafandi/rustpy-xlsxwriter/blob/9eba31713bd13bb5de66b387af0c84d0ac5259e8/benchmark.py)

</details>
