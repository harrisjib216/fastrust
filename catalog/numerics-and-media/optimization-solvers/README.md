# Numerical optimization and LP/MILP solvers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** argmin for nonlinear optimization; HiGHS (via the highs crate) for LP/MILP.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**botorch-rust (BoTorch-compatible Bayesian optimization with a native Rust backend)**](m-colley-botorch-rust.md) | A Rust reimplementation of BoTorch's API that runs small Bayesian-optimization loops tens of times faster, converging to BoTorch's speed as the GP grows. | A | ✅ Holds up |
| [**Clarabel (interior-point conic optimization solver)**](oxfordcontrol-clarabel-rs.md) | Rust interior-point conic solver (CVXPY's LP/SOCP default); in its paper fastest on QP sets, 15x ahead of ECOS and 33x of MOSEK on Maros-Meszaros, but behind Gurobi/MOSEK on some LP and cone sets. | A | ✅ Holds up |
| [**ddo (decision-diagram optimization framework)**](xgillard-ddo.md) | Rust decision-diagram branch-and-bound framework; independently measured at about 2x faster than DD-suite's C++ builder, whose Python twin is another 5-6x slower. | B | ✅ Holds up |
| [**Basin (numerical optimization)**](jolars-basin.md) | Pure-Rust optimization library modelled on argmin; 1.3-5x faster on scalar solves and 3.5x on dense BFGS in its author's benchmarks, level on L-BFGS. | C | ✅ Holds up |
| [**cvxgenrust (CVXPY-to-Rust custom solver generator using Clarabel)**](dxogrp-cvxgenrust.md) | Generates Rust solver crates from parameterized CVXPY problems; median 2.7x (Python) to 6.3x (Rust) faster than direct CVXPY solves, on par with CVXPYgen's C code. | C | ✅ Holds up |
| [**apex-solver (nonlinear least squares for pose graphs, SLAM and bundle adjustment)**](amin-abouee-apex-solver.md) | Rust nonlinear least-squares solver for SLAM and bundle adjustment; beat Ceres on two of four BAL problems but was slower on the rest and on most pose graphs. | A | 🟡 Holds up in part |
| [**microlp (LP/MILP solver)**](specy-microlp.md) | Pure-Rust LP/MILP solver (a fork of minilp) that beats HiGHS on small LPs and some MILPs in its own suite, but loses on harder MILPs and to SCIP. | C | 🟡 Holds up in part |
| [**TRust-BO (trust-region Bayesian optimization with an MLP-ensemble surrogate in Rust)**](k092203-trust-bo.md) | A CPU-only TuRBO variant with a neural-ensemble surrogate; its 5-10x speed over BoTorch is optimizer overhead on synthetic functions, from a different surrogate rather than from Rust. | C | 🟡 Holds up in part |
| [**Optimization Engine (OpEn, embedded nonconvex optimization solver)**](alphaville-optimization-engine.md) | Rust PANOC-based solver for embedded nonconvex optimization; 1.4 ms vs IPOPT's 8.2 ms on one small example in its 2020 paper, without hardware or matched accuracy. | D | 🟡 Holds up in part |
| [**globalopt (Rust translation of the 1989 GlobalMinimum Bayesian optimizers)**](audrism-globalopt.md) | Rust port of Mockus's 1989 GlobalMinimum optimizers that ran up to 12x slower than the wrapped Fortran until a translation bug was fixed, and only reaches near parity afterwards. | C | ❌ Doesn't hold up |
| [**haru_cmaes (CMA-ES optimizer, against the cmaes crate and Hansen's purecma)**](maulberto3-haru-cmaes.md) | CMA-ES crate whose 3.6x and 525x claims time a diagonal f32 run against full-covariance f64 and a Python process launch. | C | ❌ Doesn't hold up |
| [**hungarian (Kuhn-Munkres assignment solver)**](nwtnni-hungarian.md) | Hungarian-algorithm assignment solver whose own README says the pathfinding crate is significantly faster (2x to 16.5x in its table) and recommends using that instead. | C | ❌ Doesn't hold up |
