# SmolVec (small-vector optimisation, against Vec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Small-vector type whose '23x faster than Vec' is one avoided heap allocation per 4-element vector; no comparison with smallvec.

| | |
|---|---|
| **Beats** | std Vec<T> created with Vec::new() inside the timed loop |
| **Claimed result** | 'about 23 times faster than std::Vec for small push operations', 'about 22 times faster ... for small pop operations'; Vec faster at 1000+ elements |
| **Workload** | Creating a vector and pushing (or pushing then popping) 4 integers per iteration; pushing 1,000 integers |
| **Metric** | time per iteration (Criterion) |
| **Last commit** | 2024-10-13 |
| **Platforms** | Any Rust target |
| **Install** | cargo add smolvec |
| **Links** | [repository](https://github.com/simplysabir/smolvec) · [documentation](https://docs.rs/smolvec) · [benchmark](https://github.com/simplysabir/smolvec/blob/c1badcfd88b8099072f52f11d4214bf7177f8046/README.md) |

## Verdict

The '23 times faster than std::Vec' push figure and the '22 times' pop figure come from a Criterion loop that builds a fresh vector and pushes four integers per iteration. SmolVec keeps up to 16 elements inline, so its side never allocates while Vec::new() pays one malloc and free per iteration: the ratio is the cost of a heap allocation, which any small-vector type (smallvec, arrayvec, tinyvec) or a reused Vec avoids just as well, and none was compared. The README publishes only the rounded ratios, says Vec wins once collections grow to 1,000 elements, and the crate has had no commits since October 2024.

**Why tier C:** First-party; the Criterion benchmark is in the repository, but no timings, hardware or toolchain are published, only rounded ratios.

## Use it when

- Many short-lived vectors of at most 16 elements on a hot path

## Skip it when

- You can use smallvec, arrayvec or tinyvec, which are mature and widely audited
- Collections that grow large, where the README says Vec is faster

## How it is fast

Stores up to 16 elements inline in a MaybeUninit array and only moves to the heap on growth, so short-lived small vectors never call the allocator.

## What it costs

- Larger stack footprint (16 inline slots) than Vec

## Problems with the evidence

- Measures allocation avoidance, not push or pop speed
- No numbers beyond rounded ratios
- Unmaintained since 2024

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> - SmolVec is about 23 times faster than `std::Vec` for small push operations - SmolVec is about 22 times faster than `std::Vec` for small pop operations - For larger collections (1000+ elements), `std::Vec` outperforms SmolVec in push operations
>
> — [github.com/simplysabir/smolvec/blob/c1badcfd88b8099072f52f11d4214bf…](https://github.com/simplysabir/smolvec/blob/c1badcfd88b8099072f52f11d4214bf7177f8046/README.md)

> c.bench_function("push_std_vec", |b| {         b.iter(|| {             let mut vec = Vec::new();             for i in 0..4 {                 vec.push(black_box(i));
>
> — [github.com/simplysabir/smolvec/blob/c1badcfd88b8099072f52f11d4214bf…](https://github.com/simplysabir/smolvec/blob/c1badcfd88b8099072f52f11d4214bf7177f8046/benches/smolvec_bench.rs)

> const INLINE_CAPACITY: usize = 16;
>
> — [github.com/simplysabir/smolvec/blob/c1badcfd88b8099072f52f11d4214bf…](https://github.com/simplysabir/smolvec/blob/c1badcfd88b8099072f52f11d4214bf7177f8046/src/lib.rs)

</details>
