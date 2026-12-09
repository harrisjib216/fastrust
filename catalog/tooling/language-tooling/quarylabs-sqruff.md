# sqruff (SQL linter and formatter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> SQL linter and formatter in Rust modelled on SQLFluff; a competitor's 2026 run has it 8.8x faster than SQLFluff on 22 dbt files and 121x on 500 Spellbook files.

| | |
|---|---|
| **Beats** | SQLFluff 4.1.0, the Python SQL linter and formatter whose rules and configuration sqruff follows, on its default single process |
| **Claimed result** | hyperfine, all tools in ANSI mode, sqruff 0.34.1 vs SQLFluff 4.1.0: 22 dbt files (jaffle-shop, attribution-playbook, mrr-playbook) 37 ms vs 327 ms; 500 Dune Spellbook files 394 ms vs 47,839 ms. SQRust itself took 18 ms and 274 ms |
| **Workload** | Linting two public SQL corpora from the command line in ANSI dialect: three small dbt projects (22 files) and 500 files of Dune Spellbook analytics SQL; hyperfine with 2 warm-up runs, at least 5 runs, failures ignored |
| **Metric** | wall time (hyperfine) |
| **Hardware** | Apple M-series (model not stated) |
| **OS** | macOS |
| **Toolchain** | sqruff v0.34.1 and sqlfluff v4.1.0 as installed by cargo install and pip install |
| **Measured** | 2026-04-16 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows binaries; also on PyPI and as a VS Code extension and browser playground |
| **Install** | brew install sqruff (or pip install sqruff, or cargo install sqruff) |
| **Links** | [repository](https://github.com/quarylabs/sqruff) · [documentation](https://playground.quary.dev/docs/getting-started/installation/) · [benchmark](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md) |

## Verdict

sqruff itself publishes no numbers against SQLFluff beyond calling itself fast. A competing Rust linter's April 2026 hyperfine run (Apple M-series, ANSI mode) measured sqruff 0.34.1 at 37 ms against SQLFluff 4.1.0's 327 ms on 22 dbt files and 394 ms against 47,839 ms on 500 Dune Spellbook files, 8.8x and 121x faster (derived from page data). The gap grows with corpus size as SQLFluff's per-file parsing cost dominates; the two tools ran different rule sets (62 and 73 rules).

**Why tier B:** Independent of sqruff's authors: measured by the author of SQRust, a competitor, with a public hyperfine script and tool versions stated; the machine is only 'Apple M-series', the corpus revisions are not pinned, and the same author withdrew an earlier, unverifiable 495-file table.

## Use it when

- SQLFluff takes tens of seconds or minutes to lint a SQL or dbt repository in CI
- Your dialect and the SQLFluff rules you use are supported by sqruff

## Skip it when

- You depend on SQLFluff plugins, a dialect sqruff lacks, or a mature dbt templater
- A handful of files, where both finish in well under a second

## How it is fast

sqruff ports SQLFluff's grammar-driven parser and rule set to Rust: each file is lexed and parsed into a segment tree natively and the rules run over it, with files linted in parallel through rayon. SQLFluff does the same recursive grammar matching in Python, which costs tens to hundreds of milliseconds per file, and by default uses one process, so its time grows steeply with the number and complexity of files.

## What it costs

- Not every SQLFluff dialect, rule or templater is implemented, so findings differ
- Its dbt templater is documented as experimental, and needs the Python package with dbt-core installed

## Problems with the evidence

- No first-party benchmark: the numbers come from a competing linter's README, run on an unspecified Apple M-series machine
- The same author withdrew an earlier table (495 files, sqlfluff 4.0.4) as unverifiable, so these April 2026 numbers are the replacement
- sqruff and SQLFluff ran different rule sets in ANSI mode (62 and 73 rules), and sqruff used every core while SQLFluff used one process
- SQLFluff can use more processes with --processes, which this run did not use

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> - Speed: fast and efficient
>
> — [github.com/quarylabs/sqruff/blob/085a3e1609eded3163448fa459dc74ff3a…](https://github.com/quarylabs/sqruff/blob/085a3e1609eded3163448fa459dc74ff3a2be373/README.md)

> Two public corpora, all tools in ANSI mode, measured with [hyperfine](https://github.com/sharkdp/hyperfine) (5+ runs, Apple M-series, sqruff v0.34.1, sqlfluff v4.1.0):
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md)

> **22 files — jaffle-shop + attribution-playbook + mrr-playbook (real dbt projects):**  | Tool | Time | ANSI rules | |------|------|------------| | **SQRust** | **18 ms** | **330** | | sqruff | 37 ms | 62 | | sqlfluff 4.1.0 | 327 ms | 73 |
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md)

> **500 files — Dune Spellbook (complex real-world analytics SQL):**  | Tool | Time | ANSI rules | |------|------|------------| | **SQRust** | **274 ms** | **330** | | sqruff | 394 ms | 62 | | sqlfluff 4.1.0 | 47,839 ms | 73 |
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/README.md)

> hyperfine \     --warmup 2 \     --min-runs 5 \     --ignore-failure \
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/bench/benchmark.sh)

> "sqruff lint --dialect ansi $CORPUS/" \     "sqlfluff lint --dialect ansi $CORPUS/"
>
> — [github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b…](https://github.com/nafistiham/SQRust/blob/058e94b1711e4d71c449ef1fa4e06135b2780a61/bench/benchmark.sh)

> use rayon::iter::{IntoParallelRefIterator as _, ParallelIterator as _};
>
> — [github.com/quarylabs/sqruff/blob/085a3e1609eded3163448fa459dc74ff3a…](https://github.com/quarylabs/sqruff/blob/085a3e1609eded3163448fa459dc74ff3a2be373/crates/lib/src/core/linter/core.rs)

> `sqruff` is a SQL linter and formatter written in Rust.
>
> — [github.com/quarylabs/sqruff/blob/085a3e1609eded3163448fa459dc74ff3a…](https://github.com/quarylabs/sqruff/blob/085a3e1609eded3163448fa459dc74ff3a2be373/README.md)

</details>
