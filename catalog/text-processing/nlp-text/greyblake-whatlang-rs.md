# Whatlang (trigram language detection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust trigram language detector billed as performance-focused; the only published comparisons have it slower than CLD2 and far slower than Whichlang.

| | |
|---|---|
| **Beats** | CLD2 (C++) through the cld2 crate 1.0.2, which Whatlang's README sets itself against |
| **Claimed result** | Lingua's benchmark (current README), 2,000 sentences, iMac 3.6 GHz 8-core Core i9, single thread / multiple threads: CLD 2 23.92 ms / 4.81 ms, Whatlang (common languages) 36.24 ms / 4.67 ms, Whatlang (all languages) 89.11 ms / 10.68 ms. Accuracy reporter over 75 languages: CLD 2 1.70 sec, Whatlang 7.84 sec. The earlier version of the same table: CLD 2 9.31 ms, Whatlang (common languages) 47.41 ms single-threaded. Whichlang's README: whatlang/short 16.62 µs and whatlang/long 62.00 µs against 0.26 µs and 5.21 µs. Whatlang is 1.5x (common languages) to 3.7x (all languages) slower than CLD2 single-threaded, 0.97x of CLD2's time multi-threaded on the common set, and 4.6x slower in the accuracy reporter (derived from page data) |
| **Workload** | Detecting the language of 16 sentences repeated 125 times, single thread and rayon, with Whatlang either restricted to the 16 common languages by an allowlist or using all of its languages; Lingua's accuracy-report sets of single words, word pairs and sentences in 75 languages; Whichlang's 29-byte and 600-byte English strings. |
| **Metric** | time to classify the set (criterion); total wall time of the accuracy reports; µs per string |
| **Hardware** | iMac, 3.6 GHz 8-core Intel Core i9, 40 GB RAM (Lingua's runs) |
| **OS** | macOS (iMac) |
| **Measured** | 2026-03-03 |
| **Last commit** | 2025-12-24 |
| **Platforms** | Any Rust target (edition 2024); C, Python, Ruby and Elixir bindings by others |
| **Install** | cargo add whatlang |
| **Links** | [repository](https://github.com/greyblake/whatlang-rs) · [documentation](https://docs.rs/whatlang) · [benchmark](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md) |

## Verdict

Whatlang bills itself as performance-focused and compares itself with CLD2 and CLD3, but publishes no timings. The only head-to-head with CLD2, in lingua-rs's benchmarks, has it 1.5x slower single-threaded on the 16 common languages, 3.7x slower when allowed all its languages, level only with both multi-threaded on the common set, and 4.6x slower over Lingua's 75-language test set. Whichlang's README puts it 12x to 64x behind Whichlang.

**Why tier B:** Measured by the authors of two competing detectors (Lingua and Whichlang), with public criterion code and, for Lingua's runs, a stated machine; no rustc version.

## Skip it when

- Throughput is the goal: CLD2, or Whichlang for its 16 languages, was faster in every published single-threaded comparison
- Short inputs: Whatlang's own documentation says the trigram approach may give false results under 200 to 300 letters, and Whichlang's accuracy table has it at 78.74% on texts of 20 characters or fewer

## How it is fast

Whatlang first finds the dominant script, which settles languages such as Korean or Greek outright, and for scripts shared by several languages its default combined method mixes an alphabet-based score with a trigram-profile score in the Cavnar and Trenkle style, with no model files to load. That is cheap per text, but CLD2's quadgram tables and Whichlang's single hashed linear model both come out faster in the published runs.

## What it costs

- No native code or model files: a pure-Rust dependency with an MIT licence, which is the main reason to choose it over CLD2 bindings
- Supports about 70 languages, fewer than CLD2's 83

## Problems with the evidence

- Whatlang itself publishes no numbers; every figure here comes from competing projects
- In the March 2026 multi-threaded run on the common 16 languages Whatlang and CLD2 are level (4.67 ms vs 4.81 ms)
- The run-to-run variation of Lingua's table is large: between the two versions CLD2's single-thread time went from 9.31 to 23.92 ms and Whatlang's from 47.41 to 36.24 ms
- Whichlang's Whatlang comparison dates from May 2023 and does not state hardware or versions

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Natural language detection for Rust with focus on simplicity and performance.
>
> — [github.com/greyblake/whatlang-rs/blob/7ddb6bbd158a27844378dd6df0f33…](https://github.com/greyblake/whatlang-rs/blob/7ddb6bbd158a27844378dd6df0f33f473cd3d731/README.md)

> |                           | Whatlang   | CLD2        | CLD3           |
>
> — [github.com/greyblake/whatlang-rs/blob/7ddb6bbd158a27844378dd6df0f33…](https://github.com/greyblake/whatlang-rs/blob/7ddb6bbd158a27844378dd6df0f33f473cd3d731/README.md)

> | Languages                 | 70         | 83          | 107            |
>
> — [github.com/greyblake/whatlang-rs/blob/7ddb6bbd158a27844378dd6df0f33…](https://github.com/greyblake/whatlang-rs/blob/7ddb6bbd158a27844378dd6df0f33f473cd3d731/README.md)

> Advantages: Simple Fast Memory and CPU efficient
>
> — [greyblake.com/blog/introduction-to-rust-whatlang-library-and-natura…](https://www.greyblake.com/blog/introduction-to-rust-whatlang-library-and-natural-language-identification-algorithms/)

> May provide falsy results for short texts (smaller than 200-300 letters).
>
> — [greyblake.com/blog/introduction-to-rust-whatlang-library-and-natura…](https://www.greyblake.com/blog/introduction-to-rust-whatlang-library-and-natural-language-identification-algorithms/)

> The benchmarks measure the processing time for classifying 2,000 sentences available  in the common 16 languages that are supported by each language detector.
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> The accuracy reporter script measures the time each language detector needs to classify 3000 input texts for each of the supported 75 languages.
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> The results  below have been produced on an iMac 3.6 Ghz 8-Core Intel Core i9 with 40 GB RAM.
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> | CLD 2                                         |      23.92 ms |          4.81 ms | | Whatlang (common languages)                   |      36.24 ms |          4.67 ms | | Whatlang (all languages)                      |      89.11 ms |         10.68 ms |
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> | CLD 2                                       |  1.70 sec | | Whatlang                                    |  7.84 sec |
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> whatlang = { version = "0.18.0", optional = true }
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/Cargo.toml)

> let common_languages_detector = Detector::with_allowlist(vec![
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/benches/benchmark.rs)

> | CLD 2                                         |       9.31 ms |          1.32 ms | | Whatlang (common languages)                   |      47.41 ms |          5.79 ms |
>
> — [github.com/pemistahl/lingua-rs/blob/7661624d09f394736920c5ef74fe7b6…](https://github.com/pemistahl/lingua-rs/blob/7661624d09f394736920c5ef74fe7b6ac403ea35/README.md)

> | whatlang/short            | 16.62                | 1.66               |  | whatlang/long             | 62.00                | 9.42               |  | whichlang/short           | 0.26                 | 105.69             |  | whichlang/long            | 5.21                 | 112.31             |
>
> — [github.com/quickwit-oss/whichlang/blob/6c1c8b63ea61720306a19bee1bb5…](https://github.com/quickwit-oss/whichlang/blob/6c1c8b63ea61720306a19bee1bb555ec4646b635/README.md)

> | AVG        | 91.69% | 78.74%  | 92.04% | 97.37% | 98.61%  |
>
> — [github.com/quickwit-oss/whichlang/blob/6c1c8b63ea61720306a19bee1bb5…](https://github.com/quickwit-oss/whichlang/blob/6c1c8b63ea61720306a19bee1bb555ec4646b635/README.md)

</details>
