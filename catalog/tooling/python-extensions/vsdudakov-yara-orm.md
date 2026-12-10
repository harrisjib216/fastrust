# Yara ORM (async Python ORM with a Rust engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (PyO3, tokio) with a Python API` · `MIT` · 🟢 active

> A Tortoise-style async Python ORM with pooling, binding and row decoding in Rust; fetches and filters run 4-9x faster than Tortoise and SQLAlchemy, updates and deletes about level.

| | |
|---|---|
| **Beats** | Tortoise ORM over asyncpg and SQLAlchemy 2.0 async over asyncpg (the async Python ORMs it is built to replace); Django, Peewee, Pony, SQLObject, Ormar and Piccolo in the same run |
| **Claimed result** | PostgreSQL 18, 5000 rows, median of 5, ms (yara / Tortoise / SQLAlchemy / SQLObject): bulk_insert 15.2 / 25.2 / 80.8 / 513.3; fetch_all 3.6 / 17.3 / 31.6 / 27.8; filter 2.2 / 9.1 / 8.4 / 9.3; get_by_pk 64.1 / 205.9 / 310.4 / 23.1; update 3.5 / 3.9 / 4.1 / 3.3; delete 0.7 / 0.9 / 1.1 / 0.6. MySQL 8.4: fetch_all 7.5 vs Tortoise 33.8; bulk_insert 46.8 vs 48.2; delete 4.9 vs 4.8. README headline: '2–9× faster than popular pure-Python ORMs' |
| **Workload** | The same model and operations through each ORM against one database: bulk insert of 5000 rows, 500 single inserts, fetch all, count, group by, filtered select, 1000 primary-key lookups, update and delete; PostgreSQL 18, MySQL 8.4, MariaDB 11 and SQLite. |
| **Metric** | time per operation batch (ms) |
| **Hardware** | Apple Silicon (model not stated); databases in Docker |
| **OS** | macOS |
| **Toolchain** | maturin develop --release; Python 3.12; rustc not stated |
| **Last commit** | 2026-12-01 |
| **Platforms** | CPython wheels; PostgreSQL, MySQL, MariaDB and SQLite (Oracle and SQL Server in beta) |
| **Install** | pip install yara-orm |
| **Links** | [repository](https://github.com/vsdudakov/yara-orm) · [documentation](https://vsdudakov.github.io/yara-orm/) · [benchmark](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md) |

## Verdict

Row-heavy operations hold up: on PostgreSQL fetch_all takes 3.6 ms against 17.3 for Tortoise and 31.6 for SQLAlchemy, and filter 2.2 against 9.1 and 8.4. But the '2-9x' range is not general: update, delete and count are level with Tortoise on PostgreSQL and MySQL, bulk_insert on MySQL is 46.8 vs 48.2 ms, and the sync SQLObject beats it on primary-key lookups (23.1 vs 64.1 ms) and group_by, so 'fastest or tied on every operation' needs the author's own carve-outs.

**Why tier B:** The author's benchmark is first-party, with the script, ORM list and drivers in the repository but only 'Apple Silicon' as the machine and no compiler stated. An independent 2026 run by the competing aUniqORM project, against the same Tortoise and SQLAlchemy baselines on PostgreSQL and MySQL, finds the same pattern of large read and insert gains and near-level updates; it also states no hardware.

## Use it when

- Async Python services on Tortoise or SQLAlchemy whose time goes into fetching and hydrating many rows
- You want a Django/Tortoise-style API with migrations and are willing to switch ORMs

## Skip it when

- Write-dominated or single-row workloads, where it is level with other ORMs or behind a lean sync ORM
- You depend on SQLAlchemy's Core, ecosystem or dialect coverage

## How it is fast

Queries are executed by a Tokio runtime on Rust drivers (tokio-postgres and others) and rows are decoded in Rust with type dispatch through a jump table, so the per-row hydration loop that dominates large SELECTs leaves the interpreter; results come back to asyncio through call_soon_threadsafe.

## What it costs

- A newer, single-maintainer ORM rather than an established one
- Holding the GIL while converting rows; the author discusses a bytes-on-the-wire design that could suit free-threaded Python better

## Problems with the evidence

- Per-operation timings on one Apple Silicon machine with databases in Docker; network round trips dominate several rows
- The author notes ORM feature sets differ and asks readers to treat the numbers as indicative
- No benchmark date or exact hardware given
- An independent run in the README of the competing aUniqORM project (2026-10-13, Python 3.12, yara-orm 1.17 or later, PostgreSQL and MySQL in Docker on tmpfs, hardware not stated) also has Yara ahead of Tortoise and SQLAlchemy in every PostgreSQL scenario, by 2.45x and 2.42x on 5,000 primary-key gets, 2.09x and 1.88x on filters, 14.6x and 3.39x on per-row inserts, but only 1.23x and 1.11x on aggregates; on MySQL its expression updates were level with Tortoise (1.0618 vs 1.0893 s), and aUniqORM itself beat Yara in 26 of 27 combinations (ratios derived from page data).

## Evidence

<details>
<summary>30 quotes from the sources, checked 2026-12-10</summary>

> Tortoise ORM and async SQLAlchemy**: **2–9× faster** than popular pure-Python ORMs
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md)

