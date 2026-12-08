# serde-brief (self-describing binary format for serde)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Self-describing binary serde format that serialized 2.6x-5.6x and deserialized 1.3x-2.8x faster than serde_json, with smaller output, in the 2026-08 run.

| | |
|---|---|
| **Beats** | serde_json 1.0.151 as the self-describing default, and pot 3.0.1, the README's other self-describing comparison (2026-08-07 run) |
| **Claimed result** | README: more space-efficient and faster than serde_json, faster than pot most of the time (no numbers). 2026-08-07 run, serde-brief 0.2.0 vs serde_json 1.0.151: serialize 1.2159 ms vs 3.2065 ms (log), 12.580 ms vs 70.152 ms (mesh), 951.88 µs vs 3.0078 ms (minecraft_savedata), 3.4353 ms vs 16.353 ms (mk48); deserialize 3.9039 ms vs 4.9455 ms, 29.478 ms vs 83.491 ms, 4.3446 ms vs 5.6338 ms, 19.943 ms vs 25.540 ms; size 1584946 vs 1827461, 15750015 vs 26192883, 1276014 vs 1623191, 6951772 vs 9390461 bytes. pot 3.0.1: serialize 1.9031 ms, 33.192 ms, 1.7814 ms, 10.959 ms; deserialize 4.7888 ms, 47.475 ms, 4.7134 ms, 22.545 ms. postcard 1.1.3 deserialize 1.8405 ms (log) and 5.2258 ms (mesh). Ratios vs serde_json: serialize 2.64x-5.58x, deserialize 1.27x-2.83x faster; vs pot: serialize 1.57x-3.19x, deserialize 1.08x-1.61x faster; vs postcard: deserialize 2.12x-5.64x slower (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log, mesh, minecraft_savedata and mk48 datasets through serde with the default flavor (field and variant names encoded as strings): serde_brief::to_slice into a preallocated buffer and serde_brief::from_slice into owned (and borrowed) types, against serde_json, pot and postcard. |
| **Metric** | time |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-08-07 |
| **Last commit** | 2026-01-04 |
| **Platforms** | portable; no_std by default (alloc, std and heapless features) |
| **Install** | cargo add serde-brief --features std |
| **Links** | [repository](https://github.com/FlixCoder/serde-brief) · [documentation](https://docs.rs/serde-brief) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md) |

## Verdict

The README says it is faster and smaller than serde_json and faster than pot most of the time. In the independent 2026-08-07 run it serialized 2.6x-5.6x and deserialized 1.27x-2.83x faster than serde_json with smaller output on every dataset, and beat pot on all eight measurements. As the README admits, postcard was still 2x-5.6x faster to deserialize.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- You want serde_json's tolerance for added, reordered or unknown fields but in a faster, smaller binary form between Rust services
- You need a self-describing format on no_std

## Skip it when

- Both ends share the schema: postcard or bitcode were several times faster and much smaller
- Other languages must read the data: the format is Rust-only and not yet stable
- You already use MessagePack or CBOR tooling, which give similar self-describing binary data with cross-language support

## How it is fast

A tagged binary encoding: integers are varints and strings and bytes are length-prefixed, so there is no text formatting, escaping or number parsing, while field and variant names are still written so the data stays self-describing.

## What it costs

- Field names in every record make it larger than schema-based formats (1584946 vs postcard's 724953 bytes on log)
- Not a standard format; no readers outside Rust

## Problems with the evidence

- serde-brief was dropped from the benchmark in its 2026-08 cleanup of unmaintained libraries, so the 2026-08-07 run is its last
- The format is new and the README says it is not yet stable
- Shared cloud runner; single run

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> - Resource efficient: High performance, low memory usage.
>
> — [github.com/FlixCoder/serde-brief/blob/37b7be61c272ad7cb041248c00d47…](https://github.com/FlixCoder/serde-brief/blob/37b7be61c272ad7cb041248c00d4789d49d2453b/README.md)

> Serde-Brief is both more space-efficient and faster.
>
> — [github.com/FlixCoder/serde-brief/blob/37b7be61c272ad7cb041248c00d47…](https://github.com/FlixCoder/serde-brief/blob/37b7be61c272ad7cb041248c00d4789d49d2453b/README.md)

> Serde-Brief is faster most of the times, but less space-efficient.
>
> — [github.com/FlixCoder/serde-brief/blob/37b7be61c272ad7cb041248c00d47…](https://github.com/FlixCoder/serde-brief/blob/37b7be61c272ad7cb041248c00d4789d49d2453b/README.md)

> I expect there is a lot improvements possible, we are still way slower than postcard sadly.
>
> — [github.com/FlixCoder/serde-brief/blob/37b7be61c272ad7cb041248c00d47…](https://github.com/FlixCoder/serde-brief/blob/37b7be61c272ad7cb041248c00d4789d49d2453b/README.md)

> | [serde-brief 0.2.0][serde-brief] | 1.2159 ms | 3.9039 ms | 2.3407 ms | 1584946 | 413733 | 339964 | 3.7912 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.2065 ms | 4.9455 ms | † | 1827461 | 470560 | 360727 | 4.2973 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [pot 3.0.1][pot] | 1.9031 ms | 4.7888 ms | 3.7534 ms | 971922 | 372513 | 303636 | 3.2803 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [postcard 1.1.3][postcard] | 365.36 µs | 1.8405 ms | 612.43 µs | 724953 | 302399 | 252968 | 2.3287 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [serde-brief 0.2.0][serde-brief] | 12.580 ms | 29.478 ms | 15750015 | 8024540 | 6813667 | 67.673 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 70.152 ms | 83.491 ms | 26192883 | 9566084 | 8584671 | 118.16 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [pot 3.0.1][pot] | 33.192 ms | 47.475 ms | 10122342 | 6814618 | 6852252 | 57.664 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [postcard 1.1.3][postcard] | 413.15 µs | 5.2258 ms | 6000003 | 5378495 | 5346897 | 7.4373 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [serde-brief 0.2.0][serde-brief] | 951.88 µs | 4.3446 ms | 2.9191 ms | 1276014 | 373898 | 293384 | 2.8504 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.0078 ms | 5.6338 ms | † | 1623191 | 466527 | 359157 | 4.4137 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [pot 3.0.1][pot] | 1.7814 ms | 4.7134 ms | 3.8046 ms | 599125 | 299158 | 247675 | 1.9516 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [postcard 1.1.3][postcard] | 370.77 µs | 1.7305 ms | 706.70 µs | 367489 | 221913 | 207244 | 1.4019 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [serde-brief 0.2.0][serde-brief] | 3.4353 ms | 19.943 ms | 6951772 | 1796265 | 1567819 | 18.520 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 16.353 ms | 25.540 ms | 9390461 | 2391679 | 1842767 | 27.394 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [pot 3.0.1][pot] | 10.959 ms | 22.545 ms | 2604812 | 1482233 | 1298928 | 11.560 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [postcard 1.1.3][postcard] | 1.5811 ms | 3.7908 ms | 1311281 | 1083900 | 1041434 | 5.9545 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> serde_brief::to_slice(black_box(&data), black_box(serialize_buffer.as_mut_slice()))
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/src/bench_serde_brief.rs)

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
