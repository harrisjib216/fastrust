# datavalue-rs (arena-allocated JSON DOM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Bump-arena JSON DOM that parses 2.5x to 3.5x faster than serde_json::Value and walks trees 3x to 6x faster, though sonic-rs still parses faster and serialization is mixed.

| | |
|---|---|
| **Beats** | serde_json 1.0's serde_json::Value DOM (parse with from_str, walk, serialize, clone and mutate); also sonic-rs 0.5, simd-json 0.18 and json 0.12 in the same suite |
| **Claimed result** | twitter.json (631 KB): parse 1.68 GiB/s vs 0.47 GiB/s for serde_json::Value (3.5×), walk statuses[] 1.91 µs vs 6.15 µs (3.2×), serialize 1.69 vs 1.43 GiB/s (1.2×). Full table: parse 1.6839 / 1.5285 GiB/s / 693.24 MiB/s vs serde_json 486.21 / 629.01 / 448.78 MiB/s on twitter / citm / canada (2.5× to 3.5×), but sonic_rs::Value parses at 1.9129 / 2.2138 / 1.0881 GiB/s; serialize on citm 1016.8 MiB/s vs serde_json 1.0905 GiB/s and on canada 727.63 vs 845.07 MiB/s; access 856.84 ns vs 5.6862 µs on citm. |
| **Workload** | Criterion medians over the serde-rs JSON benchmark fixtures (twitter.json, citm_catalog.json, canada.json): parse a string into a DOM (datavalue reuses one bump arena, reset between iterations), serialize the DOM back to JSON, walk a representative path, and clone plus mutate retweet_count over twitter.json. |
| **Metric** | throughput (GiB/s); latency for access |
| **Hardware** | Apple Silicon (darwin/aarch64), model not stated |
| **OS** | macOS |
| **Toolchain** | release profile; rustc version not stated |
| **Measured** | 2026-07-16 |
| **Last commit** | 2026-10-22 |
| **Platforms** | All Rust targets; SIMD string scanning on aarch64 (NEON) and x86_64 (SSE2); MSRV 1.98 |
| **Install** | cargo add datavalue-rs |
| **Links** | [repository](https://github.com/GoPlasmatic/datavalue-rs) · [documentation](https://docs.rs/datavalue-rs) · [benchmark](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md) |

## Verdict

Against serde_json::Value the parse (2.5x to 3.5x) and access (3.2x on twitter, 6.6x on citm) wins hold across the three serde-rs fixtures, but sonic-rs parses faster on all three, serialization is slower than serde_json on citm and canada, and json-rust beats it at clone-and-mutate. The win is specific to building and walking a DOM in a reused bump arena.

**Why tier C:** First-party Criterion suite with the harness, fixtures and pinned competitor versions in the repository; the machine is given only as Apple Silicon and the rustc version is not stated.

## Use it when

- Request or batch pipelines that parse JSON into a DOM, read it, and throw it away, so one arena can be reset per batch
- Rule engines and evaluators that walk the same parsed tree many times

## Skip it when

- Maximum parse throughput into a DOM: sonic_rs::Value was faster on every fixture in the same suite
- Serialization-heavy workloads on number-heavy or object-heavy data, where serde_json was faster on citm and canada
- You deserialize into typed structs with serde, which none of these numbers measure

## How it is fast

Every string, array and object of a DataValue<'a> lives in a bumpalo arena: nodes are 24-byte Copy values, objects and arrays are contiguous slices, unescaped strings are borrowed from the input, and the whole tree is freed with one arena reset. Parsing scans strings with 8-byte SWAR windows and NEON or SSE2 16/32-byte scans, and floats go through fast_float2. serde_json::Value allocates each string, Vec and map separately.

## What it costs

- DataValue<'a> is immutable and tied to the arena's lifetime; values that must outlive it have to be converted to OwnedDataValue
- Its own value type, not serde_json::Value, so code written against serde_json's API needs the bridge conversions

## Problems with the evidence

- The parse benchmark reuses one arena across iterations; a fresh Bump::new() per parse is benchmarked in compare.rs but not reported in the tables
- Only one machine (Apple Silicon, unnamed) and no x86_64 numbers
- Mutation is measured on the heap-owned OwnedDataValue, where json-rust was 2.2x faster than it
- Young crate (0.3.x) with an MSRV of 1.98

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> Highlights on the 631 KB `twitter.json` fixture from the `serde-rs` JSON benchmark suite (Apple Silicon `aarch64`, release build, single thread, Criterion medians):
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/README.md)

> | Parse (`from_str`) | 1.68 GiB/s | 0.47 GiB/s | **3.5×** |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/README.md)

> | Access (walk all `statuses[]`) | 1.91 µs | 6.15 µs | **3.2×** |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/README.md)

> | Serialize (`Display` / `write_json_into`) | 1.69 GiB/s | 1.43 GiB/s | **1.2×** |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/README.md)

> _Last updated: 2026-07-16 (auto-generated by `scripts/update_benchmarks.py`)._
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> | datavalue | 349.26 µs · 1.6839 GiB/s | 1.0524 ms · 1.5285 GiB/s | 3.0967 ms · 693.24 MiB/s |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> | serde_json::Value | 1.2387 ms · 486.21 MiB/s | 2.6187 ms · 629.01 MiB/s | 4.7836 ms · 448.78 MiB/s |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> | **sonic_rs::Value** | **307.46 µs · 1.9129 GiB/s** | **726.63 µs · 2.2138 GiB/s** | **1.9267 ms · 1.0881 GiB/s** |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> `datavalue` is **2.5× to 3.5× faster than `serde_json::Value`**
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> | datavalue | 257.24 µs · 1.6904 GiB/s | 469.26 µs · 1016.8 MiB/s | 2.7045 ms · 727.63 MiB/s |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> | serde_json::Value | 303.49 µs · 1.4328 GiB/s | 427.29 µs · 1.0905 GiB/s | 2.3287 ms · 845.07 MiB/s |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> | **datavalue** | **1.9082 µs** | **856.84 ns** | **179.02 ns** |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> | serde_json::Value | 6.1530 µs | 5.6862 µs | 201.93 ns |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> | **json-rust (clone + mutate)** | **121.18 µs** | **4.8535 GiB/s** |
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> The `datavalue` parse benchmark uses a reused `Bump` arena (`arena.reset()` between iterations), matching production batch/request processing.
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

> Numbers below were recorded on Apple Silicon (`darwin/aarch64`), release profile, single thread, using default Criterion settings (3 s warm-up, 5 s measurement window).
>
> — [github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c6…](https://github.com/GoPlasmatic/datavalue-rs/blob/5739ee60adb416ad72923ac7c67f2ad1e8edbcc1/BENCHMARKS.md)

</details>
