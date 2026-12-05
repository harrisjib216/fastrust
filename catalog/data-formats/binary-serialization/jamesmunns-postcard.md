# postcard (no_std serde binary format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Compact no_std serde format with a stable wire spec; serializes 1.3x-12x faster than bincode 1.3 but deserializes about 1.14x slower on string-heavy data.

| | |
|---|---|
| **Beats** | bincode 1.3.3 through serde (default fixed-width integer config) |
| **Claimed result** | vs bincode 1.3.3 (2026-08-07 run): serialize 365.36 µs vs 464.75 µs (log), 413.15 µs vs 4.8569 ms (mesh), 370.77 µs vs 518.86 µs (minecraft_savedata); deserialize 1.8405 ms vs 1.6158 ms (slower), 5.2258 ms vs 3.6395 ms (slower), 1.7305 ms vs 1.5229 ms (slower); size 724953 vs 1045784 bytes (log), 367489 vs 569975 bytes (minecraft_savedata). 2026-08-02 run, mesh deserialize: 1.0764 ms vs 6.0095 ms. Ratios 1.27x-11.8x faster serialize, 1.14x-1.44x slower deserialize (5.6x faster on mesh in the 2026-08-02 run) (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log (many small strings), mesh (float triangles) and minecraft_savedata (structured saves) datasets; serialize into a preallocated slice with postcard::to_slice and deserialize into owned types with postcard::from_bytes, both through serde. |
| **Metric** | time |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner (2026-08-07 run); AMD EPYC 7763 runner (2026-08-02 run) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06) and 1.99.0-nightly (2026-07-31); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-08-07 |
| **Last commit** | 2026-11-30 |
| **Platforms** | portable; no_std first, with optional alloc and std |
| **Install** | cargo add postcard --features alloc |
| **Links** | [repository](https://github.com/jamesmunns/postcard) · [documentation](https://docs.rs/postcard) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md) |

## Verdict

postcard puts CPU time last among its design goals, and the independent benchmark agrees: in the 2026-08-07 run postcard 1.1.3 serialized 1.27x-11.8x faster than bincode 1.3.3 but deserialized string-heavy log and minecraft_savedata data about 1.14x slower. Its mesh deserialize flips between runs (1.44x slower on 2026-08-07, 5.6x faster on 2026-08-02). The dependable gains are faster serialization and 31%-36% smaller output on string- and struct-heavy data.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- Embedded or no_std targets, the use it was designed for
- You want a documented, stable wire format that is smaller than bincode 1's default output
- Serialization dominates: it was 1.27x-1.40x faster on structured data and about 12x on float arrays

## Skip it when

- Deserialization speed is the reason for leaving bincode: postcard was about 1.14x slower on log and minecraft_savedata
- Existing bincode 1 bytes must stay readable; wincode keeps bincode 1's format
- You want the fastest Rust-to-Rust format: bitcode, wincode and rkyv beat it in the same run

## How it is fast

Integers and lengths are varint-encoded, so output is smaller than bincode 1's fixed-width default, and serialization writes straight into a caller-provided slice. It still goes through serde's Serializer and Visitor layers, and decoding varints costs extra work on read, which is where it loses to bincode on string- and struct-heavy data.

## What it costs

- Not self-describing; schema lives in the Rust types
- Goes through serde, so it inherits serde's per-element cost on large arrays during deserialization
- postcard 1.2.0 declares MSRV 1.88

## Problems with the evidence

- postcard makes no speed claim; its README ranks CPU time last among its resource-efficiency goals
- bincode was removed from the benchmark in 2026-08 as unmaintained, so the comparison is from the 2026-08-07 and 2026-08-02 runs, which used different runner CPUs
- Mesh deserialization is unstable across runs: 5.2258 ms on 2026-08-07 against 1.0764 ms on 2026-08-02, with bincode 1.3.3 at 3.6395 ms and 6.0095 ms, so the mesh deserialize result can go either way
- Measured postcard 1.1.3; 1.2.0 (2026-11-21) and 2.0 release candidates have not been benchmarked against bincode
- Shared cloud runners; single runs

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-05</summary>

> Postcard is a `#![no_std]` focused serializer and deserializer for Serde.
>
> — [github.com/jamesmunns/postcard/blob/f02e1047fb7fcab023000aa63ffca06…](https://github.com/jamesmunns/postcard/blob/f02e1047fb7fcab023000aa63ffca06fea44836e/README.md)

> 4. Be resource efficient - memory usage, code size, developer time, and CPU time; in that order
>
> — [github.com/jamesmunns/postcard/blob/f02e1047fb7fcab023000aa63ffca06…](https://github.com/jamesmunns/postcard/blob/f02e1047fb7fcab023000aa63ffca06fea44836e/README.md)

> * [postcard](https://crates.io/crates/postcard)
>
> — [github.com/rustsec/advisory-db/blob/7720381ba9643c278c87f0a39c94c5e…](https://github.com/rustsec/advisory-db/blob/7720381ba9643c278c87f0a39c94c5e129d1522d/crates/bincode/RUSTSEC-2025-0141.md)

> | [bincode 1.3.3][bincode1] | 464.75 µs | 1.6158 ms | 495.21 µs | 1045784 | 373127 | 311553 | 3.6551 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [postcard 1.1.3][postcard] | 365.36 µs | 1.8405 ms | 612.43 µs | 724953 | 302399 | 252968 | 2.3287 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 4.8569 ms | 3.6395 ms | 6000008 | 5378500 | 5346908 | 7.2277 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [postcard 1.1.3][postcard] | 413.15 µs | 5.2258 ms | 6000003 | 5378495 | 5346897 | 7.4373 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 518.86 µs | 1.5229 ms | 721.15 µs | 569975 | 240525 | 231884 | 1.8242 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [postcard 1.1.3][postcard] | 370.77 µs | 1.7305 ms | 706.70 µs | 367489 | 221913 | 207244 | 1.4019 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> rustc 1.99.0-nightly (84b36a78a 2026-08-06)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> Model name: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 5.5601 ms | 6.0095 ms | 6000008 | 5378500 | 5346908 | 8.5946 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f9431…](https://github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f94316724798a9d4e5a452839fb4627cb/README.md)

> | [postcard 1.1.3][postcard] | 493.64 µs | 1.0764 ms | 6000003 | 5378495 | 5346897 | 8.8836 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f9431…](https://github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f94316724798a9d4e5a452839fb4627cb/README.md)

> rustc 1.99.0-nightly (ad3d0bc14 2026-07-31)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f9431…](https://github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f94316724798a9d4e5a452839fb4627cb/README.md)

> Model name: AMD EPYC 7763 64-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f9431…](https://github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f94316724798a9d4e5a452839fb4627cb/README.md)

</details>
