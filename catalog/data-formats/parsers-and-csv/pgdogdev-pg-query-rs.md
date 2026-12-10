# pg_query.rs, PgDog fork (parse_raw / deparse_raw)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust and C (libpg_query)` · `MIT` · 🟢 active

> Fork of pg_query.rs that converts PostgreSQL parse trees between C and Rust structs directly instead of through Protobuf; reported 5x faster parsing and 10x faster deparsing in an unspecified build.

| | |
|---|---|
| **Beats** | Upstream pg_query.rs parse and deparse, which pass the PostgreSQL AST between libpg_query (C) and Rust as Protobuf decoded with Prost |
| **Claimed result** | Queries per second: pg_query::parse (Protobuf) 613 vs parse_raw 3357 (5.45x faster); deparse (Protobuf) 759 vs deparse_raw 7319 (9.64x faster). Headline: "a 5x improvement in parsing queries, and a 10x improvement in deparsing"; 25% better pgbench results in PgDog after switching parse, deparse, fingerprint and scan |
| **Workload** | Repeatedly parsing and deparsing one large SQL statement (recursive CTEs, joins, subqueries, window functions) for about 2 seconds each |
| **Metric** | throughput (queries per second) |
| **Toolchain** | cargo test benchmark functions (build profile not stated) |
| **Measured** | 2026-01-22 |
| **Last commit** | 2026-06-12 |
| **Platforms** | Wherever libpg_query builds (Linux, macOS) |
| **Install** | pg_query = { git = "https://github.com/pgdogdev/pg_query.rs" } (the fork is not on crates.io) |
| **Links** | [repository](https://github.com/pgdogdev/pg_query.rs) · [documentation](https://pgdog.dev/blog/replace-protobuf-with-rust) · [benchmark](https://pgdog.dev/blog/replace-protobuf-with-rust) |

## Verdict

PgDog reports 5.45x more parses and 9.64x more deparses per second by reading libpg_query's C structs directly, and a 25% gain in their pgbench runs. But the numbers come from #[test] functions timed with Instant on one complex query, the post does not say they ran with --release, and 613 parses per second (1.6 ms for one query) suggests an unoptimized build, where Prost decoding is disproportionately slow; no hardware is given.

**Why tier C:** First-party; the timing code is public (tests/raw_parse_tests.rs) but is a #[test] loop over a single query, with no build profile, hardware or rustc version stated.

## Use it when

- A Postgres proxy or tool parses or deparses SQL on the hot path (PgDog parses every query for sharding)
- You need the same protobuf::ParseResult types as pg_query but less CPU per query

## Skip it when

- You parse SQL rarely, or can cache parse trees for prepared statements, as PgDog first did
- You want a crates.io release and upstream support; the fork is consumed by git dependency and lags upstream's versions (upstream is at 18.x, the fork at 6.1.1)

## How it is fast

Upstream pg_query asks libpg_query to serialize the parse tree to Protobuf and decodes it with Prost; the fork uses bindgen-generated C structs and about 6,000 lines of recursive converters to build the same Prost types straight from the C tree, skipping serialization and decoding.

## What it costs

- Thousands of lines of unsafe C-to-Rust conversion code to maintain against each libpg_query release
- A fork rather than upstream pg_query.rs

## Problems with the evidence

- The benchmark is a #[test] that times one query with Instant; cargo test builds without optimizations unless --release is passed, and the post does not say which was used
- No hardware, OS or rustc version is given
- The converter code was largely generated with an LLM and checked by comparing parse_raw against parse output in tests
- An independent 2026 benchmark by the competing pgtk-sql parser (AMD EPYC 7763, rustc 1.99.0, pg_query 18.1.0, all 43,122 statements of PostgreSQL's regression corpus) does not run the fork's parse_raw, but it shows the overhead the fork removes: upstream pg_query::parse took 415.06 ms against 73.04 ms for libpg_query's raw parser alone with no tree returned, so Protobuf encoding and decoding was about 82% of parse time and a protobuf-free parse_raw could be at most about 5.7x faster, consistent with PgDog's 5.45x (derived from page data).

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> This resulted in a 5x improvement in parsing queries, and a 10x improvement in deparsing (Postgres AST to SQL string conversion).
>
> — [pgdog.dev/blog/replace-protobuf-with-rust](https://pgdog.dev/blog/replace-protobuf-with-rust)

> pg_query::parse (Protobuf) 613 pg_query::parse_raw (Direct C to Rust) 3357 (5.45x faster) pg_query::deparse (Protobuf) 759 pg_query::deparse_raw (Direct Rust to C) 7319 (9.64x faster)
>
> — [pgdog.dev/blog/replace-protobuf-with-rust](https://pgdog.dev/blog/replace-protobuf-with-rust)

> You can reproduce these by cloning our fork and running the benchmark tests
>
> — [pgdog.dev/blog/replace-protobuf-with-rust](https://pgdog.dev/blog/replace-protobuf-with-rust)

> We made the switch for parse, deparse (used in our new query rewrite engine, which we’ll talk about in another post), fingerprint and scan. These four methods are heavily used in PgDog to make sharding work, and we immediately saw a 25% improvement in pgbench benchmarks
>
> — [pgdog.dev/blog/replace-protobuf-with-rust](https://pgdog.dev/blog/replace-protobuf-with-rust)

> fn benchmark_parse_raw_vs_parse() {     // Complex query with multiple features: CTEs, JOINs, subqueries, window functions, etc.
>
> — [github.com/pgdogdev/pg_query.rs/blob/97019d0c13ad0b888fe91ee5bed544…](https://github.com/pgdogdev/pg_query.rs/blob/97019d0c13ad0b888fe91ee5bed5448b5f409cdd/tests/raw_parse_tests.rs)

> let target_duration = Duration::from_secs(2);
>
> — [github.com/pgdogdev/pg_query.rs/blob/97019d0c13ad0b888fe91ee5bed544…](https://github.com/pgdogdev/pg_query.rs/blob/97019d0c13ad0b888fe91ee5bed5448b5f409cdd/tests/raw_parse_tests.rs)

> - **Machine:** AMD EPYC 7763 64-Core Processor, 4 cores, Ubuntu 26.04.1 LTS
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/report.md)

> - **Rust:** `rustc 1.99.0 (b940084d7 2026-09-28)`
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/report.md)

> | pg_query.rs | 100% | 415.06 ms | 413.99–416.26 ms (±0.3%) | 412.72–430.85 ms | 8.6 MiB/s | 2.35× |
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/report.md)

> | pg_query.rs (raw parse) | 100% | 73.04 ms | 72.88–73.14 ms (±0.2%) | 72.66–73.85 ms | 48.8 MiB/s | 0.41× |
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/report.md)

> - **pg_query.rs**: `pg_query::parse`: the raw parser, the protobuf encoding in C and the decoding into Rust structs
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/report.md)

> - **pg_query.rs (raw parse)**: `pg_query::split_with_parser`: the raw parser alone, no tree comes back
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/report.md)

> most of its time is the protobuf encoding and decoding, which the raw-parse row leaves out.
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/report.md)

</details>
