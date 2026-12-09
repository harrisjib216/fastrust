# hypher (Typst's hyphenation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Typst's hyphenator with patterns compiled into finite automata: about 2x faster per word than the hyphenation crate on an M1, with no pattern-loading step.

| | |
|---|---|
| **Beats** | The hyphenation crate 0.8 with embedded patterns (Standard::from_embedded), the established Rust implementation of TeX/Liang hyphenation |
| **Claimed result** | Apple M1: hyphenating extensive (English) 356ns vs 698ns for hyphenation; διαμερίσματα (Greek) 503ns vs 1121ns; loading the English patterns 0us vs 151us, Greek 0us vs 0.826us. About 2.0x faster on English and 2.2x on Greek (derived from page data) |
| **Workload** | Hyphenating one English word (extensive) and one Greek word (διαμερίσματα) and draining the break iterator; separately, loading each language's patterns from the binary with hyphenation::Standard::from_embedded. |
| **Metric** | time per call (criterion) |
| **Hardware** | Apple M1 |
| **Measured** | 2022-03-06 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Any Rust target; no_std, no dependencies, no unsafe code |
| **Install** | cargo add hypher |
| **Links** | [repository](https://github.com/typst/hypher) · [documentation](https://docs.rs/hypher) · [benchmark](https://github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae77/README.md) |

## Verdict

In its author's 2022 criterion run on an Apple M1, hypher hyphenated an English and a Greek word about twice as fast as the hyphenation crate (356 vs 698 ns, 503 vs 1121 ns) and needs no load step, where hyphenation took 151 µs to load its English patterns. The run covers only two words, but the baseline has had no release since 2021, so the comparison is not stale on that side.

**Why tier C:** First-party; the criterion benchmark is in the repository and the CPU is named, but no toolchain, OS or hypher version is given, and only two words are measured.

## Use it when

- Hyphenating text for layout (typesetting, terminal or GUI text wrapping) where start-up time or allocations matter
- no_std or WebAssembly targets that want hyphenation patterns embedded without a loading step

## Skip it when

- You need to load hyphenation dictionaries at runtime or use a language whose patterns hypher doesn't ship: the hyphenation crate loads dictionary files at runtime
- Hyphenation is a negligible part of your workload: the per-word difference is a few hundred nanoseconds

## How it is fast

At build time the Liang hyphenation patterns of each language are compiled into a compact finite automaton embedded in the binary, and hyphenation walks that automaton directly over the embedded bytes, so there is nothing to deserialize at start-up and nothing allocated unless a word is longer than 41 bytes. The hyphenation crate deserializes its embedded pattern tries into memory before first use.

## What it costs

- Only patterns available under permissive licences are included, so some languages are missing
- Patterns are fixed at build time; every enabled language adds its automaton to the binary

## Problems with the evidence

- Only two words are measured, once each, in a 2022 run; no rerun against later hypher releases has been published
- The loading comparison is structural: hypher has no load step to time, and hyphenation's load is a one-off cost per language
- No OS, rustc version or build flags are given

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> | Hyphenating `extensive` (english)  | **356ns** |           698ns | | Hyphenating `διαμερίσματα` (greek) | **503ns** |          1121ns | | Loading the english patterns       |   **0us** |           151us | | Loading the greek patterns         |   **0us** |         0.826us |
>
> — [github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae…](https://github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae77/README.md)

> Benchmarks were executed on ARM, Apple M1.
>
> — [github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae…](https://github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae77/README.md)

> Zero load time: Hyphenation automata operate directly over the embedded   binary data with no up-front decoding.
>
> — [github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae…](https://github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae77/README.md)

> No allocations unless when hyphenating very long words (> 41 bytes).
>
> — [github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae…](https://github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae77/README.md)

> However, _hypher_ includes only patterns that are available under permissive licenses.
>
> — [github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae…](https://github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae77/README.md)

> hyphenation = { version = "0.8", features = ["embed_all"] }
>
> — [github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae…](https://github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae77/bench/Cargo.toml)

> hyphenation::Standard::from_embedded(black_box(hyphenation::Language::EnglishUS))
>
> — [github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae…](https://github.com/typst/hypher/blob/181f0a97bdb938b42f5557cf48cd57a38d24ae77/bench/bench.rs)

</details>
