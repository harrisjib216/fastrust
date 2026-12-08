# Sanakirja (copy-on-write B-tree KV store)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Pijul's copy-on-write B-tree store; its 20-50% lead over LMDB did not reproduce: 1.4x slower reads in an independent run, writes at parity.

| | |
|---|---|
| **Beats** | LMDB (the C store its author claims to beat), through heed 0.20 in the independent run; sled 0.34 and RocksDB (rust-rocksdb 0.22) are the other columns |
| **Claimed result** | Claimed (February 2021 blog, charts only): beats LMDB by 20%-50% inserting and reading 1 to 10 million (u64, u64) pairs. Measured independently, Sanakirja 1.4.1 vs LMDB: bulk load 1187 vs 1247 ms and individual writes 398 vs 419 ms (1.05x faster), random reads 875 vs 624 ms (1.4x slower), removals 1170 vs 803 ms (1.5x slower), batch writes 2776 vs 2070 ms, random reads on 32 threads 4714 vs 44 ms; RocksDB took 5330 ms to bulk load, 2432 ms for random reads, 1047 ms for batch writes and 203 ms for 32-thread reads (ratios derived from page data). |
| **Workload** | redb's lmdb_benchmark: 1 million random 24-byte keys with 150-byte values, bulk loaded in one transaction, then 100 single-insert durable commits, 100 batches of 1,000, random reads and range reads (1 to 32 threads) and removal of half the keys; 4 GiB cache for the engines that have one. The 2021 blog inserted and read 1 to 10 million (u64, u64) or (UUID, u64) pairs. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 5900X, Samsung 980 PRO NVMe |
| **Toolchain** | rustc 1.81 (rust-toolchain file at the benchmark commit), cargo bench release profile; sanakirja 1.4.1, heed 0.20, rust-rocksdb 0.22, sled 0.34.7 |
| **Measured** | 2025-01-01 |
| **Last commit** | 2026-07-06 |
| **Platforms** | Targets with mmap (Unix, Windows) for on-disk use; sanakirja-core is no_std |
| **Install** | cargo add sanakirja |
| **Links** | [repository](https://nest.pijul.com/pijul/sanakirja) · [documentation](https://docs.rs/sanakirja) · [benchmark](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/README.md) |

## Verdict

The 2021 claim that Sanakirja beats LMDB by 20%-50% is not borne out by the one independent run, redb's January 2025 benchmark of Sanakirja 1.4.1. There its writes were within 5% of LMDB, its single-threaded reads 1.4x slower, removals 1.5x slower and batch writes 1.3x slower, and reads on 16 and 32 threads collapsed to 35x and 107x slower. It does beat RocksDB on bulk load, single commits and single-threaded reads, but trails it on batch writes and badly on multithreaded reads, and its other claimed win was over sled, which this catalog rejects.

**Why tier A:** Third-party benchmark (redb's author) with public source, pinned toolchain, and stated CPU and SSD; the author's own 2021 numbers are chart-only.

## Use it when

- You need cheap clones of whole tables or custom on-disk data structures built on its transactional page allocator, as Pijul does
- Single-threaded, write-light workloads where it beat RocksDB on bulk load, single commits and point reads

## Skip it when

- You want the fastest reads: LMDB (heed) was faster on every read test in the same run
- Many concurrent readers: at 16 and 32 threads its reads were 7x and 23x slower than RocksDB's
- Batch-write-heavy ingestion, where RocksDB was 2.7x faster
- You want a simple, well-documented API: its author calls it hard to read and use

## How it is fast

Copy-on-write B trees in a memory-mapped file, with readers running alongside one writer. Nodes are plain sorted arrays, internal nodes leave out key lengths so they hold more entries, and fixed-size key and value types get a specialised leaf layout that the author measured at about 15% faster. Reference-counted pages make cloning a whole table cheap, which is what Pijul needs.

## What it costs

- Large amounts of unsafe code: it manages memory and page lifetimes by hand.
- Hard API: the author says the Sanakirja API is hard to read and use.
- One writer at a time, and readers can lag only a fixed number of commits, set when the database is created.

## Problems with the evidence

- The 2021 benchmark is chart-only (SVG plots), states no hardware or toolchain, and predates Sanakirja 1.0. Its code appears to be the lmdb test in the crate's src/tests.rs, which times puts of random (u64, u64) pairs inside one transaction with the commit left out of the timing, against lmdb-rs 0.7.
- The blog tested fixed-size (u64, u64) pairs, which use Sanakirja's specialised sized leaves; redb's run used unsized byte-slice pages with 24-byte keys and 150-byte values, so it is not the workload the 20%-50% was claimed on.
- The 4.00 GiB reported size is the 4 GiB file the benchmark passed to Env::new, not data written.
- Only one independent run; redb dropped Sanakirja from its large-values benchmark in December 2022 because it crashed and from the whole comparison in July 2025, so 1.5.0 and the 2.0 betas are untested.
- The repository is on Pijul's Nest, not Git, so the last-change date comes from the Nest change list.

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-05</summary>

> Benchmarks show that the latest version beats LMDB, the fastest C equivalent, by 20%-50% on a use case similar to my most common load (storing graphs in Pijul).
>
> — [pijul.org/posts/2021-02-06-rethinking-sanakirja](https://pijul.org/posts/2021-02-06-rethinking-sanakirja)

> Rethinking Sanakirja February 5, 2021
>
> — [pijul.org/posts/2021-02-06-rethinking-sanakirja](https://pijul.org/posts/2021-02-06-rethinking-sanakirja)

> Here is the time it takes to insert between 1 and 10 millions of (u64, u64) entries into each of the databases tested
>
> — [pijul.org/posts/2021-02-06-rethinking-sanakirja](https://pijul.org/posts/2021-02-06-rethinking-sanakirja)

> Sanakirja has a special implementation of leaves for types whose size is known at compile-time
>
> — [pijul.org/posts/2021-02-06-rethinking-sanakirja](https://pijul.org/posts/2021-02-06-rethinking-sanakirja)

> a large part of this is unsafe Rust
>
> — [pijul.org/posts/2021-02-06-rethinking-sanakirja](https://pijul.org/posts/2021-02-06-rethinking-sanakirja)

> readers can see at most a constant number of commits, set when the database is created
>
> — [pijul.org/posts/2021-02-06-rethinking-sanakirja](https://pijul.org/posts/2021-02-06-rethinking-sanakirja)

> The main downside is that the Sanakirja API is hard to read and use
>
> — [pijul.org/posts/2024-02-13-mainframe](https://pijul.org/posts/2024-02-13-mainframe)

> |                           | redb       | lmdb       | rocksdb        | sled       | sanakirja   |
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/README.md)

> | bulk load                 | 2689ms     | 1247ms     | 5330ms         | 5892ms     | **1187ms**  |
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/README.md)

> | individual writes         | **226ms**  | 419ms      | 703ms          | 816ms      | 398ms       |
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/README.md)

> | batch writes              | 2522ms     | 2070ms     | **1047ms**     | 1867ms     | 2776ms      |
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/README.md)

> | random reads              | 860ms      | **624ms**  | 2432ms         | 1596ms     | 875ms       |
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/README.md)

> | random reads (16 threads) | 116ms      | **49ms**   | 238ms          | 165ms      | 1708ms      |
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/README.md)

> | random reads (32 threads) | 100ms      | **44ms**   | 203ms          | 142ms      | 4714ms      |
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/README.md)

> | removals                  | 1889ms     | **803ms**  | 2038ms         | 2371ms     | 1170ms      |
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/README.md)

> Results collected on a Ryzen 5900X with Samsung 980 PRO NVMe.
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/README.md)

> sanakirja = "=1.4.1"
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/Cargo.toml)

> heed = "0.20"
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/Cargo.toml)

> 1.81
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/rust-toolchain)

> let db = sanakirja::Env::new(tmpfile.path(), 4096 * 1024 * 1024, 2).unwrap();
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/benches/lmdb_benchmark.rs)

> sanakirja::btree::create_db_::<_, [u8], [u8], page_unsized::Page<[u8], [u8]>>(&mut txn)
>
> — [github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece…](https://github.com/cberner/redb/blob/89e55b72a6957c67b8a7bbdffae0fe56cc0ece2c/benches/common.rs)

</details>
