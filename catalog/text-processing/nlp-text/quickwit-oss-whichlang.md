# Whichlang (16-language detector)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Quickwit's tiny logistic-regression language detector: about 5x CLD2 and 8x to 10x Whatlang in throughput, for 16 languages only.

| | |
|---|---|
| **Beats** | CLD2 through the cld2 crate 1.0.2, and whatlang 0.18.0, the usual pure-Rust detector (restricted to the same 16 languages) |
| **Claimed result** | Lingua's benchmark, 2,000 sentences in 16 languages, iMac 3.6 GHz 8-core Core i9: Whichlang 4.47 ms single thread and 651.89 µs multi-threaded, CLD 2 23.92 ms and 4.81 ms, Whatlang (common languages) 36.24 ms and 4.67 ms. Lingua's accuracy reporter (3000 texts for each of 75 languages): Whichlang 0.28 sec, CLD 2 1.70 sec, Whatlang 7.84 sec. Whichlang's README: whatlang/short 16.62 µs vs whichlang/short 0.26 µs, whatlang/long 62.00 µs vs 5.21 µs, 105.69 and 112.31 MiB/s, about 10x faster. Against CLD2 5.4x single-threaded, 7.4x multi-threaded and 6.1x in the accuracy reporter; against Whatlang 8.1x single-threaded, 64x on a short string and 11.9x on a long one (derived from page data) |
| **Workload** | Detecting the language of sentences: 16 sentences, one per common language, repeated 125 times in Lingua's criterion benchmark (single thread and rayon); Lingua's accuracy-report test sets of single words, word pairs and sentences in 75 languages; a 29-byte English string and a 600-byte paragraph in Whichlang's own benchmark. |
| **Metric** | time to classify the whole set (criterion), wall time for the accuracy reports, µs and MiB/s per string in Whichlang's README |
| **Hardware** | iMac, 3.6 GHz 8-core Intel Core i9, 40 GB RAM (Lingua's runs); not stated for Whichlang's README |
| **OS** | macOS (iMac) |
| **Measured** | 2026-03-03 |
| **Last commit** | 2026-03-30 |
| **Platforms** | Any Rust target; no dependencies |
| **Install** | cargo add whichlang |
| **Links** | [repository](https://github.com/quickwit-oss/whichlang) · [documentation](https://docs.rs/whichlang) · [benchmark](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md) |

## Verdict

Its README claims about 10x Whatlang's speed. Lingua's author, who maintains a competing detector, measured it in March 2026 as the fastest of four: 5.4x CLD2 and 8.1x Whatlang single-threaded on 2,000 sentences, and 6x CLD2 over Lingua's full accuracy test set. The speed comes with a hard limit of 16 supported languages.

**Why tier B:** The cross-library numbers come from the lingua-rs benchmarks, written by a competing library's author, with public criterion code and a stated machine but no rustc version. Whichlang's own comparison with Whatlang is first-party and states no hardware.

## Use it when

- High-throughput pipelines such as log or document indexing that only need to route text among the 16 supported languages
- You want a dependency-free detector with no model files to load

## Skip it when

- Your text may be in any of the dozens of languages outside its 16: it will always answer with one of its own
- Short inputs where accuracy matters more than speed: Lingua's plots show it behind Lingua on the common 16 languages

## How it is fast

A single multiclass logistic regression over hashed features (letter 2-, 3- and 4-grams on ASCII, codepoint/128 buckets and a projection of codepoints by class) folded into a 4,096-slot vector, with the weights compiled into the binary. Detection is one pass over the text with a few multiply-adds per feature and no allocation, where n-gram profile detectors look up and score many models.

## What it costs

- Fixed set of 16 languages; adding one means retraining the model in the bundled Python notebook
- No confidence or reliability score comparable to Whatlang's is_reliable

## Problems with the evidence

- Whichlang supports only 16 languages, so in Lingua's 75-language accuracy reporter it classifies every text among far fewer candidates than CLD2 or Whatlang, which flatters its time
- Whichlang's own Whatlang comparison dates from May 2023 and does not state hardware or versions
- Lingua's README warns that its 75-language box plot gives 'the impression that Whichlang is the most accurate classifier, but it is not'

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> The benchmarks measure the processing time for classifying 2,000 sentences available  in the common 16 languages that are supported by each language detector. The results  below have been produced on an iMac 3.6 Ghz 8-Core Intel Core i9 with 40 GB RAM. Whichlang has the shortest processing time, Lingua the longest.
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> | Whichlang                                     |       4.47 ms |        651.89 µs | | CLD 2                                         |      23.92 ms |          4.81 ms | | Whatlang (common languages)                   |      36.24 ms |          4.67 ms |
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> The accuracy reporter script measures the time each language detector needs to classify 3000 input texts for each of the supported 75 languages.
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> | Whichlang                                   |  0.28 sec | | CLD 2                                       |  1.70 sec | | Whatlang                                    |  7.84 sec |
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> the first box plot creates the impression that Whichlang is the most accurate classifier, but it is not. Whichlang supports only 16 languages whereas Lingua supports 75 languages.
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> cld2 = { version = "1.0.2", optional = true }
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/Cargo.toml)

> whatlang = { version = "0.18.0", optional = true }
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/Cargo.toml)

> let sentences = SENTENCES.repeat(125);
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/benches/benchmark.rs)

> Overall, Whichlang is about 10x faster and slightly more accurate than Whatlang.
>
> — [github.com/quickwit-oss/whichlang/blob/6c1c8b63ea61720306a19bee1bb5…](https://github.com/quickwit-oss/whichlang/blob/6c1c8b63ea61720306a19bee1bb555ec4646b635/README.md)

> | whatlang/short            | 16.62                | 1.66               |  | whatlang/long             | 62.00                | 9.42               |  | whichlang/short           | 0.26                 | 105.69             |  | whichlang/long            | 5.21                 | 112.31             |
>
> — [github.com/quickwit-oss/whichlang/blob/6c1c8b63ea61720306a19bee1bb5…](https://github.com/quickwit-oss/whichlang/blob/6c1c8b63ea61720306a19bee1bb555ec4646b635/README.md)

> We use the hashing trick and project these features over a space of size `4_096`.
>
> — [github.com/quickwit-oss/whichlang/blob/6c1c8b63ea61720306a19bee1bb5…](https://github.com/quickwit-oss/whichlang/blob/6c1c8b63ea61720306a19bee1bb555ec4646b635/README.md)

> Unfortunately, we have found it too slow (processing at about 10MB/s) for our use case.
>
> — [quickwit.io/blog/whichlang-language-detection-library](https://quickwit.io/blog/whichlang-language-detection-library)

</details>
