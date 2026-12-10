# Raft Engine (log-structured store for TiKV's Multi-Raft logs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A bitcask-style append-only store for Raft logs that replaced RocksDB in TiKV, cutting write I/O by up to 40% and CPU by 10%.

| | |
|---|---|
| **Beats** | RocksDB as TiKV's Raft log store (the separate raftdb instance TiKV used before 6.1) |
| **Claimed result** | Compared with RocksDB as TiKV's log store: TiKV I/O write traffic reduced by up to 40%, CPU usage by 10%, foreground throughput improved by about 5% and tail latency reduced by 20% under certain loads (TiDB 5.4.0 release notes, repeated when it became the default in 6.1.0) |
| **Workload** | TiKV storing Multi-Raft log entries for a TiDB cluster; the loads are not described beyond "certain loads" |
| **Metric** | write I/O volume, CPU usage, foreground throughput and tail latency of TiKV |
| **Measured** | 2022-02 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Linux, macOS (TiKV's platforms); a pluggable file system layer |
| **Install** | cargo add raft-engine |
| **Links** | [repository](https://github.com/tikv/raft-engine) · [documentation](https://docs.rs/raft-engine) · [benchmark](https://docs.pingcap.com/tidb/stable/release-5.4.0/) |

## Verdict

PingCAP reports that, against the RocksDB raftdb it replaced inside TiKV, Raft Engine cut TiKV's write I/O by up to 40% and CPU by 10%, raised foreground throughput about 5% and cut tail latency 20% under certain loads; TiKV made it the default log store in TiDB 6.1.0, which is the strongest sign the numbers held. The gain is specific to append-mostly Raft logs, not a general RocksDB replacement.

**Why tier C:** First-party release notes with summary figures only: no workload, hardware or benchmark run is published, though the repository ships micro-benchmarks and a stress tool.

## Use it when

- Storing many Raft groups' logs (or any append-then-truncate per-key log) where RocksDB's compaction is wasted work
- Building on TiKV's raft-rs stack, where it is the default log store

## Skip it when

- You need general key-value storage with range scans: it keeps an index of every entry in memory and is built for consecutive log indexes
- Your logs are small enough that RocksDB's overhead does not show

## How it is fast

All Raft groups append to one shared, periodically rotated log file and keep an in-memory memtable of each group's keys and entry locations, so a log write is one sequential append with no LSM compaction. Truncated entries are reclaimed only when the caller runs purge_expired_files() (TiKV every 10 seconds), which compacts files with holes and names the groups whose old entries block it.

## What it costs

- The memtable holds the location of every live log entry, so memory grows with unapplied log size (TiKV added raft-engine.memory-limit in 6.1.0)
- The on-disk format changed in 5.4.0 and is not compatible with earlier versions

## Problems with the evidence

- Figures come from release notes with no published methodology, hardware or workload
- Measured inside TiKV against its RocksDB raftdb configuration of 2021-2022, not against a tuned RocksDB
- "Up to" and "under certain loads" mark best cases; the throughput gain is about 5%
- An independent October 2026 benchmark by the d-engine Raft library (a user, not a competitor; 3-node AWS c5.2xlarge cluster on gp3 EBS, every commit fsynced) swapped its default RocksDB-WAL Raft log for Raft Engine: single-client writes rose from 337 to 836 ops/s embedded and 312 to 712 standalone (+147.6% and +128.2%), writes at 100 to 200 in flight rose 9.1% and 9.4%, and reads were 0.7% to 7.2% lower; it attributes the gain to Raft Engine overwriting preallocated files (0.9 ms per sync against 2.7 ms for RocksDB's appending WAL), ran the two stores on different instance sets, and needed a forked Raft Engine because the published crate's Engine::sync() does nothing.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-10</summary>

> Support using Raft Engine as the log storage engine in TiKV. Compared with RocksDB, Raft Engine can reduce TiKV I/O write traffic by up to 40% and CPU usage by 10%, while improving foreground throughput by about 5% and reducing tail latency by 20% under certain loads.
>
> — [docs.pingcap.com/tidb/stable/release-5.4.0/](https://docs.pingcap.com/tidb/stable/release-5.4.0/)

> Note that the data format of Raft Engine in v5.4.0 is not compatible with previous versions.
>
> — [docs.pingcap.com/tidb/stable/release-5.4.0/](https://docs.pingcap.com/tidb/stable/release-5.4.0/)

> Since v6.1.0, TiDB uses Raft Engine as the default storage engine for logs. Compared with RocksDB, Raft Engine can reduce TiKV I/O write traffic by up to 40% and CPU usage by 10%, while improving foreground throughput by about 5% and reducing tail latency by 20% under certain loads.
>
> — [docs.pingcap.com/tidb/stable/release-6.1.0/](https://docs.pingcap.com/tidb/stable/release-6.1.0/)

> Support setting memory limit on Raft Engine
>
> — [docs.pingcap.com/tidb/stable/release-6.1.0/](https://docs.pingcap.com/tidb/stable/release-6.1.0/)

> Raft Engine is a persistent embedded storage engine with a log-structured design similar to [bitcask](https://github.com/basho/bitcask). It is built for [TiKV](https://github.com/tikv/tikv) to store [Multi-Raft](https://raft.github.io/) logs.
>
> — [github.com/tikv/raft-engine/blob/32b68d36cab7e4fab7746f44ee92d0fd70…](https://github.com/tikv/raft-engine/blob/32b68d36cab7e4fab7746f44ee92d0fd70941358/README.md)

> **Date**: October 18, 2026 | **Platform**: AWS us-east-1, 3 x c5.2xlarge nodes + 1 x c5.4xlarge client, 50 GB gp3 root volume (3,000 IOPS, 125 MB/s) | 3-round means | 8 B keys, 256 B values
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> | Scenario               | RocksDB WAL, default | raft-engine          | Throughput |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> | Single client write    | 337 (2.962 ms)       | 836 (1.196 ms)       | +147.6%    |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> | High concurrency write | 18,198 (5.494 ms)    | 19,860 (5.036 ms)    | +9.1%      |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> | Single client write    | 312 (3.204 ms)       | 712 (1.404 ms)     | +128.2%    |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> | High concurrency write | 32,068 (6.228 ms)    | 35,080 (5.696 ms)  | +9.4%      |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> | Eventual read          | 1,350,684 (0.001 ms) | 1,253,650 (0.001 ms) | -7.2%      |
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> and from a forked build of raft-engine (the published crate's `Engine::sync()` does nothing).
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

> Measured since: the RocksDB WAL sync averages 2.7 ms per commit on this volume (the append figure), against 0.9 ms for a log that overwrites preallocated files (Sections 1b and 1c).
>
> — [github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c…](https://github.com/deventlab/d-engine/blob/8a4b9eee4a0ba3435337aa541d2e808c978098fb/benches/reports/v0.3.0/bench_report_v0.3.0.md)

</details>
