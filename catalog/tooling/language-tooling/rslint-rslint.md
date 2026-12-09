# RSLint (JavaScript/TypeScript linter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> An unfinished Rust JavaScript/TypeScript linter whose README claims 414 ms vs ESLint's 46.9 s, from single runs in which ESLint ran with its config disabled.

| | |
|---|---|
| **Beats** | ESLint 7 (^7.20.0, with @typescript-eslint 4 installed), started through npm run eslint with --no-eslintrc |
| **Claimed result** | One run per project: engine262 (~42k LOC JavaScript) RSLint 414ms vs eslint 46.9s; Oak (~11k LOC TypeScript) 53ms vs 399ms. About 113x and 7.5x faster (derived from page data) |
| **Workload** | bench.ts times one run of the release rslint binary and one run of `npm run eslint -- --no-eslintrc --ext .js --ext .ts <project>` on each of two git submodules, engine262 (a JavaScript engine written in JavaScript) and the oak HTTP server (TypeScript), using Deno's std bench helper with output discarded. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 7 2700X, 8 cores (the README says 3.9MHz, presumably 3.9 GHz boost) |
| **Toolchain** | cargo build --release (rustc version not stated); ESLint ^7.20.0 under Node.js (version not stated) |
| **Measured** | 2021-05 |
| **Last commit** | 2022-03-28 |
| **Platforms** | Linux, macOS and Windows (built from source); a VS Code extension via its language server |
| **Install** | cargo install rslint_cli (0.3.1, October 2021) |
| **Links** | [repository](https://github.com/rslint/rslint) · [documentation](https://docs.rs/rslint_core) · [benchmark](https://github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b10a/README.md) |

## Verdict

The table's 414 ms vs 46.9 s on engine262 and 53 ms vs 399 ms on Oak (about 113x and 7.5x, derived from page data) come from one run each, with ESLint started through npm with --no-eslintrc and no rules or parser on the command line, so the two linters were not doing the same work; ESLint's own figures are also out of line with each other (about 4x the code taking about 118x as long, derived from page data). The project stopped in March 2022 as a work in progress.

**Why tier C:** First-party; bench.ts and the package.json are public and the CPU is named, but each figure is a single run, no rustc or Node.js version or date is given, and the ESLint invocation doesn't match RSLint's rule set.

## Use it when

- Studying how an error-recovering JavaScript parser and linter can be built in Rust

## Skip it when

- You need a maintained linter: the last commit was in March 2022 and the README still calls it work in progress
- You want evidence of a speedup over ESLint: the published runs don't compare like with like

## How it is fast

A hand-written parser that recovers from syntax errors builds a rowan syntax tree (its own fork, rslint_rowan), and files are linted in parallel on all cores by compiled Rust rules, with no Node.js process or plugins to load.

## What it costs

- Far fewer rules than ESLint, no plugin ecosystem, and no type-aware rules
- Unmaintained since 2022

## Problems with the evidence

- ESLint was run with --no-eslintrc and no --rule, --parser or --plugin flags, so it had no rules enabled and its default parser (espree) for the .ts files, while RSLint ran its own default rules
- ESLint was started through `npm run eslint`, so npm start-up is inside both ESLint timings
- RUN_COUNT is 1: each figure is a single run
- ESLint's two figures are inconsistent with each other: 399 ms for ~11k lines but 46.9 s for ~42k lines, which suggests the engine262 run covered more files or different work than the line count implies
- The README's '3.9MHz' is presumably 3.9 GHz; no date is given, and the table was added in May 2021

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> | Project                         | RSLint | eslint | |---------------------------------|--------|--------| | engine262 (~42k LOC JavaScript) | 414ms  | 46.9s  | | Oak (~11k LOC TypeScript)       | 53ms   | 399ms  |
>
> — [github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b…](https://github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b10a/README.md)

> (These benchmarks are run on AMD Ryzen 7 2700x, 8 Cores at 3.9MHz)
>
> — [github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b…](https://github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b10a/README.md)

> const RUN_COUNT = 1;
>
> — [github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b…](https://github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b10a/benchmarks/bench.ts)

> cmd: [           "npm",           "run",           "eslint",           "--",           "--no-eslintrc",           "--ext",           ".js",           "--ext",           ".ts",           project,         ],
>
> — [github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b…](https://github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b10a/benchmarks/bench.ts)

> "eslint": "^7.20.0"
>
> — [github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b…](https://github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b10a/benchmarks/package.json)

> **Speed**. RSLint uses parallelism to utilize multiple threads to speed up linting
>
> — [github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b…](https://github.com/rslint/rslint/blob/7bc011e57c76ee114c440521a51907089584b10a/README.md)

</details>
