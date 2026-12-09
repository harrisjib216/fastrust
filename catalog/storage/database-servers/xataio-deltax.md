# DeltaX / pg_deltax (columnar time-series extension for PostgreSQL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> PostgreSQL extension in Rust that compresses old time partitions into columnar segments; 6x faster than TimescaleDB hot and 11x cold on ClickBench.

| | |
|---|---|
| **Beats** | PostgreSQL itself (plain heap tables, PostgreSQL 17) and TimescaleDB with its columnstore compression (PostgreSQL 17), the extension DeltaX positions itself against, on ClickBench |
| **Claimed result** | README (as of May 19th, 2026): "δx offers a compression ratio of about 7× on this particular dataset" and it is "the highest-ranking of all the systems that are storing the data in PostgreSQL" on ClickBench, below ClickHouse and DuckDB. Condition cache: "2–4× faster warm on text `LIKE` filters". ClickBench, c6a.4xlarge, pg_deltax on PostgreSQL 18 (2026-06-30) vs TimescaleDB on PostgreSQL 17 (2026-05-10): 26.88 vs 569.40 s summed hot (21.2x) and 286.49 vs 2,755.58 s cold (9.6x), 6.2x faster hot and 10.8x faster cold by geometric mean of (10 ms + time) ratios, faster on 38 of 43 hot and 42 of 43 cold queries, load 360 vs 2,930 s and 14.6 vs 19.3 GB stored (derived from page data). Against plain PostgreSQL 17 (2026-09-21): 26.88 vs 11,875.43 s summed hot, about 1,000x by geometric mean, 121x cold, 106.5 GB stored (7.3x more) (derived from page data). Against DuckDB (2026-11-10) it is 1.19x slower hot and 2.7x slower cold by geometric mean (derived from page data) |
| **Workload** | ClickBench: 43 SQL queries over the 100-million-row hits table (105 columns), loaded from 100 partitioned Parquet files into a time-partitioned table that DeltaX compresses during COPY; three runs per query through psql, the first after a restart and page-cache drop. TimescaleDB's entry compresses its hypertable with an order-by on counterid, userid and eventtime. |
| **Metric** | query time (cold and hot), load time, storage size |
| **Hardware** | AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB, 500 GB gp2) |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | pg_deltax built from source with cargo-pgrx 0.17.0 on stable Rust against PostgreSQL 18, work_mem=64MB; TimescaleDB and PostgreSQL entries on PostgreSQL 17 |
| **Measured** | 2026-06-30 |
| **Last commit** | 2026-08-12 |
| **Platforms** | PostgreSQL 17 and 18 extension (pgrx), Linux amd64 and arm64 .deb packages; must be in shared_preload_libraries |
| **Install** | apt-get install ./pg-deltax-pg17_<version>_amd64.deb from the GitHub releases (0.2.1), or cargo pgrx install --release; add pg_deltax to shared_preload_libraries and CREATE EXTENSION pg_deltax |
| **Links** | [repository](https://github.com/xataio/deltax) · [documentation](https://github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97fe53/README.md) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/pg_deltax/results/20260630/c6a.4xlarge.json) |

## Verdict

DeltaX claims modestly: the highest ClickBench ranking among systems that keep data in PostgreSQL, below ClickHouse and DuckDB, with about 7x compression. ClickBench's data bear that out on a c6a.4xlarge: 6.2x faster than TimescaleDB by geometric mean of hot times (21x by summed hot time) and 10.8x cold, about 1,000x faster hot than plain PostgreSQL, and 7.3x smaller than PostgreSQL's table. It is still 1.19x slower than DuckDB hot and 2.7x slower cold.

**Why tier B:** ClickBench's public harness on a stated machine, with PostgreSQL and TimescaleDB results from the same harness; the pg_deltax scripts build the extension from Xata's repository at an unpinned commit, and the README's own figures are screenshots of the ClickBench site.

## Use it when

- Time-series or event data that must stay in PostgreSQL (replication, backups, pg_dump), queried analytically
- You use TimescaleDB compression for analytics and want an Apache-2.0 alternative that ClickBench measured several times faster

## Skip it when

- You need to update old rows: compressed partitions are read-only until decompressed
- The data does not have to live in PostgreSQL: DuckDB and ClickHouse were faster on ClickBench, especially cold
- Your tables have no timestamp to partition on

## How it is fast

DeltaX rewrites closed time partitions into compressed column segments of about 30,000 rows, stored in ordinary PostgreSQL tables, with a codec chosen per type and per segment (bit-packing, delta, Gorilla, dictionary, LZ4). Each segment carries min, max, sum, counts, bloom filters and value bitmaps, so planner and executor hooks skip segments or answer COUNT, SUM, MIN and MAX from metadata alone; the rest runs in custom scan nodes that filter and aggregate decoded batches in Rust loops instead of PostgreSQL's per-row executor. Shared-memory caches of decompressed blobs and of filter results speed up repeated queries.

## What it costs

- Compressed partitions are read-only; updating a row means decompressing and recompressing its partition
- Must be preloaded and runs a background worker for partitioning and compression
- PostgreSQL 17 and 18 only; no tiering to object storage yet

## Problems with the evidence

- ClickBench's hot runs repeat the same query, which DeltaX's condition cache and blob cache (both on by default) are built to speed up
- The TimescaleDB result is from May 2026 on PostgreSQL 17 and plain PostgreSQL from September 2026 on PostgreSQL 17; pg_deltax ran on PostgreSQL 18
- The pg_deltax ClickBench scripts were written for Xata's extension and build whatever commit the repository held; the run is not reproducible to an exact version
- Load time benefits from DeltaX's direct Parquet backfill; loading into heap tables and compressing afterwards would take longer, as the README notes
- TimescaleDB got more tuning than pg_deltax in ClickBench (timescaledb-tune, work_mem 1GB and chunk skipping, against stock settings plus work_mem 64MB), so configuration does not favour pg_deltax
- Against pg_ducklake on the same machine (ClickBench 2026-05-10), pg_deltax is about 1.44x faster hot but 1.38x slower cold, and pgpro_tam is also faster cold

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> These results are as of May 19th, 2026.
>
> — [github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97f…](https://github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97fe53/README.md)

> δx currently ranks lower than specialized analytical stores like ClickHouse and DuckDB, but it is the highest-ranking of all the systems that are storing the data in PostgreSQL.
>
> — [github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97f…](https://github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97fe53/README.md)

> δx offers a compression ratio of about 7× on this particular dataset.
>
> — [github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97f…](https://github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97fe53/README.md)

> so repeated filtered queries skip predicate evaluation and filter-only column decompression (2–4× faster warm on text `LIKE` filters).
>
> — [github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97f…](https://github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97fe53/README.md)

> It can be used as a pure open-source (Apache 2.0) alternative to TimescaleDB
>
> — [github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97f…](https://github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97fe53/README.md)

> Compressed partitions are read-only. Writes are rejected
>
> — [github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97f…](https://github.com/xataio/deltax/blob/33151a6be70e59de7df11c112dbc49524a97fe53/README.md)

> "system": "pg_deltax", "date": "2026-06-30", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/pg_deltax/results/20260630/c6a.4xlarge.json)

> "system": "TimescaleDB", "date": "2026-05-10", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/timescaledb/results/20260510/c6a.4xlarge.json)

> "system": "PostgreSQL", "date": "2026-09-21", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/postgresql/results/20260921/c6a.4xlarge.json)

> "system": "DuckDB", "date": "2026-11-10", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/duckdb/results/20261110/c6a.4xlarge.json)

> PGVERSION=${PGVERSION:-18}
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/pg_deltax/install)

> PGVERSION=${PGVERSION:-17}
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/timescaledb/install)

> ALTER TABLE hits SET (timescaledb.compress, timescaledb.compress_segmentby = '', timescaledb.compress_orderby = 'counterid, userid, eventtime')
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/timescaledb/load)

> DeltaX (δx) is an open-source (Apache 2.0) PostgreSQL extension offering compression and columnar storage for time-series data.
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/pg_deltax/README.md)

> All tests were originally run on AWS c6a.4xlarge EC2 VMs with 500 GB gp2 disks.
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/README.md)

</details>
