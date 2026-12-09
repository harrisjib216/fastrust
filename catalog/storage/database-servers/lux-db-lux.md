# Lux (Redis-compatible database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Sharded, multi-threaded Redis-protocol database whose withdrawn 2026 benchmark beat Redis only on deeply pipelined single-key commands.

| | |
|---|---|
| **Beats** | Redis 8.6.1 (redis-benchmark, 50 clients) |
| **Claimed result** | SET, redis-benchmark, median of 10 runs: pipeline 1 264K vs 286K ops/s (0.92x); pipeline 16 3.44M vs 2.07M (1.66x); pipeline 256 18.2M vs 2.99M (6.09x); pipeline 512 20.4M vs 2.98M (6.85x). Pipeline 64, MSET (10 keys): 197K vs 727K (0.27x) |
| **Workload** | redis-benchmark with 50 clients and 1M requests per test, one server at a time, SET at pipeline depths 1 to 512 plus a per-command table at depths 64 and 1. |
| **Metric** | throughput (ops/s) |
| **Hardware** | Intel i9-14900K, 128GB RAM |
| **OS** | Ubuntu 24.04 |
| **Measured** | 2026-03-16 |
| **Last commit** | 2026-10-06 |
| **Platforms** | Linux, macOS; Docker image |
| **Install** | Docker image or build from source (the lux name on crates.io is an unrelated crate) |
| **Links** | [repository](https://github.com/lux-db/lux) · [documentation](https://luxdb.dev) · [benchmark](https://github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083/BENCHMARKS.md) |

## Verdict

The March 2026 BENCHMARKS.md does show 6.09x Redis's SET throughput at pipeline depth 256, but at pipeline 1, where most application traffic is, SET was 0.92x and the per-command table 0.96x to 1.15x, and MSET was 0.27x at depth 64. In August 2026 the project deleted BENCHMARKS.md, and its README now says it publishes no comparative claims without pinned versions, hardware and raw results.

**Why tier C:** First-party file with the CPU and Redis version stated but no harness, build flags or raw data, since withdrawn by the project.

## Use it when

- Clients pipeline heavily and Redis is CPU-bound on one core
- You want its built-in tables, vectors and time series behind a Redis protocol

## Skip it when

- Traffic is mostly unpipelined request/response: the project's own numbers were at parity with Redis
- Multi-key commands such as MSET matter: they were several times slower

## How it is fast

Keys map to shards behind parking_lot RwLocks on a Tokio runtime, and commands in a pipeline that hit the same shard are executed as one batch under one lock acquisition, so throughput scales with pipeline depth and cores where Redis runs commands one at a time on one thread.

## What it costs

- Cross-shard and multi-key commands take several locks
- Young project; compatibility is documented as a subset of Redis

## Problems with the evidence

- The project removed these numbers in August 2026 and now publishes no comparative claims
- Redis ran with default single-threaded I/O on a 32-thread CPU
- redis-benchmark ran on the same machine as the server
- Earlier README versions quoted Redis 7 and Lux 0.4 with a different table; numbers moved between releases

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> All benchmarks run with `redis-benchmark`, 50 clients, 1M requests per test. Sequential runs (one server at a time) on a 32-core Intel i9-14900K, 128GB RAM, Ubuntu 24.04.
>
> — [github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083…](https://github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083/BENCHMARKS.md)

> | 1 | 264K | 286K | 0.92x | | 16 | 3.44M | 2.07M | **1.66x** |
>
> — [github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083…](https://github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083/BENCHMARKS.md)

> | 256 | **18.2M** | 2.99M | **6.09x** | | 512 | **20.4M** | 2.98M | **6.85x** |
>
> — [github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083…](https://github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083/BENCHMARKS.md)

> | MSET (10 keys) | 197K | 727K | 0.27x |
>
> — [github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083…](https://github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083/BENCHMARKS.md)

> | SPOP | 289K | 301K | 0.96x |
>
> — [github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083…](https://github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083/BENCHMARKS.md)

> | RPUSH | 295K | 257K | **1.15x** |
>
> — [github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083…](https://github.com/lux-db/lux/blob/489c7613eb678599311d30e9c6fa65b007282083/BENCHMARKS.md)

> At pipeline depth 256, Lux hits **10.5 million SET ops/sec**. That's 5.6x faster than Redis.
>
> — [github.com/lux-db/lux/blob/5cae6d3623427c6e75377e29899f1623e97080c2…](https://github.com/lux-db/lux/blob/5cae6d3623427c6e75377e29899f1623e97080c2/README.md)

> Lux does not publish comparative performance claims from this repository without pinned versions, configurations, hardware, raw results, and reproducible commands.
>
> — [github.com/lux-db/lux/blob/759c027d52ae52422a9fe03f2b0a4fcf9dae88a9…](https://github.com/lux-db/lux/blob/759c027d52ae52422a9fe03f2b0a4fcf9dae88a9/README.md)

</details>
