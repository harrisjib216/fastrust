# SQRust (SQL linter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Rust SQL linter with 330 ANSI rules whose README measures it 18x faster than SQLFluff on 22 dbt files and 174x on 500 Spellbook files, down from an earlier 682x claim.

| | |
|---|---|
| **Beats** | SQLFluff 4.1.0 (Python), the de facto SQL linter, run with its default single process and Jinja templater in ANSI mode; sqruff 0.34.1 (Rust) alongside |
| **Claimed result** | hyperfine, ANSI mode: 22 dbt files SQRust 18 ms vs sqruff 37 ms vs SQLFluff 4.1.0 327 ms ('18× faster than sqlfluff'); 500 Dune Spellbook files 274 ms vs 394 ms vs 47,839 ms ('174× faster than sqlfluff'). Earlier READMEs claimed '682× faster than sqlfluff' (57 ms vs 38,409 ms, 0.1.1) and '260× faster than sqlfluff' (42 ms vs 10,925 ms, 0.1.4), both against SQLFluff 4.0.4 |
| **Workload** | Linting SQL from the command line: three small public dbt projects (jaffle-shop, attribution-playbook, mrr-playbook; 22 files) and 500 files of Dune Spellbook analytics SQL, all tools in ANSI dialect; hyperfine with 2 warm-ups, at least 5 runs, failures ignored |
| **Metric** | wall time (hyperfine median) |
| **Hardware** | Apple M-series (model not stated) |
| **OS** | macOS |
| **Toolchain** | sqruff v0.34.1 and sqlfluff v4.1.0; SQRust built with cargo install |
| **Measured** | 2026-04-16 |
| **Last commit** | 2026-11-13 |
| **Platforms** | macOS and Linux binaries (x86_64, aarch64); crates.io; VS Code extension |
| **Install** | cargo install sqrust-cli (or brew install nafistiham/tap/sqrust) |
| **Links** | [repository](https://github.com/nafistiham/SQRust) · [documentation](https://docs.rs/sqrust-core) · [benchmark](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md) |

## Verdict

The current README measures SQRust at 18 ms against SQLFluff's 327 ms on 22 dbt files and 274 ms against 47,839 ms on 500 Dune Spellbook files (18x and 174x), and 1.4x to 2x faster than sqruff. The gap over SQLFluff is real but the run is not like-for-like: SQRust checks its own 330 ANSI rules in parallel and does not render dbt Jinja (it reports such files as parse errors), while SQLFluff ran 73 rules on one process. The project's headline has also been revised down twice, from 682x (0.1.1) to 260x (0.1.4) to today's 18x-174x, after the author replaced an unverifiable 495-file table.

**Why tier C:** First-party; the hyperfine script is in the repository and tool versions are stated, but the machine is only 'Apple M-series', corpus revisions are not pinned and no Rust toolchain or raw output is published.

## Use it when

- SQLFluff lint time dominates CI on a large ANSI, BigQuery, Snowflake, DuckDB, Postgres or MySQL codebase
- You want a single-binary pre-commit hook or editor check with many granular rules

## Skip it when

- Your SQL is dbt with heavy Jinja: SQRust does not render templates and reports those files as parse errors
- You need SQLFluff's dialects, plugins or full auto-fix; SQRust's fmt only applies layout rules
- You need SQLFluff rule parity: the rule sets differ and findings will not match

## How it is fast

Files are parsed with sqlparser-rs into an AST and every rule runs natively over it, with files checked in parallel through rayon. SQLFluff renders each file's Jinja template, then does recursive grammar matching and rule evaluation in Python on a single process by default.

## What it costs

- Young project (0.1.x); the unreleased changelog fixes fmt bugs that could corrupt files
- No Jinja templating, so dbt models are linted only at the text level

## Problems with the evidence

- First-party benchmark on an unspecified Apple M-series machine; corpus revisions are not pinned
- The tools ran different rule sets (330, 62 and 73 rules), and SQLFluff ran on one process; its --processes option was not used
- The headline has been revised from 682x and 260x (against SQLFluff 4.0.4) to 18x-174x after the author withdrew an unverifiable 495-file table
- The benchmark script passes --ignore-failure, so runs where a linter exits with errors still count

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> Two public corpora, all tools in ANSI mode, measured with [hyperfine](https://github.com/sharkdp/hyperfine) (5+ runs, Apple M-series, sqruff v0.34.1, sqlfluff v4.1.0):
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md)

> **22 files — jaffle-shop + attribution-playbook + mrr-playbook (real dbt projects):**
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md)

> | **SQRust** | **18 ms** | **330** | | sqruff | 37 ms | 62 | | sqlfluff 4.1.0 | 327 ms | 73 |
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md)

> > **2× faster than sqruff. 18× faster than sqlfluff.**
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md)

> **500 files — Dune Spellbook (complex real-world analytics SQL):**
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md)

> | **SQRust** | **274 ms** | **330** | | sqruff | 394 ms | 62 | | sqlfluff 4.1.0 | 47,839 ms | 73 |
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md)

> > **1.4× faster than sqruff. 174× faster than sqlfluff.**
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md)

> --ignore-failure
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/bench/benchmark.sh)

> "sqlfluff lint --dialect ansi $CORPUS/"
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/bench/benchmark.sh)

> once the 12 expected Jinja parse errors are also set aside
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/CHANGELOG.md)

> | sqlfluff 4.0.4 | 38,409 ms | ~80 |
>
> — [docs.rs/crate/sqrust-core/0.1.1/source/README.md](https://docs.rs/crate/sqrust-core/0.1.1/source/README.md)

> | **SQRust** | **57 ms** | **165** |
>
> — [docs.rs/crate/sqrust-core/0.1.1/source/README.md](https://docs.rs/crate/sqrust-core/0.1.1/source/README.md)

> 10× faster than sqruff. 682× faster than sqlfluff.
>
> — [docs.rs/crate/sqrust-core/0.1.1/source/README.md](https://docs.rs/crate/sqrust-core/0.1.1/source/README.md)

> | sqlfluff 4.0.4 | 10,925 ms | — | baseline |
>
> — [docs.rs/crate/sqrust-core/0.1.4/source/README.md](https://docs.rs/crate/sqrust-core/0.1.4/source/README.md)

> | SQRust — all 330 rules | **42 ms** | 1.9× faster | 260× faster |
>
> — [docs.rs/crate/sqrust-core/0.1.4/source/README.md](https://docs.rs/crate/sqrust-core/0.1.4/source/README.md)

> 2× faster than sqruff. 260× faster than sqlfluff.
>
> — [docs.rs/crate/sqrust-core/0.1.4/source/README.md](https://docs.rs/crate/sqrust-core/0.1.4/source/README.md)

</details>
