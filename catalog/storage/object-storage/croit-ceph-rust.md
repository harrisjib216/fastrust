# croit ceph-rust (FlashStore OSD, librustyrados, librustyrbd)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [S3-compatible object storage](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `LGPL-3.0-only (OSD and tools); MPL-2.0 OR LGPL-2.1-only OR LGPL-3.0-only (client libraries)` · 🟢 active

> Clean-room Rust rewrite of the Ceph OSD and RADOS/RBD clients that drops into Ceph clusters; about 1.5x BlueStore throughput on NVMe in vendor tests.

| | |
|---|---|
| **Beats** | Stock Ceph 21.2.0 (C++): ceph-osd with BlueStore, and the stock librados/librbd clients, on the same cluster |
| **Claimed result** | OSD vs BlueStore, 30 NVMe OSDs: throughput +50% on average (up to +123%) on the replicated pool and +54% (up to +187%) erasure-coded; p99 latency −52% and −57%; 64K random reads on par at 0.99x. OMAP: 22% faster on average on 30 OSDs and 23% on one, lowest tests 0.70x. Clients vs stock librados/librbd: faster or equal in all 18 cells, 4 MiB RBD writes 2.1x (17.9 vs 8.5 GB/s), 4 MiB reads up to 1.95x, 4K random read (QD32) 1.56x |
| **Workload** | fio with the rados engine on stock librados against a replicated (size 3) and a 2+2 erasure-coded pool, 10 tests each at 48 clients × QD16 (64K, 4K and mixed), plus queue-depth-1, 4 MiB object, OMAP key/value and RBD client tests; one run per test per engine. |
| **Metric** | throughput, p99 latency, OSD CPU per operation |
| **Hardware** | Five AMD EPYC 9455P servers with 30 NVMe OSDs, 6 dedicated cores per OSD, 2 × 200 Gbit/s, kernel TCP (no RDMA) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux 5.14+ with io_uring; NVMe with power-loss protection and 4 KiB sectors; Ceph v21.2.0 (Umbrella) clusters |
| **Install** | .deb/.rpm packages from the GitHub releases, or cargo build --release -p croit-flashstore-osd |
| **Links** | [repository](https://github.com/croit/ceph-rust) · [benchmark](https://www.croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd) |

## Verdict

On croit's 30-OSD EPYC cluster the Rust OSD averages +50% (replicated) and +54% (erasure-coded) throughput over BlueStore with lower p99 and CPU per operation, and the Rust clients match or beat librados/librbd in all 18 cells. But it is a preview, each test ran once per engine, OMAP results range down to 0.70x, and the benchmark tooling is not in the published snapshot.

**Why tier C:** Vendor measurements with the cluster hardware, Ceph version, fio/RADOS method and per-test results described, but single runs and no published benchmark tooling ("test labs and benchmark tooling" are excluded from the source snapshot).

## Use it when

- Ceph clusters on NVMe with power-loss protection where small-I/O throughput or OSD CPU is the limit
- Testing a gradual swap: the OSD runs beside classic OSDs in the same pools and placement groups

## Skip it when

- Production data before general availability (planned for Q1 2027): it is a public preview
- Clusters on HDDs or drives without power-loss protection, which it does not support
- OMAP-heavy workloads where some tests ran at 0.70x of BlueStore

## How it is fast

FlashStore is built for NVMe: thread-per-core, lock-free hot paths and zero-copy data paths, direct I/O instead of RocksDB metadata in the kernel page cache, and kernel TCP over io_uring with optional RDMA. The classic OSD spends the most CPU per operation on small I/O, which is where the gains are largest.

## What it costs

- Needs whole NVMe namespaces with power-loss protection, no partitions or filesystems
- A separate implementation of the Ceph wire protocol, which must keep pace with Ceph releases

## Problems with the evidence

- Vendor benchmark; each test ran once per engine
- Preview figures, which croit says will change as the OSD is optimized
- The benchmark tooling and test labs are not part of the published source snapshot
- The source repository is a read-only snapshot with no issue tracker; ceph-mon and ceph-mgr stay classic Ceph

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Faster than or equal to stock librados/librbd in all 18 measured client benchmark cells: 4 MiB RBD writes 2.1x (17.9 vs 8.5 GB/s), 4 MiB reads up to 1.95x, 4K random read (QD32, one object) 1.56x. The FlashStore OMAP engine measures +23 % (single OSD) and +22 % (30-OSD cluster) geometric mean over BlueStore on the same 5-host EPYC cluster.
>
> — [github.com/croit/ceph-rust/blob/77f3aec62ac16022ab5d08ff2fa5939838d…](https://github.com/croit/ceph-rust/blob/77f3aec62ac16022ab5d08ff2fa5939838d902db/README.md)

> Cluster: 30 NVMe OSDs on five AMD EPYC 9455P servers, 6 dedicated cores per OSD, 2 × 200 Gbit/s, kernel TCP, no RDMA. Baseline: stock Ceph 21.2.0 with BlueStore.
>
> — [croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd](https://www.croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd)

> Throughput +50%, up to +123% +54%, up to +187% p99 latency −52%, up to −94% −57%
>
> — [croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd](https://www.croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd)

> The exception, 64K random reads on the replicated pool, is on par at 0.99x
>
> — [croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd](https://www.croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd)

> On 30 OSDs croit FlashStore OSD was 22% faster on average, with 19 of 26 tests at or above BlueStore, and 23% faster on a single OSD. Scans were 39% faster. The lowest tests reached 0.70x.
>
> — [croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd](https://www.croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd)

> Runs: each test ran once per engine.
>
> — [croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd](https://www.croit.io/blog/rebuilding-ceph-in-rust-flashstore-osd)

> Not included: the rest of the design documents (specs, perf, ops), test labs and benchmark tooling
>
> — [github.com/croit/ceph-rust/blob/77f3aec62ac16022ab5d08ff2fa5939838d…](https://github.com/croit/ceph-rust/blob/77f3aec62ac16022ab5d08ff2fa5939838d902db/README.md)

</details>
