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

**Why tier C:** First-party relative timings without hardware, versions beyond LT 5.2, or a harness in the repository.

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

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> | English | 843 (100%)                                    | 3725 (~ 85%)      | 5.2        | 1            | 1.7 - 2.0         | | German  | 486 (100%)                                    | 2970 (~ 90%)      | 5.2        | 1            | 2.4 - 2.8         |
>
> — [github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724…](https://github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724b7e97e13c/README.md)

> See the [benchmark issue](https://github.com/bminixhofer/nlprule/issues/6) for details.
>
> — [github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724…](https://github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724b7e97e13c/README.md)

> The nlprule binaries (`*.bin`) are derived from LanguageTool v5.2 and licensed under the LGPLv2.1 license.
>
> — [github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724…](https://github.com/bminixhofer/nlprule/blob/ebb54617ea5f3378c0dc63486631724b7e97e13c/README.md)

</details>
