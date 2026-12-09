# smoothbp (R package with a Rust MCMC sampler for smoothed piecewise regression)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `R with a Rust sampler` · `MIT` · 🟢 active

> R package with a Rust Metropolis-within-Gibbs/HMC sampler for smoothed change-point models; 28 s vs brms's 90 s on one fit, but that includes Stan compilation and per-parameter efficiency is mixed.

| | |
|---|---|
| **Beats** | brms (Stan's NUTS sampler, compiled C++, driven from R) fitting the same logistic-smoothed hierarchical change-point model |
| **Claimed result** | One simulated scenario, four chains sequentially on one core: 28 s vs 90 s for brms, including Stan compilation; effective sample size per second mixed by parameter |
| **Workload** | Fitting a simulated hierarchical piecewise regression with a smoothed change-point (four chains, run sequentially on one core) and comparing wall time and bulk ESS per second for each parameter. |
| **Metric** | time (wall-clock) and effective samples per second |
| **Measured** | 2026-06 |
| **Last commit** | 2026-08-06 |
| **Platforms** | Wherever R and CRAN binaries are available (a Rust toolchain for source builds) |
| **Install** | install.packages("smoothbp") |
| **Links** | [repository](https://github.com/ABindoff/smoothbp) · [documentation](https://cran.r-project.org/package=smoothbp) · [benchmark](https://arxiv.org/html/2606.19044v1) |

## Verdict

On one simulated scenario smoothbp finished in 28 s against 90 s for brms, but the brms time includes one-time Stan model compilation, which the author says overstates the steady-state difference; per parameter, brms's NUTS had higher effective samples per second on the change-point location and the intercept, while smoothbp's conjugate updates won on linear and variance parameters.

**Why tier C:** First-party; the comparison is a single clean run whose code is a package vignette, with no hardware or toolchain stated.

## Use it when

- Fitting many smoothed piecewise regressions where brms's per-model Stan compilation would dominate

## Skip it when

- One long fit where the change-point location mixes poorly: brms's NUTS was more efficient per second on it

## How it is fast

A bespoke sampler in Rust uses exact conjugate block updates for the linear terms and HMC only for the non-linear change-point location and sharpness, and needs no model compilation step.

## What it costs

- A specialised model family rather than general probabilistic programming

## Problems with the evidence

- Single run on a single simulated scenario
- The brms time includes compilation that is amortised across repeated fits
- No hardware stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> On this scenario smoothbp completed in 28 s against 90 s for brms
>
> — [arxiv.org/html/2606.19044v1](https://arxiv.org/html/2606.19044v1)

> The brms figure includes one-time Stan model compilation, which is amortised to zero across repeated fits, so this single-run wall-clock gap overstates the steady-state difference
>
> — [arxiv.org/html/2606.19044v1](https://arxiv.org/html/2606.19044v1)

> Both packages ran four chains sequentially on a single core; the brms time includes one-time Stan model compilation.
>
> — [arxiv.org/html/2606.19044v1](https://arxiv.org/html/2606.19044v1)

> global NUTS is more efficient per second on the non-linear change-point
>
> — [arxiv.org/html/2606.19044v1](https://arxiv.org/html/2606.19044v1)

> By implementing a bespoke Metropolis-within-Gibbs sampler in Rust, smoothbp combines exact conjugate updates for linear terms with Hamiltonian Monte Carlo (HMC) transitions for non-linear location and sharpness parameters.
>
> — [arxiv.org/html/2606.19044v1](https://arxiv.org/html/2606.19044v1)

</details>
