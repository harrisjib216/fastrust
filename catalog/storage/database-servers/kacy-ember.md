# Ember (Redis-compatible distributed cache)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust Redis-compatible cache with Raft and sharding; 1.8-1.9x Redis in redis-benchmark, but behind Redis on mixed memtier workloads and p99 latency.

| | |
|---|---|
| **Beats** | Redis (Ubuntu's apt redis-server, persistence off) and Dragonfly (latest release binary) |
| **Claimed result** | GCP c2-standard-8, redis-benchmark (50 clients, 8 threads), 64B values, P=16, Ember vs Redis vs Dragonfly: SET 1,789,428 vs 962,615 vs 829,487; GET 2,004,480 vs 1,112,355 vs 896,857 (1.9x and 1.8x vs Redis, 2.2x vs Dragonfly). memtier_benchmark 64B P=16: GET 1,154,265 vs 350,831 vs 327,923; mixed 1:10 1,123,225 vs 1,149,125 (Redis) vs 325,731; 1KB GET 472,169 vs 655,053 (Redis). p99 at P=1: SET 1.247ms vs 0.647ms (Redis), GET 1.167ms vs 0.623ms. |
| **Workload** | redis-benchmark with 100k requests, 50 clients and 8 threads at 3B, 64B and 1KB values and pipeline depths 1 and 16; memtier_benchmark with 4 threads and 12 clients per thread for SET, GET and 1:10 and 1:1 mixes; latency, memory per key, AOF and encryption runs. |
| **Metric** | requests/sec; p99 latency |
| **Hardware** | GCP c2-standard-8 (8 vCPU Intel Xeon @ 3.10GHz) |
| **OS** | Ubuntu 22.04 |
| **Toolchain** | Release profile with LTO and codegen-units 1; rustc not stated |
| **Measured** | 2026-02 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Single static binary; Docker image and Homebrew (macOS, Linux) |
| **Install** | docker run -p 6379:6379 ghcr.io/kacy/ember:latest (or brew tap kacy/ember) |
| **Links** | [repository](https://github.com/kacy/ember) · [documentation](https://emberdb.com) · [benchmark](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md) |

## Verdict

With redis-benchmark at pipeline depth 16 Ember was 1.8-1.9x Redis and about 2.2x Dragonfly on 64-byte values. Under memtier_benchmark it led on 64-byte GETs (about 3.3x) and was level on SETs, but Redis was ahead on both mixed read/write ratios and on 1KB GETs, and Redis had the lowest p99 latency in every memtier latency table. The author calls the comparisons 'with a grain of salt' and Ember primarily a learning project.

**Why tier C:** First-party; benchmark scripts and a CSV of raw results are in the repository and the GCP instance is named, but no Redis, Dragonfly or rustc versions are recorded and Redis runs with its default single-threaded configuration.

## Use it when

- Pipelined, read-heavy GET/SET traffic on a multi-core box where one Redis process is CPU-bound
- You want built-in protobuf values, gRPC or vector search next to a Redis-compatible API

## Skip it when

- Mixed read/write workloads or tail latency matter: Redis was ahead in memtier
- Production systems: the author recommends Redis or Dragonfly for anything resembling production use

## How it is fast

Shared-nothing sharding by core: keys are partitioned across per-core shards so pipelined commands run on all eight cores, where Redis executes commands on a single thread.

## What it costs

- About 150 commands against Redis's 200+; no Lua scripting
- Slightly more memory per key than Redis (180 vs 173 bytes)

## Problems with the evidence

- The headline ratios come from redis-benchmark; memtier_benchmark results are mixed
- Redis and Dragonfly versions aren't recorded, and Redis ran with default settings (no io-threads)
- Several redis-benchmark figures (99,900, 199,203, 199,600) look like the resolution limit of a 100k-request run rather than server capacity

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> tested on GCP c2-standard-8 (8 vCPU Intel Xeon @ 3.10GHz), Ubuntu 22.04.
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> #### redis-benchmark (100k requests, 50 clients, 8 threads)
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> | SET (64B, P=16) | **1,789,428** | 962,615 | 829,487 |
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> | GET (64B, P=16) | **2,004,480** | 1,112,355 | 896,857 |
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> | ember | **1.9x** | **1.8x** | beats redis at all value sizes and pipeline depths |
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> | ember | **2.2x** | **2.2x** | consistent wins across value sizes |
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> #### memtier_benchmark (4 threads, 12 clients/thread, 10k req/client)
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> | GET (64B, P=16) | **1,154,265** | 350,831 | 327,923 |
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> | mixed 1:10 (64B, P=16) | 1,123,225 | **1,149,125** | 325,731 |
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> | GET (1KB, P=16) | 472,169 | **655,053** | 190,791 |
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> ### latency (P=1, 48 clients, memtier_benchmark)
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> | server | p99 SET | p99 GET |
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> | ember | 1.247ms | 1.167ms |
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> | redis | 0.647ms | 0.623ms |
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> **important caveat**: these benchmarks should be taken with a grain of salt.
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/README.md)

> sudo apt-get install -y build-essential git redis-server unzip
>
> — [github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b…](https://github.com/kacy/ember/blob/0f8db3e28f1c96b82af1d76b4aa149952fa2e92b/bench/setup-vm.sh)

</details>
