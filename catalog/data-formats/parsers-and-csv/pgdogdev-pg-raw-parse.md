# pg_raw_parse (PostgreSQL parser over libpg_query's C structs, against pg_query.rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> PgDog's PostgreSQL parser binding that skips libpg_query's Protobuf layer: 18x-59x faster parsing and 15x-18x faster deparsing than pg_query.rs, but normalization is only about 1.3x faster.

| | |
|---|---|
| **Beats** | pg_query.rs 6.1.1, the standard Rust binding to libpg_query, which passes the parse tree from C to Rust as Protobuf |
| **Claimed result** | pg_query.rs vs pg_raw_parse, SELECT ... WHERE id IN (n values): parse 10 nodes 20.415 µs vs 1.1200 µs (18.23×); 1,000 nodes 1.1002 ms vs 51.615 µs (21.32×); 10,000 nodes 32.179 ms vs 541.03 µs (59.48×). Deparse 15.06×-18.04×. Normalize 10 nodes 3.1349 µs vs 2.4581 µs (1.28×); 10,000 nodes 1.21× |
| **Workload** | parse, deparse and normalize of SELECT * FROM users WHERE id IN (...) with 10 to 10,000 constants |
| **Metric** | time per operation (Criterion) |
| **Hardware** | Apple M1 Max |
| **OS** | macOS |
| **Toolchain** | Criterion 0.8.2; pg_query 6.1.1; rustc version not stated |
| **Last commit** | 2026-10-12 |
| **Platforms** | Targets libpg_query builds for (Linux, macOS); needs a C toolchain |
| **Install** | pg_raw_parse = { git = "https://github.com/pgdogdev/pg_raw_parse" } (crates.io has only 0.1.0 from July 2026) |
| **Links** | [repository](https://github.com/pgdogdev/pg_raw_parse) · [documentation](https://docs.rs/pg_raw_parse) · [benchmark](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/README.md) |

## Verdict

In PgDog's Criterion benchmark on an M1 Max, parsing was 18.2x-59.5x faster than pg_query.rs, the gap growing with query size, and deparsing 15.1x-18.0x faster, because the AST is read in place from PostgreSQL's arena instead of being encoded and decoded as Protobuf. Normalization, which pg_query.rs already does in C without Protobuf, was only 1.21x-1.44x faster, and every size is the same SELECT with a longer IN list.

**Why tier C:** First-party Criterion benchmark with the harness in the repository and the machine named (Mac M1 Max), but no rustc version, a single query shape, and the 90% memory claim has no numbers in the README text.

## Use it when

- A proxy, router or linter parses or rewrites many PostgreSQL queries per second, especially long ones
- You need to traverse or build ASTs and deparse them without a Protobuf round trip

## Skip it when

- You only need normalize/fingerprint, which pg_query.rs already does in C
- You need a regularly published crates.io release; the project recommends a git dependency

## How it is fast

pg_query.rs serializes the C parse tree to Protobuf and decodes it again in Rust, allocating every node twice. pg_raw_parse generates Rust structs that are cast directly over the C structures in PostgreSQL's arena (memory context), so a parse makes few allocations and the tree is freed by dropping the arena; deparse reads the same tree.

## What it costs

- Replaced nodes stay in the arena until it is dropped, which can raise memory when mutating ASTs
- A different API from pg_query.rs, though similar

## Problems with the evidence

- All sizes are one query shape (an IN list of constants)
- The 20-60x headline is 18.23x at the smallest size
- The harness's normalize mode times pg_raw_parse on an already-parsed AST against pg_query.rs from SQL text (a normalize_str mode includes parsing); the README does not say which mode its normalize table used
- Wraps C code (libpg_query) behind unsafe casts; the README documents its memory-safety model

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> It's 20-60x faster than [`pg_query.rs`](https://docs.rs/pg_query/latest/pg_query/) and uses 90% less memory
>
> — [github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f0…](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/README.md)

> You can reproduce our benchmarks here. The following numbers are from my Mac M1 Max.
>
> — [github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f0…](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/README.md)

> |                 10 |     20.415 µs |      1.1200 µs |  18.23× |
>
> — [github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f0…](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/README.md)

> |              1,000 |     1.1002 ms |      51.615 µs |  21.32× |
>
> — [github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f0…](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/README.md)

> |             10,000 |     32.179 ms |      541.03 µs |  59.48× |
>
> — [github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f0…](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/README.md)

> |                   10 |     11.715 µs |      777.91 ns |  15.06× | |                 100 |     66.007 µs |      3.6580 µs |  18.04× |
>
> — [github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f0…](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/README.md)

> |                   10 |     3.1349 µs |      2.4581 µs |   1.28× |
>
> — [github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f0…](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/README.md)

> |             10,000 |     1.4547 ms |      1.1976 ms |   1.21× |
>
> — [github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f0…](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/README.md)

> `libpg_query` uses Protobuf to provide access to its API to non-C languages, e.g., Rust, Ruby, Python, etc. This makes it very slow at runtime because it requires (de)serialization and additional memory allocations to pass the AST data structure across the FFI boundary.
>
> — [github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f0…](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/README.md)

> pg_query = { version = "6.1.1", optional = true }
>
> — [github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f0…](https://github.com/pgdogdev/pg_raw_parse/blob/a4784fc603563d3db8e9f381347f039f39b1dd85/benchmarks/Cargo.toml)

</details>
