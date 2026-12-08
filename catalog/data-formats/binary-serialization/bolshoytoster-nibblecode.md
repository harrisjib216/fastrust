# nibblecode (rkyv-style zero-copy format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> rkyv-inspired zero-copy format that serialized up to 1.95x faster and validated up to 3.9x faster than rkyv in the 2026-08 run, but is a nightly-only, one-week experiment.

| | |
|---|---|
| **Beats** | rkyv 0.8.18, the README's named comparison; also the official flatbuffers 25.12.19 crate, the usual zero-copy default (2026-08-07 run) |
| **Claimed result** | README: in many cases faster than rkyv (no numbers). 2026-08-07 run, nibblecode 0.1.0 vs rkyv 0.8.18: serialize 137.19 µs vs 179.32 µs (log), 141.61 µs vs 140.04 µs (mesh), 122.49 µs vs 214.92 µs (minecraft_savedata), 425.93 µs vs 831.53 µs (mk48); validated access 74.981 µs vs 292.13 µs, 1.2282 ns vs 4.1032 ns, 95.786 µs vs 240.01 µs, 312.02 µs vs 374.47 µs; unvalidated read 8.3467 µs vs 8.3417 µs (log). vs flatbuffers 25.12.19: serialize 757.19 µs, 369.91 µs, 2.8613 ms, 3.9637 ms; validated read 83.206 µs vs 2.0007 ms, 34.094 µs vs 44.461 µs, 98.585 µs vs 1.9612 ms, 309.00 µs vs 5.3594 ms. Ratios vs rkyv: serialize 1.31x-1.95x faster (1.01x slower on mesh), validated access 1.20x-3.90x faster, unvalidated reads equal; vs flatbuffers: serialize 2.61x-23.36x, validated read 1.30x-24.05x faster (ratios derived from page data) |
| **Workload** | rust_serialization_benchmark log, mesh, minecraft_savedata and mk48 datasets: nibblecode::to_bytes_in_unchecked into a preallocated aligned buffer, then access/access_unchecked, a read walk and an in-place update, against rkyv's equivalent APIs and flatbuffers' generated accessors (validated with its verifier or unvalidated). |
| **Metric** | time |
| **Hardware** | AMD EPYC 9V74 GitHub Actions runner |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Toolchain** | rustc 1.99.0-nightly (2026-08-06); bench profile lto = true; no target-cpu flag |
| **Measured** | 2026-08-07 |
| **Last commit** | 2025-06-26 |
| **Platforms** | nightly Rust only (uses allocator_api and other unstable features) |
| **Install** | cargo add nibblecode (requires a nightly toolchain) |
| **Links** | [repository](https://github.com/bolshoytoster/nibblecode) · [documentation](https://docs.rs/nibblecode) · [benchmark](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md) |

## Verdict

The README says it is faster than rkyv in many cases. In the independent 2026-08-07 run it serialized 1.31x-1.95x faster than rkyv on three of four datasets (even on mesh) and validated buffers 1.2x-3.9x faster, while unvalidated access and reads were identical. Against flatbuffers it serialized 2.6x-23x faster and its validated reads were 1.3x-24x faster.

**Why tier A:** Third-party benchmark with public code; rustc nightly, the CPU and lto = true are stated.

## Use it when

- You are benchmarking rkyv-style designs, or you serialize many small messages into preallocated buffers on nightly Rust and can vendor the code

## Skip it when

- You need stable Rust: it depends on nightly-only features
- You need full deserialization into owned types, streaming serialization, or a broad set of supported types
- You need a maintained dependency: use rkyv, which reads just as fast when unvalidated; the author points to bitcode for most other cases

## How it is fast

The same idea as rkyv, an archived layout with relative pointers that is read in place, rebuilt with fewer features: it serializes only into one preallocated, aligned buffer (no stream serialization) and offers no full deserialization, so the write and validation paths do less.

## What it costs

- Nightly-only, incomplete documentation and data-structure support
- No full deserialization: the API is exclusively zero-copy
- Output is as large as rkyv's and larger than compact formats

## Problems with the evidence

- nibblecode was dropped from the benchmark in its 2026-08 cleanup of unmaintained libraries, so the 2026-08-07 run is its last
- Unvalidated access and reads matched rkyv's; the wins are in serialization and validation (and in-place update on mk48, 1.15x)
- Its output compressed worse than rkyv's on three of four datasets (zstd 426148 vs 325965 bytes on log)
- Shared cloud runner; single run

## Evidence

<details>
<summary>32 quotes from the sources, checked 2026-12-08</summary>

> In many cases, this is faster than rkyv, and has better ergonomics, but it sacrifices some features that you may want:
>
> — [github.com/bolshoytoster/nibblecode/blob/335a6af788213f3fb00f130ff5…](https://github.com/bolshoytoster/nibblecode/blob/335a6af788213f3fb00f130ff573e40700025649/README.md)

> I made this in a week, mostly as a learning experiment, and also to see if I could beat rkyv in their own benchmarks.
>
> — [github.com/bolshoytoster/nibblecode/blob/335a6af788213f3fb00f130ff5…](https://github.com/bolshoytoster/nibblecode/blob/335a6af788213f3fb00f130ff573e40700025649/README.md)

> In all other cases, I recommend bitcode, which produces tiny messages, and is also much faster than this for large messages.
>
> — [github.com/bolshoytoster/nibblecode/blob/335a6af788213f3fb00f130ff5…](https://github.com/bolshoytoster/nibblecode/blob/335a6af788213f3fb00f130ff573e40700025649/README.md)

> - No support for rust stable
>
> — [github.com/bolshoytoster/nibblecode/blob/335a6af788213f3fb00f130ff5…](https://github.com/bolshoytoster/nibblecode/blob/335a6af788213f3fb00f130ff573e40700025649/README.md)

> | [nibblecode 0.1.0][nibblecode] | 137.19 µs | † | † | 1011487 | 492118 | 426148 | 3.9627 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | 179.32 µs | <span title="unvalidated">*1.2328 ms\**</span> <span title="validated upfront with error">*1.5322 ms\**</span> | † | 1011488 | 393526 | 325965 | 3.3651 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | 757.19 µs | † | † | 1276368 | 468539 | 388381 | 3.6139 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [nibblecode 0.1.0][nibblecode] | <span title="unvalidated">*1.0911 ns\**</span> <span title="validated upfront with error">*74.981 µs\**</span> | <span title="unvalidated">*8.3467 µs\**</span> <span title="validated upfront with error">*83.206 µs\**</span> | <span title="unvalidated">*4.8732 µs\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | <span title="unvalidated">*1.0914 ns\**</span> <span title="validated upfront with error">*292.13 µs\**</span> | <span title="unvalidated">*8.3417 µs\**</span> <span title="validated upfront with error">*300.46 µs\**</span> | <span title="unvalidated">*4.8604 µs\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | <span title="unvalidated">*2.1816 ns\**</span> <span title="validated upfront with error">*1.9122 ms\**</span> | <span title="unvalidated">*42.081 µs\**</span> <span title="validated upfront with error">*2.0007 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [nibblecode 0.1.0][nibblecode] | 141.61 µs | † | 6000008 | 5378500 | 5346908 | 7.3492 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | 140.04 µs | <span title="unvalidated">*144.93 µs\**</span> <span title="validated upfront with error">*145.02 µs\**</span> | 6000008 | 5378500 | 5346872 | 7.3544 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | 369.91 µs | † | 6000024 | 5378434 | 5346878 | 7.2382 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [nibblecode 0.1.0][nibblecode] | <span title="unvalidated">*1.0909 ns\**</span> <span title="validated upfront with error">*1.2282 ns\**</span> | <span title="unvalidated">*34.098 µs\**</span> <span title="validated upfront with error">*34.094 µs\**</span> | <span title="unvalidated">*150.46 µs\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | <span title="unvalidated">*1.0937 ns\**</span> <span title="validated upfront with error">*4.1032 ns\**</span> | <span title="unvalidated">*34.098 µs\**</span> <span title="validated upfront with error">*34.096 µs\**</span> | <span title="unvalidated">*156.67 µs\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | <span title="unvalidated">*2.1822 ns\**</span> <span title="validated upfront with error">*41.461 ns\**</span> | <span title="unvalidated">*36.638 µs\**</span> <span title="validated upfront with error">*44.461 µs\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [nibblecode 0.1.0][nibblecode] | 122.49 µs | † | † | 603928 | 427098 | 405603 | 2.5076 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | 214.92 µs | <span title="unvalidated">*1.2562 ms\**</span> <span title="validated upfront with error">*1.5649 ms\**</span> | † | 603776 | 254776 | 219421 | 1.7003 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | 2.8613 ms | † | † | 849472 | 347816 | 294871 | 2.5624 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [nibblecode 0.1.0][nibblecode] | <span title="unvalidated">*1.0912 ns\**</span> <span title="validated upfront with error">*95.786 µs\**</span> | <span title="unvalidated">*136.92 ns\**</span> <span title="validated upfront with error">*98.585 µs\**</span> | <span title="unvalidated">*603.39 ns\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | <span title="unvalidated">*1.0910 ns\**</span> <span title="validated upfront with error">*240.01 µs\**</span> | <span title="unvalidated">*136.92 ns\**</span> <span title="validated upfront with error">*237.11 µs\**</span> | <span title="unvalidated">*603.78 ns\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | <span title="unvalidated">*2.1820 ns\**</span> <span title="validated upfront with error">*2.0070 ms\**</span> | <span title="unvalidated">*1.1987 µs\**</span> <span title="validated upfront with error">*1.9612 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [nibblecode 0.1.0][nibblecode] | 425.93 µs | † | 2075936 | 1516641 | 1403868 | 9.7648 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | 831.53 µs | <span title="unvalidated">*1.8255 ms\**</span> <span title="validated upfront with error">*2.2285 ms\**</span> | 2075936 | 1383779 | 1210377 | 9.4855 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | 3.9637 ms | † | 2325620 | 1439185 | 1268060 | 9.7087 ms |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [nibblecode 0.1.0][nibblecode] | <span title="unvalidated">*1.0910 ns\**</span> <span title="validated upfront with error">*312.02 µs\**</span> | <span title="unvalidated">*295.15 ns\**</span> <span title="validated upfront with error">*309.00 µs\**</span> | <span title="unvalidated">*481.03 ns\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [rkyv 0.8.18][rkyv] | <span title="unvalidated">*1.0910 ns\**</span> <span title="validated upfront with error">*374.47 µs\**</span> | <span title="unvalidated">*295.35 ns\**</span> <span title="validated upfront with error">*374.68 µs\**</span> | <span title="unvalidated">*552.39 ns\**</span> |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> | [flatbuffers 25.12.19][flatbuffers] | <span title="unvalidated">*2.1816 ns\**</span> <span title="validated upfront with error">*5.1995 ms\**</span> | <span title="unvalidated">*2.3356 µs\**</span> <span title="validated upfront with error">*5.3594 ms\**</span> | ‡ |
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/README.md)

> black_box(unsafe { to_bytes_in_unchecked(black_box(data), black_box(&mut buffer)) })
>
> — [github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564f…](https://github.com/djkoloski/rust_serialization_benchmark/blob/60c1cd50564fb6e62cc4928e53933d258de724d8/src/bench_nibblecode.rs)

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
