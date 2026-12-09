# soa_derive (struct-of-arrays derive)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Derive macro that turns a struct into a struct-of-arrays Vec; 4.4x faster than Vec<T> for a two-field scan over large 240-byte structs, no gain for small structs.

| | |
|---|---|
| **Beats** | A plain Vec<T> of the same struct (array of structs), iterated field by field |
| **Claimed result** | Sum of two fields, 240-byte struct: 93,719 vs 415,315 ns/iter at 100k elements, 9,253 vs 10,087 ns/iter at 10k; 24-byte struct at 100k: 93,301 vs 93,377 ns/iter; push: 39 vs 50 ns (big), 4 vs 3 ns (small). About 4.4x, 1.09x and 1.0x on the loops (ratios derived from page data) |
| **Workload** | Build a Vec<Small> (three f64, 24 bytes) or Vec<Big> (two f64 triples, an 18-usize array and two Strings, 240 bytes) and the derived SmallVec/BigVec, then time a loop summing two fields over 10k or 100k elements, and a single push |
| **Metric** | ns per iteration (bencher crate) |
| **Measured** | 2022-06 |
| **Last commit** | 2025-12-17 |
| **Platforms** | Any (proc-macro, no unsafe platform code) |
| **Install** | cargo add soa_derive |
| **Links** | [repository](https://github.com/lumol-org/soa-derive) · [documentation](https://docs.rs/soa_derive) · [benchmark](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md) |

## Verdict

In the README's own run the struct-of-arrays layout only pays off for the 240-byte struct at 100k elements, where summing two fields took 93,719 ns against 415,315 ns for Vec<Big> (about 4.4x). At 10k elements, which fit in cache, the gain is about 9% (9,253 vs 10,087 ns), the 24-byte struct shows no difference (93,301 vs 93,377 ns), and pushing a small element is slower (4 vs 3 ns). The AoS loop in the benchmark also does an extra multiply per element that the SoA loop does not.

**Why tier C:** First-party nightly-style #[bench] output in the README with the benchmark source in the repository; the machine, OS and rustc version are not given ('on my machine').

## Use it when

- Hot loops read a few fields of large structs across many elements (particle or atom data, game entities)
- The data set is larger than the CPU caches
- You want SIMD-friendly contiguous arrays per field without hand-maintaining parallel Vecs

## Skip it when

- The struct is small (the 24-byte case showed no difference)
- Most accesses use the whole element, or the collection fits in cache
- You rely on APIs that need a &T or &mut T to a contiguous element; the generated vector hands out reference structs instead

## How it is fast

#[derive(StructOfArray)] generates a FooVec holding one Vec per field. A loop that reads two fields then streams through two dense arrays instead of pulling every 240-byte struct (Strings and an 18-word array included) through the cache, so far fewer cache lines are touched once the data no longer fits in cache.

## What it costs

- Generated types (FooVec, FooRef, FooSlice) replace Vec<Foo> in signatures and need their own trait impls
- Pushing or removing an element touches one Vec per field

## Problems with the evidence

- The numbers were last updated in June 2022 with no hardware, OS or rustc version
- The AoS big-struct loop computes position.0 + velocity.0 * 0.1 while the SoA loop computes position.0 + velocity.0, so the two do slightly different work
- One run of the bencher harness, with wide error bars on the AoS 100k case (+/- 72,861 ns)

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> Here are a few simple benchmarks results, on my machine:
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> test aos_big_do_work_100k   ... bench:     415,315 ns/iter (+/- 72,861)
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> test soa_big_do_work_100k   ... bench:      93,719 ns/iter (+/- 2,793)
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> test aos_big_do_work_10k    ... bench:      10,087 ns/iter (+/- 219)
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> test soa_big_do_work_10k    ... bench:       9,253 ns/iter (+/- 103)
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> test aos_small_do_work_100k ... bench:      93,377 ns/iter (+/- 1,106)
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> test soa_small_do_work_100k ... bench:      93,301 ns/iter (+/- 1,765)
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> test aos_big_push           ... bench:          50 ns/iter (+/- 10)
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> test soa_big_push           ... bench:          39 ns/iter (+/- 13)
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> test aos_small_push         ... bench:           3 ns/iter (+/- 1)
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> test soa_small_push         ... bench:           4 ns/iter (+/- 1)
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> versions of the same code, using a small (24 bytes) and a big (240 bytes) struct.
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/README.md)

> s += v.position.0 + v.velocity.0 * 0.1;
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/benches/soa.rs)

> s += position.0 + velocity.0;
>
> — [github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9…](https://github.com/lumol-org/soa-derive/blob/35d63bae727bdc8b550e53f03457a9d4d2883d09/benches/soa.rs)

</details>
