# EvolvSQL, formerly pgRx (PostgreSQL-compatible engine on BEAM + Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · No open-source license · `Elixir (connections, wire protocol) with a Rust NIF (pg_query parsing and execution)` · `BUSL-1.1 (converts to AGPL-3.0 after five years)` · ⚪ unknown

> Experimental PostgreSQL-wire engine on BEAM + Rust; its 2x throughput has no data and its 100x memory claim sums shared pages into Postgres RSS.

| | |
|---|---|
| **Beats** | PostgreSQL 17 |
| **Claimed result** | README: PostgreSQL '14.6 MB each' per connection and '+729 MB' for 50 idle connections vs EvolvSQL '0 KB (hibernated)' and '+768 KB'; '2x the query throughput of PostgreSQL' (no data) |
| **Workload** | Memory: open 50 psql connections running pg_sleep(120) and compare summed backend RSS with the BEAM process's RSS; throughput: unspecified |
| **Metric** | resident memory per connection; queries per second (unpublished) |
| **OS** | Linux (the script reads /proc) |
| **Toolchain** | Erlang 27.2, Elixir 1.18.2 in the script; PostgreSQL 17.8 |
| **Last commit** | 2026-04-15 |
| **Platforms** | Linux and macOS from source (Elixir 1.18, OTP 27, Rust) |
| **Install** | git clone, mix deps.get, cargo build --release in native/engine, mix run --no-halt |
| **Links** | [repository](https://github.com/JagritGumber/evolvsql) · [benchmark](https://github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2afe2b2a6bd90/README.md) |

## Verdict

Neither headline is supported. '2x the query throughput of PostgreSQL' comes with no workload, numbers or script output, and it would compare an in-memory engine that has no persistent storage, WAL or transactions yet against a durable, transactional PostgreSQL. The 'free' idle connections against PostgreSQL's 14.6 MB each come from a script that sums VmRSS across PostgreSQL backends, which counts each backend's touched shared-buffer and library pages again and again, so it overstates PostgreSQL's private per-connection memory. The README itself says the project is early, unstable and not for production.

**Why tier D:** First-party headline figures; the memory script is in the repository but no output, hardware or settings are published, and the throughput figure has no data at all.

## Skip it when

- You need data to survive a restart or transactions: persistent storage and ACID are still on the roadmap
- You have too many idle PostgreSQL connections: a pooler such as PgBouncer addresses that with PostgreSQL itself

## How it is fast

Each client connection is a BEAM process (a few KB, hibernated when idle) instead of a forked PostgreSQL backend, and queries are parsed with pg_query and executed by a Rust engine over shared in-memory tables behind an RwLock. Much of the claimed throughput would come from skipping work PostgreSQL does: there is no WAL, fsync, MVCC or transaction isolation yet.

## What it costs

- In-memory tables with no durability today
- A subset of PostgreSQL SQL behind the same wire protocol

## Problems with the evidence

- No throughput benchmark output is published
- Summing VmRSS over PostgreSQL backends counts shared memory once per backend
- Business Source License, not open source until each version's change date

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> EvolvSQL achieves 2x the query throughput of PostgreSQL on equivalent hardware in initial benchmarks.
>
> — [github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2a…](https://github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2afe2b2a6bd90/README.md)

> Same SQL. Same drivers. 100x less memory per connection.
>
> — [github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2a…](https://github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2afe2b2a6bd90/README.md)

> PostgreSQL forks an OS process for every connection — **14.6 MB each**, even idle. 50 idle connections cost **729 MB**.
>
> — [github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2a…](https://github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2afe2b2a6bd90/README.md)

> | Per idle connection | 14.6 MB | 0 KB (hibernated) |
>
> — [github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2a…](https://github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2afe2b2a6bd90/README.md)

> | 50 connections overhead | +729 MB | +768 KB |
>
> — [github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2a…](https://github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2afe2b2a6bd90/README.md)

> | Persistent storage | Next | B-tree indexes, WAL, crash recovery | | ACID transactions | Planned | BEGIN/COMMIT/ROLLBACK, isolation levels |
>
> — [github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2a…](https://github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2afe2b2a6bd90/README.md)

> **This project is in early development and highly unstable.**
>
> — [github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2a…](https://github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2afe2b2a6bd90/README.md)

> # Sum RSS of all postgres backend processes
>
> — [github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2a…](https://github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2afe2b2a6bd90/run_memtest_vs_pg.sh)

> PGPASSWORD=postgres psql -h $PG_HOST -p $PG_PORT -U $PG_USER -c "SELECT pg_sleep(120);" &>/dev/null &
>
> — [github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2a…](https://github.com/JagritGumber/evolvsql/blob/2b00e2f6e20ef34c1a7f3fe34ba2afe2b2a6bd90/run_memtest_vs_pg.sh)

> The numbers: 50 idle connections cost PostgreSQL 729MB additional memory. On pgRx it’s 0KB.
>
> — [elixirforum.com/t/pgrx-postgresql-compatible-query-engine-built-on-…](https://elixirforum.com/t/pgrx-postgresql-compatible-query-engine-built-on-beam-rust/74775)

</details>
