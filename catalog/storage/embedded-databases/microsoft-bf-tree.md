# Bf-Tree (larger-than-memory range index with mini-page buffer pool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Microsoft Research's Rust range index; paper claims 2.5x RocksDB on scans and 6x a B-Tree on writes, each against the baseline that flatters it.

| | |
|---|---|
| **Beats** | RocksDB (commit 54d6286, block cache plus row cache, direct I/O, WAL and fsync disabled) and a conventional B-Tree written by the authors in Rust |
| **Claimed result** | 2.5× faster than RocksDB for scans, 6× faster than a B-Tree for writes, 2× faster than both B-Trees and LSM-Trees for point lookups. |
| **Workload** | YCSB-like: 200 million records of 16-byte keys and 16-byte values, Zipf 0.9 request skew, 2 GB memory cache, 31 threads, point lookup, write and scan run separately; best of five runs after warm-up. |
| **Metric** | throughput (operations per second) |
| **Hardware** | CloudLab sm110p: 32 hyper-threads at 2.4 GHz, 128 GB RAM, 1 TB PCIe 4.0 NVMe SSD (stated in the paper PDF) |
| **OS** | Ubuntu 22.04, Linux 5.15, ext4, io_uring kernel polling with direct I/O (stated in the paper PDF) |
| **Measured** | 2024 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Linux, Windows and macOS; only recent Linux is rigorously tested, and io_uring and SPDK backends are Linux-only |
| **Install** | cargo add bf-tree |
| **Links** | [repository](https://github.com/microsoft/bf-tree) · [documentation](https://docs.rs/bf-tree) · [benchmark](https://www.vldb.org/pvldb/vol17/p3442-hao.pdf) |

## Verdict

The headline picks a different baseline per operation: 2.5x over RocksDB only for scans, 6x for writes only over the authors' own page-cached B-Tree, and 2x for point lookups. The VLDB 2024 paper shows these on a skewed (Zipf 0.9) workload with logging disabled for every system, mostly in charts, on the paper's code rather than the current crate.

**Why tier C:** First-party research paper (Microsoft Research and UW-Madison) with the benchmark harness and a RocksDB wrapper in the repository and the machine stated, but no Rust toolchain, and the per-workload numbers are in charts.

## Use it when

- A concurrent ordered index over data larger than memory with skewed access, where record-level caching pays
- Mixed point, scan and update workloads where an LSM tree's scans or a B-Tree's write amplification hurt

## Skip it when

- Access is uniform: the paper reports that all systems, Bf-Tree included, perform poorly when caching cannot help
- You need a full database with durable transactions out of the box: the paper ran with logging and checkpointing disabled
- You need tested support beyond Linux

## How it is fast

Cache pages are decoupled from disk pages: a variable-length circular buffer pool holds mini-pages that keep only the hot records of a leaf, buffer recent writes, and cache negative lookups, so memory goes to hot records rather than whole 4 KB pages and a single update does not rewrite a page. I/O goes through io_uring in kernel-polling mode with direct I/O.

## What it costs

- Best performance needs Linux io_uring, huge pages and NUMA pinning, as the benchmark guide sets up
- A range index rather than a complete storage engine: logging and recovery are simpler than RocksDB's

## Problems with the evidence

- First-party academic benchmark; no independent reproduction found
- Each headline ratio uses a different baseline; the 6x write figure is against the authors' conventional B-Tree, not RocksDB, and the paper says its B-delta-Tree performed similarly to RocksDB on writes
- RocksDB ran with WAL and fsync disabled, as did every system, so durability costs are absent
- The paper used 32-byte records; the repository's summary says the result holds for records of about 100 bytes
- Hardware, OS and workload details come from the paper PDF, which the catalog's quote checker cannot read
- The crate (0.5.x) has moved on since the 2024 paper; the paper's numbers were not rerun on it

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-08</summary>

> **Read-write-optimized**: 2.5× faster than RocksDB for scan operations, 6× faster than a B-Tree for write operations, and 2× faster than both B-Trees and LSM-Trees for point lookup -- for small records (e.g. ~100 bytes).
>
> — [github.com/microsoft/bf-tree/blob/6c67d403ee86e3528a92d64b63901e99d…](https://github.com/microsoft/bf-tree/blob/6c67d403ee86e3528a92d64b63901e99daa471f2/doc/README.md)

> Bf-Tree supports Linux, Windows, and macOS, although only a recently version of Linux is rigorously tested.
>
> — [github.com/microsoft/bf-tree/blob/6c67d403ee86e3528a92d64b63901e99d…](https://github.com/microsoft/bf-tree/blob/6c67d403ee86e3528a92d64b63901e99daa471f2/README.md)

> options.set_use_direct_reads(true);
>
> — [github.com/microsoft/bf-tree/blob/6c67d403ee86e3528a92d64b63901e99d…](https://github.com/microsoft/bf-tree/blob/6c67d403ee86e3528a92d64b63901e99daa471f2/benchmark/src/wrappers/rocksdb_wrapper.rs)

</details>
