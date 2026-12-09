# Turso (SQLite-compatible database engine rewritten in Rust), concurrent writes

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (bindings for JavaScript, Python, Go, Java and others)` · `MIT` · 🟢 active

> SQLite-compatible Rust database with MVCC concurrent writers; up to 4x SQLite's write throughput only when transactions hold the lock while doing CPU work.

| | |
|---|---|
| **Beats** | SQLite (single-writer, WAL, full synchronous mode) running the same multi-threaded insert benchmark |
| **Claimed result** | 100-row insert transactions, full synchronous mode: SQLite 150k rows/s with no compute, falling to 80k rows/s with 1ms of compute per transaction regardless of threads; Turso 'up to 4x' (8 threads, 1ms compute), 16% faster with multiple threads and no compute, slower than SQLite single-threaded |
| **Workload** | Each thread runs transactions of 100 INSERTs into one table (optionally after a CPU busy-loop of a set number of microseconds inside the transaction), committed with fsync, across 1 to 8 threads; Turso uses BEGIN CONCURRENT (MVCC), SQLite its normal write lock. |
| **Metric** | rows inserted per second |
| **Toolchain** | Turso Beta with the MVCC technology preview (October 2025) |
| **Measured** | 2025-10-06 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows, WebAssembly |
| **Install** | cargo add turso, or the language packages and CLI from the project |
| **Links** | [repository](https://github.com/tursodatabase/turso) · [documentation](https://docs.turso.tech/) · [benchmark](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes) |

## Verdict

The '4x the write throughput of SQLite' comes from one shape: 8 threads, each transaction spending 1 ms in a CPU busy-loop before inserting 100 rows, where SQLite's single writer lock serializes the compute. With no compute and several threads Turso's MVCC BEGIN CONCURRENT was 16% faster, and single-threaded SQLite was faster than Turso. The feature was a technology preview at the time, and the post gives no hardware.

**Why tier C:** First-party blog post by Turso's founders and engineers, with the benchmark loop shown and results only in charts; no machine, versions or raw data are given.

## Use it when

- Write transactions that read, compute or call out (business logic, ML inference) while open, under several threads
- You want to avoid SQLITE_BUSY errors from concurrent writers without moving to a client-server database

## Skip it when

- Single-threaded or batch-insert workloads, where SQLite was as fast or faster
- Production data that cannot tolerate an experimental feature: MVCC was a technology preview without CREATE INDEX support

## How it is fast

BEGIN CONCURRENT transactions write to an in-memory MVCC row-version index (after Hekaton) and check row-level conflicts only at commit, so several threads can do work inside write transactions at once instead of queuing on SQLite's single database-wide write lock.

## What it costs

- MVCC keeps full copies of row versions in memory
- Not every SQLite feature or extension is supported by the rewrite

## Problems with the evidence

- The 4x needs 8 threads and a 1 ms busy-loop inside each transaction
- Conflicting transactions abort and must be retried by the application
- No hardware or version details in the post

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> When concurrent writes are used, we achieve up to 4x the write throughput of SQLite, while also removing the dreaded SQLITE_BUSY error that is all too familiar to many SQLite users.
>
> — [turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-con…](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes)

> let's take the following benchmark that executes 100 row inserts per transaction using SQLite
>
> — [turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-con…](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes)

> even with full synchronous mode, which ensures that transactions are durable by calling fsync() for every commit
>
> — [turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-con…](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes)

> With no compute time, SQLite inserts 150k rows per second, but with 1ms of compute time, throughput drops to 80k rows per second.
>
> — [turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-con…](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes)

> When there is no compute time, and a single thread is used, SQLite actually outperforms Turso.
>
> — [turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-con…](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes)

> However, Turso is 16% faster than SQLite when more threads are used and there is no compute time (all the system is doing is writing rows).
>
> — [turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-con…](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes)

> For workloads with 1ms of compute time, and 8 threads, Turso write transactions are 4x faster than SQLite's.
>
> — [turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-con…](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes)

> The MVCC implementation in Turso is currently in an early technology preview stage, indicating it is intended for experimental use and evaluation, rather than production use.
>
> — [turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-con…](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes)

> Oct 6, 2025
>
> — [turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-con…](https://turso.tech/blog/beyond-the-single-writer-limitation-with-tursos-concurrent-writes)

</details>
