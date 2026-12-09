# Sundance (proof-producing SMT solver for program verification)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SAT and SMT solvers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (CaDiCaL SAT solver; optional Z3 arithmetic backend)` · `Apache-2.0` · 🟢 active

> Small Rust SMT solver that always emits proofs; beats proof-producing Z3 and cvc5 at 1 s budgets on Verus queries, but default Z3 solves 99.8% to its 90%.

| | |
|---|---|
| **Beats** | Z3 5.3.0 (with and without proof production) with each verifier's own options, cvc5 1.4.2 in its developers' recommended configuration, and Alt-Ergo 2.4.3 |
| **Claimed result** | Solved within 1 s (Verus development / held-out): Sundance 70.3% / 75.4% vs Z3 with proofs 67.5% / 62.1%, cvc5 64.4% / 60.7%, Alt-Ergo 60.2% / 54.1%. Within 60 s: Sundance 83.0% / 90.2% vs cvc5 88.4% / 95.3%, Z3 with proofs 91.8% / 97.7%, Alt-Ergo 79.8% / 82.8%; Z3 without proofs 99.8% |
| **Workload** | SMT queries from Verus (development and held-out sets), Dafny and F* (Mariposa suite), 21,531 queries in total; 60 s timeout, only unsat answers counted, 150 queries in parallel. |
| **Metric** | share of queries solved within a time budget |
| **Hardware** | AWS EC2 m7i.48xlarge (2x Intel Xeon Platinum 8488C, 192 hardware threads, 743 GB RAM) |
| **Toolchain** | Z3 5.3.0, cvc5 1.4.2 (git 282d5e0), Alt-Ergo 2.4.3; Rust toolchain not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any platform with Rust and a C++ compiler for CaDiCaL |
| **Install** | Build from source with cargo (git submodules); not published on crates.io |
| **Links** | [repository](https://github.com/yaspar-org/Sundance-SMT) · [benchmark](https://arxiv.org/html/2611.05668v1) |

## Verdict

The speed claim is narrow. Within a 1 s budget Sundance solved 70.3% and 75.4% of the Verus development and held-out queries, ahead of Z3 with proofs (67.5%, 62.1%), cvc5 (64.4%, 60.7%) and Alt-Ergo, and the paper says it is faster than every solver except Z3 without proofs at short budgets. But the default Z3, without proofs, solves 99.8% of both sets, and at 60 s Sundance (83.0%, 90.2%) trails cvc5 and Z3 with proofs. The fair framing is a small (26-38x fewer lines than Z3/cvc5), always-proof-producing solver that is competitive with other proof-producing solvers on easy queries, not a faster replacement for Z3. The authors note the benchmarks are biased towards Z3, since the verifiers' encodings were tuned for it.

**Why tier C:** First-party. The paper states the EC2 instance, solver versions and options, timeouts and benchmark sources, but not the Rust toolchain, and Sundance's own benchmark scripts are not described.

## Use it when

- You need checkable proofs (eDRAT) for every unsat answer from a verifier backend
- Research on co-designing verifiers and solvers with a small, modular codebase

## Skip it when

- You just need the most queries solved: Z3 without proofs solved 99.8%
- Queries using bit-vectors, nonlinear arithmetic or strings, which Sundance does not support

## How it is fast

Does minimal preprocessing before handing the Boolean structure to CaDiCaL, with congruence closure, linear arithmetic, datatypes and pattern-based quantifier instantiation as theory modules; this favours the many easy queries that verifiers issue, at the cost of Z3's mature instantiation heuristics on hard ones.

## What it costs

- Always produces proofs, which costs time compared with a non-proof solver
- Narrower theory support than Z3 or cvc5

## Problems with the evidence

- First-party evaluation; benchmarks come from Z3-tuned verifiers
- The short-budget lead is over proof-producing configurations only

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> At short time budgets, Sundance is faster than every solver except Z3 without proofs. Within 1 s, it solves 70.3% of the development set and 75.4% of the held-out set, compared with 67.5% and 62.1% for Z3 with proofs, 64.4% and 60.7% for cvc5, and 60.2% and 54.1% for Alt-Ergo.
>
> — [arxiv.org/html/2611.05668v1](https://arxiv.org/html/2611.05668v1)

> Within 60 s, Sundance solves 83.0% of the development set, compared with 88.4% for cvc5, 91.8% for Z3 with proofs, and 79.8% for Alt-Ergo; on the held-out set, the corresponding numbers are 90.2%, 95.3%, 97.7%, and 82.8%. Z3 without proofs solves 99.8% of both sets.
>
> — [arxiv.org/html/2611.05668v1](https://arxiv.org/html/2611.05668v1)

> Z3 without proofs solves nearly every query, which is expected: each query comes from a project that was already verified with Z3, so Z3 solves it by construction.
>
> — [arxiv.org/html/2611.05668v1](https://arxiv.org/html/2611.05668v1)

> On 21,531 queries from Verus, Dafny, and F ⋆ , Sundance is comparable to existing solvers, with 26–38 × \times fewer lines of code than Z3 and cvc5.
>
> — [arxiv.org/html/2611.05668v1](https://arxiv.org/html/2611.05668v1)

> All experiments run on an AWS EC2 m7i.48xlarge instance (2 × \times Intel Xeon Platinum 8488C, 192 hardware threads, 743 GB RAM), with 150 queries solved in parallel. Each query has a 60 s wall-clock timeout, and counts as solved only if the solver returns unsat .
>
> — [arxiv.org/html/2611.05668v1](https://arxiv.org/html/2611.05668v1)

> We compare against Z3 5.3.0 [ 35 ] , cvc5 1.4.2 (git 282d5e0 ) [ 7 ] , and Alt-Ergo 2.4.3 [ 26 ] .
>
> — [arxiv.org/html/2611.05668v1](https://arxiv.org/html/2611.05668v1)

> An SMT solver for program verification with support for uninterpreted functions, linear integer arithmetic, and quantifier instantiation.
>
> — [github.com/yaspar-org/Sundance-SMT/blob/83cf0c37ce3fe68f6e49981bce0…](https://github.com/yaspar-org/Sundance-SMT/blob/83cf0c37ce3fe68f6e49981bce00f584c65cd744/README.md)

</details>
