# KiteSQL (formerly FnckSQL, embedded SQL database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Embedded SQL database in Rust over a key-value store; its LMDB backend ran TPC-C about 1.2x faster than SQLite, while the default RocksDB backend was slower.

| | |
|---|---|
| **Beats** | SQLite through the sqlite crate 0.34, WAL mode with synchronous = OFF, in the same TPC-C harness |
| **Claimed result** | TPC-C, 1 thread, 1 warehouse: KiteSQL LMDB 254023 tpmC, KiteSQL RocksDB 47488, SQLite 214001 (LMDB 1.19x faster, RocksDB 4.5x slower; derived from page data). 4 threads, 4 warehouses: LMDB 240584, RocksDB 212936, SQLite 205896 tpmC, but New-Order p90 930 µs (LMDB) vs 254 µs (SQLite) and Payment p90 780 µs vs 41 µs. |
| **Workload** | TPC-C (New-Order, Payment, Order-Status, Delivery, Stock-Level) for 720 seconds after loading, 1 warehouse on 1 thread or 4 warehouses on 4 threads, commits not fsynced |
| **Metric** | throughput (tpmC) and p90 transaction latency (µs) |
| **Hardware** | Intel Core i9-13900HX, 32 GB RAM, KIOXIA EXCERIA PLUS G3 SSD; pinned to P-cores |
| **OS** | Linux |
| **Toolchain** | cargo run -p tpcc --release on the stable toolchain (version not stated) |
| **Measured** | 2026-11-09 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target with RocksDB or LMDB; in-memory, WebAssembly and Python bindings; an async build on SlateDB over S3 |
| **Install** | cargo add kite_sql (enable the lmdb feature for the LMDB backend) |
| **Links** | [repository](https://github.com/KipData/KiteSQL) · [documentation](https://docs.rs/kite_sql) · [benchmark](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/tpcc/README.md) |

## Verdict

Only the optional LMDB backend beat SQLite, by about 1.2x in TPC-C throughput (254,023 vs 214,001 tpmC on one thread); the default RocksDB backend was 4.5x slower than SQLite on one thread and level with it on four. With four threads the LMDB backend's New-Order and Payment p90 latencies were several times SQLite's.

**Why tier C:** First-party. The TPC-C harness and runner are in the repository and the machine, pinning and run date are stated, but the rustc version and the bundled SQLite version are not, and each configuration is one 720-second run.

## Use it when

- You want an embedded SQL engine in pure Rust with typed ORM models and will use the LMDB backend for OLTP-style work
- You need the same SQL engine on S3 through SlateDB

## Skip it when

- You need SQLite's maturity, tooling and file-format stability; the speed gain is about 20% at best
- You run concurrent writers on the LMDB backend and care about tail latency, where p90 latencies were several times SQLite's

## How it is fast

Rows live in a key-value store; on LMDB, strings go from the memory-mapped file into result structs as Cow::Borrowed without a copy, so reads skip the copy SQLite makes out of its page cache. The default RocksDB backend reads through an LSM tree instead and does not get this benefit.

## What it costs

- A young engine supporting most, not all, of SQL 2016
- Choosing a storage backend is a build-time feature decision; the async S3 build excludes the sync backends

## Problems with the evidence

- The default feature set builds the RocksDB backend, which was 4.5x slower than SQLite in the single-thread run
- Both engines ran without durable commits (no fsync; SQLite synchronous = OFF)
- One 720-second run per configuration on one laptop CPU
- The 4-thread rows scale data with threads (one warehouse per terminal), so they are not a fixed-size workload

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> | KiteSQL LMDB | 254023 | 211 | 38 | 25 | 293 | 175 | | KiteSQL RocksDB | 47488 | 372 | 85 | 415 | 15471 | 389 | | KiteSQL SlateDB (S3) | 12016 | 677 | 240 | 399 | 74047 | 1638 | | SQLite | 214001 | 251 | 37 | 32 | 338 | 227 |
>
> — [github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de3…](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/tpcc/README.md)

> | KiteSQL LMDB | 240584 | 930 | 780 | 29 | 890 | 207 | 0 | | KiteSQL RocksDB | 212936 | 505 | 109 | 285 | 8991 | 400 | 529 | | KiteSQL SlateDB (S3) | 19010 | 1749 | 1816 | 2481 | 66495 | 2523 | 51 | | SQLite | 205896 | 254 | 41 | 45 | 336 | 380 | 0 |
>
> — [github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de3…](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/tpcc/README.md)

> - Run date: `2026-11-09`. Latency is measured in microseconds and includes commit and retries.
>
> — [github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de3…](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/tpcc/README.md)

> - i9-13900HX - 32.0 GB - KIOXIA-EXCERIA PLUS G3 SSD
>
> — [github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de3…](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/tpcc/README.md)

> All rows use `--max-retry 5` and run without `--sync`, so commits are not fsynced and SlateDB does not wait for S3; SQLite uses WAL with `synchronous = OFF`.
>
> — [github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de3…](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/tpcc/README.md)

> The 4-thread rows give each terminal its own home warehouse, so they scale data with threads.
>
> — [github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de3…](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/tpcc/README.md)

> 720-second runs on an i9-13900HX (32 GB, KIOXIA EXCERIA PLUS G3), without fsync on commit.
>
> — [github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de3…](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/README.md)

> default = ["time", "macros", "parser", "rocksdb"]
>
> — [github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de3…](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/Cargo.toml)

> sqlite          = { version = "0.34" }
>
> — [github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de3…](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/tpcc/Cargo.toml)

> - **Zero-copy reads**: on LMDB, strings go from the mmap'd file into your structs as `Cow::Borrowed`, without a copy
>
> — [github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de3…](https://github.com/KipData/KiteSQL/blob/460662d532c266cac529831bf3d35cd0de32427a/README.md)

</details>
