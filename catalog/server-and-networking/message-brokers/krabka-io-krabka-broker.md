# krabka (Kafka-compatible broker, formerly Crabka)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Message brokers and MQTT](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Kafka-wire-compatible broker with its own KRaft quorum; its authors measure 131% of Apache Kafka 4.3.1's median max-rate throughput on one VM, with most of the gain on 100-byte messages.

| | |
|---|---|
| **Beats** | Apache Kafka 4.3.1 (apache/kafka image, KRaft, stock 1 GiB heap) in an OpenMessaging Benchmark run; Apache Kafka 4.2 under Strimzi 1.0 in an earlier six-broker GKE run |
| **Claimed result** | OMB run gh-41260722312-1 (krabka 1.1.5 vs Apache Kafka 4.3.1, one round per workload): the site reports '131% of Kafka's throughput' as the median over 14 max-rate workload and replication-factor pairs, range 99% to 755%, and 2.01x Kafka's CPU efficiency index. Publish msg/s, krabka vs Kafka: 100-byte, 16 partitions, RF3 1016357 vs 134570; 100-byte, 100 partitions, RF1 861953 vs 211987; 1 KiB, 16 partitions, RF1 374726 vs 273323; 1 KiB, 100 partitions, RF3 176346 vs 177590. End-to-end p99 at RF3 with 1 KiB messages: 402.00 ms vs 234.00 ms over 16 partitions and 716.00 ms vs 434.00 ms over 100. At a fixed 50,000 msg/s on one partition, RF3: publish p99 2.96 ms vs 199.40 ms. Earlier GKE run (six brokers, RF=3, Kafka 4.2 under Strimzi, mean of ten runs): 99.4k vs 70.0k msgs/s (1.42×) on 100-byte saturation, 20.0k vs 19.6k (1.02×) with acks=all, and 0.89× Strimzi's throughput in a leader-failover run. The publish ratios in the OMB run are 7.55x, 4.07x, 1.37x and 0.99x, and the p99 ratios 1.72x and 1.65x (derived from page data). |
| **Workload** | OpenMessaging Benchmark: upstream workloads through its Kafka driver with the Kafka 3.6.1 client, 1 topic with 1 to 100 partitions, 100-byte or 1 KiB messages, fixed rates of 10,000 to 100,000 msg/s and max-rate runs, at replication factor 1 and 3. Each broker ran alone on fresh storage with four CPUs and 10 GiB, writing through the page cache with acks=all. The earlier run drove six-broker RF=3 clusters on GKE with the project's own Rust load driver. |
| **Metric** | throughput (msg/s), publish and end-to-end p99 latency, broker CPU time |
| **Hardware** | OMB run: one 16-vCPU GCP VM (Intel Xeon @ 2.20GHz, 63 GiB), four logical CPUs and 10 GiB per broker, a separate client CPU set. GKE run: e2-standard-4 nodes (4 vCPU, 16 GiB), pd-ssd volumes |
| **OS** | Linux 7.0.0-1011-gcp, ext4 (OMB run) |
| **Toolchain** | krabka-broker:v1.1.5 image pinned by digest; rustc not stated (the repository now pins 1.99.1); OMB at 5b1fa70, Kafka client 3.6.1, Temurin 17 |
| **Measured** | 2026-11-01 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Linux (sendfile and kernel TLS on the fetch path); macOS and the BSDs use their sendfile; container image and Kubernetes operator |
| **Install** | docker pull ghcr.io/krabka-io/krabka-broker:v1.1.5 (not on crates.io) |
| **Links** | [repository](https://github.com/krabka-io/krabka-broker) · [documentation](https://krabka-io.github.io/) · [benchmark](https://krabka-io.github.io/benchmarks/) |

## Verdict

In the project's own OpenMessaging Benchmark run, krabka matched Kafka on every fixed-rate workload and beat it on most max-rate ones: a median of 131% of Kafka's throughput, from 99% to 755%. The 4x to 7.5x results are all 100-byte messages over 16 or 100 partitions. With 1 KiB messages the result runs from 1% slower to 37% faster, and at three replicas krabka's end-to-end p99 was up to 1.7x Kafka's on two max-rate workloads. Both runs are first-party, with one round per workload in the newer run, and all three replicas of each cluster shared one VM. Nobody else has published a comparison.

**Why tier C:** First-party. The harness, digest-pinned images, per-trial results and a provenance file (CPU, kernel, OMB commit, heap sizes) are public, so the run can be repeated. It reports one round per workload and doesn't name the rustc that built the broker image. The earlier GKE run averages ten runs per cell but is also first-party.

## Use it when

- You want a Kafka-protocol broker without a JVM and with a much smaller memory footprint, and can test it against your own clients
- Your traffic is many small records across many partitions, where the first-party run shows the largest throughput gains

## Skip it when

- You need proven failover behaviour: in the GKE run Strimzi failed over with no measured loss, while Crabka dropped a small number of in-flight records and took tens of seconds to recover
- Tail latency at high load with 1 KiB messages and three replicas matters: krabka's end-to-end p99 was 1.7x Kafka's on two such max-rate workloads
- You need a mature, independently benchmarked system; krabka is a 2026 project co-developed with AI agents and all its numbers are its own

## How it is fast

No JVM: brokers run in tens to hundreds of MiB where Kafka's peaked at 0.7 to 3.6 GiB in the same run. The produce path appends the producer's record batch as received, without decoding and re-encoding it, and fetches send log-segment bytes from the page cache with sendfile, through kernel TLS on encrypted connections. The authors don't explain the large gains on 100-byte messages across many partitions.

## What it costs

- Kafka compatibility is reimplemented: the project runs Kafka's JVM clients and tools in its test suites, but behaviour can still differ from Kafka in corner cases.
- Young codebase with a small user base compared with Apache Kafka.

## Problems with the evidence

- Both comparisons were run and published by the krabka authors; no third-party measurement was found.
- The OMB run reports one measured round per workload. The site's release-by-release table marks the 1.0.1 and 1.0.3 runs as having uncontrolled SSD trim, so cross-release changes mix code and test conditions.
- All three brokers of each cluster ran on one VM with separate CPU sets, so at RF3 replication travelled between brokers on the same host, not over a network.
- Kafka ran with the harness's 1 GiB heap (Kafka's stock setting) inside a 10 GiB container budget; a larger heap or tuned broker settings were not tried.
- Writes are buffered on both sides (page cache, acks=all); the page says this does not establish equal crash durability.
- On fixed-rate workloads every broker delivers the offered rate, so the throughput gains come only from the max-rate workloads; the backlog workloads' end-to-end p99 is dominated by a 100 GB backlog wait.
- The six-broker GKE comparison is from the earlier Crabka repository (Strimzi 1.0, Kafka 4.2) and may not reflect krabka 1.1.5.

