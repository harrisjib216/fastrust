# ParadeDB pg_search (BM25 full-text search extension for PostgreSQL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (a pgrx extension built on Tantivy)` · `AGPL-3.0` · 🟢 active

> Tantivy-based BM25 index inside Postgres; Neon measured 1.4x to 1,100x (median ~17x) faster queries than tuned GIN full-text search on 10M rows.

| | |
|---|---|
| **Beats** | PostgreSQL's built-in full-text search (to_tsvector/to_tsquery with GIN indexes, plus B-tree indexes on the filter columns) on the same table |
| **Claimed result** | 10 million log rows on Neon (autoscaling up to 8 vCPU, 32 GB): COUNT of 'team' matches 770 vs 22,214 ms; two-field match with severity < 3 29 vs 31,890 ms; ranked top 10 81 vs 38,797 ms; GROUP BY country 7386 vs 21,757 ms; match ordered by timestamp 61 vs 83 ms; index build 1.63 vs 2.60 min, index size 647 vs 176 MB. Headline 'up to 1,000x faster'; median about 17x across the twelve queries (derived from page data) |
| **Workload** | Twelve queries over a 10-million-row log table (message, country, severity, timestamp, JSONB metadata): counts, snippet highlighting, group-bys, ranked top-N, distinct counts and text search combined with numeric, timestamp and JSON filters; pg_search uses one covering BM25 index, Postgres uses GIN indexes on message and country plus B-tree indexes. |
| **Metric** | average query time over three runs, and index build time and size |
| **Hardware** | Neon serverless compute, autoscaling to at most 8 CU (8 vCPU, 32 GB RAM) |
| **Toolchain** | PostgreSQL on Neon with maintenance_work_mem = 8GB and up to 8 parallel workers per gather |
| **Measured** | 2025-03-18 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux PostgreSQL servers; ParadeDB Docker images; Neon and other hosts that ship the extension |
| **Install** | CREATE EXTENSION pg_search after installing the package or using the ParadeDB image |
| **Links** | [repository](https://github.com/paradedb/paradedb) · [documentation](https://docs.paradedb.com/) · [benchmark](https://neon.com/blog/pgsearch-on-neon) |

## Verdict

Neon's 10-million-row run does show pg_search ahead on every one of twelve queries, but 'up to 1,000x' is the single best case (29 ms vs 31,890 ms for a two-field text match plus a numeric filter). Across the twelve queries the speed-up runs from about 1.4x to 1,100x with a median near 17x; COUNT and GROUP BY queries gain 3-29x, and selective filtered lookups only 1.4-2.2x. The BM25 index is also 3.7x larger than the message GIN index.

**Why tier C:** Published by Neon, which offers pg_search as a product, using ParadeDB's own benchmark suite; queries, Postgres settings and per-query averages of three runs are listed, but the database runs on autoscaling serverless compute with no fixed hardware.

## Use it when

- Search-heavy Postgres workloads that rank results or combine text matches with filters and aggregates
- You want Elasticsearch-style BM25 relevance without running a separate search cluster

## Skip it when

- Simple, selective text predicates already served well by a GIN index (1.4-2.2x here)
- AGPL licensing or extension installation is not allowed on your Postgres host

## How it is fast

It stores a Tantivy inverted index as a Postgres index access method, covering several columns at once, so text matching, filters, ranking and aggregates are answered from one index scan instead of a GIN lookup followed by heap rechecks, ts_rank over every match and separate filtering.

## What it costs

- The BM25 index (647 MB) was 3.7x the size of the message GIN index (176 MB), though it covers six columns
- Query syntax (@@@ and paradedb functions) differs from standard tsvector SQL

## Problems with the evidence

- Neon sells pg_search, and the suite is ParadeDB's own
- The 1,000x is one query; others gained far less
- Serverless autoscaling compute: the machine was not fixed between runs

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> pg_search delivered consistently faster search queries: up to 1,000x faster.
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> Dataset 10 million rows of log-like data.
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> Autoscaling enabled in Neon with a max. limit of 8 CU (8 vCPU, 32 GB RAM).
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> GIN index on message (for full-text search) GIN index on country (for text-based filtering) B-tree indexes on severity , timestamp , and metadata->>'value'
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> Postgres GIN 2.60 176 pg_search BM25 1.63 647
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> SELECT COUNT(*) FROM benchmark_logs WHERE message @@@ 'team' 770 SELECT COUNT(*) FROM benchmark_logs WHERE to_tsvector('english', message) @@ to_tsquery('english', 'team') 22,214
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> SELECT country, COUNT(*) FROM benchmark_logs WHERE message @@@ 'research' GROUP BY country ORDER BY country 7386 SELECT country, COUNT(*) FROM benchmark_logs WHERE to_tsvector('english', message) @@ to_tsquery('english', 'research') GROUP BY country ORDER BY country 21,757
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> ORDER BY paradedb.score(id) LIMIT 10 81 SELECT *, ts_rank(to_tsvector('english', message), to_tsquery('english', 'research')) AS rank FROM benchmark_logs WHERE to_tsvector('english', message) @@ to_tsquery('english', 'research') ORDER BY rank DESC LIMIT 10 38,797
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> SELECT * FROM benchmark_logs WHERE message @@@ 'research' AND country @@@ 'Canada' ORDER BY timestamp LIMIT 10 61 SELECT * FROM benchmark_logs WHERE to_tsvector('english', message) @@ to_tsquery('english', 'research') AND to_tsvector('english', country) @@ to_tsquery('english', 'Canada') ORDER BY timestamp LIMIT 10 83
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> SELECT * FROM benchmark_logs WHERE message @@@ 'research' AND country @@@ 'Canada' AND severity < 3 LIMIT 10 29 SELECT * FROM benchmark_logs WHERE to_tsvector('english', message) @@ to_tsquery('english', 'research') AND to_tsvector('english', country) @@ to_tsquery('english', 'Canada') AND severity < 3 LIMIT 10 31,890
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> It shows the average search time across the three runs for both pg_search and the native Postgres instance
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

> Mar 18, 2025
>
> — [neon.com/blog/pgsearch-on-neon](https://neon.com/blog/pgsearch-on-neon)

</details>
