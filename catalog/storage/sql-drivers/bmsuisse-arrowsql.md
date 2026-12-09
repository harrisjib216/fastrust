# arrowsql (mssql-python with its ODBC/C++ core replaced by Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [SQL drivers and ORMs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, mssql-tds)` · `MIT` · 🟢 active

> Microsoft's mssql-python API on a pure-Rust TDS client, well ahead of pyodbc on large reads and faster than mssql-python on Arrow, bulk and concurrent workloads, but not uniformly.

| | |
|---|---|
| **Beats** | mssql-python 1.16.0 (Microsoft's C++/ODBC driver) and pyodbc 5.3.0 |
| **Claimed result** | README: fetchall() 100k rows 0.351 s (mssql-python) vs 0.117 s vs 0.865 s (pyodbc); fetchmany 3M rows 9.74 s vs 2.75 s vs 27.0 s; bulk load 3M rows, 8 workers 12.35 s vs 1.82 s; executemany 100k rows 1.26 s vs 0.65 s vs 0.76 s. Full matrix (quick mode, loaded box): fetchall 100k 0.379s vs 0.337s (1.1x); geomean vs mssql-python 1.38x over 12 read workloads, 0.91x over 19 write workloads |
| **Workload** | Reads, Arrow export, bulk loads, executemany and concurrent point lookups on NYC taxi data (2.96M rows x 20 columns) against SQL Server 2022 on the same host |
| **Metric** | median wall time |
| **Hardware** | 24-core dev workstation, shared (CPU not named) |
| **OS** | Linux (SQL Server 2022 in podman) |
| **Toolchain** | mssql-python 1.16.0, pyodbc 5.3.0, SQL Server 2022 16.0.4305.5; release build |
| **Measured** | 2026-10-30 |
| **Last commit** | 2026-11-07 |
| **Platforms** | CPython wheels |
| **Install** | pip install arrowsql |
| **Links** | [repository](https://github.com/bmsuisse/arrowsql) · [documentation](https://pypi.org/project/arrowsql/) · [benchmark](https://github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2bc94eff5/docs/BENCHMARK_SUMMARY.md) |

## Verdict

The README's table (fetchall of 100k rows 0.351 s vs 0.117 s, bulk load 12.35 s vs 1.82 s) is assembled from rows of several commits on a shared box, as the summary page says. The repository's one full reproducible matrix, run a day earlier on a loaded machine in quick mode, has the Rust port only 1.1x faster on the same fetchall and a geometric mean of 1.38x on reads and 0.91x (slower) on writes against mssql-python. Against pyodbc the read lead is consistent; against mssql-python, 2-7x holds only for selected, later-optimized workloads.

**Why tier C:** First-party; the harness, driver versions and SQL Server build are committed, but the machine is a shared 24-core dev box without a named CPU, and the headline rows mix commits and load levels.

## Use it when

- Large result sets from SQL Server into Python, especially into Arrow, Polars or DuckDB
- Bulk loads and concurrent point lookups from threads or asyncio

## Skip it when

- Row-at-a-time writes, where the full matrix had it no faster than mssql-python
- You need a vendor-supported driver

## How it is fast

The TDS protocol is spoken by a Rust client (mssql-tds) with no ODBC layer, rows decode straight into Python objects or Arrow buffers, the GIL is released during I/O, and Arrow reads and writes can be split across several connections.

## What it costs

- A port that must follow mssql-python's API
- Not Microsoft-supported

## Problems with the evidence

- README rows come from different commits on a shared dev box (load average 3.6-5.5, some at 14-20)
- The only full reproducible matrix is a quick-mode run on a heavily loaded box at an earlier commit, where Arrow reads failed for the port
- The partitioned 7.2x and 8-worker 6.8x rows compare 8 connections with mssql-python's single one

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> - **2-7x faster than mssql-python**, up to 10x faster than pyodbc on large reads.
>
> — [github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2b…](https://github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2bc94eff5/README.md)

> NYC taxi data (2.96M rows x 20 columns), SQL Server 2022 on the same host. Compare ratios: the box was shared.
>
> — [github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2b…](https://github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2bc94eff5/README.md)

> | `fetchall()`, 100k rows | 0.351 s | **0.117 s** | 0.865 s | | `fetchmany`, 3M rows | 9.74 s | **2.75 s** | 27.0 s |
>
> — [github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2b…](https://github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2bc94eff5/README.md)

> | Bulk load, 3M rows (8 workers) | 12.35 s | **1.82 s** | – | | `executemany`, 100k rows | 1.26 s | **0.65 s** | 0.76 s |
>
> — [github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2b…](https://github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2bc94eff5/README.md)

> Unmarked rows are from commit `d5476b1`; rows marked † are from commit `1182ec1`, rows marked * from earlier dedicated runs (Arrow agent, aio agent, free-threaded agent), rows marked ‡ from commit `b98b64d` at load average 14-20.
>
> — [github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2b…](https://github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2bc94eff5/docs/BENCHMARK_SUMMARY.md)

> Run `2026-10-30T19:11:20+0000` on a 24-core dev workstation (9077 MB available), commit `747eddd`, quick mode.
>
> — [github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2b…](https://github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2bc94eff5/benchmarks/RESULTS.md)

> | Read | 32 | 7 | rust_port (11), mssql_python (7), connectorx (3) | 1.38x over 12 | | Write | 19 | 9 | mssql_python (9), rust_port (6), pyodbc_fast (3) | 0.91x over 19 |
>
> — [github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2b…](https://github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2bc94eff5/benchmarks/RESULTS.md)

> | `read.taxi_100k.fetchall` | 0.379s | **0.337s (1.1x)** | 0.949s (0.4x) |
>
> — [github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2b…](https://github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2bc94eff5/benchmarks/RESULTS.md)

> | mssql_python | mssql-python 1.16.0 (PyPI wheel) | ok |
>
> — [github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2b…](https://github.com/bmsuisse/arrowsql/blob/cf19157ae3a8353d153306f9e653ece2bc94eff5/benchmarks/RESULTS.md)

</details>
