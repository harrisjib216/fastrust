# fast2s (Traditional to Simplified Chinese conversion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Character-table Traditional-to-Simplified converter, 32x faster than OpenCC on its benchmark file but without OpenCC's phrase-level conversion.

| | |
|---|---|
| **Beats** | OpenCC through opencc-rust (T2S config), with simplet2s-rs and character_converter alongside |
| **Claimed result** | Convert and return a new string: zht fast2s 188us, simplet2s-rs 729us, opencc-rust 5.98ms, character_converter 1.23s; zhc 169us, 941us, 6.89ms, 2.87s; en 69us, 3.31ms, 13.99ms, 26.11s. In-place replace: zht 121us, zhc 139us, en 78us. fast2s over opencc-rust is 32x (zht), 41x (zhc) and 203x (en) (derived from page data). |
| **Workload** | Convert three bundled files with criterion: math_zht.txt (Traditional Chinese, 19 KB), math_zhc.txt (already Simplified, 23 KB) and math_en.txt (English, 40 KB) |
| **Metric** | time per document |
| **Toolchain** | rust 1.56.1; criterion 0.3; opencc-rust 1 linking the system OpenCC (version not stated) |
| **Measured** | 2021-11 |
| **Last commit** | 2022-06-06 |
| **Platforms** | Any Rust target |
| **Install** | cargo add fast2s |
| **Links** | [repository](https://github.com/tyrchen/fast2s) · [documentation](https://docs.rs/fast2s) · [benchmark](https://github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c4573/README.md) |

## Verdict

The speed numbers are large (188 µs vs 5.98 ms for opencc-rust on the Traditional Chinese file, 32x, and 3.9x ahead of simplet2s; derived from page data), but fast2s does much less work: it maps one character to one character through a 2,734-entry table plus about a dozen hand-written two-character exceptions, while OpenCC segments text against phrase dictionaries. No conversion accuracy was compared, so the figures are not a like-for-like replacement for OpenCC.

**Why tier C:** First-party criterion benchmark with code and input files in the repository and rustc 1.56.1 stated, but no hardware or OpenCC version, and the author warns not to trust the numbers directly. Measured in November 2021.

## Use it when

- Bulk normalising Traditional Chinese to Simplified for search or indexing, where occasional wrong character choices are acceptable
- Mostly non-Chinese text, which it passes through almost for free (69 µs for the English file)

## Skip it when

- Output is read by people: OpenCC's phrase dictionaries handle one-to-many characters that a character table plus a dozen exceptions does not
- You need Simplified to Traditional or regional variants (Taiwan, Hong Kong); fast2s only converts T to S

## How it is fast

A build script turns a 2,734-line character table into a bincode blob that is loaded once into a hashbrown HashMap<char, char>. Conversion walks the string one char at a time, looks up only 3-byte UTF-8 characters, and consults small hash maps for a handful of characters whose conversion depends on the previous or next character. replace() overwrites the String's bytes in place.

## What it costs

- Speed comes from doing one-to-one character mapping rather than dictionary segmentation

## Problems with the evidence

- No accuracy comparison against OpenCC or simplet2s-rs was published
- Numbers are from 2021 with rust 1.56.1; the crate has not changed since 2022
- The crate description says it is built with FST, but the code uses a hashbrown HashMap
- character_converter was run with a smaller sample size because it took seconds per call

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> | tests | fast2s | simplet2s-rs | opencc-rust | character_conver | | ----- | ------ | ------------ | ----------- | ---------------- | | zht   | 188us  | 729us        | 5.98ms      | 1.23s            | | zhc   | 169us  | 941us        | 6.89ms      | 2.87s            | | en    | 69us   | 3.31ms       | 13.99ms     | 26.11s           |
>
> — [github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c…](https://github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c4573/README.md)

> | zht   | 121us  | N/A          | N/A         | N/A              | | zhc   | 139us  | N/A          | N/A         | N/A              | | en    | 78us   | N/A          | N/A         | N/A              |
>
> — [github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c…](https://github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c4573/README.md)

> 1. benchmark is done with rust 1.56.1. 2. zht means load "math_zht.txt" and translate, zhc means load "math_zhc.txt" (all Simplified Chinese) and translate, en means load "math_en.txt" (all English) and translate.
>
> — [github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c…](https://github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c4573/README.md)

> Please do not trust the benchmark result directly, you shall run it in your local environment.
>
> — [github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c…](https://github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c4573/README.md)

> static ref MAP: HashMap<char, char> = {
>
> — [github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c…](https://github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c4573/src/special.rs)

> let opencc = opencc_rust::OpenCC::new(opencc_rust::DefaultConfig::T2S).unwrap();
>
> — [github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c…](https://github.com/tyrchen/fast2s/blob/0940d611d6cbf4fd79f096f8b681ef271e1c4573/benches/simple/benches/simple.rs)

</details>
