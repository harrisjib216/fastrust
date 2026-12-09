# mado (Markdown linter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Markdown linter implementing most markdownlint rules; 49-60x faster than markdownlint and markdownlint-cli/cli2 in the author's run, about 29-35x in an independent one.

| | |
|---|---|
| **Beats** | markdownlint (mdl, Ruby), markdownlint-cli and markdownlint-cli2 (Node.js) |
| **Claimed result** | README: 'Approx. 49-60x faster' than markdownlint; linting ~1,500 GitLab Markdown files: mado 0.129 s, markdownlint-cli 6.381 s, markdownlint (Ruby) 6.609 s, markdownlint-cli2 7.817 s. Independent (rumdl project, Rust Book, 478 files): mado 77 ms, markdownlint-cli2 2.2 s, markdownlint-cli 2.7 s, i.e. 29x and 35x (derived from page data). |
| **Workload** | One lint run over a directory of Markdown files with matching rule configurations: the GitLab documentation tree (about 1,500 files) in the README; the Rust Book (478 files) in the independent run |
| **Metric** | wall time per run (hyperfine mean) |
| **Hardware** | MacBook Pro (2021, M1 Max) for the README run; not stated for the independent run |
| **OS** | macOS (README run) |
| **Toolchain** | cargo build --locked --release; rustc version not stated |
| **Measured** | 2025-02 |
| **Last commit** | 2026-11-05 |
| **Platforms** | macOS, Linux and Windows (Homebrew, Nix, Scoop, WinGet, Cargo) |
| **Install** | brew install mado (or cargo install mado) |
| **Links** | [repository](https://github.com/akiomik/mado) · [documentation](https://github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2b0/README.md) · [benchmark](https://github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2b0/README.md) |

## Verdict

The README's 49-60x comes from the author's hyperfine run of February 2025 on about 1,500 GitLab docs files (0.129 s vs 6.381 to 7.817 s). An independent February 2026 benchmark by the rumdl project on the Rust Book (478 files) measured mado at 77 ms against 2.2 s for markdownlint-cli2 and 2.7 s for markdownlint-cli, about 29x to 35x (derived from page data): the speedup holds, at a smaller multiple on a smaller corpus.

**Why tier B:** The headline numbers are first-party (public hyperfine script and dataset, M1 Max stated, rustc and tool versions not), and an independent benchmark published by another linter's authors reproduces a speedup of the same order.

## Use it when

- You lint large Markdown documentation trees in CI or pre-commit hooks and the markdownlint rule set (MD001 to MD0xx) is what you want
- You want a single static binary with no Node.js or Ruby runtime

## Skip it when

- You rely on markdownlint rules mado lacks or marks unstable (MD003, MD007, MD020, MD027, MD032 among them) or on markdownlint-cli2 plugins and custom rules
- You need automatic fixes; rumdl, also in Rust, implements all 53 rules and fixes them

## How it is fast

A compiled binary that parses each file once with comrak into an AST and runs all rules over it in parallel across files, against Node.js and Ruby linters that pay interpreter startup and run rules in a single dynamic-language process.

## What it costs

- Fewer rules and options than markdownlint, and no auto-fix
- A separate config format (mado.toml) from markdownlint's .markdownlint.json/.mdlrc

## Problems with the evidence

- The 49-60x numbers date from February 2025 and the markdownlint versions then; the README chart has not been rerun since
- The ratio depends on corpus size: on the 478-file Rust Book an independent run measured about 29x to 35x
- The README says mado's output still differs from mdl on the same files, partly from rule disagreements, so the tools do not do identical work

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Approx. **49-60x faster** than existing linters
>
> — [github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2…](https://github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2b0/README.md)

> x-axis ["mado (rust)", "markdownlint-cli (node.js)", "markdownlint (ruby)", "markdownlint-cli2 (node.js)"]
>
> — [github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2…](https://github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2b0/README.md)

> bar [0.129, 6.381, 6.609, 7.817]
>
> — [github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2…](https://github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2b0/README.md)

> title "Linting ~1,500 Markdown files (Lower is faster)"
>
> — [github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2…](https://github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2b0/README.md)

> This benchmark was conducted on a MacBook Pro (2021, M1 Max)
>
> — [github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2…](https://github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2b0/README.md)

> That diff is not expected to be empty.
>
> — [github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2…](https://github.com/akiomik/mado/blob/fa8fca7837f235efe5ed1472b237c8f56d72c2b0/README.md)

> | **mado**              | Lint   | 77 ms  | 0.4x              |
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

> In the February 2026 Rust Book cold-start benchmark, rumdl checked 478 Markdown files in 217 ms. The same run measured markdownlint-cli2 at 2.2 s and markdownlint-cli at 2.7 s.
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

</details>
