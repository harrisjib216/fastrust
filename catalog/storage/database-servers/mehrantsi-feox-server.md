# FeOx Server (Redis-compatible server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Redis-protocol server on the FeOxDB engine; about 2x Redis's pipelined throughput on a 16-core Mac, against a Redis of unstated version and configuration.

| | |
|---|---|
| **Beats** | Redis (version and configuration not stated) |
| **Claimed result** | memtier_benchmark on macOS (16 cores, 50 clients, pipeline 16), FeOx vs Redis ops/sec: 50% SET/50% GET 2,980,228 vs 1,492,622 (2.0x, p50 1.09ms vs 2.08ms); 25% SET/75% GET 3,002,196 vs 1,601,475 (1.9x); 10% SET/90% GET 2,785,080 vs 1,370,185 (2.0x); PUBLISH 138,000 vs 142,857 (0.97x). redis-benchmark (1M random keys, 50 clients, pipeline 64): SET 3,952,569 vs 1,538,461 (2.6x), GET 5,025,125 vs 2,004,008 (2.5x). |
| **Workload** | memtier_benchmark cache, session-store and content-cache mixes plus PUBLISH (100K requests per client), and redis-benchmark SET and GET over 1M random keys. |
| **Metric** | operations/sec; p50 latency |
| **Hardware** | Mac with 16 cores (model not stated) |
| **OS** | macOS |
| **Measured** | 2025-09 |
| **Last commit** | 2025-12-08 |
| **Platforms** | Not stated; benchmarked on macOS |
| **Install** | cargo install feox-server |
| **Links** | [repository](https://github.com/mehrantsi/feox-server) · [documentation](https://feoxdb.com) · [benchmark](https://github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa25b77bd5ddc6/README.md) |

## Verdict

Throughput was 1.9-2.0x Redis on memtier mixes and 2.5-2.6x on redis-benchmark with 64-deep pipelines, but the run was on a 16-core Mac against a Redis whose version, io-threads and persistence settings aren't given, so it mostly compares a thread-per-core server with Redis's single command thread; pub/sub was slightly slower (0.97x), and no scripts or raw results are published.

**Why tier C:** First-party README tables with client parameters; the machine is described only as macOS with 16 cores, there is no Redis version or configuration, no rustc version, and no benchmark scripts.

## Use it when

- Cache-style GET/SET traffic on many-core machines where a single Redis instance is CPU-bound and you don't want to shard

## Skip it when

- You need Redis features beyond its command subset (Lua, streams, modules, cluster)
- Pub/sub-heavy workloads, where it matched Redis rather than beating it

## How it is fast

Thread-per-core request handling over FeOxDB's lock-free in-memory structures spreads pipelined GET/SET traffic across all cores, where Redis executes commands on one main thread.

## What it costs

- Covers a subset of Redis commands

## Problems with the evidence

- No Redis version, io-threads, persistence or eviction settings
- Only medians/p50 latencies; no repeat counts or scripts
- Laptop-class macOS run rather than a Linux server

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Testing with `memtier_benchmark` on macOS (16 cores, 50 clients, 100K requests, pipeline 16):
>
> — [github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa2…](https://github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa25b77bd5ddc6/README.md)

> | **Cache Simulation** (50% SET, 50% GET) | 2,980,228 | 1,492,622 | **2.0x** | 1.09ms | 2.08ms |
>
> — [github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa2…](https://github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa25b77bd5ddc6/README.md)

> | **Session Store** (25% SET, 75% GET) | 3,002,196 | 1,601,475 | **1.9x** | 1.06ms | 1.91ms |
>
> — [github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa2…](https://github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa25b77bd5ddc6/README.md)

> | **Content Cache** (10% SET, 90% GET) | 2,785,080 | 1,370,185 | **2.0x** | 1.13ms | 2.27ms |
>
> — [github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa2…](https://github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa25b77bd5ddc6/README.md)

> | **Pub/Sub** (PUBLISH only) | 138,000 | 142,857 | 0.97x | 0.047ms | 0.039ms |
>
> — [github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa2…](https://github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa25b77bd5ddc6/README.md)

> Testing with `redis-benchmark` (1M random keys, 50 clients, pipeline 64):
>
> — [github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa2…](https://github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa25b77bd5ddc6/README.md)

> | **SET** | 3,952,569 | 1,538,461 | **2.6x** |
>
> — [github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa2…](https://github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa25b77bd5ddc6/README.md)

> | **GET** | 5,025,125 | 2,004,008 | **2.5x** |
>
> — [github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa2…](https://github.com/mehrantsi/feox-server/blob/8871393633109255eafbd404ebaa25b77bd5ddc6/README.md)

</details>
