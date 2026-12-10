# ForgeDB (schema-generated embedded database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (generates Rust, a TypeScript SDK and a REST API)` · `MIT OR Apache-2.0` · 🟢 active

> A generator that compiles a declarative schema into a columnar embedded database; at matched durability it ties SQLite on inserts and wins on footprint and pruned scans, but loses on most list reads.

| | |
|---|---|
| **Beats** | SQLite through rusqlite (WAL, synchronous=FULL, with and without fullfsync=1); redb, DuckDB and PostgreSQL also measured |
| **Claimed result** | Single insert at the F_FULLFSYNC barrier: ForgeDB 3.89 ms vs SQLite-fullfsync 3.90 ms vs redb 3.94 ms; relaxed tier: ForgeDB fsync_never 37 µs vs SQLite default 64 µs. Grouped bulk load of 10k rows: 373 ms vs SQLite 851 ms. On-disk size: 1.88 MB vs SQLite 4.80 MB. Column-pruned scan over 10k rows: projection 548 µs vs SQLite 1.2 ms, full-width 909 µs vs 2.4 ms. List endpoint page of 50, unfiltered: 50.56 vs 31.85 µs at 1k rows and 1359.60 vs 31.93 µs at 100k (42.6x slower); at 10k: filtered_unindexed 593.06 vs 33.05 µs, filtered_indexed 3.78 vs 1.11 µs, sorted 344.70 vs 37.53 µs. Sorted top-10: 37 µs vs SQLite 4.35 µs; scan_aggregate 568 µs vs 352 µs |
| **Workload** | A shared blog-style corpus (1,000 users, 10,000 posts, 500 tags, 30,000 tag links) defined once as a .forge schema and once as equivalent SQL with matching indexes; Criterion micro-timings for inserts, point and index lookups, FK and many-to-many traversals, scans and paginated list reads, plus a wall-clock driver for bulk loads and on-disk size. SQLite and redb run in process, PostgreSQL over a Unix socket. |
| **Metric** | time (Criterion means and p50) and on-disk bytes |
| **Hardware** | macOS on Apple Silicon (chip not named) |
| **OS** | macOS |
| **Toolchain** | Rust 1.96 (rust-toolchain.toml) |
| **Measured** | 2026-08 |
| **Last commit** | 2026-12-02 |
| **Platforms** | macOS and Linux (Windows via WSL2); a WASM read replica for browsers |
| **Install** | cargo install forgedb, or the project's install script, Homebrew, npm, pip or Docker |
| **Links** | [repository](https://github.com/hoodiecollin/forgedb) · [documentation](https://docs.rs/forgedb) · [benchmark](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md) |

## Verdict

The README's summary holds for what it names: durable single inserts tie SQLite at a matched F_FULLFSYNC barrier (3.89 vs 3.90 ms), grouped bulk loads and column-pruned scans beat it, and the files are about 2.6x smaller. But the same document shows the generated read path losing to SQLite on most list reads, 1.6x slower at 1k rows and 42.6x at 100k for an unfiltered page, and its "fastest at the relaxed tier" row sets ForgeDB with no fsync against SQLite's default, which still fsyncs.

**Why tier C:** First-party but unusually careful: the Criterion harness, SQL schema and Makefile targets are in the repository and the toolchain is pinned to Rust 1.96, but the machine is only "macOS Apple Silicon" and cross-engine tables mix runs from different dates.

## Use it when

- A schema that is fixed at compile time, where typed generated APIs and the smallest files matter
- Durable bulk loads that can be grouped into transactions, or scans that touch a few columns of wide rows
- Exact-match and index-probe lookups from the generated API

## Skip it when

- Paginated, sorted or unindexed list reads over large tables: the unfiltered page grows with table size (1359.60 µs at 100k rows vs SQLite's flat 31.93 µs)
- Ad-hoc queries or a schema that changes at runtime; there is no query language
- Point reads and FK traversals where redb's B-tree was several times faster in the same suite

## How it is fast

Code is generated per schema, so a lookup is a direct hash-index probe plus a column read with no SQL parser or planner. Fixed-size fields live in packed columns and strings in an append-only column with an offset index, so scans that declare a projection read only the columns they need, often through a zero-copy mmap. Transactions buffer WAL appends and pay one fsync barrier at commit.

## What it costs

- Updates append new row versions, so storage grows until compaction (66% reclaimed in its churn test)
- Indexes are exact-match hashes unless an ordered index is declared
- Single writer with concurrent readers
- A code generator in the build: schema changes need regeneration and migrations

## Problems with the evidence

- The relaxed-tier comparison puts ForgeDB with no fsync against SQLite's default synchronous=FULL, which still calls fsync; SQLite with synchronous=OFF was not run
- Only "macOS Apple Silicon" is given; F_FULLFSYNC timings are specific to macOS and differ on Linux
- The document corrects several of its own earlier figures (for example a pristine scan "4.4-4.6x faster than SQLite" that became 2.2x/2.6x), so tables from different dates are not all current
- Cross-engine list-read tables are cross-run and stated to be order-of-magnitude
- Corpora are small (10k posts by default); the planned 1e6 sweeps are not published

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> At the fsync-barrier tier ForgeDB ties SQLite and redb; relaxed, it's the fastest of the group, with the smallest on-disk footprint of the embedded four.
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/README.md)

> at the **barrier** tier ForgeDB `insert` (3.89 ms) ties SQLite-`fullfsync` (3.90 ms) and redb-`immediate` (3.94 ms); at the **relaxed** tier ForgeDB-`fsync_never` (**37 µs**) is the **fastest** of all — ahead of SQLite-`default` (64 µs)
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> | SQLite `synchronous=FULL` (default) | ~113 µs | Uses plain `fsync()`. |
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> grouped now **beats SQLite (851 ms) and DuckDB (1.33 s) at 10k**
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> **10 000 rows 50.7 s → 373 ms    (~136×)**
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> | **ForgeDB** | **1.88 MB** | | DuckDB | 4.01 MB | | SQLite | 4.80 MB | | redb | 8.54 MB |
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> | **ForgeDB, pristine** (A = 1.00×) | **548 µs** | **909 µs** | **1.4 MB** |
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> | SQLite | 1.2 ms | 2.4 ms | 5.5 MB |
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> | **forgedb** | **50.56 µs** | **142.96 µs** | **1359.60 µs** | **26.9× over 100× rows** | | sqlite | 31.85 | 31.97 | 31.93 | 1.0× |
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> At 1k rows ForgeDB is 1.6× slower than SQLite; at 100k it is **42.6×** slower.
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> | filtered_unindexed | 593.06 | 33.05 | 28.71 | 308.23 | 100.32 | | filtered_indexed | **3.78** | 1.11 | n/a\* | 146.79 | 61.39 | | sorted | 344.70 | 37.53 | 1394.30 | 445.27 | 106.08 |
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> | `scan_aggregate` | 32.4 ms | **568 µs** | 352 µs | 632 µs | **100 µs** | | `scan_sort_top10` | 32.6 ms | **37 µs** | **4.35 µs** | 809 µs | 491 µs |
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> claim that pristine ForgeDB is "4.4–4.6× faster than SQLite" was also inflated; the paired figure > is **2.2×/2.6×**
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> | `point_lookup` | 0.62 µs | 3.48 µs | redb B-tree get beats the generated `id_to_row`+column read here |
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/docs/BENCHMARKS.md)

> channel = "1.96"
>
> — [github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380…](https://github.com/hoodiecollin/forgedb/blob/9c31db97a4bb19459e7c9f65f71380bcf5856214/rust-toolchain.toml)

</details>
