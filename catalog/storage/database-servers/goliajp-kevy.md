# kevy (pure-Rust, Redis-compatible key-value server, also embeddable)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Redis-protocol server in pure Rust: 1.35x-2.6x Redis 8.10 and about 2-3.5x valkey 9.1 throughput on 4 cores, pipelined, in a careful first-party run.

| | |
|---|---|
| **Beats** | Redis 8.10.2 (with io-threads) and valkey 9.1.2; Dragonfly 2.0.0 also measured |
| **Claimed result** | GET 8,726,283 vs 5,467,748 ops/s (Redis 8.10.2, 1.57x–1.60x); SET ≥ 7,409,590 vs 2,861,941 (≥ 2.47x–2.62x); LPUSH 1.35x (narrowest); vs valkey 9.1.2 lower bounds 1.93x to 3.53x |
| **Workload** | redis-benchmark with 50 clients and pipeline depth 16 over TCP loopback, GET/SET/INCR/SADD/HSET/LPUSH/ZADD, each engine on 4 pinned cores. |
| **Metric** | throughput (commands per second, server-side counter) |
| **Hardware** | 16-core Linux x86_64 machine; 4 cores per engine, 4 other cores for the load generator |
| **OS** | Linux (io_uring) |
| **Toolchain** | stable Rust, release build; redis-benchmark |
| **Measured** | 2026-10-01 |
| **Last commit** | 2026-10-03 |
| **Platforms** | Linux (io_uring), with portable fallbacks; embeddable library |
| **Install** | cargo install kevy, or the Docker image |
| **Links** | [repository](https://github.com/goliajp/kevy) · [documentation](https://docs.rs/kevy) · [benchmark](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/PERFORMANCE.md) |

## Verdict

PERFORMANCE.md gives each engine the same 4 pinned cores on a 16-core Linux box, drives it with redis-benchmark -c 50 -P 16 from four other cores, reads throughput from each server's own command counter and reports per-cell medians of 15 windows with 99% paired bootstrap intervals. kevy 7.0.0 served GET at 8,726,283 ops/s against 5,467,748 for Redis 8.10.2 (1.57x-1.60x) and 4,041,855 for valkey; the narrowest margin is LPUSH at 1.35x over Redis, and against valkey the lower bounds run 1.93x-3.53x. The authors flag where the load generator, not the engine, set a number, and note they revised earlier, larger ratios down after finding redis-benchmark's own rate was quantized. Every number is pipelined over loopback, Redis keeps only 2.3-3.4 of its 4 cores busy, and kevy makes about ten times Redis's system calls per command on LPUSH.

**Why tier C:** First-party, though unusually careful: scripts, pinned competitor versions, core pinning and confidence intervals are published, but the CPU model is not named.

## Use it when

- A Redis-compatible cache or store is CPU-bound on a multi-core Linux box
- You want the same store embedded in-process and served over RESP

## Skip it when

- You rely on Redis modules, cluster mode or ecosystem features kevy does not implement
- Latency at pipeline depth 1 matters most: only pipelined throughput is published for 7.0

## How it is fast

A thread-per-core, shared-nothing reactor (io_uring on Linux) in which each thread owns a shard of the keyspace and forwards foreign keys over SPSC rings, built on its own dependency-free hash map and byte types; it spends fewer instructions and cycles per command than Redis on every measured verb but LPUSH.

## What it costs

- About ten times Redis's system calls per command on LPUSH

## Problems with the evidence

- All 7.0 numbers are pipelined (-P 16) over loopback; Redis uses only 2.3-3.4 of its 4 cores
- First-party; CPU model not named

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | GET | 8,726,283 | 5,467,748 | 4,041,855 | ≥ 3,364,079 | 1.57x–1.60x |
>
> — [github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987…](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/PERFORMANCE.md)

> | SET | ≥ 7,409,590 | 2,861,941 | 2,011,380 | 2,019,740 | ≥ 2.47x–2.62x |
>
> — [github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987…](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/PERFORMANCE.md)

> lower bound is the claim. Against valkey 9.1.2 the lower bounds run from 1.93x (LPUSH) to 3.53x (SET), against Dragonfly 2.0.0 from 2.34x (LPUSH)
>
> — [github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987…](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/PERFORMANCE.md)

> The narrowest margin is LPUSH against Redis, 1.35x.
>
> — [github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987…](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/PERFORMANCE.md)

> `-c 50 -P 16`, one engine at a time. Each engine gets 4 cores (CPUs 0-3, 4 threads, io-threads or proactor threads), their SMT siblings stay empty, and the load generator gets both threads of four other cores (8 `redis-benchmark` threads).
>
> — [github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987…](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/PERFORMANCE.md)

> 16-core Linux x86_64 machine (io_uring), release build, server pinned to
>
> — [github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987…](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/PERFORMANCE.md)

> Redis runs its command execution on one thread and its io-threads on the rest, so it keeps 2.3–3.4 of the 4 cores busy
>
> — [github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987…](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/PERFORMANCE.md)

> LPUSH on throughput by using all four cores, and it makes about ten times Redis's system calls per command there (1.41 against 0.15).
>
> — [github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987…](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/PERFORMANCE.md)

> These ratios are **lower than the ones published before 2026-07-19**, and the reason is the ruler, not the engines.
>
> — [github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987…](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/README.md)

> third-party dependencies**: a thread-per-core, shared-nothing reactor (io_uring on Linux, kqueue/epoll elsewhere)
>
> — [github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987…](https://github.com/goliajp/kevy/blob/95b6221d041477477318b578daabf03b22d987f9/ARCHITECTURE.md)

</details>
