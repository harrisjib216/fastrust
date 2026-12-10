# Redistill (Redis-compatible in-memory KV server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A multi-threaded Redis-protocol KV server; its 4.5x-over-Redis headline is one localhost memtier run against single-threaded Redis, and its own sweep shows SET parity and up to ~2x on GET.

| | |
|---|---|
| **Beats** | Redis 7.x (redis-server with persistence off, default single-threaded configuration); Dragonfly also in the table |
| **Claimed result** | memtier_benchmark on AWS c7i.16xlarge, 1:1 SET:GET, pipeline 30, 256-byte values: throughput 9.07M ops/s vs Redis 2.03M (4.5x) and Dragonfly 5.43M (1.7x); p50 0.479 ms vs 2.383 ms (5.0x), p99 1.215 vs 2.959 ms (2.4x), p99.9 1.591 vs 4.159 ms (2.6x). Raw JSON: Redis 19419.28 hits/s vs 995888.26 misses/s; Redistill 368172.39 hits/s vs 4169160.91 misses/s, so about 2% and 8% of GETs hit (derived from page data). redis-benchmark on c7i.8xlarge vs Redis: interactive (-c 1, -P 1) 39K vs 39K; production SET 2.08M vs 1.69M (+23%); production GET 2.05M vs 1.94M (+6%); extreme GET 5.32M vs 3.06M (+74%); ultra SET 2.74M vs 2.74M (equal); ultra GET 6.87M vs 3.47M (+98%) |
| **Workload** | Headline: memtier_benchmark with 8 threads x 20 clients, pipeline 30, 256-byte values, random keys (R:R), 1:1 SET:GET, 60 s per server, all three servers and the load generator on one c7i.16xlarge over localhost. Secondary: redis-benchmark SET and GET sweeps (-c 1 to 500, -P 1 to 128) against Redis on a c7i.8xlarge with Redistill's tuned shard and buffer settings. |
| **Metric** | throughput (ops/s) and client-side latency percentiles |
| **Hardware** | AWS c7i.16xlarge (Intel, 64 cores, 128 GB) for memtier; AWS c7i.8xlarge (32 cores) for redis-benchmark |
| **Toolchain** | cargo build --release with opt-level 3, fat LTO, codegen-units 1, panic = abort; jemalloc; rustc version not stated |
| **Last commit** | 2026-11-14 |
| **Platforms** | Linux (Docker image and source build) |
| **Install** | docker run -p 6379:6379 shahidontech/redistill:latest, or cargo build --release from the repository |
| **Links** | [repository](https://github.com/redistill-io/redistill) · [benchmark](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/README.md) |

## Verdict

The 9.07M vs 2.03M ops/s headline (4.5x) is one 60 s memtier run on a single 64-core box with the client on localhost, against a stock single-threaded redis-server with no I/O threads, and the raw JSON shows most GETs were misses (about 2% hits on Redis, 8% on Redistill, derived from page data). The project's own redis-benchmark table on a 32-core instance is far more modest: SET is 0 to 23% faster and equal at the heaviest setting, GET 6% to 98% faster, and a non-pipelined single client is a tie at 39K ops/s.

**Why tier C:** First-party, though described as an "independent comparison"; the memtier script and raw JSON results are in the repository and the instance type is named, but there is one run per server, no Redis version, and the rustc version is not stated.

## Use it when

- An ephemeral, read-heavy cache of strings or hashes where one big multi-core box should replace several Redis processes
- Pipelined GET-heavy traffic from many connections, where its own sweep shows +74% to +98% over Redis

## Skip it when

- You need lists, sets, sorted sets, streams, pub/sub, Lua or clustering; none are implemented
- Write-heavy or non-pipelined traffic: its own table shows SET equal to Redis at the heaviest setting and a tie for a single unpipelined client
- You compare against a tuned Redis: Redis's io-threads, or several Redis processes per host, were not tested

## How it is fast

A Tokio multi-threaded server over a sharded concurrent map (dashmap, 2048 shards by default) so every core serves requests, where stock redis-server executes commands on one thread. Persistence (RDB and AOF) is off by default, LRU timestamps are updated probabilistically (90% of updates skipped), counters are batched, and buffers are pooled; the command set is limited to strings, hashes, counters and TTLs.

## What it costs

- No persistence by default; enabling RDB or AOF is a separate path that the headline does not measure
- Approximate LRU from skipped timestamp updates
- Replication is asynchronous with manual promotion, and there is no cluster mode

## Problems with the evidence

- The README calls it an "independent comparison", but it is the project's own run and script
- Client and servers share one machine over localhost, which is not how a cache is deployed; one 60 s run per server, no repeats
- Redis was launched as plain redis-server with persistence off: no io-threads, no version recorded
- Random keys with no prefill: in the raw JSON about 98% of Redis GETs and 92% of Redistill GETs were misses (derived from page data), so the GET half mostly measures misses
- The two tables disagree in magnitude: 4.5x in the memtier headline, 0 to 98% in the redis-benchmark sweep
- The repository's own EC2 runbook notes that Redis and Dragonfly implement far more than Redistill and restricts comparisons to SET/GET/INCR

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Independent comparison on **AWS c7i.16xlarge** (Intel, 64 cores, 128GB RAM) using memtier_benchmark with production-like configuration:
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/README.md)

