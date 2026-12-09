# Clarabel (interior-point conic optimization solver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (also a separate Julia implementation), with Python bindings` · `Apache-2.0` · 🟢 active

> Rust interior-point conic solver (CVXPY's LP/SOCP default); in its paper fastest on QP sets, 15x ahead of ECOS and 33x of MOSEK on Maros-Meszaros, but behind Gurobi/MOSEK on some LP and cone sets.

| | |
|---|---|
| **Beats** | ECOS (open-source interior-point solver and CVXPY's previous default for LP/SOCP), HiGHS, and the commercial MOSEK and Gurobi, all with default settings and presolve disabled |
| **Claimed result** | Normalized shifted geometric mean solve time (1.0 = fastest), full accuracy. Maros-Meszaros QPs: Clarabel (Rust) 1.0, ECOS 15.49, Gurobi 1.64, HiGHS 17.92, Hypatia 36.61, MOSEK 32.67. Optimal control QPs: Clarabel 1.0, ECOS 197.57, Gurobi 70.48, HiGHS 185.45, MOSEK 511.01. Netlib feasible LPs: Clarabel 1.0, ECOS 2.13, Gurobi 1.3, HiGHS 1.79, MOSEK 1.2. Netlib infeasible LPs: Clarabel 1.89, Gurobi 1.0. CBLIB exponential cone: Clarabel 1.45, MOSEK 1.0. SDPLIB: Clarabel 1.0, MOSEK 9.95 |
| **Workload** | Standard benchmark collections solved to full and reduced accuracy: 138 Maros-Meszaros QPs, SuiteSparse least-squares problems, constrained optimal control QPs, Netlib LPs, CBLIB exponential cone programs, PGLib optimal power flow and 64 SDPLIB semidefinite programs; 300 s limit per problem (30 min for SDPs). |
| **Metric** | time (normalized shifted geometric mean) |
| **Hardware** | Intel Xeon Platinum 8268 @ 2.90 GHz, 64 GB RAM, single thread (Oxford ARC cluster) |
| **Toolchain** | rustc 1.72.0; Julia 1.9.2 with JuMP driving all solvers |
| **Measured** | 2024-05 |
| **Last commit** | 2026-04-13 |
| **Platforms** | Any Rust target; Python wheels; bundled with CVXPY |
| **Install** | cargo add clarabel (Python: pip install clarabel, or installed with CVXPY) |
| **Links** | [repository](https://github.com/oxfordcontrol/Clarabel.rs) · [documentation](https://clarabel.org/) · [benchmark](https://arxiv.org/html/2405.12762v1) |

## Verdict

The Clarabel paper benchmarks the Rust solver against ECOS, HiGHS, Hypatia, MOSEK and Gurobi on standard test sets, single-threaded. On the 138 Maros-Meszaros QPs its normalized shifted geometric mean solve time is 1.0 against 15.49 for ECOS, 1.64 for Gurobi and 32.67 for MOSEK at full accuracy; on optimal-control QPs ECOS scores 197.57 and MOSEK 511.01, and on SDPLIB MOSEK scores 9.95. It is not fastest everywhere: on Netlib infeasible LPs Gurobi wins (Clarabel 1.89) and on CBLIB exponential cones MOSEK wins at full accuracy (Clarabel 1.45). The quadratic-objective advantage, which the paper claims, holds.

**Why tier A:** Written by the Clarabel authors (first-party), but the benchmark code is public and the paper states the CPU, single-threaded runs, the Rust (1.72.0) and Julia versions, time limits and solver settings.

## Use it when

- You solve convex QPs or QP-heavy conic problems, especially from CVXPY
- You want an open-source solver that competes with commercial ones on robustness at full accuracy
- Large SDPs with chordal sparsity

## Skip it when

- Pure LPs where a simplex solver (Gurobi, HiGHS) is already fast; Clarabel is comparable rather than ahead
- Exponential cone problems needing full accuracy, where MOSEK led
- Mixed-integer problems, which Clarabel does not solve

## How it is fast

A homogeneous embedding that handles quadratic objectives directly, instead of reformulating them into second-order cones as ECOS and MOSEK's conic interface must, plus a regularized quasidefinite LDL factorization (a Rust reimplementation of QDLDL, with an optional supernodal solver and chordal decomposition for SDPs).

## What it costs

- Interior-point methods need a sparse factorization per iteration, so memory grows with fill-in
- No integer variables

## Problems with the evidence

- First-party benchmark by the solver's authors
- Scores are relative shifted geometric means with failures charged the time limit, so robustness and speed are mixed in one number
- Presolve was disabled for all solvers, which handicaps commercial solvers that rely on it
- May 2024 paper (Clarabel 0.7-era); solver versions for MOSEK, Gurobi and HiGHS are not listed

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Clarabel is faster and more robust than competing commercial and open-source solvers across a range of test sets, with a particularly large performance advantage for problems with quadratic objectives.
>
> — [arxiv.org/html/2405.12762v1](https://arxiv.org/html/2405.12762v1)

> solver were run single threaded on an Intel Xeon Platinum 8268 CPU @ 2.90 GHz with 64 GB RAM. All benchmarks tests are scripted in Julia and access solver interfaces via JuMP [ 83 ] . We use Rust compiler version 1.72.0 and Julia version 1.9.2. The code for all numerical examples is publicly available
>
> — [arxiv.org/html/2405.12762v1](https://arxiv.org/html/2405.12762v1)

> All benchmarks are executed with all default settings for all solvers enabled, but with pre-solve disabled where applicable to ensure that the solvers are solving equivalent problems.
>
> — [arxiv.org/html/2405.12762v1](https://arxiv.org/html/2405.12762v1)

> Figure 1 : Performance profiles for the Maros-Meszaros problem set (a) Relative performance profile (b) Absolute performance profile ClarabelRs Clarabel ECOS Gurobi HiGHS Hypatia Mosek Shifted GM Full Acc. 1.0 1.02 15.49 1.64 17.92 36.61 32.67
>
> — [arxiv.org/html/2405.12762v1](https://arxiv.org/html/2405.12762v1)

> Figure 3 : Performance profiles for the optimal control problem set (a) Relative performance profile (b) Absolute performance profile ClarabelRs Clarabel ECOS Gurobi HiGHS Hypatia Mosek Shifted GM Full Acc. 1.0 1.06 197.57 70.48 185.45 54.95 511.01
>
> — [arxiv.org/html/2405.12762v1](https://arxiv.org/html/2405.12762v1)

> Performance profiles for the NETLIB Feasible LP problem set (a) Relative performance profile (b) Absolute performance profile ClarabelRs Clarabel ECOS Gurobi HiGHS Mosek Shifted GM Full Acc. 1.0 1.04 2.13 1.3 1.79 1.2
>
> — [arxiv.org/html/2405.12762v1](https://arxiv.org/html/2405.12762v1)

> Performance profiles for the NETLIB Infeasible LP problem set (a) Relative performance profile (b) Absolute performance profile ClarabelRs Clarabel ECOS Gurobi HiGHS Mosek Shifted GM Full Acc. 1.89 1.92 1.85 1.0 12.19 2.49
>
> — [arxiv.org/html/2405.12762v1](https://arxiv.org/html/2405.12762v1)

> Performance profiles for the CBLIB Exponential Cone problem set (a) Relative performance profile (b) Absolute performance profile ClarabelRs Clarabel ECOS Mosek Shifted GM Full Acc. 1.45 1.49 2.68 1.0
>
> — [arxiv.org/html/2405.12762v1](https://arxiv.org/html/2405.12762v1)

> Performance profiles for the SDPLIB Semidefinite Programming problem set (a) Relative performance profile (b) Absolute performance profile ClarabelRs ClarabelRs (no decomp) Mosek Shifted GM Full Acc. 1.0 2.53 9.95
>
> — [arxiv.org/html/2405.12762v1](https://arxiv.org/html/2405.12762v1)

> Clarabel is installed as part of the standard CVXPY distribution [ 71 ] and is the default solver in CVXPY for linear and second-order cone programs as of version 1.5.
>
> — [arxiv.org/html/2405.12762v1](https://arxiv.org/html/2405.12762v1)

> Clarabel.rs__ is a Rust implementation of an interior point numerical solver for convex optimization problems using a novel homogeneous embedding.
>
> — [github.com/oxfordcontrol/Clarabel.rs/blob/b6aa0421ec818a31c7f26ada8…](https://github.com/oxfordcontrol/Clarabel.rs/blob/b6aa0421ec818a31c7f26ada8f6cef2558c768bf/README.md)

</details>
