# SAT and SMT solvers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Z3 (or cvc5) for SMT; CaDiCaL or MiniSat for SAT.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Sundance (proof-producing SMT solver for program verification)**](yaspar-org-sundance-smt.md) | Small Rust SMT solver that always emits proofs; beats proof-producing Z3 and cvc5 at 1 s budgets on Verus queries, but default Z3 solves 99.8% to its 90%. | C | 🟡 Holds up in part |
