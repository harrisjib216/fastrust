# KiviDB (Redis-compatible server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `AGPL-3.0-only` · 🟢 active

> Multi-threaded Redis-protocol server that independently measured about 8.6x the throughput of single-threaded Redis 8.10 on a 64-core machine.

| | |
|---|---|
| **Beats** | Redis 8.10 (official image, default single-threaded I/O) and Valkey 9.1 |
| **Claimed result** | warefeats, SET/GET 1:10, 100-byte values, 200 connections: pipeline 1 KiviDB 1.51M ops/s vs Redis 176K and Valkey 177K (about 8.6x, derived from page data); pipeline 30 KiviDB 22.46M vs Redis 1.48M; 10 KB values both network-bound at about 3.7 times Redis. First-party bare metal, GET at pipeline 16: 21.24M vs 2.36M (9.0x) |
| **Workload** | memtier_benchmark 2.5.1 SET/GET mixes (1:10) with 100-byte and 10 KB values, pipeline depth 1 and 30, 200 connections, preloaded keyspace, persistence off; 10 measured passes after 2 warm-ups. |
| **Metric** | throughput (ops/s) and p99 latency |
| **Hardware** | AWS c7g.metal (Graviton3, 64 cores) for the server, c7g.16xlarge client |
| **OS** | Linux (Docker, host networking) |
| **Toolchain** | KiviDB 1.2.0 release |
| **Measured** | 2026-11-05 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux (io_uring), with apt packages and Docker images |
| **Install** | apt install kividb, Docker image, or cargo install kividb |
| **Links** | [repository](https://github.com/kividbio/kividb) · [documentation](https://kividb.io) · [benchmark](https://warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonfly-vs-kividb/) |

## Verdict

An independent run on a 64-core Graviton3 measured KiviDB 1.2.0 at 1.51M ops/s against Redis's 176K on a non-pipelined SET/GET mix, about 8.6x (derived from page data), and 22.46M against 1.48M at pipeline depth 30. That matches the project's own bare-metal result of 9.0x on pipelined GETs. The gap is against Redis as shipped, with io-threads 1, on a machine where KiviDB runs 62 worker threads.

**Why tier B:** Measured by warefeats, which KiviDB lists under reviews written by others, with the machines, versions, configuration and ten passes per cell published; the project's own bare-metal numbers agree.

## Use it when

- A Redis workload is CPU-bound on one core and you have many cores
- You want Redis-protocol vector and full-text search in the same server

## Skip it when

- Redis with io-threads, Redis Cluster or Garnet already meets your throughput: the project's own tables show Garnet ahead on pipelined SET and MSET
- You can't accept AGPL-3.0 licensing

## How it is fast

The keyspace is sharded across worker threads (by default the core count minus two) that serve connections over io_uring, so commands on different keys run in parallel where Redis executes them on one thread.

## What it costs

- AGPL-3.0 licence
- Uses all cores by default, which matters on shared hosts
- Young compared with Redis: compatibility differences are listed in its docs

## Problems with the evidence

- Redis and Valkey ran with their default io-threads 1; enabling I/O threads was not measured
- At pipeline 30 the client was near saturation for KiviDB (72% CPU), so its number is a floor
- The project's own Azure suite shows Garnet faster on pipelined SET and MSET, Redis Cluster on HSET and INCR, and Dragonfly lower in memory per key and p99 at small values

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Dragonfly 1.42M ops/s at the lowest p99 (0.41 ms); KiviDB 1.51M (0.45 ms), the most ops/s on every pass; Valkey 177K (2.10 ms); Redis 176K (2.11 ms)
>
> — [warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonf…](https://warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonfly-vs-kividb/)

> KiviDB 22.4M ops/s at pipeline 30, a floor with the client at 72% CPU; Dragonfly 17.1M; Redis 1.48M; Valkey 1.37M
>
> — [warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonf…](https://warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonfly-vs-kividb/)

> Candidate Value ( M ops/s ) Lowest pass ( M ops/s ) Highest pass ( M ops/s ) Passes Redis 1.48 1.48 1.48 10 Valkey 1.37 1.37 1.37 10 Dragonfly 17.10 16.87 17.30 10 KiviDB 22.46
>
> — [warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonf…](https://warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonfly-vs-kividb/)

> Both ran 3.7 times the throughput of Redis and Valkey at about a quarter of their p99
>
> — [warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonf…](https://warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonfly-vs-kividb/)

> Redis and Valkey ran their default single-threaded I/O (io-threads 1); turning on their I/O threads is a different benchmark.
>
> — [warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonf…](https://warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonfly-vs-kividb/)

> Published Nov 5, 2026 on AWS c7g.metal (engine) + c7g.16xlarge (client) , AWS Graviton3
>
> — [warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonf…](https://warefeats.com/posts/2026-11-05-kv-stores-redis-vs-valkey-vs-dragonfly-vs-kividb/)

> | `GET`, pipeline 16 | **21.24M** | 20.82M | 9.31M | 2.36M |
>
> — [github.com/kividbio/kividb/blob/8b479ec72f5f7e8d117f7c640d6aa1c38a0…](https://github.com/kividbio/kividb/blob/8b479ec72f5f7e8d117f7c640d6aa1c38a082555/docs/PERFORMANCE.md)

> Pipelined, KiviDB served 9.0× Redis's GETs and 9.2× its SETs
>
> — [github.com/kividbio/kividb/blob/8b479ec72f5f7e8d117f7c640d6aa1c38a0…](https://github.com/kividbio/kividb/blob/8b479ec72f5f7e8d117f7c640d6aa1c38a082555/docs/PERFORMANCE.md)

> Where KiviDB loses: Garnet is faster on `SET` at pipeline 16 and on `MSET`; Redis Cluster on `HSET` and `INCR`
>
> — [github.com/kividbio/kividb/blob/8b479ec72f5f7e8d117f7c640d6aa1c38a0…](https://github.com/kividbio/kividb/blob/8b479ec72f5f7e8d117f7c640d6aa1c38a082555/docs/PERFORMANCE.md)

> Written by others, not by the KiviDB project:
>
> — [github.com/kividbio/kividb/blob/8b479ec72f5f7e8d117f7c640d6aa1c38a0…](https://github.com/kividbio/kividb/blob/8b479ec72f5f7e8d117f7c640d6aa1c38a082555/docs/PERFORMANCE.md)

</details>
