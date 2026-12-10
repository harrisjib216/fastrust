# fred (async Redis and Valkey client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Async Redis/Valkey client with automatic pipelining; its own benchmark had it level with redis-rs unpipelined, and its 10x lead came against a pooled, non-sharing redis-rs.

| | |
|---|---|
| **Beats** | redis-rs (the redis crate) driven through bb8-redis 0.14 as a pool of 15 MultiplexedConnections, each checked out by one task at a time (fred 8.0's benchmark, January 2024); the November 2024 revision used bb8-redis 0.17's non-multiplexed RedisConnectionManager instead |
| **Claimed result** | fred 8.0.0 README, 10000000 INCR commands from 10_000 Tokio tasks sharing 15 clients against one Redis in local Docker: fred without auto_pipeline 159248 req/sec vs redis-rs via bb8-redis 159787 req/sec; fred with auto_pipeline 1700102 req/sec, 10.6x redis-rs (derived from page data). fred 9.4.0 README, redis-rs on non-multiplexed pooled connections: 97131 req/sec vs 191732 (fred, no pipelining) and 1741553 (fred, auto_pipeline), 2.0x and 17.9x (ratios derived from page data). |
| **Workload** | fred's bin/benchmark, modelled on redis-benchmark: 10,000 Tokio tasks each INCR a random key until a shared counter reaches 10 million, with a 15-connection pool (fred's RedisPool or a bb8-redis pool), assert-expected checking each reply, no TLS or tracing, against a single (centralized) Redis in local Docker. |
| **Metric** | throughput |
| **Hardware** | AMD Ryzen 9 7950X (16 cores / 32 threads), 64 GB DDR5-6000 |
| **OS** | Linux with Redis in local Docker (distribution not stated) |
| **Toolchain** | Release build with debug symbols (profile.release debug = true); rustc and Redis versions not stated; bb8-redis 0.14 |
| **Measured** | 2024-01 |
| **Last commit** | 2025-02-27 |
| **Platforms** | Tokio (glommio optional); Redis and Valkey in centralized, clustered and sentinel deployments; TLS through native-tls or rustls |
| **Install** | cargo add fred |
| **Links** | [repository](https://github.com/aembke/fred.rs) · [documentation](https://docs.rs/fred) · [benchmark](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/README.md) |

## Verdict

fred's only published comparison with redis-rs, in its own benchmark README, had the two level without pipelining (159,248 vs 159,787 INCR/s) and fred 10.6x ahead with auto-pipelining. That gap is pipelining against a bb8 pool that gives each task exclusive use of a connection, which switches off the cross-task pipelining redis-rs's MultiplexedConnection does when one connection is cloned and shared, as redis-rs's README recommends. A later revision paired fred with non-multiplexed redis-rs connections, and fred 10.0 deleted the comparison. No like-for-like run was published.

**Why tier C:** First-party numbers from fred's own benchmark tool, with public code and the machine stated (Ryzen 9 7950X), but no rustc or Redis version, a single run per configuration, and a baseline configured differently from how redis-rs documents its async connection.

## Use it when

- You want built-in cluster, sentinel and replica routing, a round-robin client pool, client tracking and mocking in one Redis client
- Many tasks issue small commands through a shared client, where pipelining across tasks matters more than the client itself

## Skip it when

- You expect it to beat redis-rs used the documented way (one cloned MultiplexedConnection or ConnectionManager): no published run compares that
- You need an actively maintained client: there has been no commit or release since February 2025

## How it is fast

Commands from every task that shares a fred client go through one router per connection, which writes frames to the socket without waiting for earlier replies (auto-pipelining, on by default and no longer optional since 10.0) and parses replies with the zero-copy redis-protocol crate. redis-rs's MultiplexedConnection pipelines across tasks in the same way when one connection is cloned and shared; a bb8 pool instead gives each checkout exclusive use of a connection, so only 15 commands could be in flight in the redis-rs runs.

## What it costs

- Larger API and dependency surface than redis-rs (tracing, mocks, replica routing, client tracking behind feature flags)
- Major versions renamed types and removed options (10.0 renamed RedisClient and RedisPool to Client and Pool and dropped the auto_pipeline switch)

## Problems with the evidence

- First-party benchmark, one run per configuration, rustc and Redis versions not stated
- The redis-rs side pooled MultiplexedConnections with bb8, so each task held a connection for the length of one command; that caps in-flight commands at the pool size and disables the multiplexing redis-rs recommends for async use
- The November 2024 (9.4.0) revision switched the redis-rs side to bb8-redis's non-multiplexed RedisConnectionManager, which halved its throughput to 97,131 req/sec while fred's unpipelined figure rose to 191,732
- fred 10.0 (November 2024) removed the redis-rs comparison from the README and added a redis-manager feature to benchmark redis-rs's ConnectionManager, but published no numbers for it
- The hardware line sits under the clustered examples earlier in the same README, so it is assumed, not stated, to apply to the centralized comparison
- redis-rs is now 1.x with a 2.0 release candidate; the redis-rs version measured was the one bb8-redis 0.14 pulled in
- An independent October 2026 benchmark in the README of redust, a competing client, used fred 10.1.0 and redis-rs 1.8.0 each on one sequentially driven connection (Ryzen 9 3900X, Windows 10, Redis 8.10.3 in Docker Desktop): single commands were level (PING 324 µs vs 317 µs), but fred's explicit pipelines were slower, 1.29 ms vs 498 µs for 100 SETs and 8.17 ms vs 1.74 ms for 1,000 (about 2.6x and 4.7x, derived from page data); it does not test fred's cross-task auto-pipelining.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> The general strategy involves using an atomic global counter and spawning `-c` Tokio tasks that fight over `-P` clients in order to send `-n` total `INCR` commands to the server as quickly as possible.
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/README.md)

