# savefile (versioned binary serialization with raw-memory fast paths)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Schema-versioned binary serializer with its own derives; 3x-5x faster serialize than bincode 1.3 and about 26x-34x on plain-data arrays.

| | |
|---|---|
| **Beats** | bincode 1.3.3 through serde (default fixed-width integer config) |
| **Claimed result** | README: Savefile can serialize/deserialize many data types quickly by safely treating them as raw bytes (no numbers). vs bincode 1.3.3 (2026-08-07 run, savefile 0.20.5): serialize 155.45 µs vs 464.75 µs (log), 141.81 µs vs 4.8569 ms (mesh), 142.21 µs vs 518.86 µs (minecraft_savedata), 571.17 µs vs 3.0615 ms (mk48); deserialize 1.6762 ms vs 1.6158 ms, 141.59 µs vs 3.6395 ms, 1.5940 ms vs 1.5229 ms, 2.3749 ms vs 3.5351 ms; size 1045800 vs 1045784 bytes (log). Ratios 2.99x-34.25x serialize; deserialize 25.70x (mesh) and 1.49x (mk48) faster, 1.04x-1.05x slower on log and minecraft_savedata (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log (many small strings), mesh (f32 triangles), minecraft_savedata (nested saves) and mk48 (game state) datasets; savefile::save_noschema into a cleared Vec and savefile::load_noschema from a Cursor into owned types (no borrowed decoding), against bincode 1.3.3 serializing into a preallocated buffer through serde. |
| **Metric** | time |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-08-07 |
| **Last commit** | 2026-11-28 |
| **Platforms** | portable; raw-copy fast paths on little-endian targets only |
| **Install** | cargo add savefile savefile-derive |
| **Links** | [repository](https://github.com/avl/savefile) · [documentation](https://docs.rs/savefile) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md) |

## Verdict

The README's "Fast" is about serializing many types by treating them as raw bytes, and the independent 2026-08-07 run bears it out: 3.0x-5.4x faster serialize than bincode 1.3.3 on structured data and 34x serialize / 26x deserialize on the plain-float mesh. On string-heavy log and minecraft_savedata it deserialized 4% slower than bincode 1.3.3.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- Saving large arrays of plain structs (floats, integers) to disk, where the memcpy path applies
- You need schema versioning with backward-compatible loading built in
- Serialization speed matters more than decoding strings

## Skip it when

- String-heavy deserialization: no faster than bincode 1.3.3, and no borrowed decoding
- Big-endian targets: the README says the raw-memory optimizations are disabled there
- Your types depend on serde: savefile uses its own Serialize/Deserialize traits

## How it is fast

Its derive implements a Packed trait that reports whether a type's in-memory layout is identical to the disk format (every field packed, little-endian host); when it is, a whole slice of such values is written or read as one memory copy instead of field by field. Other types go through generated per-field code without serde's visitor layers.

## What it costs

- Own traits and derive macros instead of serde
- Output is about the size of bincode 1's fixed-width encoding (1045800 bytes on log), larger than varint formats
- MSRV 1.82

## Problems with the evidence

- The README makes no numeric claim; the numbers are the benchmark's
- bincode was removed from the benchmark in 2026-08 as unmaintained, so this is the last run with bincode 1.3.3; savefile 0.20.7 is still in the current run
- The benchmark uses save_noschema/load_noschema; with the default schema-checked save and load there is extra header work
- Shared cloud runner; single run

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> * **Fast** - Savefile can serialize/deserialize many data types quickly by *safely* treating them as raw bytes.
>
> — [github.com/avl/savefile/blob/d705a7cdd4081778bb784f88ed9ef01273d336…](https://github.com/avl/savefile/blob/d705a7cdd4081778bb784f88ed9ef01273d33666/README.md)

> Big-endian hosts are supported, but performance is worse there since multi-byte data must be byte-swapped and the raw-memory-copy optimizations cannot be used for it (byte-only types are still fast).
>
> — [github.com/avl/savefile/blob/d705a7cdd4081778bb784f88ed9ef01273d336…](https://github.com/avl/savefile/blob/d705a7cdd4081778bb784f88ed9ef01273d33666/README.md)

> instances of the type can be serialized by simply writing all the bytes in one go,
>
> — [github.com/avl/savefile/blob/d705a7cdd4081778bb784f88ed9ef01273d336…](https://github.com/avl/savefile/blob/d705a7cdd4081778bb784f88ed9ef01273d33666/savefile/src/lib.rs)

> | [savefile 0.20.5][savefile] | 155.45 µs | 1.6762 ms | † | 1045800 | 373139 | 311562 | 3.1057 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 464.75 µs | 1.6158 ms | 495.21 µs | 1045784 | 373127 | 311553 | 3.6551 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [savefile 0.20.5][savefile] | 141.81 µs | 141.59 µs | 6000024 | 5378519 | 5346896 | 7.3250 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 4.8569 ms | 3.6395 ms | 6000008 | 5378500 | 5346908 | 7.2277 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [savefile 0.20.5][savefile] | 142.21 µs | 1.5940 ms | † | 566991 | 239362 | 231478 | 1.7745 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 518.86 µs | 1.5229 ms | 721.15 µs | 569975 | 240525 | 231884 | 1.8242 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [savefile 0.20.5][savefile] | 571.17 µs | 2.3749 ms | 1791505 | 1128012 | 1051153 | 7.3004 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 3.0615 ms | 3.5351 ms | 1854234 | 1141994 | 1048745 | 7.3027 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> savefile::save_noschema(black_box(&mut serialize_buffer), 0, black_box(data)).unwrap();
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/src/bench_savefile.rs)

> // savefile does not support structs which contain references at all, and so cannot perform borrowed
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/src/bench_savefile.rs)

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
