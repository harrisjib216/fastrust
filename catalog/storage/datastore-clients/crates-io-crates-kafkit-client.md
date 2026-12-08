# kafkit-client (pure-Rust Kafka 4.x client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · ⚪ unknown

> Young pure-Rust client for Kafka 4.x; its README reports 10x rdkafka's produce rate and 3.7x its consume rate in one local run that cannot be reproduced.

| | |
|---|---|
| **Beats** | rdkafka (rust-rdkafka, bindings to librdkafka), version and producer type not stated |
| **Claimed result** | Produce: 122,024.45 msg/s vs 12,129.49 for rdkafka (10.06x), produce latency p50 1,038 us vs 18,751 us and p99 8,495 us vs 55,807 us, but max 272,895 us vs 87,935 us. Consume: 114,726.34 msg/s vs 31,006.31 (3.70x), 871.64 ms vs 3,225.15 ms for 100,000 records. |
| **Workload** | The author's comparison app: producing 100,000 messages with 256-byte values to a three-partition topic at concurrency 256 with linger.ms = 0 and no compression, then consuming 100,000 prefilled records with offset commits disabled; Kafka 4.2.0 in testcontainers, one broker container per client. |
| **Metric** | throughput |
| **Hardware** | Apple M3 Pro, 12 logical CPUs, 36 GiB RAM |
| **OS** | macOS 26.3.1, Kafka in Docker 29.4.0 |
| **Toolchain** | Rust 1.95.0, --release |
| **Measured** | 2026-04 |
| **Platforms** | Tokio; Apache Kafka 4.0+ on KRaft only (KIP-848 consumer groups, transactions v2, share groups) |
| **Install** | cargo add kafkit-client |
| **Links** | [documentation](https://docs.rs/kafkit-client) · [benchmark](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md) |

## Verdict

The README reports 10.06x rdkafka's produce rate and 3.70x its consume rate, and its author limits the claim to that one local benchmark. It is one run on a laptop, each client against its own freshly started broker container, with linger.ms = 0 and the rdkafka configuration and version unstated. The comparison app it cites is not in the published crate and the repository is no longer public, so the setup cannot be checked or rerun.

**Why tier C:** First-party numbers with the machine, OS, Rust version and Kafka image stated, but the benchmark code is not available: it is not in the crate and the linked repository is not public.

## Use it when

- You run Kafka 4.0+ only, want no C dependency, and can test a young client against your own workload first

## Skip it when

- You need a mature client or older brokers: librdkafka underpins rdkafka, and this crate is a few months old with 0.1 releases
- You need the source: the repository the crate links to is no longer public

## How it is fast

The README credits native Tokio I/O with no FFI hand-off to librdkafka, a producer modelled on Kafka's Java client that pipelines up to five produce requests per broker connection and resolves completions separately from dispatch, consumer fetches decoded straight into Rust records by a single runtime task, and support for Kafka 4.x protocols only, with no code paths for older brokers.

## What it costs

- No support for pre-4.0 brokers, ZooKeeper clusters or classic consumer-group protocols
- No public repository to report bugs to or audit

## Problems with the evidence

- First-party, one run, and the code behind it (examples/perf-comparison) is in neither the published crate nor a public repository
- Each client ran against its own separately started broker container, as the README says, so broker state and warm-up differed
- rdkafka's version, producer type (FutureProducer or BaseProducer) and settings are not stated; linger.ms = 0 turns off the short wait librdkafka normally uses to fill batches, and how the comparison app awaited each rdkafka send cannot be checked
- kafkit-client's worst-case produce latency (272,895 us) was 3.1x rdkafka's (derived from page data)
- Released April-May 2026 with a few hundred downloads; Kafka 4.0+ and KRaft only

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> In the local release-mode comparison app in this repository, it currently outperforms `rdkafka` on both producer and consumer throughput for the measured workload.
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> - Machine: Apple M3 Pro, 12 logical CPUs, 36 GiB RAM. - OS/toolchain: macOS 26.3.1, Rust 1.95.0, Docker 29.4.0. - Kafka: `apache/kafka:4.2.0` managed by testcontainers. - Payload: 100,000 messages, 256-byte values. - Topic: three partitions. - Compression: none. - Producer: `linger.ms = 0`, concurrency 256.
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> - Consumer: topic prefilled with 100,000 records by the comparison app, commits   disabled.
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> | Produce | 122,024.45 | 12,129.49 | 10.06x |
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> | Consume | 114,726.34 | 31,006.31 | 3.70x |
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> | Client | p50 us | p95 us | p99 us | max us |
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> | kafkit-client | 1,038 | 2,709 | 8,495 | 272,895 |
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> | rdkafka | 18,751 | 37,727 | 55,807 | 87,935 |
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> | kafkit-client | 871.64 | 114,726.34 | 28.01 |
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> | rdkafka | 3,225.15 | 31,006.31 | 7.57 |
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> In this run, broker env vars were not set, so the benchmark app started separate Kafka testcontainers for `kafkit-client` and `rdkafka`. That isolates the clients but does not put both clients on the same broker process.
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> The full report, commands, and specs are in `examples/perf-comparison/PERFORMANCE_SUMMARY.md`.
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> `librdkafka` remains a mature and heavily optimized Kafka client. The claim here is narrower: for this repo's current release-mode benchmark, with the settings above, `kafkit-client` is faster.
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

> The sender keeps a bounded number of requests in flight per broker connection, defaulting to five
>
> — [docs.rs/crate/kafkit-client/0.1.9/source/README.md](https://docs.rs/crate/kafkit-client/0.1.9/source/README.md)

</details>
