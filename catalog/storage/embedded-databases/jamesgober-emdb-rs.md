# emdb (Bitcask-style embedded key-value store)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A Bitcask-style embedded key-value store that beat redb and sled on every phase of a redb-style benchmark in May 2026, on a version the author says has not been re-measured since.

| | |
|---|---|
| **Beats** | redb 2.x and sled 0.34 (pure-Rust embedded key-value stores); RocksDB is wired into a feature-gated bench but no numbers are published |
| **Claimed result** | 5 M records, 24-byte keys, 150-byte values, wall ms, emdb vs redb vs sled: bulk load 13,724 vs 43,660 vs 31,116 (3.2x vs redb); individual writes with fsync 406 vs 544 vs 429 (1.3x); batch writes 292 vs 5,970 vs 1,286 (20.4x); nosync writes 127 vs 1,025 vs 675 (8.1x); random reads 322 vs 2,765 vs 6,079 (8.6x); 4 threads 703 vs 11,210 vs 22,884 (15.9x); 8 threads 511 vs 13,026 vs 23,392 (25.5x); removals 5,662 vs 33,348 vs 25,631 (5.9x); compaction 8,268 vs 12,540 (1.5x); compacted size 508 MiB vs 1.64 GiB. Range reads: emdb opt-in (not measured) vs redb 2,376 ms |
| **Workload** | benches/lmdb_style.rs, a mirror of redb's lmdb_benchmark: 5 million random 24-byte keys with 150-byte values; bulk load with a final fsync, fsync-per-insert writes, batched transactions, writes without fsync, single- and multi-threaded random reads, removals and compaction. |
| **Metric** | wall time per phase (ms) and file size |
| **Hardware** | Consumer Windows 11 PC, "4-core class" CPU, 32 GB RAM, TLC NVMe SSD |
| **OS** | Windows 11 |
| **Toolchain** | cargo bench --bench lmdb_style --features ttl,bench-compare; rustc version not stated |
| **Measured** | 2026-05-04 |
| **Last commit** | 2026-11-12 |
| **Platforms** | Linux, macOS and Windows (io_uring options on Linux) |
| **Install** | cargo add emdb |
| **Links** | [repository](https://github.com/jamesgober/emdb-rs) · [documentation](https://docs.rs/emdb) · [benchmark](https://github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cdec1d6c7e/README.md) |

## Verdict

In its own v0.9.0 run emdb beats redb on every phase, from 1.3x on fsync-per-insert writes to 25.5x on 8-thread random reads, but the README itself says the table has not been re-measured for the 1.x line, whose read and write paths changed. The comparison also sets a hash-indexed append log against ordered B-trees: emdb has no sorted iteration unless an extra skip-list index is enabled, which the table leaves out.

**Why tier C:** First-party; the lmdb_style bench mirrors redb's published benchmark and is in the repository with its command line, but the machine is described only as a 4-core-class consumer Windows 11 box, and the author flags the numbers as historical.

## Use it when

- Point reads and writes by exact key, especially read-heavy, multi-threaded access
- Durable writes from many threads, which group commit coalesces into shared fsyncs

## Skip it when

- Ordered iteration or range queries are central: they need the opt-in skip-list index, whose cost is not in the table
- Datasets whose key index does not fit in memory, since every key lives in the in-memory hash index
- You need SQL or the RocksDB/SQLite ecosystem; those were not benchmarked

## How it is fast

All writes append to one journal (through the fsys crate, with group-commit fsync and NVMe passthrough flush), and an in-memory open-addressed hash index sharded 64 ways maps keys to offsets; reads go through an mmap of the journal and take no lock, so they scale with threads where a B-tree's read transactions do not. Values are not kept sorted, which keeps the index small and the files compact.

## What it costs

- Memory proportional to the number of keys for the in-memory index
- Append-only log needs compaction to reclaim space after updates and deletes
- Sorted iteration costs a second index

## Problems with the evidence

- The author marks the table as historical: captured on v0.9.0 and not re-measured for 1.x
- One consumer Windows machine with an unnamed CPU; Windows' FlushFileBuffers behaviour drove earlier results and may not carry to Linux
- Hash index vs B-trees: the range-read row is left as opt-in rather than measured
- The bench depends on redb 2.1 in Cargo.toml while the README names redb 2.6; redb has since moved to 3.x

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> **Historical numbers.** The table below was captured **2026-05-04 on emdb v0.9.0** and has not been re-measured for 1.x.
>
> — [github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cd…](https://github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cdec1d6c7e/README.md)

> 5 M records, 24-byte random keys, 150-byte random values (same workload shape as redb's published bench), wall-time milliseconds (lower is better), against redb 2.6 + sled 0.34 on a Windows 11 consumer NVMe machine (4-core class CPU, 32 GB RAM, TLC NVMe SSD).
>
> — [github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cd…](https://github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cdec1d6c7e/README.md)

> | bulk load                   | **13,724 ms** |   43,660 ms |  31,116 ms |      3.2× faster  | | individual writes (fsync/op)|    **406 ms** |      544 ms |     429 ms |      1.3× faster  | | batch writes                |    **292 ms** |    5,970 ms |   1,286 ms |     20.4× faster  | | nosync writes               |    **127 ms** |    1,025 ms |     675 ms |      8.1× faster  |
>
> — [github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cd…](https://github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cdec1d6c7e/README.md)

> | random reads (1 M)          |    **322 ms** |    2,765 ms |   6,079 ms |      8.6× faster  | | random reads (4 threads)    |    **703 ms** |   11,210 ms |  22,884 ms |     15.9× faster  | | random reads (8 threads)    |    **511 ms** |   13,026 ms |  23,392 ms | **25.5× faster**  | | removals                    |  **5,662 ms** |   33,348 ms |  25,631 ms |      5.9× faster  | | compaction        …
>
> — [github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cd…](https://github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cdec1d6c7e/README.md)

> | compacted size              |  **508 MiB**  |    1.64 GiB |       N/A  |     3.3× smaller  | | random range reads          |      opt-in   |    2,376 ms |   6,133 ms | see note 1        |
>
> — [github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cd…](https://github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cdec1d6c7e/README.md)

> emdb's primary    index is hash-keyed, so the default open does not pay the memory    tax for sorted iteration.
>
> — [github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cd…](https://github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cdec1d6c7e/README.md)

> cargo bench --bench lmdb_style --features ttl,bench-compare
>
> — [github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cd…](https://github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cdec1d6c7e/README.md)

> redb = { version = "2.1", optional = true }
>
> — [github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cd…](https://github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cdec1d6c7e/Cargo.toml)

> The in-memory index since v0.9.3 is a sharded open-addressed table of seqlock-protected slots (64 shards, ~8–12 ns uncontended `get`).
>
> — [github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cd…](https://github.com/jamesgober/emdb-rs/blob/c00a168682b7ef8e1532fb5e615895cdec1d6c7e/README.md)

</details>
