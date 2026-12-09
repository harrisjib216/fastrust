# aUniqORM (async Python ORM with Rust database drivers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Python ORM with Rust (PyO3) drivers` · `MIT` · 🟢 active

> An async Python ORM with Rust drivers that beats SQLAlchemy and Tortoise in every scenario measured, by 1.2-3.6x over a network and far more on SQLite.

| | |
|---|---|
| **Beats** | SQLAlchemy 2 async ORM (aiosqlite/asyncpg/aiomysql), Tortoise ORM and Yara ORM on the same data |
| **Claimed result** | SQLite: get 5,000 rows 0.0133 s vs SQLAlchemy 0.7052 s (53.16x), filter 0.0214 vs 0.2424 (11.35x); PostgreSQL: get 0.2738 vs 0.6630 (2.42x), insert 5,000 0.0156 vs 0.1003 (6.44x); MySQL get 0.2330 vs 0.8385 (3.60x); Yara ties on get (1.00x) |
| **Workload** | ORM scenarios on 5,000 seeded rows: primary-key gets, equality filters, GROUP BY aggregates, inserts in one transaction, get-or-create, partial selects, prefetch and M2M loads |
| **Metric** | median wall time over 5 repetitions after one warm-up |
| **Toolchain** | Python 3.12; native engines tokio-postgres, mysql_async and rusqlite; PostgreSQL and MySQL in Docker on tmpfs |
| **Measured** | 2026-10-13 |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython wheels; falls back to asyncpg/aiomysql/aiosqlite without the native extension |
| **Install** | pip install auniqorm |
| **Links** | [repository](https://github.com/axiscommunications/auniqorm) · [documentation](https://pypi.org/project/auniqorm/) · [benchmark](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/benchmarks/orm_comparison.py) |

## Verdict

The README's own wording is careful ('local measurements rather than general performance claims') and its tables hold up as stated. Most of the large SQLite multipliers come from how SQLite is driven: the native driver runs each statement synchronously with the GIL released, so await resolves without aiosqlite's thread hop (5,000 primary-key gets: 0.0133 s vs SQLAlchemy 0.7052 s, 53.16x), which also means a slow statement blocks the event loop. On PostgreSQL and MySQL, where the network round-trip dominates, the gaps shrink to 1.2-3.6x against SQLAlchemy (get: 2.42x and 3.60x), Yara ties on get (0.2740 s vs 0.2738 s) and beats it on PostgreSQL update_expr. No hardware is stated.

**Why tier C:** First-party, with a public harness, scenario code for every ORM, dated run, 5 measured repetitions after a warm-up, and Dockerized PostgreSQL/MySQL on tmpfs; hardware and library versions are not stated.

## Use it when

- You use SQLite from asyncio and per-query overhead dominates
- You want a lighter async ORM than SQLAlchemy for simple CRUD on PostgreSQL/MySQL

## Skip it when

- Long SQLite statements must not block the event loop (the native SQLite driver runs them on the loop thread)
- You need SQLAlchemy's full query and mapping features

## How it is fast

Rust drivers (tokio-postgres, mysql_async, rusqlite) decode rows natively; the SQLite driver executes synchronously without aiosqlite's per-statement thread hop.

## What it costs

- Native SQLite driver shares one connection; other tasks wait while a transaction is open

## Problems with the evidence

- SQLite gains mostly reflect avoiding aiosqlite's thread offload
- No hardware or library versions stated

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> | get | sqlalchemy | 5000 | 0.7052 | 0.6742 | 7089.9 | 53.16x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | **get** | **auniqorm** | **5000** | **0.0133** | **0.0129** | **376914.8** | **1.00x** |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | filter | sqlalchemy | 1000 | 0.2424 | 0.2396 | 4126.1 | 11.35x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | **filter** | **auniqorm** | **1000** | **0.0214** | **0.0207** | **46838.0** | **1.00x** |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | **get** | **auniqorm** | **5000** | **0.2738** | **0.2327** | **18259.2** | **1.00x** | | get | sqlalchemy | 5000 | 0.6630 | 0.6276 | 7541.0 | 2.42x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | **get** | **yara** | **5000** | **0.2740** | **0.2557** | **18247.3** | **1.00x** |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | insert | sqlalchemy | 5000 | 0.1003 | 0.0990 | 49844.4 | 6.44x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | **insert** | **auniqorm** | **5000** | **0.0156** | **0.0148** | **321101.0** | **1.00x** |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> | **get** | **auniqorm** | **5000** | **0.2330** | **0.2296** | **21456.1** | **1.00x** | | get | sqlalchemy | 5000 | 0.8385 | 0.8260 | 5963.0 | 3.60x |
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> The following run was collected on 2026-10-13 with Python 3.12, 5,000 seeded rows, 5,000 primary-key lookups, 1,000 operations for the other scenarios, five measured repetitions, and one warmup.
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> These are local measurements rather than general performance claims;
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/README.md)

> aiosqlite offloads every statement to a background thread and hops the result back to the event loop; this driver runs SQLite synchronously with the GIL released, so ``await`` resolves without a thread hop.
>
> — [github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d…](https://github.com/axiscommunications/auniqorm/blob/9a919ff53a5d1063ceae12d5fdb01844219e7664/src/auniqorm/drivers/sqlite_native.py)

</details>
