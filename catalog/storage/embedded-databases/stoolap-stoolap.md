# Stoolap (embedded SQL database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A pure-Rust embedded SQL database with MVCC and hybrid row/columnar storage; its own suite beats in-memory SQLite on 50 of 53 operations, the biggest wins coming from index shortcuts.

| | |
|---|---|
| **Beats** | SQLite through rusqlite 0.40.2 (bundled SQLite), opened in memory with the same schema and indexes; DuckDB through the duckdb crate 1.10501.0 also in the table |
| **Claimed result** | Microseconds per operation, Stoolap vs SQLite (DuckDB): SELECT by ID 0.06 vs 0.16 (69.70); Aggregation (GROUP BY) 46.06 vs 1126.52 (102.80); COUNT DISTINCT 0.20 vs 92.07 (190.66); Compare with subquery 2.55 vs 1273.44 (247.97); INNER JOIN 8.29 vs 12.07 (307.31); UPDATE by ID 0.52 vs 0.53 (70.94); INSERT single 0.67 vs 1.36 (122.53). Losses: CASE expression 4.55 vs 4.24, COALESCE + IS NOT NULL 2.78 vs 2.56, Multiple CTEs 14.89 vs 14.77, Derived table 348.66 vs DuckDB 223.94. Tally: 50 wins / 3 losses vs SQLite (94%), top win 499x |
| **Workload** | A users table of 10,000 rows in memory; each of 53 statements (point lookups, index and range scans, updates, deletes, inserts, joins, subqueries, window functions, DISTINCT, LIKE, CTEs) is prepared once and executed 500, 250 or 50 times, reporting the mean per execution. Stoolap is the best of 25 runs, SQLite and DuckDB the best of 10. |
| **Metric** | latency |
| **Hardware** | Apple Silicon (model not stated) |
| **OS** | macOS (implied by Apple Silicon; not stated) |
| **Toolchain** | cargo build --release with the crate's profile (lto = "thin", codegen-units = 1, panic = "abort", opt-level 3); rustc version not stated (MSRV 1.89) |
| **Measured** | 2026-11-17 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any platform Rust targets; also a CLI, a C FFI and a WebAssembly build for the browser playground |
| **Install** | cargo add stoolap |
| **Links** | [repository](https://github.com/stoolap/stoolap) · [documentation](https://docs.rs/stoolap) · [benchmark](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md) |

## Verdict

Stoolap beats SQLite on 50 of 53 operations in its own suite, by up to 499x, but every case is a prepared statement repeated hundreds of times over a 10,000-row in-memory table, and the largest wins come from shortcuts rather than faster execution: COUNT(DISTINCT age) in 0.20 us reads the distinct-key count of the age index instead of scanning. On the plain single-row paths the margin is small (UPDATE by ID 0.52 vs 0.53 us, INSERT 0.67 vs 1.36 us), and Stoolap was measured 2.5 months after the comparators with a different best-of rule.

**Why tier C:** First-party; the harness (examples/benchmark.rs and the compare crate) is in the repository and the release profile is in Cargo.toml, but the machine is only 'Apple Silicon', the rustc version isn't stated, and Stoolap and the comparators were run on different dates with different best-of counts.

## Use it when

- Embedded workloads in Rust that run many repeated or narrowing analytical queries over the same tables (dashboards, drill-downs)
- You want MVCC transactions, window functions, time-travel (AS OF) queries and vector search in one pure-Rust dependency
- Avoiding a C toolchain matters (no libsqlite3, no DuckDB C++ build)

## Skip it when

- You need SQLite's file format, tooling, ecosystem or decades of hardening
- Write-heavy OLTP where the result cache is constantly invalidated: single-row UPDATE and INSERT are within 2x of SQLite
- Large columnar scans on data bigger than memory, where DuckDB is the established choice

## How it is fast

Hot rows live in an in-memory MVCC arena and are sealed on checkpoint into immutable columnar volumes with LZ4 row groups, dictionaries and zone maps. Statements are planned once when prepared, joins and indexes are chosen at run time, Rayon runs scans and aggregations in parallel, and a semantic cache answers a query from a cached superset of its rows (a narrower range, a stricter AND, a subset IN list) without touching storage.

## What it costs

- A young engine (0.5.x) with its own SQL dialect and file format
- The semantic result cache trades memory for latency (64 entries per table by default) and is invalidated by any write to the table

## Problems with the evidence

- Several of the biggest wins use answers SQLite doesn't precompute: COUNT(DISTINCT col) on an indexed column is the index's distinct-key count, so the 460x on COUNT DISTINCT is not a scan-versus-scan comparison
- 10,000 rows in memory only; no persistence, no larger tables, no concurrency, and microsecond timings averaged over a few hundred executions
- Stoolap numbers are from 2026-11-17 (best of 25), SQLite and DuckDB from 2026-09-03 (best of 10); the compare crate now pins rusqlite 0.41 and duckdb 1.20000, not the versions in the table
- Machine given only as 'Apple Silicon'; first-party with no variance reported
- An independent hands-on test in a Better Stack guide (Stanley Ulili, updated March 2026; not a competitor; Stoolap's Node.js binding against better-sqlite3, in-memory tables, a single timed run each, hardware not stated) found Stoolap faster but far below the project's figures: about 4.12x on a grouped COUNT DISTINCT over 100,000 unindexed rows (6.47x at one million) against an advertised 138x, and about 1.5x on DISTINCT with ORDER BY against an advertised 14x.

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-10</summary>

> | Rows | 10,000 |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | Platform | Apple Silicon | | Sampling | best of 25 runs for Stoolap; best of 10 for SQLite and DuckDB | | Measured | Stoolap 2026-11-17, `main` at 253631c9; SQLite and DuckDB 2026-09-03 | | SQLite | rusqlite v0.40.2 | | DuckDB | duckdb v1.10501.0 |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> STOOLAP vs SQLite:    50 wins / 3 losses (94% win rate)
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | SELECT by ID | **0.06** | 0.16 | 69.70 | Stoolap |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | UPDATE by ID | **0.52** | 0.53 | 70.94 | Stoolap |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | INSERT single | **0.67** | 1.36 | 122.53 | Stoolap |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | Aggregation (GROUP BY) | **46.06** | 1126.52 | 102.80 | Stoolap |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | INNER JOIN | **8.29** | 12.07 | 307.31 | Stoolap |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | CASE expression | 4.55 | **4.24** | 180.82 | SQLite |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | COUNT DISTINCT | **0.20** | 92.07 | 190.66 | Stoolap |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | COALESCE + IS NOT NULL | 2.78 | **2.56** | 72.09 | SQLite |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | Multiple CTEs (2) | 14.89 | **14.77** | 265.89 | SQLite |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | Derived table (FROM sub) | 348.66 | 700.80 | **223.94** | DuckDB |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | Compare with subquery | **2.55** | 1273.44 | 247.97 | Stoolap |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> | Compare with subquery | 2.55 us | 1273.44 us | **499x** |
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/BENCHMARKS.md)

> let count_distinct_stmt = db.prepare("SELECT COUNT(DISTINCT age) FROM users").unwrap();
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/examples/benchmark.rs)

