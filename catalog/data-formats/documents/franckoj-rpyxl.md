# RPyXL (openpyxl-compatible spreadsheet library with a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> An openpyxl-compatible XLSX library with a Rust cell store and OOXML writer, about 7-12x faster than openpyxl on plain reads and writes and about 2x on styled ones.

| | |
|---|---|
| **Beats** | openpyxl 3.1.5 |
| **Claimed result** | 10k rows x 10 cols: save 1.84 s vs 0.15 s (12.56x), full read 2.10 s vs 0.29 s (7.25x), read-only streaming 1.32 s vs 0.20 s (6.46x). 50,000 rows x 5 cols: plain write 6.75 s vs 0.63 s (10.65x), styled write 12.53 s vs 5.66 s (2.21x). Workbook creation 0.055 s vs 0.0004 s (130.8x) |
| **Workload** | Writing, reading, streaming and appending 5,000-50,000-row sheets through the openpyxl API, plus a styled write with fonts, fills, alignment and freeze panes; 5 interleaved repetitions for the 50,000-row table |
| **Metric** | wall-clock time |
| **Hardware** | Apple Silicon, 8 CPU cores (model not stated) |
| **OS** | macOS |
| **Toolchain** | Python 3.12; openpyxl 3.1.5; RPyXL 0.5.1 |
| **Last commit** | 2026-11-19 |
| **Platforms** | CPython 3.9-3.13 abi3 wheels |
| **Install** | pip install rpyxl |
| **Links** | [repository](https://github.com/franckoj/rpyxl) · [documentation](https://pypi.org/project/rpyxl/) · [benchmark](https://github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f0bf9/README.md#performance-highlights-openpyxl-315-vs-rpyxl-051) |

## Verdict

The README's head-to-head has RPyXL saving a 10,000 x 10 sheet in 0.15 s against 1.84 s for openpyxl and reading it in 0.29 s against 2.10 s (7-12x), and plain 50,000-row writes 10.65x faster; styled writes gain far less (2.21x), and the 130.8x workbook-creation figure measures empty object construction.

**Why tier C:** First-party; Python 3.12, openpyxl and RPyXL versions and the scripts in benchmarks/ are given, but the machine is only 'Apple Silicon, 8 CPU cores' and there is no date or run count for the first table.

## Use it when

- openpyxl scripts that spend their time writing or reading large plain sheets
- You want to swap the import (import rpyxl as openpyxl) rather than rewrite against a different API

## Skip it when

- Heavily styled workbooks, where the gain drops to about 2x
- Read-only extraction into DataFrames, where python-calamine or fastexcel are purpose-built

## How it is fast

Cells live in a sparse Rust BTreeMap rather than openpyxl Cell objects, and the OOXML is read and written by a native streaming XML layer (itoa, ryu, rayon) instead of Python's XML stack.

## What it costs

- Young project with a partial openpyxl API surface
- Native wheels rather than pure Python

## Problems with the evidence

- The README gives two different times for the styled save phase (1.62 s in the table, 1.31 s in the release notes)
- Machine model and date not stated
- Workbook creation (130.8x) times constructing empty objects, not file I/O

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> The following live head-to-head benchmark compares `openpyxl 3.1.5` against `rpyxl 0.5.1` on Python 3.12 (Apple Silicon, 8 CPU cores):
>
> — [github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f…](https://github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f0bf9/README.md)

> | **Standard Export / Save** (10k rows × 10 cols) | 1.84 s | **0.15 s** | **12.56x faster** | **68,183 rows/s** |
>
> — [github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f…](https://github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f0bf9/README.md)

> | **Full Read (Standard)** (10k rows × 10 cols) | 2.10 s | **0.29 s** | **7.25x faster** | 34,493 rows/s | | **Streaming Read-Only** (10k rows × 10 cols) | 1.32 s | **0.20 s** | **6.46x faster** | 48,955 rows/s |
>
> — [github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f…](https://github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f0bf9/README.md)

> | **Workbook Creation** (100 workbooks) | 0.055 s | **0.0004 s** | **130.8x faster** | **238,214 wb/s** |
>
> — [github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f…](https://github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f0bf9/README.md)

> ### 2. Large-Scale & Styled Ingestion (50,000 rows × 5 cols = 250,000 cells)
>
> — [github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f…](https://github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f0bf9/README.md)

> Measured via `benchmarks/benchmark_people_write.py` with 5 interleaved repetitions per library:
>
> — [github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f…](https://github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f0bf9/README.md)

> | **Plain Write (Normal Mode)** | 6.75 s | **0.63 s** | **10.65x faster** | **1.55 MB** vs 1.62 MB |
>
> — [github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f…](https://github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f0bf9/README.md)

> | **Styled Write (Fonts, Fills, Alignment, Freeze Panes)** | 12.53 s | **5.66 s** | **2.21x faster** | **1.57 MB** vs 1.63 MB |
>
> — [github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f…](https://github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f0bf9/README.md)

> | **Styled Save Phase Alone (250k cells)** | 6.17 s | **1.62 s** | **3.81x faster** | — |
>
> — [github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f…](https://github.com/franckoj/rpyxl/blob/15dd10b5cc3c9a8d3dba3aa6c9084fbfa14f0bf9/README.md)

</details>
