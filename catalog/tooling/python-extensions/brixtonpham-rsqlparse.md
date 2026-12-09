# rsqlparse (Rust reimplementation of Python's sqlparse)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, abi3)` · `BSD-3-Clause` · 🟢 active

> A Rust drop-in for sqlparse with identical output, roughly 17x faster parsing and 60-80x faster split/format.

| | |
|---|---|
| **Beats** | sqlparse 0.6.1 (pure Python, regex lexer) |
| **Claimed result** | split() 270-statement script 34.23 ms vs 0.44 ms (78.2x); format(keyword_case, strip_comments) 47.46 vs 0.67 ms (71.2x); format(reindent) 57.12 vs 0.92 ms (62.3x); parse() multi-CTE analytics 41.71 vs 2.44 ms (17.1x); adversarial CVE inputs 43.5x-208.2x |
| **Workload** | split, format and parse on a 50 KB migration script and 13 KB analytics SQL; adversarial ReDoS/DoS inputs from 2026 sqlparse advisories |
| **Metric** | median latency |
| **Hardware** | Apple Silicon (Darwin arm64; model not stated) |
| **OS** | macOS |
| **Toolchain** | --release LTO build; Python 3.14.10 |
| **Last commit** | 2026-12-06 |
| **Platforms** | abi3 wheels for CPython 3.9-3.14 |
| **Install** | pip install rsqlparse |
| **Links** | [repository](https://github.com/brixtonpham/rsqlparse) · [documentation](https://pypi.org/project/rsqlparse/) · [benchmark](https://github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f455c3900cfc/README.md) |

## Verdict

Speedups of 17.1x (parse) to 78.2x (split) on realistic SQL are believable for replacing sqlparse's Python regex lexer and multi-pass grouper with a linear Rust state machine, and every timed workload asserts identical output, including recursive AST equality for parse(). The CVE rows (up to 208.2x) are time-to-result or time-to-error on adversarial inputs, where both libraries raise the same SQLParseError; they show robustness rather than typical speed. Inputs are single 13-50 KB scripts.

**Why tier A:** First-party, but the benchmark script is public, asserts output equality, and the README states sqlparse 0.6.1, Python 3.14.10, an LTO release build and Apple Silicon arm64 (chip model not named).

## Use it when

- Tools that split, format or parse large SQL scripts or many queries with sqlparse
- Services exposed to untrusted SQL text where sqlparse's ReDoS/DoS advisories matter

## Skip it when

- Occasional formatting of small queries, where sqlparse's milliseconds don't matter
- You need a real SQL parser with a typed AST (sqlparse's token-tree model is non-validating)

## How it is fast

A hand-written linear-time lexer and statement splitter replace sqlparse's regex lexer, delimited spans are pre-indexed, and grouping and formatting run in Rust with depth and token caps, so pathological inputs stay linear.

## What it costs

- Young reimplementation (0.1.x); grouping depth capped at 100 and tokens at 10000

## Problems with the evidence

- CVE-row speedups compare time to an error or to linear handling of adversarial input
- Benchmarks use a few hand-written SQL scripts

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Measured against upstream `sqlparse` v0.6.1 on Apple Silicon (`Darwin arm64`, Python 3.14.10, `--release` LTO build). Every workload asserts **exact output equality** (including full recursive AST equivalence for `parse()`) before timing.
>
> — [github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f…](https://github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f455c3900cfc/README.md)

> | `split()` — 270-statement migration script | 50.2 KB | 34.23 ms | **0.44 ms** | **78.2x** | | `format(keyword_case='upper', strip_comments=True)` | 13.4 KB | 47.46 ms | **0.67 ms** | **71.2x** | | `format(reindent=True, keyword_case='upper', strip_comments=True)` | 13.4 KB | 57.12 ms | **0.92 ms** | **62.3x** | | `parse()` — complex multi-CTE / window / JOIN analytics | 13.4 KB | 41.71 ms | **2.…
>
> — [github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f…](https://github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f455c3900cfc/README.md)

> | **CVE-2026-54284** | 1,000 deeply nested parentheses (`parse`) | 11.70 ms | **0.06 ms** | **208.2x** | Bounded depth -> `SQLParseError` |
>
> — [github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f…](https://github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f455c3900cfc/README.md)

> | **GHSA-3r5h-5jcg-gmgg** | 20,000 unclosed `'\` quotes (`format`) | 4.13 ms | **0.09 ms** | **43.5x** |
>
> — [github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f…](https://github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f455c3900cfc/README.md)

> _expect_err(lambda: sqlparse.parse(p_parens), sqlparse.exceptions.SQLParseError)     _expect_err(lambda: rsqlparse.parse(p_parens), rsqlparse.exceptions.SQLParseError)
>
> — [github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f…](https://github.com/brixtonpham/rsqlparse/blob/6237384f9dd6db62f4117e3020a0f455c3900cfc/benchmarks/bench.py)

</details>
