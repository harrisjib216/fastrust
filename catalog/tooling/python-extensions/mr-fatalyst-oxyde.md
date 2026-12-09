# Oxyde (async Python ORM with a Rust core, against SQLAlchemy, Django and Tortoise)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (sqlx-based execution and SQL generation) with a Pydantic-based Python API` · `MIT` · 🟢 active

> Pydantic-native async ORM that builds and runs SQL in Rust: about 3.3x SQLAlchemy's and 2x Django's average throughput on PostgreSQL, mostly on reads.

| | |
|---|---|
| **Beats** | SQLAlchemy 2.0.48 (async), Django 6.0.3, Tortoise ORM 1.1.6, Piccolo, Peewee and SQLModel, each with its recommended async driver |
| **Claimed result** | Intel i7-11800H (2 cores, 4 GB, Docker), Python 3.12.13, avg ops/sec: PostgreSQL Oxyde 1,475 vs Tortoise 888, Django 736, SQLAlchemy 445, Peewee 80; MySQL 1,239 vs SQLAlchemy 536; SQLite 2,525 vs Tortoise 1,882, SQLAlchemy 588. PostgreSQL select_pk 6,823 vs SQLAlchemy 1,566 (asyncpg 7,181); insert_single 664 vs 531 (Django 701) |
| **Workload** | CRUD, filter, aggregate, join and prefetch queries and 10-100-way concurrent operations against a database of 1,000 users with 20 posts each |
| **Metric** | operations per second (mean of 100 iterations after 10 warm-ups), averaged across tests |
| **Hardware** | Intel Core i7-11800H, 2 cores and 4 GB RAM allotted (Docker) |
| **OS** | Linux 6.17.0 |
| **Toolchain** | Python 3.12.13; Oxyde 0.5.0, asyncpg 0.31.0, Django 6.0.3, SQLAlchemy 2.0.48, Tortoise ORM 1.1.6 |
| **Measured** | 2026-03-11 |
| **Last commit** | 2026-12-05 |
| **Platforms** | CPython 3.10+ wheels from PyPI; PostgreSQL, MySQL and SQLite |
| **Install** | pip install oxyde |
| **Links** | [repository](https://github.com/mr-fatalyst/oxyde) · [documentation](https://oxyde.fatalyst.dev/) · [benchmark](https://github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974a83eaca/docs/advanced/benchmarks.md) |

## Verdict

Averaged over CRUD, query, relation and concurrency tests on PostgreSQL, Oxyde 0.5.0 ran 1,475 ops/s against 445 for SQLAlchemy (about 3.3x), 736 for Django and 888 for Tortoise, and it led on MySQL and SQLite too. The averages are unweighted means of ops/s, so cheap reads such as select_pk (6,823 vs 1,566) dominate; single-row writes are close (PostgreSQL insert_single 664 vs SQLAlchemy 531 and Django 701), and the raw asyncpg driver stays ahead on filters and joins. On SQLite Oxyde inserts faster than raw aiosqlite (4,585 vs 748), which points to different driver settings rather than ORM overhead.

**Why tier A:** First-party, but the harness is public in the oxyde-benchmarks repository, with 100 iterations after 10 warm-ups, raw-driver baselines, isolated subprocesses, and the CPU, OS, Python and every package version listed.

## Use it when

- Async Python services built on Pydantic models with read-heavy database access
- ORM overhead, not the database, dominates your request latency

## Skip it when

- You depend on SQLAlchemy's or Django's ecosystems (migrations, admin, extensions)
- Write-heavy single-row workloads, where the gains are small

## How it is fast

Query building, execution and row decoding happen in Rust, so a query crosses into Python once with finished rows instead of going through a Python ORM's expression compiler, unit-of-work and per-row object construction.

## What it costs

- Async-only API tied to Pydantic models

## Problems with the evidence

- Measured with Oxyde 0.5.0 on a 2-core, 4 GB Docker container; current releases are newer
- Averages are unweighted means of ops/s across very different tests
- SQLite results beat the raw aiosqlite driver, suggesting non-identical settings

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | PostgreSQL | 1,475 | 888      | 932     | 736    | 445        | 431      | 80     | | MySQL      | 1,239 | 794      | —       | 714    | 536        | 505      | 461    | | SQLite     | 2,525 | 1,882    | 469     | 1,294  | 588        | 567      | 548    |
>
> — [github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974…](https://github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974a83eaca/README.md)

> These benchmarks were run on **March 11, 2026** with Oxyde 0.5.0.
>
> — [github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974…](https://github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974a83eaca/docs/advanced/benchmarks.md)

> | insert_single | 769 | 664 | 701 | 531 | 735 | 700 | 143 | 537 |
>
> — [github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974…](https://github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974a83eaca/docs/advanced/benchmarks.md)

> | select_pk | 7,181 | 6,823 | 2,956 | 1,566 | 3,910 | 3,708 | 174 | 1,468 |
>
> — [github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974…](https://github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974a83eaca/docs/advanced/benchmarks.md)

> | insert_single | 748 | 4,585 | 647 | 568 | 715 | 153 | 164 | 561 |
>
> — [github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974…](https://github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974a83eaca/docs/advanced/benchmarks.md)

> | CPU | Intel Core i7-11800H @ 2.30GHz | | Cores | 2 | | RAM | 4 GB | | OS | Linux 6.17.0-14-generic | | Python | 3.12.13 | | Container | Docker |
>
> — [github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974…](https://github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974a83eaca/docs/advanced/benchmarks.md)

> | oxyde | 0.5.0 | | asyncpg | 0.31.0 | | django | 6.0.3 | | sqlalchemy | 2.0.48 | | tortoise-orm | 1.1.6 |
>
> — [github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974…](https://github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974a83eaca/docs/advanced/benchmarks.md)

> - 100 iterations per test - 10 warmup iterations - Connection pool warmed up before measurements
>
> — [github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974…](https://github.com/mr-fatalyst/oxyde/blob/6487d0f51b1d2cdd7e76592dbad0c7974a83eaca/docs/advanced/benchmarks.md)

</details>
