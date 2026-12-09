# streaming-sql-engine Rust join kernels (sse_native)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Python with Rust kernels (PyO3)` · `MIT` · 🟢 active

> Rust join kernels for a Python streaming SQL engine that join two multi-million-row CSV files about 2.4x faster than DuckDB with about a tenth of its memory, for that one narrow job.

| | |
|---|---|
| **Beats** | DuckDB 2.0.1 reading and joining the same CSV files (and the project's own earlier pure-Python joins) |
| **Claimed result** | Join two 5M-row CSVs and write 4,800,000 rows: both files sorted, Rust merge join 1.5 s / 52 MB and file index join 1.6 s / 95 MB vs DuckDB 4.4 s / 1,208 MB, Python merge join 122 s / 68 MB and hash join 134 s / 4,089 MB. File B shuffled 2.36 s / 99 MB vs DuckDB 5.70 s / 1,254 MB (0.41x); both shuffled 2.08 s vs 5.11 s (0.41x); wide rows (2,405 MB input) 9.62 s vs 8.1 s (1.18x, DuckDB faster). SQL queries through the engine vs its pure-Python path: join with filters 72.2 s vs 1.0 s (71x), full join 63.6 s vs 4.4 s (14x) |
| **Workload** | Read two CSV files of 5M rows (503 MB), join them on one key and write the 4.8M-row result as CSV, under six data shapes (sorted, shuffled, wide rows, repeated keys, sparse matches); each run in a fresh process with the inputs in the OS file cache, results checked by row count and checksum. |
| **Metric** | wall-clock time and peak memory |
| **Hardware** | Laptop with an Intel Family 6 Model 140 CPU (4 cores / 8 threads), 31.7 GB RAM |
| **OS** | Windows 11 |
| **Toolchain** | sse_native release profile (opt-level 3, lto = true) via maturin; Python 3.14.3; rustc not stated |
| **Measured** | 2026-12-04 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython wheels; measured on Windows |
| **Install** | pip install streaming-sql-engine |
| **Links** | [repository](https://github.com/Ierofantis/streaming_sql_engine) · [benchmark](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/README.md) |

## Verdict

For the one job it targets, a two-file equality join of 5M-row CSVs written back to CSV, the Rust kernel finished in 0.41x of DuckDB's time on most data shapes with about a tenth of the memory (95-164 MB vs 1.2-1.3 GB) and replaced 2-minute pure-Python joins with 1.5-1.6 s; on wide rows DuckDB was faster (8.1 s vs 9.6 s), as the author points out.

**Why tier C:** First-party; the benchmark scripts and per-run reports (machine, versions, ranges, result checksums) are committed, but the machine is a laptop identified only by its CPU family, DuckDB read columns as text to match the engine, and no rustc is stated.

## Use it when

- Joining large CSV files on one key on a machine with limited memory
- The project's Python SQL engine is already in use and its joins are the bottleneck

## Skip it when

- Anything beyond a two-file equality join: DuckDB is a full analytical database
- Wide rows, where DuckDB was faster
- Files larger than RAM or many-core machines, which were not measured

## How it is fast

Fields stay as bytes and are copied from input to output without being parsed into strings; the unsorted join stores one 64-bit key hash and file offset per row instead of the rows themselves, and sorted inputs use a streaming merge join, so memory stays near 100 MB while all eight threads work.

## What it costs

- Narrow: equality joins on one key and byte copying, not typed analytics
- A compiled extension inside an otherwise pure-Python package

## Problems with the evidence

- One job on one laptop; the author says it is not a general comparison with DuckDB
- DuckDB read all columns as text to match the engine; with its own type detection it was up to 16% faster and used 6-26% less memory
- The Python joins were run once each; Rust and DuckDB are medians of 3 or 5 runs

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> | Python, file index join | 129 s | 194 MB | | Python, in-memory hash join | 134 s | 4,089 MB | | Python, merge join | 122 s | 68 MB | | **Rust, file index join** | **1.6 s** | **95 MB** | | **Rust, merge join** | **1.5 s** | **52 MB** | | DuckDB 2.0.1 | 4.4 s | 1,208 MB |
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/README.md)

> | Wide rows (2.4 GB input) | 9.6 s | 8.1 s | 106 MB | 2,301 MB |
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/README.md)

> - **DuckDB reads the columns as text** here, as this engine does. With its own type detection it was up to 16% faster and used 6–26% less memory.
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/README.md)

> - **This is one job, not a general comparison.** DuckDB is a full analytical database; the Rust kernels do a two-file equality join on one key and copy bytes from input to output. On wide rows DuckDB is faster.
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/README.md)

> | Join, every row returned | 4,800,000 | 63.6 s | 4.4 s | 14x | 2,952 MB | 164 MB | | Join with a filter on each file | 128,506 | 72.2 s | 1.0 s | 71x | 3,102 MB | 105 MB |
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/README.md)

> - Machine: Intel64 Family 6 Model 140 Stepping 1, GenuineIntel, 4 physical, 8 logical cores, 31.7 GB RAM, Windows-11-10.0.26300-SP0 - Versions: Python 3.14.3, DuckDB 2.0.1, sse_native 0.1.0
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/benchmarks/results/rust-vs-duckdb-5m.md)

> - Date: 2026-12-04T22:51:21
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/benchmarks/results/rust-vs-duckdb-5m.md)

> | sse-index | 2.36 s | 1.88 – 5.09 s | 99 MB | 4,800,000 | 0.41x | | duckdb | 5.70 s | 5.07 – 5.91 s | 1,254 MB | 4,800,000 | 1.00x |
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/benchmarks/results/rust-vs-duckdb-5m.md)

> | sse-index | 2.08 s | 1.68 – 2.28 s | 97 MB | 4,800,000 | 0.41x | | duckdb | 5.11 s | 3.93 – 5.91 s | 1,280 MB | 4,800,000 | 1.00x |
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/benchmarks/results/rust-vs-duckdb-5m.md)

> Input 2,405 MB. Engines agree on the result: yes (row count and checksum).  | Engine | Median time | Fastest – slowest | Peak memory | Rows out | Time against duckdb | |---|---|---|---|---|---| | sse-index | 9.62 s | 8.56 – 11.79 s | 106 MB | 4,800,000 | 1.18x |
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/benchmarks/results/rust-vs-duckdb-5m.md)

> opt-level = 3
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/native/Cargo.toml)

> lto = true
>
> — [github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d1…](https://github.com/Ierofantis/streaming_sql_engine/blob/c79ea3643dc8735d5d14b737c8bab1cb6d91b71f/native/Cargo.toml)

</details>
