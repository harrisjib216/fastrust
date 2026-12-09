# unroll (#[unroll_for_loops] proc macro)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (proc macro)` · `MIT OR Apache-2.0` · 🟡 stale

> Proc macro that textually unrolls constant-bound for loops; its 3x matrix-vector speedup comes from a benchmark with loop-invariant, non-black_boxed inputs.

| | |
|---|---|
| **Beats** | The same constant-trip for loops left to rustc/LLVM's own unrolling and vectorization |
| **Claimed result** | 5x5 double-precision matrix-vector product: Ordinary 2.7657 ns vs Unrolled 882.96 ps, 'a 3x performance increase' |
| **Workload** | Multiply a 5x5 f64 matrix by a 5-vector with nested constant-bound for loops |
| **Metric** | Time per call (Criterion) |
| **Last commit** | 2022-06-06 |
| **Platforms** | Any Rust target |
| **Install** | cargo add unroll |
| **Links** | [repository](https://gitlab.com/elrnv/unroll) · [documentation](https://docs.rs/unroll) · [benchmark](https://static.crates.io/readmes/unroll/unroll-0.1.5.html) |

## Verdict

The README's 3x (2.7657 ns ordinary vs 882.96 ps unrolled for a 5x5 matrix-vector product) comes from a benchmark whose inputs are loop-invariant: the matrix and vector are built once outside b.iter, are not passed through black_box, and both functions are #[inline], so the compiler may hoist the work out of the timing loop. 0.88 ns is about three cycles for 25 multiply-adds, too fast to be the computation itself. For loops this small with constant bounds, LLVM normally unrolls by itself, and the README notes the macro does not help the common case of summing a large array.

**Why tier C:** Public Criterion code in the published crate, first-party; no hardware, toolchain or date, and the benchmark has a loop-invariant input flaw.

## Use it when

- You have verified in the assembly that LLVM did not unroll a specific hot constant-bound loop and the unrolled form helps

## Skip it when

- As a blanket speedup: check the generated code and benchmark with black_box'd inputs first
- Large or variable trip counts, which it cannot unroll

## How it is fast

Rewrites `for i in 0..N` with literal bounds into N copies of the body with i substituted, before LLVM sees it; LLVM already does the same for small constant trip counts at opt-level 3.

## What it costs

- Increases code size and compile time; only literal integer ranges are unrolled

## Problems with the evidence

- Inputs to the benchmarked functions are loop-invariant and not black_boxed
- 0.88 ns for 25 multiply-adds is implausible as real work
- No hardware, toolchain or date; numbers are from about 2019

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> shows a 3x performance increase with loop unrolling:
>
> — [static.crates.io/readmes/unroll/unroll-0.1.5.html](https://static.crates.io/readmes/unroll/unroll-0.1.5.html)

> Matrix-Vector Product/Ordinary time:   [2.7254 ns 2.7657 ns 2.8153 ns]
>
> — [static.crates.io/readmes/unroll/unroll-0.1.5.html](https://static.crates.io/readmes/unroll/unroll-0.1.5.html)

> Matrix-Vector Product/Unrolled time:   [878.71 ps 882.96 ps 888.01 ps]
>
> — [static.crates.io/readmes/unroll/unroll-0.1.5.html](https://static.crates.io/readmes/unroll/unroll-0.1.5.html)

> However this example is unlikely to benefit from the unroll_for_loops macro.
>
> — [static.crates.io/readmes/unroll/unroll-0.1.5.html](https://static.crates.io/readmes/unroll/unroll-0.1.5.html)

> let mtx_vec_mul = Fun::new("Ordinary", move |b, _| { let (m, v) = make_random_prod_pair(); b.iter(|| mtx_vec_mul(&m, &v)) });
>
> — [docs.rs/crate/unroll/0.1.5/source/benches/matrix_vector_product.rs](https://docs.rs/crate/unroll/0.1.5/source/benches/matrix_vector_product.rs)

> #[inline] #[unroll_for_loops] fn unroll_mtx_vec_mul
>
> — [docs.rs/crate/unroll/0.1.5/source/benches/matrix_vector_product.rs](https://docs.rs/crate/unroll/0.1.5/source/benches/matrix_vector_product.rs)

</details>
