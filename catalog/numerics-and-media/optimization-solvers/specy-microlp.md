# microlp (LP/MILP solver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pure-Rust LP/MILP solver (a fork of minilp) that beats HiGHS on small LPs and some MILPs in its own suite, but loses on harder MILPs and to SCIP.

| | |
|---|---|
| **Beats** | HiGHS through the highs crate 2.4, single-threaded with a zero MIP gap; SCIP and Clarabel (via good_lp) alongside |
| **Claimed result** | i7-10750H, Windows, microlp vs HiGHS: netlib afiro 0.1 ms vs 2.1 ms, sc50a 0.4 ms vs 2.5 ms, brandy 9.1 ms vs 22.7 ms; MIPLIB 3 p0033 15.1 ms vs 195.7 ms, gt2 3.03 s vs 309.6 ms (9.76x slower), bell3a 11.97 s vs 3.16 s; MILPBench CFL_easy_instance_12 32.0 ms vs 17.32 s, BIP_easy_instance_10 5.43 s vs 34.60 s (SCIP 1.78 s). Proved optima: microlp 29, HiGHS 30, SCIP 31 of 35. |
| **Workload** | 35 LP and MILP instances from netlib, MIPLIB 3 and MILPBench; each (instance, solver) pair in a fresh process with a 300 s budget, timing model construction plus solve (not file parsing), fastest of up to 5 runs for solves under 200 ms, every solution re-checked. |
| **Metric** | wall time to proven optimum; count of instances solved |
| **Hardware** | Intel Core i7-10750H (12 threads available; rivals run single-threaded) |
| **OS** | Windows x86_64 |
| **Toolchain** | cargo run -p microlp-benchmark --release; highs crate 2.4.0, good_lp 1.15.2; rustc not stated |
| **Measured** | 2026-07-11 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target including WebAssembly (pure Rust); MSRV 1.88 |
| **Install** | cargo add microlp |
| **Links** | [repository](https://github.com/Specy/microlp) · [documentation](https://docs.rs/microlp) · [benchmark](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md) |

## Verdict

On the 35-instance suite (July 2026, i7-10750H, Windows) microlp beat HiGHS on every netlib LP, but those solve in 0.1 to 9.1 ms where HiGHS spends at least 2.1 ms, so fixed overhead decides them. On MILPs it ranged from 541x faster (two facility-location instances, 32 ms vs 17.3 s) to 9.76x slower (gt2), SCIP was faster than microlp on 9 of the 16 MILPs that any solver proved optimal, and microlp proved fewer optima (29) than HiGHS (30) or SCIP (31). The report predates the current 0.7-0.9 releases.

**Why tier C:** First-party; the benchmark harness and instances are in the repository with the machine stated, but the measured code was a commit plus uncommitted changes, no rustc version is given, and it ran on one Windows laptop.

## Use it when

- Many small LPs or modest MILPs solved in-process, where a C++ solver's per-call overhead is a large share of the time
- You need a pure-Rust solver for WebAssembly or to avoid building HiGHS/CBC with cmake and a C++ toolchain

## Skip it when

- Hard MILPs: HiGHS or SCIP proved more instances, and SCIP was faster on most of the hard MIPLIB ones
- Large LPs, which the netlib subset here (at most 480 columns) does not cover

## How it is fast

A dual/primal simplex on sparse LU factorizations with presolve, inside a branch-and-bound for integer variables, all in-process Rust with no model translation layer. On small problems it avoids the per-solve setup of a large C++ solver, which is where most of its LP wins come from; on some structured MILPs its search happens to close the gap far sooner than HiGHS.

## What it costs

- The README disclaims any guarantee that solutions are optimal or that the solver is bug-free
- One instance (vpm1) ended with a gap of 8.08% after 300 s where HiGHS and SCIP finished in 202 ms and 12.5 ms

## Problems with the evidence

- The report itself says it predates 0.7.0 and does not describe the current release
- Measured from a commit plus uncommitted changes on one Windows laptop, no compiler version
- Rivals were forced single-threaded with an exact gap, matching microlp's defaults rather than how HiGHS or SCIP are usually run
- LP wins are on instances solved in milliseconds, where process-independent setup costs dominate
- Benchmark run and written up by microlp's maintainers
- solver-arena, by the author of the competing feasible solver, ran microlp 0.7.0 and HiGHS 1.16.0 single-threaded on an Apple M5 Pro (data generated 2026-12-03); in its per-problem data (numbers from page data) microlp was faster only on the tiny afiro LP and 4x to 74x slower on the eight larger Netlib and Kennington LPs, and it timed out at 30 s on 6 of 14 MIPLIB 2017 instances where HiGHS timed out on 2, though it was faster on flugpl, gr4x6, dcmulti and misc07.

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-10</summary>

> This report measures the revision recorded below. It predates 0.7.0 and does not describe its performance.
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> microlp measured against other open-source solvers on the 35 LP/MILP instances vendored for the
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> Each (instance, solver) pair runs in a fresh process with a 300 s budget. The measured time covers building the solver's native model from the parsed instance plus solving it; file parsing is excluded.
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> Rival solvers run single-threaded with relative MIP gap 0, i.e. they must prove exact optimality just like microlp's default.
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | Date | 2026-07-11 (UTC) | | Machine | Intel(R) Core(TM) i7-10750H CPU @ 2.60GHz (12 threads available) | | OS | windows x86_64 | | microlp | commit 825191b + uncommitted changes |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | microlp | 29 | 6 | 0 | | highs | 30 | 4 | 1 | | scip | 31 | 4 | 0 |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | hard/miplib3/gt2 | MILP | 3.03 s | 309.6 ms | 9.76× |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | hard/miplib3/bell3a | MILP | 123 | 133 | 71 | 347 | 11.97 s | 3.16 s | 1.25 s | n/a |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | hard/miplib3/vpm1 | MILP | 234 | 378 | 168 | 749 | feasible, gap 8.08% | 202.0 ms | 12.5 ms | n/a |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | hard/netlib/brandy | LP | 220 | 249 | 0 | 2148 | 9.1 ms | 22.7 ms | 24.0 ms | 5.9 ms |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | medium/milpbench/CFL_easy_instance_12 | MILP | 800 | 160400 | 148800 | 320400 | 32.0 ms | 17.32 s | 959.0 ms | n/a |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | medium/miplib3/p0033 | MILP | 16 | 33 | 33 | 98 | 15.1 ms | 195.7 ms | 24.4 ms | n/a |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | medium/netlib/afiro | LP | 27 | 32 | 0 | 83 | 0.1 ms | 2.1 ms | 3.8 ms | 0.2 ms |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | medium/netlib/sc50a | LP | 50 | 48 | 0 | 130 | 0.4 ms | 2.5 ms | 3.9 ms | 0.4 ms |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> | xhard/milpbench/BIP_easy_instance_10 | MILP | 2900 | 40810 | 40000 | 842400 | 5.43 s | 34.60 s | 1.78 s | n/a |
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/BENCHMARK.md)

