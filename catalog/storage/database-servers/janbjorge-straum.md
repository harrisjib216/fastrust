# Straum (incrementally maintained GROUP BY aggregates fed by PostgreSQL logical replication)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Keeps PostgreSQL GROUP BY results in memory, updated from the replication stream: thousands of times faster than rescanning and 5.6x-269x faster than a materialized view on its dashboard queries.

| | |
|---|---|
| **Beats** | PostgreSQL 18.7 answering the GROUP BY over the raw table, and an hourly materialized view of the same rollup refreshed on a schedule, the usual way to serve dashboard aggregates |
| **Claimed result** | Median per ask, 20,332,093 NYC taxi trips, PostgreSQL vs Straum: Trips by pickup borough 1,058.8 ms vs 269 µs (3,938x); Fares per week 2,154.9 ms vs 233 µs (9,260x); Median fare 4,839.8 ms vs 25.2 ms (192x). Against a materialized view (PostgreSQL / view / Straum): Trips 225.5 ms / 31.4 ms / 145 µs; Trips per hour, one day 17.8 ms / 903 µs / 162 µs; Tips by dropoff borough 1,814.2 ms / 58.0 ms / 216 µs; refresh of the view 7,855.1 ms |
| **Workload** | Sixteen dashboard asks (counts, sums, averages, percentiles, modes and distinct counts grouped by borough, payment type, hour, day or week) over six months of NYC TLC yellow-taxi trips (20.3M rows) |
| **Metric** | median time per ask from a Python client (at least a second and five runs) |
| **Hardware** | Apple M2 Pro, 16 GB |
| **OS** | macOS; PostgreSQL in Docker Desktop with 10 CPUs |
| **Toolchain** | Straum release build (Rust 1.100.0); PostgreSQL 18.7 with shared_buffers 2 GB and two parallel workers per query; asyncpg, aiohttp and orjson clients |
| **Measured** | 2026-11-19 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS (Docker image and Kubernetes manifests provided); needs PostgreSQL logical replication |
| **Install** | Docker image or build from source (just taxi runs the benchmark stack) |
| **Links** | [repository](https://github.com/janbjorge/straum) · [documentation](https://janbjorge.github.io/straum/) · [benchmark](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md) |

## Verdict

The README's 192x-9,260x compare aggregates Straum keeps in memory with PostgreSQL rescanning 20.3 million rows on every ask. Against the materialized view Straum is meant to replace, it answered 5.6x-269x faster (162 µs vs 903 µs up to 216 µs vs 58.0 ms, derived from page data) and stays current where each view refresh took 6.9-10.8 s; the view cannot answer medians, percentiles, modes or distinct counts at all. Both runs were single runs on an M2 Pro laptop with PostgreSQL in Docker Desktop, the materialized-view run under a load average of 6.

**Why tier C:** First-party; the loader, asks, harness and settings are in the repository and answers are checked equal, but each table is one run on a laptop, PostgreSQL ran in Docker Desktop, and times include an HTTP or asyncpg round trip from a Python client.

## Use it when

- Dashboards or APIs ask the same grouped aggregates over large PostgreSQL tables all day
- A materialized view's staleness or refresh cost is the problem, or you need percentiles and distinct counts that do not roll up

## Skip it when

- Queries are ad hoc: Straum answers only the views and keys it was configured with
- Tables are small enough that PostgreSQL answers in milliseconds anyway

## How it is fast

Straum reads the table once, keeps each group's aggregates (counts, sums, sums of squares and per-value counts for percentiles and modes) in cells by key and hour, and applies every insert, update and delete from PostgreSQL's logical replication stream; an ask merges the few widest cells that cover its range instead of reading rows.

## What it costs

- Another service holding state in memory (about 200-305 MiB here) that must start by reading the table (16.3 s)
- Needs logical replication access on the PostgreSQL side

## Problems with the evidence

- The headline ratios are against full-table scans, not against the materialized view it replaces
- Single runs on one laptop, with PostgreSQL in Docker Desktop on macOS; the materialized-view run was under load
- Unreleased (0.0.0)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> One run on an Apple M2 Pro with 16 GB, on 2026-11-19: PostgreSQL 18.7 in Docker Desktop with 10 CPUs, and Straum's release build on the same machine.
>
> — [github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352…](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md)

> | Trips by pickup borough | 8 | 1,058.8 ms | 269 µs | 3,938x |
>
> — [github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352…](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md)

> | Median fare | 1 | 4,839.8 ms | 25.2 ms | 192x |
>
> — [github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352…](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md)

> | Fares per week | 31 | 2,154.9 ms | 233 µs | 9,260x |
>
> — [github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352…](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md)

> | Trips | 1 | 225.5 ms | 31.4 ms | 145 µs |
>
> — [github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352…](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md)

> | Trips per hour, one day | 24 | 17.8 ms | 903 µs | 162 µs |
>
> — [github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352…](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md)

> | Tips by dropoff borough | 8 | 1,814.2 ms | 58.0 ms | 216 µs |
>
> — [github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352…](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md)

> | `trips_hourly` | 1,157,581 | 153 MiB | 9,171.5 ms | 7,855.1 ms | 10,819.7 ms | | `dropoffs_hourly` | 713,457 | 91 MiB | 6,794.4 ms | 6,934.4 ms | 9,320.0 ms |
>
> — [github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352…](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md)

> Other builds and tests ran on the machine meanwhile, its load average 6.08 when the run began, so these times are rough
>
> — [github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352…](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md)

> The data is the Taxi and Limousine Commission (TLC) yellow trips of January to June 2024, 20,332,093 trips
>
> — [github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352…](https://github.com/janbjorge/straum/blob/88c4b5a6a4dde5ee73da9b8563c3f77352f965f5/docs/src/performance.md)

</details>
