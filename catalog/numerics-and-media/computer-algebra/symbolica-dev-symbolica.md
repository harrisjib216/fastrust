# Symbolica (computer algebra system)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer algebra](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · No open-source license · `Rust` · `Symbolica Source-Available License 1.0` · 🟢 active

> Rust computer algebra system; a 7-variable polynomial GCD took 2 s vs 89 s in Mathematica and over an hour in SymPy; beat FLINT in 179 of 291 cases but trails it on exact division.

| | |
|---|---|
| **Beats** | Mathematica and SymPy for general computer algebra (Wolfram Engine 13.2.0 and SymPy 1.14.0 in the evaluation runs); FLINT 3.6.0 for polynomial arithmetic; FORM 5.0.1 for generating numerical code |
| **Claimed result** | 7-variable polynomial GCD: Symbolica 2 seconds, Mathematica 89 seconds, SymPy over an hour. Against FLINT 3.6.0 (single thread, Ryzen 9 5900X), Symbolica is faster in 179 of 291 paired cases; median FLINT/Symbolica ratio 1.05× for multiplication, 0.34× for exact division (2 of 33 wins), 1.87× for GCD, 1.78× for factorization, 1.22× for resultants; worst case FLINT 145.92× faster on a dense rational multiplication. Generated evaluation code: F13 polynomial 5.64 µs vs FORM O4 7.87 µs; nested analytic expression 3.63 µs vs FORM O4 61.66 µs and Mathematica 33.92 µs. |
| **Workload** | GCD of two products of seventh powers of 7-variable linear forms sharing a known factor; 291 paired FLINT cases (multiplication, exact division, GCD, factorization, resultants, discriminants on generated inputs and polybench fixtures); evaluation of compiled code for the F13 polynomial and a nested analytic expression |
| **Metric** | time (s, ms per operation, µs per evaluation point) |
| **Hardware** | AMD Ryzen 9 5900X, pinned to one logical CPU (FLINT and evaluation comparisons; not stated for the Mathematica/SymPy GCD) |
| **OS** | Linux x86-64 |
| **Toolchain** | Symbolica 3.0.1 (workspace 3bbffc2e) compiled with Rust 1.99.0 and native CPU optimizations; FLINT 3.6.0 through flint3-sys 3.6.1; FORM programs built with GCC 16.2.1 -O3 -march=native |
| **Measured** | 2026-10-20 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux, macOS, Windows; Rust crate and Python package |
| **Install** | cargo add symbolica (or pip install symbolica); see symbolica.io for licensing |
| **Links** | [repository](https://github.com/symbolica-dev/symbolica) · [documentation](https://docs.rs/symbolica) · [benchmark](https://symbolica.io/benchmarks/) |

## Verdict

On the published 7-variable polynomial GCD, Symbolica took 2 seconds against Mathematica's 89 seconds and SymPy's more than an hour, and its generated evaluation code beat FORM and Mathematica's compiled code. Against the specialist FLINT the picture is mixed: Symbolica won 179 of 291 cases, with GCD and factorization medians near 1.8x, but lost almost every exact division (median 0.34x) and some rational multiplications by over 100x; the page itself says the selection is not an overall ranking.

**Why tier B:** An independent 2023 paper by the FIRE developers timed Symbolica against Mathematica 13.1, FORM and eight other systems on rational-function simplification, with the hardware and the Symbolica commit stated, and found it fastest or tied for fastest on every test set. The vendor's own FLINT and evaluation comparisons state the CPU, OS, Rust 1.99.0, library versions, pinning and sampling; its headline GCD comparison with Mathematica and SymPy shows code but no hardware or versions.

## Use it when

- You do heavy multivariate polynomial arithmetic, GCDs or factorization from Python or Rust and Mathematica or SymPy is the bottleneck
- You need to turn very large symbolic expressions into fast numerical code

## Skip it when

- Your workload is dominated by exact division or dense rational multiplication, where FLINT was faster, often by a lot
- You need an open-source licence: Symbolica is source-available with restrictions, including on use for developing competing software

## How it is fast

Polynomial work runs on a specialized Polynomial representation instead of general expression trees, and for numerical evaluation it optimizes expressions (Horner schemes with common-pair elimination) and compiles them to native code with its SymJIT backend; it can also keep nested expressions that FORM must expand.

## What it costs

- Source-available licence instead of open source; commercial use is governed by Ruijl Research's terms
- A smaller ecosystem of mathematical functionality than Mathematica

## Problems with the evidence

- The Mathematica and SymPy GCD figures are a single benchmark with no hardware or versions given next to it
- The evaluation comparison reused Wolfram Engine 13.2.0, FORM and SymPy timings from earlier runs, and the page notes the Wolfram Engine is an older version
- In fixture factorization and GCD cases Symbolica works on rational polynomials and FLINT on integer polynomials
- Three measured samples per FLINT case
- An independent 2023 paper by the developers of the FIRE integration-by-parts reducer (Mokrov, Smirnov and Zeng, arXiv 2304.13418, who do not compete with Symbolica) timed an early Symbolica commit against Mathematica 13.1, FORM and eight other simplifiers on rational-function simplification on a Ryzen 7 3750H laptop: Symbolica in library mode took 1.9, 4.2 and 1.8 s on the three test sets against 349.4, 882.0 and 44.2 s for Mathematica and 62.0, 107.2 and 1967.8 s for FORM, and led a harder standalone test at 5.2 s against 168.8 s for Mathematica; Symbolica's author helped integrate it, and the times include parsing and pipe overhead.

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-10</summary>

> On this standard polynomial GCD benchmark, Symbolica comfortably outpaces both: 2 seconds, compared with 89 seconds and over an hour.
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> First, we compare Symbolica with other full computer algebra systems: Mathematica and SymPy.
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> Symbolica is faster in 179 of 291 paired cases in this suite.
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> Multiplication 100 62 1.05× Exact division 33 2 0.34× GCD 61 44 1.87× Factorization 53 40 1.78× Resultant 38 27 1.22× Discriminant 6 4 1.05×
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> rational/dense3_d20/b12/qtrue/multiply. Symbolica 217.797 ms; FLINT 1.49256 ms. FLINT 145.92× faster.
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> Measured on 20 October 2026, on an AMD Ryzen 9 5900X running Linux x86-64. Both libraries use one thread, pinned to the same logical CPU. Each operation gets one untimed warmup and three measured samples
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> Symbolica uses the native Rust workspace at 3bbffc2e (package version 3.0.1), compiled with Rust 1.99.0 and native CPU optimizations. FLINT is 3.6.0, linked through flint3-sys 3.6.1.
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> The retained FORM 5.0.1 programs were compiled with GCC 16.2.1, -O3 -march=native
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> F13 polynomial Symbolica 18,538 26,965 0 5.64 µs F13 polynomial FORM O4 17,536 27,314 0 7.87 µs
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> Nested analytic expression Symbolica 3,220 22,243 24 3.63 µs Nested analytic expression FORM O4 181,610 190,520 24 61.66 µs
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> Nested analytic expression Mathematica 92,007 27,622 24 33.92 µs
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> The FORM 5.0.1, Wolfram Engine 13.2.0, and SymPy 1.14.0 measurements are retained from 16 October 2026 without rerunning those engines.
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> Fixture factorization and GCD, and the 12 rational GCD controls, use rational polynomials in Symbolica and integer polynomials in FLINT
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> this workload selection is not an overall library ranking.
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> Symbolica is source-available software. Use is permitted only as expressly stated in this License.
>
> — [github.com/symbolica-dev/symbolica/blob/1e9d3b993b6d2a0ad44012b41ca…](https://github.com/symbolica-dev/symbolica/blob/1e9d3b993b6d2a0ad44012b41cad438a5535ced6/License.md)

> The horner_use_cpe option ranks each Horner candidate after common-pair elimination
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> Symbolica uses scalar real SymJIT at optimization level three.
>
> — [symbolica.io/benchmarks/](https://symbolica.io/benchmarks/)

> The main machine used for testing has the AMD Ryzen 7 3750H CPU with base frequency 2.3 GHz, boost frequency 4.0 GHz, and 24 GB of RAM.
>
> — [arxiv.org/html/2304.13418](https://arxiv.org/html/2304.13418)

> FORM 62.0 107.2 1967.8
>
> — [arxiv.org/html/2304.13418](https://arxiv.org/html/2304.13418)

> Symbolica 10.3 16.5 1.8 Symbolica (lib) 1.9 4.2 1.8 Wolfram Mathematica 349.4 882.0 44.2 Table 2: Simplifier running times (in seconds)
>
> — [arxiv.org/html/2304.13418](https://arxiv.org/html/2304.13418)

> Symbolica is the fastest simplifier (or in a tie with the fastest simplifiers) for all the test sets, while Fermat, Nemo and GiNaC are also consistently among the fastest simplifiers.
>
> — [arxiv.org/html/2304.13418](https://arxiv.org/html/2304.13418)

> Simplifier Time (seconds) Symbolica ∗ (lib) 5.2 Nemo 6.9 Maple 7.9 Fermat 98.3 Maxima 112.8 Wolfram Mathematica 168.8
>
> — [arxiv.org/html/2304.13418](https://arxiv.org/html/2304.13418)

> In this paper, we use the version a8f72f (the commit hash) from the GitHub repository
>
> — [arxiv.org/html/2304.13418](https://arxiv.org/html/2304.13418)

> Wolfram Research, Inc. Mathematica, Version 13.1.
>
> — [arxiv.org/html/2304.13418](https://arxiv.org/html/2304.13418)

> We especially thank the author of Symbolica, Ben Ruijl, for tirelessly answering our questions and customizing the software to integrate with our library.
>
> — [arxiv.org/html/2304.13418](https://arxiv.org/html/2304.13418)

</details>
