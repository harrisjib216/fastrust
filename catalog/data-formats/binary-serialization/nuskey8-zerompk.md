# zerompk (serde-free MessagePack)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> MessagePack with its own derives instead of serde; 3.6x-17.5x faster serialize and 1.2x-3.6x faster deserialize than rmp-serde, same bytes.

| | |
|---|---|
| **Beats** | rmp-serde 1.3.1 (MessagePack through serde, structs as arrays) |
| **Claimed result** | README: approximately 1.3 to 3.0 times faster than rmp_serde; own table (4-field struct, array format, 1000 times) 10.71 vs 54.38 μs serialize, 44.91 vs 76.95 μs deserialize. Independent run, zerompk 0.8.0 vs rmp-serde 1.3.1: serialize 274.45 µs vs 998.48 µs (log), 660.94 µs vs 11.582 ms (mesh), 287.54 µs vs 1.0529 ms (minecraft_savedata), 884.53 µs vs 6.7690 ms (mk48); deserialize 2.0288 ms vs 2.4843 ms, 2.2465 ms vs 8.0689 ms, 1.8870 ms vs 2.3345 ms, 3.8628 ms vs 7.6209 ms; borrow 717.41 µs vs 1.1099 ms (log), 808.57 µs vs 1.2680 ms (minecraft_savedata); size 784997 bytes for both (log). Ratios 3.64x-17.52x serialize, 1.22x-3.59x deserialize, 1.55x-1.57x borrow (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log (many small strings), mesh (f32 triangles), minecraft_savedata (nested saves) and mk48 (enum-heavy game state) datasets; zerompk::to_msgpack into a preallocated buffer and zerompk::from_msgpack into owned and borrowed types via its own derives, against rmp_serde::encode::write and rmp_serde::from_slice through serde. |
| **Metric** | time |
| **Hardware** | Intel Xeon 6975P-C GitHub Actions runner |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.102.0-nightly (2026-12-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-08-30 |
| **Platforms** | portable; no_std, no dependencies |
| **Install** | cargo add zerompk --features derive |
| **Links** | [repository](https://github.com/nuskey8/zerompk) · [documentation](https://docs.rs/zerompk) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md) |

## Verdict

The README's 1.3x-3.0x over rmp_serde holds and is conservative for serialization: in the independent 2026-12-08 run zerompk 0.8.0 serialized 3.6x-17.5x and deserialized 1.22x-3.59x faster than rmp-serde 1.3.1 on all four datasets, with byte-identical output on log and mesh.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- You need real MessagePack (interoperable with other languages) and rmp-serde shows up in profiles
- Serialization-heavy or float-array-heavy payloads, where the gap is largest
- no_std targets

## Skip it when

- Your types rely on serde attributes or third-party serde impls: zerompk does not use serde traits
- You don't need MessagePack compatibility: bitcode, wincode or postcard were faster in the same run
- You want a long-established crate: zerompk first shipped in 2026-03

## How it is fast

Its ToMessagePack/FromMessagePack derives generate direct field-by-field code instead of going through serde's Serializer and Visitor layers, with aggressive inlining, fewer bounds checks and its own Read/Write traits; map-format field names are matched with an automaton. Borrowed decoding hands out &str and &[u8] that point into the input.

## What it costs

- Separate derive macros and traits from serde: types used with serde formats need both derives
- Borrowed decoding limited to &str and &[u8], as the README notes

## Problems with the evidence

- The README's own chart is an image and its tables give no hardware; the catalog relies on the independent run
- rmp-serde is benchmarked in its default compact mode (structs as arrays); map-format encoding is not in the independent run
- zerompk output was slightly smaller than rmp-serde's on minecraft_savedata and mk48 (416025 vs 424533 bytes), so the two encode some enums differently
- Shared cloud runner; single run

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Compared to [rmp_serde](https://github.com/3Hren/msgpack-rust), it operates approximately 1.3 to 3.0 times faster and is implemented without relying on any libraries, including `std`.
>
> — [github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc76208…](https://github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc762085faa4/README.md)

> ### Serialize/Deserialize Struct (with 4 fields, array format) 1000 times
>
> — [github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc76208…](https://github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc762085faa4/README.md)

> | `rmp_serde`         |  54.38 μs |    76.95 μs |
>
> — [github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc76208…](https://github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc762085faa4/README.md)

> | `zerompk`           |  10.71 μs |    44.91 μs |
>
> — [github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc76208…](https://github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc762085faa4/README.md)

> Serde is an excellent abstraction layer for serializers, but it comes with a (slight but non-negligible for serializers) performance cost.
>
> — [github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc76208…](https://github.com/nuskey8/zerompk/blob/8945dbb704bb74d967bb834641a9cc762085faa4/README.md)

> | messagepack:<br> [zerompk 0.8.0][zerompk] | 274.45 µs | 2.0288 ms | 717.41 µs | 784997 | 325384 | 277608 | 2.7271 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 998.48 µs | 2.4843 ms | 1.1099 ms | 784997 | 325384 | 277608 | 2.7201 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [zerompk 0.8.0][zerompk] | 660.94 µs | 2.2465 ms | 8125006 | 6494876 | 6391037 | 47.016 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 11.582 ms | 8.0689 ms | 8125006 | 6494876 | 6391037 | 45.448 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [zerompk 0.8.0][zerompk] | 287.54 µs | 1.8870 ms | 808.57 µs | 416025 | 243812 | 224965 | 1.5888 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 1.0529 ms | 2.3345 ms | 1.2680 ms | 424533 | 245214 | 226077 | 1.5958 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [zerompk 0.8.0][zerompk] | 884.53 µs | 3.8628 ms | 1675866 | 1230968 | 1195006 | 7.8546 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 6.7690 ms | 7.6209 ms | 1745322 | 1261627 | 1228923 | 8.0378 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> zerompk::to_msgpack(black_box(data), black_box(&mut serialize_buffer)).unwrap();
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/src/bench_zerompk.rs)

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
