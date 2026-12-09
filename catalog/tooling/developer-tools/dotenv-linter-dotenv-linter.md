# dotenv-linter (.env file linter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Linter and fixer for .env files; 60x faster than the Python dotenv-linter per run, which on a short file is mostly interpreter start-up.

| | |
|---|---|
| **Beats** | wemake-services/dotenv-linter, the earlier Python linter of the same name |
| **Claimed result** | hyperfine on one small .env file: dotenv-linter 2.7 ± 0.4 ms vs wemake-services/dotenv-linter 162.6 ± 12.1 ms (60.83 ± 10.20 relative). |
| **Workload** | Linting one short .env file (about 20 lines with deliberate problems) once per process |
| **Metric** | mean wall time per run (hyperfine) |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows binaries; Docker image; GitHub Action |
| **Install** | cargo install dotenv-linter (or brew install dotenv-linter) |
| **Links** | [repository](https://github.com/dotenv-linter/dotenv-linter) · [documentation](https://docs.rs/dotenv-linter) · [benchmark](https://github.com/dotenv-linter/dotenv-linter/blob/81d5be0dec6870f1eab34c9591b8db4b39096d07/README.md) |

## Verdict

The 60x (2.7 vs 162.6 ms) is one hyperfine run on a short .env file, so it mostly measures Python interpreter and import start-up against a native binary's. The two tools don't run the same checks, and the README gives no versions, machine or date.

**Why tier C:** First-party hyperfine table with the input file shown, but no machine, versions or date.

## Use it when

- You lint .env files in pre-commit hooks or CI, where per-invocation start-up adds up
- You want autofix and diff of .env files across environments

## Skip it when

- You already run the Python linter and its rule set is what you need

## How it is fast

A native binary that reads each file once and runs line-based checks with no interpreter to start or modules to import.

## Problems with the evidence

- One tiny input, so start-up dominates; no large-file comparison
- No machine, versions or date
- The two linters don't implement the same rules

## Evidence

<details>
<summary>1 quote from the sources, checked 2026-12-08</summary>

> ## 🚧 Benchmark  Benchmarking [dotenv-linter/dotenv-linter](https://github.com/dotenv-linter/dotenv-linter) and [wemake-services/dotenv-linter](https://github.com/wemake-services/dotenv-linter) has done using the [hyperfine](https://github.com/sharkdp/hyperfine) utility:  | Command                              |    Mean [ms] | Min [ms] | Max [ms] |      Relative | | :-------------------------------…
>
> — [github.com/dotenv-linter/dotenv-linter/blob/81d5be0dec6870f1eab34c9…](https://github.com/dotenv-linter/dotenv-linter/blob/81d5be0dec6870f1eab34c9591b8db4b39096d07/README.md)

</details>
