# Noria

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (nightly toolchain pinned in the repository)` · `MIT OR Apache-2.0` · 🔴 abandoned

> Research dataflow database that keeps SQL query results materialized and reported 5x the throughput of MySQL on a Lobsters-like workload.

| | |
|---|---|
| **Beats** | MySQL serving the same Lobsters-like query mix |
| **Claimed result** | "Noria improves throughput supported by 5x" on a Lobsters-like workload |
| **Workload** | Lobsters-like web application workload (trawler) issuing the real site's SQL queries |
| **Metric** | Sustainable request throughput |
| **Measured** | 2018 |
| **Last commit** | 2021-10-29 |
| **Platforms** | Linux; MySQL wire protocol through noria-mysql |
| **Install** | Build noria-server from the repository; clients use the noria crate or the MySQL adapter |
| **Links** | [repository](https://github.com/mit-pdos/noria) · [documentation](https://docs.rs/noria) · [benchmark](https://github.com/mit-pdos/noria/blob/465184ee4b57a2791d41b0f12fb8f71c45bae6b6/README.md) |

## Verdict

The README reports that, on a Lobsters-like workload issuing the site's SQL queries, Noria raises the supported throughput by 5x by keeping materialized views up to date incrementally. That is a research result from OSDI 2018 with the comparison only in a chart, and the prototype stopped in 2021; its ideas continue in ReadySet.

**Why tier C:** First-party, peer-reviewed result summarised in the README; the per-system numbers are only in an SVG chart and the paper.

## Use it when

- You are studying partially stateful dataflow or read-through SQL caching; for production use look at ReadySet

## Skip it when

- You need a maintained system or ad hoc queries that are not known in advance

## How it is fast

Noria compiles parameterized SQL queries into a dataflow graph that maintains materialized views; reads become key lookups into those views, like a cache, and writes propagate incrementally through the dataflow instead of re-running the queries.

## What it costs

- Extra memory for materialized views
- Eventual consistency for reads

## Problems with the evidence

- 2018 research prototype; per-system numbers are in a chart and the OSDI paper
- No longer maintained

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> This lets any application that currently talks to MySQL or MariaDB switch to Noria with minimal effort.
>
> — [github.com/mit-pdos/noria/blob/465184ee4b57a2791d41b0f12fb8f71c45ba…](https://github.com/mit-pdos/noria/blob/465184ee4b57a2791d41b0f12fb8f71c45bae6b6/README.md)

> Noria improves throughput supported by 5x:
>
> — [github.com/mit-pdos/noria/blob/465184ee4b57a2791d41b0f12fb8f71c45ba…](https://github.com/mit-pdos/noria/blob/465184ee4b57a2791d41b0f12fb8f71c45bae6b6/README.md)

> Reads now become fast lookups directly into these materialized views, as if the value had been directly cached in memcached.
>
> — [github.com/mit-pdos/noria/blob/465184ee4b57a2791d41b0f12fb8f71c45ba…](https://github.com/mit-pdos/noria/blob/465184ee4b57a2791d41b0f12fb8f71c45bae6b6/README.md)

</details>
