# Numerical optimization and LP/MILP solvers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** argmin for nonlinear optimization; HiGHS (via the highs crate) for LP/MILP.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Basin (numerical optimization)**](jolars-basin.md) | Pure-Rust optimization library modelled on argmin; 1.3-5x faster on scalar solves and 3.5x on dense BFGS in its author's benchmarks, level on L-BFGS. | C | ✅ Holds up |
| [**microlp (LP/MILP solver)**](specy-microlp.md) | Pure-Rust LP/MILP solver (a fork of minilp) that beats HiGHS on small LPs and some MILPs in its own suite, but loses on harder MILPs and to SCIP. | C | 🟡 Holds up in part |
