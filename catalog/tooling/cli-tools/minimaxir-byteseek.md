# byteseek (literal and fuzzy text search with a ripgrep-compatible CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> AI-built literal and fuzzy grep: 1.1x to 7.5x faster than ripgrep on one corpus, literal patterns only.

| | |
|---|---|
| **Beats** | ripgrep 16.0.0 (rg) |
| **Claimed result** | 1.1x to 7.5x faster than rg end to end with about half of its peak memory, on ripgrep's benchsuite searches of its English subtitles corpus (Apple M3 Pro) |
| **Workload** | ripgrep's own benchsuite literal searches on its English subtitles corpus, each run starting a process, reading the file and printing a count of matching lines. |
| **Metric** | end-to-end wall time and peak memory |
| **Hardware** | Apple M3 Pro |
| **OS** | macOS (implied; not stated) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-27 |
| **Platforms** | CLI and Rust library; Python bindings |
| **Install** | cargo install byteseek |
| **Links** | [repository](https://github.com/minimaxir/byteseek) · [documentation](https://docs.rs/byteseek) · [benchmark](https://github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98bff88763/README.md) |

## Verdict

The claim of 1.1x to 7.5x faster than rg end to end rests on ripgrep's benchsuite searches over one corpus (English subtitles) on one Apple M3 Pro, with per-query numbers only in chart images. byteseek handles literal patterns only, so the comparison leaves out regex search, much of what rg is used for, and the author says it has not been fully tested on real-world data and was written mostly by AI models to demonstrate them.

**Why tier D:** First-party; the benchmark code is in the repository, but the per-search timings are only in SVG charts, on one corpus and one laptop, with no toolchain stated.

## Use it when

- Literal or typo-tolerant (fuzzy) searches, or searching JSON/YAML/TOML by path, where ripgrep has no equivalent

## Skip it when

- Regular-expression search: only literal patterns are ripgrep-compatible
- Production use on untrusted or varied data: the author says it is not yet fully tested on real-world data

## How it is fast

Literal-only multi-pattern search, which avoids a regex engine, with lower memory use than rg on the measured searches.

## What it costs

- No regex engine

## Problems with the evidence

- Single corpus, single machine, per-query results only in charts
- Built mostly by Claude Opus 5.5 and Fable 5.2 as a demonstration, per the README
- Version 0.1, published November 2026

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> on ripgrep's own benchmark corpora, the `byteseek` CLI is 1.1x to 7.5x faster than `rg` end to end with about half of its peak memory
>
> — [github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98…](https://github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98bff88763/README.md)

> These results are for ripgrep's own [benchsuite](https://github.com/BurntSushi/ripgrep/tree/master/benchsuite) searches on its English subtitles corpus, comparing the `byteseek` and `rg` (16.0.0) command-line tools end to end on an Apple M3 Pro: each run starts a process, reads the file, and writes a count of matching lines.
>
> — [github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98…](https://github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98bff88763/README.md)

> Any `ripgrep` command that uses literal patterns works unchanged
>
> — [github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98…](https://github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98bff88763/README.md)

> This project is being open-sourced earlier than typical in order to transparently demonstrate the power of Opus 5.5/Fable 5.2 in creating software which is faster than state-of-the-art implementations. It has not been fully tested on robust real-world data...yet.
>
> — [github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98…](https://github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98bff88763/README.md)

> !
>
> — [github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98…](https://github.com/minimaxir/byteseek/blob/069c6c8d84018042e51a420821a5bd98bff88763/BENCHMARKS.md)

</details>
