# flir (R lint detection and rewriting on ast-grep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `R on astgrepr, an extendr binding of the Rust ast-grep crate` · `MIT` · 🟢 active

> An ast-grep-based R linter and rewriter that ran 18x faster than lintr on one file and about 4x on dplyr, now in maintenance mode in favour of the author's Jarl.

| | |
|---|---|
| **Beats** | lintr, the standard R linter |
| **Claimed result** | 3.5k lines, 8 linters: lintr 1.93s vs flir 104.88ms median (about 18x, derived from page data), memory 322.87MB vs 1.86MB. dplyr (~25k lines), 20 rules: lintr 18.5s (9s with caching), flir 4.5s, Jarl 0.131s |
| **Workload** | Linting R code with a fixed set of rules: one 3.5k-line test file with 8 linters, and the dplyr package with 20 rules |
| **Metric** | median time and memory allocated (bench::mark); single timings for dplyr |
| **Toolchain** | flir 0.6.0 on astgrepr (ast-grep crate) |
| **Last commit** | 2026-09-16 |
| **Platforms** | R (CRAN) |
| **Install** | install.packages("flir") |
| **Links** | [repository](https://github.com/etiennebacher/flir) · [documentation](https://flir.etiennebacher.com) · [benchmark](https://github.com/etiennebacher/flir/blob/558aae58b729e042d7303a9a6a23aaf8cac7bb75/README.md) |

## Verdict

In flir's README, eight equivalent linters over a 3.5k-line file took 104.88ms median with flir against 1.93s with lintr (about 18x, derived from page data) and allocated 1.86MB vs 322.87MB. On a whole package the gap is smaller: the author's later Jarl README reports 4.5s for flir against 18.5s for lintr on dplyr with 20 rules (9s with lintr's cache). The author now steers users to Jarl, a pure-Rust linter that took 0.131s on the same task.

**Why tier C:** First-party; the bench::mark code is in the README with its output, and the bench file ships with the package, but no hardware, R version or date is given; the dplyr figures are a footnote in a sibling project.

## Use it when

- Rewriting code patterns across an R codebase with custom rules
- Linting where lintr is too slow and Jarl lacks a needed rule

## Skip it when

- Plain linting: the author recommends Jarl, which was about 34x faster than flir on dplyr
- You rely on lintr's broader rule set or caching in CI

## How it is fast

Rules are tree-sitter/ast-grep patterns matched in Rust over the parse tree, instead of lintr's XPath queries over an XML rendering of R's parse data built in R.

## What it costs

- Fewer built-in rules than lintr

## Problems with the evidence

- Benchmark output from the README on an unstated machine; the dplyr numbers are single runs in a footnote
- flir is in maintenance mode; no new rules are being added

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> `flir` is quite fast This is a small benchmark on 3.5k lines of code with a few linters:
>
> — [github.com/etiennebacher/flir/blob/558aae58b729e042d7303a9a6a23aaf8…](https://github.com/etiennebacher/flir/blob/558aae58b729e042d7303a9a6a23aaf8cac7bb75/README.md)

> #> 1 lintr         1.93s    1.93s     0.519  322.87MB    16.6  #> 2 flir        94.98ms 104.88ms     9.36     1.86MB     3.74
>
> — [github.com/etiennebacher/flir/blob/558aae58b729e042d7303a9a6a23aaf8…](https://github.com/etiennebacher/flir/blob/558aae58b729e042d7303a9a6a23aaf8cac7bb75/README.md)

> but I now concentrate my efforts on a new R linter entirely written in Rust: [Jarl](https://jarl.etiennebacher.com/).
>
> — [github.com/etiennebacher/flir/blob/558aae58b729e042d7303a9a6a23aaf8…](https://github.com/etiennebacher/flir/blob/558aae58b729e042d7303a9a6a23aaf8cac7bb75/README.md)

> Using 20 rules on the `dplyr` package (~25k lines of R code), Jarl took 0.131s, `flir` took 4.5s, and `lintr` took 18.5s (9s with caching enabled).
>
> — [github.com/etiennebacher/jarl/blob/7c4278027a1a1357230a0255ff930e1f…](https://github.com/etiennebacher/jarl/blob/7c4278027a1a1357230a0255ff930e1fed020480/README.md)

</details>