## Evidence

<details>
<summary>30 quotes from the sources, checked 2026-12-08</summary>

> Latest full OMB run · krabka 1.1.5
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> 14 workload / replication-factor pairs. 1 measured round per workload.
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> 131% of Kafka’s throughput Median; workload range 99% to 755% 2.01× Kafka’s CPU efficiency index
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> Throughput = the lower of a workload’s publish and consume rates, so a consumer that falls behind does not raise it. CPU efficiency index = throughput ÷ total broker CPU time, relative to Kafka.
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> run by its Kafka driver and Kafka 3.6.1 client against every broker: krabka 1.1.5, Apache Kafka 4.3.1, and Redpanda 26.2.2.
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> Each shard ran on one 16-vCPU machine, the brokers one at a time, with fresh storage per trial, four CPUs and 10 GiB per broker, and a separate client.
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> Writes are buffered: Kafka and krabka acknowledge in-sync replication with acks=all
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> This does not establish equal crash durability.
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> Disk preparation can change between runs; each row records SSD trim.
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> 1 topic · 1 partitions per topic · 1,024-byte messages · 50,000 messages/s offered · 15-minute measurement
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> 1.0.1 Uncontrolled trim 75% 98% 1.24× 1.0.3 Uncontrolled trim 97% 99% 1.12× 1.0.5 Trimmed SSD
>
> — [krabka-io.github.io/benchmarks/](https://krabka-io.github.io/benchmarks/)

> Run: gh-41260722312-1. Mode: full. Status: complete.
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/benchmarks/openmessaging/gh-41260722312-1/summary.md)

> Shared host, sequential fresh clusters; 4 logical CPUs and 10 GiB per broker.
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/benchmarks/openmessaging/gh-41260722312-1/summary.md)

> | max-rate-1-topic-16-partitions-100b | 3 | krabka | 1 | 1016357 | 1016351 | 71.08 | 96.00 | 481.02 | 174.12 | | max-rate-1-topic-16-partitions-100b | 3 | kafka | 1 | 134570 | 134597 | 12.55 | 497.00 | 745.51 | 2964.63 |
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/benchmarks/openmessaging/gh-41260722312-1/summary.md)

