# SurrealDB (multi-model database server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust` · `BUSL-1.1` · 🟢 active

> Multi-model database in Rust; on its own crud-bench it writes single records 1.6x-2.1x faster than PostgreSQL 18 but reads and scans 1.6x-2.3x slower.

| | |
|---|---|
| **Beats** | PostgreSQL 18 in Docker with fsync and synchronous_commit on, on the same bare-metal machine and the same crud-bench workload |
| **Claimed result** | "1.8× faster write throughput vs PostgreSQL", "12% slower CRUD throughput vs PostgreSQL", "47% slower read throughput vs PostgreSQL", "39% faster mean latency vs PostgreSQL". Throughput, SurrealDB 4.0 vs PostgreSQL 18, 5,000,000 records: create 143.1k vs 82.8k ops/s, update 130.5k vs 79.8k, delete 173.7k vs 83.2k, read 348.8k vs 663.9k; first 100 rows 49.5k vs 81.4k, offset pagination 25.6k vs 58.6k. Writes 1.73x, 1.64x and 2.09x; reads 0.53x; first-100-rows and pagination scans 0.61x and 0.44x (derived from page data). |
| **Workload** | crud-bench: single-record creates, reads, updates and deletes against 5,000,000 records with random string keys, 128 clients with 48 concurrent queries each, each operation one round trip and (for SurrealDB) one snapshot-isolated transaction; plus batches, scans with and without indexes, counts and BM25 search. Each database starts from an empty data directory with caches dropped; networked engines run in Docker over localhost TCP. |
| **Metric** | operations per second, mean and p99 latency |
| **Hardware** | AMD Ryzen Threadripper 9970X (32 cores, 64 threads), 128 GiB DDR5, Lexar EQ790 4 TB NVMe, bare metal |
| **OS** | Ubuntu 24.04 (kernel 6.8.0-111-generic) |
| **Toolchain** | SurrealDB 4.0 with disk sync on; PostgreSQL 18; crud-bench built with cargo build --release |
| **Measured** | 2026-11-03 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Linux, macOS and Windows server binaries and Docker images; embeddable as the surrealdb crate (in memory, RocksDB or SurrealKV), in the browser via WebAssembly, or distributed on TiKV |
| **Install** | curl --proto '=https' --tlsv1.2 -sSf https://install.surrealdb.com \| sh, or cargo add surrealdb (4.1.0) to embed it |
| **Links** | [repository](https://github.com/surrealdb/surrealdb) · [documentation](https://surrealdb.com/docs) · [benchmark](https://surrealdb.com/surrealdb/benchmarks) |

## Verdict

SurrealDB's own crud-bench page supports "1.8x faster write throughput vs PostgreSQL" for single-record creates, updates and deletes (1.6x to 2.1x), but the same page has PostgreSQL 18 1.9x faster on point reads, 12% ahead on overall CRUD throughput, and 1.6x to 2.3x faster on simple scans and pagination. SurrealDB's indexed-query figures are not measured at all but projected (measured throughput multiplied by 1.63), and the harness is SurrealDB's own tool written to monitor SurrealDB.

**Why tier C:** First-party. The crud-bench harness is public and the page states the machine, OS, versions and durability settings, but the vendor wrote the harness, ran it, and projected some of its own figures; no independent run exists.

## Use it when

- Your workload is dominated by single-record inserts, updates and deletes from many concurrent clients, where SurrealDB's own run had it ahead of PostgreSQL
- You want document, graph and vector queries in one engine and can verify performance on your own workload with the public harness

## Skip it when

- Your workload is read-heavy: PostgreSQL 18 served point reads 1.9x faster and simple scans 1.6x to 2.3x faster in the same run
- You need a database under an open-source license, or plan to offer it as a hosted database service, which its Business Source License forbids

## How it is fast

SurrealDB stores records as key-value pairs in an ordered transactional KV engine (RocksDB, its own SurrealKV, or TiKV when distributed) and executes SurrealQL in a Rust query engine; the 3.x rewrite added a new execution model and a planner that turns lookups such as WHERE id = ... into key reads, which is where most of its version-to-version gains came from. The benchmarks page does not say why its single-record writes beat PostgreSQL's under the same fsync-on-commit durability.

## What it costs

- Its read path and scans trail PostgreSQL in its own results
- Multi-model flexibility (schemaless records, graph edges, record links) means fewer relational guarantees and a smaller ecosystem than PostgreSQL
- Business Source License until each release converts to Apache-2.0 (2030-01-01 for the current one)

## Problems with the evidence

- Vendor harness, vendor run: crud-bench's README says its primary purpose is monitoring SurrealDB's own performance
- SurrealDB's indexed-query figures on the page are projections (measured throughput scaled by 1.63, or 1.69), not measurements
- PostgreSQL ran in Docker, and the page names no PostgreSQL settings beyond fsync and synchronous_commit (no shared_buffers, WAL or connection-pooling choices) for 128 clients with 48 concurrent queries each
- Distributed, TPC-C and graph-traversal comparisons are listed as coming soon

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> 1.8× faster write throughput vs PostgreSQL, mean across creates, updates, deletes
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> 12% slower CRUD throughput vs PostgreSQL, mean across creates, reads, updates, deletes 39% faster mean latency vs PostgreSQL, mean across CRUD operations
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> 47% slower read throughput vs PostgreSQL, point reads by record ID
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> PostgreSQL 18 82.8k ops/s SurrealDB 4.0 143.1k ops/s
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> PostgreSQL 18 663.9k ops/s SurrealDB 4.0 348.8k ops/s
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> PostgreSQL 18 79.8k ops/s SurrealDB 4.0 130.5k ops/s
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> PostgreSQL 18 83.2k ops/s SurrealDB 4.0 173.7k ops/s
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> First 100 rows throughput ( higher is better ) ArangoDB 3.12 660 ops/s MySQL 26.10 20.9k ops/s MongoDB 9.0 62.1k ops/s Neo4j 2026.04 19.0k ops/s PostgreSQL 18 81.4k ops/s SurrealDB 4.0 49.5k ops/s
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> PostgreSQL 18 58.6k ops/s SurrealDB 4.0 25.6k ops/s
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> single-record creates, reads, updates, and deletes against 5,000,000 records keyed by randomly-generated string IDs
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> SurrealDB's indexed query figures are projections: the measured throughput scaled by 1.63 (1.69 for the OR of two equalities), with latencies scaled to match.
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> networked engines (PostgreSQL, MySQL, MongoDB, ArangoDB, Neo4j, networked SurrealDB) run in Docker over localhost TCP.
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> fsync = on and synchronous_commit = on for PostgreSQL
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> same single-node machine used across every comparison (last run 3 November 2026)
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> AMD Ryzen Threadripper 9970X (32 cores / 64 threads, x86_64)
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> Ubuntu 24.04 (kernel 6.8.0-111-generic)
>
> — [surrealdb.com/surrealdb/benchmarks](https://surrealdb.com/surrealdb/benchmarks)

> The primary purpose of crud-bench is to continually test and monitor the performance of features and functionality built in to SurrealDB
>
> — [github.com/surrealdb/crud-bench/blob/e8adfa578ef3aff7511af214b58d0c…](https://github.com/surrealdb/crud-bench/blob/e8adfa578ef3aff7511af214b58d0c365dfc2838/README.md)

> you may not use the Licensed Work as a Database Service.
>
> — [github.com/surrealdb/surrealdb/blob/1b73f91bc12f462ba6eb9cd792d3e8f…](https://github.com/surrealdb/surrealdb/blob/1b73f91bc12f462ba6eb9cd792d3e8f3336fb619/LICENSE)

</details>
