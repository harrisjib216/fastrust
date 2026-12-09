# PL/Rust (trusted Rust procedural language for PostgreSQL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `PostgreSQL` · 🟢 active

> A trusted procedural language that compiles CREATE FUNCTION bodies to native code with pgrx; AWS measured it 4.4x faster than PL/pgSQL on one numeric array function in 2023.

| | |
|---|---|
| **Beats** | PL/pgSQL, PostgreSQL's built-in procedural language (and PL/v8), for a CPU-bound stored function |
| **Claimed result** | PL/Rust README: functions are compiled "to achieve the absolute best performance". AWS on RDS for PostgreSQL (db.r6i.xlarge), normalizing every vector in a 100,000-row table of 768-dimension float8 arrays: PL/Rust "Execution Time: 3133.119 ms", PL/pgSQL "Execution Time: 13811.686 ms", PL/v8 "Execution Time: 53551.793 ms"; the summary table gives PL/Rust 3.13 s, PL/pgSQL 13.81 s (4.41x) and PL/v8 53.55 s (17.11x), and creating each PL/Rust function "took about 3 seconds to compile". That is about 41 ns per array element for PL/Rust and 180 ns for PL/pgSQL, including the table scan (derived from page data). |
| **Workload** | SELECT normalize_vector_<lang>(embedding) FROM vectors.embeddings under EXPLAIN ANALYZE, over 100,000 random 768-dimension float8[] vectors: compute the magnitude, then divide every element by it. The PL/pgSQL version uses two FOR loops with array subscripting; the PL/Rust version iterates over Vec<Option<f64>>. |
| **Metric** | query execution time |
| **Hardware** | Amazon RDS for PostgreSQL db.r6i.xlarge (4 vCPU, 32 GB) |
| **Toolchain** | PostgreSQL 15.2 or higher on RDS with plrust in shared_preload_libraries; PL/Rust and rustc versions not stated (PL/Rust 1.x, which now pins Rust 1.72.0) |
| **Measured** | 2023-05-23 |
| **Last commit** | 2026-02-27 |
| **Platforms** | PostgreSQL 13 to 16; trusted mode on x86-64 and AArch64 Linux, untrusted elsewhere; available on Amazon RDS for PostgreSQL |
| **Install** | On RDS add plrust to shared_preload_libraries and CREATE EXTENSION plrust; self-hosted, build plrust and its plrustc driver against the pinned Rust 1.72.0 toolchain, then CREATE FUNCTION ... LANGUAGE plrust |
| **Links** | [repository](https://github.com/tcdi/plrust) · [documentation](https://tcdi.github.io/plrust) · [benchmark](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/) |

## Verdict

The only published head-to-head is AWS's May 2023 RDS post: normalizing 100,000 768-dimension float8 arrays took 3.13 s in PL/Rust against 13.81 s in PL/pgSQL (4.41x) and 53.55 s in PL/v8. That is one single-run test the post itself calls directional, against a PL/pgSQL version written as element-by-element loops, and it says nothing about the README's "absolute best performance" or AWS's "comparable to writing code in C", which nobody has measured. PL/Rust is also pinned to Rust 1.72 and PostgreSQL 13 to 16.

**Why tier C:** Written by AWS to announce PL/Rust on RDS rather than by TCDI, PL/Rust's author, and it publishes all three functions, the data generator and the instance type; but it is a vendor announcement with one run per language, no PL/Rust or rustc version, and results it labels directional.

## Use it when

- A stored function does heavy arithmetic or string work row by row, where PL/pgSQL's per-statement interpretation dominates: AWS measured 4.4x on vector normalization
- You want native-code functions on RDS, where untrusted C extensions are not allowed

## Skip it when

- The function mostly runs SQL through SPI or can be written as a set-based SQL query: compiled code doesn't speed up the executor
- You need PostgreSQL 17 or newer, which PL/Rust doesn't support
- Functions change often: each CREATE FUNCTION runs rustc, about 3 seconds per function in AWS's test

## How it is fast

PL/pgSQL interprets each statement and evaluates every expression, including each x[i] * x[i], through PostgreSQL's executor; PL/Rust compiles the function body with rustc into a shared library at CREATE FUNCTION time, so the loop runs as native code with the arguments converted once into Rust values. Trust comes from a restricted compiler driver (plrustc) and lints, not from an interpreter sandbox.

## What it costs

- Every function is compiled with rustc at creation time, so the database server needs a Rust toolchain (on RDS, AWS provides it)
- Pinned to Rust 1.72.0 and PostgreSQL 13 to 16; trusted mode only on x86-64 and AArch64 Linux
- A restricted subset of Rust and crates is allowed in trusted mode

## Problems with the evidence

- One run per language on one RDS instance in 2023; the post says the results are directional
- The PL/pgSQL baseline is two element-by-element loops with subscript assignment; a set-based SQL version (unnest and array_agg) or a C function was not tested
- At about 41 ns per element, scan included, PL/Rust is far from native loop speed, which suggests detoasting and converting each array into Vec<Option<f64>> dominate; the claims of C-like performance are not measured
- No PL/Rust or rustc version is given for the test

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> The primary advantages of PL/Rust include writing natively-compiled functions to achieve the absolute best performance,
>
> — [github.com/tcdi/plrust/blob/5a73fa70987d47ac003008a3369a970b846b617…](https://github.com/tcdi/plrust/blob/5a73fa70987d47ac003008a3369a970b846b617e/README.md)

> channel = "1.72.0"
>
> — [github.com/tcdi/plrust/blob/5a73fa70987d47ac003008a3369a970b846b617…](https://github.com/tcdi/plrust/blob/5a73fa70987d47ac003008a3369a970b846b617e/rust-toolchain.toml)

> pg16 = ["pgrx/pg16", "pgrx-tests/pg16"]
>
> — [github.com/tcdi/plrust/blob/5a73fa70987d47ac003008a3369a970b846b617…](https://github.com/tcdi/plrust/blob/5a73fa70987d47ac003008a3369a970b846b617e/plrust/Cargo.toml)

> by Jonathan Katz on 23 MAY 2023
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> performance benefits that are comparable to writing code in C
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> The following query generates 100,000 random 768-dimensional vectors and inserts them into the vectors.embeddings table
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> Execution Time: 3133.119 ms
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> Execution Time: 13811.686 ms
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> Execution Time: 53551.793 ms
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> PL/Rust 3.13
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> PL/pgSQL 13.81 4.41x PL/v8 (JavaScript) 53.55 17.11x
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> Although this testing is directional, we can see that PL/Rust has performance benefits for performing many computations over other trusted procedural languages.
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> On a db.r6i.xlarge RDS for PostgreSQL instance, you may see results similar to the following:
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> this took about 3 seconds to compile
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

> FOR i IN 1..n LOOP u[i] := x[i] / mag; END LOOP;
>
> — [aws.amazon.com/blogs/database/build-high-performance-functions-in-r…](https://aws.amazon.com/blogs/database/build-high-performance-functions-in-rust-on-amazon-rds-for-postgresql/)

</details>
