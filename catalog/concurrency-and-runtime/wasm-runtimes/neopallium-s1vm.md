# s1vm (safe-Rust WebAssembly interpreter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> Proof-of-concept closure-compiling Wasm interpreter in safe Rust; 2.6x faster than 2021 wasmi on recursive fib, a version of wasmi long since replaced.

| | |
|---|---|
| **Beats** | wasmi, the Rust WebAssembly interpreter, in its April 2021 version (Wasm3 in C alongside) |
| **Claimed result** | fib.wasm 35: s1vm 1.29 seconds vs wasmi 3.31 seconds (Wasm3 0.66 seconds); fib.wasm 41: s1vm 22.5 seconds vs wasmi 57.6 seconds (Wasm3 9.8 seconds). About 2.6x faster than wasmi and 2x slower than Wasm3 (ratios derived from page data) |
| **Workload** | Recursive Fibonacci (fib.wasm) with n = 35 and n = 41, run to completion |
| **Metric** | Wall-clock seconds |
| **Measured** | 2021-04-30 |
| **Last commit** | 2022-05-08 |
| **Platforms** | Any Rust target (100% safe Rust, no JIT) |
| **Install** | cargo add s1vm |
| **Links** | [repository](https://github.com/Neopallium/s1vm) · [documentation](https://docs.rs/s1vm) · [benchmark](https://github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260bc8f17/README.md) |

## Verdict

The README's one benchmark, recursive fib in April 2021, had s1vm at 1.29 s against 3.31 s for wasmi (fib 35) and 22.5 s against 57.6 s (fib 41), about 2.6x, while Wasm3 was about 2x faster than s1vm (derived from page data). That wasmi has since been rewritten twice; in Wasmi's own 2024 CoreMark table v0.32 scores 1457 to 2979 against Wasm3's 1309 to 3831 on x86 machines, close to the interpreter s1vm trailed by 2x. s1vm itself stayed a proof of concept: it cannot call host functions, some opcodes are unimplemented, and the last commit was in May 2022.

**Why tier C:** First-party timings of one recursive fib module with no machine, versions or method; the Wasmi comparison point comes from a later first-party Wasmi post.

## Use it when

- You are studying interpreter designs in safe Rust (closure compilation instead of a dispatch loop)

## Skip it when

- You need a working Wasm runtime: s1vm cannot call host functions and has unimplemented opcodes
- You need speed: current Wasmi, Wasm3 or a JIT runtime are maintained and measured on broader suites

## How it is fast

Instead of a dispatch loop over opcodes, each function is 'compiled' into a tree of nested closures, with an input stack at compile time folding local.get/const operands into the operation that consumes them, so fewer pushes and pops and fewer unpredictable jumps happen at run time.

## What it costs

- Closure trees use more memory than flat bytecode
- No pause/resume or resource limits yet, though both are listed as goals

## Problems with the evidence

- One benchmark (recursive fib), no hardware, OS, wasmi version or build flags
- Measured against the April 2021 wasmi; Wasmi rewrote its engine in 2022 and moved to a register-based IR in v0.32 (2024)
- Wasmi notes its v0.32 rewrite did not much change call-intense recursive fib, so the old gap may partly survive on this one workload; nobody has re-measured

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Right now it is a Proof of Concept for trying out some ideas for making a fast VM interpreter in safe Rust (no JIT, no unsafe).
>
> — [github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260b…](https://github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260bc8f17/README.md)

> - fib.wasm 35   - wasm3 - 0.66 seconds   - s1vm  - 1.29 seconds   - wasmi - 3.31 seconds
>
> — [github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260b…](https://github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260bc8f17/README.md)

> - fib.wasm 41   - wasm3 -  9.8 seconds   - s1vm  - 22.5 seconds   - wasmi - 57.6 seconds
>
> — [github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260b…](https://github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260bc8f17/README.md)

> - [ ] - Support calling host functions.
>
> — [github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260b…](https://github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260bc8f17/README.md)

> - [ ] src/compiler.rs - Implement missing compiler opcodes.
>
> — [github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260b…](https://github.com/Neopallium/s1vm/blob/d5ae0794148882846c93e80ccd780e4260bc8f17/README.md)

> This is why starting with version 0.32 Wasmi now uses a register-based IR to drive its execution.
>
> — [wasmi-labs.github.io/blog/posts/wasmi-v0.32/](https://wasmi-labs.github.io/blog/posts/wasmi-v0.32/)

> Wasmi v0.31 657 944 884 1759 Wasmi v0.32 1457 1779 1577 2979 Tinywasm 235 339 592 772 Wasm3 1309 1999 2931 3831
>
> — [wasmi-labs.github.io/blog/posts/wasmi-v0.32/](https://wasmi-labs.github.io/blog/posts/wasmi-v0.32/)

> Wasmi v0.32 has not significantly improved over v0.31 in this test case.
>
> — [wasmi-labs.github.io/blog/posts/wasmi-v0.32/](https://wasmi-labs.github.io/blog/posts/wasmi-v0.32/)

</details>
