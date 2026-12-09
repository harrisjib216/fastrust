# Differential equations

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** SUNDIALS CVODE/IDA through bindings, or SciPy solve_ivp.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**diffsol (ODE and DAE solvers)**](martinjrobins-diffsol.md) | Pure-Rust ODE/DAE solver library with BDF and SDIRK methods; roughly SUNDIALS-speed on small stiff problems, faster on large heat2d grids, up to 2 times slower on others. | C | 🟡 Holds up in part |
