# revmc (EVM bytecode to native code compiler for revm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust with LLVM (C++) as the code generator` · `MIT OR Apache-2.0` · 🟢 active

> Ahead-of-time and JIT compiler from EVM bytecode to native code for revm: 1.85x-19x faster than the interpreter in microbenchmarks, 1-10% on real L1 sync.

| | |
|---|---|
| **Beats** | revm's bytecode interpreter, running the same contracts |
| **Claimed result** | Compiled vs interpreted revm: 1.85x to 19x across the benchmarks; Fibonacci 19x; WETH and Counter 1.85x-2.77x; Reth historical execution stage on Ethereum L1: O(1-10%) depending on the block range |
| **Workload** | Criterion benchmarks of single contract calls (a Fibonacci loop, WETH and a Counter contract, among others) compiled ahead of time in blocking mode and run through revm, compared with revm's interpreter; and Reth's execution stage (reth stage run execution) over historical Ethereum blocks. |
| **Metric** | time per call; sync stage time |
| **Toolchain** | LLVM through the inkwell crate; versions not stated |
| **Measured** | 2024-06 |
| **Last commit** | 2026-10-10 |
| **Platforms** | Linux and macOS; Windows is not supported; needs an LLVM installation to build |
| **Install** | Git dependency on the repository (crates.io has only revmc 0.1.0 from June 2024), with LLVM installed; plugged into revm through a custom EVM |
| **Links** | [repository](https://github.com/paradigmxyz/revmc) · [documentation](https://docs.rs/revmc) · [benchmark](https://paradigm.xyz/2024/06/revmc) |

## Verdict

Paradigm reported compiled contracts running 1.85x to 19x faster than revm's interpreter in its own Criterion microbenchmarks (19x on a Fibonacci loop, 1.85x to 2.77x on WETH and Counter calls), with the per-benchmark times only in a chart. On real Ethereum history the gain was O(1-10%) in Reth's execution stage, because most mainnet work is state access rather than computation, and the project is still labeled experimental two years later.

**Why tier D:** First-party; the ratios are in text but the timings are only a chart image, with no hardware, LLVM or rustc versions stated, from June 2024.

## Use it when

- Compute-heavy contracts called often, such as on L2s or in simulation and MEV searchers where the same hot contracts run millions of times
- You can precompile a known set of trusted contracts ahead of time

## Skip it when

- Ordinary Ethereum mainnet sync or validation, where state access dominates and the gain was 1-10%
- You cannot add an LLVM build dependency or need Windows
- You need production-hardened execution: the README still calls it experimental

## How it is fast

revmc analyzes EVM bytecode into its own IR, applies EVM-specific optimizations, and lowers it through LLVM to native machine code, removing per-opcode dispatch, keeping stack values in registers, and letting LLVM use native 256-bit integer operations and auto-vectorization. Compiled contracts can be cached on disk and swapped in for interpreted execution. Host operations (storage reads and writes, balance and code lookups) cannot be compiled away, which caps the gain on typical transactions.

## What it costs

- Compilation time and on-disk native code per contract
- JIT compilation of untrusted bytecode raises JIT-bomb and code-execution concerns, which is why ahead-of-time compilation of trusted contracts is recommended

## Problems with the evidence

- First-party microbenchmarks from June 2024, with timings in an image and no hardware or versions
- The 19x case is a pure-computation loop; the post notes LLVM is poor at optimizing divisions, so division-heavy code gains less
- Paradigm says it resumed work on revmc in 2026 for Reth; no newer numbers are published

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Today, we’re excited to open source revmc , a compiler for lowering EVM Bytecode into native code, demonstrating anywhere from 1.85x to 19x improvements in various realistic EVM benchmarks.
>
> — [paradigm.xyz/2024/06/revmc](https://paradigm.xyz/2024/06/revmc)

> Fibonacci exhibits a 19x improvement , which is representative of computationally heavy workloads.
>
> — [paradigm.xyz/2024/06/revmc](https://paradigm.xyz/2024/06/revmc)

> Given host operations cannot be accelerated with a bytecode compiler, a 1.85x-2.77x improvement is great!
>
> — [paradigm.xyz/2024/06/revmc](https://paradigm.xyz/2024/06/revmc)

> Because most of the historical sync’s workload on L1 is not compute-heavy, we saw less impressive results, O(1-10%) depending on the block range.
>
> — [paradigm.xyz/2024/06/revmc](https://paradigm.xyz/2024/06/revmc)

> LLVM is unfortunately not great at optimizing divisions, so code that’s heavy in such or similar operations may not see as great benefit.
>
> — [paradigm.xyz/2024/06/revmc](https://paradigm.xyz/2024/06/revmc)

> Experimental [JIT] and [AOT] compiler for the [Ethereum Virtual Machine][EVM].
>
> — [github.com/paradigmxyz/revmc/blob/6860b6f7bbda09b3c4dd0cf6571a97e3d…](https://github.com/paradigmxyz/revmc/blob/6860b6f7bbda09b3c4dd0cf6571a97e3df7cd08d/README.md)

> - Linux or macOS, Windows is not supported
>
> — [github.com/paradigmxyz/revmc/blob/6860b6f7bbda09b3c4dd0cf6571a97e3d…](https://github.com/paradigmxyz/revmc/blob/6860b6f7bbda09b3c4dd0cf6571a97e3df7cd08d/README.md)

> including AOT/JIT execution via revmc , which we recently started working on again
>
> — [paradigm.xyz/2026/04/releasing-reth-2-0](https://www.paradigm.xyz/2026/04/releasing-reth-2-0)

</details>
