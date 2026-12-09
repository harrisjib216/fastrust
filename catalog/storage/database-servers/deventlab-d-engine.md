# d-engine

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Embeddable Raft coordination engine (KV, watches, leader election); ahead of etcd on writes with an experimental log store, behind on single-client writes by default.

| | |
|---|---|
| **Beats** | etcd v3.7.2 on the same AWS instance shape, driven by etcd's documented benchmark tool |
| **Claimed result** | Embedded mode vs etcd (ops/s): write, 1 in flight 836 vs 605 (1.38×); write, 100 in flight 19,860 vs 10,064 (1.97×); linearizable read 368,068 vs 64,071 (5.74×); eventual vs serializable read 1,253,650 vs 148,709 (8.43×). Standalone, the like-for-like pair: writes 35,080 vs 17,143 ops/s (2.05x); single-client write 712 vs 605 ops/s (1.18x); eventual vs serializable read 212,625 vs 147,426 ops/s (1.44x); linearizable read 0.90x. With the default log store single-client write is 0.52x (standalone) and 0.56x (embedded) of etcd |
| **Workload** | Three-node cluster, 8 B keys and 256 B values, writes and reads at 1, 100 (embedded) or 200 (standalone) requests in flight; every write fsynced before acknowledgement |
| **Metric** | throughput (ops/s), mean of 3 rounds; average and p99 latency |
| **Hardware** | AWS us-east-1, 3 × c5.2xlarge nodes plus a c5.4xlarge client, 50 GB gp3 root volumes (3,000 IOPS, 125 MB/s) |
| **OS** | Ubuntu 20.04 LTS, ext4 |
| **Toolchain** | Rust 1.89.0 (rust-toolchain.toml); etcd v3.7.2 |
| **Measured** | 2026-10-18 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux and other Tokio targets; embedded in a Rust process or run standalone with a network client |
| **Install** | cargo add d-engine |
| **Links** | [repository](https://github.com/deventlab/d-engine) · [documentation](https://docs.rs/d-engine) · [benchmark](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md) |

## Verdict

The README headline (1.38x-8.43x over etcd) is embedded mode: in-process calls that skip serialization and the network, against etcd reached over the network. The README itself says the read ratios measure that. The like-for-like standalone pair is closer: writes at 200 in flight 2.05x, single-client writes 1.18x, eventual vs serializable reads 1.44x, linearizable reads 0.90x. Even those use an experimental raft-engine log store that is not part of the release; with the default RocksDB log store single-client writes are about half of etcd's (0.52x standalone, 0.56x embedded). The figures are for v0.3.0, while crates.io still has 0.2.4.

**Why tier A:** Benchmarks in the repository with a pinned toolchain (1.89.0), exact AWS instance types, disk, OS, commands and three rounds per case; run by the authors.

## Use it when

- A Rust service that needs consensus-backed configuration, leader election or a small strongly consistent KV without running etcd
- Read-heavy coordination data that can be read in-process

## Skip it when

- You need etcd's ecosystem, maturity and client compatibility
- Single-client write latency with the default storage: it trails etcd by about half

## How it is fast

Raft runs inside the application process, so embedded reads and writes skip serialization and the network hop. Lease and eventual reads are served locally by a read actor. The optional raft-engine log store syncs by overwriting preallocated files, which on EBS costs about a third of an appending fdatasync.

## What it costs

- Embedding ties the consensus engine's lifecycle and resources to the application process
- Since v0.3.0 every commit waits for fdatasync, which cut write throughput by 45-83% against v0.2.4 in the same report

## Problems with the evidence

- Embedded numbers compare in-process calls with etcd over the network
- The best figures use an experimental raft-engine log store that is not part of v0.3.0
- The report calls the ratios indicative (about ±20%); run by the authors

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Embedded mode against etcd v3.7.2, same AWS instance shape (3 × c5.2xlarge, gp3 disk),
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/README.md)

> | Write, 1 in flight | 605 | 836 | 1.38× |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/README.md)

> | Write, 100 in flight | 10,064 | 19,860 | 1.97× |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/README.md)

> | Linearizable read | 64,071 | 368,068 | 5.74× |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/README.md)

> | Eventual read (etcd: serializable) | 148,709 | 1,253,650 | 8.43× |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/README.md)

> Embedded calls skip serialization and the network, so the read ratios measure that, not only the engine.
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/README.md)

> With the default RocksDB log store, single-client write is slower than etcd (0.56×);
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/README.md)

> Three rounds per case on different instances of the same shape; ratios are indicative (about ±20%).
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/README.md)

> **Date**: October 18, 2026 | **Platform**: AWS us-east-1, 3 x c5.2xlarge nodes + 1 x c5.4xlarge client, 50 GB gp3 root volume (3,000 IOPS, 125 MB/s)
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> Standalone (200 in-flight): writes 35,080 vs 17,143 ops/s (**2.05x**), single-client write 712 vs 605 ops/s (**1.18x**), eventual read vs etcd's serializable read 212,625 vs 147,426 ops/s (**1.44x**); linearizable read is 0.90x.
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> These are the numbers with the optional raft-engine log store, an experimental setting that is not part of the v0.3.0 release; with the default log store the single-client write is behind etcd (0.52x standalone, 0.56x embedded) and the 200-in-flight write is 1.87x.
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> Standalone is the like-for-like pair: etcd is also reached through a network client.
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> | OS | Ubuntu 20.04 LTS (Canonical AMI), ext4 root filesystem |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0_environment.md)

> channel = "1.89.0"
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/rust-toolchain.toml)

</details>
