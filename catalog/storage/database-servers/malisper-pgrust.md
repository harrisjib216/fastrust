# pgrust (PostgreSQL rewritten in Rust, with the Gravity engine and pgrcolumnar)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `AGPL-3.0` · 🟢 active

> PostgreSQL rewritten in Rust with a JIT-compiled vectorized engine and columnar tables; on ClickBench it beats ClickHouse 2.2x hot and 6.5x cold on a c6a.4xlarge.

| | |
|---|---|
| **Beats** | PostgreSQL 17 (ClickBench's postgresql entry, row store, no indexes) for its "faster than Postgres" claim, and ClickHouse for its "faster than ClickHouse" claim, both on ClickBench |
| **Claimed result** | Site: "Faster than Postgres. Faster than ClickHouse. One database.", "our smallest machine beats ClickHouse on its largest" on ClickBench, and "About 30% faster than Postgres on transactional workloads in our benchmarks". README: ClickBench queries "up to 1,600x faster than PostgreSQL" on c8g.4xlarge, cold, and a query engine that "runs analytical queries as much as 3x faster than ClickHouse"; the release post says v0.2 "edged out ClickHouse on ClickBench by 18.5%". ClickBench c6a.4xlarge, pgrust (2026-10-25) vs ClickHouse (2026-12-09): load 115 s vs 160 s, data 7404946302 vs 9037527910 bytes. By ClickBench's geometric mean of (10 ms + time) ratios over all 43 queries, pgrust is 2.18x faster hot and 6.53x faster cold, 2.73 vs 9.23 s summed hot and 32.02 vs 82.86 s summed cold, faster on 37 of 43 hot queries, and against DuckDB (2026-11-12) it is 6.6x faster hot and 4.0x cold (derived from page data). On c8g.metal-48xl pgrust is 1.62x faster hot (0.62 vs 1.44 s summed) and 8.8x faster cold than ClickHouse (derived from page data). pgrust on its smallest machine, c6a.2xlarge, against ClickHouse on c8g.metal-48xl: 5.35x faster cold but 1.39x slower hot, 4.60 vs 1.44 s summed (derived from page data). Against PostgreSQL (2026-09-21) on c8g.4xlarge: 1,693x faster by cold geometric mean (29.52 vs 12248.16 s summed), with single queries up to about 135,000x (derived from page data); on c6a.4xlarge 2.73 vs 11875.43 s summed hot (derived from page data). |
| **Workload** | ClickBench: the 100-million-row hits table loaded by one COPY from hits.parquet into an UNLOGGED pgrcolumnar table sorted by ClickHouse's sort key during the timed load, then ANALYZE; 43 SQL queries through psql with \timing, three runs each, the first after a server restart and page-cache drop. Ratios use ClickBench's (10 ms + time) per-query ratio and geometric mean; hot is the better of runs two and three. |
| **Metric** | query time (cold and hot), load time, data size |
| **Hardware** | AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB), c6a.2xlarge, c8g.4xlarge (Graviton4) and c8g.metal-48xl (192 vCPU Graviton4), 500 GB gp2 |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | pgrust v0.4-beta release tarball (PGO, fat LTO; the Zen 3 or Neoverse-V2 tuned build where the CPU matches); ClickHouse and DuckDB from their install scripts; PostgreSQL 17 from PGDG with shared_buffers at a quarter of RAM |
| **Measured** | 2026-10-25 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Linux x86-64 and AArch64 (glibc 2.34+), macOS 11+, Docker, and a WebAssembly build in the browser |
| **Install** | Download pgrust-0.4-beta-<platform>.tar.gz from pgrust.com/downloads, run bin/initdb and bin/postgres, and create tables USING pgrcolumnar for analytics |
| **Links** | [repository](https://github.com/malisper/pgrust) · [documentation](https://pgrust.com/blog/) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pgrust/results/20261025/c6a.4xlarge.json) |

## Verdict

ClickBench's own runs back both headlines. On a c6a.4xlarge, pgrust v0.4-beta with its columnar tables answered the 43 queries 2.2x faster hot and 6.5x faster cold than ClickHouse by geometric mean, faster on 37 of 43 hot queries, and loaded into a smaller table; on the 192-vCPU c8g.metal-48xl it was still 1.6x faster hot. Against ClickBench's PostgreSQL it is three orders of magnitude faster (1,693x by cold geometric mean on the c8g.4xlarge the README names). The "smallest machine beats ClickHouse on its largest" line holds for cold runs (5.4x) but not hot ones, where ClickHouse on a c8g.metal-48xl was 1.4x faster than pgrust on a c6a.2xlarge.

**Why tier B:** ClickBench's scripts are public, pin the v0.4-beta release tarball and record every machine and date, and the results are committed to ClickHouse's repository; but the pgrust entry and its settings were written for pgrust's own submission, and pgrust's pages give no benchmark of their own beyond pointing at ClickBench. The 30% transactional figure has no published test.

## Use it when

- You run dashboards and reports on Postgres and want columnar analytics in the same database and protocol: ClickBench puts it ahead of ClickHouse on the same machine
- You want to try a Postgres-compatible engine that passes PostgreSQL's regression suite, for analytics on a copy of your data

## Skip it when

- You need production stability now: v0.4-beta is a beta, with production readiness targeted for Q1 2027
- You depend on C extensions compiled for PostgreSQL, PL/Python or ON CONFLICT and MERGE on columnar tables, which pgrust does not support yet
- Your workload is transactional: the 30% claim has no published benchmark

## How it is fast

pgrust keeps PostgreSQL's wire protocol, SQL dialect and on-disk format but replaces the executor and adds a storage format. pgrcolumnar stores compressed, immutable column parts with dictionary encoding and zone maps, sorted by a declared key, so scans read a few columns and skip whole granules; Gravity, the v0.4 engine, is vectorized and push-based and JIT-compiles each plan to x86-64 or AArch64 code, on threads rather than processes, with work-stealing parallel query. A condition cache reuses filter results, including match counts, across statements over the same immutable parts. Against stock PostgreSQL, which reads every row of a 100 GB row-store table for most ClickBench queries, that is the difference between minutes and milliseconds.

## What it costs

- AGPL-3.0 licence
- Very new: compatibility is tested against PostgreSQL's suites but the engine is weeks old and a beta
- Columnar tables from v0.3 had to be dumped and restored to upgrade, and only UTF8 is supported as the server encoding

## Problems with the evidence

- Hot runs benefit from the condition cache, on by default in full mode, which keeps filter results and match counts across statements: many filtered counts return in 1 to 3 ms hot, so the hot geometric mean flatters repeated identical queries
- The ClickBench entry sorts the table by ClickHouse's sort key during the timed load and stores it UNLOGGED; the PostgreSQL baseline is a plain row-store table without indexes, so the 1,000x-scale gap is row store against column store, not old against new executor
- The README's "up to 1,600x" is described as a per-query maximum but matches the cold geometric mean (1,693x); single cold queries reach about 135,000x (derived from page data)
- The "smallest machine beats ClickHouse on its largest" line depends on the metric: it holds cold, not hot
- pgrust's results are from October 2026, ClickHouse's from December 2026; v0.4-beta is the version measured

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> Faster than Postgres. Faster than ClickHouse. One database.
>
> — [pgrust.com/](https://pgrust.com/)

> About 30% faster than Postgres on transactional workloads in our benchmarks.
>
> — [pgrust.com/](https://pgrust.com/)

> our smallest machine beats ClickHouse on its largest.
>
> — [pgrust.com/](https://pgrust.com/)

> Measured on `c8g.4xlarge` (AWS Graviton4), pgrust with pgrcolumnar, its builtin columnar layout, runs ClickBench's analytical queries up to 1,600x faster than PostgreSQL (per query, cold runs, against PostgreSQL's published results on the same instance type).
>
> — [github.com/malisper/pgrust/blob/df8a9bb44e98dc01f54e383affe3980aaae…](https://github.com/malisper/pgrust/blob/df8a9bb44e98dc01f54e383affe3980aaaef0d49/README.md)

> runs analytical queries as much as 3x faster than ClickHouse.
>
> — [github.com/malisper/pgrust/blob/df8a9bb44e98dc01f54e383affe3980aaae…](https://github.com/malisper/pgrust/blob/df8a9bb44e98dc01f54e383affe3980aaaef0d49/README.md)

> Filter results on columnar tables are reused   across statements over the same immutable data. `full` is the default   (also spelled `on`) and stores match counts too.
>
> — [github.com/malisper/pgrust/blob/df8a9bb44e98dc01f54e383affe3980aaae…](https://github.com/malisper/pgrust/blob/df8a9bb44e98dc01f54e383affe3980aaaef0d49/README.md)

> We're working with a few early design partners and are targeting production readiness in Q1 2027.
>
> — [github.com/malisper/pgrust/blob/df8a9bb44e98dc01f54e383affe3980aaae…](https://github.com/malisper/pgrust/blob/df8a9bb44e98dc01f54e383affe3980aaaef0d49/README.md)

> Every line is Rust, written to match the behavior of the C implementation.
>
> — [github.com/malisper/pgrust/blob/df8a9bb44e98dc01f54e383affe3980aaae…](https://github.com/malisper/pgrust/blob/df8a9bb44e98dc01f54e383affe3980aaaef0d49/README.md)

> In v0.2, our query engine edged out ClickHouse on ClickBench by 18.5%.
>
> — [pgrust.com/blog/pgrust-v0-4-beta/](https://pgrust.com/blog/pgrust-v0-4-beta/)

> "system": "pgrust", "date": "2026-10-25", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pgrust/results/20261025/c6a.4xlarge.json)

> "load_time": 115, "data_size": 7404946302,
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pgrust/results/20261025/c6a.4xlarge.json)

> "system": "pgrust", "date": "2026-10-25", "machine": "c8g.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pgrust/results/20261025/c8g.4xlarge.json)

> "system": "pgrust", "date": "2026-10-25", "machine": "c6a.2xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pgrust/results/20261025/c6a.2xlarge.json)

> "system": "pgrust", "date": "2026-10-25", "machine": "c8g.metal-48xl",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pgrust/results/20261025/c8g.metal-48xl.json)

> export PGRUST_RELEASE="${PGRUST_RELEASE:-0.4-beta}"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pgrust/env.sh)

> pgrust.condition_cache=full
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pgrust/install)

> - sorted_by: the table's declared sort order (ClickHouse's ORDER BY key); COPY sorts the rows by it as it --   writes, inside the timed load.
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pgrust/create.sql)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse/results/20261209/c6a.4xlarge.json)

> "load_time": 160, "data_size": 9037527910,
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse/results/20261209/c6a.4xlarge.json)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c8g.metal-48xl",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse/results/20261209/c8g.metal-48xl.json)

> "system": "DuckDB", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/results/20261112/c6a.4xlarge.json)

> "system": "PostgreSQL", "date": "2026-09-21", "machine": "c8g.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/postgresql/results/20260921/c8g.4xlarge.json)

> "system": "PostgreSQL", "date": "2026-09-21", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/postgresql/results/20260921/c6a.4xlarge.json)

> PGVERSION=${PGVERSION:-17}
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/postgresql/install)

</details>
