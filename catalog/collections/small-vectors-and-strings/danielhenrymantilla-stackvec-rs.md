# stackvec

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Stack-allocated vector pitched for performance whose own benchmark shows Vec about 5.6x faster in most cases.

| | |
|---|---|
| **Beats** | std Vec (with_capacity, extend, from_iter) |
| **Claimed result** | vec_extend 64,129 vs stackvec_extend 360,105 ns/iter; vec_from_iter 65,569 vs stackvec_from_iter 369,585; array_from_iter 358,993; vec_extend_by_ref 863,362 vs stackvec_extend_by_ref 374,226. Vec about 5.6x faster in two pairs, StackVec about 2.3x faster by_ref (derived from page data) |
| **Workload** | Filling a 1,024-slot buffer from a chained iterator of u16 values, for 1,016 lengths per iteration |
| **Metric** | time (ns/iter, libtest bench) |
| **Toolchain** | nightly (cargo +nightly bench --features nightly) |
| **Measured** | 2018-11 |
| **Last commit** | 2019-02-16 |
| **Platforms** | Any; no_std |
| **Install** | cargo add stackvec |
| **Links** | [repository](https://github.com/danielhenrymantilla/stackvec-rs) · [documentation](https://docs.rs/stackvec) · [benchmark](https://github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a515832a33c8ab9318cc95/README.md) |

## Verdict

The crate pitches stack-allocated vectors 'to improve performance', but its own README benchmark has Vec faster in three of four pairs: extend 64,129 vs 360,105 ns and from_iter 65,569 vs 369,585 ns (StackVec about 5.6x slower); StackVec wins only extend_by_ref (374,226 vs 863,362 ns). The bench bodies also drop their results without black_box, so allocation elision may flatter Vec. The iterator conveniences it added (by-value array IntoIterator) are in std since Rust 1.53.

**Why tier C:** First-party nightly #[bench] code and output; no hardware or toolchain version.

## Skip it when

- You want a fixed-capacity stack vector: arrayvec, heapless or smallvec are maintained
- You want by-value array iteration: std has it since Rust 1.53

## How it is fast

Stores elements in an inline array with a length counter, avoiding heap allocation; extend pushes one element at a time with bounds checks, which loses to Vec's specialized extend for trusted-length iterators.

## What it costs

- Fixed capacity
- Large arrays on the stack
- Long compile times from impls for every length below 1000 by default

## Problems with the evidence

- No black_box on results in either side of the benchmark
- No hardware or compiler version
- Unmaintained since 2019

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> A rust crate to use stack-allocated vectors (to improve performance and/or when there is no std)
>
> — [github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a…](https://github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a515832a33c8ab9318cc95/README.md)

> test vec_extend             ... bench:      64,129 ns/iter (+/- 3,069)
>
> — [github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a…](https://github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a515832a33c8ab9318cc95/README.md)

> test vec_from_iter          ... bench:      65,569 ns/iter (+/- 3,761)
>
> — [github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a…](https://github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a515832a33c8ab9318cc95/README.md)

> test array_from_iter        ... bench:     358,993 ns/iter (+/- 6,916)
>
> — [github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a…](https://github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a515832a33c8ab9318cc95/README.md)

> test stackvec_extend        ... bench:     360,105 ns/iter (+/- 17,489)
>
> — [github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a…](https://github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a515832a33c8ab9318cc95/README.md)

> test stackvec_from_iter     ... bench:     369,585 ns/iter (+/- 40,894)
>
> — [github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a…](https://github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a515832a33c8ab9318cc95/README.md)

> test stackvec_extend_by_ref ... bench:     374,226 ns/iter (+/- 11,686)
>
> — [github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a…](https://github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a515832a33c8ab9318cc95/README.md)

> test vec_extend_by_ref      ... bench:     863,362 ns/iter (+/- 32,483)
>
> — [github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a…](https://github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a515832a33c8ab9318cc95/README.md)

> let _vec = Vec::from_iter(
>
> — [github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a…](https://github.com/danielhenrymantilla/stackvec-rs/blob/861a123b792da60019a515832a33c8ab9318cc95/benches/vec_vs_stackvec.rs)

</details>
