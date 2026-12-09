# Apache Iggy (message streaming server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Message brokers and MQTT](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust, io_uring, thread-per-core log streaming server; a VeloDB/LaserData run measured about 3x Kafka's throughput and a 2.5 ms vs ~40 ms p99 on one tuned node.

| | |
|---|---|
| **Beats** | Apache Kafka in KRaft mode (single process, Java 17) on the same AWS instance, driven by kafka-producer-perf-test |
| **Claimed result** | Broker only, 256-byte messages, 1,000 per batch, 8 producers on a c6id.4xlarge: Iggy 1,232 MB/s vs Kafka 371 MB/s, 4.81 M vs 1.52 M messages/s; p50 1.7 vs 3 ms, p99 2.5 vs ~40 ms, p99.9 2.8 vs ~80 ms ('roughly 3× the throughput at about 16× lower p99 latency'). End to end into VeloDB at 2,000 events/s, p99.9 1,346 ms vs 10,022 ms |
| **Workload** | Layer 1: each broker alone on the same instance, fed by iggy-bench (pinned producers, 8 streams) or kafka-producer-perf-test with matched message size and batching. Layer 2: clickstream JSON at 2,000 events/s through each broker's standard connector into VeloDB Cloud, latency measured from event time to queryable row. |
| **Metric** | throughput (MB/s, messages/s) and latency percentiles |
| **Hardware** | AWS EC2 c6id.4xlarge broker (16 vCPU, 32 GB, local NVMe), c7i.2xlarge load generator, us-east-1 |
| **OS** | Ubuntu 24.04, mainline kernel 7.0.10 on the broker |
| **Toolchain** | Iggy built from source in release mode with RUSTFLAGS="-C target-cpu=native"; Kafka in KRaft mode on Java 17; versions not pinned in the write-up |
| **Measured** | 2026-07 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux (io_uring required, kernel 5.19 or newer); Docker images; SDKs for Rust, Go, Java, Python, C#, Node.js |
| **Install** | Docker image apache/iggy, or build the server from source with cargo |
| **Links** | [repository](https://github.com/apache/iggy) · [documentation](https://iggy.apache.org/docs/) · [benchmark](https://github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd066b5d2f0f/iggy/bench/README.md) |

## Verdict

VeloDB's published broker-only run does show Iggy at 1,232 MB/s against Kafka's 371 MB/s with a p99 of 2.5 ms against about 40 ms, and the end-to-end pipeline tail into VeloDB is tighter too. But it is one single-node, unreplicated setup co-run with LaserData (the main Iggy contributor), the OS and allocator tuning (hugepages, mimalloc reservations, target-cpu=native, a mainline 7.0 kernel) is Iggy-specific while Kafka ran a stock single process, and the durability settings are not matched or stated beyond Kafka's acks=1; the roughly 3x / 16x are best read as an upper bound for a tuned single node.

**Why tier C:** Published by VeloDB jointly with LaserData, the company behind most Iggy development; the configuration, commands and hardware are public in the velodb-demos repository, but the runs are single, with no raw outputs or confidence intervals and no independent reproduction.

## Use it when

- A single-node or small streaming log where tail latency matters and you can run a recent Linux kernel with io_uring
- You do not need the Kafka wire protocol or ecosystem (the Kafka gateway is still in development)

## Skip it when

- You rely on Kafka clients, Kafka Connect, Streams or the wider ecosystem
- Replicated, multi-AZ durability is required: this comparison ran one unreplicated broker
- Containers or kernels where io_uring is blocked (default seccomp profiles, kernels before 5.19)

## How it is fast

Each core runs a shared-nothing shard that owns its partitions, so there is no cross-core locking on the hot path, and all network and disk I/O goes through a per-shard io_uring ring in batches instead of a syscall per operation; with no JVM there are no garbage-collection pauses in the tail.

## What it costs

- Smaller ecosystem than Kafka and a storage format that has changed between releases
- Linux-only server design (no epoll fallback)

## Problems with the evidence

- Iggy got hugepages, mimalloc huge-page reservations and target-cpu=native; Kafka ran a stock single process
- Iggy saturated the instance's network link, so its own ceiling was not measured
- Durability is not matched: Kafka used acks=1 and Iggy's single-node default does not fsync every write
- SoftwareMill's analysis notes this broker-only benchmark comes from a commercial Iggy vendor and should be read against durability, message size, batching and hardware

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> | Throughput | **1,232 MB/s** | 371 MB/s | | Messages / s | **4.81 M** | 1.52 M | | p50 latency | **1.7 ms** | 3 ms | | p99 latency | **2.5 ms** | ~40 ms | | p99.9 latency | **2.8 ms** | ~80 ms |
>
> — [github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd0…](https://github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd066b5d2f0f/iggy/bench/README.md)

> - **Layer 1:** 256-byte messages, 1,000 per batch, 8 parallel producers.
>
> — [github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd0…](https://github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd066b5d2f0f/iggy/bench/README.md)

> | Streaming broker | AWS EC2 `c6id.4xlarge` | 16 | 32 GB | local NVMe | **Ubuntu 24.04, mainline kernel 7.0.10** |
>
> — [github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd0…](https://github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd066b5d2f0f/iggy/bench/README.md)

> | **Apache Iggy** | Built from source, release, `RUSTFLAGS="-C target-cpu=native"`, **raw binary (not containerized)**. `io_uring`, thread-per-core (8 shards). TCP transport. | | **Apache Kafka** | **KRaft mode (no ZooKeeper)**, single process, Java 17. |
>
> — [github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd0…](https://github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd066b5d2f0f/iggy/bench/README.md)

> | `vm.nr_hugepages` | **2048 × 2 MB** (≈ 4 GB) | back the allocator with hugepages for fewer TLB misses and a steadier tail |
>
> — [github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd0…](https://github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd066b5d2f0f/iggy/bench/README.md)

> --throughput -1 --producer-props bootstrap.servers=<broker>:9092 acks=1
>
> — [github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd0…](https://github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd066b5d2f0f/iggy/bench/README.md)

> | p99.9| **1,346 ms** | 10,022 ms |
>
> — [github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd0…](https://github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd066b5d2f0f/iggy/bench/README.md)

> **Tail latency** (both connectors latency-tuned, matched **2,000 rows/s**, 120k+ samples):
>
> — [github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd0…](https://github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd066b5d2f0f/iggy/bench/README.md)

> - **Single region, single broker node:** `replication_num = 1`; no cross-AZ replication in this test.
>
> — [github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd0…](https://github.com/velodb/velodb-demos/blob/8ae4f9e3c0aa3267ec5c5ad0d188dd066b5d2f0f/iggy/bench/README.md)

> Apache Iggy delivered roughly 3× the throughput at about 16× lower p99 latency
>
> — [velodb.io/blog/velodb-and-apache-doris-get-rust-native-streaming-in…](https://www.velodb.io/blog/velodb-and-apache-doris-get-rust-native-streaming-ingestion-with-apache-iggy)

> VeloDB and the Apache Doris community worked with LaserData and the Apache Iggy community to ship native connectors on both sides and to benchmark the combined stack end to end.
>
> — [velodb.io/blog/velodb-and-apache-doris-get-rust-native-streaming-in…](https://www.velodb.io/blog/velodb-and-apache-doris-get-rust-native-streaming-ingestion-with-apache-iggy)

> Apache Iggy is developed by the Apache community with significant contributions from LaserData
>
> — [velodb.io/blog/velodb-and-apache-doris-get-rust-native-streaming-in…](https://www.velodb.io/blog/velodb-and-apache-doris-get-rust-native-streaming-ingestion-with-apache-iggy)

> A broker-only benchmark, published by a commercial Iggy vendor, reports higher throughput and lower tail latency. To use those results, check the durability settings as well as message size, batching and hardware.
>
> — [softwaremill.com/apache-kafka-vs-apache-iggy-same-log-different-engine](https://softwaremill.com/apache-kafka-vs-apache-iggy-same-log-different-engine)

</details>
