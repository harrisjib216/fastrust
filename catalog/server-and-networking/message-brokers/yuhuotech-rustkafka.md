# RustKafka (Kafka-compatible broker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Message brokers and MQTT](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Very new Kafka-protocol broker in safe Rust; its author's single-VM run puts it 2% to 48% ahead of Kafka 4.4.0 on producer throughput and 4x on a cold read.

| | |
|---|---|
| **Beats** | Apache Kafka 4.4.0 and 4.2.2, single broker with a 3 GiB heap, driven by Kafka's own perf-test tools |
| **Claimed result** | Kafka's perf-test tools on one 4-vCPU VM, 12 partitions, acks=1, RustKafka vs Apache Kafka 4.4.0: W1 one producer, 1M × 1 KB: 220,459 vs 158,428 msg/s (+39.2%), p99 38 ms vs 237 ms; W2 linger=0, 256 B: 209,644 vs 205,550 msg/s (+2.0%), p99 51 ms vs 36 ms; W3 LZ4: 173,250 vs 117,192 msg/s (+47.8%); W4 four producers: 157,196 vs 136,323 msg/s (+15.3%); W5 cold-read consumer: 535,045 vs 129,786 msg/s (4.12×); W6 four consumers: 280,308 vs 199,581 msg/s (+40.4%). RSS after the runs 440 MB vs 1,158 MB; cold start 3 ms vs 2,446 ms. |
| **Workload** | Single-node broker, 12-partition topic, acks=1, Kafka 4.x kafka-producer-perf-test.sh and kafka-consumer-perf-test.sh run on the same VM: 1M 1 KB records from one producer (batch 64 KB, linger 5 ms), 200k 256 B records with linger 0, 1M LZ4-compressed records, 2M records from four producers, a cold read of 1M records by one consumer, and 2M records read by four consumers. RustKafka ran with its default 100 ms periodic fdatasync; Kafka with its default page-cache flushing. |
| **Metric** | throughput (msg/s), producer latency, RSS |
| **Hardware** | Tencent Cloud CVM, 4 vCPU Intel Xeon Platinum 8576C, 7.4 GiB RAM, ext4 cloud disk (~109 MB/s raw sequential write) |
| **OS** | Ubuntu 24.04.5 LTS, Linux 6.8 |
| **Toolchain** | rustc 1.100.1; OpenJDK 21.0.13.1; Kafka -Xmx3G -Xms3G |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | git clone https://github.com/yuhuotech/rustkafka && cargo build --release --bin rustkafka (not on crates.io) |
| **Links** | [repository](https://github.com/yuhuotech/rustkafka) · [benchmark](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md) |

## Verdict

The README reports RustKafka ahead of Kafka 4.4.0 on all six workloads: 1.39x on one producer with 1 KB messages, 1.48x with LZ4, but only 2% ahead with linger=0, where Kafka's p99 was lower (36 ms vs 51 ms). The headline 4.12x is a cold-read consumer. It is a single first-party run of each workload, with broker and clients sharing a 4-vCPU VM. The Linux benchmark script is not published, and the repository's first public commit was on 2026-12-05.

**Why tier C:** First-party. The VM, kernel, rustc, JDK and Kafka settings are stated, but the script in the repository runs a smaller macOS comparison (200,000 records, 6 partitions, Kafka 4.2.2 only), not the six Linux workloads, and each workload was run once.

## Use it when

- You are evaluating a JVM-free Kafka-protocol broker for a small single-node deployment and can run your own tests

## Skip it when

- Production use: the project is days old in public, and its multi-host and long-running soak tests are listed as not yet done
- Low-latency producers with linger=0, where Kafka 4.4.0's p99 was lower in the author's own table

## How it is fast

A native binary with no JVM, so less memory and a near-instant start. The author credits a background fdatasync every 100 ms for keeping the page cache drained instead of hitting the Linux dirty-page limit, and vectored writes, a buffer pool and a raw-bytes fetch path for the read results; the smaller RSS also leaves more of the 7.4 GiB VM to the page cache for cold reads.

## What it costs

- Kafka compatibility is reimplemented and its control plane uses openraft, so it cannot join an existing Kafka KRaft quorum; migration is blue-green per the README.

## Problems with the evidence

- First-party, one run per workload, published in the README of a repository whose first public commit was on 2026-12-05.
- Broker and load generators shared one 4-vCPU, 7.4 GiB VM, so client CPU and page cache compete with the broker; on such a small VM Kafka's 3 GiB heap also leaves less page cache for the cold-read test.
- The script in the repository runs a 200,000-record, 6-partition comparison against Kafka 4.2.2 on macOS; the six Linux workloads were run with a script that is not published.
- acks=1 on a single node: replication was not part of the comparison.
- The W5 4.12x includes consumer start-up; on fetch bandwidth alone the README gives 2.34x.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Measured on Tencent Cloud CVM (Ubuntu 24.04.5 LTS, Linux 6.8, **4 vCPU Intel Xeon Platinum 8576C**, **7.4 GiB RAM**, ext4 cloud disk ~109 MB/s raw sequential write) using Apache Kafka's official `kafka-producer-perf-test.sh` and `kafka-consumer-perf-test.sh` (12 partitions, `acks=1`, Kafka 4.2.2 & 4.4.0 configured with `-Xmx3G -Xms3G`
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md)

