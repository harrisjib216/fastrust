# szs (Yaz0/SZS compression for Nintendo GameCube/Wii data)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust and C/C++` · `MIT` · 🟡 stale

> Yaz0/SZS encoder library with many game-matching algorithms; its ULTRA preset beats wszst ultra by about a third, but its fast preset trails oead.

| | |
|---|---|
| **Beats** | Wiimm's SZS Tools (wszst, the community's standard Yaz0 encoder), oead (C++ with Python bindings) and the yaz0-rs crate |
| **Claimed result** | Large file (63.9 MB): mk8 1.37s, lib-yaz0 16.09s vs oead default 0.61s, wszst fast 1.77s, wszst ultra 25.06s; small file: mk8 0.07s, lib-yaz0 1.09s vs oead default 0.03s, wszst (fast) 0.197s, wszst (ultra) 1.418s, yaz0-rs 4.88s; README text: lib-yaz0 "about 30% faster" than wszst ultra, "approximately 6x faster" than yaz0-rs, MK8 "4-5 times faster" than wszst fast |
| **Workload** | Yaz0 compression of a 63.9 MB New Super Mario Bros. U level archive and a 2,574,368-byte Mario Kart track, each encoder at its own preset |
| **Metric** | compression time (average of 3 runs) and compressed size |
| **Hardware** | Intel Core i9-13900KF |
| **OS** | Windows 11 |
| **Toolchain** | x64 Clang 17.0.6 for the C/C++ parts (MSVC also measured, about 20% slower) |
| **Last commit** | 2025-08-04 |
| **Platforms** | Windows, Linux, macOS; C, C++, C# and Python bindings |
| **Install** | cargo add szs |
| **Links** | [repository](https://github.com/riidefi/RiiStudio) · [documentation](https://docs.rs/szs) · [benchmark](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md) |

## Verdict

The README's own tables support only part of its comparison text. lib-yaz0 does beat wszst ultra at the same ratio (16.09 s vs 25.06 s on a 63.9 MB file, 1.09 s vs 1.418 s on a small one), and beats yaz0-rs on the small file (1.09 s vs 4.88 s, about 4.5x (derived from page data), not 6x). But "MK8 matches the speed of oead" is contradicted by 1.37 s vs 0.61 s and 0.07 s vs 0.03 s, and "MK8 is 4-5 times faster than wszst fast" by 1.37 s vs 1.77 s on the large file.

**Why tier A:** First-party, but the benchmark crate (szs-bench) is in the repository and the tables name the CPU, OS and compiler (Clang 17.0.6) and average three runs.

## Use it when

- Compressing Nintendo Yaz0/Yay0 assets with the smallest output (lib-yaz0) or byte-matching game encoders
- You want an MIT-licensed alternative to GPL wszst/oead

## Skip it when

- Raw compression speed matters most: oead's default is about twice as fast as szs's fastest real preset

## How it is fast

Reverse-engineered encoders including a Mario Kart 8-style hash-table matcher for speed and a libyaz0 optimal parser derived from wszst, implemented in Rust with C/C++ cores.

## What it costs

- Part of the implementation is C/C++, with its own security considerations (noted in the README)

## Problems with the evidence

- Several comparison sentences in the README disagree with its own tables
- Small-file wszst and yaz0-rs times were taken "via shell", so they include process start-up
- Single machine, first-party

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> Performance: `EncodeAlgo::LibYaz0` offers superior compression and is approximately 6x faster on reference data compared to `yaz0-rs`.
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> Performance: `EncodeAlgo::MK8` matches the compression and speed of `oead`.
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> `EncodeAlgo::LibYaz0` provides equivalent compression to `wszst ultra` but is about 30% faster and not restricted by the GPL license.
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> `EncodeAlgo::MK8` outperforms `wszst fast` in compression and is 4-5 times faster.
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> NSMBU 8-43 (63.9 MB decompressed)
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | mk8                 |             1.37s |           29.43% |  18.81 MB |
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | lib-yaz0            |            16.09s |           29.32% |  18.74 MB |
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | oead default        |         **0.61s** |           30.09% | 19.23 MB  |
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | wszst fast          |             1.77s |           35.62% | 22.76 MB  |
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | wszst ultra         |            25.06s |       **29.32%** | **18.74 MB**  |
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> **Task: Compress N64 Bowser Castle** (Source filesize: 2,574,368)
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | mk8                 |             0.07s |           56.75% |   1.39 MB |
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | lib-yaz0            |             1.09s |       **56.65%** |**1.39 MB**|
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | oead default        |         **0.03s** |           57.63% |   1.41 MB |
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | wszst (fast)        | 0.197s (via shell)|           65.78% | 1.61MB |
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | wszst (ultra)       | 1.418s (via shell)|       **56.65%** | 1.38MB |
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> | yaz0-rs             | 4.88s (via shell) |           56.87% | 1.39MB |
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

> *\* Average of 3 runs; x64 Clang (17.0.6) build tested on an Intel i9-13900KF on Windows 11*
>
> — [github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c4…](https://github.com/riidefi/RiiStudio/blob/c5a7cd8d5e06c39d277d80f8c8514e3c44621836/source/szs/README.md)

</details>
