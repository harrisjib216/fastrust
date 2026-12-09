# HVM1 (Higher-order Virtual Machine, interaction-net runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Interaction-net runtime for functional programs: beats GHC only with 8 threads or on λ-encoded code; usually 3x slower on one core.

| | |
|---|---|
| **Beats** | GHC (the Glasgow Haskell Compiler), single-threaded compiled Haskell running the same algorithm |
| **Claimed result** | Radix sort with 8 threads: '2.5x faster' than single-thread GHC; single core: 'from 50% faster to 3x slower' than GHC, 'usually 3x slower'; exponential speed-ups only on λ-encoded higher-order programs |
| **Workload** | Bubble sort, radix sort over immutable trees, λ-encoded arithmetic and other functional micro-programs, written identically in HVM and Haskell |
| **Metric** | run time (charts) |
| **Last commit** | 2024-02-07 |
| **Platforms** | Linux, macOS (Rust nightly) |
| **Install** | cargo install hvm1 |
| **Links** | [repository](https://github.com/HigherOrderCO/HVM1) · [documentation](https://docs.rs/hvm1) · [benchmark](https://github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86aa343c42d/README.md) |

## Verdict

The README's own FAQ says HVM is 'from 50% faster to 3x slower' than GHC on one core, and single-threaded HVM 'usually 3x slower'. The headline wins are 8-thread HVM vs single-thread GHC (2.5x on a parallel radix sort, with GHC not given par annotations) and asymptotic wins on λ-encoded, higher-order programs that GHC cannot fuse. Per-benchmark numbers exist only as charts, and HVM1 has been superseded by HVM2.

**Why tier D:** First-party; benchmark scripts are in the repo but the results are only in PNG charts, with no CPU, compiler flags or dates stated.

## Use it when

- Research into optimal reduction and automatic parallelism of pure functional programs

## Skip it when

- Production Haskell workloads: single-thread GHC is usually faster
- New projects: HVM1 is superseded by HVM2

## How it is fast

Evaluates programs as interaction nets: lazy, beta-optimal sharing without a garbage collector, with independent redexes reduced on all cores automatically.

## What it costs

- Untyped, limited language; no mutable arrays or ST monad equivalents

## Problems with the evidence

- Speedups compare multi-core HVM with single-core GHC without par annotations
- Results only in charts, no machine stated
- The crate is a 2024 republication of the original 2022 HVM code

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> With **8 threads**, HVM sorted a large list **2.5x faster** than GHC.
>
> — [github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86a…](https://github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86aa343c42d/README.md)

> No. For now, HVM seems to be from 50% faster to 3x slower in single thread performance, to even worse if the Haskell code exploits optimizations that HVM doesn't have yet (ST Monad, mutable arrays, inlining, loops).
>
> — [github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86a…](https://github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86aa343c42d/README.md)

> Notice all benchmarks include a line for single-threaded HVM execution, which is usually 3x slower than GHC.
>
> — [github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86a…](https://github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86aa343c42d/README.md)

> Keep in mind, once again, the benchmarks are NOT claiming that HVM is faster than GHC today.
>
> — [github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86a…](https://github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86aa343c42d/README.md)

> some cases, be exponentially (in the asymptotical sense) faster than alternatives, including Haskell's GHC.
>
> — [github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86a…](https://github.com/HigherOrderCO/HVM1/blob/7365a56cca56a5853c979755891cb86aa343c42d/README.md)

</details>
