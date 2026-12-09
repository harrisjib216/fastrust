# RocketMQ-Rust (broker and gRPC proxy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Message brokers and MQTT](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust reimplementation of Apache RocketMQ; matched or beat the Java broker in 23 of 26 cloud workloads, mostly by 1.0-1.7x, slower on replicated async sends.

| | |
|---|---|
| **Beats** | Apache RocketMQ 5.5.0 (Java) on JDK 8, same Alibaba Cloud instances |
| **Claimed result** | 1 KiB messages, Rust vs Java msg/s: sync 5,720 vs 3,328 (1.72×), async 1×256 89.8k vs 87.1k (1.03×), async 4×64 98.3k vs 79.6k (1.23×), LitePull 129.1k vs 93.7k (1.38×); CPU per synchronous message 71 vs 237 µs; Java-producer cross-check 98.4k vs 107.2k (0.92×). gRPC proxy: sync 1,158 vs 909 (1.27×), 32×4 82.5k vs 37.6k (2.20×). Three-replica controller mode: sync 1.31×, async 0.93× and 0.94×. Rust matched or exceeded Java in 23 of 26 workloads |
| **Workload** | Cross-host message-broker benchmark of 26 workloads (sync, async, LitePull and flush modes with 1 KiB and 64 KiB messages, a gRPC proxy in front of the same Rust broker, and three-replica controller mode), means of two to four final-round runs alternating the two implementations on the same instances |
| **Metric** | throughput (messages/s), p99 latency, CPU time per message |
| **Hardware** | Alibaba Cloud Intel Xeon 6982P-C instances: 8-vCPU brokers with local NVMe, an 8-vCPU proxy and a 16-vCPU load generator |
| **OS** | Ubuntu 24.04, Linux 6.8 |
| **Toolchain** | RocketMQ-Rust revision 8bed52240 with PGO+BOLT for the broker and PGO for the proxy (rustc version not stated); Java side on JDK 8 |
| **Measured** | 2026-11-28 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (benchmarked); the project also builds for macOS and Windows |
| **Install** | Release binaries or build from source; client crates on crates.io |
| **Links** | [repository](https://github.com/mxsm/rocketmq-rust) · [documentation](https://rocketmqrust.com/) · [benchmark](https://dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-against-apache-rocketmq-550-1ib3) |

## Verdict

Rust matched or beat Java throughput in 23 of 26 workloads, with the clearest gains on synchronous sends (1.72x) and the gRPC proxy at high concurrency (up to 2.20x); asynchronous single-broker sends are within 3-23%, replicated async sends are slower (0.93-0.94x) and a Java-producer cross-check was 0.92x. The Rust build was PGO+BOLT-optimised while Java ran on JDK 8, and the project README itself says no head-to-head figures are published.

**Why tier C:** Maintainer-reported release post with the instance types, OS, revision and build options; the full matrix is in a project issue, but the run is not independently replicated and the JVM is an old JDK 8.

## Use it when

- Synchronous or low-concurrency producers where per-message CPU and latency dominate
- A gRPC proxy tier serving many concurrent clients

## Skip it when

- Replicated asynchronous workloads, where it was 0.93-0.94x Java
- You depend on features or operational tooling of the Java distribution not yet covered; 1.0 to 1.1 already required migration of APIs and configuration

## How it is fast

A Tokio-based broker and store without JVM garbage collection, with reworked CommitLog appends and reads, concurrent send forwarding in the gRPC proxy, and profile-guided plus BOLT post-link optimisation of the benchmarked binaries; per-message CPU is about a third of Java's on synchronous sends.

## What it costs

- An independent reimplementation: wire and file compatibility with Apache RocketMQ has to be tracked release by release

## Problems with the evidence

- The project README states that no head-to-head figures are published and asks users to measure their own workload
- Java ran on JDK 8 against a PGO+BOLT-optimised Rust build
- The benchmark predates the final 1.1.0 tag
- Earlier latency measurements were invalidated by a client scheduling fix and should not be mixed with these

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> On November 28, 2026, the cross-machine retest ran on Alibaba Cloud Beijing. The load generator, NameServer and Controller shared a 16-vCPU instance; each Broker had eight vCPUs and local NVMe. The Proxy had eight vCPUs. Both implementations used Ubuntu 24.04, Linux 6.8 and Intel Xeon 6982P-C instances.
>
> — [dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-aga…](https://dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-against-apache-rocketmq-550-1ib3)

> The tested Rust revision was 8bed52240, with PGO+BOLT for Broker and PGO for Proxy. Apache RocketMQ 5.5.0 ran on JDK 8.
>
> — [dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-aga…](https://dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-against-apache-rocketmq-550-1ib3)

> Across 26 workloads, Rust matched or exceeded Java throughput in 23; all 26 reported zero failures in the final retest.
>
> — [dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-aga…](https://dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-against-apache-rocketmq-550-1ib3)

> Sync 5,720 3,328 1.72× Async 1×256 89.8k 87.1k 1.03× Async 4×64 98.3k 79.6k 1.23× Async 16×16 94.1k 80.5k 1.17× LitePull 129.1k 93.7k 1.38×
>
> — [dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-aga…](https://dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-against-apache-rocketmq-550-1ib3)

> For synchronous 1 KiB sends, CPU time per message was 71 µs on Rust versus 237 µs on Java. LitePull used 12 versus 20 µs. The Java-producer cross-check with 256 threads on a single connection yielded 98.4k versus 107.2k messages/s (0.92×).
>
> — [dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-aga…](https://dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-against-apache-rocketmq-550-1ib3)

> Sync 1,158 909 1.27× 1.23 / 1.44 1×256 49.3k 47.2k 1.05× 6.47 / 8.21 4×64 94.4k 64.7k 1.46× 5.19 / 10.11 32×4 82.5k 37.6k 2.20× 2.85 / 7.94
>
> — [dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-aga…](https://dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-against-apache-rocketmq-550-1ib3)

> With two required replica acknowledgements and asynchronous disk flush, synchronous sends reached 1.31× Java throughput. Async throughput was 0.93× at 1×256 and 0.94× at 4×64.
>
> — [dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-aga…](https://dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-against-apache-rocketmq-550-1ib3)

> It is maintainer-reported, not independently replicated or a universal capacity guarantee.
>
> — [dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-aga…](https://dev.to/mxsm/rocketmq-rust-110-released-26-cross-host-benchmarks-against-apache-rocketmq-550-1ib3)

> No head-to-head figures are published, because throughput depends on hardware, storage, message size, and flush and replication policy.
>
> — [github.com/mxsm/rocketmq-rust/blob/fca618314a9df98f81a4342f5216b104…](https://github.com/mxsm/rocketmq-rust/blob/fca618314a9df98f81a4342f5216b1049cac3e15/README.md)

</details>
