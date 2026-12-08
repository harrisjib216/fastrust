# capnp (Cap'n Proto for Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Cap'n Proto runtime that reads messages in place: 13.7x faster than bincode's full deserialize for selected log fields, but no faster to build and 1.4x-2.3x larger.

| | |
|---|---|
| **Beats** | bincode 1.3.3 through serde (full deserialize into owned types); also serde_json 1.0.151 |
| **Claimed result** | Claimed: "infinity times faster" than Protocol Buffers because serialization and deserialization are skipped. vs bincode 1.3.3 (2026-08-07 run): access 63.567 ns (log) and 91.622 ns (mesh), validated on demand; read selected fields 117.86 µs vs full deserialize 1.6158 ms (log), 1.7358 ms vs 3.6395 ms (mesh), 494.25 ns vs 1.5229 ms (minecraft_savedata, one field per player), 390.06 ns vs 3.5351 ms (mk48, one field per update); serialize 480.71 µs vs 464.75 µs (log, slower), 7.2563 ms vs 4.8569 ms (mesh, slower), 384.84 µs vs 518.86 µs (minecraft_savedata), 2.1510 ms vs 3.0615 ms (mk48); size 1443216 vs 1045784, 14000088 vs 6000008, 803896 vs 569975, 2724288 vs 1854234 bytes. vs serde_json 1.0.151: serialize 480.71 µs vs 3.2065 ms, read 117.86 µs vs deserialize 4.9455 ms (log). Ratios: read 13.7x (log) and 2.1x (mesh) faster than bincode's full deserialize; serialize 1.03x-1.49x slower on log and mesh, 1.35x-1.42x faster on minecraft_savedata and mk48; output 1.38x-2.33x larger (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log (HTTP request logs, many small strings), mesh (float triangles), minecraft_savedata (structured saves) and mk48 (game state) datasets. capnp builds a message and writes it with capnp::serialize::write_message; access is read_message_from_flat_slice plus get_root; read is access followed by reading address, code and size of every log, the normal of every triangle, the game type of every player or the score of every update. bincode 1.3.3 serializes and fully deserializes into owned types through serde; capnp has no deserialize-to-owned benchmark. |
| **Metric** | time; size in bytes |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner (2026-08-07 run); Intel Xeon 6975P-C runner (2026-11-05 run) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06) and 1.101.0-nightly (2026-11-04); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-08-07 |
| **Last commit** | 2026-12-04 |
| **Platforms** | portable; no_std and no-alloc supported; code generation needs the C++ capnp tool |
| **Install** | cargo add capnp; cargo add --build capnpc (needs the capnp schema compiler installed) |
| **Links** | [repository](https://github.com/capnproto/capnproto-rust) · [documentation](https://docs.rs/capnp) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md) |

## Verdict

Reading without decoding holds up: in the independent 2026-08-07 run capnp 0.27.0 opened a message in 63-92 ns and read the selected fields of every log record in 117.86 µs, 13.7x less than bincode 1.3.3's full deserialize, with bounds checked on demand instead of in an upfront pass. "Infinity times faster" does not carry over to bincode, though: on float-heavy mesh the read was only 2.1x faster, building a message was 1.03x-1.49x slower than bincode on log and mesh, and the output was 1.38x-2.33x larger.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- You read a few fields out of large messages or memory-mapped files, where a full deserialize would be wasted (13.7x on the log read).
- Input is untrusted and must be read safely without an upfront validation pass: capnp checks bounds as it traverses, where flatbuffers' and rkyv's safe paths verify the whole buffer first.
- You need a cross-language schema with evolution rules, or Cap'n Proto RPC.

## Skip it when

- You deserialize everything into your own Rust types anyway: capnp has no serde path, and its generated Reader and Builder types are separate from yours.
- Size matters: output was 1.38x-2.33x larger than bincode 1.3.3. The packed encoding closes most of that gap but must be unpacked before reading (845.44 µs for the log read against 117.86 µs unpacked).
- Data is mostly float arrays: rkyv read the mesh normals in 34.096 µs validated and flatbuffers in 44.461 µs, against capnp's 1.7358 ms.
- Both ends are Rust and serialize speed matters: rkyv, wincode and bitcode serialized log 2.7x-5.0x faster than capnp in the same run.

## How it is fast

Messages are laid out in 8-byte words with struct fields at fixed offsets and lists reached through relative pointers, so a Reader is a view over the buffer: getting the root checks the segment table, and each getter is offset arithmetic plus a bounds check made when a pointer is followed. Nothing is decoded or allocated until a field is read, and text is only checked for UTF-8 when you call to_str. The cost is padding and 8-byte pointers in the wire format, which is why output is larger than bincode's, and filling a message through Builders costs about as much as a serde serialize.

## What it costs

- Schemas live in .capnp files, and code generation needs the C++ capnp binary in addition to the capnpc crate.
- You work with generated Reader and Builder types; getting your own structs back means writing the conversion, which is a full decode.
- Larger messages: fields are word-aligned and pointers take 8 bytes; packing shrinks them but costs a decode pass.
- capnp 0.28 declares MSRV 1.87.

## Problems with the evidence

- Access and read are not the same operation as bincode's deserialize: read touches only some fields (address, code and size of each log; a single field per record on minecraft_savedata and mk48, which is why those reads take under 500 ns) and does not check strings for UTF-8. The comparison is fair only if you would read about that much.
- capnp is marked as not supporting the benchmark's deserialize column, so there is no like-for-like full-decode number.
- bincode was removed from the benchmark in 2026-08 as unmaintained, so the bincode comparison is from the 2026-08-07 run. The 2026-11-05 run (capnp 0.27.3, Intel Xeon 6975P-C) has the same shape against serde_json 1.0.154: log read 83.616 µs vs deserialize 4.5987 ms, serialize 460.70 µs vs 2.3290 ms.
- Measured capnp 0.27.0 and 0.27.3; the 0.28 releases (from 2026-11-19) have not been benchmarked.
- Shared cloud runners; single runs.

## Evidence

<details>
<summary>33 quotes from the sources, checked 2026-12-05</summary>

> That is, you can completely skip serialization and deserialization!
>
> — [github.com/capnproto/capnproto-rust/blob/5019b63c45b2051b5143037812…](https://github.com/capnproto/capnproto-rust/blob/5019b63c45b2051b5143037812095eaa676541d2/README.md)

> "infinity times faster"
>
> — [github.com/capnproto/capnproto-rust/blob/5019b63c45b2051b5143037812…](https://github.com/capnproto/capnproto-rust/blob/5019b63c45b2051b5143037812095eaa676541d2/README.md)

> You still need the `capnp` binary (implemented in C++).
>
> — [github.com/capnproto/capnproto-rust/blob/5019b63c45b2051b5143037812…](https://github.com/capnproto/capnproto-rust/blob/5019b63c45b2051b5143037812095eaa676541d2/capnpc/src/lib.rs)

> pub fn to_str(self) -> core::result::Result<&'a str, core::str::Utf8Error> {
>
> — [github.com/capnproto/capnproto-rust/blob/5019b63c45b2051b5143037812…](https://github.com/capnproto/capnproto-rust/blob/5019b63c45b2051b5143037812095eaa676541d2/capnp/src/text.rs)

> * **Read**: runs through a buffer and reads fields out of it
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> † *this deserialization capability is not supported*
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> black_box(log.get_address().unwrap());
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/benches/bench.rs)

> black_box(triangle.get_normal().unwrap());
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/benches/bench.rs)

> | [bincode 1.3.3][bincode1] | 464.75 µs | 1.6158 ms | 495.21 µs | 1045784 | 373127 | 311553 | 3.6551 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | capnp:<br> [capnp 0.27.0][capnp] | 480.71 µs <span title="packed">*1.2260 ms\**</span> | † | † | 1443216 <span title="packed">*1046865\**</span> | 513986 <span title="packed">*481681\**</span> | 426532 <span title="packed">*458024\**</span> | 4.5376 ms <span title="packed">*4.2114 ms\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | capnp:<br> [capnp 0.27.0][capnp] | <span title="validated on-demand with error">*63.567 ns\**</span> | <span title="packed">*845.44 µs\**</span> <span title="validated on-demand with error">*117.86 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 4.8569 ms | 3.6395 ms | 6000008 | 5378500 | 5346908 | 7.2277 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | capnp:<br> [capnp 0.27.0][capnp] | 7.2563 ms <span title="packed">*15.988 ms\**</span> | † | 14000088 <span title="packed">*10401737\**</span> | 7130367 <span title="packed">*7308001\**</span> | 6046182 <span title="packed">*7922110\**</span> | 57.990 ms <span title="packed">*48.345 ms\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | capnp:<br> [capnp 0.27.0][capnp] | <span title="validated on-demand with error">*91.622 ns\**</span> | <span title="packed">*11.431 ms\**</span> <span title="validated on-demand with error">*1.7358 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 518.86 µs | 1.5229 ms | 721.15 µs | 569975 | 240525 | 231884 | 1.8242 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | capnp:<br> [capnp 0.27.0][capnp] | 384.84 µs <span title="packed">*861.80 µs\**</span> | † | † | 803896 <span title="packed">*489017\**</span> | 335606 <span title="packed">*293127\**</span> | 280744 <span title="packed">*271528\**</span> | 2.7347 ms <span title="packed">*1.8314 ms\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | capnp:<br> [capnp 0.27.0][capnp] | <span title="validated on-demand with error">*63.167 ns\**</span> | <span title="packed">*481.34 µs\**</span> <span title="validated on-demand with error">*494.25 ns\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 3.0615 ms | 3.5351 ms | 1854234 | 1141994 | 1048745 | 7.3027 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | capnp:<br> [capnp 0.27.0][capnp] | 2.1510 ms <span title="packed">*3.7320 ms\**</span> | † | 2724288 <span title="packed">*1616255\**</span> | 1546992 <span title="packed">*1278764\**</span> | 1239111 <span title="packed">*1125654\**</span> | 10.659 ms <span title="packed">*6.0023 ms\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | capnp:<br> [capnp 0.27.0][capnp] | <span title="validated on-demand with error">*66.592 ns\**</span> | <span title="packed">*1.6845 ms\**</span> <span title="validated on-demand with error">*390.06 ns\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.2065 ms | 4.9455 ms | † | 1827461 | 470560 | 360727 | 4.2973 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | <span title="unvalidated">*1.0937 ns\**</span> <span title="validated upfront with error">*4.1032 ns\**</span> | <span title="unvalidated">*34.098 µs\**</span> <span title="validated upfront with error">*34.096 µs\**</span> | <span title="unvalidated">*156.67 µs\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | <span title="unvalidated">*2.1822 ns\**</span> <span title="validated upfront with error">*41.461 ns\**</span> | <span title="unvalidated">*36.638 µs\**</span> <span title="validated upfront with error">*44.461 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | 179.32 µs |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bitcode 0.6.9][bitcode] | 95.792 µs |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [wincode 0.6.0][wincode] | 140.61 µs |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> rustc 1.99.0-nightly (84b36a78a 2026-08-06)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> Model name: AMD EPYC 9V74 80-Core Processor
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | capnp:<br> [capnp 0.27.3][capnp] | 460.70 µs
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c0c300898e50de7818e154dd8345e29ff6d2e9d3/README.md)

> | capnp:<br> [capnp 0.27.3][capnp] | <span title="validated on-demand with error">*43.563 ns\**</span> | <span title="packed">*774.02 µs\**</span> <span title="validated on-demand with error">*83.616 µs\**</span> | ‡ |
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
