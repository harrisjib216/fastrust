# serde_cbor (CBOR through serde, archived)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Archived serde CBOR crate that still beat serde_json in 2026: 1.9x-2.4x faster serialize, 1.35x-2.9x faster deserialize, 1.3x-2x smaller output, but unmaintained since 2021.

| | |
|---|---|
| **Beats** | serde_json 1.0.151 as the wire or disk format (to_writer and from_slice into owned types) |
| **Claimed result** | Claimed: CBOR is "small and very fast to parse", no numbers. vs serde_json 1.0.151 (2026-08-07 run, the last to include serde_cbor): serialize 1.5733 ms vs 3.2065 ms (log), 29.251 ms vs 70.152 ms (mesh), 1.5775 ms vs 3.0078 ms (minecraft_savedata), 8.5231 ms vs 16.353 ms (mk48); deserialize 3.6718 ms vs 4.9455 ms, 28.911 ms vs 83.491 ms, 3.5958 ms vs 5.6338 ms, 15.374 ms vs 25.540 ms; size 1407835 vs 1827461, 13122324 vs 26192883, 1109821 vs 1623191, 6012373 vs 9390461 bytes. Ratios 1.91x-2.40x faster serialize, 1.35x-2.89x faster deserialize, 1.30x-2.00x smaller (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log (HTTP request logs, many small strings), mesh (float triangles), minecraft_savedata (structured saves) and mk48 (game state) datasets; serde_cbor::to_writer into a preallocated slice and serde_cbor::from_slice into owned types, against serde_json::to_writer and serde_json::from_slice; both through serde, with structs written as maps keyed by field name. |
| **Metric** | time; size in bytes |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-08-07 |
| **Last commit** | 2021-08-15 |
| **Platforms** | portable; no_std supported |
| **Install** | cargo add serde_cbor |
| **Links** | [repository](https://github.com/pyfisch/cbor) · [documentation](https://docs.rs/serde_cbor) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md) |

## Verdict

The README's claim that CBOR is very fast to parse held against serde_json in the last independent run to include it (2026-08-07): serde_cbor 0.11.2 serialized 1.91x-2.40x and deserialized 1.35x-2.89x faster, with 1.30x-2.00x smaller output. But the repository was archived in 2021 with an unmaintained advisory, the benchmark dropped it two weeks after that run, and ciborium, the first replacement its author and the advisory suggest, is slower than serde_json.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- An existing project already uses it and it works: its author says there is no need to switch, and it was faster than serde_json on every dataset.
- Float- or number-heavy payloads that must be CBOR, where the gap over JSON is largest (2.40x serialize, 2.89x deserialize on mesh).

## Skip it when

- New code: the crate is archived with an unmaintained advisory and gets no fixes.
- You want a maintained, fast CBOR crate: look at cbor4ii or minicbor. ciborium, the replacement listed first by its author, deserialized 2.48x-3.42x slower than serde_cbor in the same run.
- Both ends are Rust: bincode 1.3.3 deserialized 2.27x-7.94x faster than serde_cbor in the same run.

## How it is fast

CBOR writes integers and floats in binary and puts lengths in front of strings, arrays and maps, so the decoder never scans for quotes or escapes and never parses decimal digits, and from_slice decodes straight from a byte slice. The gap is largest on float-heavy mesh data (2.89x on deserialize), where JSON pays for formatting and parsing floats as text; on string-heavy logs it is 1.35x, because every struct still carries its field names as strings, as in JSON.

## What it costs

- No releases since 0.11.2 (2021-08-15); cargo audit and cargo deny flag it as unmaintained.
- Migrating is one-way safe: ciborium decodes serde_cbor's output, but serde_cbor may not decode ciborium's.

## Problems with the evidence

- serde_cbor was removed in the benchmark's 2026-08 cleanup of unmaintained crates, so these are its last numbers and will not be refreshed.
- Measured against serde_json 1.0.151; serde_json 1.0.154 was faster on log in the 2026-11-05 run (deserialize 4.5987 ms vs 4.9455 ms, on a different CPU), which would narrow the 1.35x log gap.
- Shared cloud runner; single run.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-05</summary>

> ## PROJECT IS ARCHIVED
>
> — [github.com/pyfisch/cbor/blob/347a3f096d5a1e8e380b9968e74838c9037a5b…](https://github.com/pyfisch/cbor/blob/347a3f096d5a1e8e380b9968e74838c9037a5b14/README.md)

> of the JSON data model that is small and very fast to parse.
>
> — [github.com/pyfisch/cbor/blob/347a3f096d5a1e8e380b9968e74838c9037a5b…](https://github.com/pyfisch/cbor/blob/347a3f096d5a1e8e380b9968e74838c9037a5b14/README.md)

> If the crate works for you there is no need to switch to another implementation.
>
> — [github.com/pyfisch/cbor/blob/347a3f096d5a1e8e380b9968e74838c9037a5b…](https://github.com/pyfisch/cbor/blob/347a3f096d5a1e8e380b9968e74838c9037a5b14/README.md)

> The `serde_cbor` crate is unmaintained. The author has archived the github repository.
>
> — [github.com/rustsec/advisory-db/blob/7720381ba9643c278c87f0a39c94c5e…](https://github.com/rustsec/advisory-db/blob/7720381ba9643c278c87f0a39c94c5e129d1522d/crates/serde_cbor/RUSTSEC-2021-0127.md)

> This implies that `ciborium` will successfully decode `serde_cbor` encodings, but the opposite may not be the case.
>
> — [github.com/enarx/ciborium/blob/00279e48e75ecf9546aae36f6d004447c676…](https://github.com/enarx/ciborium/blob/00279e48e75ecf9546aae36f6d004447c676065b/ciborium/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.2065 ms | 4.9455 ms | † | 1827461 | 470560 | 360727 | 4.2973 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [serde_cbor 0.11.2][serde_cbor] | 1.5733 ms | 3.6718 ms | 2.4975 ms | 1407835 | 403440 | 323561 | 3.5631 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 70.152 ms | 83.491 ms | 26192883 | 9566084 | 8584671 | 118.16 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [serde_cbor 0.11.2][serde_cbor] | 29.251 ms | 28.911 ms | 13122324 | 7524660 | 6759128 | 65.268 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.0078 ms | 5.6338 ms | † | 1623191 | 466527 | 359157 | 4.4137 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [serde_cbor 0.11.2][serde_cbor] | 1.5775 ms | 3.5958 ms | 2.5637 ms | 1109821 | 344751 | 274345 | 2.5211 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 16.353 ms | 25.540 ms | 9390461 | 2391679 | 1842767 | 27.394 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [serde_cbor 0.11.2][serde_cbor] | 8.5231 ms | 15.374 ms | 6012373 | 1695146 | 1465025 | 16.581 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 2.4626 ms | 10.694 ms | † | 1407835 | 403440 | 323561 | 3.5892 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 464.75 µs | 1.6158 ms | 495.21 µs | 1045784 | 373127 | 311553 | 3.6551 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 54.741 ms | 98.993 ms | 13122324 | 7524660 | 6759128 | 65.417 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 4.8569 ms | 3.6395 ms | 6000008 | 5378500 | 5346908 | 7.2277 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 3.0909 ms | 8.9111 ms | † | 1109821 | 344751 | 274345 | 2.6096 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 518.86 µs | 1.5229 ms | 721.15 µs | 569975 | 240525 | 231884 | 1.8242 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 20.054 ms | 47.278 ms | 6012373 | 1695146 | 1465025 | 16.361 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 3.0615 ms | 3.5351 ms | 1854234 | 1141994 | 1048745 | 7.3027 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> rustc 1.99.0-nightly (84b36a78a 2026-08-06)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> Model name: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 2.3290 ms | 4.5987 ms | † | 1827461 | 470560 | 360727 | 4.2899 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

</details>
