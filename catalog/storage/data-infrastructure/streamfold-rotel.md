# Rotel (OpenTelemetry collector)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Python and Rust processor SDKs)` · `Apache-2.0` · 🟢 active

> Rust OpenTelemetry collector; 1.3x the Go Collector's Kafka-to-ClickHouse trace throughput like for like, about 4x after Rotel-specific tuning.

| | |
|---|---|
| **Beats** | OpenTelemetry Collector (Go) as a Kafka-to-ClickHouse gateway collector |
| **Claimed result** | Gateway collector on an m8i.2xlarge (8 cores), traces from Kafka to ClickHouse: OTel Collector single process 700 K/sec, two processes 1.1 M/sec (137.5 K/sec per core); Rotel two processes 1.45 M/sec, "about a 1.3x improvement"; after optimisation one Rotel process 3.7M trace spans/sec (462.5 K trace spans/sec per-core), "nearly over 4x". Earlier announcement: 75% less memory and 50% less CPU on adapted Collector benchmarks. |
| **Workload** | Load generator, edge collector, Kafka, gateway collector and ClickHouse (Null table engine, later real disk writes) on separate EC2 instances; the gateway collector consumes OTLP trace spans from Kafka and inserts them into ClickHouse using the JSON column type, pushed to the highest sustainable rate. |
| **Metric** | maximum sustained trace spans/sec on one gateway box |
| **Hardware** | AWS m8i.2xlarge gateway (8 vCPU, 32 GiB); m8i.8xlarge load generator, m8i.4xlarge edge collector, i3.xlarge Kafka, i3.4xlarge ClickHouse |
| **OS** | Amazon Linux 2023, Docker Compose |
| **Measured** | 2025-11-25 |
| **Last commit** | 2026-10-30 |
| **Platforms** | Standalone binary and Docker image |
| **Install** | Release binaries or Docker image from the repository (the rotel crate on crates.io is an unrelated project) |
| **Links** | [repository](https://github.com/streamfold/rotel) · [documentation](https://rotel.dev) · [benchmark](https://clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-greater-throughput) |

## Verdict

On the same 8-vCPU gateway, the first like-for-like run gave Rotel 1.45M spans/s against the Collector's 1.1M, about 1.3x. The headline 4x (3.7M spans/s) came after a series of Rotel-only fixes (moving Kafka unmarshaling onto the blocking thread pool to stop glibc malloc arena contention, a ClickHouse JSON encoding change, unsafe lz4), while the Collector was not tuned beyond running two processes. The earlier 75% less memory / 50% less CPU figure comes from the authors' adaptation of the Collector's own load tests.

**Why tier C:** First-party guest post by Rotel's maintainers; instance types, OS and docker-compose configs are given, but no Collector or Rotel versions, rustc or build settings, and each configuration was pushed to saturation rather than repeated.

## Use it when

- High-volume OpenTelemetry trace pipelines into ClickHouse where gateway collector CPU is the cost
- Sidecar or edge collection where the Collector's memory footprint matters

## Skip it when

- You rely on Collector receivers, processors or exporters Rotel doesn't implement
- Your pipeline isn't Kafka to ClickHouse traces: logs and metrics were not part of this evaluation

## How it is fast

No garbage collector; CPU-heavy work (Kafka payload unmarshaling, ClickHouse row marshaling and compression) runs on a blocking thread pool so allocation and freeing happen on the same pool, which removed glibc malloc arena lock contention and most context switches; the exporter writes RowBinary through a modified clickhouse-rs with JSON columns encoded natively and lz4_flex's unsafe fast path.

## What it costs

- Smaller component ecosystem than the OpenTelemetry Collector contrib distribution
- Rotel's ClickHouse exporter uses RowBinary over HTTP rather than the native protocol the Collector's Go driver uses

## Problems with the evidence

- Like for like, before the Rotel-only fixes, the gain was about 1.3x
- The Collector ran with its single-goroutine Kafka receiver and was only scaled to two processes; no Collector tuning comparable to Rotel's was attempted
- Rotel's maintainers wrote the benchmark and the post
- The 75%/50% resource figures come from the authors' own port of the Collector load tests

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> We decided on the m8i.2xlarge, a box with 8 cores and 32GB of memory.
>
> — [clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-great…](https://clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-greater-throughput)

> Single Collector Process 700 K/sec 87.5 K/sec 40 MB/s
>
> — [clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-great…](https://clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-greater-throughput)

> Dual Collector Processes 1.1 M/sec 137.5 K/sec 69 MB/s
>
> — [clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-great…](https://clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-greater-throughput)

> Dual Rotel Processes 1.45 M/sec 181.3 K/sec 76 MB/sec
>
> — [clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-great…](https://clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-greater-throughput)

> about a 1.3x improvement on total throughput from the OTel collector
>
> — [clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-great…](https://clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-greater-throughput)

> to a total of 3.7M trace spans/sec or 462.5 K trace spans/sec per-core
>
> — [clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-great…](https://clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-greater-throughput)

> This is nearly over 4x the original 1.1 M/sec throughput we saw when testing the OTel collector.
>
> — [clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-great…](https://clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-greater-throughput)

> Instead, we scaled horizontally by running a second collector instance on the same box
>
> — [clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-great…](https://clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-greater-throughput)

> We used the Amazon Linux 2023 distribution and Docker Compose to run the components.
>
> — [clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-great…](https://clickhouse.com/blog/otel-to-rotel-petabyte-scaling-tracing-4x-greater-throughput)

> Rotel requires 75% less memory and uses 50% less CPU
>
> — [rotel.dev/blog/rotel-fast-and-efficient-opentelemetry-collection-in…](https://rotel.dev/blog/rotel-fast-and-efficient-opentelemetry-collection-in-rust/)

</details>