> The `redis-rs` variant uses the same general strategy, but with [bb8-redis](https://crates.io/crates/bb8-redis) (specifically `Pool<RedisMultiplexedConnectionManager>`) instead of `fred::clients::RedisPool`.
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/README.md)

> * Centralized deployment via local docker * No tracing features enabled * No TLS * 10_000_000 INCR commands with `assert-expected` enabled * 10_000 Tokio tasks * 15 clients in the connection pool
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/README.md)

> $ ./run.sh -h redis-main -p 6379 -a bar -n 10000000 -P 15 -c 10000 no-pipeline Performed 10000000 operations in: 62.79547495s. Throughput: 159248 req/sec
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/README.md)

> # redis-rs via bb8-redis $ USE_REDIS_RS=1 ./run.sh -h redis-main -p 6379 -a bar -n 10000000 -P 15 -c 10000 Performed 10000000 operations in: 62.583055519s. Throughput: 159787 req/sec
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/README.md)

> $ ./run.sh -h redis-main -p 6379 -a bar -n 10000000 -P 15 -c 10000 pipeline Performed 10000000 operations in: 5.882182708s. Throughput: 1700102 req/sec
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/README.md)

> * AMD Ryzen 9 7950X (16 physical, 32 logical) * 64 GB DDR5 @ 6000 MHz
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/README.md)

> [profile.release] debug = true
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/Cargo.toml)

> bb8-redis = { version = "0.14", optional = true }
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/Cargo.toml)

> async fn incr_key(pool: &Pool<RedisMultiplexedConnectionManager>, key: &str) -> i64 {   let mut conn = pool.get().await.map_err(utils::crash).unwrap();
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/bin/benchmark/src/_redis.rs)

> whereas this flag can automatically pipeline commands across tasks.
>
> — [github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af1…](https://github.com/aembke/fred.rs/blob/2948cd5106739ac5dd577c26df9a74d20af14973/src/types/config.rs)

> specifically `Pool<RedisConnectionManager>`) instead of `fred::clients::RedisPool`.
>
> — [github.com/aembke/fred.rs/blob/1b7fa4ec404ca4c1a27b4ef4ba45fdb0121b…](https://github.com/aembke/fred.rs/blob/1b7fa4ec404ca4c1a27b4ef4ba45fdb0121b9935/bin/benchmark/README.md)

> Performed 10000000 operations in: 52.156700826s. Throughput: 191732 req/sec
>
> — [github.com/aembke/fred.rs/blob/1b7fa4ec404ca4c1a27b4ef4ba45fdb0121b…](https://github.com/aembke/fred.rs/blob/1b7fa4ec404ca4c1a27b4ef4ba45fdb0121b9935/bin/benchmark/README.md)

> Performed 10000000 operations in: 102.953612933s. Throughput: 97131 req/sec
>
> — [github.com/aembke/fred.rs/blob/1b7fa4ec404ca4c1a27b4ef4ba45fdb0121b…](https://github.com/aembke/fred.rs/blob/1b7fa4ec404ca4c1a27b4ef4ba45fdb0121b9935/bin/benchmark/README.md)

> Performed 10000000 operations in: 5.74236423s. Throughput: 1741553 req/sec
>
> — [github.com/aembke/fred.rs/blob/1b7fa4ec404ca4c1a27b4ef4ba45fdb0121b…](https://github.com/aembke/fred.rs/blob/1b7fa4ec404ca4c1a27b4ef4ba45fdb0121b9935/bin/benchmark/README.md)

> redis-manager = ["dep:redis"]
>
> — [github.com/aembke/fred.rs/blob/fdedd5e67e7389fc9984046d1337aff09d0d…](https://github.com/aembke/fred.rs/blob/fdedd5e67e7389fc9984046d1337aff09d0d461d/bin/benchmark/Cargo.toml)

> For async connections, connection pooling isn't necessary, unless blocking commands are used. The `MultiplexedConnection` is cheaply cloneable and can be used safely from multiple threads, so a  single connection can be easily reused.
>
> — [github.com/redis-rs/redis-rs/blob/719e9749afeb1b27186b9bed0b2a0e79d…](https://github.com/redis-rs/redis-rs/blob/719e9749afeb1b27186b9bed0b2a0e79ded67df7/README.md)

> /// A connection object which can be cloned, allowing requests to be be sent concurrently /// on the same underlying connection (tcp/unix socket).
>
> — [github.com/redis-rs/redis-rs/blob/719e9749afeb1b27186b9bed0b2a0e79d…](https://github.com/redis-rs/redis-rs/blob/719e9749afeb1b27186b9bed0b2a0e79ded67df7/redis/src/aio/multiplexed_connection.rs)

> End-to-end comparison with [redis-rs](https://crates.io/crates/redis) 1.8.0 and [fred](https://crates.io/crates/fred) 10.1.0, each using a single connection driven sequentially.
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md)

> | Benchmark | redust | redis-rs | fred |
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md)

> | `PING` | **307 µs** | 317 µs | 324 µs |
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md)

> | pipeline, 100 × `SET` | **441 µs** | 498 µs | 1.29 ms |
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md)

> | pipeline, 1000 × `SET` | **1.30 ms** | 1.74 ms | 8.17 ms |
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md)

> Measured on an AMD Ryzen 9 3900X running Windows 10 and Rust 1.95, against Redis 8.10.3 in Docker Desktop on the same machine.
>
> — [github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea6437…](https://github.com/appellation/redust/blob/4fb866c3219523e44310313da9ea64373f54f9b7/README.md)

</details>
