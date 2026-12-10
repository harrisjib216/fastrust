# SurrealKV (LSM-tree KV store with async commit pipeline)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pure-Rust LSM store from SurrealDB; vendor numbers show 7x to 27x RocksDB with per-commit sync, but RocksDB writes 2x faster without it.

| | |
|---|---|
| **Beats** | RocksDB through SurrealDB's rust-rocksdb fork (surrealdb-rocksdb 0.24, OptimisticTransactionDB, 256 MB memtables, bloom filters, LRU block and row cache), run by SurrealDB's crud-bench |
| **Claimed result** | Sync on every commit: creates 229,376 vs 8,568 OPS (26.8× faster), updates 221,341 vs 36,263 (6.10×), deletes 264,089 vs 32,043 (8.24×), point reads 6.80M vs 855,851 (7.95×), scans 905,132 vs 852,661 (1.06×). No sync: creates 321,715 OPS (1.88× slower than RocksDB), updates 274,172 (2.22× slower), deletes 307,034 (2.41× slower), point reads 6.99M vs 846,293 (8.26× faster, 4.79× faster than LMDB), scans 896,366 (1.05× faster, 1.33× slower than LMDB). |
| **Workload** | crud-bench: 500,000 keys, 48 worker threads and 128 clients doing creates, point reads, updates, deletes, and 5,000,000 iterations of each range scan (select limit 100), each engine run once with and once without per-commit sync. |
| **Metric** | throughput (operations per second) |
| **Hardware** | AMD Ryzen Threadripper 9970X (32 cores, 64 threads), 128 GB DDR5, 4 TB PCIe 4.0 NVMe SSD, bare metal |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-11 |
| **Platforms** | Any Rust target with a file system (rust-version 1.86); also wasm32 in a browser Web Worker over OPFS |
| **Install** | cargo add surrealkv |
| **Links** | [repository](https://github.com/surrealdb/surrealkv) · [documentation](https://docs.rs/surrealkv) · [benchmark](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md) |

## Verdict

With a sync on every commit, the README shows SurrealKV 6.10x to 26.8x faster than RocksDB on writes and 7.95x on point reads. Without sync, RocksDB is 1.88x to 2.41x faster on creates, updates and deletes and scans tie. The 8x point-read lead (4.79x over LMDB) comes from single runs on the vendor's own harness.

**Why tier C:** First-party: SurrealDB maintains both SurrealKV and crud-bench. The harness is public and the machine is stated, but no toolchain or command line is given and each figure is a single run.

## Use it when

- Many concurrent clients each need a durable commit and you want a pure-Rust engine
- Read-heavy point lookups on an embedded store, if the vendor's read numbers hold on your data

## Skip it when

- Write throughput without per-commit fsync: RocksDB was 1.88x to 2.41x faster in the same table
- Scan-heavy workloads: LMDB beat it on every scan type, by 1.33x on limit scans and 5.7x on skip scans
- Peak memory matters: it peaked at 1.79 GiB against RocksDB's 1.02 GiB

## How it is fast

Commits go through a concurrent pipeline built on lock-free ring buffers with optimistic concurrency control, so many concurrent durable commits can share one log flush. Large values can be split into a WiscKey-style value log to cut compaction write amplification, and reads use MVCC snapshots that never block writers.

## What it costs

- Higher peak memory than RocksDB and LMDB under concurrent commits
- Opening an older SurrealKV or SurrealDB RocksDB database migrates it one way

## Problems with the evidence

- First-party benchmark on a harness written by the same company; every figure is a single run
- The synchronous-durability figures were revised a day after publication (commit 0a8b186: creates went from 150,251 to 229,376 OPS and the RocksDB lead from 17.5x to 26.8x)
- SurrealKV's own creates fall only 1.4x when sync is turned on while RocksDB's fall 70x, which suggests the two engines batch fsyncs across concurrent commits very differently; the benchmark does not separate that from engine speed
- Fjall, redb, LMDB and libmdbx were not run with sync, so the durable comparison is only against RocksDB and SlateDB
- An outside run by the makers of the competing Silex engine (silexdb README, October 28, 2026, Apple M4 Pro, SurrealKV 1.0.0 vs RocksDB 11.4.0, medians of three runs) found no synced-write lead: SurrealKV's transactional API did 212 ops/s on 1 thread and 673 on 8, against 212 and 900 for plain RocksDB, but only 50 synced writes were timed, far fewer clients than crud-bench's 128.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> Benchmarked on bare metal (**AMD Ryzen Threadripper 9970X 32-Core / 64-Thread Processor @ 5.48 GHz, 128 GB DDR5 RAM, 4TB PCIe 4.0 NVMe SSD**, 500,000 keys across 48 concurrent worker threads with 128 clients, and 5,000,000 iterations of each range scan
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> | RocksDB | 855,851 | 8,568 | 36,263 | 32,043 | 852,661 |
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> - **Creates (Writes)**: **229,376 OPS**: **26.8× faster** than RocksDB and **27.8× faster** than SlateDB.
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> - **Updates**: **221,341 OPS**: **6.10× faster** than RocksDB
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> - **Point Reads**: **6.80M OPS** sustained: **7.95× faster** than RocksDB
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> - **Deletes**: **264,089 OPS**: **8.24× faster** than RocksDB
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> - **Range Scans**: **905,132 OPS** on `select(*) limit(100)` scans: **1.06× faster** than RocksDB
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> - **Creates (Writes)**: **321,715 OPS**: **1.88× slower** than RocksDB
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> - **Updates**: **274,172 OPS**: **2.22× slower** than RocksDB
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> - **Deletes**: **307,034 OPS**: **2.41× slower** than RocksDB
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> | RocksDB | 846,293 |
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> - **Point Reads**: **6.99M OPS** sustained: **8.26× faster** than RocksDB, **72.5× faster** than SlateDB, **7.04× faster** than Fjall, **8.97× faster** than ReDB, **4.79× faster** than LMDB
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> - **Range Scans**: **896,366 OPS** on `select(*) limit(100)` scans: **1.05× faster** than RocksDB, **34.2× faster** than SlateDB, **6.75× faster** than Fjall, **1.60× faster** than ReDB, **1.33× slower** than LMDB
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> Every commit is fully durable and flushed to disk before it returns (each figure is a single run).
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> **221 MiB** | 1.79 GiB |
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> | RocksDB | 590 MiB | 1.02 GiB |
>
> — [github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de86…](https://github.com/surrealdb/surrealkv/blob/b0e974d5d2ca81cd3da3ab2f1f3de8646c2b4038/README.md)

> rocksdb = { version = "0.24.0-surreal.5", package = "surrealdb-rocksdb", features = ["lz4", "snappy"], optional = true }
>
> — [github.com/surrealdb/crud-bench/blob/e8adfa578ef3aff7511af214b58d0c…](https://github.com/surrealdb/crud-bench/blob/e8adfa578ef3aff7511af214b58d0c365dfc2838/Cargo.toml)

> Measured October 28, 2026 on an Apple M4 Pro (10 performance and 4 efficiency cores, 48 GiB RAM,
>
> — [github.com/sebastienros/silexdb/blob/92344334862687447dbd105430812c…](https://github.com/sebastienros/silexdb/blob/92344334862687447dbd105430812cf9b5622466/README.md)

> SurrealKV is version 1.0.0 (`6a758fd`); RocksDB is version 11.4.0 (`26a501b`).
>
> — [github.com/sebastienros/silexdb/blob/92344334862687447dbd105430812c…](https://github.com/sebastienros/silexdb/blob/92344334862687447dbd105430812cf9b5622466/README.md)

> Writes partition 50,000 operations across clients; synchronized writes partition 50 operations.
>
> — [github.com/sebastienros/silexdb/blob/92344334862687447dbd105430812c…](https://github.com/sebastienros/silexdb/blob/92344334862687447dbd105430812cf9b5622466/README.md)

> | Synchronized writes | WAL sync | ops/s | 211 | 212 | 1,285 | 900 |
>
> — [github.com/sebastienros/silexdb/blob/92344334862687447dbd105430812c…](https://github.com/sebastienros/silexdb/blob/92344334862687447dbd105430812cf9b5622466/README.md)

> | Synchronized writes | WAL sync | ops/s | 211 | 212 | 687 | 673 |
>
> — [github.com/sebastienros/silexdb/blob/92344334862687447dbd105430812c…](https://github.com/sebastienros/silexdb/blob/92344334862687447dbd105430812cf9b5622466/README.md)

</details>
