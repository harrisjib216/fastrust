# nachricht (nachricht-serde self-describing binary format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Self-describing compact binary format whose stated goal of fast (de)serialization doesn't hold: it serialized slower than serde_json and up to 20x slower than bincode 1.3.

| | |
|---|---|
| **Beats** | bincode 1.3.3 through serde, which its README names as the simpler alternative; serde_json 1.0.151 also shown |
| **Claimed result** | README goal: Serialize and deserialize fast (no numbers). 2026-08-07 run, nachricht-serde 0.4.0 vs bincode 1.3.3 vs serde_json 1.0.151: serialize 4.3798 ms vs 464.75 µs vs 3.2065 ms (log), 97.009 ms vs 4.8569 ms vs 70.152 ms (mesh), 4.0608 ms vs 518.86 µs vs 3.0078 ms (minecraft_savedata), 23.843 ms vs 3.0615 ms vs 16.353 ms (mk48); deserialize 3.2788 ms vs 1.6158 ms vs 4.9455 ms, 19.842 ms vs 3.6395 ms vs 83.491 ms, 3.1949 ms vs 1.5229 ms vs 5.6338 ms, 13.590 ms vs 3.5351 ms vs 25.540 ms; size 818669 vs 1045784 vs 1827461 bytes (log). Serialize 7.79x-19.97x slower than bincode and 1.35x-1.46x slower than serde_json; deserialize 2.03x-5.45x slower than bincode, 1.51x-4.21x faster than serde_json (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log, mesh, minecraft_savedata and mk48 datasets through serde; nachricht_serde::to_writer into a preallocated slice and nachricht_serde::from_bytes into owned (and borrowed) types, against bincode 1.3.3 and serde_json through serde. |
| **Metric** | time |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-08-07 |
| **Last commit** | 2022-03-26 |
| **Platforms** | portable |
| **Install** | cargo add nachricht-serde |
| **Links** | [repository](https://github.com/yasammez/nachricht) · [documentation](https://docs.rs/nachricht-serde) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md) |

## Verdict

The README lists "serialize and deserialize fast" as a goal, but in the independent 2026-08-07 run nachricht-serde 0.4.0 serialized 7.8x-20x slower than bincode 1.3.3 and even 1.35x-1.46x slower than serde_json; it deserialized 2.0x-5.5x slower than bincode 1.3.3 (though 1.5x-4.2x faster than serde_json). Its win is size, not speed.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- Small self-describing messages matter more than CPU, and you want a human-readable form via its nq tool

## Skip it when

- Speed matters: even serde_json serialized faster
- You need a maintained crate: no commits since 2022

## How it is fast

It isn't: field names go into a symbol table and integers are packed to save bytes, which keeps output small (818669 bytes on log against bincode 1's 1045784) at the cost of encode time.

## What it costs

- Smaller and self-describing compared with bincode, at a large serialize cost

## Problems with the evidence

- The README states a goal, not a measured claim
- The 2026-08-07 run is the last that included nachricht-serde; it has not changed since 2022
- Shared cloud runner; single run

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> * **Serialize and deserialize fast.** There is, of course, a trade-off to be made here: zero-copy formats are insanely
>
> — [github.com/yasammez/nachricht/blob/7f4e18663f889da16a95d026a45f994f…](https://github.com/yasammez/nachricht/blob/7f4e18663f889da16a95d026a45f994f19798a4d/README.md)

> If you never transmit messages over flaky network links, check
>
> — [github.com/yasammez/nachricht/blob/7f4e18663f889da16a95d026a45f994f…](https://github.com/yasammez/nachricht/blob/7f4e18663f889da16a95d026a45f994f19798a4d/README.md)

> out bincode, which is much simpler to interpret but doesn't pack anything.
>
> — [github.com/yasammez/nachricht/blob/7f4e18663f889da16a95d026a45f994f…](https://github.com/yasammez/nachricht/blob/7f4e18663f889da16a95d026a45f994f19798a4d/README.md)

> | [nachricht-serde 0.4.0][nachricht-serde] | 4.3798 ms | 3.2788 ms | 2.0819 ms | 818669 | 332556 | 284797 | 2.9332 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 464.75 µs | 1.6158 ms | 495.21 µs | 1045784 | 373127 | 311553 | 3.6551 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.2065 ms | 4.9455 ms | † | 1827461 | 470560 | 360727 | 4.2973 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [nachricht-serde 0.4.0][nachricht-serde] | 97.009 ms | 19.842 ms | 8125037 | 6493484 | 6386940 | 48.901 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 4.8569 ms | 3.6395 ms | 6000008 | 5378500 | 5346908 | 7.2277 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 70.152 ms | 83.491 ms | 26192883 | 9566084 | 8584671 | 118.16 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [nachricht-serde 0.4.0][nachricht-serde] | 4.0608 ms | 3.1949 ms | 2.2484 ms | 449745 | 252432 | 230965 | 1.7484 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 518.86 µs | 1.5229 ms | 721.15 µs | 569975 | 240525 | 231884 | 1.8242 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 3.0078 ms | 5.6338 ms | † | 1623191 | 466527 | 359157 | 4.4137 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [nachricht-serde 0.4.0][nachricht-serde] | 23.843 ms | 13.590 ms | 1770060 | 1277755 | 1263362 | 8.6609 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [bincode 1.3.3][bincode1] | 3.0615 ms | 3.5351 ms | 1854234 | 1141994 | 1048745 | 7.3027 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | json:<br> [serde_json 1.0.151][serde_json] | 16.353 ms | 25.540 ms | 9390461 | 2391679 | 1842767 | 27.394 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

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
