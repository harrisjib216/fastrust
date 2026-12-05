# bincode 2 (Encode/Decode rewrite with varint config)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> bincode's 2.x rewrite: serializes 1.6x-5.4x faster than bincode 1.3.3, but deserializes string-heavy data no faster, changes the wire format and is unmaintained.

| | |
|---|---|
| **Beats** | bincode 1.3.3 through serde (default fixed-width integer config) |
| **Claimed result** | bincode 2.0.1 vs 1.3.3 (2026-08-07 run): serialize 293.11 µs vs 464.75 µs (log), 897.61 µs vs 4.8569 ms (mesh), 266.10 µs vs 518.86 µs (minecraft_savedata); deserialize 1.7504 ms vs 1.6158 ms (slower), 859.41 µs vs 3.6395 ms, 1.4951 ms vs 1.5229 ms; size 741295 vs 1045784 bytes (log), 367413 vs 569975 bytes (minecraft_savedata). 2026-08-02 run, mesh serialize: 2.4152 ms vs 5.5601 ms. Ratios 1.59x-5.41x serialize (2.30x on mesh in the 2026-08-02 run), 1.08x slower to 4.23x faster deserialize (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log (many small strings), mesh (float triangles) and minecraft_savedata (structured saves) datasets; bincode 2 uses its own Encode/Decode derives with config::standard() and encode_into_slice/decode_from_slice; bincode 1.3.3 uses serde with its default options. |
| **Metric** | time |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner (2026-08-07 run); AMD EPYC 7763 runner (2026-08-02 run) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06) and 1.99.0-nightly (2026-07-31); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-08-07 |
| **Last commit** | 2025-12-16 |
| **Platforms** | portable; no_std with or without alloc |
| **Install** | cargo add bincode@=2.0.1 (a plain cargo add bincode now picks the 3.0.0 compile-error release) |
| **Links** | [repository](https://github.com/bincode-org/bincode) · [documentation](https://docs.rs/bincode/2.0.1) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md) |

## Verdict

With its own derives and the recommended standard config, bincode 2.0.1 serialized 1.59x-5.41x faster than bincode 1.3.3 in the independent 2026-08-07 run, but deserialized string-heavy log data 1.08x slower and minecraft_savedata at parity; only float-heavy mesh deserialized 4.23x faster. The upgrade also changes the wire format, and bincode's maintainers ended development in 2025-12, called 1.3.3 complete and published a 3.0.0 that only fails to compile.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- Projects already on bincode 2 that are not worth migrating yet
- Serialization-heavy or float-array-heavy workloads where the 1.6x-5.4x serialize gain matters and bincode 1 compatibility does not

## Skip it when

- Upgrading from 1.3.3 for speed: deserialization of string-heavy data did not improve, and wincode keeps bincode 1's format while running 3x-33x faster to serialize
- Existing bincode 1 data must stay readable: standard() is a different format, and the compatible legacy() config was not benchmarked
- New projects: the crate is unmaintained; its own final README points to wincode, postcard, bitcode and rkyv

## How it is fast

Version 2 adds its own Encode/Decode derive macros that bypass serde's Serializer and Visitor layers, and its standard() config varint-encodes integers and lengths, which shrinks output by 29%-36% on string- and struct-heavy data. Large plain-data arrays gain the most because each element no longer goes through serde.

## What it costs

- Unmaintained: no release after 2.0.1 (2025-03-10) except the 3.0.0 tombstone, and the maintainers consider 1.3.3 the complete version
- Wire format differs from bincode 1 unless you use config::legacy()
- Development moved to sourcehut before ending; the GitHub repository's history was replaced by a pointer

## Problems with the evidence

- The bincode authors never published a speed claim for 2.x; these numbers are from the independent benchmark
- The comparison bundles three changes: bincode's own derives instead of serde, the varint standard() config instead of fixed-width integers, and the 2.x codebase. bincode 2 through its serde feature or legacy() config was not measured
- bincode was removed from rust_serialization_benchmark in 2026-08 as unmaintained, so the numbers are from the 2026-08-07 and 2026-08-02 runs on different runner CPUs; mesh serialize ranged from 5.41x to 2.30x faster between them
- Shared cloud runners; single runs

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-05</summary>

> If you do not care about compatibility with bincode 1, we recommend using config::standard()
>
> — [docs.rs/bincode/2.0.1/bincode/migration_guide/index.html](https://docs.rs/bincode/2.0.1/bincode/migration_guide/index.html)

> let conf = bincode::config::standard();
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/src/bench_bincode.rs)

> | [bincode 2.0.1][bincode] | 293.11 µs | 1.7504 ms | 569.45 µs | 741295 | 303944 | 256422 | 2.8281 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 464.75 µs | 1.6158 ms | 495.21 µs | 1045784 | 373127 | 311553 | 3.6551 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 2.0.1][bincode] | 897.61 µs | 859.41 µs | 6000005 | 5378497 | 5346882 | 7.3744 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 4.8569 ms | 3.6395 ms | 6000008 | 5378500 | 5346908 | 7.2277 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 2.0.1][bincode] | 266.10 µs | 1.4951 ms | 632.53 µs | 367413 | 221291 | 206242 | 1.6399 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 518.86 µs | 1.5229 ms | 721.15 µs | 569975 | 240525 | 231884 | 1.8242 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> rustc 1.99.0-nightly (84b36a78a 2026-08-06)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> Model name: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 2.0.1][bincode] | 2.4152 ms | 790.91 µs | 6000005 | 5378497 | 5346882 | 8.5111 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f9431…](https://github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f94316724798a9d4e5a452839fb4627cb/README.md)

> | [bincode 1.3.3][bincode1] | 5.5601 ms | 6.0095 ms | 6000008 | 5378500 | 5346908 | 8.5946 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f9431…](https://github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f94316724798a9d4e5a452839fb4627cb/README.md)

> rustc 1.99.0-nightly (ad3d0bc14 2026-07-31)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f9431…](https://github.com/djkoloski/rust_serialization_benchmark/blob/f1de883f94316724798a9d4e5a452839fb4627cb/README.md)

> The team considers version 1.3.3 a complete version of bincode that is not in need of any updates.
>
> — [github.com/rustsec/advisory-db/blob/7720381ba9643c278c87f0a39c94c5e…](https://github.com/rustsec/advisory-db/blob/7720381ba9643c278c87f0a39c94c5e129d1522d/crates/bincode/RUSTSEC-2025-0141.md)

> this final release is being published containing only this README, as well as a lib.rs containing only a compiler error
>
> — [static.crates.io/readmes/bincode/bincode-3.0.0.html](https://static.crates.io/readmes/bincode/bincode-3.0.0.html)

> This repo has migrated to [sourcehut](https://sr.ht/~stygianentity/bincode/) as its primary development hub.
>
> — [github.com/bincode-org/bincode/blob/5565ee164515ccc5161b66c7f573b90…](https://github.com/bincode-org/bincode/blob/5565ee164515ccc5161b66c7f573b905336ba1ef/README.md)

</details>
