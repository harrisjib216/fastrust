# alkahest (schema-based serialization with zero-copy reads)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Schema-based binary format that serialized 2.6x-26x faster than bincode 1.3 in the 2024 run, with zero-copy reads that only sometimes beat flatbuffers; benchmarked only as the 2021 0.1.5 release.

| | |
|---|---|
| **Beats** | bincode 1.3.3 (and 2.0.0-rc.3) for serialization and the official flatbuffers 24.3.25 crate for zero-copy reads, in the 2024-09-16 run |
| **Claimed result** | README: blazing-fast and zero-overhead; its own game-networking benchmark puts serialize at 10.69 us vs bincode 11.08 us (1.04x) and read at 1.19 us vs 9.19 us (7.74x). 2024-09-16 run (alkahest 0.1.5) vs bincode 1.3.3: serialize 197.64 µs vs 523.19 µs (log), 197.56 µs vs 5.1936 ms (mesh), 214.11 µs vs 598.65 µs (minecraft_savedata), 601.88 µs vs 3.7112 ms (mk48); bincode 2.0.0-rc took 287.66 µs, 507.90 µs, 308.91 µs and 700.50 µs. vs flatbuffers 24.3.25: serialize 1.0177 ms, 849.32 µs, 3.2658 ms, 5.3291 ms; zero-copy read 24.881 µs, 77.476 µs, 7.5208 µs, 658.01 ns (alkahest, validated on demand) against flatbuffers 50.388 µs, 54.187 µs, 1.3716 µs, 2.6305 µs unvalidated and 2.1339 ms, 77.396 µs, 2.1849 ms, 4.9393 ms validated upfront. Ratios: serialize 2.65x-26.29x faster than bincode 1.3.3, 1.16x-2.57x faster than bincode 2 and 4.30x-15.25x faster than flatbuffers; reads 2.03x and 4.00x faster than unvalidated flatbuffers on log and mk48, 1.43x and 5.48x slower on mesh and minecraft_savedata (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log, mesh, minecraft_savedata and mk48 datasets: alkahest::write into a preallocated 10 MB buffer, then alkahest::read and a walk of the read view (the benchmark's 'read'), against bincode through serde and flatbuffers' generated accessors. The README's own figures are from a separate game-networking-style benchmark in its repository. |
| **Metric** | time |
| **Hardware** | AMD EPYC 7763 GitHub Actions runner (4 vCPUs) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.83.0-nightly (2024-09-15); bench profile lto = true; no target-cpu flag |
| **Measured** | 2024-09-16 |
| **Last commit** | 2026-11-27 |
| **Platforms** | portable; no_std (alloc optional); no unsafe code |
| **Install** | cargo add alkahest --features derive |
| **Links** | [repository](https://github.com/zakarumych/alkahest) · [documentation](https://docs.rs/alkahest) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md) |

## Verdict

In the last independent run that included it (2024-09-16, alkahest 0.1.5) it serialized 2.6x-26x faster than bincode 1.3.3 and 4.3x-15x faster than flatbuffers. Its zero-copy reads beat unvalidated flatbuffers on log and mk48 but were 1.4x and 5.5x slower on mesh and minecraft_savedata, it had no owned deserialization, and the released 0.3.0 has never been measured independently.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated. The numbers are two years old and for alkahest 0.1.5 (2021), not the current 0.3.0 release.

## Use it when

- You control both ends of a network protocol and want a compact, schema-based layout with very fast writes
- You read only parts of large messages and want lazy, zero-copy access without unsafe code

## Skip it when

- You need numbers for the version you would ship: 0.3.0 and the current rewrite were never in the independent benchmark
- You need a maintained, widely used format: there has been no release since 2023-05
- You need full zero-copy reads everywhere: unvalidated flatbuffers and rkyv were faster on mesh and minecraft_savedata

## How it is fast

Data layout is defined by separate 'formula' types, so serialization writes fixed-layout fields straight into a caller-provided buffer with no intermediate allocation (iterators can be written directly as slices), and reading returns a lazy view that decodes fields on access instead of building owned values.

## What it costs

- Formulas are a separate schema layer to define and keep in sync with your types
- Larger output than bincode 2 on structured data (667570 vs 367413 bytes on minecraft_savedata in the 2024-09-16 run)
- Not self-describing and no cross-language support

## Problems with the evidence

- alkahest was removed from rust_serialization_benchmark right after the 2024-09-16 run, so these are its last independent numbers, on a different runner CPU from today's runs
- The benchmark pinned alkahest 0.1.5 (2021) although 0.3.0 had been out since 2023-05; the 0.1.5 reader was labelled 'validated on-demand with panic', while the 0.3.0 README says data can't cause a panic
- No owned-deserialize numbers: the benchmark marks alkahest with † (no deserialization provided)
- The README's own benchmark is first-party and shows only a 1.04x serialize edge over bincode
- Shared cloud runner; single run

## Evidence

<details>
<summary>34 quotes from the sources, checked 2026-12-08</summary>

> *Alkahest* is blazing-fast, zero-deps, zero-overhead, zero-unsafe, schema-based
>
> — [github.com/zakarumych/alkahest/blob/cca32555686e84c453264eb993a8cf4…](https://github.com/zakarumych/alkahest/blob/cca32555686e84c453264eb993a8cf47098bad7f/README.md)

> This benchmark that mimics some game networking protocol.
>
> — [github.com/zakarumych/alkahest/blob/cca32555686e84c453264eb993a8cf4…](https://github.com/zakarumych/alkahest/blob/cca32555686e84c453264eb993a8cf47098bad7f/README.md)

> | **`serialize`** | `10.69 us` (✅ **1.00x**) | `11.08 us` (✅ **1.04x slower**) | `12.43 us` (❌ *1.16x slower*) | `11.13 us` (✅ **1.04x slower**) |
>
> — [github.com/zakarumych/alkahest/blob/cca32555686e84c453264eb993a8cf4…](https://github.com/zakarumych/alkahest/blob/cca32555686e84c453264eb993a8cf47098bad7f/README.md)

> | **`read`**      | `1.19 us` (✅ **1.00x**)  | `9.19 us` (❌ *7.74x slower*)    | `2.10 us` (❌ *1.77x slower*)  | `1.54 us` (❌ *1.30x slower*)    |
>
> — [github.com/zakarumych/alkahest/blob/cca32555686e84c453264eb993a8cf4…](https://github.com/zakarumych/alkahest/blob/cca32555686e84c453264eb993a8cf47098bad7f/README.md)

> Data can't cause panic, incorrect implementation of a trait can.
>
> — [github.com/zakarumych/alkahest/blob/cca32555686e84c453264eb993a8cf4…](https://github.com/zakarumych/alkahest/blob/cca32555686e84c453264eb993a8cf47098bad7f/README.md)

> | [alkahest 0.1.5][alkahest] | 197.64 µs | † | 1045784 | 454157 | 389424 | 5.9897 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 1.3.3][bincode1] | 523.19 µs | 2.2482 ms | 1045784 | 373127 | 311761 | 4.8117 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 2.0.0-rc][bincode] | 287.66 µs | 2.4988 ms | 741295 | 303944 | 257153 | 4.0066 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [flatbuffers 24.3.25][flatbuffers] | 1.0177 ms | † | 1276368 | 468539 | 388832 | 5.5691 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [alkahest 0.1.5][alkahest] | <span title="validated on-demand with panic">*1.8547 ns\**</span> | <span title="validated on-demand with panic">*24.881 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [flatbuffers 24.3.25][flatbuffers] | <span title="unvalidated">*2.4741 ns\**</span> <span title="validated upfront with error">*2.0575 ms\**</span> | <span title="unvalidated">*50.388 µs\**</span> <span title="validated upfront with error">*2.1339 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [alkahest 0.1.5][alkahest] | 197.56 µs | † | 6000008 | 5378500 | 5345890 | 7.4013 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 1.3.3][bincode1] | 5.1936 ms | 5.6053 ms | 6000008 | 5378500 | 5345890 | 7.3466 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 2.0.0-rc][bincode] | 507.90 µs | 821.89 µs | 6000005 | 5378497 | 5345897 | 7.4159 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [flatbuffers 24.3.25][flatbuffers] | 849.32 µs | † | 6000024 | 5378434 | 5345910 | 7.6414 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [alkahest 0.1.5][alkahest] | <span title="validated on-demand with panic">*1.8554 ns\**</span> | <span title="validated on-demand with panic">*77.476 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [flatbuffers 24.3.25][flatbuffers] | <span title="unvalidated">*2.4739 ns\**</span> <span title="validated upfront with error">*40.053 ns\**</span> | <span title="unvalidated">*54.187 µs\**</span> <span title="validated upfront with error">*77.396 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [alkahest 0.1.5][alkahest] | 214.11 µs | † | 667570 | 325484 | 320452 | 3.9047 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 1.3.3][bincode1] | 598.65 µs | 1.8552 ms | 569975 | 240525 | 232423 | 2.8975 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 2.0.0-rc][bincode] | 308.91 µs | 2.1054 ms | 367413 | 221291 | 206273 | 2.4684 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [flatbuffers 24.3.25][flatbuffers] | 3.2658 ms | † | 844168 | 345696 | 294015 | 3.8652 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [alkahest 0.1.5][alkahest] | <span title="validated on-demand with panic">*1.8548 ns\**</span> | <span title="validated on-demand with panic">*7.5208 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [flatbuffers 24.3.25][flatbuffers] | <span title="unvalidated">*2.4739 ns\**</span> <span title="validated upfront with error">*2.1857 ms\**</span> | <span title="unvalidated">*1.3716 µs\**</span> <span title="validated upfront with error">*2.1849 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [alkahest 0.1.5][alkahest] | 601.88 µs | † | 1863391 | 1234113 | 1202345 | 11.813 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 1.3.3][bincode1] | 3.7112 ms | 3.9832 ms | 1811011 | 1115281 | 1025627 | 9.8478 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [bincode 2.0.0-rc][bincode] | 700.50 µs | 3.8992 ms | 1372381 | 1091486 | 1037296 | 8.9246 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [flatbuffers 24.3.25][flatbuffers] | 5.3291 ms | † | 2273740 | 1408408 | 1235566 | 12.663 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [alkahest 0.1.5][alkahest] | <span title="validated on-demand with panic">*1.8552 ns\**</span> | <span title="validated on-demand with panic">*658.01 ns\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> | [flatbuffers 24.3.25][flatbuffers] | <span title="unvalidated">*2.4736 ns\**</span> <span title="validated upfront with error">*4.9211 ms\**</span> | <span title="unvalidated">*2.6305 µs\**</span> <span title="validated upfront with error">*4.9393 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> group.bench_function("read (validated on-demand with panic)", |b| {
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/src/bench_alkahest.rs)

> † *do not provide deserialization capabilities, but the user can write their own*
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> rustc 1.83.0-nightly (04a318787 2024-09-15)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> Model name: AMD EPYC 7763 64-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

> ## Last updated: 2024-9-16 22:40:8
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d…](https://github.com/djkoloski/rust_serialization_benchmark/blob/62408e1e812d9cc01f9c5eb0467fe42febee76bc/README.md)

</details>
