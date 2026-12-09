# DuckFlight (DuckDB server extension)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Mixed licensing · `Rust (public extension shim; the core's source is private)` · `MIT (extension shim and core binaries; core source private)` · 🟢 active

> DuckDB extension that serves the open database over PostgreSQL, Flight SQL and HTTP; its ClickBench lead over DuckDB is a long-lived process, not a faster engine.

| | |
|---|---|
| **Beats** | DuckDB itself: the DuckDB CLI on the same database file in ClickBench, started afresh for every query |
| **Claimed result** | No speed claim by the project. ClickBench, c6a.4xlarge, DuckDB 2.0.0 with the DuckFlight extension v0.1.17 (2026-11-13) queried over Arrow Flight SQL vs the DuckDB CLI (2026-11-10): 21.73 vs 25.08 s summed hot (1.15x) and 116.27 vs 114.87 s cold (level), 1.53x faster hot and 1.01x slower cold by geometric mean of (10 ms + time) ratios, faster hot on 42 of 43 queries by 15 ms to 0.32 s (median 52 ms), and 1.52x against DuckDB's 2026-11-12 run (derived from page data). On the 192-vCPU c6a.metal and c7a.metal-48xl the hot gain is 1.74x and 1.81x by geometric mean with summed cold times level (derived from page data). Against ClickBench's DuckDB (memory) entry, a long-lived DuckDB server with the table in memory (2026-05-11), DuckFlight is level hot: 21.73 vs 22.08 s summed and 1.02x by geometric mean (derived from page data) |
| **Workload** | ClickBench: 43 SQL queries over the 100-million-row hits table loaded into a DuckDB database file, three runs each; the server is restarted and OS caches dropped before each cold run, and DuckFlight's hot runs reuse the running server, while DuckDB's entry runs every query in a new CLI process timed with .timer. |
| **Metric** | query time (cold and hot) |
| **Hardware** | AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB, 500 GB gp2); also c6a.metal (192 vCPU) and c7a.metal-48xl |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | DuckDB 2.0.0 CLI with DuckFlight v0.1.17 (core v0.1.21); client: Apache Arrow's Rust flight_sql_client 60.0.0 built with Rust 1.99.0 |
| **Measured** | 2026-11-13 |
| **Last commit** | 2026-12-06 |
| **Platforms** | DuckDB 2.0.1 (DuckFlight 0.2.7), 2.0.0 and 1.5.6 (older releases) on Linux and macOS, amd64 and arm64; no Windows, WebAssembly or musl |
| **Install** | In DuckDB: install duckflight from community; load duckflight; then select * from duckflight_serve('postgres', '127.0.0.1:5433') |
| **Links** | [repository](https://github.com/sidequery/duckflight-extension) · [documentation](https://github.com/sidequery/duckflight-extension/blob/bdb0ba3310687da8fc2069ec0ce14084b2842543/README.md) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/duckflight/results/20261113/c6a.4xlarge.json) |

## Verdict

DuckFlight makes no speed claim; it turns a DuckDB process into a PostgreSQL, Flight SQL and HTTP server, and its queries run on DuckDB 2.0.0. Its ClickBench lead over DuckDB (1.53x by geometric mean of hot times on a c6a.4xlarge, 1.15x by summed hot time, level cold) comes from keeping one DuckDB process and its buffer pool alive between runs, while ClickBench's DuckDB entry starts a new CLI for every run. ClickBench's own long-lived DuckDB server entry is level with DuckFlight hot.

**Why tier B:** ClickBench's public harness on stated machines, with DuckFlight's versions, release checksums and client pinned; the result was produced by the extension's authors' harness but published and comparable with DuckDB's own entry on the same machine type.

## Use it when

- You want several clients (psql, BI tools, ADBC or another DuckDB) to query one live DuckDB database without exporting it

## Skip it when

- You want DuckDB queries to run faster: keep a DuckDB connection open in your own process instead
- You need open source throughout: the core is a closed binary

## How it is fast

It is not a faster engine: every query runs on the DuckDB that loaded the extension. As a server it keeps one DuckDB process, with its buffer pool and catalog loaded, alive between queries, so repeated queries skip the start-up and cache warm-up that a new DuckDB CLI process pays. Results go to clients as Arrow over Flight SQL.

## What it costs

- Adds a network server, an account store and authentication to the DuckDB process; non-loopback listeners require TLS
- Results cross a network protocol (Flight SQL or PostgreSQL wire), which costs time against an in-process connection
- Depends on a closed-source core binary loaded at run time

## Problems with the evidence

- ClickBench's DuckDB entry times each query in a new CLI process, so its hot runs start with an empty DuckDB buffer pool; ClickBench defines hot runs as following a first run that is 'supposed to populate all database and operating system caches'
- ClickBench's geometric mean adds 10 ms to every time, so saving a few tens of milliseconds on queries that take tens of milliseconds counts for much more than in summed time
- The DuckDB (memory) comparison is against an older DuckDB from May 2026 holding the table in memory, not the same file
- ClickBench lists DuckFlight as proprietary because the core is closed source; the extension's harness states no query-result cache is enabled

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> DuckFlight is a DuckDB extension that turns the database you already have open into a server.
>
> — [github.com/sidequery/duckflight-extension/blob/bdb0ba3310687da8fc20…](https://github.com/sidequery/duckflight-extension/blob/bdb0ba3310687da8fc2069ec0ce14084b2842543/README.md)

> Sidequery also licenses the bundled core binaries under MIT; the core source code remains private and is not covered by that license.
>
> — [github.com/sidequery/duckflight-extension/blob/bdb0ba3310687da8fc20…](https://github.com/sidequery/duckflight-extension/blob/bdb0ba3310687da8fc2069ec0ce14084b2842543/README.md)

> language: Rust
>
> — [github.com/sidequery/duckflight-extension/blob/bdb0ba3310687da8fc20…](https://github.com/sidequery/duckflight-extension/blob/bdb0ba3310687da8fc2069ec0ce14084b2842543/description.yml)

> No query-result cache or workload-specific tuning is enabled.
>
> — [github.com/sidequery/duckflight-extension/blob/bdb0ba3310687da8fc20…](https://github.com/sidequery/duckflight-extension/blob/bdb0ba3310687da8fc2069ec0ce14084b2842543/benchmarks/clickbench/README.md)

> DuckDB 2.0.0 with the Duckflight extension v0.1.17 (core-v0.1.21), queried using Apache Arrow's Rust client 60.0.0. The extension contains a proprietary core.
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/duckflight/README.md)

> The shared ClickBench driver restarts the server and clears OS caches before each cold run. Warm runs retain the server.
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/duckflight/README.md)

> "system": "Duckflight", "date": "2026-11-13", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/duckflight/results/20261113/c6a.4xlarge.json)

> "system": "DuckDB", "date": "2026-11-10", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/duckdb/results/20261110/c6a.4xlarge.json)

> "system": "DuckDB", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/duckdb/results/20261112/c6a.4xlarge.json)

> out=$(duckdb -no-agent hits.db -c ".timer on" -c "$query" 2>/tmp/duckdb.err.$$)
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/duckdb/query)

> "system": "DuckDB (memory)", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/duckdb-memory/results/20260511/c6a.4xlarge.json)

> Each /query runs against a long-lived DuckDB connection that holds the hits table in compressed memory
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/duckdb-memory/server.py)

> 1. Hot runs. This is the second and third run of each query. As the previous first run is supposed to populate all database and operating system caches, the two hot runs are expected to be the fastest runs overall.
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/README.md)

> All tests were originally run on AWS c6a.4xlarge EC2 VMs with 500 GB gp2 disks.
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/README.md)

</details>
