# Rollblock (rollbackable block key-value store)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> In-memory block-scoped key-value store with instant rollback; 1.4M ops/s on an M4, 35x a naive per-block LMDB baseline that isn't like for like.

| | |
|---|---|
| **Beats** | LMDB through the heed 0.20 crate, one write transaction per block with syncing disabled (WRITE_MAP \| MAP_ASYNC \| NO_SYNC \| NO_META_SYNC) |
| **Claimed result** | Replaying 80,000 blocks of 10,000 inserts and 9,000 deletes each (1,520,000,000 operations): Rollblock async durability with 4 threads 18m8s, 1,395,992 ops/s; single-threaded async 1,267,602 ops/s; synchronous durability 802,834 to 823,930 ops/s; LMDB baseline 10h44m17s, 39,320 ops/s, '35x slower' |
| **Workload** | examples/block_benchmark.rs: 80,000 blocks, each inserting 10,000 new u64 keys and deleting 9,000 old ones (net 1,000 keys per block, 80M keys at the end), 16 shards with 6M initial capacity each; Rollblock journals each block for rollback, and the LMDB baseline commits one heed write transaction per block with an 8-byte little-endian key and value. |
| **Metric** | throughput (operations per second) |
| **Hardware** | Apple M4 (4 performance + 6 efficiency cores), 24 GB unified memory |
| **OS** | macOS 15 (Darwin 24.6.0) |
| **Toolchain** | rustc 1.90.0, cargo run --example block_benchmark --release |
| **Measured** | 2025-11-15 |
| **Last commit** | 2026-02-01 |
| **Platforms** | Rust library; uses LMDB (heed) for metadata, so builds the LMDB C library |
| **Install** | cargo add rollblock |
| **Links** | [repository](https://github.com/ouziel-slama/rollblock) · [documentation](https://docs.rs/rollblock) · [benchmark](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/docs/benchmark.md) |

## Verdict

The 35x is measured, but against a baseline that is not like for like: Rollblock keeps the whole state in an in-memory hashbrown table with an undo journal, while the LMDB baseline writes 8-byte little-endian integer keys into an on-disk B-tree, where little-endian bytes sort out of insertion order, and it has no rollback at all. The run is also from Rollblock 0.1 (November 2025), before values changed from u64 to byte arrays.

**Why tier A:** First-party, but the benchmark example (including the LMDB baseline) is in the repository and the write-up states the machine, OS, rustc 1.90.0 and the exact command.

## Use it when

- Blockchain indexers or state machines that apply state block by block and must roll back to an earlier block after a reorg
- The full key set fits in RAM and you want snapshots plus a journal rather than a general-purpose on-disk database

## Skip it when

- Your data doesn't fit in memory: the whole dataset is held in RAM
- You need range scans, transactions across arbitrary keys or a general embedded database; it is a block-scoped key-value store

## How it is fast

All state lives in RAM in sharded hashbrown RawTables, so a write is a hash-table update rather than a B-tree page change; each block's undo information is appended to a chunked journal, durability is batched asynchronously (synchronous mode halves throughput), work is spread across shards with Rayon, and LMDB is used only for small block metadata.

## What it costs

- Memory-resident: RAM use grows with the key count (80M keys at the end of this run)
- Async durability trades a window of recent blocks on crash for throughput; synchronous durability measured about 1.7x slower

## Problems with the evidence

- The LMDB baseline uses to_le_bytes keys, which LMDB sorts lexicographically, so sequential integers land all over the B-tree; big-endian keys or MDB_INTEGERKEY would likely be much faster, and the baseline does no rollback bookkeeping
- In-memory hash table vs on-disk B-tree: the comparison measures architecture as much as implementation
- Measured on Rollblock as of November 15, 2025; 0.2.0 (November 28) changed values from u64 to byte arrays and revamped the journal, and the benchmark has not been rerun
- Single run per scenario on one laptop

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> - Chip: Apple M4 (10 cores: 4 performance + 6 efficiency) - Memory: 24 GB unified - Operating system: macOS 15 (Darwin 24.6.0)
>
> — [github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d…](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/docs/benchmark.md)

> - `rustc 1.90.0 (1159e78c4 2025-09-14)` - Command: `cargo run --example block_benchmark --release`
>
> — [github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d…](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/docs/benchmark.md)

> This document captures the latest `block_benchmark` run performed on November 15, 2025.
>
> — [github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d…](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/docs/benchmark.md)

> | Total blocks | 80,000 | | Insertions per block | 10,000 | | Deletions per block | 9,000 |
>
> — [github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d…](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/docs/benchmark.md)

> | Expected total ops | 1,520,000,000 |
>
> — [github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d…](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/docs/benchmark.md)

> | Async, multi-threads | 18m8s | 73.5 | 1,395,992 | reference | | Async, single-threaded | 19m59s | 66.7 | 1,267,602 | 1.1x slower | | Synchronous, multi-threads | 31m33s | 42.3 | 802,834 | 1.7x slower | | Synchronous, single-threaded | 30m44s | 43.4 | 823,930 | 1.7x slower | | LMDB baseline | 10h44m17s | 2.1 | 39,320 | 35x slower |
>
> — [github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d…](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/docs/benchmark.md)

> On an Apple M4, Rollblock sustains ~1.4M ops/sec—35× faster than LMDB.
>
> — [github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d…](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/README.md)

> EnvFlags::WRITE_MAP | EnvFlags::MAP_ASYNC | EnvFlags::NO_SYNC | EnvFlags::NO_META_SYNC,
>
> — [github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d…](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/examples/block_benchmark.rs)

> let key = next_key.to_le_bytes();
>
> — [github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d…](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/examples/block_benchmark.rs)

> - **Values are now byte arrays**: Values changed from `u64` to arbitrary `Vec<u8>` (max 65,535 bytes).
>
> — [github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d…](https://github.com/ouziel-slama/rollblock/blob/9c977591374c23c8f99b3abc961d781d41d48e4e/CHANGELOG.md)

</details>
