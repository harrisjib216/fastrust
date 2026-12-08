# Clorinde (SQL-first code generator for tokio-postgres)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [SQL drivers and ORMs](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Generates typed Rust from SQL files on top of tokio-postgres; matches hand-written tokio-postgres and loads rows 2x to 2.7x faster than sqlx.

| | |
|---|---|
| **Beats** | Hand-written tokio-postgres and postgres code (the claim), and sqlx 0.8 query_as with FromRow and Diesel 2.2 on PostgreSQL |
| **Claimed result** | Trivial select, Criterion mean: 1 row 19.149 µs vs 19.401 µs hand-written tokio-postgres, 46.707 µs sqlx (2.44x faster) and 13.637 µs Diesel (Diesel 1.40x faster); 10000 rows 1.2704 ms vs 1.2231 ms tokio-postgres, 3.4619 ms sqlx (2.73x) and 1.4452 ms Diesel (1.14x). Sync Clorinde 10000 rows 3.1465 ms vs 3.3339 ms postgres. Join query, 10000 rows: 2.2283 ms vs 2.0240 ms tokio-postgres and 4.5559 ms sqlx (2.04x) (ratios derived from page data). |
| **Workload** | Clorinde's port of the Diesel benchmark suite against a local PostgreSQL 17.2: SELECT * FROM users returning 1 to 10,000 rows, and a users LEFT JOIN posts query, mapped into structs; also inserts and association loading. |
| **Metric** | latency |
| **Hardware** | AMD Ryzen 7 9800X3D, 64 GB DDR5-6400 |
| **OS** | EndeavourOS, PostgreSQL 17.2 on localhost |
| **Toolchain** | rustc 1.86.0, cargo bench (Criterion) |
| **Measured** | 2025-06-20 |
| **Last commit** | 2026-05-21 |
| **Platforms** | Any platform tokio-postgres supports; code generation needs a PostgreSQL instance (or a container) at build time |
| **Install** | cargo install clorinde (CLI that generates a crate from your .sql files) |
| **Links** | [repository](https://github.com/halcyonnouveau/clorinde) · [documentation](https://docs.rs/clorinde) · [benchmark](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md) |

## Verdict

The claim is parity with hand-written rust-postgres, and the suite shows it: async Clorinde matches tokio-postgres on one row and is 4% to 10% behind it on 10,000 rows. Because it generates tokio-postgres code, it also loads 2.0x to 2.7x faster than sqlx's runtime query_as, though Diesel is faster on single rows.

**Why tier A:** Benchmark code is in the repository (adapted from Diesel's suite), Rust and PostgreSQL versions, CPU, RAM and OS are stated, and the full Criterion report is published; first-party.

## Use it when

- You write SQL by hand and want typed, checked Rust functions without paying for an ORM layer
- Result sets of hundreds to thousands of rows, where tokio-postgres-based code beat sqlx by 2x or more

## Skip it when

- Single-row queries dominate and you can use Diesel: it was 1.4x faster on one row in this suite
- You need a database other than PostgreSQL
- Your build cannot reach a PostgreSQL instance to generate code

## How it is fast

Queries are prepared against a real database at generation time, and Clorinde emits plain Rust that calls tokio-postgres (or postgres) with the right types and row mappers, so at run time there is no query builder, macro expansion or dynamic decoding beyond what hand-written tokio-postgres does.

## What it costs

- Generated code must be regenerated when queries or the schema change
- PostgreSQL only

## Problems with the evidence

- First-party run on one local machine; the README warns results may not reflect production, where network round trips dominate
- The speed is tokio-postgres's: Clorinde adds little on top, so the sqlx gap is the existing tokio-postgres versus sqlx gap
- Harnesses disagree on single rows: in Diesel's nightly suite sqlx's query_as! macro (34.32 us) beat tokio-postgres (53.45 us) on one row, while here sqlx's runtime query_as was 2.4x slower than tokio-postgres
- Measured with Clorinde 1.0.0 in June 2025; the current release is 2.0.0
- Cornucopia, the project Clorinde forked from, links this same set of results

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> - **Fast** - Performance close to hand-written `rust-postgres` code.
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/README.md)

> Mean 18.997 µs 19.149 µs 19.307 µs
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/clorinde_async/1/report/index.html)

> Mean 19.215 µs 19.401 µs 19.597 µs
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/tokio_postgres/1/report/index.html)

> Mean 46.304 µs 46.707 µs 47.297 µs
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/sqlx/1/report/index.html)

> Mean 13.508 µs 13.637 µs 13.783 µs
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/diesel/1/report/index.html)

> Mean 1.2636 ms 1.2704 ms 1.2785 ms
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/clorinde_async/10000/report/index.html)

> Mean 1.2171 ms 1.2231 ms 1.2297 ms
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/tokio_postgres/10000/report/index.html)

> Mean 3.3779 ms 3.4619 ms 3.5719 ms
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/sqlx/10000/report/index.html)

> Mean 1.4376 ms 1.4452 ms 1.4531 ms
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/diesel/10000/report/index.html)

> Mean 3.1341 ms 3.1465 ms 3.1589 ms
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/clorinde/10000/report/index.html)

> Mean 3.3295 ms 3.3339 ms 3.3383 ms
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/postgres/10000/report/index.html)

> Mean 2.2211 ms 2.2283 ms 2.2358 ms
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_medium_complex_query/clorinde_async/10000/report/index.html)

> Mean 2.0125 ms 2.0240 ms 2.0359 ms
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_medium_complex_query/tokio_postgres/10000/report/index.html)

> Mean 4.5115 ms 4.5559 ms 4.6336 ms
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_medium_complex_query/sqlx/10000/report/index.html)

> bench_trivial_query/clorinde_async/10000
>
> — [github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d42588…](https://github.com/beanpuppy/clorinde-benches/blob/977e18d49bd4cbed78d425884e70f4251ed62cde/2025-06-20/bench_trivial_query/clorinde_async/10000/report/index.html)

> These results are from benchmarks run locally on `2025-06-20` and may not reflect production environment performance.
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md)

> - CPU: AMD Ryzen 7 9800X3D
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md)

> - RAM: 64GB DDR5-6400
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md)

> - OS: EndeavourOS
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md)

> - Rust: 1.86.0
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md)

> - PostgreSQL: 17.2
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md)

> - tokio-postgres: 0.7.12
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md)

> - diesel: 2.2.10
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md)

> - sqlx: 0.8.6
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md)

> - clorinde: 1.0.0
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/README.md)

> query_as::<_, User>("SELECT id, name, hair_color FROM users")
>
> — [github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03f…](https://github.com/halcyonnouveau/clorinde/blob/c8fb3cc12352a42f59309f8f03fb199bef5fbadb/benches/execution/sqlx_benches.rs)

</details>
