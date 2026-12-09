# ApexBase (embedded HTAP database with SQL, BM25 and vector search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (PyO3, with a Rust embedded API)` · `Apache-2.0` · 🟢 active

> Columnar embedded database for Python with SQL, BM25 and vectors; 2-9x faster than DuckDB on many 1M-row queries, but its 675x FTS figure times a background build.

| | |
|---|---|
| **Beats** | DuckDB 1.1.3 and SQLite 3.46.0 from Python 3.12 |
| **Claimed result** | v2.0.0, 1M rows (ApexBase / SQLite / DuckDB): COUNT(*) 0.080 / 8.453 / 0.552 ms (6.9x); filter name = 'user_5000' 0.194 / 46.635 / 1.644 ms (8.5x); GROUP BY + HAVING 0.682 / 362.404 / 3.813 ms (5.6x); age BETWEEN 25 AND 35 67.899 / 280.567 / 174.607 ms (2.6x); bulk insert 245.573 / 1,001.223 / 165,728.633 ms (4.1x); FTS index build 1.823 / 1,637.500 / 1,229.940 ms (674.5x). 10M rows: ORDER BY ... LIMIT 83.8 ms (DuckDB 50.5 ms) |
| **Workload** | 105 tabular SQL queries, inserts and index builds over 1,000,000 rows x 5 columns, plus exact and quantized top-k over 1,000,000 128-dimension vectors, all driven from Python |
| **Metric** | Median latency (2 warmups, 5 timed iterations, median of three runs) |
| **Hardware** | Apple arm64, 10 cores, 32 GB RAM |
| **OS** | macOS 27.0.1 |
| **Toolchain** | rustc 1.92.0 (target-cpu=native from the repository's Cargo config), maturin 1.9.1, release profile; Python 3.12.2; ApexBase 2.0.0 |
| **Measured** | 2026-11-03 |
| **Last commit** | 2026-11-07 |
| **Platforms** | PyPI wheels for Linux x86_64, macOS arm64 and Windows x86_64 |
| **Install** | pip install apexbase |
| **Links** | [repository](https://github.com/BirchKwok/ApexBase) · [documentation](https://birchkwok.github.io/apexbase/latest/) · [benchmark](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/docs/performance.md) |

## Verdict

Most of the 1M-row query wins are plausible for a columnar engine against SQLite and an older DuckDB (GROUP BY 0.652 vs DuckDB 3.972 ms, range filter 67.899 vs 174.607 ms), but two headline rows measure different work. The '675x faster' FTS index build times 1.823 ms because, for tables over 100,000 rows, CREATE FTS INDEX starts the backfill on a background thread and returns, while SQLite and DuckDB build their indexes synchronously in 1,637.500 and 1,229.940 ms. DuckDB's 165.7 s bulk insert is a row-at-a-time executemany, a path DuckDB is not built for. Several query rows are sub-millisecond, where per-call overhead dominates, and the project's own 10M-row check has DuckDB faster on ORDER BY ... LIMIT (50.5 vs 83.8 ms).

**Why tier A:** Public harness and retained JSON baseline, with machine (Apple arm64, 10 cores, 32 GB), OS, rustc 1.92.0, and every engine's version stated; first-party, median of three same-machine runs.

## Use it when

- Python applications or agents that want SQL, full-text and vector search in one embedded file

## Skip it when

- Large ORDER BY ... LIMIT workloads, where DuckDB was faster at 10M rows
- You rely on DuckDB's or SQLite's ecosystem and SQL coverage

## How it is fast

Data lives in a columnar .apex file with per-column encodings, zone metadata and bit-packed values, so counts, filters and group-bys read only the needed columns (COUNT(*) comes from metadata); aggregates run in fused vectorized kernels, and vector top-k uses SIMD distance kernels over contiguous Float32 or quantized columns.

## What it costs

- A young storage format: single .apex file, project-specific SQL dialect

## Problems with the evidence

- The FTS build row compares an asynchronous start against synchronous builds
- DuckDB is 1.1.3 and is fed by row-at-a-time executemany in the insert test
- Many rows are sub-millisecond queries from Python; ratios there reflect call overhead as much as execution
- Numbers are from v2.0.0; the page notes a toolchain-related codegen shift on newer rustc
- Benchmark builds use the repository's target-cpu=native setting, while the PyPI wheels are built with target-cpu=generic

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-09</summary>

> - **Date / source**: 2026-11-03, v2.0.0 release tree (commit `426424a`)
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/docs/performance.md)

> - **System**: macOS 27.0.1, Apple arm64 (10 cores), 32 GB RAM - **Runtime stack**: Python 3.12.2, ApexBase 2.0.0, SQLite 3.46.0, DuckDB   1.1.3, PyArrow 23.0.1, sqlite-vector 1.0.0 - **Build**: rustc 1.92.0, maturin 1.9.1, release profile
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/docs/performance.md)

> | `COUNT(*)` | 0.080 ms | 8.453 ms | 0.552 ms | 6.9× faster |
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/docs/performance.md)

> | Filter (`name = 'user_5000'`) | 0.194 ms | 46.635 ms | 1.644 ms | 8.5× faster |
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/docs/performance.md)

> | Filter (age BETWEEN 25 AND 35) | 67.899 ms | 280.567 ms | 174.607 ms | 2.6× faster |
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/docs/performance.md)

> | `GROUP BY` city (10 groups) | 0.652 ms | 362.494 ms | 3.972 ms | 6.1× faster | | `GROUP BY` + `HAVING` | 0.682 ms | 362.404 ms | 3.813 ms | 5.6× faster |
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/docs/performance.md)

> | Bulk insert (1M rows) | 245.573 ms | 1,001.223 ms | 165,728.633 ms | 4.1× faster |
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/docs/performance.md)

> | FTS index build (3 fields) | 1.823 ms | 1,637.500 ms | 1,229.940 ms | 674.5× faster |
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/docs/performance.md)

> | `ORDER BY ... LIMIT` | 83.8 ms (DuckDB 50.5 ms) |
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/docs/performance.md)

> | FTS index build | 1.82 ms | 1,637 ms | 1,230 ms | 675× faster |
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/README.md)

> if estimated_count > 100_000 {                 let base_dir = base_dir.to_path_buf();
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/apexbase/src/query/executor/ddl.rs)

> let handle = std::thread::spawn({
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/apexbase/src/query/executor/ddl.rs)

> crate::query::executor::register_fts_backfill_task(&base_dir, &table_name, handle);                 return Ok(estimated_count);
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/apexbase/src/query/executor/ddl.rs)

>             self.conn.execute("INSERT INTO bench_fts(bench_fts) VALUES('rebuild')")
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/benchmarks/bench_vs_sqlite_duckdb.py)

>                 "PRAGMA create_fts_index('bench', 'rowid', 'name', 'city', 'category')"
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/benchmarks/bench_vs_sqlite_duckdb.py)

>         # Use executemany for reliable cross-version compatibility
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/benchmarks/bench_vs_sqlite_duckdb.py)

> # Use the host CPU's full instruction set for local dev/bench builds.
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/.cargo/config.toml)

> rustflags = ["-C", "target-cpu=native"]
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/.cargo/config.toml)

> RUSTFLAGS: "-C target-cpu=generic"
>
> — [github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d78500942874…](https://github.com/BirchKwok/ApexBase/blob/62e10069f5c7714f4211d785009428743aea69a5/.github/workflows/build_release.yml)

</details>
