# soa-rs (Vec-like structure-of-arrays container)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Derive-macro structure-of-arrays Vec: one README microbenchmark shows 22 us vs 132 us for Vec<struct> (6x) on a dot-product sum, without saying which Vec loop.

| | |
|---|---|
| **Beats** | Vec<T> of structs (array-of-structures layout) |
| **Claimed result** | Sum of dot products of 2^16 4D vectors: Vec 132 us vs Soa 22 us, a 6x improvement |
| **Workload** | Criterion benchmark summing the dot products of two collections of 65,536 Vec4 values (four f32 fields, each field 64-byte aligned in the SoA). |
| **Metric** | time (us per iteration) |
| **Measured** | 2024-02 |
| **Last commit** | 2026-07-26 |
| **Platforms** | Any Rust target; no_std |
| **Install** | cargo add soa-rs |
| **Links** | [repository](https://github.com/tim-harding/soa-rs) · [documentation](https://docs.rs/soa-rs) · [benchmark](https://github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c815af952/README.md) |

## Verdict

The single published number is a Criterion microbenchmark summing dot products of 2^16 four-float vectors: 132 us with Vec against 22 us with Soa, the README's 6x. The README links the chunked Soa loop (eight running sums) but does not say whether the 132 us is the plain Vec loop or the matching chunked-Vec loop, so part of the gap may come from the different reduction rather than the layout; no hardware, toolchain or date is given and the figure dates from February 2024, before the soapy-to-soa-rs rename.

**Why tier C:** First-party; the benchmark source is public, but one sentence reports one pair of numbers with no hardware or rustc version.

## Use it when

- Hot loops that read a few fields of many small structs, especially numeric code that should vectorize
- You want SoA layout without hand-maintaining parallel Vecs

## Skip it when

- Code that usually touches whole elements, or needs &T to an element: Soa hands out per-field references instead
- Small collections where layout doesn't matter

## How it is fast

Stores each field of the struct in its own contiguous, optionally aligned array inside one allocation, so a loop that reads a few fields streams only those bytes and the compiler can vectorize across elements instead of shuffling interleaved fields.

## What it costs

- Elements are accessed through generated Ref/RefMut types rather than &T
- Each push writes to several arrays

## Problems with the evidence

- One microbenchmark on unstated hardware, from February 2024
- The README doesn't say whether the 132 us Vec figure is the plain or the chunked Vec loop; the benchmark file has both

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> comparison that sums the dot products of 2¹⁶ 4D vectors. The `Vec` version runs in 132µs and the `Soa` version runs in 22µs, a 6x improvement.
>
> — [github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c…](https://github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c815af952/README.md)

> [benchmark](https://github.com/tim-harding/soa-rs/blob/92c12415d1fb8b9f2a015b35ff02a23b0e3aaa96/soa-rs-testing/benches/benchmark.rs#L82-L88)
>
> — [github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c…](https://github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c815af952/README.md)

> let soa1: Soa<_> = rng.collect_vec4(1 << 16);
>
> — [github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c…](https://github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c815af952/soa-rs-testing/benches/benchmark.rs)

> c.bench_function("chunked-soa", |b| {
>
> — [github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c…](https://github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c815af952/soa-rs-testing/benches/benchmark.rs)

> c.bench_function("chunked-vec", |b| {
>
> — [github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c…](https://github.com/tim-harding/soa-rs/blob/016d80e3f3db313882aa18c2efa81e7c815af952/soa-rs-testing/benches/benchmark.rs)

</details>
