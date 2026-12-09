# mq-bridge (message and data routing engine, mq-bridge-app CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust routing engine for Kafka, NATS, databases and files that ran equal-work pipelines 11.7x to 19.5x faster than Redpanda Connect and 1.8x faster than Vector Kafka-to-Kafka.

| | |
|---|---|
| **Beats** | Redpanda Connect 4.112.0 and Vector 0.59.0 for stream pipelines; Sling 1.5.21 for CSV extract-load |
| **Claimed result** | CSV → JSONL typed: 1,594,896 vs Redpanda Connect 81,893 rows/s (~19.5x); 1,626,016 vs Sling 111,358 rows/s (~14.6x); 1,564,945 vs Vector 56,670 rows/s (~27.6x, Vector bound by its file sink). Kafka → JSONL projection: 766,280 vs Redpanda Connect 65,741 rows/s (~11.7x); 722,337 vs Vector 57,431 (~12.6x). Kafka → Kafka passthrough: 281,489 vs Vector 154,414 rows/s (~1.8x) |
| **Workload** | 1,000,000-row, 7-column mixed-type dataset (seed 42): CSV file to JSONL with and without typing, and a 4-partition Kafka topic to a JSONL file or another topic, whole-process wall-clock |
| **Metric** | Throughput (rows/s from median wall-clock) and peak RSS |
| **Hardware** | Apple M1, 8 cores, 8 GB RAM, in ordinary desktop use |
| **OS** | macOS |
| **Toolchain** | Default release build (full features, mimalloc allocator); rustc version not stated |
| **Measured** | 2026-10-06 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux, Windows, macOS; Python and Node.js bindings; MSRV 1.91 |
| **Install** | cargo add mq-bridge (library) or install mq-bridge-app for the mqb CLI |
| **Links** | [repository](https://github.com/marcomq/mq-bridge) · [documentation](https://docs.rs/mq-bridge) · [benchmark](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md) |

## Verdict

On equal-work jobs with outputs asserted identical, mq-bridge-app moved data 11.7x to 19.5x faster than Redpanda Connect and 14.6x faster than Sling on the same M1. The authors themselves warn that the 12.6x to 27.6x Vector figures measure Vector's local file sink; on Kafka to Kafka, the engine comparison, the gap is about 1.8x at half the memory.

**Why tier A:** Public harness with run scripts, fixture definition, tool versions and configs (apps/mq-bridge-app/benches/etl), machine stated (Apple M1, 8 GB), build stated (default release with mimalloc); first-party, rustc version not stated.

## Use it when

- You run high-volume ETL or CDC moves (CSV, Postgres, Kafka to files or brokers) and the pipeline tool's own overhead dominates
- You want the same route config to run as a CLI and inside a Rust, Python or Node.js service

## Skip it when

- You depend on Redpanda Connect or faucet components: through the plugin each message pays a hop into Go, and Connect at both ends was slower than Redpanda Connect itself
- You ship logs and metrics to network sinks Vector is tuned for, where the measured gap was only about 1.8x

## How it is fast

Every endpoint exchanges batches (receive_batch/send_batch) of 1024 messages through a Tokio core, CSV decoding is spread over a shared worker pool, and transforms run natively in Rust; Redpanda Connect's file output writes message by message, and a Go plugin hop per message is what made the Connect-plugin rows slow.

## What it costs

- Peak RSS grows with the typing transform (~71 MiB vs ~29 MiB untyped)
- Fewer built-in connectors than Redpanda Connect without the plugin

## Problems with the evidence

- First-party, on a single 8 GB M1 in ordinary desktop use; the authors say to treat numbers as shape, not guarantees
- '--concurrency 1' still decodes CSV on ~2.9 to 4.5 cores; Redpanda Connect and Vector ran at their own defaults
- The Vector JSONL rows are bound by Vector's file sink, per the harness itself
- Redpanda Connect rows were measured in a later session than the 0.4.20 headline numbers

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | mq-bridge version | **0.4.20**, measured 2026-10-06 | | Build | default release build (`full` features, **mimalloc** allocator) — what Homebrew and cargo-binstall ship | | Machine | Apple M1, 8 cores, 8 GB RAM, in ordinary desktop use |
>
> — [github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e…](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md)

> | CSV → JSONL, typed | 1,594,896 rows/s | Redpanda Connect: 81,893 | **~19.5x** faster | equal work; outputs asserted identical; same-session native figure | [10a](#10a--csv--jsonl) | | Kafka → JSONL, projection | 766,280 rows/s | Redpanda Connect: 65,741 | **~11.7x** faster, under half the memory | both on the host; identical sink bytes | [10b](#10b--kafka--jsonl) | | CSV → JSONL, typed | 1,564,9…
>
> — [github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e…](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md)

> | CSV → JSONL, typed | 1,626,016 rows/s | Sling: 111,358 | **~14.6x** faster | equal work; outputs asserted identical |
>
> — [github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e…](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md)

> **Read the JSONL figures (11a, 11b) with this attached: Vector's file sink is the limit, not its engine.** All four of those cells land at ~57,000 rows/s whatever work they do. The same Kafka source into Vector's `blackhole` sink read the whole topic in about four seconds, and a `console` sink redirected to a file was no faster than the `file` sink. Vector is built to ship logs and metrics to netw…
>
> — [github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e…](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md)

> - **Redpanda Connect's input is not at its defaults here, in its favour.** It is the   `redpanda` input with `unordered_processing` enabled and `batching.count: 1024`,   the batch size mq-bridge-app uses.
>
> — [github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e…](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md)

> - **`--concurrency 1` does not mean one thread.** It is one route *worker*. CSV   decoding is spread across a shared pool, so the untyped CSV run uses ~2.9 cores   (0.66 s user + 0.15 s sys against 0.28 s wall) and the typed run ~4.5. Any comparison   against a baseline pinned to one thread has to say so.
>
> — [github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e…](https://github.com/marcomq/mq-bridge/blob/8c110ddca047ebccfd66756789bf2118e9227c52/apps/mq-bridge-app/benches/etl/README.md)

</details>
