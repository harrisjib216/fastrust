# enterpolation (B-spline sampling)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Interpolation and spline curves](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Generic linear, Bezier and B-spline interpolation; about 3x faster than the bspline crate only with compile-time-sized curves, slightly slower with Vec-backed ones.

| | |
|---|---|
| **Beats** | The bspline crate 1.0.0, sampling an equivalent degree-3 B-spline |
| **Claimed result** | Degree-3 B-spline with 100 elements, sampling 200 values: dynamic 23.160 us, constant 6.6834 us, static 6.6521 us, uniform 9.9186 us vs 20.734 us for the bspline crate; creating the curve 389.72 ns (dynamic) and 131.35 ns (uniform) vs 496.66 ns. |
| **Workload** | Criterion: build a degree-3 B-spline over 100 f64 elements with fixed knots and collect 200 evenly spaced samples, for enterpolation's dynamic, constant, static (shared) and uniform-knot variants and, per the README, the bspline crate. |
| **Metric** | time to sample 200 values; time to construct the curve |
| **Toolchain** | criterion 0.3 (real_blackbox on nightly at the time); rustc not stated |
| **Measured** | 2021-11 |
| **Last commit** | 2025-05-08 |
| **Platforms** | Any Rust target; no_std with the libm feature |
| **Install** | cargo add enterpolation |
| **Links** | [repository](https://github.com/NicolasKlenert/enterpolation) · [documentation](https://docs.rs/enterpolation) · [benchmark](https://github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a785968658c518a6cefc047/README.md) |

## Verdict

In the README's table, enterpolation's dynamic (Vec-backed) B-spline sampled 200 values in 23.160 us against 20.734 us for the bspline crate, about 12% slower; only the variants with compile-time-sized elements and knots were about 3x faster (6.6834 us constant, 6.6521 us static). The published benchmark file builds only enterpolation's curves, so the bspline-crate column cannot be reproduced from the repository, and the numbers date from late 2021.

**Why tier C:** First-party; the enterpolation side is a public Criterion benchmark, but the bspline-crate measurement has no published code and no hardware or compiler is given.

## Use it when

- The number of control points and the degree are known at compile time, so the constant or static variants apply
- You want one API across linear, Bezier and B-spline curves, including weighted (NURBS-style) curves and no_std targets

## Skip it when

- Curve sizes are only known at run time: the dynamic variant was slightly slower than the bspline crate in the README's own table

## How it is fast

Curves are generic over their element and knot storage, so with arrays and a const SPACE parameter the de Boor evaluation works on fixed-size stack buffers that the compiler can unroll instead of heap-allocated scratch space. Each sample finds its knot span by binary search over the sorted knots, and for equidistant (uniform) knots the span is computed arithmetically instead.

## What it costs

- The fast variants need sizes as const generics, which makes the curve type part of your API
- Heavier generics than the bspline crate, with a builder that validates input at construction

## Problems with the evidence

- The repository's benchmark file builds only enterpolation curves; the bspline-crate figures come from code that was never published
- Numbers date from the first benchmark in November 2021 and have not been rerun for 0.2 or 0.3
- No hardware or compiler is stated, and the README warns that changes of plus or minus 15% are common between runs

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> We compare dynamic bsplines with their equivalent bsplines in the crate `bspline` (v1.0.0).
>
> — [github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a7859…](https://github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a785968658c518a6cefc047/README.md)

> The bspline tested have 100 elements and degree 3.
>
> — [github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a7859…](https://github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a785968658c518a6cefc047/README.md)

> | sampling 200 values | 23.160 us | 6.6834 us | 6.6521 us | 9.9186 us | 20.734 us     | | creation of curve   | 389.72 ns | 389.23 ns | 225.27 ns | 131.35 ns | 496.66 ns     |
>
> — [github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a7859…](https://github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a785968658c518a6cefc047/README.md)

> Performance changes of +-15% are not rare, such in these regions we consider functions to be more or less equally fast.
>
> — [github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a7859…](https://github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a785968658c518a6cefc047/README.md)

> use enterpolation::bspline::BSpline;
>
> — [github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a7859…](https://github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a785968658c518a6cefc047/benches/benches.rs)

> let mut dynamic_legacy = vec![0.0];     dynamic_legacy.extend(KNOTS);     dynamic_legacy.push(97.0);
>
> — [github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a7859…](https://github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a785968658c518a6cefc047/benches/benches.rs)

> criterion = { version = "0.5" } #, features = ["real_blackbox"]}
>
> — [github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a7859…](https://github.com/NicolasKlenert/enterpolation/blob/4d0cb2fdeb4ed7413a785968658c518a6cefc047/Cargo.toml)

> criterion = {version = "0.3", features = ["real_blackbox"]}
>
> — [github.com/NicolasKlenert/enterpolation/blob/197e18422ac7af4f683214…](https://github.com/NicolasKlenert/enterpolation/blob/197e18422ac7af4f6832140fb18542b378d1366f/Cargo.toml)

</details>
