# ScramDB (PostgreSQL-compatible HTAP database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · No open-source license · `Rust (closed source; per the tags on its ClickBench entry)` · 🟢 active

> Closed-source, PostgreSQL-compatible HTAP database; on ClickBench it is 390x faster than stock PostgreSQL and ahead of distributed rivals, but level with DuckDB.

| | |
|---|---|
| **Beats** | PostgreSQL on ClickBench's analytical queries (ScramDB's 377x headline), and the distributed transactional databases it ranks itself against there: SingleStore, CrateDB, Citus, TiDB, CockroachDB and YugabyteDB |
| **Claimed result** | Site: "31.6 s on a 16 vCPU machine, 377× faster than PostgreSQL", "99 GiB on PostgreSQL versus 16 GiB here", and "No distributed HTAP database is faster", with SingleStore (tuned) next at 4.03x ScramDB's relative time; rival figures are those systems' own published ClickBench results. ClickBench c6a.4xlarge, ScramDB build c664e19 (2026-09-06): load 732 s, data 16089800584 bytes. Its 30.48 s summed hot against 11875.43 s for PostgreSQL (2026-09-21, 106489690554 bytes) is 390x, or 1153x hot and 133x cold by ClickBench's geometric mean of (10 ms + time) ratios, and the 377x is 11895.86 s from the March 2025 PostgreSQL run over ScramDB's 31.56 s (derived from page data). Against PostgreSQL with indexes (2025-03-10) it is 12.1x faster hot and 3.7x cold; against SingleStore (tuned, 2022) 2.40x faster hot over the 38 queries both answer, CrateDB 5.1x, TiDB 363x, CockroachDB 1013x (derived from page data). Against analytical engines: 1.69x faster hot than StarRocks, 1.84x than Doris and level with Databend, but 1.04x slower hot and 2.56x slower cold than DuckDB (2026-11-12) and 3.14x slower hot than ClickHouse (2026-12-09) (derived from page data). On a 4-vCPU c6a.xlarge it answered 38 of 43 queries and was 76x slower hot than ClickHouse (derived from page data). |
| **Workload** | ClickBench: the 100-million-row hits table loaded into ScramDB (columnar, PostgreSQL wire protocol) on a single node in stock configuration, then 43 SQL queries through psql, three runs each, the first after a restart and page-cache drop; hot is the better of runs two and three. Rivals' numbers are their own ClickBench submissions on the same instance type. |
| **Metric** | query time (cold and hot), load time, data size |
| **Hardware** | AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB, 500 GB gp2); also c6a.metal and smaller c6a instances |
| **OS** | Ubuntu 24.04 (ClickBench) |
| **Toolchain** | ScramDB build c664e19 from the official installer, SHA256-verified, GPU off; PostgreSQL 17 from PGDG with shared_buffers at a quarter of RAM |
| **Measured** | 2026-09-06 |
| **Platforms** | Linux x86-64 and AArch64 single static binary; a cloud service in private beta |
| **Install** | curl -fsSL https://scramdb.com/install \| bash, then connect with psql on port 5432 |
| **Links** | [documentation](https://scramdb.com/docs/getting-started) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/scramdb/results/20260906/c6a.4xlarge.json) |

## Verdict

ScramDB's 377x is its 31.6 s against the summed hot time of ClickBench's March 2025 PostgreSQL run, and ClickBench's own run of the pinned build reproduces it: 30.48 s against 11,875 s for the current PostgreSQL run on the same c6a.4xlarge, in a sixth of the disk space. Its "#1 distributed HTAP" ranking also holds on ClickBench: 2.4x faster hot than tuned SingleStore and 5x faster than CrateDB over the queries both answer. The baseline is weak, though: PostgreSQL without indexes reading a 106 GB row store; indexed PostgreSQL is only 12x slower, DuckDB is level hot and 2.6x faster cold, and ClickHouse is 3.1x faster hot.

**Why tier B:** ClickBench's scripts pin a SHA256-verified ScramDB build and its results are committed to ClickHouse's repository with machines and dates, but the ScramDB entry was submitted by ScramDB and the product is closed. ScramDB's own pages restate leaderboard ratios without per-query data.

## Use it when

- You want analytical queries on transactional data through the PostgreSQL protocol and are comparing against PostgreSQL or distributed SQL databases, where ClickBench puts it far ahead
- You can run it on machines with at least 16 GB of RAM, the size its installer asks for

## Skip it when

- You need open source or a published codebase: ScramDB is closed and in private preview
- You only need analytics: DuckDB was level hot and 2.6x faster cold, and ClickHouse 3.1x faster hot, on the same machine
- Your machine is small: with 8 GB of RAM it failed five queries and was 76x slower hot than ClickHouse

## How it is fast

ScramDB stores tables in compressed columnar form and JIT-compiles queries to native machine code behind the PostgreSQL wire protocol, so analytical queries read only the columns they need from a sixth of the bytes PostgreSQL's row store occupies. Against PostgreSQL without indexes, which reads every row of a 100 GB table for most ClickBench queries, that is the whole difference; against other columnar engines it has no structural advantage, which is why DuckDB and ClickHouse match or beat it.

## What it costs

- Proprietary, with a free community edition and a cloud beta
- Loading the hits table took 732 s against ClickHouse's 160 s on the same machine

## Problems with the evidence

- The 377x baseline is ClickBench's PostgreSQL entry: a plain row-store table without indexes; PostgreSQL with indexes is 12x slower than ScramDB, not 377x
- The 377x divides by a March 2025 PostgreSQL run that ClickBench tags no-cold; the September 2026 run gives 390x by summed hot time (derived from page data)
- "Distributed HTAP" is ScramDB's own category and the SingleStore result it is ranked against is from 2022 and skipped five queries; ScramDB's own run was a single node
- The ClickBench entry was submitted by ScramDB; the product's source is not public

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> 31.6 s on a 16 vCPU machine, 377× faster than PostgreSQL.
>
> — [scramdb.com/comparison](https://scramdb.com/comparison)

> 99 GiB on PostgreSQL versus 16 GiB here.
>
> — [scramdb.com/comparison](https://scramdb.com/comparison)

> No distributed HTAP database is faster.
>
> — [scramdb.com/benchmarks](https://scramdb.com/benchmarks)

> Rival figures are those systems’ own published results.
>
> — [scramdb.com/benchmarks](https://scramdb.com/benchmarks)

> JIT-compiled to native code, programmable, with database branching and PITR out of the box. Postgres compatible.
>
> — [scramdb.com/](https://scramdb.com/)

> "proprietary": "yes",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/scramdb/template.json)

> "Rust",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/scramdb/template.json)

> VERSION="${SCRAMDB_VERSION:-c664e19}"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/scramdb/install)

> "system": "ScramDB"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/scramdb/results/20260906/c6a.4xlarge.json)

> "date": "2026-09-06"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/scramdb/results/20260906/c6a.4xlarge.json)

> "load_time": 732
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/scramdb/results/20260906/c6a.4xlarge.json)

> "data_size": 16089800584
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/scramdb/results/20260906/c6a.4xlarge.json)

> "system": "PostgreSQL", "date": "2026-09-21", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/postgresql/results/20260921/c6a.4xlarge.json)

> "data_size": 106489690554,
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/postgresql/results/20260921/c6a.4xlarge.json)

> "date": "2025-03-10"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/postgresql/results/20250310/c6a.4xlarge.json)

> "date": "2025-03-10"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/postgresql-indexed/results/20250310/c6a.4xlarge.json)

> Some queries did not run due to memory limits
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/singlestore/results/20220701/c6a.4xlarge.json)

> "system": "DuckDB", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/results/20261112/c6a.4xlarge.json)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse/results/20261209/c6a.4xlarge.json)

> "machine": "c6a.xlarge"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/scramdb/results/20260906/c6a.xlarge.json)

</details>
