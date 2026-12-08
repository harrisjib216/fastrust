# msgpacker (MessagePack-style encoding with its own derives)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> MessagePack-style encoder with its own derives; 3.6x-20x faster serialize and up to 2.4x faster deserialize than rmp-serde, but derived structs are not standard MessagePack.

| | |
|---|---|
| **Beats** | rmp-serde 1.3.1 (MessagePack through serde, structs as arrays) |
| **Claimed result** | README (AMD EPYC 7402P, target-cpu=native): pack alloc 1 67.629 ns vs rmps 322.38 ns, pack alloc 1000 66.081 µs vs 105.28 µs; unpack owned 1 137.10 ns vs 251.77 ns, unpack owned 1000 231.64 µs vs 333.20 µs. Independent run, msgpacker 0.7.2 vs rmp-serde 1.3.1: serialize 274.24 µs vs 998.48 µs (log), 580.58 µs vs 11.582 ms (mesh), 272.75 µs vs 1.0529 ms (minecraft_savedata), 870.64 µs vs 6.7690 ms (mk48); deserialize 2.1608 ms vs 2.4843 ms, 3.3536 ms vs 8.0689 ms, 2.3045 ms vs 2.3345 ms, 4.1656 ms vs 7.6209 ms; borrow 794.82 µs vs 1.1099 ms (log); size 764996 vs 784997 bytes (log), 7500005 vs 8125006 (mesh). Ratios 3.64x-19.95x serialize, 1.01x-2.41x deserialize; README 1.44x-4.77x (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log, mesh, minecraft_savedata and mk48 datasets; msgpacker's derived Packable::pack into a reused EncoderSlice over a preallocated buffer and Unpackable::unpack into owned (and borrowed) types, against rmp_serde::encode::write into a preallocated slice and rmp_serde::from_slice through serde. |
| **Metric** | time |
| **Hardware** | Intel Xeon 6975P-C GitHub Actions runner (independent run); AMD EPYC 7402P (README) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.102.0-nightly (2026-12-06); bench profile lto = true; no target-cpu flag (the README's own table used -C target-cpu=native) |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-10-04 |
| **Platforms** | portable; no_std |
| **Install** | cargo add msgpacker |
| **Links** | [repository](https://codeberg.org/vlopes11/msgpacker) · [documentation](https://docs.rs/msgpacker) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md) |

## Verdict

The README's own table shows msgpacker ahead of rmp-serde, and the independent 2026-12-08 run agrees: 3.6x-20x faster serialize and 1.01x-2.4x faster deserialize on all four datasets. Part of the gain is format: its derived structs omit the MessagePack array header, so the bytes are smaller and not readable by standard MessagePack decoders.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated. The README's own table names the CPU and RUSTFLAGS.

## Use it when

- Both ends are Rust using msgpacker's derives, and rmp-serde's serialization cost matters
- Float-heavy payloads: serialize was 20x faster on the mesh dataset

## Skip it when

- You need interoperable MessagePack: derived structs omit the array header, so other MessagePack decoders cannot read them; zerompk was about as fast and writes standard MessagePack
- Deserialization-bound string-heavy data: only 1.01x-1.15x faster on log and minecraft_savedata
- Your types depend on serde attributes (the serde feature goes through serde_json::Value and is slower, per the README)

## How it is fast

Its derive writes each field directly through bytes::BufMut with no serde layer and no per-struct array header; decoding reads fields in order from a slice and can borrow strings from the input.

## What it costs

- Derived struct encoding is not wire-compatible with standard MessagePack
- Separate traits from serde; mixed-type arrays need the serde_json::Value workaround

## Problems with the evidence

- Not a like-for-like format comparison: msgpacker's smaller output (60 vs 65 bytes per mesh triangle, derived from page data) comes from leaving out struct headers, as zerompk's README points out
- The README's table is first-party, built with target-cpu=native, and gives no date or versions for rmp-serde
- Shared cloud runner; single run

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> This crate targets simplicity and performance. It extends [bytes](https://crates.io/crates/bytes) `BufMut`, for increased interoperability.
>
> — [codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0…](https://codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0e01f294604ab611d/README.md)

> Results obtained with `AMD EPYC 7402P 24-Core Processor`.
>
> — [codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0…](https://codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0e01f294604ab611d/README.md)

> | pack alloc 1         | 67.629 ns | 251.75 ns       | 322.38 ns | 277.77 ns |
>
> — [codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0…](https://codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0e01f294604ab611d/README.md)

> | pack alloc 1000      | 66.081 µs | 67.055 µs       | 105.28 µs | 66.911 µs |
>
> — [codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0…](https://codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0e01f294604ab611d/README.md)

> | unpack owned 1       | 137.10 ns | 92.482 ns       | 251.77 ns | 138.14 ns |
>
> — [codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0…](https://codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0e01f294604ab611d/README.md)

> | unpack owned 1000    | 231.64 µs | 205.06 µs       | 333.20 µs | 221.33 µs |
>
> — [codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0…](https://codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0e01f294604ab611d/README.md)

> RUSTFLAGS="-C target-cpu=native" cargo bench --profile bench
>
> — [codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0…](https://codeberg.org/vlopes11/msgpacker/raw/commit/17108defc1b5dc0a731463b0e01f294604ab611d/README.md)

> In msgpacker, structs are always represented as arrays, but the discriminating header is omitted. Therefore, binaries serialized by msgpacker are not compatible with properly implemented MessagePack serializers, making strict comparisons invalid.
>
> — [github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc76208…](https://github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc762085faa4/README.md)

> | messagepack:<br> [msgpacker 0.7.2][msgpacker] | 274.24 µs | 2.1608 ms | 794.82 µs | 764996 | 315291 | 264212 | 2.5944 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 998.48 µs | 2.4843 ms | 1.1099 ms | 784997 | 325384 | 277608 | 2.7201 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [msgpacker 0.7.2][msgpacker] | 580.58 µs | 3.3536 ms | 7500005 | 6058442 | 6014500 | 9.2007 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 11.582 ms | 8.0689 ms | 8125006 | 6494876 | 6391037 | 45.448 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [msgpacker 0.7.2][msgpacker] | 272.75 µs | 2.3045 ms | 1.0223 ms | 391251 | 236877 | 220395 | 1.5357 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 1.0529 ms | 2.3345 ms | 1.2680 ms | 424533 | 245214 | 226077 | 1.5958 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [msgpacker 0.7.2][msgpacker] | 870.64 µs | 4.1656 ms | 1458773 | 1156055 | 1137788 | 6.7110 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 6.7690 ms | 7.6209 ms | 1745322 | 1261627 | 1228923 | 8.0378 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> T::pack(black_box(data), black_box(&mut encoder));
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/src/bench_msgpacker.rs)

> rustc 1.102.0-nightly (d25cb0721 2026-12-06)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> Model name: Intel(R) Xeon(R) 6975P-C
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> ## Last updated: 2026-12-08 00:57:38
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

</details>
