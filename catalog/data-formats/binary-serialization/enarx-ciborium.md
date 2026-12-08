# ciborium (CBOR through serde)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> The most-used serde CBOR crate, but not faster than serde_json: it deserialized 1.12x-1.60x slower on all four benchmark datasets, with 1.3x-2x smaller output.

| | |
|---|---|
| **Beats** | serde_json 1.0.154 as the wire or disk format (to_writer and from_slice into owned types) |
| **Claimed result** | No speed claim of its own; its README notes "some minor performance cost" from always encoding numbers in the smallest size. serde_cbor's README, which recommends ciborium as a replacement, calls CBOR "small and very fast to parse". vs serde_json 1.0.154 (2026-11-05 run): deserialize 7.3657 ms vs 4.5987 ms (log), 76.858 ms vs 68.771 ms (mesh), 6.6213 ms vs 5.5406 ms (minecraft_savedata), 30.334 ms vs 24.012 ms (mk48), all slower; serialize 1.7137 ms vs 2.3290 ms, 38.030 ms vs 60.056 ms, 2.2748 ms vs 2.3902 ms, 13.447 ms vs 13.097 ms (slower); size 1407835 vs 1827461, 13122324 vs 26192883, 1109821 vs 1623191, 6012373 vs 9390461 bytes. Ratios: deserialize 1.12x-1.60x slower, serialize 1.03x slower to 1.58x faster, output 1.30x-2.00x smaller (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log (HTTP request logs, many small strings), mesh (float triangles), minecraft_savedata (structured saves) and mk48 (game state) datasets; ciborium::ser::into_writer into a preallocated slice and ciborium::de::from_reader over a byte slice into owned types, against serde_json::to_writer and serde_json::from_slice; both through serde, with structs written as maps keyed by field name. |
| **Metric** | time; size in bytes |
| **Hardware** | Intel Xeon 6975P-C GitHub Actions runner (2026-11-05 run); AMD EPYC 9V74 runner (2026-08-07 run) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.101.0-nightly (2026-11-04) and 1.99.0-nightly (2026-08-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-11-05 |
| **Last commit** | 2026-06-18 |
| **Platforms** | portable; the std feature is on by default and can be turned off |
| **Install** | cargo add ciborium |
| **Links** | [repository](https://github.com/enarx/ciborium) · [documentation](https://docs.rs/ciborium) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md) |

## Verdict

CBOR is often picked as a faster "binary JSON", but ciborium is not faster than serde_json: in the independent 2026-11-05 run ciborium 0.2.2 deserialized 1.12x-1.60x slower than serde_json 1.0.154 on all four datasets and serialized between 1.03x slower and 1.58x faster. The output is 1.30x-2.00x smaller, but the speed case for CBOR holds only with other crates (serde_cbor, cbor4ii, minicbor).

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- You need CBOR for interoperability (COSE, WebAuthn, CTAP or IoT protocols) and want serde support with a dynamic Value type and tags; choose it for the format, not for speed.

## Skip it when

- You are switching from JSON for speed: ciborium deserialized slower than serde_json on every dataset in both the 2026-08-07 and 2026-11-05 runs.
- You need fast CBOR: cbor4ii 1.2.4 wrote the same bytes on log and deserialized it in 4.1965 ms against ciborium's 7.3657 ms, and minicbor 2.3.1 (its own derive, smaller index-keyed output) took 2.3675 ms.
- Both ends are Rust: bincode-style formats and rmp-serde are several times faster than either JSON or ciborium.

## How it is fast

It isn't faster. CBOR writes numbers in binary and prefixes strings with their length, so it should need less work to parse than JSON, and ciborium's output is 1.30x-2.00x smaller. But serde structs are still written as maps keyed by field-name strings, ciborium shrinks every number to its smallest lossless encoding, which its README says costs some performance, and its only decoder is from_reader over io::Read, which cannot borrow from the input. serde_json's slice parser beats it on every dataset.

## What it costs

- No from_slice and no borrowed deserialization: from_reader requires DeserializeOwned, so every string is copied.
- ciborium 0.2.2 declares MSRV 1.58 (1.85 on the unreleased main branch).

## Problems with the evidence

- ciborium makes no speed claim; this entry tests the common assumption that a binary JSON-like format is faster, which serde_cbor's README states for CBOR.
- The 2026-08-07 run (serde_json 1.0.151, AMD EPYC 9V74) was worse for ciborium: deserialize 10.694 ms vs 4.9455 ms on log (2.16x slower) and 47.278 ms vs 25.540 ms on mk48.
- ciborium 0.2.2 dates from 2024-01; the benchmark measures the latest release.
- After zstd the size advantage on log shrinks to 323561 vs 360727 bytes (about 1.11x).
- Shared cloud runners; single runs.

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-05</summary>

> Ciborium contains CBOR serialization and deserialization implementations for serde.
>
> — [github.com/enarx/ciborium/blob/00279e48e75ecf9546aae36f6d004447c676…](https://github.com/enarx/ciborium/blob/00279e48e75ecf9546aae36f6d004447c676065b/ciborium/README.md)

> While there is some minor performance cost for this
>
> — [github.com/enarx/ciborium/blob/00279e48e75ecf9546aae36f6d004447c676…](https://github.com/enarx/ciborium/blob/00279e48e75ecf9546aae36f6d004447c676065b/ciborium/README.md)

> pub fn from_reader<T: de::DeserializeOwned, R: Read>(reader: R)
>
> — [github.com/enarx/ciborium/blob/00279e48e75ecf9546aae36f6d004447c676…](https://github.com/enarx/ciborium/blob/00279e48e75ecf9546aae36f6d004447c676065b/ciborium/src/de/mod.rs)

> of the JSON data model that is small and very fast to parse.
>
> — [github.com/pyfisch/cbor/blob/347a3f096d5a1e8e380b9968e74838c9037a5b…](https://github.com/pyfisch/cbor/blob/347a3f096d5a1e8e380b9968e74838c9037a5b14/README.md)

> * [ciborium](https://crates.io/crates/ciborium)
>
> — [github.com/pyfisch/cbor/blob/347a3f096d5a1e8e380b9968e74838c9037a5b…](https://github.com/pyfisch/cbor/blob/347a3f096d5a1e8e380b9968e74838c9037a5b14/README.md)

> ciborium::de::from_reader::<T, _>(black_box(deserialize_buffer.as_slice()))
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/src/bench_ciborium.rs)

> ciborium only provides reading implementations that require DeserializeOwned
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/src/bench_ciborium.rs)

> | json:<br> [serde_json 1.0.154][serde_json] | 2.3290 ms | 4.5987 ms | † | 1827461 | 470560 | 360727 | 4.2899 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 1.7137 ms | 7.3657 ms | † | 1407835 | 403440 | 323561 | 3.4891 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 60.056 ms | 68.771 ms | 26192883 | 9566084 | 8584671 | 123.05 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 38.030 ms | 76.858 ms | 13122324 | 7524660 | 6759128 | 65.600 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 2.3902 ms | 5.5406 ms | † | 1623191 | 466527 | 359157 | 4.3234 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 2.2748 ms | 6.6213 ms | † | 1109821 | 344751 | 274345 | 2.5465 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 13.097 ms | 24.012 ms | 9390461 | 2391679 | 1842767 | 29.560 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 13.447 ms | 30.334 ms | 6012373 | 1695146 | 1465025 | 17.684 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | cbor:<br> [cbor4ii 1.2.4][cbor4ii] | 386.41 µs | 4.1965 ms | 2.6881 ms | 1407835 | 403440 | 323561 | 3.6076 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | [minicbor 2.3.1][minicbor] | 314.30 µs | 2.3675 ms | 1.0465 ms | 817830 | 332671 | 284034 | 2.9202 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> rustc 1.101.0-nightly (2d20b42b8 2026-11-04)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> Model name: Intel(R) Xeon(R) 6975P-C
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.2065 ms | 4.9455 ms | † | 1827461 | 470560 | 360727 | 4.2973 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 2.4626 ms | 10.694 ms | † | 1407835 | 403440 | 323561 | 3.5892 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 16.353 ms | 25.540 ms | 9390461 | 2391679 | 1842767 | 27.394 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 20.054 ms | 47.278 ms | 6012373 | 1695146 | 1465025 | 16.361 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> rustc 1.99.0-nightly (84b36a78a 2026-08-06)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> Model name: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

</details>
