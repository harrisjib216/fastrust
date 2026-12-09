# ferrous-opencc (Simplified/Traditional Chinese conversion, against OpenCC C++)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pure-Rust OpenCC with embedded FST dictionaries: about 34x faster to initialise, but its 3-6x conversion lead was against an OpenCC release that has since become faster than it.

| | |
|---|---|
| **Beats** | OpenCC (C++), the reference Open Chinese Convert library, using its own Google Benchmark suite on GitHub Actions macos-latest |
| **Claimed result** | README (vs OpenCC 2026-04-16): convert_long_text/s2t 103 ms vs 327 ms (~3.2x), convert/s2t/100000 126 ms vs 718 ms (~5.7x), init s2t 785 µs vs 26,385 µs (~34x). OpenCC 1.3.1 (2026-05-09): long-text s2t 73.5 ms, s2t/100000 107 ms, init s2t 26775 us |
| **Workload** | OpenCC's benchmark set: dictionary initialization per config, converting a long classical text (Zuozhuan) and 100-100,000 repeated lines |
| **Metric** | time per operation (Criterion vs Google Benchmark) |
| **Hardware** | GitHub Actions macos-latest runners |
| **OS** | macOS |
| **Measured** | 2026-04 |
| **Last commit** | 2026-07-11 |
| **Platforms** | Any Rust target; WASM and C bindings |
| **Install** | cargo add ferrous-opencc |
| **Links** | [repository](https://github.com/apoint123/ferrous-opencc) · [documentation](https://docs.rs/ferrous-opencc) · [benchmark](https://github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566ebda69a11b546a/README.md) |

## Verdict

The README's 3.2-5.9x conversion speedups compare ferrous-opencc's CI run with OpenCC's 2026-04-16 CI results (long-text s2t 327 ms, s2t x100000 718 ms). OpenCC 1.3.1's own benchmark of 2026-05-09 on the same runner type reports 73.5 ms and 107 ms for those cases, faster than ferrous-opencc's 103 ms and 126 ms, so the conversion advantage no longer holds against current OpenCC. Initialization remains far faster (s2t 785 µs vs 26,775 µs, about 34x, derived from page data) because ferrous-opencc embeds its dictionaries as FSTs.

**Why tier C:** Both sides run mirrored benchmarks on GitHub Actions macos-latest and both suites are public, but the runs are on different VMs at different dates, and the README's baseline numbers predate an OpenCC release that changed them.

## Use it when

- Many short-lived converters or cold starts (serverless, CLI), where initialization dominates
- You want OpenCC conversion without a C++ dependency or WASM

## Skip it when

- Bulk conversion speed is the goal: current OpenCC (1.3.1) converts long texts faster in its own benchmark

## How it is fast

Dictionaries are prebuilt finite-state transducers embedded in the binary, so a converter is ready without parsing dictionary files; conversion uses FST longest-prefix lookups.

## What it costs

- Embedded dictionaries enlarge the binary

## Problems with the evidence

- Cross-run comparison on different CI VMs
- The README's OpenCC numbers predate OpenCC 1.3.1

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> All benchmarks were run on GitHub Actions (`macos-latest`) for a fair, apples-to-apples comparison with the [official OpenCC C++ benchmark]
>
> — [github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566…](https://github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566ebda69a11b546a/README.md)

> | `convert_long_text/s2t`   | 103 ms         | 327 ms     | ~3.2x   |
>
> — [github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566…](https://github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566ebda69a11b546a/README.md)

> | `convert/s2t/100000`      | 126 ms         | 718 ms     | ~5.7x   |
>
> — [github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566…](https://github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566ebda69a11b546a/README.md)

> | `s2t`   | 785 µs         | 26,385 µs  | ~34x    |
>
> — [github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566…](https://github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566ebda69a11b546a/README.md)

> OpenCC C++ results are from the [official OpenCC repository]
>
> — [github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566…](https://github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566ebda69a11b546a/README.md)

> Results from Github CI, commit ID 2f56960 (ver.1.3.1), 2026-05-09, CMake macos-latest:
>
> — [github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4…](https://github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4252/doc/benchmark.md)

> BM_Initialization/s2t/ocd2                                       26775   us      26771   us         27
>
> — [github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4…](https://github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4252/doc/benchmark.md)

> BM_ConvertLongText/s2t/ocd2                                       73.5   ms       72.8   ms         11       25.63 MB/s
>
> — [github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4…](https://github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4252/doc/benchmark.md)

> BM_Convert/s2t/ocd2/100000                                         107   ms        107   ms          7       42.11 MB/s
>
> — [github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4…](https://github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4252/doc/benchmark.md)

> Results from Github CI, commit ID 9e80d5d, 2026-04-16, CMake macos-latest:
>
> — [github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4…](https://github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4252/doc/benchmark.md)

> BM_ConvertLongText/s2t                327 ms          327 ms            2 bytes_per_second=5.45069M/s
>
> — [github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4…](https://github.com/BYVoid/OpenCC/blob/3c518094b40d5fe2a2761b5845b911b7943d4252/doc/benchmark.md)

> Utilizes `FST` (Finite State Transducers) for efficient dictionary lookups
>
> — [github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566…](https://github.com/apoint123/ferrous-opencc/blob/08ee875359071d419157797566ebda69a11b546a/README.md)

</details>
