# doublets (links storage)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense` · 🟢 active

> Associative links store that beats SQLite by 10x to 100x on (from, to) link operations but is mostly slower than SQLite when used to store ordinary records.

| | |
|---|---|
| **Beats** | SQLite 3.54.1 through rusqlite 0.43 (bundled), in memory and in a file, with a links table indexed on (from, to) and (to, from), and a blog_posts table for objects |
| **Claimed result** | 100,000 links, 32-bit ids, Doublets Split Volatile vs SQLite Memory: create 119 ns vs 1.56 µs (13.1×), read by id 4.47 ns vs 533 ns (119×), search (from, to) 55.3 ns vs 636 ns (11.5×), update 236 ns vs 2.86 µs. 100,000 blog posts: SQLite Memory create 988 ns vs 4.99 µs for Doublets Split Volatile Cached (5.05× slower) and 88.1 µs for United Volatile Uncached (89.2× slower). Overall Rust tally: links 177 faster, 11 slower, 4 approximately equal; objects 16 faster, 108 slower, 4 approximately equal. |
| **Workload** | Create, read all, read by id, search by (from, to), read by from, read by to, update and delete over 100,000 to 1,000,000 links; create, read all, read by id and delete over 100,000 to 1,000,000 blog posts stored as links with strings as Unicode sequences. Each operation is one timed transaction, point operations in scattered order, median over repetitions. |
| **Metric** | time per operation |
| **Hardware** | GitHub Actions runners, 4 cores, 16 GiB: AMD EPYC 7763, AMD EPYC 9V74 or Intel Xeon Platinum 8573C depending on the table |
| **OS** | Ubuntu 26.04.1 LTS |
| **Toolchain** | rustc 1.100.1 (20ddd0171 2026-11-25), release |
| **Measured** | 2026-12-06 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Platforms with std; non-volatile stores use memory-mapped files |
| **Install** | cargo add doublets |
| **Links** | [repository](https://github.com/linksplatform/doublets-rs) · [documentation](https://docs.rs/doublets) · [benchmark](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md) |

## Verdict

For its native workload, storing (from, to) links, doublets beat SQLite in 177 of 192 Rust operation comparisons, often by 10x to 100x on reads. Storing object-like records as links of character sequences reverses it: 108 of 128 comparisons are slower than SQLite, by up to about 100x for uncached reads.

**Why tier A:** Published benchmark repository from the same organisation with pinned versions, rustc 1.100.1, CPU and OS per table and a CI run, with correctness checksums on every result.

## Use it when

- Graph-like data that is naturally (from, to) pairs, such as triples or edges, with heavy point reads and endpoint lookups
- An embedded store in a single process where memory-mapped files are acceptable for durability

## Skip it when

- Record-shaped data with strings and fields, where SQLite won 108 of 128 Rust comparisons
- You need SQL, ad hoc queries, transactions across processes or a stable on-disk format

## How it is fast

Links live in a flat array indexed by id, with size-balanced index trees on source and target (in the same array for United stores, separate arrays for Split), either in memory or in a memory-mapped file. Reading by id is an array access and searching by endpoints is a tree walk, without SQL parsing, B-tree pages or the SQLite VM; strings, however, become chains of links that must be walked symbol by symbol.

## What it costs

- A links-only data model: records and strings must be encoded as links, which is slow without the sequence cache
- Fixed-width u32 or u64 ids and preallocated memory-mapped files

## Problems with the evidence

- Benchmark published by linksplatform, the crate's own organisation
- Different GitHub Actions CPUs across tables, so absolute times are not comparable between tables
- The benchmark works around two doublets bugs (split stores losing a self-referencing link, store growth failing after 1,040,384 links); the notes name doublets 0.5.0 while the runs use 0.21.0
- RAM usage is not measured; Doublets files are preallocated, so file-size comparisons favour SQLite at small sizes

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> _10 repetitions after a warm-up, median time per operation. SQLite 3.54.1; doublets 0.21.0; rustc 1.100.1 (20ddd0171 2026-11-25). Ubuntu 26.04.1 LTS, AMD EPYC 7763 64-Core Processor, 4 cores, 16 GiB,
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> #### 32 bit address/id space benchmarks
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> ##### 100,000 links
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> ##### 100,000 blog posts
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> | SQLite Memory | 1.56 µs | 119 ns | 533 ns | 636 ns | 694 ns | 684 ns | 2.86 µs | 1.88 µs | — |
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> | Doublets Split Volatile | 119 ns (13.1× faster) | 3.46 ns (34.5× faster) | 4.47 ns (119× faster) | 55.3 ns (11.5× faster) | 28.1 ns (24.7× faster) | 28.9 ns (23.6× faster) | 236 ns (12.1× faster) | 1.07 µs (1.76× faster) | — |
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> | SQLite Memory | 988 ns | 525 ns | 1.35 µs | 1.81 µs | — |
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> | Doublets Split Volatile Cached | 4.99 µs (5.05× slower) | 625 ns (1.19× slower) | 717 ns (1.88× faster) | 4.79 µs (2.65× slower) | — |
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> | Doublets United Volatile Uncached | 88.1 µs (89.2× slower) | 7.59 µs (14.5× slower) | 8.83 µs (6.55× slower) | 11.4 µs (6.3× slower) | — |
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> - Rust, links: 177 faster, 11 slower, 4 approximately equal Doublets operation comparisons with SQLite.
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> - Rust, objects: 16 faster, 108 slower, 4 approximately equal Doublets operation comparisons with SQLite.
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> RAM usage is not measured.
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> so a store fails after 1,040,384 links;
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/README.md)

> rusqlite = { version = "0.43.0", features = ["bundled", "fallible_uint"] }
>
> — [github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53…](https://github.com/linksplatform/Comparisons.SQLiteVSDoublets/blob/ba20dc53b52ed27e397e407b6787adca0b954bd7/rust/Cargo.toml)

</details>
