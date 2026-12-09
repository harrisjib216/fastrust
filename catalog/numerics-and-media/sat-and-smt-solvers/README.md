# SAT and SMT solvers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Z3 (or cvc5) for SMT; CaDiCaL or MiniSat for SAT.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**STLSat (Signal Temporal Logic satisfiability checker)**](zamponimarco-stlsat.md) | Sound Rust tableau (plus SMT and FOL engines) for STL satisfiability; 100x faster than the Python STLTree on small requirement sets but times out on the largest ones STLTree solves. | C | 🟡 Holds up in part |
| [**Sundance (proof-producing SMT solver for program verification)**](yaspar-org-sundance-smt.md) | Small Rust SMT solver that always emits proofs; beats proof-producing Z3 and cvc5 at 1 s budgets on Verus queries, but default Z3 solves 99.8% to its 90%. | C | 🟡 Holds up in part |
| [**rlfsc (LFSC proof checker)**](alex-ozdemir-rlfsc.md) | Rust re-implementation of the LFSC proof checker that tokenizes faster but checks proofs about 30% slower than the C++ original. | C | ❌ Doesn't hold up |
