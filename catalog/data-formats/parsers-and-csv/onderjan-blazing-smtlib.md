# blazing-smtlib (SMT-LIB 2 parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust (with a Lean 4 port, BSmtLib)` · `MIT OR Apache-2.0` · 🟢 active

> Zero-dependency Rust SMT-LIB 2 parser; in its paper at least 2.5x faster than the best existing parser on every corpus file and over 6x on the geometric mean.

| | |
|---|---|
| **Beats** | Existing SMT-LIB parsing libraries and front ends: Dolmen (OCaml, the reference parser and SMT-COMP model validator), the smt2parser crate and other public parsers; solvers such as Yices 2.7.0 and MathSAT 5.6.18 for well-formedness checking |
| **Claimed result** | blazing-smtlib at least 2.5x faster than the best competitor on every file, more than 6x on a geometric mean of files; Rust well-formedness checker fastest on geometric mean but loses to Yices 2.7.0 on 10 files and MathSAT 5.6.18 on 1 |
| **Workload** | Lex and parse (syntax check, counting commands) 5,629 non-incremental and 3,572 incremental SMT-LIB 2 files of 200 KB-200 MB from the 2025 corpus, in-process, fastest of up to 10 runs; plus a well-formedness checker against Dolmen and solvers. |
| **Metric** | throughput |
| **Hardware** | AMD Ryzen 9 9950X3D, 16 cores used in parallel, 78 GB memory limit |
| **OS** | Windows WSL2 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-10-29 |
| **Platforms** | Any Rust target; no dependencies, no unsafe code |
| **Install** | cargo add blazing-smtlib |
| **Links** | [repository](https://github.com/onderjan/blazing-smtlib) · [documentation](https://docs.rs/blazing-smtlib) · [benchmark](https://arxiv.org/html/2611.00185v1) |

## Verdict

The paper measures lexing and parsing on 9,201 files from the 2025 SMT-LIB corpus. blazing-smtlib is at least 2.5x faster than the best competitor on every file and more than 6x on the geometric mean, and its Rust well-formedness checker beats all other tools on geometric mean, though Yices 2.7.0 wins on 10 files. Per-tool throughputs are only in figures, and the text does not list exactly which parsers appear there.

**Why tier D:** First-party (the library's author); the machine is stated, but the per-tool results are only plotted and the text gives summary ratios without naming every competitor or its version.

## Use it when

- Tools that read many or large SMT-LIB files: portfolios, benchmark databases, normalizers, proof checkers
- You need to extend parsing to non-standard commands

## Skip it when

- You need a full type-checker: Dolmen remains the reference, and Yices was faster on some files for well-formedness

## How it is fast

A hand-written lexer that works on byte batches with a cursor rather than per-character peek/next calls, manual inlining, and a handler-based (streaming) parser that does not build an AST unless asked; parsing is iterative, so deep terms cannot overflow the stack.

## What it costs

- Strict parsing: non-conforming inputs that lenient parsers accept may be rejected

## Problems with the evidence

- First-party benchmark; per-tool numbers only in figures
- Run under WSL2 on a desktop CPU, 16 files in parallel
- Parsers that hit stack overflows or timeouts were excluded from the comparison

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> blazing-smtlib is at least 2.5× faster than the best competitor on every file, and more than 6× on a geometric mean of files.
>
> — [arxiv.org/html/2611.00185v1](https://arxiv.org/html/2611.00185v1)

> In well-formedness checking, our Rust well-formedness checker outperforms all other tools on geometric mean, but loses to Yices 2.7.0 on 10 files and to MathSAT 5.6.18 on 1.
>
> — [arxiv.org/html/2611.00185v1](https://arxiv.org/html/2611.00185v1)

> We have evaluated the performance of our library on 9,201 files from the 2025 SMT-LIB corpus against comparable tools: publicly available SMT-LIB parsers and solvers.
>
> — [arxiv.org/html/2611.00185v1](https://arxiv.org/html/2611.00185v1)

> We also excluded aws-smt-ir , as its lexing and parsing results are almost exactly the same as the much more popular smt2parser , which it is based on.
>
> — [arxiv.org/html/2611.00185v1](https://arxiv.org/html/2611.00185v1)

> Notably, Dolmen [ 17 ] allows lexing, parsing, and well-formedness checking of SMT-LIB scripts. It is written in OCaml, considered the reference parser and type-checker for SMT-LIB
>
> — [arxiv.org/html/2611.00185v1](https://arxiv.org/html/2611.00185v1)

> We ran our measurements on an x86_64 AMD Ryzen 9950X3D machine running under Windows WSL2 with a 78 GB memory limit. We measured in parallel on 16 cores, with a 60 second timeout per run.
>
> — [arxiv.org/html/2611.00185v1](https://arxiv.org/html/2611.00185v1)

> The Rust library **blazing-smtlib** is a high-performance strict parsing library
>
> — [github.com/onderjan/blazing-smtlib/blob/42b45c20b0045495a40b9eaf0a7…](https://github.com/onderjan/blazing-smtlib/blob/42b45c20b0045495a40b9eaf0a717e0f1c976bed/README.md)

</details>