> - Duration: 60 seconds - Threads: 8, Connections: 160 (20 per thread) - Pipeline: 30, Data size: 256 bytes - Workload: 1:1 SET:GET ratio
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/README.md)

> | **Throughput** | 9.07M ops/s | 5.43M ops/s | 2.03M ops/s | **4.5x** | **1.7x** |
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/README.md)

> | **p50 Latency** | 0.479 ms | 0.807 ms | 2.383 ms | **5.0x faster** | **1.7x faster** | | **p99 Latency** | 1.215 ms | 1.975 ms | 2.959 ms | **2.4x faster** | **1.2x faster** | | **p99.9 Latency** | 1.591 ms | 2.559 ms | 4.159 ms | **2.6x faster** | **1.6x faster** |
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/README.md)

> redis-server --port 6379 --save "" --appendonly no &
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/tests/benchmarks/memtier_benchmark.sh)

> --server=localhost \
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/tests/benchmarks/memtier_benchmark.sh)

> --key-pattern=R:R \         --ratio=1:1 \         --test-time=60 \
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/tests/benchmarks/memtier_benchmark.sh)

> ,"Ops/sec": 2030615.08 			,"Hits/sec": 19419.28 			,"Misses/sec": 995888.26
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/tests/benchmarks/benchmark_results_memtier/results_Redis.json)

> ,"Ops/sec": 9074666.59 			,"Hits/sec": 368172.39 			,"Misses/sec": 4169160.91
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/tests/benchmarks/benchmark_results_memtier/results_Redistill.json)

> | Interactive (-c 1, -P 1) | 39K ops/s | 39K ops/s | Similar | | Production SET (-c 50, -P 16) | 2.08M ops/s | 1.69M ops/s | **+23%** ✅ | | Production GET (-c 50, -P 16) | 2.05M ops/s | 1.94M ops/s | **+6%** ✅ |
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/docs/BENCHMARKS.md)

> | Extreme GET (-c 100, -P 64) | 5.32M ops/s | 3.06M ops/s | **+74%** 🚀 | | Ultra SET (-c 500, -P 128) | **2.74M ops/s** | **2.74M ops/s** | **Equal** ✅ | | Ultra GET (-c 500, -P 128) | **6.87M ops/s** | **3.47M ops/s** | **+98%** 🚀 |
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/docs/BENCHMARKS.md)

> Comprehensive benchmarks on **AWS c7i.8xlarge** (Intel, 32 cores) with optimal configuration using redis-benchmark.
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/docs/BENCHMARKS.md)

> > **Fairness note.** Redis and Dragonfly implement far more than Redistill.
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/bench/EC2_RUNBOOK.md)

> [profile.release] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/Cargo.toml)

> **Optional persistence** - RDB snapshots and/or AOF (append-only file) with configurable fsync; both disabled by default for max performance
>
> — [github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f7…](https://github.com/redistill-io/redistill/blob/5ff223f8e5afd745c7fd040825f768adb79a94a2/README.md)

</details>
