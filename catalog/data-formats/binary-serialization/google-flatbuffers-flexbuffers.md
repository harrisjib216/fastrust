# flexbuffers (schema-less FlexBuffers through serde)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Google's schema-less FlexBuffers format; through serde it wrote 1.1x-2.3x slower than serde_json and read about as fast, so it is no speed upgrade.

| | |
|---|---|
| **Beats** | serde_json 1.0.154, the usual schema-less, self-describing format, through serde; postcard 1.2.0 as the compact binary default |
| **Claimed result** | README: can be accessed without parsing, copying, or allocation, a huge win for efficiency, with a very compact encoding (no numbers). 2026-12-08 run, flexbuffers 25.12.19 vs serde_json 1.0.154: serialize 4.6367 ms vs 2.3535 ms (log), 71.743 ms vs 62.820 ms (mesh), 5.5869 ms vs 2.4376 ms (minecraft_savedata), 27.345 ms vs 13.017 ms (mk48); deserialize 5.1978 ms vs 4.6413 ms, 48.988 ms vs 69.860 ms, 5.0116 ms vs 5.5556 ms, 24.267 ms vs 24.153 ms; size 1829756 vs 1827461 bytes (log), 26609424 vs 26192883 (mesh), 1187688 vs 1623191 (minecraft_savedata), 5352680 vs 9390461 (mk48). postcard 1.2.0: serialize 272.27 µs (log) and 1.4247 ms (mk48). Ratios vs serde_json: serialize 1.14x-2.29x slower; deserialize 1.12x slower (log), 1.43x faster (mesh), 1.11x faster (minecraft_savedata), even (mk48); vs postcard 17.03x-19.19x slower to serialize (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log, mesh, minecraft_savedata and mk48 datasets through serde: serializing into a reused flexbuffers::FlexbufferSerializer and deserializing owned (and borrowed) types from flexbuffers::Reader::get_root, against serde_json and postcard. Lazy, schema-less access through the Reader without serde was not measured. |
| **Metric** | time |
| **Hardware** | Intel Xeon 6975P-C GitHub Actions runner |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.102.0-nightly (2026-12-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-11-06 |
| **Platforms** | portable |
| **Install** | cargo add flexbuffers |
| **Links** | [repository](https://github.com/google/flatbuffers) · [documentation](https://docs.rs/flexbuffers) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md) |

## Verdict

The README sells FlexBuffers as a huge win for efficiency with a very compact encoding. Through serde, the integration it advertises, the 2026-12-08 run had it serializing 1.14x-2.29x slower than serde_json on all four datasets and deserializing within about 1.1x either way except mesh (1.43x faster); its output was no smaller than JSON on log and mesh and 17x-19x slower to write than postcard.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- You need schema-less binary data that FlexBuffers implementations in other languages read, and you read a few fields lazily from large buffers with flexbuffers::Reader rather than deserializing everything

## Skip it when

- You deserialize whole structures through serde: it was no faster than serde_json and much slower than binary formats
- You want compact Rust-to-Rust data: postcard was 17x-19x faster to serialize and smaller
- You want small output after compression: its zstd-compressed log output was 691541 bytes against serde_json's 360727

## How it is fast

The format is designed so values can be read in place: containers carry their own type and width tags (8 to 64 bits), so a Reader can jump to a field without parsing the whole buffer. Going through serde gives up that advantage: every value is still decoded through the tagged reader, and the builder has to size and lay out each container as it writes.

## What it costs

- Self-describing, so field names travel with the data
- Encoded size swings by dataset: about JSON's size on log and mesh, smaller on minecraft_savedata and mk48

## Problems with the evidence

- The benchmark measures the serde path only; the README's no-parse access through flexbuffers::Reader is not measured anywhere public
- In the 2026-08-07 run (serde_json 1.0.151, AMD EPYC runner) flexbuffers also deserialized slower than serde_json on log, minecraft_savedata and mk48, so its small mesh and minecraft_savedata read wins here are not stable
- Shared cloud runners; single runs

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> schema-less binary format developed at Google. FlexBuffers can be accessed
>
> — [github.com/google/flatbuffers/blob/7e163021e59cca4f8e1e35a7c828b5c6…](https://github.com/google/flatbuffers/blob/7e163021e59cca4f8e1e35a7c828b5c6b7915953/rust/flexbuffers/README.md)

> without parsing, copying, or allocation. This is a huge win for efficiency,
>
> — [github.com/google/flatbuffers/blob/7e163021e59cca4f8e1e35a7c828b5c6…](https://github.com/google/flatbuffers/blob/7e163021e59cca4f8e1e35a7c828b5c6b7915953/rust/flexbuffers/README.md)

> FlexBuffers' design and implementation allows for a very compact encoding,
>
> — [github.com/google/flatbuffers/blob/7e163021e59cca4f8e1e35a7c828b5c6…](https://github.com/google/flatbuffers/blob/7e163021e59cca4f8e1e35a7c828b5c6b7915953/rust/flexbuffers/README.md)

> FlexBuffers supports [Serde](https://serde.rs/) for automatically serializing
>
> — [github.com/google/flatbuffers/blob/7e163021e59cca4f8e1e35a7c828b5c6…](https://github.com/google/flatbuffers/blob/7e163021e59cca4f8e1e35a7c828b5c6b7915953/rust/flexbuffers/README.md)

> | [flexbuffers 25.12.19][flexbuffers] | 4.6367 ms | 5.1978 ms | 3.8397 ms | 1829756 | 714318 | 691541 | 6.1238 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 2.3535 ms | 4.6413 ms | † | 1827461 | 470560 | 360727 | 4.1923 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [flexbuffers 25.12.19][flexbuffers] | 71.743 ms | 48.988 ms | 26609424 | 11901040 | 12486322 | 118.02 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 62.820 ms | 69.860 ms | 26192883 | 9566084 | 8584671 | 126.36 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [flexbuffers 25.12.19][flexbuffers] | 5.5869 ms | 5.0116 ms | 3.9119 ms | 1187688 | 557642 | 553730 | 4.3329 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 2.4376 ms | 5.5556 ms | † | 1623191 | 466527 | 359157 | 4.2997 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [flexbuffers 25.12.19][flexbuffers] | 27.345 ms | 24.267 ms | 5352680 | 2658295 | 2777967 | 25.401 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 13.017 ms | 24.153 ms | 9390461 | 2391679 | 1842767 | 29.643 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [postcard 1.2.0][postcard] | 272.27 µs | 1.9478 ms | 507.96 µs | 724953 | 302399 | 252968 | 2.3329 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [postcard 1.2.0][postcard] | 1.4247 ms | 3.3786 ms | 1311281 | 1083900 | 1041434 | 5.8486 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [flexbuffers 25.12.19][flexbuffers] | 5.2451 ms | 6.0013 ms | 4.9118 ms | 1829756 | 714318 | 691541 | 6.2047 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.2065 ms | 4.9455 ms | † | 1827461 | 470560 | 360727 | 4.2973 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flexbuffers 25.12.19][flexbuffers] | 6.3628 ms | 5.9023 ms | 4.9463 ms | 1187688 | 557642 | 553730 | 4.4544 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.0078 ms | 5.6338 ms | † | 1623191 | 466527 | 359157 | 4.4137 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flexbuffers 25.12.19][flexbuffers] | 31.759 ms | 29.658 ms | 5352680 | 2658295 | 2777967 | 24.766 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 16.353 ms | 25.540 ms | 9390461 | 2391679 | 1842767 | 27.394 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> flexbuffers::Reader::get_root(black_box(deserialize_buffer)).unwrap(),
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/src/bench_flexbuffers.rs)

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
