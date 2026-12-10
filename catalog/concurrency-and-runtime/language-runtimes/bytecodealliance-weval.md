# weval (WebAssembly partial evaluator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (transforms interpreters written in C or C++ and compiled to Wasm)` · `Apache-2.0 WITH LLVM-exception` · 🟢 active

> Partial evaluator that turns an existing C/C++ interpreter compiled to Wasm into an ahead-of-time compiler, 2.17x faster on SpiderMonkey and 1.84x on PUC Lua in its authors' PLDI paper.

| | |
|---|---|
| **Beats** | The same interpreter compiled to Wasm without weval: SpiderMonkey's Portable Baseline interpreter with inline caches, and the PUC-Rio Lua interpreter, both run on Wasmtime |
| **Claimed result** | SpiderMonkey interpreter tier on Octane: 2.17x; PUC-Rio Lua interpreter: 1.84x (interpreter-heavy microbenchmarks); README: 3-5x over SpiderMonkey's generic interpreter |
| **Workload** | Octane JavaScript benchmark suite on SpiderMonkey compiled to Wasm, with JS bytecode ahead-of-time specialized by weval; simple interpreter-heavy Lua benchmarks on PUC-Rio Lua compiled to Wasm |
| **Metric** | throughput (inverse run time), mean across Octane |
| **Toolchain** | Wasm modules run on Wasmtime |
| **Measured** | 2024-11 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any host that runs the weval CLI; output is a Wasm module |
| **Install** | cargo install weval |
| **Links** | [repository](https://github.com/bytecodealliance/weval) · [documentation](https://docs.rs/weval) · [benchmark](https://arxiv.org/abs/2411.10559) |

## Verdict

The PLDI 2025 paper measures a 2.17x mean speedup on Octane over SpiderMonkey's interpreter-with-ICs tier inside Wasm, and 1.84x on the PUC-Rio Lua interpreter, and the tool is in production use for ahead-of-time JavaScript compilation. The gain is against an interpreter running in a Wasm sandbox, not against a native JIT, which the paper shows is still much faster.

**Why tier C:** Peer-reviewed paper by weval's own authors with open-source code; the CPU and toolchain used for the Octane runs are not stated beyond a 12-core machine.

## Use it when

- You run a bytecode interpreter inside Wasm (no JIT possible) and can annotate its dispatch loop
- You want ahead-of-time compiled JavaScript or Lua on a Wasm platform such as edge compute

## Skip it when

- You can run a native JIT: the paper shows fully optimized native SpiderMonkey far ahead of any Wasm configuration
- The hot path is in a part of the engine weval doesn't specialize, such as the regex engine

## How it is fast

Given an interpreter annotated with a few intrinsics, weval specializes the interpreter's basic-block IR on a concrete bytecode (a first Futamura projection), replacing the dispatch loop with the program's own control flow and keeping virtualized operand-stack and local slots in registers instead of memory.

## What it costs

- Requires annotating the interpreter with weval intrinsics and building it for Wasm
- Ahead-of-time specialization takes minutes for large code bases and grows the module

## Problems with the evidence

- First-party paper; hardware for the Octane runs isn't given
- The Lua result comes from a few trivial interpreter-heavy benchmarks after a three-hour port
- The README's 3-5x is relative to the generic interpreter, a slower baseline than the paper's 2.17x comparison

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> We show the effectiveness of this new tool by applying it to the interpreter tier of an existing industrial JavaScript engine, SpiderMonkey, yielding $2.17\times$ speedups, and the PUC-Rio Lua interpreter, yielding $1.84\times$ speedups with only three hours' effort.
>
> — [arxiv.org/abs/2411.10559](https://arxiv.org/abs/2411.10559)

> The speedup of our approach is properly seen as the delta from Interp + ICs to wevaled + state opt.
>
> — [arxiv.org/html/2411.10559v1](https://arxiv.org/html/2411.10559v1)

> all as Wasm modules running on Wasmtime
>
> — [arxiv.org/html/2411.10559v1](https://arxiv.org/html/2411.10559v1)

> Some trivial interpreter-heavy benchmarks produce the expected results
>
> — [arxiv.org/html/2411.10559v1](https://arxiv.org/html/2411.10559v1)

> Note that we do not intend to compare weval’d code inside a Wasm module directly to the native code – it encounters some overhead due to the Wasm sandbox
>
> — [arxiv.org/html/2411.10559v1](https://arxiv.org/html/2411.10559v1)

> providing 3-5x speedups over the generic interpreter.
>
> — [github.com/bytecodealliance/weval/blob/5d61c0d51c65c4bdf019cdd6516e…](https://github.com/bytecodealliance/weval/blob/5d61c0d51c65c4bdf019cdd6516ecffb55d22ecb/README.md)

</details>
