# rust-speedb (Rust bindings to Speedb, a RocksDB fork)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust + C++` · `Apache-2.0` · 🔴 abandoned

> Rust bindings to Speedb, a RocksDB fork claiming up to 155% faster overwrites from a memtable the bindings' typed API can't select.

| | |
|---|---|
| **Beats** | RocksDB 7.2.2 with its default skiplist memtable, as used through rust-rocksdb |
| **Claimed result** | Sorted hash memtable vs RocksDB 7.2.2 skiplist: up to 155% improvement on 100% overwrite, up to 68% on a 50% random-read mix, up to 15% on random seeks. README chart: steadier random-write throughput than RocksDB on 80 million 1KB objects with 50 threads (no numbers given). |
| **Workload** | db_bench with 1 billion objects of 1 KB, 64 MB write buffers (4 max), 4 threads, no compression, 16 CPU cores; overwrite, 50% random read and random seek workloads. |
| **Metric** | throughput |
| **Hardware** | 16 CPU cores (no model stated) |
| **Toolchain** | C++ db_bench (no compiler stated) |
| **Measured** | 2023 |
| **Last commit** | 2023-11-07 |
| **Platforms** | Builds Speedb's C++ sources (Speedb 2.6.0 at the last commit); needs Clang and LLVM |
| **Install** | cargo add speedb |
| **Links** | [repository](https://github.com/speedb-io/rust-speedb) · [documentation](https://docs.rs/speedb) · [benchmark](https://github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb739298dab49f199e72/speedb-features/sorted-hash-memtable.md) |

## Verdict

Speedb's published gains are 'up to' peaks read off charts against RocksDB 7.2.2 (2022), for a sorted hash memtable that rust-speedb's typed MemtableFactory cannot select. The bindings have had no commit since November 2023 and Speedb itself none since March 2024.

**Why tier D:** Vendor documentation states only 'up to' percentages and shows the results as images; the db_bench configuration is listed but no tables or raw results.

## Use it when

- You are already committed to Speedb's C++ engine and can set memtable_factory through a RocksDB options file loaded with Options::load_latest

## Skip it when

- New projects: the bindings and the engine are unmaintained, while rust-rocksdb tracks current RocksDB releases
- You expect the headline gains by default: the typed MemtableFactory exposes only Vector, HashSkipList and HashLinkList

## How it is fast

Speedb replaces RocksDB's skiplist memtable with a sorted hash memtable (hash buckets plus lazily sorted ranges), so inserts and point lookups avoid the skiplist's pointer chasing, and it reworks the delayed-write mechanism to throttle writes smoothly instead of stalling.

## What it costs

- Builds a large C++ library, like rust-rocksdb
- Hash memtable creation reserves a large bucket array (1,000,000 buckets by default in the docs)

## Problems with the evidence

- Vendor numbers given only as 'up to' maxima with chart images; no averages or tables
- Compared against RocksDB 7.2.2; RocksDB has had many releases since, including its own write-stall and memtable work
- The sorted hash memtable must be enabled; it is not what rust-speedb's typed options select
- crates.io lists 0.0.5, ahead of the 0.0.3 version in the repository's last commit

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> The following benchmark results compare the performance of Rocksdb v7.2.2 with skiplist compared to Speedb with the new sorted hash memtable code.
>
> — [github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb73929…](https://github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb739298dab49f199e72/speedb-features/sorted-hash-memtable.md)

> Up to 155% improvement in overwrite workload
>
> — [github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb73929…](https://github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb739298dab49f199e72/speedb-features/sorted-hash-memtable.md)

> Up to 68% improvement in 50% random read workload
>
> — [github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb73929…](https://github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb739298dab49f199e72/speedb-features/sorted-hash-memtable.md)

> Up to 15% improvement in random seek workload
>
> — [github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb73929…](https://github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb739298dab49f199e72/speedb-features/sorted-hash-memtable.md)

> * Number of objects: 1Billion
>
> — [github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb73929…](https://github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb739298dab49f199e72/speedb-features/sorted-hash-memtable.md)

> * Number of CPU cores: 16
>
> — [github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb73929…](https://github.com/speedb-io/documentation/blob/759ccc49f53a982c03c0cb739298dab49f199e72/speedb-features/sorted-hash-memtable.md)

> The test was running on a database with 80 million objects, while the value size is 1KB and 50 threads.
>
> — [github.com/speedb-io/speedb/blob/8d850b666cce6f39fbd4064e80b85f9690…](https://github.com/speedb-io/speedb/blob/8d850b666cce6f39fbd4064e80b85f9690eaf385/README.md)

> Speedb is a 100% RocksDB compatible, drop-in library, focused on high performance
>
> — [github.com/speedb-io/speedb/blob/8d850b666cce6f39fbd4064e80b85f9690…](https://github.com/speedb-io/speedb/blob/8d850b666cce6f39fbd4064e80b85f9690eaf385/README.md)

> pub enum MemtableFactory { Vector, HashSkipList { bucket_count: usize, height: i32, branching_factor: i32, }, HashLinkList { bucket_count: usize, }, }
>
> — [github.com/speedb-io/rust-speedb/blob/d1703e98df71f9374b58ac46f7b45…](https://github.com/speedb-io/rust-speedb/blob/d1703e98df71f9374b58ac46f7b45dd4178e1414/src/db_options.rs)

> version = "0.0.3+2.6.0"
>
> — [github.com/speedb-io/rust-speedb/blob/d1703e98df71f9374b58ac46f7b45…](https://github.com/speedb-io/rust-speedb/blob/d1703e98df71f9374b58ac46f7b45dd4178e1414/libspeedb-sys/Cargo.toml)

</details>
