# Jarl (R linter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> R linter in Rust built on Air's parser; one first-party run on dplyr has it at 0.131 s against lintr's 18.5 s (9 s cached) and flir's 4.5 s.

| | |
|---|---|
| **Beats** | lintr, the standard R linter (with and without its cache), and flir |
| **Claimed result** | 20 rules on the dplyr package (~25k lines of R): Jarl 0.131s, flir 4.5s, lintr 18.5s (9s with caching enabled) |
| **Workload** | Linting the dplyr package source with the same 20 rules in each tool |
| **Metric** | wall time (single reported figure) |
| **Toolchain** | Jarl 0.0.17-era (November 2025); lintr and flir versions not stated |
| **Measured** | 2025-11-02 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows binaries; editor extensions for VS Code, Positron and Zed |
| **Install** | uv tool install jarl-linter (or brew install jarl) |
| **Links** | [repository](https://github.com/etiennebacher/jarl) · [documentation](https://jarl.etiennebacher.com/) · [benchmark](https://github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846ce24bc1a/README.md) |

## Verdict

The README says Jarl is orders of magnitude faster than lintr and flir, backed by one footnoted run: with 20 rules on dplyr (~25k lines), Jarl took 0.131s, flir 4.5s and lintr 18.5s (9s with caching), about 141x faster than lintr, 69x than cached lintr and 34x than flir (derived from page data). Two orders of magnitude is plausible, but it is a single first-party run from November 2025 (Jarl 0.0.17) with no versions, hardware or repeat statistics, and Jarl lints files in parallel with rayon while lintr runs in one R process.

**Why tier C:** First-party README footnote; no script, machine, versions or number of runs are published.

## Use it when

- Linting R packages in CI or pre-commit where lintr takes tens of seconds
- The rules you use are among the 85+ Jarl implements

## Skip it when

- You depend on lintr rules or custom linters that Jarl does not have
- Small scripts linted in an editor, where lintr's cached run is already quick enough

## How it is fast

Jarl reuses Air's Rust parser for R, builds a syntax tree per file and runs its rules over it natively, linting files in parallel with rayon. lintr runs inside R, parses through R's parser into an XML representation and evaluates each lint as an XPath query, file by file; its cache reuses results for unchanged code, which roughly halved its time here.

## What it costs

- Fewer rules than lintr, and rule behaviour can differ from lintr's
- A separate binary rather than an R package

## Problems with the evidence

- One first-party run with no hardware, versions or repetition stated
- Jarl uses every core while lintr runs in a single R process
- Only 20 rules were enabled, so the comparison says little about lintr's full default set

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> * Orders of magnitude faster than `lintr` and `flir`[^benchmark]
>
> — [github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846…](https://github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846ce24bc1a/README.md)

> [^benchmark]: Using 20 rules on the `dplyr` package (~25k lines of R code), Jarl took 0.131s, `flir` took 4.5s, and `lintr` took 18.5s (9s with caching enabled).
>
> — [github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846…](https://github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846ce24bc1a/README.md)

> Jarl is built on [Air](https://posit-dev.github.io/air/), a fast formatter for R written in Rust.
>
> — [github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846…](https://github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846ce24bc1a/README.md)

> * Support for 85+ rules (and growing)
>
> — [github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846…](https://github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846ce24bc1a/README.md)

> use rayon::prelude::*;
>
> — [github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846…](https://github.com/etiennebacher/jarl/blob/01c0a9832a3bfde2293627bc02004846ce24bc1a/crates/jarl-core/src/check.rs)

</details>