> | **Cold Start Time** | **3 ms** | 2,683 ms | 2,446 ms | **815× faster** |
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md)

> | **W1 Single Producer (1M × 1KB)** | **220,459 msg/s (avg 3.20ms, p99 38ms)** | 162,206 msg/s (avg 34.1ms, p99 176ms) | 158,428 msg/s (avg 36.6ms, p99 237ms) | **+39.2% / 11.4× lower avg** |
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md)

> | **W2 Low Latency (200k × 256B, linger=0)** | **209,644 msg/s (avg 8.39ms, p50 5ms)** | 165,563 msg/s (avg 17.8ms, p50 15ms) | 205,550 msg/s (avg 11.7ms, p50 9ms, p99 36ms) | **+2.0% / 28% lower avg** |
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md)

> | **W3 LZ4 Compressed (1M × 1KB)** | **173,250 msg/s (avg 2.77ms, p99 62ms)** | 141,323 msg/s (avg 29.3ms, p99 430ms) | 117,192 msg/s (avg 77.8ms, p99 752ms) | **+47.8% / 12.1× lower p99** |
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md)

> | **W4 4 Concurrent Producers (2M × 1KB)** | **157,196 msg/s (avg 12.6–15.2ms, p99 158–176ms)** | 136,101 msg/s (avg 351–444ms, p99 1.08–1.45s) | 136,323 msg/s (avg 189–235ms, p99 645–750ms) | **+15.3% / 15.2× lower avg** |
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md)

> | **W5 Single Cold-Read Consumer (1M × 1KB)** | **535,045 msg/s (pure fetch 682.9 MB/s)** | 107,585 msg/s (pure fetch 197.2 MB/s) | 129,786 msg/s (pure fetch 291.7 MB/s) | **4.12× total / 2.34× pure fetch** |
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md)

> | **W6 4 Concurrent Consumers (2M × 1KB)** | **280,308 msg/s (273.7 MB/s)** | 205,318 msg/s (200.5 MB/s) | 199,581 msg/s (194.9 MB/s) | **+40.4%** |
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md)

> | **Post-Benchmark / Peak RSS** | **440 MB / 448 MB** | 1,624 MB / 1,624 MB | 1,158 MB / 1,158 MB | **2.63× lower memory** |
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md)

> Current Linux benchmarks were run on a 4-vCPU cloud VM (POSIX `pread`/`writev` backend); bare-metal `io_uring` / `sendfile` and multi-generator 10GbE saturation numbers have not yet been published.
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/README.md)

> `rustc 1.100.1`
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/docs/testing-report.md)

> 使用官方 Apache Kafka 自带压测与校验工具（OpenJDK 21.0.13.1）完成同机四方性能基准
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/docs/testing-report.md)

> **209,644 msg/s (51.2 MB/s)**, avg **8.39ms**, p50 **5ms**, p99 51ms
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/docs/testing-report.md)

> Apache Kafka 默认采用操作系统 Page Cache 异步落盘（`log.flush.interval.messages = Long.MAX_VALUE`）；RustKafka 单机默认启用 `FlushPolicy::Periodic`（每 100ms 后台无锁 `fdatasync`）
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/docs/testing-report.md)

> NUM_RECORDS="${NUM_RECORDS:-200000}"
>
> — [github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9…](https://github.com/yuhuotech/rustkafka/blob/6b80ef5f8a8734d7ee3ac8547c316d9582cce198/tests/compat/run_perf_compare.sh)

</details>
