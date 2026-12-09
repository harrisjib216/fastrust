# Numerical optimization and LP/MILP solvers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** argmin for nonlinear optimization; HiGHS (via the highs crate) for LP/MILP.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Clarabel (interior-point conic optimization solver)**](oxfordcontrol-clarabel-rs.md) | Rust interior-point conic solver (CVXPY's LP/SOCP default); in its paper fastest on QP sets, 15x ahead of ECOS and 33x of MOSEK on Maros-Meszaros, but behind Gurobi/MOSEK on some LP and cone sets. | A | ✅ Holds up |
| [**Basin (numerical optimization)**](jolars-basin.md) | Pure-Rust optimization library modelled on argmin; 1.3-5x faster on scalar solves and 3.5x on dense BFGS in its author's benchmarks, level on L-BFGS. | C | ✅ Holds up |
| [**microlp (LP/MILP solver)**](specy-microlp.md) | Pure-Rust LP/MILP solver (a fork of minilp) that beats HiGHS on small LPs and some MILPs in its own suite, but loses on harder MILPs and to SCIP. | C | 🟡 Holds up in part |
