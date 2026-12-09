# zangy (asyncio Redis client on redis-rs and Tokio)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 over redis-rs and Tokio)` · `MIT` · 🟡 stale

> Rust-backed asyncio Redis client, about 1.5x faster than redis-py on sequential commands; its huge parallel win reflects a pool-contention benchmark.

| | |
|---|---|
| **Beats** | redis-py 5.0.7 asyncio client with a 10-connection BlockingConnectionPool, under uvloop |
| **Claimed result** | 1.000.000 sequential GET: 1min 27s (redis-py) vs 54s; sequential SET: 1min 25s vs 58s; parallel SET: didn't terminate in 45 mins vs 9s |
| **Workload** | One million GET or SET commands against a local Redis 7.2.5, awaited one at a time or gathered as concurrent tasks |
| **Metric** | Wall time |
| **Toolchain** | Python 3.12.4, Redis 7.2.5, redis-py 5.0.7 |
| **Last commit** | 2024-07-10 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install zangy |
| **Links** | [repository](https://github.com/gelbpunkt/zangy) · [documentation](https://pypi.org/project/zangy/) · [benchmark](https://github.com/gelbpunkt/zangy/blob/1b0fa49f6a30548e7cf34f604e8ddfd9b4e29856/README.md#is-it-fast) |

## Verdict

Sequential awaits show a modest gain: 1,000,000 GETs in 54 s against redis-py's 1 min 27 s, and SETs in 58 s against 1 min 25 s (about 1.5-1.6x). The headline parallel row (9 s against 'didn't terminate in 45 mins') comes from creating a million asyncio tasks that all queue on redis-py's 10-connection BlockingConnectionPool, a pattern that stresses the pool rather than the client; redis-py users would batch such work with pipelines, which the benchmark does not try. The numbers date from mid-2024 and the project has had no commits since.

**Why tier C:** First-party; benchmark scripts and Redis, Python and redis-py versions are given, but no hardware and timings come from `time` on single runs.

## Use it when

- Very high volumes of independent concurrent Redis commands from asyncio code

## Skip it when

- You can batch with redis-py pipelines
- You need a maintained client or lazy connection pooling

## How it is fast

Commands are executed by redis-rs on Tokio tasks outside the GIL and spread round-robin over pre-opened connections, so Python only awaits results.

## What it costs

- Connections are all opened at startup; API marked subject to change

## Problems with the evidence

- Parallel baseline queues a million tasks on a 10-connection blocking pool
- 2024 numbers, project stale

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | 1.000.000 sequential GET | 1min 27s                       | 54s      | | 1.000.000 sequential SET | 1min 25s                       | 58s      | | 1.000.000 parallel SET   | Didn't terminate in 45mins     | 9s       |
>
> — [github.com/gelbpunkt/zangy/blob/1b0fa49f6a30548e7cf34f604e8ddfd9b4e…](https://github.com/gelbpunkt/zangy/blob/1b0fa49f6a30548e7cf34f604e8ddfd9b4e29856/README.md)

> Benchmarks below done with Redis 7.2.5 and Python 3.12.4, redis-py 5.0.7 and the latest zangy master using a pool with 10 connections:
>
> — [github.com/gelbpunkt/zangy/blob/1b0fa49f6a30548e7cf34f604e8ddfd9b4e…](https://github.com/gelbpunkt/zangy/blob/1b0fa49f6a30548e7cf34f604e8ddfd9b4e29856/README.md)

> pool = aioredis.BlockingConnectionPool.from_url(         "redis://localhost", max_connections=10     )
>
> — [github.com/gelbpunkt/zangy/blob/1b0fa49f6a30548e7cf34f604e8ddfd9b4e…](https://github.com/gelbpunkt/zangy/blob/1b0fa49f6a30548e7cf34f604e8ddfd9b4e29856/bench/bench_aioredis.py)

> for i in range(1000000):         futures.append(asyncio.create_task(redis.set(f"bench{i}", "yes")))
>
> — [github.com/gelbpunkt/zangy/blob/1b0fa49f6a30548e7cf34f604e8ddfd9b4e…](https://github.com/gelbpunkt/zangy/blob/1b0fa49f6a30548e7cf34f604e8ddfd9b4e29856/bench/bench_aioredis.py)

</details>
