# Fluvio (distributed streaming engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Message brokers and MQTT](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust streaming engine with WebAssembly stream processing; its vendor measured 1.5x Kafka's producer throughput and far lower P99, against an untuned single-node Kafka.

| | |
|---|---|
| **Beats** | Apache Kafka installed from its quickstart guide with default JVM settings, single node, on the same machine |
| **Claimed result** | 200,000 records of 5120 bytes, producer only: M1 Max 76,923 vs 49,346 records/s, 394.6 vs 240.95 MB/sec, P99 5.8ms vs 132ms; AWS C7g.xlarge 37,195 vs 26,780 records/s, 190.8 vs 130.77 MB/sec, P99 10.8ms vs 419ms; 'At default configs Fluvio does 1.5 times the throughput and 20 to 38 times better latency'; idle RAM ~50 MB vs ~1 GB |
| **Workload** | A single producer sending 200,000 records of 5,120 bytes to a single-node cluster, using fluvio benchmark producer and kafka-producer-perf-test with unlimited throughput, Kafka run first on each machine. |
| **Metric** | records/s, MB/s and P99 producer latency |
| **Hardware** | MacBook Pro with Apple M1 Max, 32 GB; AWS EC2 C7g.xlarge (4 vCPU Graviton3, 8 GB, EBS) |
| **OS** | macOS; Ubuntu LTS on EC2 |
| **Toolchain** | Latest Fluvio, Rust, Java and Kafka as of February 2025 (versions not stated) |
| **Measured** | 2025-02-11 |
| **Last commit** | 2026-05-14 |
| **Platforms** | Linux, macOS; Kubernetes |
| **Install** | The fluvio installer script (fvm), or build from source with cargo |
| **Links** | [repository](https://github.com/fluvio-community/fluvio) · [documentation](https://www.fluvio.io/docs/) · [benchmark](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/) |

## Verdict

InfinyOn's run shows Fluvio's producer at 394.6 vs 240.95 MB/s on an M1 Max and 190.8 vs 130.77 MB/s on a 4 vCPU Graviton instance, with P99 latency of 5.8 vs 132 ms and 10.8 vs 419 ms. Both brokers ran their quickstart defaults on a single node with no replication, Kafka's JVM was untuned and still warming up (its first runs were far slower), each side used its own producer benchmark tool, and only one producer workload was tested. The 1.5x throughput is plausible for that setup; the 20-38x latency gap mostly measures default Kafka producer and JVM settings.

**Why tier C:** First-party vendor blog; machines and commands are given, but versions are 'latest', results are single runs read off each tool's own output, and no raw data is published.

## Use it when

- Small or edge deployments where Kafka's ~1 GB idle JVM footprint matters
- You want in-broker stream processing with WebAssembly SmartModules

## Skip it when

- You need the Kafka protocol, clients or ecosystem: Fluvio has its own wire protocol
- Replicated production clusters where these single-node, default-config numbers do not apply

## How it is fast

A native Rust broker built on async I/O, with no JVM start-up, heap or garbage-collection pauses, so the producer path reaches steady throughput and low tail latency without warm-up or GC tuning.

## What it costs

- Much smaller community and connector ecosystem than Kafka
- Project maintenance moved from InfinyOn to a community organization

## Problems with the evidence

- Kafka was not tuned (default JVM and GC, default producer settings) and both ran with replication factor 1
- Different benchmark clients on each side
- Kafka's figures improved as the JVM warmed up; early runs were 181 MB/s with a 541 ms P99

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> February 11, 2025
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

> We followed the Apache Kafka Quickstart gide to get Kafka installed and setup.
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

> We ran a series of benchmarks with 200,000 records at 5120 bytes each.
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

> fluvio benchmark producer --num-records 200000 --record-size 5120
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

> Metric Fluvio on M1 Max Kafka on M1 Max Records/sec 76,923 49,346 Throughput 394.6 MB/sec 240.95 MB/sec P99 Latency 5.8ms 132ms
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

> Metric Fluvio on EC2 Kafka on EC2 Records/sec 37,195 26,780 Throughput 190.8 MB/sec 130.77 MB/sec P99 Latency 10.8ms 419ms
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

> We initiated Kafka and initially observed 181 MB/s throughput with a P99 latency of 541 ms.
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

> At this point the JVM and Kafka needed ~1 GB of idling RAM
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

> Fluvio required near 0% of CPU cycles and ~50 MB of RAM
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

> At default configs Fluvio does 1.5 times the throughput and 20 to 38 times better latency.
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

> AWS EC2 C7G XLarge instance with ARM64 Graviton Processors 4 vCPUs, 8 GB RAM, and Elastic Block Storage running Ubuntu latest LTS version.
>
> — [infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/](https://infinyon.com/blog/2025/02/kafka-vs-fluvio-bench/)

</details>
