# serde_fast_flatten (faster #[serde(flatten)] derive)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Drop-in derive macros that make deserializing #[serde(flatten)] structs about 2.25x faster, as fast as an unflattened layout.

| | |
|---|---|
| **Beats** | serde's own derive(Deserialize) with #[serde(flatten)], via serde_json |
| **Claimed result** | Intel Ultra 9 185H, 1,000 values via serde_json: deserialize serde flatten 279.89 µs vs fast_flatten 124.20 µs vs unflattened 123.06 µs; serialize 53.522 µs vs 54.467 µs |
| **Workload** | serde_json round trips of a Vec of 1,000 small structs containing one flattened sub-struct |
| **Metric** | median time (Criterion) |
| **Hardware** | Intel Core Ultra 9 185H |
| **Measured** | 2025-02 |
| **Last commit** | 2025-02-16 |
| **Platforms** | Any Rust target |
| **Install** | cargo add serde_fast_flatten --features derive |
| **Links** | [repository](https://github.com/maartendeprez/serde_fast_flatten) · [documentation](https://docs.rs/serde_fast_flatten) · [benchmark](https://github.com/maartendeprez/serde_fast_flatten/blob/98fa08ca747ec08ca8eedc4e3d1cc5b69534395f/Readme.md) |

## Verdict

Deserializing 1,000 flattened structs from JSON took 124.20 µs with the crate's derive against 279.89 µs with serde's flatten (2.25x, derived from page data), essentially the cost of the unflattened layout (123.06 µs). Serialization is unchanged (54.467 vs 53.522 µs). The gain is specific to deserializing flattened structs, where serde buffers unknown fields into an intermediate map.

**Why tier C:** First-party Criterion bench in the repository (serde_fast_flatten/benches/benchmark.rs) with the CPU named; one small struct shape, no toolchain stated.

## Use it when

- APIs or configs that deserialize many structs using #[serde(flatten)]
- You need flatten with a non-self-describing format such as bincode

## Skip it when

- Enums with flatten (only structs are supported)
- Serialization-only paths, where serde's derive is as fast

## How it is fast

Instead of collecting every unrecognised key into a buffered Content map for the flattened child to re-read, the generated code asks each flattened struct which field names it owns and dispatches keys to it directly; this also works with non-self-describing formats.

## What it costs

- Every struct in the flatten chain must switch to the crate's derives

## Problems with the evidence

- One struct shape, one machine
- Only tested with flatten attributes; other serde attributes may not be supported

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | serialize/serde_flatten       | 53.415 µs | 53.522 µs | 53.634 µs | | serialize/serde_unflattened   | 76.089 µs | 76.279 µs | 76.483 µs | | serialize/fast_flatten        | 54.318 µs | 54.467 µs | 54.647 µs |
>
> — [github.com/maartendeprez/serde_fast_flatten/blob/98fa08ca747ec08ca8…](https://github.com/maartendeprez/serde_fast_flatten/blob/98fa08ca747ec08ca8eedc4e3d1cc5b69534395f/Readme.md)

> | deserialize/serde_flatten     | 279.46 µs | 279.89 µs | 280.32 µs | | deserialize/serde_unflattened | 122.75 µs | 123.06 µs | 123.43 µs | | deserialize/fast_flatten      | 124.03 µs | 124.20 µs | 124.38 µs |
>
> — [github.com/maartendeprez/serde_fast_flatten/blob/98fa08ca747ec08ca8…](https://github.com/maartendeprez/serde_fast_flatten/blob/98fa08ca747ec08ca8eedc4e3d1cc5b69534395f/Readme.md)

> On my machine (Intel Ultra 9 185H) this gives the following results:
>
> — [github.com/maartendeprez/serde_fast_flatten/blob/98fa08ca747ec08ca8…](https://github.com/maartendeprez/serde_fast_flatten/blob/98fa08ca747ec08ca8eedc4e3d1cc5b69534395f/Readme.md)

> let xs = (0..1000).map(|_| test_value()).collect::<Vec<_>>();             let s = serde_json::to_string(&xs).unwrap();             b.iter(move || serde_json::from_str::<Vec<T>>(&s).unwrap())
>
> — [github.com/maartendeprez/serde_fast_flatten/blob/98fa08ca747ec08ca8…](https://github.com/maartendeprez/serde_fast_flatten/blob/98fa08ca747ec08ca8eedc4e3d1cc5b69534395f/serde_fast_flatten/benches/benchmark.rs)

</details>
