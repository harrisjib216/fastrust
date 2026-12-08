# serde-zap (binary format for serde traits)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Binary format for plain serde derives that serializes 3x-12x faster than bincode 1.3 and about 2x faster than postcard, but deserializes owned data no faster.

| | |
|---|---|
| **Beats** | bincode 1.3.3 through serde (2026-08-07 run); postcard 1.2.0, the README's named runner-up, in the 2026-12-08 run |
| **Claimed result** | README: fastest serialize on every dataset, 1.9–2.6× the runner-up (postcard) on the structured datasets. vs bincode 1.3.3 (2026-08-07 run, serde-zap 0.1.0): serialize 141.96 µs vs 464.75 µs (log), 413.02 µs vs 4.8569 ms (mesh), 134.10 µs vs 518.86 µs (minecraft_savedata), 596.91 µs vs 3.0615 ms (mk48); deserialize 1.7669 ms vs 1.6158 ms, 1.0983 ms vs 3.6395 ms, 1.6279 ms vs 1.5229 ms, 3.5948 ms vs 3.5351 ms; borrow 436.42 µs vs 495.21 µs (log); size 741295 vs 1045784 bytes (log). vs postcard 1.2.0 (2026-12-08 run, serde-zap 0.1.1): serialize 142.89 µs vs 272.27 µs, 405.00 µs vs 404.68 µs, 165.16 µs vs 297.44 µs, 699.07 µs vs 1.4247 ms; deserialize 1.9471 ms vs 1.9478 ms, 1.1311 ms vs 1.2777 ms, 1.6461 ms vs 1.6984 ms, 3.3983 ms vs 3.3786 ms. Ratios: serialize 3.27x-11.76x faster than bincode 1.3.3 and 1.80x-2.04x than postcard (1.00x on mesh); deserialize 1.02x-1.09x slower than bincode 1.3.3 except mesh, 3.31x faster (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log (HTTP request logs, many small strings), mesh (f32 triangles), minecraft_savedata (nested saves) and mk48 (enum-heavy game state) datasets through serde's Serialize/Deserialize: serde_zap::to_slice into a preallocated buffer and serde_zap::from_bytes into owned (and, for borrow, borrowed) types, against bincode 1.3.3 and postcard through serde. |
| **Metric** | time |
| **Hardware** | Intel Xeon 6975P-C GitHub Actions runner (2026-12-08 run); AMD EPYC 9V74 runner (2026-08-07 run) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.102.0-nightly (2026-12-06) and 1.99.0-nightly (2026-08-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-08-02 |
| **Platforms** | portable; no_std (alloc optional) |
| **Install** | cargo add serde-zap |
| **Links** | [repository](https://github.com/xangelix/serde-zap) · [documentation](https://docs.rs/serde-zap) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md) |

## Verdict

The serialize claim holds: in the independent runs it serialized 3.3x-11.8x faster than bincode 1.3.3 and 1.8x-2.0x faster than postcard on three of four datasets, tying postcard on mesh. Owned deserialization is not a win: it was 1.02x-1.09x slower than bincode 1.3.3 on three datasets, and the README's "fastest owned deserialize on mk48" did not hold in the 2026-08-07 or 2026-12-08 runs.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated. The serde-zap author contributed the benchmark module, which the maintainers run.

## Use it when

- Your types already derive serde Serialize/Deserialize and serialization is the hot path
- You want bincode 2's compact varint encoding without moving to bincode 2's own Encode/Decode traits
- Zero-copy borrowed decoding of &str and &[u8] fields matters

## Skip it when

- Owned deserialization dominates: it was no faster than bincode 1.3.3 or postcard
- You can leave serde: wincode, bitcode or savefile were faster still in the same runs
- You need a long-lived, widely deployed format: the crate is a single 2026-08 release with few users

## How it is fast

Tagged-prefix varints decode with one branch on the first byte and one unaligned read instead of a per-byte LEB128 loop; reads and writes go through a raw-pointer cursor with one capacity check per field, and varints and short strings are written straight into the output buffer. Its wire format is byte-identical to bincode 2's varint scheme.

## What it costs

- Not self-describing: no field names or type tags, so schema changes need care
- Very new (0.1.x) with a single maintainer
- Only as fast as serde's data model allows: non-serde formats beat it on flat numeric data

## Problems with the evidence

- The README tables are from the 2026-08-02 run; its mk48 owned-deserialize win (4.045 ms vs postcard 4.159 ms) did not repeat: bincode 1.3.3 was faster on 2026-08-07 and postcard on 2026-12-08, so the top owned-deserialize places are within run-to-run noise
- bincode was removed from the benchmark in 2026-08 as unmaintained, so the bincode comparison is from the 2026-08-07 run on a different runner CPU than the postcard comparison
- The README's figures against bincode 2's serde adapter were measured locally by the author and are not published by the benchmark
- Shared cloud runners; single runs

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-08</summary>

> **The fastest binary serializer for [serde](https://serde.rs)'s standard traits — [independently verified](https://github.com/djkoloski/rust_serialization_benchmark).**
>
> — [github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef40…](https://github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef402d536d9b/README.md)

> the **fastest serialize on every dataset** — 1.9–2.6× the runner-up (postcard) on the structured datasets, narrow win at the memory-bandwidth limit on flat numeric data,
>
> — [github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef40…](https://github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef402d536d9b/README.md)

> the **fastest owned deserialize on `mk48`**, a near-tie at the top on the rest,
>
> — [github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef40…](https://github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef402d536d9b/README.md)

> | **serde-zap**   | **719.3 µs** | **4.045 ms**  | 1,406,257 |
>
> — [github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef40…](https://github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef402d536d9b/README.md)

> | postcard        | 1.87 ms      | 4.159 ms      | 1,311,281 |
>
> — [github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef40…](https://github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef402d536d9b/README.md)

> **Tagged-prefix varints**: decoding is a single branch on the first byte plus one bulk unaligned read — no per-byte LEB128 loop.
>
> — [github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef40…](https://github.com/xangelix/serde-zap/blob/fe783ce12df201456b69fa850c50ef402d536d9b/README.md)

> | [serde-zap 0.1.0][serde-zap] | 141.96 µs | 1.7669 ms | 436.42 µs | 741295 | 303944 | 256422 | 2.4197 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 464.75 µs | 1.6158 ms | 495.21 µs | 1045784 | 373127 | 311553 | 3.6551 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [serde-zap 0.1.0][serde-zap] | 413.02 µs | 1.0983 ms | 6000005 | 5378497 | 5346882 | 7.4679 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 4.8569 ms | 3.6395 ms | 6000008 | 5378500 | 5346908 | 7.2277 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [serde-zap 0.1.0][serde-zap] | 134.10 µs | 1.6279 ms | 585.06 µs | 367413 | 221291 | 206242 | 1.4348 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 518.86 µs | 1.5229 ms | 721.15 µs | 569975 | 240525 | 231884 | 1.8242 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [serde-zap 0.1.0][serde-zap] | 596.91 µs | 3.5948 ms | 1406257 | 1117802 | 1062438 | 6.4944 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 3.0615 ms | 3.5351 ms | 1854234 | 1141994 | 1048745 | 7.3027 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [serde-zap 0.1.1][serde-zap] | 142.89 µs | 1.9471 ms | 483.90 µs | 741295 | 303944 | 256422 | 2.3816 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [postcard 1.2.0][postcard] | 272.27 µs | 1.9478 ms | 507.96 µs | 724953 | 302399 | 252968 | 2.3329 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [serde-zap 0.1.1][serde-zap] | 405.00 µs | 1.1311 ms | 6000005 | 5378497 | 5346882 | 7.1510 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [postcard 1.2.0][postcard] | 404.68 µs | 1.2777 ms | 6000003 | 5378495 | 5346897 | 7.3125 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [serde-zap 0.1.1][serde-zap] | 165.16 µs | 1.6461 ms | 530.90 µs | 367413 | 221291 | 206242 | 1.4080 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [postcard 1.2.0][postcard] | 297.44 µs | 1.6984 ms | 622.77 µs | 367489 | 221913 | 207244 | 1.4835 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [serde-zap 0.1.1][serde-zap] | 699.07 µs | 3.3983 ms | 1406257 | 1117802 | 1062438 | 7.9641 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> | [postcard 1.2.0][postcard] | 1.4247 ms | 3.3786 ms | 1311281 | 1083900 | 1041434 | 5.8486 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> serde_zap::to_slice(black_box(&data), black_box(serialize_buffer.as_mut_slice()))
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/src/bench_serde_zap.rs)

> rustc 1.102.0-nightly (d25cb0721 2026-12-06)
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> Model name: Intel(R) Xeon(R) 6975P-C
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

> ## Last updated: 2026-12-08 00:57:38
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae5…](https://github.com/djkoloski/rust_serialization_benchmark/blob/c7420bc1bae55402cd4594602be20c585e9cecec/README.md)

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
