# ast-grep (structural code search, lint and rewrite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (CLI, with Node.js and Python bindings)` · `MIT` · 🟢 active

> tree-sitter based structural search and rewrite CLI; a sponsor's benchmark puts it at ~40 ms on 500 files vs 1.4-13 s for semgrep, but only ~1.9x ahead of GritQL on search.

| | |
|---|---|
| **Beats** | semgrep for pattern search and rewrite, with jscodeshift, recast and GritQL as the other structural tools on the same corpus |
| **Claimed result** | 500 generated JS/TS files (about 75,000 lines), median of 3 runs: find console.log 43 ms vs 7,535 ms semgrep and 80 ms GritQL; var-to-const rewrite 41 ms vs 13,111 ms semgrep and 200 ms recast; async functions containing try/catch 44 ms vs 1,433 ms semgrep and 199 ms recast; peak memory 10-11 MB vs 231-327 MB for semgrep. About 1.9x to 175x (ratios derived from page data) |
| **Workload** | Three tasks over 500 generated JavaScript and TypeScript files: a simple pattern search for console.log calls, a var-to-const rewrite of every file, and a structural search for async functions containing try/catch, each tool given the same corpus. |
| **Metric** | wall time and peak memory per task |
| **Hardware** | Apple Silicon (model not stated) |
| **OS** | macOS |
| **Toolchain** | Each tool at its latest stable release as of March 2026 (versions not listed) |
| **Measured** | 2026-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install ast-grep, npm i @ast-grep/cli, pip install ast-grep-cli, or Homebrew |
| **Links** | [repository](https://github.com/ast-grep/ast-grep) · [documentation](https://ast-grep.github.io/) · [benchmark](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md) |

## Verdict

On Codemod's 500-file JavaScript/TypeScript corpus ast-grep finished each task in 41-44 ms against 1.4-13.1 s for semgrep, so the gap to semgrep is real but mostly fixed start-up and engine loading on a run this short. The headline '5x faster than the next fastest tool' holds for the rewrite task (41 vs 200 ms for recast) but not for simple search, where GritQL took 80 ms, about 1.9x. The benchmark is by a sponsor of ast-grep.

**Why tier C:** Run and published by Codemod, which sponsors ast-grep; the fixture generator and benchmark script are public, but the machine is only 'Apple Silicon', tool versions are 'latest stable as of March 2026', and each task ran three times.

## Use it when

- Interactive or per-commit structural search and codemods, where semgrep's start-up dominates
- Writing project-specific lint rules and rewrites in YAML or with its Node/Python APIs

## Skip it when

- You need semgrep's security rule packs, taint tracking or cross-file dataflow, which ast-grep does not do
- Large codemods already written for jscodeshift where 0.2-0.8 s per run is acceptable

## How it is fast

Patterns are written as code and matched against tree-sitter syntax trees in a native binary that parses files in parallel, with no interpreter, rule registry or analysis engine to load before the first match.

## What it costs

- Pattern language is purely syntactic: no type or dataflow information
- Rule ecosystem is much smaller than semgrep's

## Problems with the evidence

- Codemod sponsors ast-grep and discloses this on the page
- A 75,000-line corpus makes fixed start-up the main cost; ratios against semgrep would shrink on large repositories
- The tools do different amounts of work: semgrep loads a full analysis engine

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> | **ast-grep** | **43 ms** | **11 MB** | | GritQL | 80 ms | 58 MB | | recast | 200 ms | 93 MB | | jscodeshift | 754 ms | 153 MB | | semgrep | 7,535 ms | 250 MB |
>
> — [github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27…](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md)

> | **ast-grep** | **41 ms** | **10 MB** | | recast | 200 ms | 95 MB | | jscodeshift | 808 ms | 157 MB | | GritQL | 816 ms | 57 MB | | semgrep | 13,111 ms | 327 MB |
>
> — [github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27…](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md)

> | **ast-grep** | **44 ms** | **11 MB** | | recast | 199 ms | 95 MB | | jscodeshift | 764 ms | 154 MB | | semgrep | 1,433 ms | 231 MB | | GritQL | 1,486 ms | 58 MB |
>
> — [github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27…](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md)

> **ast-grep is 5x faster than the next fastest tool** and uses a fraction of the memory.
>
> — [github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27…](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md)

> We generated **500 JavaScript and TypeScript files** — about **75,000 lines of code** in total.
>
> — [github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27…](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md)

> Each task was run 3 times. We took the median to avoid flukes. All benchmarks run on Apple Silicon.
>
> — [github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27…](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md)

> you could have run ast-grep **175 times**.
>
> — [github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27…](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md)

> *Results will vary by machine, but relative rankings are consistent. Each tool was tested at its latest stable version as of March 2026.*
>
> — [github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27…](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md)

> *Disclaimer: Codemod sponsors ast-grep and provides first-class support for it in Codemod's JSSG codemod runtime.
>
> — [github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27…](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md)

> **semgrep** is built for a different job: scanning code for security vulnerabilities and enforcing rules in CI. It's loading an entire analysis engine, which is overkill for a single pattern search.
>
> — [github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27…](https://github.com/codemod/benchmark/blob/51118f61c490dbc80ea0f1b80cbe5aa27ae1988f/README.md)

</details>
