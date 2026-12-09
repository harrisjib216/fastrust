# astro-float (arbitrary-precision floats)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust arbitrary-precision floats 'designed for performance'; its author's benchmark has it slower than rug/MPFR in every row, by 2x to 368x.

| | |
|---|---|
| **Beats** | rug 1.16 (GNU MPFR/GMP bindings), with num-bigfloat 1.3.1 as the pure-Rust comparison |
| **Claimed result** | 132-bit precision, rug / num-bigfloat / astro-float: 1,000,000 additions 45 / 185 / 104 ms; multiplications 34 / 273 / 97 ms; divisions 92 / 630 / 305 ms; 100,000 square roots 16 / 888 / 803 ms; 10,000 natural logarithms 22 / 62 / 527 ms. 1,000-bit: 10,000 square roots 4 vs 100 ms. 10,000-bit: 1,000 cube roots 13 vs 4780 ms; multiplications 481 vs 1466 ms. |
| **Workload** | Best of 5 runs of each task over arrays of random normal floats at 132, 1,000 and 10,000 bits of precision: add, sub, mul, div, sqrt, cbrt, ln, exp, pow and the trigonometric and hyperbolic functions and their inverses. |
| **Metric** | time (best of 5) |
| **Measured** | 2023-03 |
| **Last commit** | 2026-08-07 |
| **Platforms** | All Rust targets; works without std given an allocator; MSRV 1.62.1 |
| **Install** | cargo add astro-float |
| **Links** | [repository](https://github.com/stencillogic/astro-float) · [documentation](https://docs.rs/astro-float) · [benchmark](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md) |

## Verdict

The README says the library is 'designed for performance' and points to its author's benchmark, and that benchmark has astro-float slower than rug in every one of its 63 rows: 2.3x on 132-bit additions (104 vs 45 ms), about 50x on 132-bit square roots (803 vs 16 ms), and 368x on 10,000-bit cube roots (4780 vs 13 ms). Against pure-Rust num-bigfloat it wins the four basic operations at 132 bits (multiplication 97 vs 273 ms) but loses 16 of the 17 functions (natural log 527 vs 62 ms).

**Why tier C:** First-party: the benchmark repository is by astro-float's author. The code is public and the method is stated (best of 5 iterations), but there is no hardware, compiler or date, and it measures astro-float 0.6.5.

## Skip it when

- Speed matters and you can link GMP/MPFR: rug was faster in every measured operation
- You need transcendental functions at modest precision in pure Rust: num-bigfloat was faster on 16 of 17 functions at 132 bits

## How it is fast

It implements Karatsuba, Toom-Cook and Schönhage-Strassen multiplication in pure Rust. MPFR sits on GMP's hand-tuned assembly kernels and decades of algorithm work on the elementary functions, which this benchmark shows it does not match.

## What it costs

- Pure Rust and no_std-capable, which rug (a C dependency) is not

## Problems with the evidence

- The benchmark pins astro-float 0.6.5 and rug 1.16.0 and was last updated in March 2023; astro-float is now 0.9.6 and has not republished numbers
- No hardware or compiler is given
- dashu-float was meant to be included but failed to run, so the pure-Rust field is just num-bigfloat

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Astro-float (astronomically large floating-point numbers) is an arbitrary precision floating-point numbers library designed for performance, portability, and implemented purely in Rust.
>
> — [github.com/stencillogic/astro-float/blob/c0d9a26bd5d66871212f66b544…](https://github.com/stencillogic/astro-float/blob/c0d9a26bd5d66871212f66b54475177b46b9bb66/README.md)

> Benchmark can be found here: https://github.com/stencillogic/bigfloat-bench.
>
> — [github.com/stencillogic/astro-float/blob/c0d9a26bd5d66871212f66b544…](https://github.com/stencillogic/astro-float/blob/c0d9a26bd5d66871212f66b54475177b46b9bb66/README.md)

> Benchmark runs 5 iterations for each task and selects the best result.
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> Results for the precision 132 bit:
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> Results for the precision 10,000 bits:
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> | Task                                          | rug (v1.16.0) | num-bigfloat (1.3.1) | astro-float (0.6.5) |
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> | 1,000,000 of additions                        |  45 ms  |   185 ms  |    104 ms  |
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> | 1,000,000 of multiplications                  |  34 ms  |   273 ms  |     97 ms  |
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> | 1,000,000 of divisions                        |  92 ms  |   630 ms  |    305 ms  |
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> | 100,000 of square root computations           |  16 ms  |   888 ms  |    803 ms  |
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> | 10,000 of natural logarith computations       |  22 ms  |    62 ms  |    527 ms  |
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> | 10,000 of square root computations            |   4 ms  |   100 ms  |
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> | 1,000 of cube root computations               |   13 ms  |  4780 ms  |
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> | 100,0000 of multiplications                   |  481 ms  |  1466 ms  |
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

> unfortunately, dashu-float doesn't work for some reason and is not present among the benchmark results at the moment
>
> — [github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397…](https://github.com/stencillogic/bigfloat-bench/blob/5a61f5561a3019b41d35397bd97dc0e99cad97fb/README.md)

</details>
