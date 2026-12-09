# ChasquiMQ (Rust Redis Streams job queue with Node.js and Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Message brokers and MQTT](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (engine) with napi-rs and PyO3 bindings` · `MIT` · 🟢 active

> Rust Redis Streams job queue that enqueues about 3.5x faster than BullMQ; consumption with Python handlers is roughly BullMQ's speed.

| | |
|---|---|
| **Beats** | BullMQ 5.76.4 (bullmq-bench, run with Bun) |
| **Claimed result** | queue-add-bulk 54,455 vs 188,775 jobs/s (3.47×); worker-concurrent 45,643 vs 111,968 (2.45×), 419,004/s on a quiet host (8.78×); worker-generic 0.75× on the contended run; with a Python no-op handler 46,740 jobs/s |
| **Workload** | Enqueueing and consuming tiny jobs on a loopback Redis 8.6 (bulk add of 50, single add, 100 concurrent workers) |
| **Metric** | Jobs per second |
| **Hardware** | Apple M3, 8 logical cores |
| **OS** | macOS 15 |
| **Toolchain** | Redis 8.6 in Docker; BullMQ 5.76.4 |
| **Measured** | 2026-05-07 |
| **Last commit** | 2026-08-06 |
| **Platforms** | crates.io, npm and PyPI packages |
| **Install** | pip install chasquimq |
| **Links** | [repository](https://github.com/jotarios/chasquimq) · [documentation](https://chasquimq.io) · [benchmark](https://github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f3509c2e4f3/benchmarks/README.md) |

## Verdict

The producer gain is solid: bulk adds reach 188,775 jobs/s against BullMQ's 54,455 (3.47x), stable across runs because Redis is the bottleneck. The consumer figures compare the Rust engine with no-op Rust handlers against BullMQ running JavaScript handlers; with a no-op Python handler on the same host ChasquiMQ manages 46,740 jobs/s, about the 45,643 BullMQ consumes, so a Python user gets roughly parity on consumption. The 8.78x worker figure needs a quiet host (2.45x under normal load), single-op worker-generic was 0.75x of BullMQ on the contended run, and the BullMQ harness lives in an unvendored sibling repository.

**Why tier C:** First-party with detailed methodology on an Apple M3 with versions, but on a loaded laptop and with the BullMQ harness not in the repository.

## Use it when

- High-rate job producers on Redis, from Node, Python or Rust

## Skip it when

- Your bottleneck is consuming jobs with Python handlers, where the PyO3 dispatch seam caps throughput near BullMQ's

## How it is fast

Uses Redis Streams with consumer groups instead of list polling, MessagePack payloads, aggressive pipelining and batched XACK flushes from a Rust engine; handlers in Node or Python are called across FFI.

## What it costs

- Not wire-compatible with BullMQ queues

## Problems with the evidence

- Consumer comparison uses no-op Rust handlers
- Quiet-host and contended-host ratios differ several-fold

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | `queue-add-bulk` (50, tiny payload) | 54,455 jobs/s | **188,775 jobs/s** | **3.47×** | | `worker-concurrent` (100 workers) | 45,643 jobs/s | **111,968 jobs/s** | **2.45×** |
>
> — [github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f35…](https://github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f3509c2e4f3/README.md)

> on a quiet host (load < 1) ChasquiMQ reaches ~419k jobs/s for an 8.78× ratio
>
> — [github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f35…](https://github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f3509c2e4f3/README.md)

> | `worker-generic` ⚠ | 13,250 / 12,658 | 414,010/s | 31.2× | 9,517/s ⚠ | 0.75× ⚠ |
>
> — [github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f35…](https://github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f3509c2e4f3/benchmarks/README.md)

> | `worker-concurrent` (100) | 47,707 / 45,643 | **419,004/s** | 8.78× | **111,968/s** | 2.45× |
>
> — [github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f35…](https://github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f3509c2e4f3/benchmarks/README.md)

> The BullMQ baseline lives in a sibling repo cloned at `~/Projects/experiments/bullmq-bench` (not vendored).
>
> — [github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f35…](https://github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f3509c2e4f3/benchmarks/README.md)

> BULLMQ_BENCH_REDIS_HOST=127.0.0.1 bun src/index.ts
>
> — [github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f35…](https://github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f3509c2e4f3/benchmarks/README.md)

> **Mean:** 46,740 jobs/s (stddev 4,523)
>
> — [github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f35…](https://github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f3509c2e4f3/benchmarks/python-handler.md)

> **Host:** Apple M3, 8 logical cores, macOS 15. Redis 8.6 (Docker, loopback).
>
> — [github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f35…](https://github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f3509c2e4f3/benchmarks/python-handler.md)

> Apple M3, Redis 8.6 (loopback Docker), `bullmq-bench` vs `chasquimq-bench` on the same host. Measured 2026-05-07
>
> — [github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f35…](https://github.com/jotarios/chasquimq/blob/809030e7a212c0b421e4806fd2627f3509c2e4f3/README.md)

</details>
