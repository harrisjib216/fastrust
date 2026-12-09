# mizar-rs (Rust reimplementation of the Mizar proof checker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Rust drop-in for Mizar's proof checker; checks the whole Mizar library in 11.84 min vs 57.37 min for the Pascal original (4.84x wall, 5.49x CPU time).

| | |
|---|---|
| **Beats** | PC Mizar's verifier checker (the original Pascal implementation) |
| **Claimed result** | Check the whole MML, checker only, 8 threads: PC Mizar 57.37 min vs mizar-rs 11.84 min real time (4.84x); CPU time 417.57 min vs 76.82 min (5.49x); abstract: 11.8 minutes on 8 cores, a 4.8x speedup |
| **Workload** | Run the checker over every article of the Mizar Mathematical Library (MML), using PC Mizar's own earlier passes for parsing and analysis. |
| **Metric** | time (wall and CPU) |
| **Hardware** | 11th Gen Intel Core i7-1165G7 @ 2.80GHz, 8 threads |
| **Measured** | 2023-02 |
| **Last commit** | 2026-08-29 |
| **Platforms** | Linux, macOS (build from source alongside a Mizar installation) |
| **Install** | cargo build --release in a clone, with the MML and Mizar binaries available |
| **Links** | [repository](https://github.com/digama0/mizar-rs) · [benchmark](https://arxiv.org/html/2304.08391v1) |

## Verdict

mizar-rs is a drop-in replacement for Mizar's 'verifier -c' checker. Checking the entire Mizar Mathematical Library on an 8-thread Intel i7-1165G7, it took 11.84 min of wall time against 57.37 min for PC Mizar (4.84x). CPU time was 76.82 against 417.57 min (5.49x), so the gain is not just from parallelism. The author attributes it to LLVM codegen, many small algorithmic improvements and removing redundant work. It is one 2023 measurement by the author, of the checker only (the analyzer was experimental). Along the way it found soundness bugs in Mizar.

**Why tier A:** First-party paper (ITP 2023) with the code and reproduction material public on the itp2023 branch, the CPU and thread count stated, and both wall and CPU time reported.

## Use it when

- You check large Mizar developments or the whole MML repeatedly
- You want an independent second checker for Mizar proofs

## Skip it when

- You need the full Mizar toolchain in one binary: in the paper only the checker was complete and the analyzer experimental

## How it is fast

A faithful reimplementation of the checker's equality, unification and polynomial routines compiled through LLVM, with redundant work removed and many small algorithmic improvements; CPU time fell as much as wall time.

## What it costs

- Must track PC Mizar's behaviour closely; divergences are bugs

## Problems with the evidence

- Single 2023 measurement by the author
- Checker only; parser and analyzer still come from PC Mizar in the measured setup

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> we have used this to verify the entire MML in 11.8 minutes on 8 cores, a 4.8
>
> — [arxiv.org/html/2304.08391v1](https://arxiv.org/html/2304.08391v1)

> compiling MML, checker only, real time 57.37 min 11.84 min 4.84 compiling MML, checker only, CPU time 417.57 min 76.82 min 5.49
>
> — [arxiv.org/html/2304.08391v1](https://arxiv.org/html/2304.08391v1)

> Tests were performed on an 8 core 11th Gen Intel Core i7-1165G7 @ 2.80GHz, with 8 threads.
>
> — [arxiv.org/html/2304.08391v1](https://arxiv.org/html/2304.08391v1)

> This is most likely a combination of characteristics of the LLVM compiler pipeline, along with many small algorithmic improvements and removing redundant work.
>
> — [arxiv.org/html/2304.08391v1](https://arxiv.org/html/2304.08391v1)

</details>