> Median of 5 runs, Python 3.12, 5000 rows, against **eight other Python ORMs**
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md)

> ### PostgreSQL 18
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md)

> | bulk_insert   | 15.2 | 25.2 | 80.8 | 223.8 | 40.5 | 51.1 | 513.3 | 227.5 | 100.7 |
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md)

> | fetch_all     | 3.6 | 17.3 | 31.6 | 34.4 | 9.1 | 11.9 | 27.8 | 56.6 | 4.4 |
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md)

> | filter        | 2.2 | 9.1 | 8.4 | 17.5 | 5.3 | 6.8 | 9.3 | 21.2 | 2.6 | | get_by_pk     | 64.1 | 205.9 | 310.4 | 86.0 | 121.1 | 115.6 | 23.1 | 336.9 | 201.6 | | update        | 3.5 | 3.9 | 4.1 | 121.1 | 3.5 | 3.4 | 3.3 | 12.8 | 3.6 | | delete        | 0.7 | 0.9 | 1.1 | 95.5 | 0.8 | 0.7 | 0.6 | 2.2 | 0.8 |
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md)

> | bulk_insert   | 46.8 | 48.2 | 596.1 | 443.5 | 100.0 | 82.1 | 1076.6 | 212.3 |
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md)

> | fetch_all     | 7.5 | 33.8 | 44.3 | 47.7 | 28.7 | 28.5 | 42.0 | 73.0 |
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md)

> | delete        | 4.9 | 4.8 | 5.6 | 207.0 | 5.8 | 4.8 | 6.6 | 6.1 |
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md)

> ORM is fastest or tied on every operation across PostgreSQL, MySQL, MariaDB and SQLite, losing only to leaner in-process sync ORMs on single-row point reads.
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/README.md)

> Nine ORMs, all measured together in one run per backend (Apple Silicon, Python 3.12, N=5000, median of 5).
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/benchmarks/README.md)

> | **yara-orm** | async | Rust engine (tokio-postgres) | | **Tortoise ORM** | async | asyncpg | | **SQLAlchemy 2.0** | async | asyncpg |
>
> — [github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee…](https://github.com/vsdudakov/yara-orm/blob/4ef2d844e6fea6232096e2306fb2ddee9cb34dfb/benchmarks/README.md)

> | get | tortoise | 5000 | 0.6709 | 0.6291 | 7452.8 | 2.45x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | **get** | **yara** | **5000** | **0.2740** | **0.2557** | **18247.3** | **1.00x** |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | get | sqlalchemy | 5000 | 0.6630 | 0.6276 | 7541.0 | 2.42x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | filter | tortoise | 1000 | 0.2457 | 0.2340 | 4070.7 | 3.10x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | filter | yara | 1000 | 0.1176 | 0.1026 | 8500.5 | 1.48x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | insert | sqlalchemy | 5000 | 0.1003 | 0.0990 | 49844.4 | 6.44x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | insert | tortoise | 5000 | 0.4320 | 0.4217 | 11573.1 | 27.75x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | insert | yara | 5000 | 0.0296 | 0.0285 | 168808.7 | 1.90x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | aggregate | sqlalchemy | 1000 | 0.4885 | 0.4795 | 2046.9 | 1.20x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | aggregate | tortoise | 1000 | 0.5435 | 0.5394 | 1840.1 | 1.33x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | aggregate | yara | 1000 | 0.4408 | 0.4357 | 2268.6 | 1.08x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | update_expr | tortoise | 1000 | 2.0799 | 2.0731 | 480.8 | 1.93x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | **update_expr** | **yara** | **1000** | **1.0775** | **1.0593** | **928.1** | **1.00x** |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | update_expr | tortoise | 1000 | 1.0893 | 1.0680 | 918.0 | 1.04x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | update_expr | yara | 1000 | 1.0618 | 1.0368 | 941.8 | 1.01x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> The following run was collected on 2026-10-13 with Python 3.12, 5,000 seeded rows, 5,000 primary-key lookups, 1,000 operations for the other scenarios, five measured repetitions, and one warmup.
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> Both services use tmpfs for storage, ensuring a clean state between runs and avoiding disk I/O variance.
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> "yara-orm>=1.17",
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/pyproject.toml)

</details>
