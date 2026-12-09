# pgtk-sql (pure-Rust PostgreSQL parser, against sqlparser-rs and pg_query.rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust PostgreSQL parser matching PostgreSQL's grammar on 43,474 regression statements; 1.8x faster than sqlparser-rs, 2.35x faster than pg_query.rs's Protobuf AST, half PostgreSQL's C speed.

| | |
|---|---|
| **Beats** | sqlparser-rs 0.64.0 (the common pure-Rust SQL parser) and pg_query.rs 18.1.0 (libpg_query with its Protobuf AST), with PostgreSQL 18.6's own C parser as a reference |
| **Claimed result** | Median time per pass over 43,122 statements (3.56 MiB): pgtk-sql 176.90 ms (20.1 MiB/s); pg_query.rs 415.06 ms (2.35×); PostgreSQL 18.6 84.19 ms (0.48×); pg_query.rs raw parse 73.04 ms (0.41×). Head to head on 39,587 statements: pgtk-sql 160.87 ms vs sqlparser-rs 291.43 ms (1.81×) |
| **Workload** | Parsing the frozen PostgreSQL 17.9 regression corpus (src/test/regress/sql), one statement per call |
| **Metric** | median time per pass over the corpus (31 rounds after a warm-up) and MiB/s |
| **Hardware** | GitHub Actions runner, AMD EPYC 7763 (4 cores) |
| **OS** | Ubuntu 26.04.1 LTS |
| **Toolchain** | rustc 1.99.0; pgtk-sql 0.4.0 targeting pg18; pg_query 18.1.0; sqlparser 0.64.0 |
| **Measured** | 2026-12-07 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; no C toolchain needed |
| **Install** | cargo add pgtk-sql |
| **Links** | [repository](https://github.com/freshtonic/pgtk) · [documentation](https://docs.rs/pgtk-sql) · [benchmark](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/index.html) |

## Verdict

On PostgreSQL's whole regression corpus (43,122 accepted statements) on a CI runner, pgtk-sql parsed 1.81x faster than sqlparser-rs on the 91.8% both accept and 2.35x faster than pg_query.rs's Protobuf parse, while matching PostgreSQL's raw parser on every statement. It is not the fastest option: PostgreSQL's C parser (0.48x the time) and pg_query.rs's raw parse without Protobuf (0.41x) were about twice as fast. The report shows this plainly.

**Why tier A:** First-party but published per release from a public harness, with rustc version, library versions, commit, machine, 31 timed rounds with spreads, and an acceptance check against PostgreSQL before timing.

## Use it when

- You need PostgreSQL-exact parsing in Rust without linking C (WebAssembly, static builds)
- You currently use sqlparser-rs for PostgreSQL and hit statements it rejects (8.2% of the regression corpus)

## Skip it when

- Raw parse speed is what matters and C is acceptable: pg_query.rs's raw parse was 2.4x faster
- You need other SQL dialects

## How it is fast

The Rust AST types are the grammar: the recursa crate generates a lexer and a table-driven LR parser from them at build time, and the parser builds a Rust AST in an arena directly, avoiding pg_query.rs's step of serialising the C parse tree to Protobuf and decoding it again; sqlparser-rs is a hand-written recursive-descent parser covering many dialects.

## What it costs

- Slow first build: the build script generates the grammar (a build-override profile makes it about 8 times faster)
- Young project (0.4.0)

## Problems with the evidence

- Shared CI runner; the report says to compare engines within a run, not across runs
- Corpus of regression-test statements, many short; real workloads may differ

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Machine: AMD EPYC 7763 64-Core Processor, 4 cores, Ubuntu 26.04.1 LTS
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/index.html)

> Rust: rustc 1.99.0 (b940084d7 2026-09-28)
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/index.html)

> Versions: pgtk-sql 0.4.0 (target version pg18), PostgreSQL 18.6 (pgtk-oracle), pg_query 18.1.0 (libpg_query of PostgreSQL 18.6), sqlparser 0.64.0
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/index.html)

> 43,474 items, of which PostgreSQL accepts 43,122 (3.56 MiB)
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/index.html)

> pgtk-sql 100% 176.90 ms 176.29–178.09 ms (±0.5%) 174.33–186.15 ms 20.1 MiB/s 1.00×
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/index.html)

> PostgreSQL 18.6 100% 84.19 ms 84.00–84.41 ms (±0.2%) 83.15–86.86 ms 42.3 MiB/s 0.48× pg_query.rs 100% 415.06 ms 413.99–416.26 ms (±0.3%) 412.72–430.85 ms 8.6 MiB/s 2.35× pg_query.rs (raw parse) 100% 73.04 ms
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/index.html)

> pg_query.rs (raw parse) 100% 73.04 ms 72.88–73.14 ms (±0.2%) 72.66–73.85 ms 48.8 MiB/s 0.41×
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/index.html)

> pgtk-sql 91.8% (39,587 of 43,122) 160.87 ms
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/index.html)

> sqlparser-rs 91.8% (39,587 of 43,122) 291.43 ms 290.84–292.47 ms (±0.3%) 289.93–323.49 ms 11.1 MiB/s 1.81×
>
> — [github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c8…](https://github.com/freshtonic/pgtk/blob/3b87f7ea92455d293090dc9e987c663a2c80ed5e/benchmarks/pgtk-sql-v0.4.0/index.html)

> **43,474** regression-suite statements, **0 differences** from PostgreSQL's raw parser
>
> — [github.com/freshtonic/pgtk/blob/c33ab3ab671fcef636f22bb1767b6becac0…](https://github.com/freshtonic/pgtk/blob/c33ab3ab671fcef636f22bb1767b6becac0c4230/README.md)

</details>
