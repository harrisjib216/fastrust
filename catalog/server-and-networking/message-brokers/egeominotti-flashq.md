# flashQ (job queue server with a BullMQ-style API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Message brokers and MQTT](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (server), with TypeScript, Python, Go and Rust client SDKs` · `MIT` · 🟡 stale

> A Rust job-queue server with a BullMQ-like API; claims 4-58x BullMQ's throughput, but its three published headline numbers disagree and the harness was deleted.

| | |
|---|---|
| **Beats** | BullMQ v5.66.5 (Node.js) on Redis 7, driven from Bun 1.3.6 on the same Apple Silicon machine |
| **Claimed result** | docs/BENCHMARKS.md (flashQ vs BullMQ, jobs/sec): single push 21,034 vs 4,938 (4.3x); batch push 648,520 vs 42,570 (15.2x); processing 293,967 vs 13,407 (21.9x); high throughput 236,329 vs 13,135 (18.0x); 10KB payload 11,940 vs 3,106 (3.8x); '12.7x faster than BullMQ on average'. Launch post (Apple M2): batch 2,127,660 vs 36,232 ops/sec (58x); pull + ack 519,388 vs ~10,000 (52x). README: 1.9M jobs/sec push, 280K jobs/sec processing |
| **Workload** | Push 10,000 single jobs, 100,000 jobs in batches of 1,000, and process 50,000 jobs with 10 workers doing no work, plus a 10 KB-payload case; flashQ over its TCP protocol, BullMQ against a local Redis container. |
| **Metric** | throughput |
| **Hardware** | Apple Silicon (darwin arm64); the launch post says Apple M2 |
| **OS** | macOS |
| **Toolchain** | flashQ via cargo run --release (Rust 1.75+); Bun 1.3.6; BullMQ v5.66.5 with Redis 7.x |
| **Measured** | 2026-01 |
| **Last commit** | 2026-02-13 |
| **Platforms** | Linux and macOS; Docker image ghcr.io/egeominotti/flashq |
| **Install** | docker run -p 6789:6789 -p 6790:6790 ghcr.io/egeominotti/flashq:latest, or cargo build --release in engine/ |
| **Links** | [repository](https://github.com/egeominotti/flashq) · [benchmark](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md) |

## Verdict

The author's three write-ups give three different headlines for the same comparison: docs/BENCHMARKS.md says 12.7x on average (batch push 648,520 vs 42,570 jobs/s, processing 293,967 vs 13,407), the README says 1.9M jobs/s push, and the launch post says 2,127,660 vs 36,232 ops/s (58x). The script the benchmark page tells you to run (benchmarks/benchmark.ts) was deleted from the repository on 2026-01-20, and the documented server command sets no DATA_PATH, which means flashQ ran with no persistence at all. The comparison table that puts Sidekiq at ~10,000 and Celery at ~5,000 jobs/s gives no source or setup. A Rust server holding jobs in sharded in-memory maps beating BullMQ's Lua-scripted Redis round-trips is believable, but the size of the gap is not pinned down.

**Why tier D:** First-party, Apple Silicon only, no Redis configuration or payload details beyond the parameter table, inconsistent numbers across the author's own pages, and the referenced harness is no longer in the repository (per-scenario BullMQ scripts remain under sdk/typescript/examples).

## Use it when

- You want a single-binary job server without running Redis, and can accept in-memory or SQLite-backed durability
- Workloads dominated by large batch pushes and pulls

## Skip it when

- You need BullMQ's Redis-backed durability, clustering and ecosystem (Bull Board, Redis tooling)
- You are choosing on the published multiples alone; rerun the per-scenario scripts with persistence enabled

## How it is fast

Jobs live in process memory (32 sharded queues over DashMap, an indexed priority queue) behind a binary TCP protocol with native batch push/pull/ack, so a batch of 1,000 jobs is one round-trip and no Redis or Lua script sits in between. SQLite persistence is optional and was off in the documented benchmark.

## What it costs

- No Redis dependency, but also no Redis replication or the operational tooling around it
- Durability depends on enabling SQLite (and optional S3 backup)

## Problems with the evidence

- The documented run starts the server with HTTP=1 cargo run --release and no DATA_PATH or SQLITE_PATH, so flashQ kept no copy on disk; BullMQ's jobs went through Redis (also in memory, but with its default snapshotting and a Lua script per operation)
- Headline numbers differ by about 3x between the README (1.9M jobs/s push), the benchmark page (648,520 batch push) and the launch post (2,127,660)
- benchmarks/benchmark.ts, which the 'How to Reproduce' section runs, was removed in commit cd458ef (2026-01-20)
- The Sidekiq, Celery, RabbitMQ and Kafka figures in the comparison table are round numbers with no source
- Single Apple Silicon laptop, no repeated runs or variance reported

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> flashQ is 12.7x faster than BullMQ on average
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> | Single Push | 21,034 jobs/sec | 4,938 jobs/sec | **4.3x** |
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> | Batch Push | 648,520 jobs/sec | 42,570 jobs/sec | **15.2x** |
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> | Processing | 293,967 jobs/sec | 13,407 jobs/sec | **21.9x** |
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> | High Throughput | 236,329 jobs/sec | 13,135 jobs/sec | **18.0x** |
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> | Large Payload (10KB) | 11,940 jobs/sec | 3,106 jobs/sec | **3.8x** |
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> Platform: darwin arm64 (Apple Silicon) Bun Version: 1.3.6 flashQ: cargo run --release (Rust 1.75+) BullMQ: v5.66.5 with Redis 7.x
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> cd engine && HTTP=1 cargo run --release
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> cd benchmarks && bun install && bun run benchmark.ts
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> | Sidekiq | Ruby/Redis | ~10,000 jobs/sec | Ruby GIL limits |
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> | Celery | Python/Redis | ~5,000 jobs/sec | Python overhead |
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> **In-memory first** - Jobs stored in memory, optional SQLite persistence
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/docs/BENCHMARKS.md)

> **1.9M jobs/sec** push throughput, **280K jobs/sec** processing
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/README.md)

> let has_persistence = std::env::var("DATA_PATH")         .or_else(|_| std::env::var("SQLITE_PATH"))         .is_ok();
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/engine/src/main.rs)

> // Minimal work - same as flashQ benchmark
>
> — [github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad…](https://github.com/egeominotti/flashq/blob/73dc688a31b9af01551f078cf769c2ad7c509ac8/sdk/typescript/examples/bullmq-benchmark.ts)

> Real benchmarks tested on Apple M2. No synthetic tests, no asterisks.
>
> — [dev.to/egeominotti/i-built-a-2m-opssec-job-queue-in-rust-to-replace…](https://dev.to/egeominotti/i-built-a-2m-opssec-job-queue-in-rust-to-replace-redis-6hg)

> Batch Throughput 2,127,660 ops/sec 36,232 ops/sec 58x
>
> — [dev.to/egeominotti/i-built-a-2m-opssec-job-queue-in-rust-to-replace…](https://dev.to/egeominotti/i-built-a-2m-opssec-job-queue-in-rust-to-replace-redis-6hg)

> Pull + Ack 519,388 ops/sec ~10,000 ops/sec 52x
>
> — [dev.to/egeominotti/i-built-a-2m-opssec-job-queue-in-rust-to-replace…](https://dev.to/egeominotti/i-built-a-2m-opssec-job-queue-in-rust-to-replace-redis-6hg)

</details>
