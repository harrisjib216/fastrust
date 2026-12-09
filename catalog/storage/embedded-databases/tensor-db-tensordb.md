# TensorDB (bitemporal embedded database with SQL in Rust, with Python and Node.js bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `PolyForm-Noncommercial-1.0.0` · 🟡 stale

> A bitemporal embedded database that beats SQLite on single-key reads and writes but is 1.8-3.6x slower on batch writes, prefix scans and mixed workloads in its own table.

| | |
|---|---|
| **Beats** | SQLite (WAL mode, synchronous=NORMAL) through rusqlite, plus sled and redb |
| **Claimed result** | README (TensorDB / SQLite / sled / redb): point read 273 ns / 1,145 ns / 278 ns / 570 ns; point write 3.6 µs / 41.9 µs / 4.3 µs / 1,392 µs; batch write (100) 1,063 µs / 344 µs / 588 µs / 4,904 µs; prefix scan (1k) 249 / 137 / 165 / 63 µs; mixed 80r/20w 34 / 9.5 / 1.1 / 277 µs. Claimed 4.2x faster reads and 11.6x faster writes than SQLite. |
| **Workload** | Criterion microbenchmarks of single-key reads and writes, 100-row batch writes, 1k-key prefix scans and an 80% read / 20% write mix on each engine. |
| **Metric** | time per operation (Criterion) |
| **Toolchain** | Criterion 0.5, release build |
| **Last commit** | 2026-03-07 |
| **Platforms** | Rust library; Python and Node.js bindings |
| **Install** | npm install tensordb (or build the Rust crate from source) |
| **Links** | [repository](https://github.com/tensor-db/tensordb) · [benchmark](https://github.com/tensor-db/tensordb/blob/bfe9cff7ab11b2f859738fd089354f25fea9c6e8/README.md) |

## Verdict

The '4.2x faster reads' and '11.6x faster writes than SQLite' bullets are the point-read (273 vs 1,145 ns) and point-write (3.6 vs 41.9 µs) rows; the same table has SQLite ahead on 100-row batch writes (344 vs 1,063 µs, about 3.1x), 1k prefix scans (137 vs 249 µs, 1.8x) and an 80/20 read-write mix (9.5 vs 34 µs, 3.6x), and sled about 31x faster on that mix (derived from page data). Point writes are acknowledged before fsync through a 1 ms group-commit WAL, so durability is per batch interval rather than per write. No hardware is stated.

**Why tier C:** First-party Criterion 0.5 benchmarks in the repository with the SQLite pragmas visible, but no hardware, OS or rustc version.

## Use it when

- You need built-in system-time and valid-time history (time travel) in an embedded store
- Your workload is dominated by single-key reads and writes

## Skip it when

- You write in batches, scan ranges or run mixed read-write loads: SQLite and sled were faster
- You need per-write durability or a commercial-use license

## How it is fast

Point reads go straight to a shard without a channel round-trip, and point writes take a lock-free fast path whose WAL frames are batched into one fdatasync per 1 ms interval.

## What it costs

- PolyForm Noncommercial license
- Immutable-fact storage grows with history

## Problems with the evidence

- Headline ratios pick the two rows where it wins
- Group-commit acknowledges writes up to one batch interval before they are fsynced
- No hardware stated; last commit March 2026

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | Point Read | **273 ns** | 1,145 ns | 278 ns | 570 ns | | Point Write | **3.6 µs** | 41.9 µs | 4.3 µs | 1,392 µs | | Batch Write (100) | 1,063 µs | 344 µs | 588 µs | 4,904 µs | | Prefix Scan (1k) | 249 µs | 137 µs | 165 µs | 63 µs | | Mixed 80r/20w | 34 µs | 9.5 µs | 1.1 µs | 277 µs |
>
> — [github.com/tensor-db/tensordb/blob/bfe9cff7ab11b2f859738fd089354f25…](https://github.com/tensor-db/tensordb/blob/bfe9cff7ab11b2f859738fd089354f25fea9c6e8/README.md)

> - **4.2x faster reads** than SQLite, on par with sled - **11.6x faster writes** than SQLite via lock-free fast write path
>
> — [github.com/tensor-db/tensordb/blob/bfe9cff7ab11b2f859738fd089354f25…](https://github.com/tensor-db/tensordb/blob/bfe9cff7ab11b2f859738fd089354f25fea9c6e8/README.md)

> Durability is guaranteed within one batch interval, not per-write.
>
> — [github.com/tensor-db/tensordb/blob/bfe9cff7ab11b2f859738fd089354f25…](https://github.com/tensor-db/tensordb/blob/bfe9cff7ab11b2f859738fd089354f25fea9c6e8/perf.md)

> PRAGMA synchronous=NORMAL;
>
> — [github.com/tensor-db/tensordb/blob/bfe9cff7ab11b2f859738fd089354f25…](https://github.com/tensor-db/tensordb/blob/bfe9cff7ab11b2f859738fd089354f25fea9c6e8/benches/multi_engine.rs)

</details>
