# nlprule (LanguageTool rules in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0 (rule binaries LGPL-2.1)` · 🔴 abandoned

> Rust re-implementation of LanguageTool's rule engine; claimed 1.7-2.8x faster than LanguageTool 5.2 while running only 85-90% of its grammar rules, and unmaintained since 2022.

| | |
|---|---|
| **Beats** | LanguageTool 5.2 (Java) |
| **Claimed result** | Relative time with nlprule = 1: LanguageTool 1.7 - 2.0 (English, 3725 rules, ~ 85% coverage) and 2.4 - 2.8 (German, 2970 rules, ~ 90% coverage) |
| **Workload** | Grammar and disambiguation rule checking of text, English and German |
| **Metric** | Relative wall time |
| **Last commit** | 2022-02-04 |
| **Platforms** | Any Rust target; Python bindings |
| **Install** | cargo add nlprule, or pip install nlprule |
| **Links** | [repository](https://github.com/bminixhofer/nlprule) · [documentation](https://docs.rs/nlprule) · [benchmark](https://github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724b7e97e13c/README.md) |

## Verdict

The README puts LanguageTool at 1.7-2.0x nlprule's time for English and 2.4-2.8x for German. nlprule only runs about 85% of English and 90% of German grammar rules, so part of the gap is doing less work. The details are in a GitHub issue that is not linked to any harness in the repository. The project has had no commit since February 2022 and is pinned to LanguageTool 5.2 from 2021, while LanguageTool has moved on several major versions.

**Why tier C:** The project's relative timings are first-party without hardware or harness, but an independent hyperfine comparison of an nlprule-based server against the Java LanguageTool server on a full English novel found a similar 1.9x gap; that run timed a whole server (nlprule plus a spell checker) that reported different matches from LanguageTool, not the rule engine alone.

## Use it when

- Embedded, offline grammar checking in a Rust or Python tool without a JVM
- LanguageTool 5.2 rule coverage is enough

## Skip it when

- You need current LanguageTool rules, languages or fixes
- You need the full rule set

## How it is fast

Compiles LanguageTool's XML rules into Rust data structures with precompiled regexes and runs them in-process, without a JVM.

## What it costs

- Rule binaries are LGPL-licensed
- Large binary rule files to ship

## Problems with the evidence

- Runs only about 85% (English) and 90% (German) of grammar rules
- Pinned to LanguageTool 5.2; no commits since 2022
- No hardware or harness for the timing
- An independent end-to-end comparison by cpg314 (ltapiserv-rs README, undated, nlprule 0.6.4 plus symspell for spelling behind an HTTP server, against the erikvl87/languagetool Java Docker image, hyperfine 10 runs, hardware not stated; the author builds on nlprule rather than competing with it) checked War of the Worlds (62k words) in 16.0 s against 30.6 s for the Java server, 1.91x, while reporting 1490 matches against 1045, so the two servers did not produce the same output.

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-10</summary>

> | English | 843 (100%)                                    | 3725 (~ 85%)      | 5.2        | 1            | 1.7 - 2.0         | | German  | 486 (100%)                                    | 2970 (~ 90%)      | 5.2        | 1            | 2.4 - 2.8         |
>
> — [github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724…](https://github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724b7e97e13c/README.md)

> See the [benchmark issue](https://github.com/bminixhofer/nlprule/issues/6) for details.
>
> — [github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724…](https://github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724b7e97e13c/README.md)

> The nlprule binaries (`*.bin`) are derived from LanguageTool v5.2 and licensed under the LGPLv2.1 license.
>
> — [github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724…](https://github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724b7e97e13c/README.md)

> Running [H.G. Wells' War of the Worlds](https://en.wikipedia.org/wiki/The_War_of_the_Worlds) (~6k lines and 62k words) through the two servers, using [hyperfine](https://github.com/sharkdp/hyperfine) and [httpie](https://httpie.io/docs/cli), we get:
>
> — [raw.githubusercontent.com/cpg314/ltapiserv-rs/82653f9babc31f4a51c5b…](https://raw.githubusercontent.com/cpg314/ltapiserv-rs/82653f9babc31f4a51c5bcbc5c56cc5d3da5b641/README.md)

> | `ltapiserv-rs` | 16.002 ± 0.629 |  15.566 |  17.745 |        1.00 | | `java`         | 30.594 ± 2.372 |  29.569 |  37.296 | 1.91 ± 0.17 |
>
> — [raw.githubusercontent.com/cpg314/ltapiserv-rs/82653f9babc31f4a51c5b…](https://raw.githubusercontent.com/cpg314/ltapiserv-rs/82653f9babc31f4a51c5bcbc5c56cc5d3da5b641/README.md)

> The additional false positives in `ltapiserv-rs` seem to come mostly from the spell-checking.
>
> — [raw.githubusercontent.com/cpg314/ltapiserv-rs/82653f9babc31f4a51c5b…](https://raw.githubusercontent.com/cpg314/ltapiserv-rs/82653f9babc31f4a51c5bcbc5c56cc5d3da5b641/README.md)

> nlprule = "0.6.4"
>
> — [raw.githubusercontent.com/cpg314/ltapiserv-rs/82653f9babc31f4a51c5b…](https://raw.githubusercontent.com/cpg314/ltapiserv-rs/82653f9babc31f4a51c5bcbc5c56cc5d3da5b641/Cargo.toml)

</details>
