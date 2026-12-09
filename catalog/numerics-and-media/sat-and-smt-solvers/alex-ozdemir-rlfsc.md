# rlfsc (LFSC proof checker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SAT and SMT solvers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Rust re-implementation of the LFSC proof checker that tokenizes faster but checks proofs about 30% slower than the C++ original.

| | |
|---|---|
| **Beats** | The original C++ LFSC checker used with CVC4 proofs |
| **Claimed result** | Small test proof: 10.8ms vs LFSC 8.0ms (~30% slower); CVC4 signatures: 3.0ms vs 4.4ms (~30% faster) |
| **Workload** | Type-check a small LFSC proof (pf) and the CVC4 LFSC signature files (sig) |
| **Metric** | Wall-clock time |
| **Measured** | 2020-07 |
| **Last commit** | 2021-03-01 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo install rlfsc |
| **Links** | [repository](https://github.com/alex-ozdemir/rlfsc) · [documentation](https://docs.rs/rlfsc) · [benchmark](https://github.com/alex-ozdemir/rlfsc/blob/9fad1865684dda403e88f1813f02c22e168210ff/README.md) |

## Verdict

The author's own numbers show the Rust checker about 30% slower than LFSC on the test proof (10.8 ms vs 8.0 ms); it is only about 30% faster on loading the CVC4 signatures (3.0 ms vs 4.4 ms), which the README attributes to a better tokenizer. Proof checking is the part that matters, so the rewrite is not faster where it counts, and it can overflow small stacks because it recurses without tail calls. The project stopped in March 2021.

**Why tier C:** First-party single measurements "on my machine" with no hardware, toolchain or methodology given.

## Use it when

- You want a memory-safe LFSC checker to study or extend

## Skip it when

- You check large proofs and care about time or stack depth
- You need a maintained checker

## How it is fast

Tokenizing uses the logos lexer generator instead of a character-by-character reader, which is why signature loading is faster. Checking builds an AST for every term and substitutes literally, without the original's optimizations, which is why proofs check more slowly.

## What it costs

- Simpler, safer code at the cost of checking speed

## Problems with the evidence

- Two tiny inputs measured once each on an unnamed machine
- Deep recursion without tail calls can overflow small stacks
- Unmaintained since 2021

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> On our small test proof (`pf`), we're ~30% slower than LFSC (10.8ms vs 8.0ms) on my machine.
>
> — [github.com/alex-ozdemir/rlfsc/blob/9fad1865684dda403e88f1813f02c22e…](https://github.com/alex-ozdemir/rlfsc/blob/9fad1865684dda403e88f1813f02c22e168210ff/README.md)

> On the CVC4 signatures (`sig`), we're ~30% faster than LFSC (3.0ms vs 4.4ms) on my machine.
>
> — [github.com/alex-ozdemir/rlfsc/blob/9fad1865684dda403e88f1813f02c22e…](https://github.com/alex-ozdemir/rlfsc/blob/9fad1865684dda403e88f1813f02c22e168210ff/README.md)

> This suggests that our tokenization is indeed better, but our checking is slower.
>
> — [github.com/alex-ozdemir/rlfsc/blob/9fad1865684dda403e88f1813f02c22e…](https://github.com/alex-ozdemir/rlfsc/blob/9fad1865684dda403e88f1813f02c22e168210ff/README.md)

> We do lots of recursion, without tail recursion, causing us to blow small stacks.
>
> — [github.com/alex-ozdemir/rlfsc/blob/9fad1865684dda403e88f1813f02c22e…](https://github.com/alex-ozdemir/rlfsc/blob/9fad1865684dda403e88f1813f02c22e168210ff/README.md)

</details>
