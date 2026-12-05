# flatbuffers (FlatBuffers Rust runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> FlatBuffers runtime for Rust: unchecked reads beat bincode's full deserialize 38x-99x, but the safe, verified path was slower than bincode on three of four datasets.

| | |
|---|---|
| **Beats** | bincode 1.3.3 through serde (full deserialize into owned types); also serde_json 1.0.151 |
| **Claimed result** | Claimed: direct access to serialized data without parsing or unpacking it first, no numbers for Rust. vs bincode 1.3.3 full deserialize (2026-08-07 run): read selected fields unvalidated 42.081 µs vs 1.6158 ms (log), 36.638 µs vs 3.6395 ms (mesh), 1.1987 µs vs 1.5229 ms (minecraft_savedata), 2.3356 µs vs 3.5351 ms (mk48); verified 2.0007 ms, 44.461 µs, 1.9612 ms and 5.3594 ms; serialize 757.19 µs vs 464.75 µs, 369.91 µs vs 4.8569 ms, 2.8613 ms vs 518.86 µs, 3.9637 ms vs 3.0615 ms; size 1276368 vs 1045784, 6000024 vs 6000008, 849472 vs 569975, 2325620 vs 1854234 bytes. vs serde_json 1.0.151: verified read 2.0007 ms vs deserialize 4.9455 ms, serialize 757.19 µs vs 3.2065 ms (log). Ratios: unvalidated read 38x (log) and 99x (mesh) faster than bincode's full deserialize; verified read 1.24x-1.52x slower on log, minecraft_savedata and mk48, 82x faster on mesh; serialize 1.29x-5.5x slower except mesh, 13.1x faster (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log (HTTP request logs, many small strings), mesh (float triangles), minecraft_savedata (structured saves) and mk48 (game state) datasets. flatbuffers builds with FlatBufferBuilder; access is root_unchecked (unsafe, no checks) or root (verifier runs over the buffer); read is access followed by reading address, code and size of every log, the normal of every triangle, the game type of every player or the score of every update. bincode 1.3.3 serializes and fully deserializes into owned types through serde; flatbuffers has no deserialize-to-owned benchmark. |
| **Metric** | time; size in bytes |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner (2026-08-07 run); Intel Xeon 6975P-C runner (2026-11-05 run) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06) and 1.101.0-nightly (2026-11-04); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-08-07 |
| **Last commit** | 2026-11-06 |
| **Platforms** | portable; no_std when the default std feature is off; code generation needs the C++ flatc compiler |
| **Install** | cargo add flatbuffers; generate code with flatc --rust |
| **Links** | [repository](https://github.com/google/flatbuffers) · [documentation](https://docs.rs/flatbuffers) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md) |

## Verdict

Access without parsing pays off only on the unsafe path or for plain numeric data. In the independent 2026-08-07 run, unchecked reads of selected fields beat bincode 1.3.3's full deserialize 38x on log and 99x on mesh, but the safe API runs a verifier over the whole buffer first, and verified reads were 1.24x-1.52x slower than bincode's full deserialize on log, minecraft_savedata and mk48. Building a buffer was 1.29x-5.5x slower than bincode except on mesh (13.1x faster).

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- Trusted data you produced yourself (files on disk, caches), read with the _unchecked accessors: 38x-99x faster than bincode's full deserialize on log and mesh.
- Large arrays of fixed-size structs, where even the verified read was 82x faster than bincode on mesh.
- You need a cross-language schema with forward and backward compatibility and read only part of each message.

## Skip it when

- Untrusted input with many strings or tables: the verifier alone (1.9122 ms on log, 2.0070 ms on minecraft_savedata, 5.1995 ms on mk48) took longer than bincode 1.3.3's full deserialize (1.6158 ms, 1.5229 ms, 3.5351 ms).
- Write-heavy workloads: building was 1.63x slower than bincode on log and 5.5x slower on minecraft_savedata.
- You want safe in-place reads of untrusted data: capnp reads lazily with bounds checks (117.86 µs for the log read) and rkyv's validated read took 300.46 µs, against flatbuffers' 2.0007 ms.
- Both ends are Rust: rkyv gives the same in-place access from derive macros, without a schema compiler.

## How it is fast

A FlatBuffer is a tree of tables, each with a vtable of field offsets, so reading a field is a vtable lookup and a load from the buffer; nothing is parsed or allocated. root_unchecked skips every check, which is why access takes about 2 ns. The safe root runs a verifier over the whole buffer first, checking every offset, vtable and string (including UTF-8), and on string- and table-heavy data that costs more than bincode's full decode. Arrays of fixed-size structs such as the mesh triangles are stored inline and verify as one range check, which is why mesh stays fast on the safe path.

## What it costs

- The fast accessors are unsafe and may read arbitrary memory if the buffer is malformed.
- Schemas live in .fbs files and code is generated by flatc.
- You work with generated table types, not your own structs, and the builder API is verbose and builds back to front.
- flatbuffers 25.12.19 declares MSRV 1.51.

## Problems with the evidence

- Access and read are not a full deserialize: read touches only some fields (address, code and size of each log; a single field per record on minecraft_savedata and mk48), so the 1-2 µs unvalidated reads on those two datasets say little about reading whole records.
- flatbuffers is marked as not supporting the benchmark's deserialize column, so there is no like-for-like full-decode number.
- bincode was removed from the benchmark in 2026-08 as unmaintained, so the bincode comparison is from the 2026-08-07 run. The 2026-11-05 run (Intel Xeon 6975P-C) shows the same pattern against serde_json 1.0.154: verified log read 1.4387 ms and unvalidated 32.220 µs vs deserialize 4.5987 ms.
- The project's own published benchmarks are for C++ only (run on Windows 7); there are no first-party Rust numbers.
- Shared cloud runners; single runs.

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-05</summary>

> It allows you to directly access serialized data without parsing/unpacking it first
>
> — [github.com/google/flatbuffers/blob/5eb190f00005b8dd1aa4f7ab2db9f01a…](https://github.com/google/flatbuffers/blob/5eb190f00005b8dd1aa4f7ab2db9f01a39e3c76d/rust/flatbuffers/README.md)

> verify the data first. This has some performance cost
>
> — [github.com/google/flatbuffers/blob/5eb190f00005b8dd1aa4f7ab2db9f01a…](https://github.com/google/flatbuffers/blob/5eb190f00005b8dd1aa4f7ab2db9f01a39e3c76d/docs/source/languages/rust.md)

> There are corresponding `unsafe` versions with names ending in `_unchecked` which skip this verification, and may access arbitrary memory.
>
> — [github.com/google/flatbuffers/blob/5eb190f00005b8dd1aa4f7ab2db9f01a…](https://github.com/google/flatbuffers/blob/5eb190f00005b8dd1aa4f7ab2db9f01a39e3c76d/docs/source/languages/rust.md)

> let s = core::str::from_utf8(&v.buffer[range.clone()]);
>
> — [github.com/google/flatbuffers/blob/5eb190f00005b8dd1aa4f7ab2db9f01a…](https://github.com/google/flatbuffers/blob/5eb190f00005b8dd1aa4f7ab2db9f01a39e3c76d/rust/flatbuffers/src/verifier.rs)

> Comparing against other serialization solutions, running on Windows 7
>
> — [github.com/google/flatbuffers/blob/5eb190f00005b8dd1aa4f7ab2db9f01a…](https://github.com/google/flatbuffers/blob/5eb190f00005b8dd1aa4f7ab2db9f01a39e3c76d/docs/source/benchmarks.md)

> * **Read**: runs through a buffer and reads fields out of it
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> † *this deserialization capability is not supported*
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> flatbuffers::root::<rust_serialization_benchmark::datasets::log::fb::Logs>(bytes)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/benches/bench.rs)

> | [bincode 1.3.3][bincode1] | 464.75 µs | 1.6158 ms | 495.21 µs | 1045784 | 373127 | 311553 | 3.6551 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | 757.19 µs | † | † | 1276368 | 468539 | 388381 | 3.6139 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | <span title="unvalidated">*2.1816 ns\**</span> <span title="validated upfront with error">*1.9122 ms\**</span> | <span title="unvalidated">*42.081 µs\**</span> <span title="validated upfront with error">*2.0007 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 4.8569 ms | 3.6395 ms | 6000008 | 5378500 | 5346908 | 7.2277 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | 369.91 µs | † | 6000024 | 5378434 | 5346878 | 7.2382 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | <span title="unvalidated">*2.1822 ns\**</span> <span title="validated upfront with error">*41.461 ns\**</span> | <span title="unvalidated">*36.638 µs\**</span> <span title="validated upfront with error">*44.461 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 518.86 µs | 1.5229 ms | 721.15 µs | 569975 | 240525 | 231884 | 1.8242 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | 2.8613 ms | † | † | 849472 | 347816 | 294871 | 2.5624 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | <span title="unvalidated">*2.1820 ns\**</span> <span title="validated upfront with error">*2.0070 ms\**</span> | <span title="unvalidated">*1.1987 µs\**</span> <span title="validated upfront with error">*1.9612 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 3.0615 ms | 3.5351 ms | 1854234 | 1141994 | 1048745 | 7.3027 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | 3.9637 ms | † | 2325620 | 1439185 | 1268060 | 9.7087 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | <span title="unvalidated">*2.1816 ns\**</span> <span title="validated upfront with error">*5.1995 ms\**</span> | <span title="unvalidated">*2.3356 µs\**</span> <span title="validated upfront with error">*5.3594 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.2065 ms | 4.9455 ms | † | 1827461 | 470560 | 360727 | 4.2973 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | <span title="unvalidated">*1.0914 ns\**</span> <span title="validated upfront with error">*292.13 µs\**</span> | <span title="unvalidated">*8.3417 µs\**</span> <span title="validated upfront with error">*300.46 µs\**</span> | <span title="unvalidated">*4.8604 µs\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | capnp:<br> [capnp 0.27.0][capnp] | <span title="validated on-demand with error">*63.567 ns\**</span> | <span title="packed">*845.44 µs\**</span> <span title="validated on-demand with error">*117.86 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> rustc 1.99.0-nightly (84b36a78a 2026-08-06)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> Model name: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | <span title="unvalidated">*1.1243 ns\**</span> <span title="validated upfront with error">*1.3955 ms\**</span> | <span title="unvalidated">*32.220 µs\**</span> <span title="validated upfront with error">*1.4387 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | json:<br> [serde_json 1.0.154][serde_json] | 2.3290 ms | 4.5987 ms | † | 1827461 | 470560 | 360727 | 4.2899 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> rustc 1.101.0-nightly (2d20b42b8 2026-11-04)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> Model name: Intel(R) Xeon(R) 6975P-C
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

</details>
