# scales / scale-serialization (dynamic SCALE codec, against scale-value)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> serde-based dynamic SCALE codec with a compact type registry: 1.7x faster than scale-value decoding to JSON; its 5x/27x headline compares unlike operations.

| | |
|---|---|
| **Beats** | scale-value (Parity's dynamic SCALE Value type) for type-info-driven encoding and decoding; parity-scale-codec for the static derive path |
| **Claimed result** | Transfer struct (73 bytes): encode parity-scale-codec 15 ns, scales (serde) 283 ns, scale-value 1.6 µs. Decode + field access 48 ns, 73 ns (iter), 2.0 µs. Decode to JSON scales 1.7 µs vs scale-value 2.9 µs. README: ~5× faster than scale-value on encode and ~27× faster on decode |
| **Workload** | Encode and decode a 4-field Transfer struct (73 bytes of SCALE) with type information from a compressed registry |
| **Metric** | Criterion time per operation |
| **Measured** | 2026-03 |
| **Last commit** | 2024-01-17 |
| **Platforms** | Any (no_std capable; aimed at embedded and zkVM targets) |
| **Install** | cargo add scale-serialization |
| **Links** | [repository](https://github.com/virto-network/scales) · [documentation](https://docs.rs/scale-serialization) · [benchmark](https://docs.rs/crate/scale-serialization/1.0.0/source/README.md) |

## Verdict

The README's '~5x faster on encode and ~27x on decode, while staying fully dynamic' compares different work. The 283 ns encode number is scales encoding a compile-time Rust struct through serde, not its dynamic JSON-plus-registry path, against scale-value encoding a dynamic Value; the 73 ns decode is a lazy zero-copy field iteration against scale-value's full allocating decode. The like-for-like row, decoding to JSON, is 1.7 vs 2.9 us, 1.7x (derived from page data). Against parity-scale-codec, the static default, scales is about 19x slower to encode (283 vs 15 ns, derived from page data).

**Why tier C:** First-party; the Criterion bench ships in the published crate, but no hardware or toolchain is given and the headline ratios mix non-equivalent operations.

## Use it when

- You must handle SCALE data whose types are only known at runtime (wallets, indexers, zkVM guests) and want less allocation than scale-value

## Skip it when

- Types are known at compile time: parity-scale-codec derives were 19x faster to encode and faster to decode

## How it is fast

Decodes lazily from borrowed bytes (a Value is a cursor over the input plus a type id) and uses a compressed registry mapped to serde's data model, instead of building an owned Value tree.

## What it costs

- Field-by-name access re-walks the encoding from the start; use the iterator for many fields

## Problems with the evidence

- Encode comparison uses scales' static serde path, not its dynamic path
- Decode comparison is lazy iteration vs full materialization
- Hardware not stated; the 1.0.0 source is not on the GitHub repo's main branch

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | Encode | 15 ns | 283 ns | 1.6 µs |
>
> — [docs.rs/crate/scale-serialization/1.0.0/source/README.md](https://docs.rs/crate/scale-serialization/1.0.0/source/README.md)

> | Decode + field access | 48 ns | 73 ns (iter) | 2.0 µs |
>
> — [docs.rs/crate/scale-serialization/1.0.0/source/README.md](https://docs.rs/crate/scale-serialization/1.0.0/source/README.md)

> | Decode → JSON | — | 1.7 µs | 2.9 µs |
>
> — [docs.rs/crate/scale-serialization/1.0.0/source/README.md](https://docs.rs/crate/scale-serialization/1.0.0/source/README.md)

> scales is ~5× faster than scale-value on encode and ~27× faster on decode, while staying fully dynamic.
>
> — [docs.rs/crate/scale-serialization/1.0.0/source/README.md](https://docs.rs/crate/scale-serialization/1.0.0/source/README.md)

> group.bench_function("scales (serde)", |b| {         b.iter(|| scale_serialization::to_vec(black_box(&transfer)).unwrap())     });
>
> — [docs.rs/crate/scale-serialization/1.0.0/source/benches/comparison.rs](https://docs.rs/crate/scale-serialization/1.0.0/source/benches/comparison.rs)

> group.bench_function("scales (json + type_info)", |b| {
>
> — [docs.rs/crate/scale-serialization/1.0.0/source/benches/comparison.rs](https://docs.rs/crate/scale-serialization/1.0.0/source/benches/comparison.rs)

> // Sequential field iteration (cursor-based, O(n))
>
> — [docs.rs/crate/scale-serialization/1.0.0/source/benches/comparison.rs](https://docs.rs/crate/scale-serialization/1.0.0/source/benches/comparison.rs)

</details>
