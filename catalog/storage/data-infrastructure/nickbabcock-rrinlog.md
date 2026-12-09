# rrinlog (nginx access logs into SQLite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A one-purpose nginx-log-to-SQLite ingester that used about 100x less memory and 1000x less CPU than an idle Elasticsearch on a home server in 2017; not a general Elasticsearch replacement.

| | |
|---|---|
| **Beats** | Elasticsearch fed by Beats, used as the store behind Grafana for one home server's nginx access logs |
| **Claimed result** | Idle Elasticsearch: 1GB of RAM, 30% utilization of a CPU, 1GB of disk after a week; rrinlog ingester after 17 hours: Memory 8.9M, CPU 2.625s (0.004% CPU usage); "100x reduction in memory usage", "1000 - 10000x CPU reduction", "100x reduction in disk usage" |
| **Workload** | Continuous ingestion of one home server's nginx access log (about 15 requests a minute) via tail -F into SQLite, with Grafana dashboards on top |
| **Metric** | resident memory, CPU time and disk use at near-idle load |
| **Hardware** | Home server with 8GB of RAM (CPU not stated) |
| **OS** | Linux (systemd) |
| **Measured** | 2017-11 |
| **Last commit** | 2020-10-10 |
| **Platforms** | Linux |
| **Install** | Build from source (cargo build --release); not published on crates.io |
| **Links** | [repository](https://github.com/nickbabcock/rrinlog) · [documentation](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite) · [benchmark](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite) |

## Verdict

On the author's home server (about 15 requests a minute) the idle Elasticsearch container used 1GB of RAM, 30% of a CPU and 1GB of disk a week, while the rrinlog ingester used 8.9M of memory and 2.625s of CPU over 17 hours: roughly 100x less memory and over 1000x less CPU, and the README adds 100x less disk. The numbers are real but compare a single-purpose ingester (with tail, and without the separate rrinlog-server query process) against a general search engine that was evidently idling badly; the author says it is not meant to replace Elasticsearch in general, it handles one custom nginx log format, and it has been unmaintained since 2020.

**Why tier C:** First-party blog post with systemd resource figures from one deployment; no hardware, versions or controlled load, and the query side is not measured.

## Use it when

- You want counts and traffic totals from your own nginx logs on a small box and can adopt its log format.

## Skip it when

- You need search over arbitrary logs, schema-free documents or more than one log format.
- You need a maintained tool: today's lightweight log stores (Grafana Loki, or SQLite/DuckDB with a maintained shipper) cover the same ground.

## How it is fast

Each log line is matched by one precompiled regex whose capture groups borrow slices of the line, and Diesel inserts those slices straight into a fixed relational SQLite schema, so there is no JVM, no indexing of free text, no cluster machinery and no allocation per field; following the rotating file is left to tail -F.

## What it costs

- Fixed schema and one log format; no full-text search.
- Single SQLite file, no replication.

## Problems with the evidence

- The Elasticsearch numbers are idle readings from an untuned container, not a benchmark under the same load.
- Only the ingester's systemd unit was measured; rrinlog-server, which answers Grafana, is a separate process.
- Requires a custom nginx log_format with $host appended.
- Ratios are the author's rounded figures.

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> At idle, Elasticsearch uses:
>
> — [nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite)

> 1GB of RAM (out of 8GB total)
>
> — [nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite)

> 30% utilization of a CPU
>
> — [nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite)

> 1GB of Disk space after a week
>
> — [nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite)

> For a server that gets 15 requests a minute
>
> — [nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite)

> Active: active (running) since Sun 2017-11-05 20:31:16 CST; 17h ago
>
> — [nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite)

> Memory: 8.9M       CPU: 2.625s
>
> — [nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite)

> 8.9MB is a 100x reduction in memory usage
>
> — [nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite)

> 2.625s of CPU usage over 17hours translates into 0.004% CPU usage (realm of 1000 - 10000x CPU reduction)
>
> — [nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite)

> 100x reduction in disk usage
>
> — [nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite](https://nbsoftsolutions.com/blog/replacing-elasticsearch-with-rust-and-sqlite)

> This project currently isn't meant at replacing Elasticsearch for the general populous
>
> — [github.com/nickbabcock/rrinlog/blob/87a63404d91ecf053bd7518847d8257…](https://github.com/nickbabcock/rrinlog/blob/87a63404d91ecf053bd7518847d8257e6c507106/README.md)

</details>
