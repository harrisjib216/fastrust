# Pigeonhole (embedded wide-column LSM store, Bigtable-style data model)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Embedded wide-column LSM store: 1.5x-2.2x RocksDB throughput on YCSB at 16 clients, measured through the authors' RocksDB adapter on default settings.

| | |
|---|---|
| **Beats** | RocksDB (through the rocksdb crate, with a hand-written wide-column key layout) and SQLite (bundled, as an entity-attribute-value table in WAL mode) |
| **Claimed result** | 16 clients, buffered: YCSB C 2.42M/s vs 1.62M/s (RocksDB) vs 212K/s (SQLite); YCSB A 1.55M/s vs 698K/s vs 86K/s; YCSB E scans 226K/s vs 133K/s vs 43K/s |
| **Workload** | YCSB A, C, E and a sparse wide-row workload over 1 million rows (about 1 GB), 16 client threads, equal memory budgets, buffered and group-sync durability. |
| **Metric** | throughput (ops/s) and p99 latency |
| **Hardware** | Hetzner AX102: AMD Ryzen 9 7950X3D, 16 cores, NVMe |
| **OS** | Linux |
| **Measured** | 2026-10-30 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS |
| **Install** | cargo add pigeonhole |
| **Links** | [repository](https://github.com/CodingAnarchy/pigeonhole) · [documentation](https://docs.rs/pigeonhole) · [benchmark](https://github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b5d3abf3487461b/README.md) |

## Verdict

At 16 clients on an AMD Ryzen 9 7950X3D over 1 million rows, with every engine given the same 64 MiB write buffer and 256 MiB read cache, Pigeonhole served YCSB C reads at 2.42M/s against 1.62M/s for RocksDB and 212K/s for SQLite, and YCSB A (50% updates, buffered) at 1.55M/s vs 698K/s and 86K/s; scans and sparse wide rows also lead. The margin over RocksDB is moderate (1.3x-2.5x) and RocksDB has the better read p99 (21 µs vs 26 µs). The competitors run through the authors' own adapters: RocksDB gets an order-preserving wide-column key per cell, all-default options and no compression codecs compiled in, and SQLite is used as an EAV table, a schema it is not designed for; with per-commit fsync SQLite's p99 (81 µs) beats Pigeonhole's (165 µs).

**Why tier C:** First-party; the CPU, data size, memory budgets and benchmark crate are published, but the competitors run through the authors' own data-model adapters on default settings and the toolchain is not stated.

## Use it when

- An embedded, Bigtable/HBase-style store (rows of many sparse cells, per-family TTL and versions) under concurrent load

## Skip it when

- Plain key-value or relational data, where RocksDB or SQLite with a normal schema is the fairer choice
- Per-commit fsync latency matters most: SQLite's p99 was lower in that mode

## How it is fast

A sharded LSM engine whose rows, column families and qualifiers are native rather than encoded into flat keys, with a row cache above the block cache, per-family compaction policies and group commit across shards.

## What it costs

- RocksDB has the lower read p99 in the same run

## Problems with the evidence

- RocksDB measured through a hand-written wide-column key mapping, default options, no compression
- SQLite measured as an EAV table, not a normal relational schema

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Measured on the reference machine (Hetzner AX102: AMD Ryzen 9 7950X3D, 16 cores, NVMe, Linux), in the 1.0 release gate of 2026-10-30
>
> — [github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b…](https://github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b5d3abf3487461b/README.md)

> | Reads (YCSB C) | Buffered | 2.42M/s, 26 µs | 1.62M/s, 21 µs | 212K/s, 174 µs |
>
> — [github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b…](https://github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b5d3abf3487461b/README.md)

> | 50% updates (YCSB A) | Buffered | 1.55M/s, 34 µs | 698K/s, 69 µs | 86K/s, 1.1 ms |
>
> — [github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b…](https://github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b5d3abf3487461b/README.md)

> | Scans (YCSB E) | Buffered | 226K/s, 183 µs | 133K/s, 270 µs | 43K/s, 1.6 ms |
>
> — [github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b…](https://github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b5d3abf3487461b/README.md)

> | | Sync | 422K/s, 165 µs | 191K/s, 212 µs\* | 39K/s, 81 µs |
>
> — [github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b…](https://github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b5d3abf3487461b/README.md)

> Hand-written wide-column key: `escape(row) 00 01 <family> <qualifier>` (order-preserving), one key per cell
>
> — [github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b…](https://github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b5d3abf3487461b/docs/bench.md)

> no compression codecs compiled in
>
> — [github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b…](https://github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b5d3abf3487461b/docs/bench.md)

> Every engine's other options are its defaults: no tuning on any side.
>
> — [github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b…](https://github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b5d3abf3487461b/docs/bench.md)

> | `sqlite-eav` | `cells(row, family, qualifier, ts, value)` `WITHOUT ROWID`, primary key `(row, family, qualifier)`, WAL journal
>
> — [github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b…](https://github.com/CodingAnarchy/pigeonhole/blob/5544f1dd469ea3a0524846642b5d3abf3487461b/docs/bench.md)

</details>
