# Air (R formatter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> R code formatter in Rust from Posit, built on Biome's formatter infrastructure; its launch post timed it ~100x faster than styler on one large file and over 300x on dplyr.

| | |
|---|---|
| **Beats** | styler, the R package that implements the tidyverse style guide (styler::style_file and styler::style_pkg) |
| **Claimed result** | dplyr's join.R (800+ lines): 0.01 seconds with Air vs 1 second with styler (no cache), ~100x faster; reformatting after small edits: 0.01 seconds vs 0.5 seconds with styler's cache. Whole dplyr package (~150 R files): 0.3 seconds with Air vs 100 seconds with styler, over 300x faster. Air formatted all ~900 R files in base R in under 2 seconds |
| **Workload** | air format R/join.R against styler::style_file("R/join.R") on one large file, and air format . against styler::style_pkg() on the dplyr package |
| **Metric** | wall time (rounded, single reported figure) |
| **Toolchain** | Air release of February 2025 against styler from CRAN; versions not stated |
| **Measured** | 2025-02-21 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows binaries; language server built into Positron and available for VS Code, RStudio and Zed |
| **Install** | curl -LsSf https://github.com/posit-dev/air/releases/latest/download/air-installer.sh \| sh (or uv tool install air-formatter, or brew install air) |
| **Links** | [repository](https://github.com/posit-dev/air) · [documentation](https://posit-dev.github.io/air/) · [benchmark](https://www.tidyverse.org/blog/2025/02/air/) |

## Verdict

Posit's launch post (February 2025) timed Air at 0.01 seconds against 1 second for styler on dplyr's 800-line join.R (~100x), 0.5 seconds for styler with its cache, and 0.3 seconds against 100 seconds for all ~150 R files in dplyr (over 300x). Both tools format files one at a time (Air walks directories in parallel but formats sequentially), so the gap is compiled Rust against an R package rather than cores; the numbers are rounded, first-party and from an early Air release.

**Why tier C:** First-party blog post by Air's authors with the exact commands in footnotes, but rounded timings, no repeated-run statistics, and no machine, R, styler or Air version stated.

## Use it when

- Format on save in Positron, VS Code, RStudio or Zed, where styler's half-second to second per file is noticeable
- Formatting or checking a whole R package or repository in CI with air format . --check

## Skip it when

- You rely on styler's configurable style guides or custom transformers: Air has very few options
- You need output identical to styler's: Air's style differs in places, so the first run reformats code

## How it is fast

Air is a native binary built on Biome's formatting infrastructure: it parses R into a lossless syntax tree in Rust and prints it through Biome's document IR, with no R session to start. styler is an R package that tokenises code with R's own parser and applies its style rules as R functions over a parse table, which costs about a second for an 800-line file. Air discovers files in parallel but formats them one after another, so the gap is not from extra cores.

## What it costs

- Much less configurable than styler
- A separate binary rather than an R package, though it needs no R installation

## Problems with the evidence

- First-party figures from the launch post, rounded to 0.01 s and with no hardware or versions
- From February 2025, an early Air release; no newer comparison against styler is published
- styler's 0.5-second figure is with its cache after small edits; the 100-second package figure is without it

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> an extremely fast R formatter
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> one way to proxy this performance is by formatting a large single file, for example the 800+ line join.R in dplyr.
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> 0.01 seconds with Air 1 second with styler (no cache) So, ~100x faster for Air!
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> 0.01 seconds with Air 0.5 seconds with styler (with cache)
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> Formatting the ~150 R files in dplyr takes
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> 0.3 seconds with Air 100 seconds with styler Over 300x faster!
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> Out of curiosity, we also ran Air over all ~900 R files in base R and it finished in under 2 seconds.
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> These benchmarks were run with air format R/join.R and styler::style_file("R/join.R").
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> With air format . and styler::style_pkg()
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> Air is written in Rust using the formatting infrastructure provided by Biome
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> Air is less configurable.
>
> — [tidyverse.org/blog/2025/02/air/](https://www.tidyverse.org/blog/2025/02/air/)

> let walker = builder.build_parallel();
>
> — [github.com/posit-dev/air/blob/1f9835ef5dbde8e227a004927552797a52c76…](https://github.com/posit-dev/air/blob/1f9835ef5dbde8e227a004927552797a52c76712/crates/workspace/src/discovery.rs)

> for file in files {
>
> — [github.com/posit-dev/air/blob/1f9835ef5dbde8e227a004927552797a52c76…](https://github.com/posit-dev/air/blob/1f9835ef5dbde8e227a004927552797a52c76712/crates/air/src/commands/format/paths.rs)

</details>
