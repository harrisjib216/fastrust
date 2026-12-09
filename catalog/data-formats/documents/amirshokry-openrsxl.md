# openrsxl (drop-in openpyxl 3.1.5 replacement with a Rust engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> openpyxl 3.1.5's API and byte-identical output with a Rust parsing and serializing engine: load + save 7-12x faster with several times less memory.

| | |
|---|---|
| **Beats** | openpyxl 3.1.5 with lxml |
| **Claimed result** | large_sample.xlsx (98 MB, 10 M cells): load + save 18.2 s vs 228.0 s, peak 291 MB vs 4 617 MB; read-only iterate 7.8 s vs 101.8 s. 100 000-row files: load + save 7.0x - 12.3x, load + iterate 7.8x - 13.8x, read-only 3.7x - 9.6x, write-only fill 2.6x |
| **Workload** | Loading and saving, iterating all values in full and read-only modes, and write-only writing of openpyxl-generated workbooks (100,000-row files, a 0.6M-cell workbook and a 98 MB 25-sheet workbook), one operation per fresh process |
| **Metric** | wall-clock time and peak resident set size |
| **Hardware** | 16-core machine (CPU model not stated) |
| **OS** | Windows 10 |
| **Toolchain** | Python 3.14; openpyxl 3.1.5 with lxml |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython 3.10-3.14 (including free-threaded 3.14t) wheels; on PyPy and GraalPy openpyxl's Python code runs with no speed-up |
| **Install** | pip install openrsxl |
| **Links** | [repository](https://github.com/AmirShokry/openrsxl) · [documentation](https://pypi.org/project/openrsxl/) · [benchmark](https://github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965f49813049/docs/BENCHMARKS.md) |

## Verdict

On a 98 MB, 10-million-cell workbook, load + save takes 18.2 s against 228.0 s for openpyxl at a sixteenth of the memory, and read-only iteration 7.8 s against 101.8 s. Across 100,000-row files load + save is 7.0-12.3x faster; write-only mode gains only 2.6x on filling and nothing on save.

**Why tier C:** First-party; one Windows 10 machine with 16 cores (CPU model not named) and Python 3.14, fresh process per measurement, and the reproduce scripts are in tools/, but no date and no run counts.

## Use it when

- Existing openpyxl code that loads, edits and saves large workbooks and must keep openpyxl's exact behaviour and output
- Memory-bound full-mode loads of very large workbooks

## Skip it when

- Write-only exports, where the gain is 2.6x on filling and none on save
- You run on PyPy or GraalPy, where the engine is disabled

## How it is fast

The Rust engine parses worksheet XML and writes CPython objects directly, stores loaded cells compactly and creates Cell objects only on first access, instead of openpyxl building a Python Cell per value at load time.

## What it costs

- Version-locked to openpyxl 3.1.5's API
- Native wheels rather than pure Python

## Problems with the evidence

- One unnamed Windows 10 machine; no date or repetition count stated
- openpyxl and openrsxl objects cannot be mixed unless install_as_openpyxl() is used

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Windows 10, Python 3.14, openpyxl 3.1.5 with lxml; each measurement in a fresh process, one at a time
>
> — [github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965…](https://github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965f49813049/README.md)

> | load + save | 228.0 s - 4 617 MB (+4 599) | **18.2 s - 291 MB (+273)** |
>
> — [github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965…](https://github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965f49813049/README.md)

> | read-only: iterate all values | 101.8 s - 149 MB (+131) | **7.8 s - 119 MB (+100)** |
>
> — [github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965…](https://github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965f49813049/README.md)

> | 100 000-row files written by openpyxl, and a 0.6 M cell workbook | speed-up | memory |
>
> — [github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965…](https://github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965f49813049/README.md)

> | load + save | 7.0x - 12.3x | 5.6x - 12x less | | load + iterate all values | 7.8x - 13.8x | 3x - 11x less | | read-only: iterate all values / cells | 3.7x - 9.6x | less (43-49 MB vs 51-61 MB) | | write-only: write 200 000 rows | 2.6x (fill), same save | the same (43 MB) |
>
> — [github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965…](https://github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965f49813049/README.md)

> | `large_sample.xlsx` - 98 MB, 25 sheets, 10 M cells | openpyxl | openrsxl |
>
> — [github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965…](https://github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965f49813049/README.md)

> openrsxl vs openpyxl 3.1.5 on the same machine and Python (Windows 10, 16 cores, Python 3.14, lxml installed, so both libraries use their lxml back-end).
>
> — [github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965…](https://github.com/AmirShokry/openrsxl/blob/cff01d04ed24f542d8ad2ecd751d965f49813049/docs/BENCHMARKS.md)

</details>
