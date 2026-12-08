# DLHN (schemaless binary format, serde implementation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Compact schemaless binary format claiming to be "blazing fast"; it was slower than bincode 1.3 on every dataset of the benchmark it cites, though 1.4x-1.6x smaller.

| | |
|---|---|
| **Beats** | bincode 1.3.3 through serde (default fixed-width integer config) |
| **Claimed result** | README: blazing fast and small, pointing to rust_serialization_benchmark. 2026-08-07 run, dlhn 0.1.7 vs bincode 1.3.3: serialize 584.33 µs vs 464.75 µs (log), 5.6320 ms vs 4.8569 ms (mesh), 594.36 µs vs 518.86 µs (minecraft_savedata), 3.7458 ms vs 3.0615 ms (mk48); deserialize 2.0570 ms vs 1.6158 ms, 6.3985 ms vs 3.6395 ms, 2.1800 ms vs 1.5229 ms, 6.0108 ms vs 3.5351 ms; size 724953 vs 1045784 bytes (log). postcard 1.1.3 on log: 365.36 µs serialize, 1.8405 ms deserialize, 724953 bytes. dlhn 1.15x-1.26x slower serialize, 1.27x-1.76x slower deserialize, 1.41x-1.56x smaller (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log, mesh, minecraft_savedata and mk48 datasets through serde; dlhn's Serializer writing into a preallocated slice and its Deserializer reading owned types from a byte slice (borrowed decoding not implemented), against bincode 1.3.3 through serde. |
| **Metric** | time |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-08-07 |
| **Last commit** | 2024-04-26 |
| **Platforms** | portable |
| **Install** | cargo add dlhn |
| **Links** | [repository](https://github.com/otake84/dlhn) · [documentation](https://docs.rs/dlhn) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md) |

## Verdict

"Blazing fast" doesn't hold in the benchmark its README links to: in the 2026-08-07 run dlhn 0.1.7 was 1.15x-1.26x slower to serialize and 1.27x-1.76x slower to deserialize than bincode 1.3.3 on every dataset. Only the size claim holds (1.4x-1.6x smaller), and postcard produced the same log size faster.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- You specifically need the DLHN wire format

## Skip it when

- You want speed: bincode, postcard, bitcode and others in the same run were faster
- You want small output from serde types: postcard gave the same size (724953 bytes on log) and was faster both ways
- You need borrowed decoding or an actively maintained crate

## How it is fast

It isn't notably fast: it uses variable-length integers like postcard, which shrinks output but costs encode and decode work compared with bincode 1's fixed-width integers.

## What it costs

- Varint encoding: smaller than bincode 1 but slower to encode and decode
- Borrowed (&str) decoding not implemented

## Problems with the evidence

- Last benchmarked on 2026-08-07; the crate has not changed since 2024, so the result should still stand
- Shared cloud runner; single run

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> DLHN is a blazing fast and small data serialization format.
>
> — [github.com/otake84/dlhn/blob/f188e5f56fa212ddfd34e1f13cdb61ff5065ca…](https://github.com/otake84/dlhn/blob/f188e5f56fa212ddfd34e1f13cdb61ff5065caf1/README.md)

> It is designed for blazing fast serialization and deserialization with the smallest possible data size without the need for schema file.
>
> — [github.com/otake84/dlhn/blob/f188e5f56fa212ddfd34e1f13cdb61ff5065ca…](https://github.com/otake84/dlhn/blob/f188e5f56fa212ddfd34e1f13cdb61ff5065caf1/README.md)

> [Rust serialization benchmark](https://github.com/djkoloski/rust_serialization_benchmark)
>
> — [github.com/otake84/dlhn/blob/f188e5f56fa212ddfd34e1f13cdb61ff5065ca…](https://github.com/otake84/dlhn/blob/f188e5f56fa212ddfd34e1f13cdb61ff5065caf1/README.md)

> | [dlhn 0.1.7][dlhn] | 584.33 µs | 2.0570 ms | † | 724953 | 301446 | 253056 | 2.3005 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 464.75 µs | 1.6158 ms | 495.21 µs | 1045784 | 373127 | 311553 | 3.6551 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [postcard 1.1.3][postcard] | 365.36 µs | 1.8405 ms | 612.43 µs | 724953 | 302399 | 252968 | 2.3287 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [dlhn 0.1.7][dlhn] | 5.6320 ms | 6.3985 ms | 6000003 | 5378495 | 5346897 | 7.4020 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 4.8569 ms | 3.6395 ms | 6000008 | 5378500 | 5346908 | 7.2277 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [dlhn 0.1.7][dlhn] | 594.36 µs | 2.1800 ms | † | 366496 | 220600 | 205586 | 1.4832 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 518.86 µs | 1.5229 ms | 721.15 µs | 569975 | 240525 | 231884 | 1.8242 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [dlhn 0.1.7][dlhn] | 3.7458 ms | 6.0108 ms | 1311281 | 1077520 | 1046095 | 5.9263 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 3.0615 ms | 3.5351 ms | 1854234 | 1141994 | 1048745 | 7.3027 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> // dlhn both has a deserialize api that takes `std::io::Read` and has not yet implemented decoding
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/src/bench_dlhn.rs)

> rustc 1.99.0-nightly (84b36a78a 2026-08-06)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> Model name: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> ## Last updated: 2026-08-07 04:09:55
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

</details>
