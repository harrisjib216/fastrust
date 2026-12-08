# canopydb (B+tree KV store with a WAL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust B+tree KV store with a write-ahead log; beat redb on every test and RocksDB on reads in its author's run, but LMDB still reads faster.

| | |
|---|---|
| **Beats** | redb 2.4, LMDB (heed 0.20) and RocksDB (rust-rocksdb 0.22, optimistic transactions) as transactional key-value stores |
| **Claimed result** | canopydb vs redb, LMDB and RocksDB: individual writes 404ms vs 553ms, 879ms and 781ms; batch writes 555ms vs 2055ms, 905ms and 506ms; random reads 995ms vs 1293ms, 859ms and 3397ms; reads on 32 threads 234ms vs 349ms, 156ms and 616ms; random range reads 1088ms vs 1756ms, 635ms and 3070ms; removals 2279ms vs 2444ms, 1029ms and 3382ms; bulk load 2858ms vs 3499ms, 1466ms and 6597ms; size after bench 349.24 MiB vs 341.28 MiB, 279.39 MiB and 97.49 MiB (ratios in the verdict derived from page data). |
| **Workload** | redb's lmdb_benchmark with canopydb added: 1 million random 24-byte keys with 150-byte values, bulk load, 1,000 durable single-insert commits, 100 batches of 1,000, 1 million random reads (1 to 32 threads), 500,000 range reads of 10, removals; synchronous commits, 4 GB cache where the engine has one; all fits in memory. |
| **Metric** | time |
| **Hardware** | Intel i9-12900H, turbo boost disabled, 32 GB RAM |
| **OS** | x64 Linux |
| **Toolchain** | cargo +stable bench (rustc version not stated); redb 2.4.0, heed 0.20, rocksdb crate 0.22, canopydb 0.2 |
| **Measured** | 2025-02-01 |
| **Last commit** | 2025-11-23 |
| **Platforms** | Linux, macOS and Windows; one background thread per database; MSRV 1.87 |
| **Install** | cargo add canopydb |
| **Links** | [repository](https://github.com/arthurprs/canopydb) · [documentation](https://docs.rs/canopydb) · [benchmark](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md) |

## Verdict

In its author's run of redb's benchmark, canopydb beat redb on every write and read test (batch writes 3.7x, range reads 1.6x, reads 1.3x). It also beat RocksDB on reads (3.4x) and on durable single-row commits (1.9x). LMDB was still faster on reads (1.16x single-threaded, 1.5x on 32 threads), range reads, bulk load and removals (2.2x). RocksDB edged it on batch writes and ended 3.6x smaller on disk. The author also says not to trust it with production data.

**Why tier A:** Runnable fork of redb's public benchmark, with the run command, CPU (turbo off), memory and OS stated; first-party, and the rustc version is given only as stable.

## Use it when

- Read-heavy or read-modify-write embedded storage that also needs fast durable commits, where redb was slower on both
- You want concurrent write transactions (optimistic, with conflict detection) or atomic commits across several databases

## Skip it when

- Production data: the author says it is early stage, releases may be incompatible, and it should not be trusted with production data
- Read latency or bulk load is all that matters: LMDB (heed) was faster on reads, range reads, bulk load and removals
- Disk space or write-heavy ingest matters: RocksDB ended 3.6x smaller and slightly faster on batch writes, and the author points write-heavy users to fjall or RocksDB

## How it is fast

Data lives in a copy-on-write B+tree with MVCC, so readers never block writers. Keys are shortened by prefix and suffix truncation, so more of them fit in each page. A commit appends to a write-ahead log and fsyncs that, instead of writing every changed tree page and a new root, and periodic checkpoints write the tree pages later. That is the likely source of its lead over redb on small durable commits and batches. Reads go through its own user-space page cache, while LMDB serves them straight from a memory map, which may be why LMDB stays ahead on reads.

## What it costs

- Byte-oriented API: no typed tables, multimaps or savepoints as in redb
- Runs one background thread per database for WAL syncs and checkpoints
- Files ended larger than RocksDB's and LMDB's after the benchmark (349.24 MiB vs 97.49 MiB and 279.39 MiB)

## Problems with the evidence

- First-party run by canopydb's author, February 2025, with canopydb 0.2 against redb 2.4, heed 0.20 and RocksDB 0.22; redb has since reached 4.x
- The workload has 1 million keys and fits in memory, a fifth of the 5 million keys in redb's own README benchmark, so the absolute times are not comparable with the redb, heed and fjall entries. The ratios agree, though: redb read 2.6x faster than RocksDB here and in redb's August 2025 run, and LMDB beat redb on reads in both
- The benchmark branch has been rebased since and now also runs fjall, which the published table does not include, so its current code is not exactly what produced the table
- The comparisons with fjall and RocksDB on mixed and larger-than-memory workloads (rust-storage-bench) are published only as chart images

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Benchmarks ran in an x64 Linux OS with 32GB of main memory and an Intel i9-12900H CPU with turbo boost disabled
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> Rocksdb is using the Optimistic Db mode
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> | | redb | lmdb | *canopydb* | rocksdb | sled | sanakirja |
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> | bulk load | 3499ms | **1466ms** | 2858ms | 6597ms | 7159ms | 1544ms |
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> | individual writes | 553ms | 879ms | **404ms** | 781ms | 1124ms | 916ms |
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> | batch writes | 2055ms | 905ms | 555ms | **506ms** | 1073ms | 1411ms |
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> | random reads | 1293ms | **859ms** | 995ms | 3397ms | 2118ms | 1273ms |
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> | random range reads | 1756ms | **635ms** | 1088ms | 3070ms | 3497ms | 827ms |
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> | random reads (32 threads) | 349ms | **156ms** | 234ms | 616ms | 428ms | 12254ms |
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> | removals | 2444ms | **1029ms** | 2279ms | 3382ms | 3219ms | 1457ms |
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> | size after bench | 341.28 MiB | 279.39 MiB | 349.24 MiB | **97.49 MiB** | 462.01 MiB | 4.00 GiB |
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> run `cargo +stable bench --bench lmdb_benchmark`
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/BENCHMARKS.md)

> Canopydb should be considered early stage software and new releases could be incompatible. Do not trust it with production data.
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/README.md)

> If you need extreme random write performance or write-heavy workloads, consider [Fjall](https://github.com/fjall-rs/) or [RocksDb](https://github.com/facebook/rocksdb/).
>
> — [github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77…](https://github.com/arthurprs/canopydb/blob/10bf147d960280a61601c5a49b2b6e77412535d9/README.md)

> version = "2.4.0"
>
> — [github.com/arthurprs/redb/blob/9986087445aea711454831e173cf7ffd9011…](https://github.com/arthurprs/redb/blob/9986087445aea711454831e173cf7ffd90111314/Cargo.toml)

> heed = "0.20"
>
> — [github.com/arthurprs/redb/blob/9986087445aea711454831e173cf7ffd9011…](https://github.com/arthurprs/redb/blob/9986087445aea711454831e173cf7ffd90111314/Cargo.toml)

> const KEY_SIZE: usize = 24;
>
> — [github.com/arthurprs/redb/blob/9986087445aea711454831e173cf7ffd9011…](https://github.com/arthurprs/redb/blob/9986087445aea711454831e173cf7ffd90111314/benches/lmdb_benchmark.rs)

</details>
