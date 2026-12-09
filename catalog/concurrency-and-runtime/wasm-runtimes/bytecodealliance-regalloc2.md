# regalloc2 (Cranelift's register allocator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 WITH LLVM-exception` · 🟢 active

> Backtracking register allocator, ported from IonMonkey, that replaced regalloc.rs in Cranelift in 2022: about 20% faster compiles and up to 10-20% faster generated code.

| | |
|---|---|
| **Beats** | regalloc.rs, the register allocator Cranelift used before 0.84 (Wasmtime 0.36 and earlier) |
| **Claimed result** | Overall compiler speed improved by "20%-ish", generated code up to 10-20% faster on register-pressure-impacted Wasmtime benchmarks, and up to 7% faster runtime for code compiled by rustc_codegen_cranelift, against regalloc.rs at the Cranelift 0.84 / Wasmtime 0.37 switch |
| **Workload** | Wasmtime compile-time and generated-code benchmarks, and programs compiled by rustc_codegen_cranelift, before and after the allocator switch (per-benchmark data is in the linked Wasmtime issue and pull request) |
| **Metric** | compile time and generated-code run time (relative %) |
| **Toolchain** | Cranelift 0.84 / Wasmtime 0.37 |
| **Measured** | 2022-06 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target (a library for code generators) |
| **Install** | cargo add regalloc2 (comes automatically with Cranelift and Wasmtime) |
| **Links** | [repository](https://github.com/bytecodealliance/regalloc2) · [documentation](https://docs.rs/regalloc2) · [benchmark](https://cfallin.org/blog/2022/06/09/cranelift-regalloc2/) |

## Verdict

The author reports that moving Cranelift from regalloc.rs to regalloc2 improved overall compile speed by about 20%, generated code by up to 10-20% on register-pressure-heavy Wasmtime benchmarks, and rustc_codegen_cranelift output by up to 7%, with fewer compile-time outliers. It became the default in Cranelift 0.84 / Wasmtime 0.37 and still is, so the default has absorbed it.

**Why tier C:** First-party blog post by the allocator's author; the figures are rounded summaries ("20%-ish", "up to") whose underlying measurements sit in Wasmtime issue and pull-request comments rather than on the page, and no hardware or benchmark list is given.

## Use it when

- You are writing a compiler backend or JIT in Rust and need a production-grade register allocator
- You are still on a Cranelift or Wasmtime release older than 0.84 / 0.37: upgrading picks it up

## Skip it when

- You use a current Cranelift or Wasmtime: it is already the default, so there is nothing to switch
- Your JIT must compile as fast as possible regardless of code quality, where a simpler single-pass allocator is cheaper to run

## How it is fast

It works on SSA-form virtual registers, builds live ranges and merges them into bundles, then allocates bundles by priority with backtracking, evicting and splitting lower-priority bundles; compact data structures keep the allocator itself fast, and better assignments mean fewer spills and moves in the generated code.

## What it costs

- A backtracking allocator costs more to run than linear-scan or single-pass allocation on very large functions
- Clients must supply SSA-form code with explicit operand constraints, which shapes their IR

## Problems with the evidence

- 2022 numbers against an allocator that is no longer in use; they describe the switch, not a choice available today
- Summary figures only; the per-benchmark data is on GitHub pages linked from the post
- regalloc2 has changed a great deal since (now 0.15.x), so current behavior may differ from the 2022 figures

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> and Cranelift 0.84 and the concurrently released Wasmtime 0.37 use it by default.
>
> — [cfallin.org/blog/2022/06/09/cranelift-regalloc2/](https://cfallin.org/blog/2022/06/09/cranelift-regalloc2/)

> show that it generally improves overall compiler speed (which was and is dominated by regalloc time) by 20%-ish, and generated code performance improves on register pressure-impacted benchmarks up to 10-20% in Wasmtime.
>
> — [cfallin.org/blog/2022/06/09/cranelift-regalloc2/](https://cfallin.org/blog/2022/06/09/cranelift-regalloc2/)

> runtime performance improved by up to 7%. The allocator seems to have generally fewer compile-time outliers than our previous allocator
>
> — [cfallin.org/blog/2022/06/09/cranelift-regalloc2/](https://cfallin.org/blog/2022/06/09/cranelift-regalloc2/)

> This is a register allocator that started life as, and is about 50% still, a port of IonMonkey's backtracking register allocator to Rust.
>
> — [github.com/bytecodealliance/regalloc2/blob/6da53c91a259fd4a9ef55c14…](https://github.com/bytecodealliance/regalloc2/blob/6da53c91a259fd4a9ef55c1459f2818a3cb4bdde/README.md)

</details>