> const ROW_COUNT: usize = 10_000; const ITERATIONS: usize = 500; // Point queries
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/examples/benchmark.rs)

> Connection::open_in_memory().unwrap()
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/compare/src/bin/benchmark_sqlite.rs)

> /// Get the count of distinct non-null values from an indexed column.     /// Used for COUNT(DISTINCT col) optimization without cloning all values.
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/src/storage/traits/table.rs)

> db.execute("CREATE INDEX idx_users_age ON users(age)", ())
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/examples/benchmark.rs)

> Stoolap implements semantic query caching, an intelligent result caching system that can answer new queries by filtering cached results from previous queries.
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/docs/_docs/performance/semantic-cache.md)

> rusqlite = { version = "0.41", features = ["bundled"], optional = true }
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/compare/Cargo.toml)

> [profile.release] lto = "thin" codegen-units = 1 panic = "abort" opt-level = 3
>
> — [github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c275533…](https://github.com/stoolap/stoolap/blob/3644b27065d12388e8483e9941b9c27553379d60/Cargo.toml)

> Stanley Ulili Updated on March 2, 2026
>
> — [betterstack.com/community/guides/ai/stoolap-vs-sqlite/](https://betterstack.com/community/guides/ai/stoolap-vs-sqlite/)

> npm install @stoolap/node better-sqlite3
>
> — [betterstack.com/community/guides/ai/stoolap-vs-sqlite/](https://betterstack.com/community/guides/ai/stoolap-vs-sqlite/)

> This script sets up in-memory databases, seeds them with 100,000 rows of sales data, and then times a complex analytical query:
>
> — [betterstack.com/community/guides/ai/stoolap-vs-sqlite/](https://betterstack.com/community/guides/ai/stoolap-vs-sqlite/)

> In the test with 100,000 rows, Stoolap was about 4.12x faster than SQLite. This is a solid improvement but a far cry from the advertised 138x.
>
> — [betterstack.com/community/guides/ai/stoolap-vs-sqlite/](https://betterstack.com/community/guides/ai/stoolap-vs-sqlite/)

> With a larger dataset, Stoolap's advantage grew to about 6.47x faster.
>
> — [betterstack.com/community/guides/ai/stoolap-vs-sqlite/](https://betterstack.com/community/guides/ai/stoolap-vs-sqlite/)

> In this test, Stoolap was still faster, but by a much smaller margin of about 1.5x. This is again less than the advertised 14x
>
> — [betterstack.com/community/guides/ai/stoolap-vs-sqlite/](https://betterstack.com/community/guides/ai/stoolap-vs-sqlite/)

</details>
