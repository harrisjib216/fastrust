# rumdl (Markdown linter and formatter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Markdown linter in Rust implementing markdownlint's 53 rules; its own directional run on the Rust Book was 10x-12.5x faster than markdownlint-cli2 and markdownlint-cli.

| | |
|---|---|
| **Beats** | markdownlint-cli2 and markdownlint-cli (Node.js, launched through npx), the standard Markdown linters whose 53 rules rumdl reimplements |
| **Claimed result** | hyperfine mean, Rust Book (478 files), cold start: rumdl 217 ms vs markdownlint-cli2 2.2 s (10.2x) and markdownlint-cli 2.7 s (12.5x); remark-lint 671 ms (3.1x), pymarkdown 240 ms (1.1x); mado 77 ms (0.4x, faster than rumdl). Formatters for scale: mdformat 4.0 s, Prettier 4.8 s |
| **Workload** | One complete check of the Rust Book repository from a fresh process: rumdl check --no-cache, npx markdownlint-cli and markdownlint-cli2, npx remark with the recommended lint preset, uvx pymarkdownlnt, mado check; OS disk cache warm, sync before each timed run, non-zero exit codes ignored |
| **Metric** | wall time (hyperfine mean, process start-up included) |
| **Toolchain** | Not retained: the page says the run predates metadata capture (rumdl built with cargo build --release) |
| **Measured** | 2026-02 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows binaries through Homebrew, Cargo, npm, pip and uv; an LSP server and editor extensions |
| **Install** | cargo install rumdl (or brew install rumdl, npm install -g rumdl, uv tool install rumdl) |
| **Links** | [repository](https://github.com/rvben/rumdl) · [documentation](https://rumdl.dev) · [benchmark](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md) |

## Verdict

In rumdl's own February 2026 cold-start run on the Rust Book's 478 Markdown files, rumdl took 217 ms against 2.2 s for markdownlint-cli2 and 2.7 s for markdownlint-cli, 10.2x to 12.5x faster. The page itself says the tool versions and target revision were not retained and asks readers to treat the result as directional; the timings include npx launcher start-up, rumdl runs on all cores, and mado, another Rust linter, was faster still at 77 ms.

**Why tier C:** First-party. The hyperfine script and commands are public, but the page states that the run predates metadata capture, so tool versions, the Rust Book revision and the machine are unknown.

## Use it when

- Linting large documentation trees in CI or pre-commit where markdownlint takes seconds
- You want markdownlint's rules and configuration files without a Node.js toolchain

## Skip it when

- Raw speed is the only goal: mado was faster in the same run, though with fewer rules and no fixes
- You rely on markdownlint custom rules or plugins written in JavaScript
- A few files at a time in an editor, where both tools finish faster than you notice

## How it is fast

rumdl is a native binary that parses each Markdown file once and runs every rule over the shared parse, checking files in parallel with rayon (on by default). markdownlint-cli and -cli2 start Node.js through npx and lint on one thread, so on a 478-file corpus a good share of their 2 s plus is runtime and launcher start-up rather than rule work.

## What it costs

- A reimplementation: rule edge cases can differ from markdownlint's, so findings change when migrating
- No JavaScript plugin ecosystem

## Problems with the evidence

- First-party benchmark; tool versions, the Rust Book revision and the hardware were not recorded, and the page calls the result directional
- Timings include npx and uvx launcher overhead, which the page notes can change independently of the tools
- rumdl uses every core while markdownlint runs on one thread
- Behaviour is not identical to markdownlint; the project documents intentional differences

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> In the February 2026 Rust Book cold-start benchmark, rumdl checked 478 Markdown files in 217 ms. The same run measured markdownlint-cli2 at 2.2 s and markdownlint-cli at 2.7 s.
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

> rumdl was about 10.2–12.5 times faster than the tested markdownlint CLIs in this workload.
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

> | **mado**              | Lint   | 77 ms  | 0.4x              |
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

> | **pymarkdown**        | Lint   | 240 ms | 1.1x              | | **remark-lint**       | Lint   | 671 ms | 3.1x              | | **markdownlint-cli2** | Lint   | 2.2 s  | 10.2x             | | **markdownlint-cli**  | Lint   | 2.7 s  | 12.5x             | | **mdformat**          | Format | 4.0 s  | 18.5x             | | **Prettier**          | Format | 4.8 s  | 22.3x             |
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

> - This published result predates benchmark metadata capture, so its exact tool versions   and target revision were not retained. Treat it as directional until the next   metadata-bearing run.
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

> - **Application cache:** disabled for rumdl with `--no-cache`
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

> - `npx` and `uvx` launcher behavior can change independently of the tools.
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

> mado was faster in this run, but it implemented fewer rules and did not generate fixes or provide rumdl's flavor-aware behavior.
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

> rumdl implements all 53 markdownlint rules
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/docs/benchmarks.md)

> default = ["parallel", "native"] parallel = ["rayon"]
>
> — [github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce71…](https://github.com/rvben/rumdl/blob/73309ec4f5dc4a9676f0b0f9ecab2ce8cb7ce714/Cargo.toml)

</details>