> | max-rate-1-topic-100-partitions-100b | 1 | krabka | 1 | 861953 | 861954 | 12.50 | 34.00 | 209.75 | 51.32 | | max-rate-1-topic-100-partitions-100b | 1 | kafka | 1 | 211987 | 211992 | 5.68 | 50.00 | 225.12 | 999.53 |
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/benchmarks/openmessaging/gh-41260722312-1/summary.md)

> | max-rate-1-topic-16-partitions-1kb | 1 | krabka | 1 | 374726 | 374724 | 167.60 | 172.00 | 312.91 | 81.79 | | max-rate-1-topic-16-partitions-1kb | 1 | kafka | 1 | 273323 | 273324 | 238.15 | 245.00 | 458.38 | 1218.25 |
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/benchmarks/openmessaging/gh-41260722312-1/summary.md)

> | max-rate-1-topic-16-partitions-1kb | 3 | krabka | 1 | 178195 | 178197 | 397.69 | 402.00 | 515.50 | 198.95 | | max-rate-1-topic-16-partitions-1kb | 3 | kafka | 1 | 172145 | 172151 | 147.05 | 234.00 | 887.84 | 3349.16 |
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/benchmarks/openmessaging/gh-41260722312-1/summary.md)

> | max-rate-1-topic-100-partitions-1kb | 3 | krabka | 1 | 176346 | 176343 | 708.60 | 716.00 | 630.22 | 213.18 | | max-rate-1-topic-100-partitions-1kb | 3 | kafka | 1 | 177590 | 177586 | 418.72 | 434.00 | 967.37 | 3644.10 |
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/benchmarks/openmessaging/gh-41260722312-1/summary.md)

> | 1-topic-1-partition-1kb | 3 | krabka | 1 | 50012 | 50012 | 2.96 | 3.00 | 1725.89 | 183.91 | | 1-topic-1-partition-1kb | 3 | kafka | 1 | 50021 | 50021 | 199.40 | 201.00 | 2142.53 | 3530.84 |
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/benchmarks/openmessaging/gh-41260722312-1/summary.md)

> Intel(R) Xeon(R) CPU @ 2.20GHz
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/benchmarks/openmessaging/gh-41260722312-1/provenance.json)

> 7.0.0-1011-gcp
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/benchmarks/openmessaging/gh-41260722312-1/provenance.json)

> kafka_heap_bytes: GIB,
>
> — [github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da231…](https://github.com/krabka-io/krabka-io.github.io/blob/37aef2b1601a7492da2317607e57b540bba22e5f/scripts/benchmark.mjs)

> | Strimzi | Strimzi 1.0, **Apache Kafka 4.2** (KRaft), JVM, 6 brokers, RF=3 |
>
> — [github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829…](https://github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829324146f/website/content/benchmarks/crabka-vs-strimzi.md)

> **Every cell is the mean of ten runs**
>
> — [github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829…](https://github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829324146f/website/content/benchmarks/crabka-vs-strimzi.md)

> | **small-msg-saturate** (100 B, acks=leader) | 99.4k msgs/s | 70.0k msgs/s | **1.42×** |
>
> — [github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829…](https://github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829324146f/website/content/benchmarks/crabka-vs-strimzi.md)

> | **mixed-acks** (1 KiB, acks=all) | 20.0k msgs/s | 19.6k msgs/s | 1.02× |
>
> — [github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829…](https://github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829324146f/website/content/benchmarks/crabka-vs-strimzi.md)

> Crabka's whole-run failover throughput trails Strimzi's at 0.89×.
>
> — [github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829…](https://github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829324146f/website/content/benchmarks/crabka-vs-strimzi.md)

> Strimzi fails over transparently, with no measured message loss. Crabka recovers in tens of seconds.
>
> — [github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829…](https://github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829324146f/website/content/benchmarks/crabka-vs-strimzi.md)

> The produce path also appends the producer's record batch verbatim, without a decode and re-encode round trip.
>
> — [github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829…](https://github.com/robot-head/crabka/blob/698930e5f2a80d8daefb5c33432da2829324146f/website/content/benchmarks/crabka-vs-strimzi.md)

> A human maintainer and AI coding agents codeveloped krabka-broker.
>
> — [github.com/krabka-io/krabka-broker/blob/95419454ecb5d2457926a9779c6…](https://github.com/krabka-io/krabka-broker/blob/95419454ecb5d2457926a9779c6e2a3b2744b017/README.md)

</details>