> I cannot guarantee that the solver always gives optimal solutions (nor that it is bug free)
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/README.md)

> highs = { version = "2.4.0", optional = true }
>
> — [github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b176…](https://github.com/Specy/microlp/blob/404dbe523a3cdc1018f6ca997304d91b6b1765e4/benchmark/Cargo.toml)

> > **Disclosure:** Created and maintained by the author of [feasible](https://github.com/cgaray/feasible).
>
> — [github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c…](https://github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c52a641ff4/README.md)

> | [HiGHS](https://highs.dev) | 1.16.0 | **WASM + Native** | C++ | MIT | LP, QP, MIP |
>
> — [github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c…](https://github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c52a641ff4/README.md)

> | [microlp](https://github.com/Specy/microlp) | 0.7.0 | **WASM + Native** | Rust | MIT | LP, MIP |
>
> — [github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c…](https://github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c52a641ff4/README.md)

> Every native solver (`libhighs`, `libglpk`, `libCbc`, `russcip`, `feasible`, `clarabel`, `microlp`, `lpsolve`) is called in-process with model construction excluded from timing (`threads=1`, `mip_rel_gap=1e-4`, `timeout=30s`, median of 3 for solves <= 250 ms).
>
> — [github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c…](https://github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c52a641ff4/README.md)

> Apple M5 Pro (18 cores, 48 GB RAM, macOS 27.2.1)
>
> — [github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c…](https://github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c52a641ff4/site/data/benchmarks.json)

> 2026-12-03
>
> — [github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c…](https://github.com/cgaray/solver-arena/blob/f12ccf1b0e1a85c27028a4d0e54506c52a641ff4/site/data/benchmarks.json)

</details>
