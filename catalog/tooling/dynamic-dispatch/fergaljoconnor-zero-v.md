# Zero_V (static collections of trait implementors)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Dynamic dispatch](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Macro-generated nested-tuple collections that iterate trait outputs without vtables; about 4x faster than Box<dyn Trait> on a one-operation microbenchmark.

| | |
|---|---|
| **Beats** | A collection of Box<dyn Trait> objects iterated through the vtable |
| **Claimed result** | Chart only: static (Zero_V) collections roughly 22-26 ns vs Box<dyn Trait> collections roughly 103-110 ns per run, about 4x, with a hand-written single function at about 1 ns (read from the chart image, derived from page data) |
| **Workload** | Apply a set of objects implementing a usize -> usize trait (multiply, add, shift) to an input and sum the outputs, with constructor-argument and const variants |
| **Metric** | Average time per iteration (Criterion) |
| **Hardware** | Lenovo T430 |
| **Toolchain** | rustc 1.52.1 |
| **Measured** | 2021-05 |
| **Last commit** | 2021-07-08 |
| **Platforms** | Any |
| **Install** | cargo add zero_v |
| **Links** | [repository](https://github.com/fergaljoconnor/zero_v) · [documentation](https://docs.rs/zero_v) · [benchmark](https://github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b43e8337e134/README.md) |

## Verdict

The README's Criterion violin plot shows the Zero_V static collections at roughly 22 to 26 ns per call against roughly 103 to 110 ns for the vtable collections, about 4x (read from the chart). The README itself frames this as a best case: each trait call does one integer operation, so dispatch overhead dominates, and removing one #[inline] can make it three times slower.

**Why tier D:** The hardware (Lenovo T430) and rustc 1.52.1 are stated and the benchmark is in the repository, but the numbers are only in a chart image.

## Use it when

- The set of implementors is fixed at compile time and each call does very little work
- The trait methods are small enough to inline

## Skip it when

- The set of objects changes at run time
- Each call does substantial work, so dispatch cost is noise
- The trait has methods with lifetimes or generics that the macro does not support

## How it is fast

The collection is a compile-time nested tuple of concrete types, so iterating it calls each implementation directly and the compiler can inline and fuse the calls. A Vec<Box<dyn Trait>> pays an indirect call per element that blocks inlining.

## What it costs

- Collection types are nested generics that appear in signatures and lengthen compile errors
- Implementors must be known at compile time

## Problems with the evidence

- Numbers only in a chart image; values above are read from it
- The benchmark is a deliberate best case with one integer op per call
- Results depend on aggressive #[inline] annotations; the README says removing one can make it three times slower
- No comparison with enum_dispatch, the usual non-vtable alternative

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> and then implements the benchmark with one dynamic collection (the standard vtable way) and one static collection (using Zero_V) for each of those sets.
>
> — [github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b…](https://github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b43e8337e134/README.md)

> Results are given below (Hardware was a Lenovo T430 and benchmarks were compiled using rustc 1.52.1, so your mileage may vary)
>
> — [github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b…](https://github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b43e8337e134/README.md)

> Basically this means that these benchmarks should make Zero_V look as good   as it will ever look
>
> — [github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b…](https://github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b43e8337e134/README.md)

> make the execution three times slower
>
> — [github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b…](https://github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b43e8337e134/README.md)

> that completes in a little over a nanosecond.
>
> — [github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b…](https://github.com/fergaljoconnor/zero_v/blob/5bcf836b998c5f9796687c1faa91b43e8337e134/README.md)

</details>
