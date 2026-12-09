# lme-rs (mixed-effects models in Rust, against R lme4 and Julia MixedModels.jl)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust, with a Python module` · `MIT` · 🟢 active

> Rust mixed-effects models with lme4-style formulas; beats lme4 on small textbook fits but trails Julia's MixedModels.jl on larger crossed and nested designs.

| | |
|---|---|
| **Beats** | R 4.6.1 lme4 (lmer, with lmerTest/pbkrtest for inference); Julia MixedModels.jl 5.7.0 as the fast reference |
| **Claimed result** | AMD Ryzen 5 8600G, one BLAS thread: sleepstudy_lmer 0.631 ms vs R lme4 12.188 ms; Kenward-Roger 5.520 vs 35.000 ms; Satterthwaite 0.496 vs 0.859 ms; orange_nlmer 48.586 vs 52.500 ms. Against Julia MixedModels.jl: sleepstudy_reml 0.616 vs 0.726 ms, crossed_20k 26.063 vs 11.021 ms, nested_10k 12.080 vs 6.205 ms |
| **Workload** | Complete fits of linear, generalized and nonlinear mixed models on sleepstudy, penicillin, pastes, cbpp, grouseticks, Orange and synthetic 10k-100k-row designs; four inference and fit operations timed against R |
| **Metric** | median milliseconds per fit or call (R: amortized over calibrated batches) |
| **Hardware** | AMD Ryzen 5 8600G, 12 logical CPUs |
| **OS** | Windows (build 26200) |
| **Toolchain** | Rust 1.98.1 with static Intel MKL; R 4.6.1 with lme4; Julia 1.12.6 with MixedModels.jl 5.7.0 and OpenBLAS |
| **Measured** | 2026-09-11 |
| **Last commit** | 2026-11-03 |
| **Platforms** | Rust crate; Python bindings (lme_python) |
| **Install** | cargo add lme-rs |
| **Links** | [repository](https://github.com/x4g4p3x/lme-rs) · [documentation](https://docs.rs/lme-rs) · [benchmark](https://github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe66419be5/benchmarks/refresh-2026-09-11.md) |

## Verdict

The one lme4 comparison is four operations on small textbook datasets: fitting sleepstudy took 0.631 ms against lme4's 12.188 ms per call (19x), Kenward-Roger 5.520 vs 35.000 ms (6.3x), Satterthwaite 0.496 vs 0.859 ms (1.7x) and a nonlinear Orange fit 48.586 vs 52.500 ms (1.08x) (ratios derived from page data). On 180-row sleepstudy lme4's time is likely dominated by R's formula and model-frame overhead rather than the fit, and against Julia's MixedModels.jl, the fair compiled reference, lme-rs wins the three small REML cases but is 2.4x slower on crossed_20k and 1.9x on nested_10k. The author's own report says these timings 'do not establish a general speed advantage'.

**Why tier C:** First-party with a scripted, documented protocol (named CPU, thread limits, versions, warm-ups and repeats), but measured from a dirty working tree on an interactive Windows workstation, the R figures are amortized batch timings, and the R comparison has no numerical qualification.

## Use it when

- You need lme4-style mixed models inside a Rust or Python service without an R installation
- Many small refits where R's per-call overhead dominates

## Skip it when

- Large crossed or nested designs where speed matters: MixedModels.jl was about 2x faster
- You need lme4's full feature set or its exact numbers: several cases still differ in objective

## How it is fast

Models are specified with lme4-style formulas but parsed and fitted in compiled Rust with dense and sparse linear algebra on MKL, without R's model-frame construction and S4 dispatch; prepared fits can reuse the design when the same model is refitted.

## What it costs

- A reimplementation that must track lme4 semantics

## Problems with the evidence

- R timings are amortized batches; the four R operations are not checked for numerical agreement
- Six of twelve Julia comparison cases were excluded because objectives or fixed effects disagree
- Measured on an interactive Windows workstation from a dirty working tree

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | `sleepstudy_lmer` | 0.631 | 1.070 | 12.188 | 32 | | `sleepstudy_satterthwaite` | 0.496 | 0.496 | 0.859 | 256 | | `sleepstudy_kenward_roger` | 5.520 | 4.923 | 35.000 | 8 | | `orange_nlmer` | 48.586 | 59.980 | 52.500 | 8 |
>
> — [github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe6641…](https://github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe66419be5/benchmarks/refresh-2026-09-11.md)

> R reports amortized calls from calibrated batches; Rust/Python report individual calls. These operation timings have no automatic cross-library numerical qualification and do not establish a general speed advantage.
>
> — [github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe6641…](https://github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe66419be5/benchmarks/refresh-2026-09-11.md)

> | `sleepstudy_reml` | 0.616 | 0.726 | 0.849 | rust |
>
> — [github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe6641…](https://github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe66419be5/benchmarks/refresh-2026-09-11.md)

> | `crossed_20k` | 26.063 | 11.021 | 2.365 | julia | | `nested_10k` | 12.080 | 6.205 | 1.947 | julia |
>
> — [github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe6641…](https://github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe66419be5/benchmarks/refresh-2026-09-11.md)

> | Machine | AMD Ryzen 5 8600G, 12 logical CPUs, Windows build 26200 | | Rust | 1.98.1, optimized builds, static Intel MKL | | Julia | 1.12.6, MixedModels.jl 5.7.0, OpenBLAS |
>
> — [github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe6641…](https://github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe66419be5/benchmarks/refresh-2026-09-11.md)

> These are explicitly recorded as measurements from a dirty working tree, not measurements of a later publication commit.
>
> — [github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe6641…](https://github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe66419be5/benchmarks/refresh-2026-09-11.md)

> Results vary by model: a faster median on one workload does not establish a general speed advantage.
>
> — [github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe6641…](https://github.com/x4g4p3x/lme-rs/blob/8b8502d2c9fc84b10562f2c679278dfe66419be5/README.md)

</details>
