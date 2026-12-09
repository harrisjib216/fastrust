# nanoexpr (no_std math expression evaluator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A zero-allocation no_std expression evaluator that parses and evaluates formulas 7.7x to 12.7x faster than evalexpr in its own benchmark.

| | |
|---|---|
| **Beats** | evalexpr 13.1.0 (the most used expression-evaluator crate) and meval 0.2.0; fasteval 0.2.4, exmex 0.21.0 and exp-rs 0.2.0 also measured |
| **Claimed result** | Parse and evaluate per call (arithmetic / functions / variables): 290 / 270 / 160 ns vs 2220 / 3050 / 2030 ns for evalexpr 13.1.0, 1340 / 1330 / 700 ns for meval 0.2.0 and 420 / 650 / 340 ns for fasteval 0.2.4. Compiled once: 6 / 114 / 38 ns vs 4 / 4 / 49 ns for fasteval. |
| **Workload** | Three expressions parsed and evaluated from a string on every call: an arithmetic expression, a sin/cos expression, and a polynomial in two variables; then the same expressions compiled once and evaluated with new variable values. |
| **Metric** | median time per evaluation, and heap allocations |
| **Hardware** | Apple M2 Pro |
| **OS** | macOS |
| **Toolchain** | rustc 1.99.0, cargo run --release |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-13 |
| **Platforms** | Any no_std target (Cortex-M, RISC-V, WebAssembly) and desktops; C and C++ through a CMake project |
| **Install** | cargo add nanoexpr |
| **Links** | [repository](https://github.com/alixanneraud/nanoexpr) · [documentation](https://docs.rs/nanoexpr) · [benchmark](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md) |

## Verdict

Parsing and evaluating a formula on every call, nanoexpr is 7.7x to 12.7x faster than evalexpr and 4.4x to 4.9x faster than meval (derived from page data), and 1.4x to 2.4x faster than the fastest other crate, fasteval, with no heap allocation at all. When a formula is compiled once and re-evaluated, fasteval and exmex are as fast or faster, much faster on calls of built-in functions.

**Why tier A:** The comparison harness is in the repository's comparison directory, with the machine, rustc version and date stated and versions of every compared crate pinned.

## Use it when

- User-typed formulas on microcontrollers or in WebAssembly, where heap use must be zero and bounded
- Evaluating a formula once or a few times per input, where parse cost dominates

## Skip it when

- Re-evaluating one compiled formula that calls built-in functions many times: fasteval and exmex fold sin(0.5) at compile time (4 and 10 ns vs 114 ns)
- You need a small scripting language with strings, booleans and assignment (evalexpr)

## How it is fast

It evaluates while it parses, on the stack, without building a syntax tree or allocating strings, so a call does no heap work; a formula can also be compiled into a caller-provided buffer with constants folded.

## What it costs

- Numbers only: no strings, booleans or assignment
- The stack is the one resource it uses; deep nesting needs max_depth tuned on small devices

## Problems with the evidence

- All numbers are from the nanoexpr author, best of six runs on a busy machine
- One machine and three expressions
- nanoexpr's compiled form deliberately looks up functions at each evaluation, which costs it in the compiled comparison

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> | **nanoexpr** | **290 ns** | **270 ns** | **160 ns** |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | meval 0.2.0 | 1340 ns | 1330 ns | 700 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | evalexpr 13.1.0 | 2220 ns | 3050 ns | 2030 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | fasteval 0.2.4 | 420 ns | 650 ns | 340 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | **nanoexpr** | **6 ns** | **114 ns** | **38 ns** |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | fasteval 0.2.4 | 4 ns | 4 ns | 49 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> | exmex 0.21.0 | 10 ns | 10 ns | 37 ns |
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

> Measured on an Apple M2 Pro with rustc 1.99.0, in October 2026, as the best of six runs of the benchmark, while other work kept the machine busy.
>
> — [github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0…](https://github.com/alixanneraud/nanoexpr/blob/d7bacbebd49a0ef290592d33723f0e6e35538e80/README.md)

</details>
