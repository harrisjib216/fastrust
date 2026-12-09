# text-transliterate (Unicode to ASCII transliteration)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Locales and internationalization](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `(MIT OR Apache-2.0) AND ISC AND Unicode-3.0` · 🟢 active

> Locale-aware Unicode-to-ASCII transliterator with 1.4-2.5x the throughput of the next fastest crate on Latin, Cyrillic, Han and kana text, but up to 6x slower on Thai.

| | |
|---|---|
| **Beats** | deunicode 1.6.2 and unidecode 0.3.0 (the most-downloaded Rust transliteration crates), AnyAscii 0.3.3, and ICU4C 78.3 (Any-Latin; Latin-ASCII via rust_icu), ICU4X icu_experimental 0.7.0 and glibc 2.43 iconv ASCII//TRANSLIT |
| **Claimed result** | Fastest library on every sample of the main table: 1.4–2.5× the bulk throughput of the next fastest and 1.5–2.4× on short phrases; against AnyAscii 1.9–2.8× and 1.6–3.0×. Bulk Latin 2,132 MB/s vs AnyAscii 1,143, deunicode 338, unidecode 406, ICU4C 2.3, ICU4X 0.16; Bulk Cyrillic 1,531 vs 538, 528, 653; Bulk Han 1,307 vs 584, 760, 959. Slower on rule-read scripts: Bulk Thai 130 vs AnyAscii 805, deunicode 817, unidecode 883; Bulk Devanagari 360 vs 750, 793, 848; Bulk Korean 623 vs 641, 672, 800. That is 6.3x deunicode on Bulk Latin and 6.2x slower than AnyAscii on Bulk Thai (derived from page data). |
| **Workload** | Transliterating fixed text samples per script to ASCII: bulk runs repeat each phrase to about 32 KiB, short runs convert one phrase per call; neutral profile, outputs cross-checked between libraries |
| **Metric** | throughput (decimal MB/s of UTF-8 input, median of nine runs) |
| **Hardware** | AMD Ryzen 9 8945HS, one logical CPU |
| **OS** | Linux |
| **Toolchain** | Rust 1.100.1, release builds at 16-, 32- and 64-byte function alignment |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target; no_std with alloc; MSRV 1.81 |
| **Install** | cargo add text-transliterate |
| **Links** | [repository](https://github.com/DavidBM/text-transliterate-rust) · [documentation](https://docs.rs/text-transliterate) · [benchmark](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md) |

## Verdict

On the README's main samples (English prose, Latin, Cyrillic, Han, kana, mixed) the neutral transliterate function had the highest throughput of seven libraries, 1.4-2.5x the next fastest in bulk and 1.5-2.4x on short phrases, and orders of magnitude ahead of ICU. The same page shows it slower on the scripts it spells by context: Thai at 130 MB/s against 805-883 for the table-driven crates, Devanagari at 360 against 750-848, and Arabic and Korean level or slightly behind, so the lead holds only for scripts converted one character at a time.

**Why tier A:** Public comparison harness (benchmarks/compare, benchmarks/measure.sh) with reproduction commands, CPU, OS and Rust version stated, medians of nine runs over three differently aligned builds; first-party.

## Use it when

- You slugify, search-normalize or compare names over mostly Latin, Cyrillic, Greek, CJK or mixed text and want both speed and spellings such as Gruesse or kyo
- You need stable, platform-independent output (no ICU or glibc locale files) in no_std or panic-free code

## Skip it when

- Most of your text is Thai or Indic and raw throughput matters more than a correct reading: the one-character-at-a-time crates were 2-6x faster there
- You already depend on ICU and need its transliterator IDs and full rule language

## How it is fast

Runs of ASCII are copied to the output in one piece and input that is already ASCII is returned borrowed as a Cow without allocating; other characters are looked up in tables compiled into the crate and written to a sink without per-character allocation. Scripts whose spelling depends on neighbouring characters (Thai, Indic, Korean, Arabic, Hebrew) go through per-script rules instead, which is where it loses.

## What it costs

- Larger binary with all locales and scripts enabled by default; trimming needs Cargo features
- Output is versioned: spellings change only in major releases, and stored text must be reconverted after one

## Problems with the evidence

- First-party numbers; the README itself says differences under about 20% are noise from code alignment
- The libraries do not produce the same output, so throughput compares different amounts of work, especially on Han, Hangul and the Indic scripts
- The English-prose rows are dominated by an ASCII fast path; the README's charts show the five script samples instead
- The ICU4C figures include a UTF-16 round trip on every call through rust_icu

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> The neutral `transliterate` function was the fastest library on every sample. Against the next fastest it delivered **1.4–2.5×** the bulk throughput and **1.5–2.4×** on short phrases. Against AnyAscii, whose table of single characters it starts from, that is 1.9–2.8× and 1.6–3.0×. Values are decimal MB/s of UTF-8 input.
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

> | Sample | text-transliterate | AnyAscii | deunicode | unidecode | glibc iconv | ICU4C | ICU4X |
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

> | Bulk Latin | 2,132 | 1,143 | 338 | 406 | 217 | 2.3 | 0.16 | | Bulk Cyrillic | 1,531 | 538 | 528 | 653 | 79 | 6.6 | 0.23 | | Bulk Han | 1,307 | 584 | 760 | 959 | 102 | 0.22 | 0.02 |
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

> | Sample | text-transliterate | AnyAscii | deunicode | unidecode | ICU4C |
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

> | Bulk Korean | 623 | 641 | 672 | 800 | 1.8 |
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

> | Bulk Devanagari | 360 | 750 | 793 | 848 | 2.5 | | Bulk Thai | 130 | 805 | 817 | 883 | 2.7 |
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

> **Scripts that are read by rules are slower than the others.**
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

> Release builds on one logical CPU of an AMD Ryzen 9 8945HS running Linux, using Rust 1.100.1. Each value is the median of nine runs: three builds, with functions aligned to 16, 32, and 64 bytes, and three runs of each.
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

> Read a difference of less than about 20% as noise.
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

> Compared versions: deunicode 1.6.2, unidecode 0.3.0, AnyAscii 0.3.3, ICU4X `icu_experimental` 0.7.0, ICU4C 78.3 with `rust_icu` 5.8.0, and glibc 2.43.
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

> A run of ASCII that goes on for long enough is copied to the output in one piece, which puts that row far ahead of the others.
>
> — [github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc125…](https://github.com/DavidBM/text-transliterate-rust/blob/42acbca1806e2ebc1259f28cb26c353015f1a996/README.md)

</details>
