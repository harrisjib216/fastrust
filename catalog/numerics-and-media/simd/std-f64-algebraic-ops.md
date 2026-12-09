# f32/f64 algebraic_add, algebraic_mul and friends (algebraic float operators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Stable float methods that let the compiler reassociate arithmetic; in an independent test they turned a scalar float reduction into SIMD code about 1.7x faster, and a pairwise sum faster than NumPy's.

| | |
|---|---|
| **Beats** | Ordinary strict f64 arithmetic (+, -, *) in a loop, which LLVM may not reassociate, so float reductions stay scalar |
| **Claimed result** | 1M random f64 values, elapsed µs: naive_sum (strict +) 563.1, np.sum 190.7, pairwise_sum with algebraic_add 144.5; sum of squared differences ssd_normal 628.7 vs ssd_optimized (algebraic_sub/mul/add) 371.1, with 4.5 vs 1.0 CPU instructions per value; 256-bit SIMD float instructions 0 for naive_sum vs 270,336 for pairwise_sum |
| **Workload** | Summing a NumPy array of 1,000,000 random f64 values, and the sum of squared differences of two such arrays, from Rust functions called through Python; the pairwise sum recurses until 128 elements and adds those with algebraic_add. |
| **Metric** | time |
| **Hardware** | Intel Core i7-12700K |
| **Toolchain** | Rust 1.98 beta channel, RUSTFLAGS="-C target-cpu=x86-64-v3" |
| **Measured** | 2026-08-02 |
| **Platforms** | All targets; the vectorization gain depends on the target's SIMD width and on target-cpu |
| **Install** | built into std since 1.98 (f32::algebraic_add, algebraic_sub, algebraic_mul, algebraic_div, algebraic_rem and the f64 equivalents) |
| **Links** | [documentation](https://doc.rust-lang.org/std/primitive.f64.html#method.algebraic_add) · [benchmark](https://pythonspeed.com/articles/faster-float-math-rust/) |

## Verdict

Swapping strict operators for algebraic ones lets LLVM vectorize float reductions: a sum of squared differences went from 628.7 to 371.1 µs, about 1.7x, and a pairwise sum that uses algebraic adds in its 128-element leaves ran in 144.5 µs against 563.1 µs for a strict naive loop, about 3.9x, and faster than NumPy's 190.7 µs (derived from page data). The 3.9x mixes an algorithm change with the operator change, the 'twice as fast' wording rounds up the like-for-like 1.7x, and both numbers were measured with -C target-cpu=x86-64-v3 on one machine.

**Why tier B:** Independent of the Rust project: a Python-performance consultant's article with the full Rust functions, CPU, RUSTFLAGS and instruction counts; the toolchain was the 1.98 beta and the harness is called from Python.

## Use it when

- Float reductions (sums, dot products, norms, distances) in hot loops where you don't need bit-exact source-order results
- Implementing compensated or pairwise algorithms where only the inner chunks can be reordered
- You build with a target-cpu or target features that give wide SIMD

## Skip it when

- Results must be reproducible across compilers, targets or optimization levels: reassociation changes rounding
- Code that depends on NaN, infinity or signed-zero behaviour that the algebraic rules may not preserve
- Toolchains older than Rust 1.98

## How it is fast

Strict IEEE addition isn't associative, so LLVM must keep a float sum in source order, one add after another, and won't use vector adds. The algebraic_* methods mark individual operations as allowed to be reordered and contracted (like local fast-math flags), so the loop can keep several partial sums in SIMD registers and fuse multiply-adds. Because the flag is per operation, precision-critical steps, such as combining the halves in pairwise summation, can stay strict.

## What it costs

- Results can differ in the last bits between builds and targets
- Easy to over-apply: making every operation algebraic can let the compiler simplify away the accuracy an algorithm was designed for

## Problems with the evidence

- One article, one CPU, with -C target-cpu=x86-64-v3; on the default x86-64 target the vector width and gain will be smaller
- The pairwise_sum vs naive_sum ratio changes the algorithm as well as the operators; no strict pairwise sum was timed
- Measured on the 1.98 beta before the stable release

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> But now, starting in version 1.98, Rust will allow telling the compiler it can optimize your code further
>
> — [pythonspeed.com/articles/faster-float-math-rust/](https://pythonspeed.com/articles/faster-float-math-rust/)

> RUSTFLAGS="-C target-cpu=x86-64-v3"
>
> — [pythonspeed.com/articles/faster-float-math-rust/](https://pythonspeed.com/articles/faster-float-math-rust/)

> The i7-12700K CPU I’m using here has 256-bit SIMD instructions
>
> — [pythonspeed.com/articles/faster-float-math-rust/](https://pythonspeed.com/articles/faster-float-math-rust/)

> DATA = np . random . random (( 1_000_000 ,))
>
> — [pythonspeed.com/articles/faster-float-math-rust/](https://pythonspeed.com/articles/faster-float-math-rust/)

> naive_sum(DATA) 563.1 1,458,279 0 np.sum(DATA) 190.7 2,191,767 0 pairwise_sum(DATA) 144.5 🏆 1,298,028 270,336
>
> — [pythonspeed.com/articles/faster-float-math-rust/](https://pythonspeed.com/articles/faster-float-math-rust/)

> ssd_normal(DATA1, DATA2) 628.7 4.5 ssd_optimized(DATA1, DATA2) 371.1 🏆 1.0
>
> — [pythonspeed.com/articles/faster-float-math-rust/](https://pythonspeed.com/articles/faster-float-math-rust/)

> Using algebraic operations enables the compiler to generate code that runs twice as fast on my computer.
>
> — [pythonspeed.com/articles/faster-float-math-rust/](https://pythonspeed.com/articles/faster-float-math-rust/)

> Since I wrote the article before then, I ran the code in this article with the "beta" channel, which includes the same functionality.
>
> — [pythonspeed.com/articles/faster-float-math-rust/](https://pythonspeed.com/articles/faster-float-math-rust/)

> Float addition that allows optimizations based on algebraic rules.
>
> — [doc.rust-lang.org/std/primitive.f64.html](https://doc.rust-lang.org/std/primitive.f64.html)

</details>
