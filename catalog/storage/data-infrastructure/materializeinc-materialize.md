# Materialize (incrementally maintained SQL views)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust` · `BUSL-1.1` · 🟢 active

> Postgres-compatible Rust engine that keeps SQL views incrementally up to date; its 2024 test answered one complex view hundreds of times faster than an Aurora replica recomputing it.

| | |
|---|---|
| **Beats** | An Aurora PostgreSQL read replica (db.r6gd.xlarge with optimized reads) evaluating the same six-table SQL view on every query |
| **Claimed result** | "materialize delivers 100x greater throughput with 1000x lower latency" for the same on-demand cost. One connection: Aurora 0.131 tps, mean latency 7.639s, p99 7.757s; Materialize 77.088 tps, mean 12.953ms, p99 56.124ms. Ten connections: Aurora 0.451 tps, mean 21.983s, p99 24.516s; Materialize 160.365 tps, mean 29.35ms, p99 644.438ms. 100 connections: Aurora replica crashed; Materialize 460.719 tps. That is 588x and 356x the throughput, 590x and 749x lower mean latency, and 138x and 38x lower p99 (derived from page data). |
| **Workload** | A dynamic-pricing view joining six tables with window ranks and correlated aggregates (1 GB of data in total); clients run SELECT * FROM the view WHERE product_id = $1 as fast as possible from 1, 10 and 100 connections while a continuous stream of inserts, updates and deletes hits the primary. Aurora evaluates the plain view on a read replica with primary keys, foreign keys and secondary indexes; Materialize ingests the primary's changes with its Postgres source and keeps an index on the view. |
| **Metric** | transactions per second, mean and p99 latency (dbbench) |
| **Hardware** | dbbench on an otherwise idle c5a.4xlarge EC2 instance; Aurora db.r6gd.xlarge read replica; Materialize 50cc cluster at about the same on-demand price |
| **Toolchain** | Materialize version not stated; Aurora PostgreSQL version not stated |
| **Measured** | 2024-08-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Materialize Cloud, Materialize Self-Managed on Kubernetes (free Community License up to 24 GiB of memory), and a single-container emulator for local use; clients connect over the PostgreSQL wire protocol |
| **Install** | Sign up for Materialize Cloud, deploy Self-Managed with its Helm chart, or run the emulator Docker image locally |
| **Links** | [repository](https://github.com/MaterializeInc/materialize) · [documentation](https://materialize.com/docs/) · [benchmark](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/) |

## Verdict

Materialize's own August 2024 test of one dynamic-pricing view over 1 GB of data does show a gap of hundreds of times: 77 against 0.131 queries per second on one connection, and the Aurora replica crashed at 100 connections. But the headline "1000x lower latency" is not in its data (mean latency was 590x and 749x lower, p99 138x and 38x), and the baseline recomputes a six-way join and window ranking from scratch on every query, while Materialize answers from an index it keeps up to date; a Postgres materialized view refreshed on a schedule, the usual default for this job, was not tested. No Materialize version is given.

**Why tier C:** First-party blog post by Materialize's field CTO with the view, schema, indexes, instance types and dbbench output, but no Materialize version, no load or write-rate details, and no independent repeat.

## Use it when

- Applications repeatedly query complex joins and aggregations over data that changes continuously, and need results that are fresh and consistent rather than refreshed on a schedule
- You are adding read replicas only to absorb expensive read-only views over an OLTP database

## Skip it when

- A REFRESH MATERIALIZED VIEW on a schedule, or a summary table maintained by triggers, gives fresh enough results: that was not compared
- Your queries are ad-hoc and do not repeat, so there is no view worth keeping up to date
- You need an open-source license: Materialize is under the Business Source License

## How it is fast

Materialize compiles SQL views into Timely and Differential Dataflow programs that consume the upstream database's change stream and update their results incrementally, so the cost of a write is proportional to what it changes. An index on a view keeps its current result in memory as an arrangement keyed by the index columns, so a point query becomes a lookup instead of re-running the joins, window functions and aggregations. The read replica in the test had to do all of that work again for every SELECT.

## What it costs

- Indexed views are held in memory, so cluster size grows with the size of the maintained results and their join state
- Every write now also costs incremental work in Materialize, and its source needs logical replication from the primary
- It is a separate system to run next to the OLTP database, fed by logical replication from the primary

## Problems with the evidence

- First-party, from August 2024, with no Materialize or Aurora version; the database held only 1 GB
- The "1000x lower latency" headline exceeds the measured ratios (590x and 749x by mean latency, 138x and 38x by p99, derived from page data); the "100x greater throughput" understates them
- The comparison is incremental view maintenance against full recomputation; the obvious Postgres alternative, a materialized view, was not tested
- The write rate on the primary and the replication lag of the Aurora replica are not stated; Materialize reports under one second of lag

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Specifically, for the same on-demand cost, Materialize delivers 100x greater throughput with 1000x lower latency
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> Aurora PostgreSQL Performance: 80 transactions (0.131 tps) Mean latency: 7.639s ± 13.38ms p99 latency: 7.757s
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> Materialize Performance: 46,254 transactions (77.088 tps) Mean latency: 12.953ms ± 176.35µs p99 latency: 56.124ms
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> Aurora PostgreSQL Performance: 277 transactions (0.451 tps) Mean latency: 21.983s ± 225.77ms p99 latency: 24.516s
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> Materialize Performance: 96221 transactions (160.365 tps) Mean latency: 29.35ms ± 114.129µs p99 latency: 644.438ms
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> The Aurora read replica crashed under the load, and we were unable to complete the benchmark.
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> Materialize Performance: 276,486 transactions (460.719 tps)
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> The entire database contains only 1GB of data across all tables.
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> All measurements are taken via dbbench on an otherwise idle c5a.4xlarge EC2 instance
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> we connected to a db.r6gd.xlarge read replica instance with read optimizations enabled.
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> We configured a 50cc cluster on the Materialize side, which has approximately the same on-demand cost as the Aurora read-replica.
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> Materialize maintains a lag of less than 1 second
>
> — [materialize.com/blog/performance-benchmark-aurora-postgresql-materi…](https://materialize.com/blog/performance-benchmark-aurora-postgresql-materialize/)

> Materialize does all of this by recasting your SQL queries as *dataflows*, which can react efficiently to changes in your data as they happen.
>
> — [github.com/MaterializeInc/materialize/blob/09e8f141e447547ef7cbfe9f…](https://github.com/MaterializeInc/materialize/blob/09e8f141e447547ef7cbfe9f79fc231c3b496d34/README.md)

> Change License:            Apache License, Version 2.0
>
> — [github.com/MaterializeInc/materialize/blob/09e8f141e447547ef7cbfe9f…](https://github.com/MaterializeInc/materialize/blob/09e8f141e447547ef7cbfe9f79fc231c3b496d34/LICENSE)

</details>
