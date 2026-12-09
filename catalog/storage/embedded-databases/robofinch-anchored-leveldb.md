# anchored-leveldb (LevelDB reader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust LevelDB reimplementation that scanned a 1 GB Minecraft world about 18% faster than Mojang's C++ fork, and 1.5x faster under memory pressure.

| | |
|---|---|
| **Beats** | Mojang's C++ LevelDB fork (mojang-leveldb) and rbedrock's LevelDB build, the C++ libraries that can read Minecraft: Bedrock worlds; Google's leveldb can't read the zlib-compressed tables, and rusty-leveldb 4.0.1 hung |
| **Claimed result** | Seconds per full scan of a 1.06 GB Minecraft: Bedrock LevelDB of about five million entries, averaged over nine runs after a warm-up run. Low memory pressure: anchored-leveldb 3.840, mojang-leveldb 4.534, rbedrock-leveldb 4.476. High memory pressure: 3.723 vs 5.597 vs 5.445. That is about 1.18x faster than Mojang's fork at low pressure and about 1.50x at high pressure (derived from page data); the author's summary: '~16% better sequential read performance under low memory pressure' and '~33% faster' under high pressure |
| **Workload** | Iterate every key-value entry of one Minecraft: Bedrock Edition world's LevelDB database (1.06 GB, 5,001,126 entries, zlib-compressed blocks) in order, counting entries and computing a crc32c over all keys and values; 10 sequential iterations per implementation, the first treated as warm-up, timed by zsh's time. |
| **Metric** | time per sequential scan |
| **Hardware** | 14-inch 2021 MacBook Pro, Apple M1 Pro, 16 GB RAM |
| **OS** | macOS 26.3.1 |
| **Toolchain** | Rust builds used zlib-rs 0.5.2 via flate2 and crc32c 0.6.8; the C++ builds used the system zlib 1.2.12 and leveldb's own crc32c; rustc and clang versions and flags not stated beyond 'similar compilation flags' |
| **Measured** | 2026 |
| **Last commit** | 2026-04-13 |
| **Platforms** | Rust library (MSRV 1.85) |
| **Install** | Not published to crates.io; use it as a git dependency on https://github.com/robofinch/anchored-leveldb (version 0.0.1-alpha) |
| **Links** | [repository](https://github.com/robofinch/anchored-leveldb) · [benchmark](https://github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd9faad81f3d208e4b/benchmarks/sequential-results/BENCH.md) |

## Verdict

The modest claim holds in the author's own run: averaged over the nine runs after a warm-up, a full sequential scan took 3.840 s against 4.534 s for Mojang's fork under low memory pressure (about 18% faster) and 3.723 s against 5.597 s under heavy memory pressure (about 1.5x). The write-up itself warns that decompression is 79-83% of the time in every implementation and that zlib and crc32c choices could account for the gap.

**Why tier C:** First-party; the benchmark program, the hardware and OS, the zlib/crc32c versions and per-run times are published, but the 1 GB Minecraft world it reads is not, compiler flags are only described as 'similar', and the high-pressure runs depended on browser tabs and editor windows.

## Use it when

- Reading existing LevelDB databases from Rust (Minecraft: Bedrock worlds, Chrome profiles, Bitcoin Core indexes) where rusty-leveldb is too slow or hangs
- Scan-heavy workloads on machines that are short of memory

## Skip it when

- You need to write databases: the 0.0.1-alpha release can only read
- You need a general embedded store for new data: LevelDB itself is a legacy format, and redb, fjall or RocksDB are the usual picks

## How it is fast

A from-scratch LevelDB read path with lending iterators and aggressive reuse of buffers and blocks (its own pool and skiplist crates), so iteration allocates less than the C++ implementations; the gap widening under memory pressure is the author's evidence for that. It also uses a faster crc32c than LevelDB's bundled one, while its pure-Rust zlib is slower than the system zlib.

## What it costs

- Alpha software: read-only, with writing still to come
- Pure-Rust zlib (zlib-rs) instead of the system zlib, which the flamegraphs show is slower at decompression

## Problems with the evidence

- One private database, one laptop, one benchmark type (full sequential scan); random reads and writes are not measured
- The author notes the 16% gap 'could be due to differences in dependencies or other biases' and that decompression dominates every implementation
- The high-memory-pressure condition was created by browser tabs and editor windows and is not reproducible
- Google's own leveldb could not be measured on this database because it lacks the zlib compressor Mojang added

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> The benchmark consists of sequentially reading through all key-value entries of a specific Minecraft: Bedrock Edition world's LevelDB database, which was 1.06 GB (0.99 GiB) in size and contained 5&thinsp;001&thinsp;126 total entries.
>
> — [github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd…](https://github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd9faad81f3d208e4b/benchmarks/sequential-results/BENCH.md)

> The benchmarks were performed on a 14-inch 2021 MacBook Pro with an M1 Pro chip and 16GB of RAM running macOS 26.3.1.
>
> — [github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd…](https://github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd9faad81f3d208e4b/benchmarks/sequential-results/BENCH.md)

> | Average |             3.723  |           5.597  |             5.445  |
>
> — [github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd…](https://github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd9faad81f3d208e4b/benchmarks/sequential-results/BENCH.md)

> | Average |             3.840  |           4.534  |             4.476  |
>
> — [github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd…](https://github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd9faad81f3d208e4b/benchmarks/sequential-results/BENCH.md)

> The Rust implementations made use of `zlib-rs v0.5.2` (via `flate2`) to perform decompression and used `crc32c v0.6.8` to compute the checksum, while the C++ implementations lined to the system Zlib library (`libz v1.2.12`) and used Google's implementation of crc32c included in `leveldb`.
>
> — [github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd…](https://github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd9faad81f3d208e4b/benchmarks/sequential-results/BENCH.md)

> 16% increase in speed could be due to differences in dependencies or other biases in the benchmark which happen to be in `anchored-leveldb`'s favor.
>
> — [github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd…](https://github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd9faad81f3d208e4b/benchmarks/sequential-results/BENCH.md)

> Evaluation of the benchmark was also attempted for `rusty-leveldb v4.0.1`. However, it frequently failed to read the database due to long hangs, necessitating manual termination of the benchmark.
>
> — [github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd…](https://github.com/robofinch/anchored-leveldb/blob/7cc38877ba4670a390474fcd9faad81f3d208e4b/benchmarks/sequential-results/BENCH.md)

> achieving ~16% better sequential read performance under low memory pressure. Under high memory pressure, anchored-leveldb is substantially (~33%) faster than the others.
>
> — [users.rust-lang.org/t/anchored-leveldb-read-leveldb-databases-quick…](https://users.rust-lang.org/t/anchored-leveldb-read-leveldb-databases-quickly-and-correctly/139562)

</details>
