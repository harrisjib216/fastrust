# PardoX (closed-source Rust DataFrame engine with Python, Node.js and PHP SDKs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Mixed licensing · `Rust (prebuilt shared libraries; source not published) called through FFI from Python, Node.js (koffi) and PHP` · `MIT` · 🟢 active

> DataFrame engine shipped as prebuilt Rust binaries for Python, Node and PHP, with 5-30x claims against pandas and Python database drivers that have no scripts, hardware or source behind them.

| | |
|---|---|
| **Beats** | pandas for CSV reading and column arithmetic; psycopg2 and pymysql for database writes |
| **Claimed result** | Read CSV (1 GB): pandas ~4.2s vs ~0.8s (5×); column multiply (1M rows): pandas ~0.15s vs ~0.02s (7.5×); PostgreSQL write (50k rows): psycopg2 ~18s vs ~0.6s via COPY (30×); MySQL write (50k rows): pymysql ~22s vs ~3s (7×); .prdx to PostgreSQL 150M rows in ~490s |
| **Workload** | Not published beyond the row labels |
| **Metric** | wall time (lower is better) |
| **Last commit** | 2026-07-21 |
| **Platforms** | Linux x64, macOS (Intel and Apple Silicon), Windows x64 |
| **Install** | npm install @pardox/pardox or pip install pardox |
| **Links** | [repository](https://github.com/betoalien/pardox) · [documentation](https://pardox.io) · [benchmark](https://github.com/betoalien/pardox/blob/622c9ff2c908988bd787e618e499c8dbba321a4d/README.md) |

## Verdict

The table is four approximate ('~') timings with no hardware, versions or code: the reproduction-scripts and notebooks folders the README links do not exist on the master branch, and the repository holds only prebuilt binaries, not the Rust source. The 30x PostgreSQL figure compares COPY with psycopg2 row inserts rather than psycopg2's own COPY, and Polars and DuckDB, the realistic fast defaults, are not measured.

**Why tier D:** Rounded first-party numbers with nothing to reproduce them: no scripts, no hardware or versions, no engine source.

## Use it when

- Not recommended on this evidence; Polars or DuckDB offer the same single-node model with source and published benchmarks

## Skip it when

- You need to audit or build the engine: only binaries are published
- You compare against pandas with a bulk-loading database path already in place

## How it is fast

Per the README: data is loaded into memory-mapped Rust buffers the host language only holds a pointer to, column arithmetic uses SIMD across threads, and database writes use bulk paths such as PostgreSQL COPY.

## What it costs

- Closed native binaries loaded through FFI
- A custom .prdx file format

## Problems with the evidence

- No benchmark code: README links to 'python files' and 'notebooks' folders that are absent on master
- The repository contains SDK wrappers and prebuilt .so/.dll/.dylib files; the Rust source is not public, so the MIT license covers what is shipped
- psycopg2 ~18s for 50k rows implies row-by-row inserts, not psycopg2's COPY support
- No comparison with Polars, DuckDB or a JavaScript dataframe library despite the Node package

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> A **Rust core** — 181 C-ABI exports across 5 crates — powers identical SDKs in **Python, Node.js, and PHP**
>
> — [github.com/betoalien/pardox/blob/622c9ff2c908988bd787e618e499c8dbba…](https://github.com/betoalien/pardox/blob/622c9ff2c908988bd787e618e499c8dbba321a4d/README.md)

> Measured against standard Python tooling on the same hardware. Reproduction scripts live in [`/python files`](https://github.com/betoalien/PardoX/tree/master/python%20files).
>
> — [github.com/betoalien/pardox/blob/622c9ff2c908988bd787e618e499c8dbba…](https://github.com/betoalien/pardox/blob/622c9ff2c908988bd787e618e499c8dbba321a4d/README.md)

> | Read CSV (1 GB) | pandas ~4.2s | ~0.8s | **5×** | | Column multiply (1M rows) | pandas ~0.15s | ~0.02s | **7.5×** | | PostgreSQL write (50k rows) | psycopg2 ~18s | ~0.6s via `COPY` | **30×** | | MySQL write (50k rows) | pymysql ~22s | ~3s (batch) | **7×** | | `.prdx` → PostgreSQL (150M rows) | — | ~490s (~306k rows/s) | streaming, O(block) RAM |
>
> — [github.com/betoalien/pardox/blob/622c9ff2c908988bd787e618e499c8dbba…](https://github.com/betoalien/pardox/blob/622c9ff2c908988bd787e618e499c8dbba321a4d/README.md)

> | **Polars** | Fast single-node DataFrames | Excellent overlap; PardoX adds native multi-DB I/O, `.prdx` format, and a multi-language (Py/JS/PHP) core |
>
> — [github.com/betoalien/pardox/blob/622c9ff2c908988bd787e618e499c8dbba…](https://github.com/betoalien/pardox/blob/622c9ff2c908988bd787e618e499c8dbba321a4d/README.md)

</details>
