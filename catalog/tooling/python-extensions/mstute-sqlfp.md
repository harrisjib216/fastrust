# sqlfp (SQL normalization and fingerprinting for Python on sqlparser-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3, sqlparser-rs)` · `MIT` · 🟡 stale

> Parses, de-literalizes and hashes SQL with sqlparser-rs for query fingerprinting, about 16-21x faster than doing the same with sqlglot.

| | |
|---|---|
| **Beats** | sqlglot (parse_one, replace literals, regenerate SQL; version not stated) |
| **Claimed result** | hyperfine, 100 rounds of the test queries: oracle 21.75x, postgresql 16.49x, mysql 20.84x, sqlite 18.63x, mssql 17.62x, ORM-style long queries (all dialects) 20.44x |
| **Workload** | Normalizing (parse, replace literals, regenerate) the project's test SQL queries per dialect, 100 rounds per process |
| **Metric** | hyperfine whole-process wall time ratio |
| **Last commit** | 2026-05-01 |
| **Platforms** | abi3 wheels for CPython 3.8+ |
| **Install** | pip install sqlfp |
| **Links** | [repository](https://github.com/mstute/sqlfp) · [documentation](https://pypi.org/project/sqlfp/) · [benchmark](https://github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d29950/bench/README.md) |

## Verdict

The comparison does equivalent work on both sides: sqlglot parses each query, replaces literals and regenerates SQL, and sqlfp does the same with sqlparser-rs in Rust (plus hashing), over the project's test queries for five dialects. Timing whole processes with hyperfine adds Python start-up and the sqlglot import to both sides (the script imports sqlglot even for the sqlfp run), which if anything understates the gap. Only ratios are published, with no absolute times, machine or sqlglot version, and it is unknown whether sqlglot's optional Rust tokenizer was installed.

**Why tier C:** First-party; hyperfine commands and the script are public, but only rounded ratios are given, with no hardware or versions.

## Use it when

- Observability or query-log tooling that groups large volumes of SQL by normalized shape

## Skip it when

- You need SQL transpilation or rich AST manipulation: use sqlglot
- Your dialect's syntax is not covered by sqlparser-rs

## How it is fast

Parsing uses sqlparser-rs, literal replacement is an AST visitor and the SHA-256 fingerprint is computed in Rust, instead of sqlglot's Python tokenizer, parser, transform and generator.

## What it costs

- Output follows sqlparser-rs's printing, which differs from sqlglot's

## Problems with the evidence

- Only ratios published; no machine or sqlglot version
- Test-suite queries rather than production logs

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> "python benchs/bench_sqlfp_vs_sqlglot.py --engine sqlglot --dialect oracle --rounds 100" 21.75x
>
> — [github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d299…](https://github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d29950/bench/README.md)

> "python benchs/bench_sqlfp_vs_sqlglot.py --engine sqlglot --dialect postgresql --rounds 100" 16.49x
>
> — [github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d299…](https://github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d29950/bench/README.md)

> "python benchs/bench_sqlfp_vs_sqlglot.py --engine sqlglot --dialect mysql --rounds 100" 20.84x
>
> — [github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d299…](https://github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d29950/bench/README.md)

> "python benchs/bench_sqlfp_vs_sqlglot.py --engine sqlglot --dialect sqlite --rounds 100" 18.63x
>
> — [github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d299…](https://github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d29950/bench/README.md)

> "python benchs/bench_sqlfp_vs_sqlglot.py --engine sqlglot --dialect mssql --rounds 100" 17.62x
>
> — [github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d299…](https://github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d29950/bench/README.md)

> "python benchs/bench_sqlfp_vs_sqlglot.py --engine sqlglot --dialect all --rounds 100 --orm" 20.44x
>
> — [github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d299…](https://github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d29950/bench/README.md)

> expr = sqlglot.parse_one(q, read=dialect)                 expr = expr.transform(replace_literals)                 _ = expr.sql(dialect=dialect)
>
> — [github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d299…](https://github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d29950/bench/bench_sqlfp_vs_sqlglot.py)

> use sqlparser::parser::Parser;
>
> — [github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d299…](https://github.com/mstute/sqlfp/blob/7ff32c6f1523bde883920b281169400807d29950/src/lib.rs)

</details>
