# mixeff (mixed-effects models for R on the mixeff-rs crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Mixed-effects models for R with lme4-style formulas and a Rust engine; 1.3-3.5x faster than lme4::lmer on small LMMs that fit in milliseconds either way.

| | |
|---|---|
| **Beats** | lme4::lmer, the standard R package for linear mixed models |
| **Claimed result** | Article: 'mixeff ran 2.0 to 3.5 times faster than lme4 at the largest tested scale of each design (1.3 to 3.5 across the whole grid)'. Median seconds, lme4 vs mixeff: crossed + random slope, 1,800 rows, 0.0350 vs 0.0100; random intercept, 5,000 rows, 0.0140 vs 0.0070; random slope, 25 subjects, 0.0090 vs 0.0069 |
| **Workload** | Fit the same Gaussian LMM with mixeff::lmm() and lme4::lmer() five times per cell across five designs (vary rows, vary subject levels, random slopes, crossed subject and item, crossed plus slope) at log-spaced sizes up to 5,000 rows. |
| **Metric** | median wall time per fit |
| **Hardware** | Apple Silicon Mac (M-series; model not stated) |
| **OS** | macOS |
| **Toolchain** | R 4.5.1; mixeff 0.2.0 built with the release profile (engine 4a2abb3) |
| **Measured** | 2026-07-30 |
| **Last commit** | 2026-11-22 |
| **Platforms** | R package from r-universe; building from GitHub needs Rust 1.85+ |
| **Install** | install.packages("mixeff", repos = c("https://bbuchsbaum.r-universe.dev", getOption("repos"))) |
| **Links** | [repository](https://github.com/bbuchsbaum/mixeff) · [documentation](https://bbuchsbaum.github.io/mixeff/) · [benchmark](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/vignettes/articles/benchmarking.Rmd) |

## Verdict

The shipped scaling CSV supports the modest claim: fitting the same linear mixed model, mixeff was faster than lme4 in every cell, 1.3x to 3.5x, and 2.0x to 3.5x at the largest size of each of five designs (for example 0.010 vs 0.035 s on a crossed design with a random slope and 1,800 rows). The README and article are careful to say this is one harness: every fit takes 3-35 ms, timed with system.time at millisecond resolution over 5 repetitions, so individual ratios are coarse, and no model is large enough to show how the gap behaves where lme4 takes seconds or minutes.

**Why tier C:** First-party; the harness script and full CSV ship with the package and the article gives date, R version and build profile, but the machine is only 'macOS arm64 (M-series)' and timings are coarse.

## Use it when

- Bootstrap, simulation or sensitivity analyses that refit the same mixed model hundreds or thousands of times

## Skip it when

- You need lme4's exact estimates or its ecosystem (it is not a drop-in replacement and does not target bit-exact results)
- A single fit of a large model, where no benchmark here shows the gap

## How it is fast

The model is compiled and the profiled likelihood optimised inside the mixeff-rs crate (nalgebra and nalgebra-sparse linear algebra), with the R side passing the formula and data across once. lme4::lmer builds its model frame and random-effects structures in R before handing off to C++. With fits this small, much of the measured saving is probably fixed per-call overhead rather than faster numerics.

## What it costs

- Different API (lmm()/glmm()) and estimates that are close to, not identical with, lme4
- Installed from r-universe; not on CRAN

## Problems with the evidence

- All fits take 3-35 ms and are timed with system.time, so ratios carry millisecond quantisation
- One run on one unnamed M-series Mac; the article says to rerun the harness rather than reuse the numbers
- Largest design is 5,000 rows

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> On the LMM scaling benchmark shipped with the package, `mixeff` ran 2.0 to 3.5 times faster than `lme4` at the largest tested scale of each design (1.3 to 3.5 across the whole grid).
>
> — [github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc65…](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/vignettes/articles/benchmarking.Rmd)

> The shipped CSV comes from one run on 2026-07-30: macOS arm64 (M-series), R 4.5.1, mixeff 0.2.0 built with the release profile, engine snapshot `4a2abb3`.
>
> — [github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc65…](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/vignettes/articles/benchmarking.Rmd)

> `mixeff` was faster at every tested size, with small absolute timings in every cell — the behavior of one harness, not a universal speed guarantee.
>
> — [github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc65…](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/README.md)

> "crossed_slope","subject/item levels",30,1800,30,30,90,"(1 + x | subject) + (1 | item)","y ~ x + (1 + x | subject) + (1 | item)","lme4",5,5,0,0.0350000000000001
>
> — [github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc65…](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/inst/extdata/lme4-scaling-summary.csv)

> "y ~ x + (1 + x | subject) + (1 | item)","mixeff",5,5,0,0.0100000000000016
>
> — [github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc65…](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/inst/extdata/lme4-scaling-summary.csv)

> "rows","rows",5000,5000,50,NA,50,"(1 | subject)","y ~ x + (1 | subject)","lme4",5,5,0,0.0140000000000002
>
> — [github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc65…](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/inst/extdata/lme4-scaling-summary.csv)

> "rows","rows",5000,5000,50,NA,50,"(1 | subject)","y ~ x + (1 | subject)","mixeff",5,5,0,0.00700000000000056
>
> — [github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc65…](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/inst/extdata/lme4-scaling-summary.csv)

> "slopes","subject levels",25,250,25,NA,50,"(1 + x | subject)","y ~ x + (1 + x | subject)","lme4",5,5,0,0.00900000000000034
>
> — [github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc65…](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/inst/extdata/lme4-scaling-summary.csv)

> "slopes","subject levels",25,250,25,NA,50,"(1 + x | subject)","y ~ x + (1 + x | subject)","mixeff",5,5,0,0.00699999999999967
>
> — [github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc65…](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/inst/extdata/lme4-scaling-summary.csv)

> timing <- system.time({
>
> — [github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc65…](https://github.com/bbuchsbaum/mixeff/blob/bbbdd1399803c0f4ad4eacca59d81cc654f700cc/inst/benchmarks/lme4-scaling.R)

</details>
