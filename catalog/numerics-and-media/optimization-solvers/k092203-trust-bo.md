# TRust-BO (trust-region Bayesian optimization with an MLP-ensemble surrogate in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, burn with ndarray backend)` · `MIT` · 🟢 active

> A CPU-only TuRBO variant with a neural-ensemble surrogate; its 5-10x speed over BoTorch is optimizer overhead on synthetic functions, from a different surrogate rather than from Rust.

| | |
|---|---|
| **Beats** | BoTorch TuRBO-1 (GP surrogate) |
| **Claimed result** | Wall-clock per run vs BoTorch TuRBO at budget 300: Ackley 50D 8.9×, Levy 50D 10.7×, Ackley 100D 5.7×, Levy 100D 5.7×; headline '5–10× faster' |
| **Workload** | Minimizing Ackley/Rastrigin/Levy at 50-100 dimensions with 100-500 evaluations; airfoil Cl/Cd optimization with NeuralFoil and SU2 RANS (quality only) |
| **Metric** | wall-clock time per optimization run; median best objective over seeds |
| **Last commit** | 2026-07-16 |
| **Platforms** | CPython wheels; CPU only |
| **Install** | pip install trust-bo |
| **Links** | [repository](https://github.com/k092203/trust-bo) · [documentation](https://pypi.org/project/trust-bo/) · [benchmark](https://github.com/k092203/trust-bo/blob/28016538ee8ad1f1e7cf88b6b070097a47d8dc1c/README.md#benchmarks) |

## Verdict

The 5-10x wall-clock figures are measured on free synthetic functions (Ackley, Levy at 50-100D), so they time the optimizer's own overhead, and the gap comes mostly from swapping TuRBO's Gaussian-process surrogate for a 5-member MLP ensemble with cross-entropy search, not from Rust versus Python. The headline sentence attaches the speedup to noisy problems 'such as real CFD', where each evaluation costs far more than either optimizer and the speed tables do not apply; the CFD tables report solution quality only. No machine, thread settings or BoTorch version are given.

**Why tier C:** First-party; benchmark scripts are public, but the timing runs have no stated hardware, BoTorch version or thread configuration, and the CFD comparisons use 3 seeds.

## Use it when

- High-dimensional (50D+) black-box problems with hundreds of evaluations on a CPU-only machine

## Skip it when

- Expensive evaluations (CFD, experiments) where optimizer overhead is negligible: compare solution quality, not speed
- Low-dimensional, smooth, small-budget problems, where the README itself recommends a GP method

## How it is fast

Uses a bootstrap ensemble of five small MLPs trained in Rust (burn, ndarray backend) with warm-started weights and cross-entropy-method search inside the trust region, instead of fitting and optimizing an exact GP each round.

## What it costs

- Ensemble surrogate gives less calibrated uncertainty than a GP; small-budget losses (Rastrigin at budget 100)

## Problems with the evidence

- Speed measured on free synthetic objectives
- No hardware or BoTorch configuration stated
- No SAASBO comparison

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> on high-dimensional (≥50D) *or* noisy / constrained problems (such as real CFD), TRust-BO runs **5–10× faster than BoTorch TuRBO while reaching equal or better quality**.
>
> — [github.com/k092203/trust-bo/blob/28016538ee8ad1f1e7cf88b6b070097a47…](https://github.com/k092203/trust-bo/blob/28016538ee8ad1f1e7cf88b6b070097a47d8dc1c/README.md)

> Ackley / Rastrigin / Levy at 50D and 100D, budget 100–500, `enable_phase2=True`. Lower is better. Quality = median best over seeds; speed = wall-clock per run.
>
> — [github.com/k092203/trust-bo/blob/28016538ee8ad1f1e7cf88b6b070097a47…](https://github.com/k092203/trust-bo/blob/28016538ee8ad1f1e7cf88b6b070097a47d8dc1c/README.md)

> | Ackley 50D, b=300 | **5.96** | 7.25 | TRust | **8.9×** | | Levy 50D, b=300 | **152.4** | 194.5 | TRust | **10.7×** | | Ackley 100D, b=300 | **7.13** | 8.51 | TRust | **5.7×** | | Levy 100D, b=300 | **284.1** | 723.2 | TRust | **5.7×** |
>
> — [github.com/k092203/trust-bo/blob/28016538ee8ad1f1e7cf88b6b070097a47…](https://github.com/k092203/trust-bo/blob/28016538ee8ad1f1e7cf88b6b070097a47d8dc1c/README.md)

> Warm path   →  MLP Bootstrap Ensemble surrogate (5 members)              + Cross-Entropy Method (CEM) within Trust Region
>
> — [github.com/k092203/trust-bo/blob/28016538ee8ad1f1e7cf88b6b070097a47…](https://github.com/k092203/trust-bo/blob/28016538ee8ad1f1e7cf88b6b070097a47d8dc1c/README.md)

</details>
