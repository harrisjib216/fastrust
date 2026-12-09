# yaml-lint-rs (yaml-lint, yamllint-compatible YAML linter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Single-binary YAML linter that reads yamllint configs and matches its v1.38.0 fixture suite, 22-60x faster than Python yamllint per file.

| | |
|---|---|
| **Beats** | Python yamllint (the adrienverge/yamllint command-line linter), run on the same files |
| **Claimed result** | hyperfine, process start included: 112 lines 2.1 ms vs 61 ms (29x); 1,100 lines 4.8 ms vs 104 ms (22x); 11,000 lines 12 ms vs 532 ms (43x); 55,000 lines 42 ms vs 2,535 ms (60x) |
| **Workload** | Linting one generated nested-YAML file of 112 to 55,000 lines with default rules |
| **Metric** | wall time per invocation (hyperfine, warm-up 3, at least 10 runs) |
| **Hardware** | Apple M1 per the README; Apple M4 per benchmarks/README.md |
| **OS** | macOS |
| **Last commit** | 2026-11-28 |
| **Platforms** | Single binary for macOS, Linux and Windows; Homebrew tap |
| **Install** | cargo install yaml-lint, or brew install hiromaily/tap/yaml-lint |
| **Links** | [repository](https://github.com/hiromaily/yaml-lint-rs) · [benchmark](https://github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7ed74a8dcdc615/benchmarks/README.md) |

## Verdict

hyperfine runs of the two command-line tools on generated YAML files from 112 to 55,000 lines show yaml-lint-rs 22-60x faster, with a yamllint-compatibility audit (all 992 v1.38.0 fixtures matched) suggesting comparable work per file. The small-file ratios (29x at 112 lines: 2.1 ms vs 61 ms) are mostly Python interpreter startup, which is real for pre-commit and CI use; on the 55,000-line file, where parsing dominates, it is still 60x (42 ms vs 2,535 ms). The two READMEs disagree on whether the machine was an M1 or an M4, and no versions are given.

**Why tier C:** First-party; the hyperfine script and test-file generator are in the repository and the method (cold process start, warm-up 3) is stated, but the hardware is inconsistent between READMEs and yamllint and Rust versions are not recorded.

## Use it when

- Pre-commit hooks and CI jobs that lint many YAML files (Kubernetes manifests, GitHub workflows)
- You want yamllint's rules without a Python runtime

## Skip it when

- You rely on yamllint behaviour outside the audited fixtures, or on Python plugins

## How it is fast

A native binary avoids Python interpreter startup and module imports, which dominate small files, and its tokenizer and rule passes run in compiled code; directories can be linted in parallel across cores (-j).

## What it costs

- A reimplementation; edge cases may still differ from yamllint

## Problems with the evidence

- Small-file speedups are mostly Python startup
- Hardware stated inconsistently (M1 vs M4); no tool versions
- Generated test files, one shape

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | Small     | 112    | 2.1 ms       | 61 ms             | **29x** | | Medium    | 1,100  | 4.8 ms       | 104 ms            | **22x** | | Large     | 11,000 | 12 ms        | 532 ms            | **43x** | | X-Large   | 55,000 | 42 ms        | 2,535 ms          | **60x** |
>
> — [github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7e…](https://github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7ed74a8dcdc615/benchmarks/README.md)

> ## Results (Apple M4, macOS)
>
> — [github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7e…](https://github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7ed74a8dcdc615/benchmarks/README.md)

> *Benchmarks run on Apple M1, macOS. Results may vary. See `benchmarks/` for reproduction.*
>
> — [github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7e…](https://github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7ed74a8dcdc615/README.md)

> - Benchmarks measure cold-start performance (including process startup) - Python yamllint has significant startup overhead due to Python interpreter
>
> — [github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7e…](https://github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7ed74a8dcdc615/benchmarks/README.md)

> --warmup 3 \             --min-runs 10
>
> — [github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7e…](https://github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7ed74a8dcdc615/benchmarks/run_benchmark.sh)

> supports yamllint configuration files and matches all 992 audited v1.38.0 fixtures
>
> — [github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7e…](https://github.com/hiromaily/yaml-lint-rs/blob/b31d4c31fbcb4e3091f5f8fada7ed74a8dcdc615/README.md)

</details>
