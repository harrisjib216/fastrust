# SurrealMX (in-memory MVCC key-value engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Lock-free in-memory MVCC key-value store from SurrealDB; 2.6x to 28x the throughput of in-memory RocksDB on its makers' benchmark, with persistence off.

| | |
|---|---|
| **Beats** | RocksDB with its in-memory Env and LMDB on /dev/shm without sync, both through SurrealDB's crud-bench harness |
| **Claimed result** | crud-bench, 15,000,000 keys, 48 workers, 128 clients, ops per second: point read SurrealMX 21,506,711 vs LMDB 1,226,897 vs RocksDB 759,060 (17.5× and 28.3× faster); create 1,887,149 vs 232,805 vs 616,649 (8.11× and 3.06×); update 1,595,009 vs 241,431 vs 572,246 (6.61× and 2.79×); delete 1,814,037 vs 177,198 vs 705,773 (10.2× and 2.57×); limit(100) scans 18,031,692 vs 1,188,365 vs 836,666 (15.2× and 21.6×). Skip + limit scans: SurrealMX 232,121 vs LMDB 552,885 vs RocksDB 47,671; full count 17.3 vs 24.2 vs 5. Memory, resting and peak: SurrealMX 15.9 GiB and 32.0 GiB, LMDB 19.8 GiB and 20.1 GiB, RocksDB 26.3 GiB and 96.1 GiB. LMDB is 2.4x faster than SurrealMX on skip + limit scans (derived from page data). |
| **Workload** | crud-bench CRUD workload: 15 million documents created, read, updated, scanned and deleted by 48 concurrent workers with 128 clients, plus 5 million iterations of each range scan; each figure is the best of three runs |
| **Metric** | throughput (operations per second) and process memory |
| **Hardware** | AMD Ryzen Threadripper 9970X 32-core/64-thread @ 5.48 GHz, 128 GB DDR5, bare metal |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Any Rust target with std, including browser WebAssembly |
| **Install** | cargo add surrealmx |
| **Links** | [repository](https://github.com/surrealdb/surrealmx) · [documentation](https://docs.rs/surrealmx) · [benchmark](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md) |

## Verdict

On a 32-core Threadripper with 15 million keys and 48 workers, SurrealDB's own crud-bench measured SurrealMX at 21.5M point reads per second against 0.76M for in-memory RocksDB (28.3x) and 1.23M for LMDB (17.5x), and 2.6x to 3.1x RocksDB on writes. The figures hold only for a purely in-memory engine with persistence switched off, against disk-designed engines run from memory; LMDB was 2.4x faster on skip-and-limit scans and 1.4x on full counts, and SurrealMX's peak memory (32.0 GiB) was above LMDB's 20.1 GiB (derived from page data).

**Why tier C:** First-party benchmark on SurrealDB's own public harness, with the machine and workload stated and the best of three runs reported, but no rustc version, OS or engine versions, and no independent reproduction.

## Use it when

- You need a transactional key-value store that lives in memory, such as a cache or a test or embedded database, with many concurrent readers
- Point reads and short range scans dominate

## Skip it when

- The data must be durable or larger than RAM; RocksDB and LMDB are built for that and were benchmarked here without their durability
- Workloads skip deep into ranges or count whole key ranges, where LMDB was faster
- Memory is tight: update-heavy workloads grow version chains, and peak memory was 32.0 GiB against LMDB's 20.1 GiB

## How it is fast

Keys live in a concurrent adaptive radix tree, each holding a chain of versions, so readers take a snapshot without locks; commits go through a lock-free circular ring buffer. Point reads can inspect a value in place through a borrowed slice (with_value) instead of copying it out, and direct single-key operations skip transaction setup. Nothing touches disk unless append-only logging or snapshots are enabled.

## What it costs

- Durability is opt-in (append-only log and snapshots) and was not part of the benchmark
- MVCC keeps old versions until garbage collection, raising peak memory under updates

## Problems with the evidence

- Benchmark by the crate's authors on their own harness; no engine versions or rustc version are given
- RocksDB and LMDB are persistent engines run in memory without sync, so the comparison favors an engine designed only for memory
- Best of three runs on a 64-thread workstation; behavior at lower core counts is not shown

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-08</summary>

> Benchmarked on bare metal (**AMD Ryzen Threadripper 9970X 32-Core / 64-Thread Processor @ 5.48 GHz, 128 GB DDR5 RAM**, 15,000,000 keys across 48 concurrent worker threads with 128 clients, and 5,000,000 iterations of each range scan, via [`crud-bench`](https://github.com/surrealdb/crud-bench); each figure is the best of three runs of that benchmark):
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **21,506,711** |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **1,887,149** |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **1,595,009** |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **1,814,037** |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **18,031,692** | | LMDB
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> (In-Memory)
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> | 1,226,897 | 232,805 | 241,431 | 177,198 | 1,188,365 | | RocksDB
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> (In-Memory)
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> | 759,060 | 616,649 | 572,246 | 705,773 | 836,666 |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> - **Point Reads**: **21.51M OPS** sustained using zero-copy borrowed slice inspection (`db.with_value`): **17.5× faster** than LMDB and **28.3× faster** than RocksDB. - **Writes & Creates**: **1.89M OPS** via the concurrent ART index and lock-free circular commit ring buffer: **8.11× faster** than LMDB and **3.06× faster** than RocksDB. - **Updates**: **1.60M OPS**: **6.61× faster** than LMDB and …
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **15,524,603** | 232,121 | 253,039 | 17.3 | | LMDB
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> (In-Memory)
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> | 1,188,365 | 1,192,034 |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **552,885** |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **554,451** |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **24.2** | | RocksDB
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> (In-Memory)
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> | 836,666 | 837,377 | 47,671 | 47,816 | 5 |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **15.9 GiB** | 32.0 GiB | | LMDB
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> (In-Memory)
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> | 19.8 GiB |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> **20.1 GiB** | | RocksDB
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> (In-Memory)
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> | 26.3 GiB | 96.1 GiB |
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> SurrealMX defaults to a purely in-memory engine (`AolMode::Never`, `SnapshotMode::Never`).
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> SurrealMX is an ultra-high-throughput, in-memory, lock-free key-value database engine built on multi-version concurrency control (MVCC) over a concurrent adaptive radix tree, with a circular commit ring buffer.
>
> — [github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404…](https://github.com/surrealdb/surrealmx/blob/48a4370444fb19dc39e74eeac649404a90e09a00/README.md)

> Some("memory") => { 				let env = Arc::new(rocksdb::Env::mem_env()?);
>
> — [github.com/surrealdb/crud-bench/blob/e8adfa578ef3aff7511af214b58d0c…](https://github.com/surrealdb/crud-bench/blob/e8adfa578ef3aff7511af214b58d0c365dfc2838/src/adapters/rocksdb.rs)

> Pure in-memory mode never
>
> — [github.com/surrealdb/crud-bench/blob/e8adfa578ef3aff7511af214b58d0c…](https://github.com/surrealdb/crud-bench/blob/e8adfa578ef3aff7511af214b58d0c365dfc2838/src/adapters/lmdb.rs)

</details>
