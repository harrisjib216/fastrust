# rustmy (Rust MySQL/MariaDB driver for Python, DB-API 2.0 and asyncio)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [SQL drivers and ORMs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> A Rust-core MySQL/MariaDB driver for Python that reads and bulk-inserts about 3x faster than mysqlclient and 8x faster than PyMySQL, with smaller gains through ORMs.

| | |
|---|---|
| **Beats** | mysqlclient 2.3.1 (C, libmysqlclient) and PyMySQL 2.2.8 (pure Python); mysql-connector-python 26.10.0 with its C extension also measured |
| **Claimed result** | Read 1,000,000 rows as tuples: 399 ms vs 1.32 s (mysqlclient), 3.19 s (PyMySQL), 1.63 s (mysql-connector); executemany 1,000,000 rows: 3.37 s vs 10.98 s (mysqlclient), 6.45 s (PyMySQL); 3.3x faster than mysqlclient on both. Django values_list() 1M rows: 449 ms vs 1.23 s (2.7x); Django bulk_create 1M: 11.36 s vs 13.81 s (1.2x). Peak memory of fetchall() 1M rows: 504 MiB vs 697 MiB for mysqlclient |
| **Workload** | DB-API reads (tuples, dicts, streaming) and executemany inserts of 100,000 and 1,000,000 rows, plus SQLAlchemy 2 and Django ORM equivalents, each driver in its own process against the same local MySQL 8.4 over plain TCP |
| **Metric** | wall-clock time, best of 5 (100k rows) or 3 (1M rows) |
| **Hardware** | Darwin arm64 (Mac model not stated) |
| **OS** | macOS |
| **Toolchain** | CPython 3.14.3; MySQL 8.4.13; rustmy 1.4.0, mysqlclient 2.3.1, PyMySQL 2.2.8, mysql-connector-python 26.10.0 (C extension), SQLAlchemy 2.1.9, Django 6.1.3 |
| **Measured** | 2026-11-26 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython 3.10-3.15 and free-threaded 3.14t/3.15t wheels for Linux, macOS and Windows; no PyPy |
| **Install** | pip install rustmy |
| **Links** | [repository](https://github.com/M4RC0Sx/rustmy) · [documentation](https://pypi.org/project/rustmy/) · [benchmark](https://github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad6f0b/README.md#performance) |

## Verdict

The README's own table, run against MySQL 8.4 on one machine, has rustmy reading a million rows in 399 ms against 1.32 s for mysqlclient and 3.19 s for PyMySQL, and executemany inserts 3.3x faster than mysqlclient. ORM-level gains are smaller (1.2-1.5x for Django object loading and bulk_create) because object construction dominates, which the README says itself.

**Why tier C:** First-party; driver, server and Python versions, run count and date are stated and the harness is in benches/, but the hardware is only 'Darwin arm64' and the numbers were taken with rustmy 1.4.0, two minor releases before the pinned commit.

## Use it when

- Bulk reads or executemany inserts of tens of thousands of rows or more from MySQL or MariaDB
- Replacing mysqlclient or PyMySQL behind SQLAlchemy or Django (install_as_MySQLdb) without a C client library to install

## Skip it when

- Workloads dominated by many tiny queries or ORM object construction, where the README says every driver converges
- You run on PyPy, which is not supported

## How it is fast

The wire protocol is parsed in Rust; rows are read in small batches with the GIL released and converted to Python objects in Rust while the server sends the next batch, and executemany pipelines UPDATE/DELETE statements, one round trip per 256 instead of one each.

## What it costs

- A young driver compared with mysqlclient's long history
- Compiled wheels rather than pure Python

## Problems with the evidence

- One unnamed Apple Silicon machine against a local server; network latency on a real deployment shrinks the relative gain
- Measured with rustmy 1.4.0; the pinned README is for 1.6.1
- mysql-connector-python used less peak memory than rustmy on the 1M-row fetchall (496 vs 504 MiB)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> **CPython 3.14.3** · MySQL 8.4.13 · Darwin arm64 · rustmy 1.4.0, mysqlclient 2.3.1, PyMySQL 2.2.8, mysql-connector-python 26.10.0 (C extension), SQLAlchemy 2.1.9, Django 6.1.3 · best of 5 (100k) and 3 (1M) · 2026-11-26T11:14:45+00:00
>
> — [github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad…](https://github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad6f0b/README.md)

> | Read rows (tuples) | 1,000,000 | **399 ms** | 1.32 s | 3.19 s | 1.63 s | 3.3× faster |
>
> — [github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad…](https://github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad6f0b/README.md)

> | Insert rows (executemany) | 1,000,000 | **3.37 s** | 10.98 s | 6.45 s | 5.91 s | 3.3× faster |
>
> — [github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad…](https://github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad6f0b/README.md)

> | QuerySet: values_list() | 1,000,000 | **449 ms** | 1.23 s | 3.34 s | 2.48 s | 2.7× faster |
>
> — [github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad…](https://github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad6f0b/README.md)

> | bulk_create() | 1,000,000 | **11.36 s** | 13.81 s | 13.95 s | 19.14 s | 1.2× faster |
>
> — [github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad…](https://github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad6f0b/README.md)

> | Peak memory of fetchall() | 1,000,000 | 504 MiB | 697 MiB | 511 MiB | **496 MiB** | 28% less memory |
>
> — [github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad…](https://github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad6f0b/README.md)

> When the time goes into the network round trip of many tiny queries, or into building ORM objects one by one, every driver gets closer to the others.
>
> — [github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad…](https://github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad6f0b/README.md)

> Rows are read in small batches with the GIL   released and converted in Rust while the server sends the next batch.
>
> — [github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad…](https://github.com/M4RC0Sx/rustmy/blob/d06a5ccd6b8e1708f7d20c0fee7349f80fad6f0b/README.md)

</details>
