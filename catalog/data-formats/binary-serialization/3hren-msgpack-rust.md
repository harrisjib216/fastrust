# rmp-serde (MessagePack through serde)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> MessagePack for serde: serializes 1.9x-5.1x and deserializes 1.8x-8.2x faster than serde_json with 2.3x-5.4x smaller output, but trails bincode and newer MessagePack crates.

| | |
|---|---|
| **Beats** | serde_json 1.0.154 as the wire or disk format (to_writer and from_slice into owned types) |
| **Claimed result** | Claimed: smaller and much simpler to parse than JSON, with no numbers. vs serde_json 1.0.154 (2026-11-05 run): serialize 1.0583 ms vs 2.3290 ms (log), 11.746 ms vs 60.056 ms (mesh), 1.0760 ms vs 2.3902 ms (minecraft_savedata), 6.8506 ms vs 13.097 ms (mk48); deserialize 2.5270 ms vs 4.5987 ms, 8.4254 ms vs 68.771 ms, 2.3550 ms vs 5.5406 ms, 7.5360 ms vs 24.012 ms; size 784997 vs 1827461, 8125006 vs 26192883, 424533 vs 1623191, 1745322 vs 9390461 bytes. Ratios 1.9x-5.1x faster serialize, 1.8x-8.2x faster deserialize, 2.3x-5.4x smaller (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log (HTTP request logs, many small strings), mesh (float triangles), minecraft_savedata (structured saves) and mk48 (game state) datasets; rmp_serde::encode::write (compact, structs as arrays) and rmp_serde::from_slice against serde_json::to_writer and serde_json::from_slice, both through serde into owned types. |
| **Metric** | time; size in bytes |
| **Hardware** | Intel Xeon 6975P-C GitHub Actions runner (2026-11-05 run); AMD EPYC 9V74 runner (2026-08-07 run) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.101.0-nightly (2026-11-04); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-11-05 |
| **Last commit** | 2025-12-23 |
| **Platforms** | portable; rmp-serde needs std, the low-level rmp crate supports no_std |
| **Install** | cargo add rmp-serde |
| **Links** | [repository](https://github.com/3Hren/msgpack-rust) · [documentation](https://docs.rs/rmp-serde) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md) |

## Verdict

The README's claim that MessagePack is smaller and simpler to parse than JSON holds in the independent 2026-11-05 run: rmp-serde 1.3.1 serialized 1.9x-5.1x and deserialized 1.8x-8.2x faster than serde_json on all four datasets, with output 2.3x-5.4x smaller. Part of that comes from the benchmark's compact encoding, which writes structs as arrays without field names.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- You want a self-describing, cross-language wire format to replace JSON between services, and the other side has a MessagePack library.
- Payloads are number- or float-heavy, where the gap over JSON is largest (5.1x serialize, 8.2x deserialize on mesh).

## Skip it when

- Both ends are Rust: bincode 1.3.3 was 2.4x-3.4x faster to serialize and 1.5x-2.5x faster to deserialize than rmp-serde in the 2026-08-07 run, and bitcode, wincode and rkyv are faster still.
- You want the fastest MessagePack: zerompk (identical output sizes on log and mesh) and msgpacker serialized about 3.8x-20x faster than rmp-serde in the same 2026-11-05 run, and deserialized faster on every dataset.
- People or tools need to read the data, or the API is public JSON.

## How it is fast

MessagePack writes numbers in binary with a type byte, and strings, arrays and maps with their length up front, so the decoder never scans for quotes, escapes or delimiters and never parses digits. Floats are copied as 4 or 8 bytes instead of being formatted and parsed as decimal text, which is why the float-heavy mesh dataset shows the largest gap (8.2x on deserialize). By default rmp-serde also writes a struct as an array of its values, so field names are not encoded or matched at all.

## What it costs

- Compact mode ties the bytes to field order: reordering or inserting struct fields breaks old data unless you use the named (map) encoding.
- Binary output is not human-readable, and Vec<u8> is written as an array of integers unless wrapped in serde_bytes, which the README says costs about 50% in size.
- rmp-serde 1.3.1 declares MSRV 1.85.

## Problems with the evidence

- The benchmark uses rmp-serde's default compact encoding, which writes structs as arrays without field names; with to_vec_named or write_named (structs as maps, closer to JSON objects) the output is larger and no published numbers were found.
- After zstd compression the size advantage shrinks to about 1.3x-1.6x (log: 277608 vs 360727 bytes, derived from page data).
- rmp-serde makes no numeric speed claim of its own; the numbers come from one independent benchmark on shared cloud runners, single runs.
- The 2026-08-07 run on a different CPU gave similar ratios against serde_json 1.0.151 (log deserialize 2.4896 ms vs 4.9455 ms; mesh 9.2099 ms vs 83.491 ms).

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-05</summary>

> It's smaller and much simpler to parse than JSON.
>
> — [github.com/3Hren/msgpack-rust/blob/cf880019f72e35a884659a9b29d9eb89…](https://github.com/3Hren/msgpack-rust/blob/cf880019f72e35a884659a9b29d9eb89b862670b/README.md)

> This function uses compact representation - structures as arrays
>
> — [github.com/3Hren/msgpack-rust/blob/cf880019f72e35a884659a9b29d9eb89…](https://github.com/3Hren/msgpack-rust/blob/cf880019f72e35a884659a9b29d9eb89b862670b/rmp-serde/src/encode.rs)

> Resulting MessagePack message will contain field names
>
> — [github.com/3Hren/msgpack-rust/blob/cf880019f72e35a884659a9b29d9eb89…](https://github.com/3Hren/msgpack-rust/blob/cf880019f72e35a884659a9b29d9eb89b862670b/rmp-serde/src/encode.rs)

> This creates about a 50% overhead in storage size.
>
> — [github.com/3Hren/msgpack-rust/blob/cf880019f72e35a884659a9b29d9eb89…](https://github.com/3Hren/msgpack-rust/blob/cf880019f72e35a884659a9b29d9eb89b862670b/rmp-serde/README.md)

> rmp_serde::encode::write(
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/src/bench_rmp_serde.rs)

> | json:<br> [serde_json 1.0.154][serde_json] | 2.3290 ms | 4.5987 ms | † | 1827461 | 470560 | 360727 | 4.2899 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 1.0583 ms | 2.5270 ms | 1.1432 ms | 784997 | 325384 | 277608 | 2.7395 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | messagepack:<br> [zerompk 0.8.0][zerompk] | 277.13 µs | 2.0454 ms | 726.79 µs | 784997 | 325384 | 277608 | 2.6926 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 60.056 ms | 68.771 ms | 26192883 | 9566084 | 8584671 | 123.05 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 11.746 ms | 8.4254 ms | 8125006 | 6494876 | 6391037 | 47.793 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | messagepack:<br> [zerompk 0.8.0][zerompk] | 666.16 µs | 2.2628 ms | 8125006 | 6494876 | 6391037 | 46.515 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 2.3902 ms | 5.5406 ms | † | 1623191 | 466527 | 359157 | 4.3234 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 1.0760 ms | 2.3550 ms | 1.2733 ms | 424533 | 245214 | 226077 | 1.5833 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 13.097 ms | 24.012 ms | 9390461 | 2391679 | 1842767 | 29.560 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 6.8506 ms | 7.5360 ms | 1745322 | 1261627 | 1228923 | 8.5976 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> rustc 1.101.0-nightly (2d20b42b8 2026-11-04)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> Model name: Intel(R) Xeon(R) 6975P-C
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | [bincode 1.3.3][bincode1] | 464.75 µs | 1.6158 ms | 495.21 µs | 1045784 | 373127 | 311553 | 3.6551 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.2065 ms | 4.9455 ms | † | 1827461 | 470560 | 360727 | 4.2973 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 1.2639 ms | 2.4896 ms | 1.0900 ms | 784997 | 325384 | 277608 | 2.7339 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 4.8569 ms | 3.6395 ms | 6000008 | 5378500 | 5346908 | 7.2277 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 70.152 ms | 83.491 ms | 26192883 | 9566084 | 8584671 | 118.16 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | messagepack:<br> [rmp-serde 1.3.1][rmp-serde] | 16.572 ms | 9.2099 ms | 8125006 | 6494876 | 6391037 | 48.156 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> Model name: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

</details>
