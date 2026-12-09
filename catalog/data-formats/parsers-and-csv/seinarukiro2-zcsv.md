# zcsv (Rust CSV reader/writer with a csv-module-like API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟡 stale

> A Rust CSV reader for Python whose 4-6x over the csv module comes largely from lazy, reused row objects; writing is 1.4x faster.

| | |
|---|---|
| **Beats** | Python's standard-library csv module (C implementation) |
| **Claimed result** | 100,000 rows: reader() 10 cols 0.080s vs 0.018s (4.4x), 50 cols 0.335s vs 0.073s (4.6x); DictReader() 50 cols 0.491s vs 0.082s (6.0x); writer() 1.4x |
| **Workload** | Reading and writing a 100,000-row CSV with 10 or 50 columns |
| **Metric** | wall time |
| **Hardware** | Apple Silicon M4 |
| **OS** | macOS |
| **Toolchain** | Python 3.13 |
| **Last commit** | 2026-04-05 |
| **Platforms** | CPython 3.9+ wheels |
| **Install** | pip install zcsv |
| **Links** | [repository](https://github.com/Seinarukiro2/zcsv) · [documentation](https://pypi.org/project/zcsv/) · [benchmark](https://github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b8a7ebb4/README.md#benchmarks) |

## Verdict

'Same API, 4-6x faster' compares unlike work. zcsv's reader yields one reused cursor object whose fields become Python strings only when accessed, while csv.reader builds a fresh list of str for every row; rows must be copied with snapshot() or to_list() to be kept, so it is not the same API. No benchmark script is published, so it is unknown whether the timed loop touched every field. The writer, which does comparable work, is 1.4x faster.

**Why tier D:** First-party table with machine and Python version but no benchmark code, data or description of what each loop does with the rows.

## Use it when

- Scanning large CSVs where only a few columns of each row are read

## Skip it when

- Code that stores rows or passes them on: rows must be snapshotted, which gives back much of the saving
- You need a proven drop-in: cursor reuse changes semantics

## How it is fast

The file is parsed into one shared byte buffer and the reader hands back a single reused cursor that creates Python strings only for fields that are accessed, avoiding a list and per-field str objects for every row.

## What it costs

- Lazy cursor semantics differ from csv.reader's independent lists

## Problems with the evidence

- No benchmark code; unclear whether timed loops accessed fields
- 'Same API' is not exact: rows are reused cursors

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> `import zcsv as csv` — same API, 4-6x faster.
>
> — [github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b…](https://github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b8a7ebb4/README.md)

> 100,000 rows, Python 3.13, Apple Silicon M4:
>
> — [github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b…](https://github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b8a7ebb4/README.md)

> | `reader()` 10 cols | 0.080s | 0.018s | **4.4x** | | `reader()` 50 cols | 0.335s | 0.073s | **4.6x** | | `DictReader()` 10 cols | 0.124s | 0.025s | **5.0x** | | `DictReader()` 50 cols | 0.491s | 0.082s | **6.0x** | | `writer()` 10 cols | 0.160s | 0.112s | **1.4x** |
>
> — [github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b…](https://github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b8a7ebb4/README.md)

> **Storing rows:** The cursor reuses the same object. To collect rows, use `snapshot()`:
>
> — [github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b…](https://github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b8a7ebb4/README.md)

> name = row[0]          # lazy — creates Python string only now
>
> — [github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b…](https://github.com/Seinarukiro2/zcsv/blob/d2f24a1dabcf67201f4fbbc436ff0740b8a7ebb4/README.md)

</details>
