# unic-langid (Unicode language identifier parsing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Locales and internationalization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Rust parser for Unicode language identifiers; its README's ~50x over ICU4C's Locale comes from one cold C++ timing against a Criterion mean in a 2019 gist.

| | |
|---|---|
| **Beats** | ICU4C 64's icu::Locale constructor (C++, built with gcc 8.3) |
| **Claimed result** | Creating locale objects from a short list of language identifiers: ICU4C icu_64::Locale 68605 ns vs unic-langid 1268 ns (C++ gcc 8.3, Rust 1.34); about 54x (derived from page data) |
| **Workload** | Parsing a list of language identifier strings (en-US, zh-Hans-CN, sr-Cyrl-SR and similar) into locale objects, once per list |
| **Metric** | time per pass over the list (ns) |
| **Hardware** | ThinkPad X1 Carbon gen 5 |
| **OS** | Arch Linux |
| **Toolchain** | gcc 8.3 with ICU 64 for C++; Rust 1.34 with Criterion for Rust (flags not stated) |
| **Measured** | 2019-09 |
| **Last commit** | 2025-05-09 |
| **Platforms** | Any Rust target |
| **Install** | cargo add unic-langid |
| **Links** | [repository](https://github.com/zbraniecki/unic-locale) · [documentation](https://docs.rs/unic-langid) · [benchmark](https://gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc20222a/raw/bfb3254ce129065407f3a9791449bed7b1069134/results.txt) |

## Verdict

The README's "~50 times faster" than ICU Locale rests on one 2019 gist: a C++ loop building icu::Locale from 14 strings took 68605 ns in a single timed run, against 1268 ns for unic-langid's Criterion benchmark (about 54x). One cold, unrepeated C++ timing against a warmed-up Rust mean exaggerates the gap; the direction is plausible but the size is not established.

**Why tier C:** First-party; the C++ code and the raw results are public in a gist with the laptop, OS and compiler versions, but the C++ side is one steady_clock measurement with no warm-up, the Rust side comes from a separate Criterion run, and the identifier lists may not match.

## Use it when

- You parse and compare language identifiers in a Rust app that already depends on unic-langid, such as older Fluent stacks
- You want a dependency-light identifier type without ICU data

## Skip it when

- You are starting fresh: ICU4X's icu_locale, co-designed by the same author, is the maintained successor
- You need likely-subtag data, canonicalization aliases or display names, which need locale data

## How it is fast

Subtags are stored in small fixed-size TinyStr values, so parsing "en-US" validates and copies a few bytes into stack-sized fields with no allocation, while ICU's Locale constructor runs its general-purpose canonicalization over a character buffer.

## What it costs

- No locale data: it parses and canonicalizes casing, but cannot add likely subtags without the separate likelysubtags feature
- Superseded in new code by ICU4X's icu_locale

## Problems with the evidence

- Single unrepeated C++ timing (first calls into ICU may include one-time setup) against a Criterion mean for Rust
- The C++ loop uses 14 identifiers; the current Rust benchmark list has 21, and the 2019 list can't be confirmed to match
- 2019 versions: ICU 64 and Rust 1.34

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> In early tests the performance of parsing a set of language identifiers into a well formed struct, `unic-langid` is [~50 times faster](https://gist.github.com/zbraniecki/016f7bd35fc6e09aede997c5bc20222a) than ICU Locale.
>
> — [github.com/zbraniecki/unic-locale/blob/4f37b35b55ab2354319abe11db6e…](https://github.com/zbraniecki/unic-locale/blob/4f37b35b55ab2354319abe11db6e84fe83abe895/README.md)

> On Thinkpad Carbon X1 gen 5, Arch Linux:
>
> — [gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc202…](https://gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc20222a/raw/bfb3254ce129065407f3a9791449bed7b1069134/results.txt)

> C++ code based on `language_identifier_from_str` benchmark in `unic-langid` crate.
>
> — [gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc202…](https://gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc20222a/raw/bfb3254ce129065407f3a9791449bed7b1069134/results.txt)

> C++ (gcc 8.3.): 68605 ns Rust (Rust 1.34): 1268 ns
>
> — [gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc202…](https://gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc20222a/raw/bfb3254ce129065407f3a9791449bed7b1069134/results.txt)

> icu_64::Locale aLocale = icu_64::Locale(id.c_str());
>
> — [gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc202…](https://gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc20222a/raw/bfb3254ce129065407f3a9791449bed7b1069134/locale.cpp)

> ids.push_back("mk");     ids.push_back("uk"); 		auto start = std::chrono::steady_clock::now();
>
> — [gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc202…](https://gist.githubusercontent.com/zbraniecki/016f7bd35fc6e09aede997c5bc20222a/raw/bfb3254ce129065407f3a9791449bed7b1069134/locale.cpp)

</details>
