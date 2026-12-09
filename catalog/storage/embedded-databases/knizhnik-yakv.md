# yakv (B-tree key-value store, against LMDB, LevelDB and RocksDB)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Small B-tree KV store with WAL; its README shows faster writes than LevelDB/RocksDB but slower reads and medium transactions than LMDB.

| | |
|---|---|
| **Beats** | LMDB, LevelDB and RocksDB (plus SwayDB, MapDB, Xodus, MVStore, Chronicle) on two borrowed insert/read benchmarks |
| **Claimed result** | 1M random 8-byte inserts: yakv 1263 ms vs LevelDB 7969 and SwayDB 14849. LMDB suite (1M records, 100-byte values): random write 1617 ms vs LMDB 896, RocksDB 1850, LevelDB 2089; sequential read 549 vs LMDB 108; random read 1020 vs LMDB 634. Transaction-size sweep: tx size 10000 yakv 16384 ms vs LMDB 8139; tx size 10 yakv 192179 vs LMDB 229538 |
| **Workload** | Insert 1M records (8-byte keys and values; or 4-byte keys and 100-byte values) sequentially and randomly, then read them back; and 1M random inserts grouped into transactions of 10 to 1,000,000 keys |
| **Metric** | total wall time in milliseconds (lower is better) |
| **Last commit** | 2021-11-12 |
| **Platforms** | Any platform with std and a filesystem |
| **Install** | cargo add yakv |
| **Links** | [repository](https://github.com/knizhnik/yakv) · [documentation](https://docs.rs/yakv) · [benchmark](https://github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8d6d/README.md) |

## Verdict

yakv's own README shows it losing to LMDB on reads (549 vs 108 ms sequential, 1020 vs 634 ms random) and, in its transaction-size sweep, about two times slower than LMDB for medium transactions; it wins only on writes against the LSM stores and at 10-key transactions. The tables mix numbers from two other projects' benchmark suites with no hardware, versions or code for the other engines, and the crate has had no release since December 2021.

**Why tier C:** First-party README tables; yakv's timing loops are in tests/storage_spec.rs, but the LMDB/LevelDB/RocksDB rows come from unnamed runs of the SwayDB and LMDB benchmark suites with no hardware, versions or settings stated.

## Use it when

- You want a ~2k-line embedded B-tree to read or learn from, with single-writer semantics

## Skip it when

- Read-heavy workloads: LMDB (heed) was several times faster on reads in the author's own table
- Production use: unmaintained since 2021; redb or SQLite are maintained alternatives

## How it is fast

A classic single-file B-tree with a buffer cache and an optional write-ahead log; one writer at a time and parallel readers, so there is no LSM compaction or write amplification on insert.

## What it costs

- Single writer blocks other writers; COW vs WAL modes trade fsync cost against concurrency

## Problems with the evidence

- The competitor rows are not reproducible from this repository: no hardware, engine versions or configs are given
- LMDB wins the read columns and medium-size transactions in yakv's own tables
- Results are from 2021

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | SwayDB  | 5526  | 14849 | | LevelDB | 1107  | 7969  | | yakv    |  594  | 1263  |
>
> — [github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8…](https://github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8d6d/README.md)

> | LevelDB   | 1962      | 2089      | 2223     | 2476     | | LMDB      | 144       | 896       | 108       | 634      |
>
> — [github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8…](https://github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8d6d/README.md)

> | RocksDB   | 1800      | 1850      | 1814     | 2067     |
>
> — [github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8…](https://github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8d6d/README.md)

> | yakv      | 1079      | 1617      | 549      | 1020     |
>
> — [github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8…](https://github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8d6d/README.md)

> | 10000   |  16384 |   8139 |
>
> — [github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8…](https://github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8d6d/README.md)

> | 10      | 192179 | 229538 |
>
> — [github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8…](https://github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8d6d/README.md)

> So for large transactions LMDB is slightly faster, for small transactions YAKV is faster and for medium size transactions LMDB is about two times faster than YAKV.
>
> — [github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8…](https://github.com/knizhnik/yakv/blob/f917659fa9515986d53d454aed4daa9cbe6f8d6d/README.md)

</details>
