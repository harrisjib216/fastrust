# globalopt (Rust translation of the 1989 GlobalMinimum Bayesian optimizers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust translation plus wrapped Fortran 66/77, with PyO3 Python and R packages` · `MIT` · 🟢 active

> Rust port of Mockus's 1989 GlobalMinimum optimizers that ran up to 12x slower than the wrapped Fortran until a translation bug was fixed, and only reaches near parity afterwards.

| | |
|---|---|
| **Beats** | The original 1989 GlobalMinimum Fortran routines (Mockus), wrapped and called from the same Python/R/Rust packages |
| **Claimed result** | BAYES1, 1000 evaluations, before the fix: Rust 0.32 s, 3.4 s, 13.9 s vs wrapped Fortran 0.18 s, 1.02 s, 1.16 s at n = 2, 10, 20 (1.7x, 3.4x, 12x slower). After restoring the pruning rules: runtime ratios of 1.31, 1.12 and 1.02. Per-evaluation call cost: Fortran 0.5-1.7 µs, Rust 0.8-2.3 µs |
| **Workload** | BAYES1 one-step Bayesian global optimization (1000 evaluations) and MIG2 call-overhead runs on built-in test objectives at dimensions 2 to 20, called from Python. |
| **Metric** | time |
| **Toolchain** | gfortran for the wrapped original |
| **Measured** | 2026-07 |
| **Last commit** | 2026-07-12 |
| **Platforms** | Linux and macOS (wheels bundle libgfortran) |
| **Install** | pip install from python/ in a clone (globalopt-py; needs Rust and gfortran to build) |
| **Links** | [repository](https://github.com/audrism/globalopt) · [documentation](https://github.com/audrism/globalopt#readme) · [benchmark](https://arxiv.org/html/2611.08492v1) |

## Verdict

The Rust rewrite is not faster than the Fortran it replaces. Before repair, the Rust BAYES1 planner was 1.7x, 3.4x and 12x slower than the wrapped Fortran at n=2, 10 and 20 (0.32/3.4/13.9 s vs 0.18/1.02/1.16 s), because the line-by-line translation had dropped two pruning rules. After restoring them it reaches near parity but stays slightly behind (runtime ratios 1.31, 1.12 and 1.02). Per-call overheads are about the same: 0.5-1.7 µs per evaluation for Fortran vs 0.8-2.3 µs for Rust. The author's recommendation is to wrap first and rewrite selectively.

**Why tier C:** Single author; scripts and raw data ship with the repository, but the host machine and compiler versions are not given in the paper.

## Skip it when

- You want speed: call the wrapped Fortran backend, which is as fast or faster
- You need modern Bayesian optimization at tight budgets, where GP-based methods do better

## How it is fast

It isn't faster: the original Fortran acquisition scan uses early-exit pruning that a line-by-line translation dropped; restoring the streaming two-best structure brings the Rust code to within 2-31% of Fortran, with the remaining gap at low dimension from per-candidate allocation.

## What it costs

- The Rust translation removes the 1989 array caps and COMMON-block thread-unsafety and builds without a Fortran toolchain

## Problems with the evidence

- Single-author study; host hardware not stated in the paper
- The paper does not spell out the direction of the post-fix runtime ratios; they are read here as Rust/Fortran, consistent with the residual cost being attributed to per-candidate allocation in the translation
- Both backends are exposed side by side, so the comparison is same-session and same-interface

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Algorithm-dominated runs : BAYES1 , 1000 evaluations. Before our fix the Rust translation took 0.32 s, 3.4 s, and 13.9 s at n = 2 , 10 , 20 n=2,10,20 against 0.18 s, 1.02 s, and 1.16 s for the wrapped Fortran measured in the same session-a dimension-dependent 1.7 × 1.7\times , 3.4 × 3.4\times , 12 × 12\times gap, incompatible with constant-per-call overhead.
>
> — [arxiv.org/html/2611.08492v1](https://arxiv.org/html/2611.08492v1)

> made the Rust translation match the wrapped original bitwise on 168 of 200 trace values on the reference problem (the remainder differ by one unit in the last place, gfortran versus Rust standard-library cosine) with runtime ratios of 1.31, 1.12, and 1.02 at n = 2 , 10 , 20 n=2,10,20 ; the residual low-dimension difference is per-candidate allocation, not algorithm.
>
> — [arxiv.org/html/2611.08492v1](https://arxiv.org/html/2611.08492v1)

> Per evaluation, the wrapped Fortran costs 0.5-1.7 μ \mu s and the Rust translation 0.8-2.3 μ \mu s across dimensions 2-20.
>
> — [arxiv.org/html/2611.08492v1](https://arxiv.org/html/2611.08492v1)

> Our evidence favors wrap first, rewrite selectively, and never rewrite without the wrapped original in the loop .
>
> — [arxiv.org/html/2611.08492v1](https://arxiv.org/html/2611.08492v1)

> The historical "4x" gap was a *translation-fidelity* defect: the Rust   port of the BAYES1 acquisition scan had dropped two upstream pruning   rules, costing 1.7x (n=2) to 12x (n=20). Restoring them gives bitwise   trajectory agreement with the 1989 code and runtime parity.
>
> — [github.com/audrism/globalopt/blob/f33c5e99eb6e710dcb16112488531f596…](https://github.com/audrism/globalopt/blob/f33c5e99eb6e710dcb16112488531f5965a8cd5a/README.md)

</details>
