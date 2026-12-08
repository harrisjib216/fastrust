# cbor4ii (CBOR through serde)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> CBOR serde format that serializes 2.8x-6x faster than serde_cbor and beats ciborium both ways, though it decodes no faster than serde_cbor.

| | |
|---|---|
| **Beats** | serde_cbor 0.11.2 (the README's comparison; unmaintained) and ciborium 0.2.2 (its maintained successor), all through serde |
| **Claimed result** | README: performance slightly better than serde_cbor (no numbers). vs serde_cbor 0.11.2 (2026-08-07 run, cbor4ii 1.2.2): serialize 434.41 µs vs 1.5733 ms (log), 4.8428 ms vs 29.251 ms (mesh), 556.10 µs vs 1.5775 ms (minecraft_savedata), 1.9719 ms vs 8.5231 ms (mk48); deserialize 4.2607 ms vs 3.6718 ms, 39.311 ms vs 28.911 ms, 3.6472 ms vs 3.5958 ms, 14.444 ms vs 15.374 ms; borrow 3.0099 ms vs 2.4975 ms (log). vs ciborium 0.2.2 (2026-12-08 run, cbor4ii 1.2.5): serialize 362.61 µs vs 1.6832 ms, 4.4735 ms vs 37.753 ms, 588.39 µs vs 2.2565 ms, 1.9762 ms vs 13.771 ms; deserialize 4.0992 ms vs 7.2342 ms, 35.284 ms vs 67.075 ms, 3.6071 ms vs 6.5121 ms, 13.278 ms vs 30.152 ms. Ratios vs serde_cbor 2.84x-6.04x faster serialize, deserialize 1.01x-1.36x slower except mk48 (1.06x faster); vs ciborium 3.84x-8.44x serialize, 1.76x-2.27x deserialize (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log, mesh, minecraft_savedata and mk48 datasets through serde; cbor4ii::serde::to_writer into a cleared, preallocated Vec and cbor4ii::serde::from_slice into owned (and borrowed) types, against serde_cbor::to_writer/from_slice and ciborium. Output sizes are the same within a few bytes (1407835 bytes on log for all three). |
| **Metric** | time |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner (2026-08-07 run); Intel Xeon 6975P-C runner (2026-12-08 run) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06) and 1.102.0-nightly (2026-12-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-11-15 |
| **Platforms** | portable; no_std with alloc |
| **Install** | cargo add cbor4ii --features serde1 |
| **Links** | [repository](https://github.com/quininer/cbor4ii) · [documentation](https://docs.rs/cbor4ii) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md) |

## Verdict

The README says it is slightly faster than serde_cbor. In the independent 2026-08-07 run it was far faster to serialize (2.8x-6.0x) but deserialized 1.01x-1.36x slower on three of four datasets. Against ciborium, the crate serde_cbor users are pointed to, it was faster everywhere in the 2026-12-08 run: 3.8x-8.4x serialize and 1.8x-2.3x deserialize.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- You need CBOR (an IETF standard, readable from other languages) from serde types and serialization is hot
- You are moving off unmaintained serde_cbor and want something faster than ciborium

## Skip it when

- You just need a compact Rust-to-Rust format: postcard, bitcode or bincode were several times faster to decode
- You depend on serde_cbor's exact encoding of unit types or packed mode, which cbor4ii deliberately changes

## How it is fast

A small core encoder/decoder over buffer traits with a serde layer on top; it supports borrowed (zero-copy) strings and serde's deserialize_ignored_any, and skips serde_cbor's packed-mode and tagging machinery.

## What it costs

- Not byte-for-byte compatible with serde_cbor in a few cases (unit type, no packed mode)
- CBOR is self-describing and about 1.9x the size of bincode 2 on log; still decodes slower than schema-less binary formats

## Problems with the evidence

- serde_cbor was dropped from the benchmark in its 2026-08 cleanup, so the serde_cbor comparison is from the 2026-08-07 run and the ciborium comparison from the 2026-12-08 run on another runner CPU
- The README's claim gives no numbers or benchmark
- Shared cloud runners; single runs

## Evidence

<details>
<summary>27 quotes from the sources, checked 2026-12-08</summary>

> It is not specifically optimized for performance in implementation,
>
> — [github.com/quininer/cbor4ii/blob/7db3e1a78b809e921003bf1bed20c0285b…](https://github.com/quininer/cbor4ii/blob/7db3e1a78b809e921003bf1bed20c0285bbe6ac9/README.md)

> but benchmarks shows that its performance is slightly better than `serde_cbor`.
>
> — [github.com/quininer/cbor4ii/blob/7db3e1a78b809e921003bf1bed20c0285b…](https://github.com/quininer/cbor4ii/blob/7db3e1a78b809e921003bf1bed20c0285bbe6ac9/README.md)

> And it supports zero-copy deserialization and `deserialize_ignored_any` of serde,
>
> — [github.com/quininer/cbor4ii/blob/7db3e1a78b809e921003bf1bed20c0285b…](https://github.com/quininer/cbor4ii/blob/7db3e1a78b809e921003bf1bed20c0285bbe6ac9/README.md)

> * `cbor4ii` will express the unit type as an empty array instead of null.
>
> — [github.com/quininer/cbor4ii/blob/7db3e1a78b809e921003bf1bed20c0285b…](https://github.com/quininer/cbor4ii/blob/7db3e1a78b809e921003bf1bed20c0285bbe6ac9/README.md)

> | cbor:<br> [cbor4ii 1.2.2][cbor4ii] | 434.41 µs | 4.2607 ms | 3.0099 ms | 1407835 | 403440 | 323561 | 3.5488 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [serde_cbor 0.11.2][serde_cbor] | 1.5733 ms | 3.6718 ms | 2.4975 ms | 1407835 | 403440 | 323561 | 3.5631 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [cbor4ii 1.2.2][cbor4ii] | 4.8428 ms | 39.311 ms | 13125016 | 7524114 | 6757437 | 65.198 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [serde_cbor 0.11.2][serde_cbor] | 29.251 ms | 28.911 ms | 13122324 | 7524660 | 6759128 | 65.268 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [cbor4ii 1.2.2][cbor4ii] | 556.10 µs | 3.6472 ms | 2.6031 ms | 1109831 | 344745 | 274333 | 2.5374 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [serde_cbor 0.11.2][serde_cbor] | 1.5775 ms | 3.5958 ms | 2.5637 ms | 1109821 | 344751 | 274345 | 2.5211 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [cbor4ii 1.2.2][cbor4ii] | 1.9719 ms | 14.444 ms | 6012539 | 1695215 | 1464951 | 16.456 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [serde_cbor 0.11.2][serde_cbor] | 8.5231 ms | 15.374 ms | 6012373 | 1695146 | 1465025 | 16.581 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | cbor:<br> [cbor4ii 1.2.5][cbor4ii] | 362.61 µs | 4.0992 ms | 2.6546 ms | 1407835 | 403440 | 323561 | 3.3600 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 1.6832 ms | 7.2342 ms | † | 1407835 | 403440 | 323561 | 3.3281 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | cbor:<br> [cbor4ii 1.2.5][cbor4ii] | 4.4735 ms | 35.284 ms | 13125016 | 7524114 | 6757437 | 65.863 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 37.753 ms | 67.075 ms | 13122324 | 7524660 | 6759128 | 65.857 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | cbor:<br> [cbor4ii 1.2.5][cbor4ii] | 588.39 µs | 3.6071 ms | 2.3904 ms | 1109831 | 344745 | 274333 | 2.5087 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 2.2565 ms | 6.5121 ms | † | 1109821 | 344751 | 274345 | 2.4501 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | cbor:<br> [cbor4ii 1.2.5][cbor4ii] | 1.9762 ms | 13.278 ms | 6012539 | 1695215 | 1464951 | 17.265 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | cbor:<br> [ciborium 0.2.2][ciborium] | 13.771 ms | 30.152 ms | 6012373 | 1695146 | 1465025 | 17.283 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> cbor4ii::serde::to_writer(black_box(&mut serialize_buffer), black_box(&data)).unwrap();
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/src/bench_cbor4ii.rs)

> rustc 1.99.0-nightly (84b36a78a 2026-08-06)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> Model name: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> ## Last updated: 2026-08-07 04:09:55
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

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
