# OpenSheet Core (Rust XLSX reader and writer for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟡 stale

> A Rust-backed XLSX reader and writer for Python that reads about 14x faster than openpyxl's read-only mode and writes about 1.6x faster than its write-only mode.

| | |
|---|---|
| **Beats** | openpyxl 3.1.5 in its fastest modes (read_only=True with values_only, write_only=True) |
| **Claimed result** | 100,000 x 10 cells: read 253ms vs 3.5s (13.8x), write 2.3s vs 3.7s (1.6x); RSS delta 13.5 MB vs 33.3 MB read, 1.2 MB vs 2.1 MB write |
| **Workload** | Write then read a 100,000-row x 10-column XLSX of mixed strings, integers, floats and booleans |
| **Metric** | minimum wall time of 5 interleaved runs; median RSS delta |
| **Toolchain** | openpyxl 3.1.5 |
| **Last commit** | 2026-04-15 |
| **Platforms** | Wheels for Linux, macOS and Windows, CPython 3.9-3.13 |
| **Install** | pip install opensheet-core |
| **Links** | [repository](https://github.com/0xnadr/opensheet-core) · [documentation](https://pypi.org/project/opensheet-core/) · [benchmark](https://github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbefd5467e9478/README.md#benchmarks) |

## Verdict

The committed benchmark uses openpyxl's streaming modes, materializes all rows on both sides, interleaves 5 runs, and keeps Python row generation inside the timed write for both libraries. On 100,000 rows x 10 columns: read 253 ms vs 3.5 s (13.8x), write 2.3 s vs 3.7 s (1.6x). The write gain is modest because Python-side row generation dominates. No hardware or Python version is stated, the docs tables are unfilled placeholders, and python-calamine, the faster common reader, was not compared.

**Why tier C:** First-party with a runnable, fair harness, but no hardware, OS or Python version stated.

## Use it when

- You read large XLSX files into Python lists with openpyxl
- You need common formatting (styles, merges, freeze panes, tables) with streaming writes

## Skip it when

- You only need fast reads and already use python-calamine (not compared)
- You need openpyxl's full feature set, such as charts or editing in place

## How it is fast

A Rust streaming XML parser that resolves shared strings only when rows are converted to Python objects, and a Rust writer that streams XML and ZIP output to disk.

## What it costs

- Covers the commonly used subset of openpyxl features

## Problems with the evidence

- Hardware and Python version not stated
- Docs benchmark tables are unfilled placeholders
- Write gains are small because row generation in Python is shared

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | **Write** | 2.3s | 3.7s | **1.6x faster** | **1.7x less** (1.2 MB vs 2.1 MB) | | **Read** | 253ms | 3.5s | **13.8x faster** | **2.5x less** (13.5 MB vs 33.3 MB) |
>
> — [github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbe…](https://github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbefd5467e9478/README.md)

> Benchmarked against [openpyxl](https://openpyxl.readthedocs.io/) 3.1.5 on a 100,000-row x 10-column dataset (1M cells), 5 interleaved runs, current RSS measurement (not high-water mark):
>
> — [github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbe…](https://github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbefd5467e9478/README.md)

>     wb = openpyxl.load_workbook(path, read_only=True, data_only=True)
>
> — [github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbe…](https://github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbefd5467e9478/benchmarks/benchmark.py)

>     wb = openpyxl.Workbook(write_only=True)
>
> — [github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbe…](https://github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbefd5467e9478/benchmarks/benchmark.py)

> | 100K rows x 10 cols | -- | -- | -- |
>
> — [github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbe…](https://github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbefd5467e9478/docs/benchmarks.md)

> Each configuration is measured with 5 interleaved runs. The minimum time and median RSS delta are reported.
>
> — [github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbe…](https://github.com/0xnadr/opensheet-core/blob/da0f41ffa5114ef63c5dee944cfbefd5467e9478/docs/benchmarks.md)

</details>
