# BonsaiDb (Rust document database on the Nebari storage engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> A Rust-native document database whose 2022 benchmark showing it ahead of PostgreSQL was retracted by its author after finding its writes were never fsynced.

| | |
|---|---|
| **Beats** | PostgreSQL, through the commerce benchmark's PostgreSQL backend (SQLite and sled appear in the Nebari storage benchmarks) |
| **Claimed result** | January 2022 (charts only): 'BonsaiDb is faster than I had hoped!' against PostgreSQL on a Scaleway GP1-XS with 4 CPU cores and 16GB of RAM. May 2022 retraction: 'BonsaiDb is slower than previously reported'. After the fsync fix, an ACID insert of 1 KiB took 2.6 ms in Nebari, 4.11 ms in SQLite and 38.9 µs in sled, which reached that figure with sync_file_range rather than fdatasync |
| **Workload** | The commerce benchmark generates an e-commerce data set and plans for concurrent workers (look up a product by id, find one by name, create a cart, add to it, check out, review), with small to large data sets, read-heavy and write-heavy mixes and varying numbers of workers per core; the follow-up post's Nebari numbers are Criterion runs of one durable 1 KiB insert. |
| **Metric** | time (accumulated per operation; latency per durable insert) |
| **Hardware** | Scaleway GP1-XS: 4 CPU cores, 16 GB RAM, local NVMe (commerce benchmark); the author's Linux machine for the Nebari insert numbers |
| **OS** | Ubuntu 20.04 (commerce benchmark); Manjaro Linux (Nebari benchmarks) |
| **Measured** | 2022-01-18 |
| **Last commit** | 2024-07-25 |
| **Platforms** | Linux, macOS and Windows; embedded (local feature) or client/server |
| **Install** | cargo add bonsaidb --features local (embedded) or server/client |
| **Links** | [repository](https://github.com/khonsulabs/bonsaidb) · [documentation](https://docs.rs/bonsaidb) · [benchmark](https://bonsaidb.io/blog/commerce-benchmark/) |

## Verdict

The January 2022 claim that BonsaiDb beat PostgreSQL was withdrawn by its author four months later: Nebari never actually fsynced (File::flush is a no-op, and the benchmarks wrote to a tmpfs /tmp), and once durability was fixed writes were 'still very slow'. The project README still says transactional write performance is 'significantly slower than other databases', and no corrected comparison was ever published before work stopped in 2024.

**Why tier C:** First-party: the commerce benchmark is in the repository and the VPS is described, but the results were charts only and were later retracted by the same author.

## Skip it when

- You need write throughput: the README says transactional writes are significantly slower than other databases
- You need a maintained database: it is alpha software with no commits since July 2024
- You need durability guarantees you can verify against a widely deployed engine

## How it is fast

Nothing that survived: the early speed came from writes that weren't durable. Std's File::flush doesn't sync to disk, and the benchmarks ran on a tmpfs /tmp where fsync is free. With real fdatasync calls, each transaction pays a disk flush (about 2.6 ms on the author's machine), which Nebari had no write-ahead log to amortize; the author later wrote OkayWAL, a write-ahead log, for a storage rewrite.

## What it costs

- Queries are Rust code (map/reduce views) rather than SQL
- Runs on a custom storage engine (Nebari) rather than an established one

## Problems with the evidence

- The commerce benchmark's numbers were published only as charts, and the post now carries an edit saying the benchmarks 'were discovered to have serious problems'
- The flaw was found by an outside reader who traced the syscalls and saw no fsync
- The sled figure in the follow-up is not durable in the same sense: sled used sync_file_range, which the Linux man page warns gives no guarantee for metadata or newly allocated blocks
- No corrected BonsaiDb-vs-PostgreSQL numbers were ever published

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> BonsaiDb is faster than I had hoped!
>
> — [bonsaidb.io/blog/commerce-benchmark/](https://bonsaidb.io/blog/commerce-benchmark/)

> Edit 2022-05-25: These benchmarks were discovered to have serious problems.
>
> — [bonsaidb.io/blog/commerce-benchmark/](https://bonsaidb.io/blog/commerce-benchmark/)

> run on a Scaleway GP1-XS instance running Ubuntu 20.04 with 4 CPU cores, 16GB of RAM, and local NVME storage.
>
> — [bonsaidb.io/blog/commerce-benchmark/](https://bonsaidb.io/blog/commerce-benchmark/)

> I had no real indicator of how BonsaiDb would perform relative to PostgreSQL.
>
> — [bonsaidb.io/blog/commerce-benchmark/](https://bonsaidb.io/blog/commerce-benchmark/)

> Published 2022-01-18.
>
> — [bonsaidb.io/blog/commerce-benchmark/](https://bonsaidb.io/blog/commerce-benchmark/)

> tl;dr: BonsaiDb is slower than previously reported
>
> — [bonsaidb.io/blog/durable-writes/](https://bonsaidb.io/blog/durable-writes/)

> implementation for std::io::File is a no-op, as the "true sink" is the kernel, not the disk.
>
> — [bonsaidb.io/blog/durable-writes/](https://bonsaidb.io/blog/durable-writes/)

> The answer: tmpfs, a filesystem that acts like a RAM-disk and never persists your files except through memory paging.
>
> — [bonsaidb.io/blog/durable-writes/](https://bonsaidb.io/blog/durable-writes/)

> it was a little faster but was still very slow.
>
> — [bonsaidb.io/blog/durable-writes/](https://bonsaidb.io/blog/durable-writes/)

> Reading data from BonsaiDb is still very efficient, but due to mistakes in benchmarking, writes are quite slow for workflows that insert or update a lot of data in a single collection.
>
> — [bonsaidb.io/blog/durable-writes/](https://bonsaidb.io/blog/durable-writes/)

> As you can see, Nebari sits in the middle with 2.6ms, SQLite is the slowest with 4.11ms, and Sled reports an incredibly short 38.9μs.
>
> — [bonsaidb.io/blog/durable-writes/](https://bonsaidb.io/blog/durable-writes/)

> Sled isn't calling fdatasync() most of the time when you ask it to flush its buffers. It's using a different API: sync_file_range().
>
> — [bonsaidb.io/blog/durable-writes/](https://bonsaidb.io/blog/durable-writes/)

> reported that they traced one of the Nebari examples and did not see any fsync syscalls being executed.
>
> — [bonsaidb.io/blog/durable-writes/](https://bonsaidb.io/blog/durable-writes/)

> Around May 2022, a bug and a mistake in benchmarking were discovered. The bug was promptly fixed, but the net result is that BonsaiDb's transactional write performance is significantly slower than other databases.
>
> — [github.com/khonsulabs/bonsaidb/blob/176dfd04b238ed21f844eb131e71c61…](https://github.com/khonsulabs/bonsaidb/blob/176dfd04b238ed21f844eb131e71c618dea41290/README.md)

> BonsaiDb is considered alpha software.
>
> — [github.com/khonsulabs/bonsaidb/blob/176dfd04b238ed21f844eb131e71c61…](https://github.com/khonsulabs/bonsaidb/blob/176dfd04b238ed21f844eb131e71c618dea41290/README.md)

</details>
