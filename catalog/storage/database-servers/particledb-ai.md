# ParticleDB (database for AI agents, pdb_segment columnar tables)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · No open-source license · `Rust (closed source; per the tags on its ClickBench entry)` · 🟢 active

> Closed-source relational, key-value and vector database for AI agents; on ClickBench its columnar tables beat DuckDB 2.4x hot and match ClickHouse on big machines.

| | |
|---|---|
| **Beats** | ClickHouse and DuckDB with their native storage on ClickBench; ParticleDB itself publishes no speed comparison |
| **Claimed result** | No published speed claim: "This page publishes methodology, not a leaderboard placement" and "This documentation revision does not carry forward comparative headlines without a matching, reproducible result bundle." ClickBench c6a.4xlarge, ParticleDB 1.1.19-rc.16 (2026-11-04): load 148 s, data 9382752256 bytes, with 12.16 s summed hot and 60.71 s cold (derived from page data). Against ClickHouse (2026-12-09, 9.23 and 82.86 s) it is 1.27x slower hot, faster on 13 of 43 hot queries, and 2.99x faster cold by ClickBench's geometric mean of (10 ms + time) ratios, and against DuckDB (2026-11-12, 25.35 and 115.08 s) it is 2.38x faster hot and 1.83x faster cold, faster on 38 of 43 hot queries (derived from page data). On c8g.metal-48xl (load 37 s): 1.71 vs 1.44 s summed hot against ClickHouse, level by geometric mean (1.00x), and 4.38x faster cold, and 2.55x faster hot and 3.63x faster cold than DuckDB (derived from page data). On c6a.metal it is 1.54x slower hot and 3.10x faster cold than ClickHouse (derived from page data). |
| **Workload** | ClickBench: the 100-million-row hits table loaded by the bundled native CLI into a durable pdb_segment table (load includes CREATE, COPY, verification of the row count and sync), then 43 SQL queries through the native client, timed client-side including the full result transfer; three runs each, the first after database shutdown, page-cache drop and restart, with query-result caching disabled. |
| **Metric** | query time (cold and hot), load time, data size |
| **Hardware** | AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB), c6a.metal and c8g.metal-48xl (192 vCPU Graviton4, 384 GiB), 500 GB gp2 |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | ParticleDB 1.1.19-rc.16 release binary, SHA-256 pinned, release defaults for memory and parallelism, C collation; ClickHouse and DuckDB from their install scripts |
| **Measured** | 2026-11-04 |
| **Platforms** | Linux ARM64 and x86-64 (AVX2) binaries; SDKs for many languages; PostgreSQL wire, Redis, HTTP and gRPC interfaces |
| **Install** | curl -fsSL https://get.particledb.ai \| bash (free edition under the ParticleDB License) |
| **Links** | [documentation](https://particledb.ai/docs/) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/particledb/results/20261104/c6a.4xlarge.json) |

## Verdict

ParticleDB makes no speed claim: its benchmark pages publish methodology only and say they do not carry forward comparative headlines. ClickBench's runs of the 1.1.19-rc.16 release candidate are nonetheless notable: on a c6a.4xlarge it answered the 43 queries 2.4x faster hot and 1.8x faster cold than DuckDB by geometric mean, and 3.0x faster cold than ClickHouse, which stayed 1.27x faster hot. On a 192-vCPU c8g.metal-48xl it was level with ClickHouse hot, 4.4x faster cold, and 2.6x faster than DuckDB hot.

**Why tier B:** ClickBench's scripts pin the release-candidate binary by SHA-256 and its results are committed to ClickHouse's repository with machine and date; the entry was written by ParticleDB's authors and the engine is closed. There is no first-party comparison to weigh.

## Use it when

- You are evaluating ParticleDB as an application database and want to know whether it can also serve analytics: on ClickBench it outran DuckDB and matched ClickHouse on large machines
- Cold, first-query latency matters: it was 3x to 4.4x faster cold than ClickHouse

## Skip it when

- You need a GA, production-ready release: the measured build is a release candidate and its docs say it is not ready for production data
- You need open source: the server is under the ParticleDB License, only the SDKs are MIT
- You want the fastest hot analytics on a mid-size machine: ClickHouse was 1.27x faster hot on a c6a.4xlarge and 1.54x on a c6a.metal

## How it is fast

ParticleDB stores analytical tables as pdb_segment column segments, compressed to about 9.4 GB for the hits table against ClickHouse's 9.0 GB and DuckDB's 20.5 GB, and executes queries in columnar, parallel form inside one server that also serves transactions, key-value commands and vector search. Its cold runs are strong because it reads a compact native format after a restart; how its executor works is not documented.

## What it costs

- Proprietary server licence
- A broad multi-model server (SQL, key-value, vectors, Python functions) with several listeners, rather than a focused analytical engine

## Problems with the evidence

- ParticleDB makes no performance claim; this entry records ClickBench's results, which the vendor's own methodology page says should not be read as a ranking without the dated comparison view
- The measured build, 1.1.19-rc.16, is a release candidate; later candidates were published after the runs
- The ClickBench entry was submitted by ParticleDB and uses a C collation and durable segment tables, documented in its README
- The Rust implementation is stated only through the tags on ParticleDB's ClickBench entry
- ParticleDB runs are from November 2026 and ClickHouse's from December 2026

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> This page publishes methodology, not a leaderboard placement.
>
> — [particledb.ai/benchmarks/clickbench/](https://particledb.ai/benchmarks/clickbench/)

> This documentation revision does not carry forward comparative headlines without a matching, reproducible result bundle.
>
> — [particledb.ai/benchmarks/overview/](https://particledb.ai/benchmarks/overview/)

> ParticleDB Free edition under the ParticleDB License. SDKs MIT licensed.
>
> — [particledb.ai/](https://particledb.ai/)

> is not yet GA or ready for production data.
>
> — [particledb.ai/benchmarks/clickbench/](https://particledb.ai/benchmarks/clickbench/)

> [ParticleDB](https://particledb.ai) is a proprietary database for AI agents and applications. This entry uses `1.1.19-rc.16` with durable `pdb_segment` tables.
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/particledb/README.md)

> - Query-result caching is disabled.
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/particledb/README.md)

> "Rust",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/particledb/template.json)

> VERSION=1.1.19-rc.16
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/particledb/config.sh)

> "system": "ParticleDB", "date": "2026-11-04", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/particledb/results/20261104/c6a.4xlarge.json)

> "load_time": 148, "data_size": 9382752256,
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/particledb/results/20261104/c6a.4xlarge.json)

> "system": "ParticleDB", "date": "2026-11-04", "machine": "c8g.metal-48xl",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/particledb/results/20261104/c8g.metal-48xl.json)

> "load_time": 37,
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/particledb/results/20261104/c8g.metal-48xl.json)

> "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/particledb/results/20261104/c6a.metal.json)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse/results/20261209/c6a.4xlarge.json)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c8g.metal-48xl",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse/results/20261209/c8g.metal-48xl.json)

> "system": "DuckDB", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/results/20261112/c6a.4xlarge.json)

> "system": "DuckDB", "date": "2026-11-10", "machine": "c8g.metal-48xl",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/results/20261110/c8g.metal-48xl.json)

</details>
