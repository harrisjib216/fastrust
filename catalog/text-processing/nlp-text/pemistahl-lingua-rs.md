# Lingua (accuracy-focused language detection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Language detector built for accuracy on short text; its own benchmarks put it 21x to 131x slower than CLD2 single-threaded, and faster only than pure-Python detectors.

| | |
|---|---|
| **Beats** | CLD2 through the cld2 crate 1.0.2; for the Python package, the pure-Python detectors Langdetect, Langid and Simplemma and the C/C++ CLD 2 and CLD 3 bindings |
| **Claimed result** | Rust README, 2,000 sentences in 16 languages, iMac 3.6 GHz 8-core Core i9, single thread / multiple threads: CLD 2 23.92 ms / 4.81 ms; Lingua low accuracy, common languages 492.50 ms / 62.01 ms; high accuracy, common languages 640.30 ms / 109.43 ms; low accuracy, all languages 2.0448 s / 229.23 ms; high accuracy, all languages 3.1243 s / 407.69 ms. Accuracy reporter: CLD 2 1.70 sec, Lingua multi-threaded 11.81 sec (low) and 21.13 sec (high). Python README: CLD 2 8.65 sec, CLD 3 16.77 sec, Simplemma 2 min 36.44 sec, Langid 3 min 50.40 sec, Langdetect 10 min 43.96 sec. Lingua is 21x to 131x slower than CLD2 single-threaded, 13x to 85x multi-threaded and 6.9x to 12.4x in the accuracy reporter; 13x faster than Simplemma and 54x faster than Langdetect in the Python table (derived from page data) |
| **Workload** | Detecting the language of 16 sentences repeated 125 times (criterion, single thread and rayon), with Lingua restricted to the 16 languages every detector supports or using all 75; the accuracy reporter classifies 3,000 texts (1,000 single words, 1,000 word pairs, 1,000 sentences) for each of 75 languages. |
| **Metric** | time to classify the set (criterion); total wall time of the accuracy reports |
| **Hardware** | iMac, 3.6 GHz 8-core Intel Core i9, 40 GB RAM |
| **OS** | macOS (iMac) |
| **Measured** | 2026-03-03 |
| **Last commit** | 2026-11-05 |
| **Platforms** | Any Rust target with std (edition 2024); WebAssembly and a Python extension module (PyPI lingua-language-detector) built from the same code |
| **Install** | cargo add lingua |
| **Links** | [repository](https://github.com/pemistahl/lingua-rs) · [documentation](https://docs.rs/lingua) · [benchmark](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md) |

## Verdict

Lingua's selling point is accuracy on short text, and its README says that comes 'at the cost of being noticeably slower than other language detectors'. Its own tables show how much: single-threaded it is 21x (low accuracy, 16 languages) to 131x (high accuracy, 75 languages) slower than CLD2, and even multi-threaded it takes 11.81 sec where CLD2 takes 1.70. The Python README's 'one of the fastest' holds only against the pure-Python detectors in its own table, which it beats 13x to 54x; in an independent 2026 run py3langid was 16x to 22x faster than Lingua, and Langdetect was faster on paragraphs.

**Why tier C:** First-party tables with public criterion and accuracy-report code and a stated machine, but no rustc version; the Python and Rust READMEs show different CLD2 times for the same Lingua times, and the run behind each row isn't documented.

## Use it when

- Accuracy on short text (single words, word pairs, short messages) matters more than throughput
- From Python, replacing langdetect or langid, which it beats on both speed and accuracy in its own comparison

## Skip it when

- Throughput matters and inputs are sentences or longer: CLD2, or Whichlang for its 16 languages, is an order of magnitude faster
- You cannot restrict the candidate languages: the all-languages high-accuracy mode is the slowest configuration by far

## How it is fast

It isn't fast against CLD2, by design: Lingua scores n-grams of length 1 to 5 against models for each candidate language, after a rule-based pass that rules out languages by alphabet and unique characters. Its speed comes from that filtering, from models stored as finite-state transducers, from restricting the candidate languages, from a low-accuracy mode that loads only a small subset of the language models, and from multi-threaded batch detection. The Python package is this Rust code compiled with PyO3, which is why it beats pure-Python detectors.

## What it costs

- Speed and memory are traded for accuracy: n-gram models up to length 5 for 75 languages
- Loading every language model takes noticeable time and memory; preloading or restricting languages is left to the user

## Problems with the evidence

- The same Lingua times (11.81 and 21.13 sec) appear in the Python README of November 2023 next to a CLD 2 time of 8.65 sec, and in the Rust README of March 2026 next to 1.70 sec; before March 2026 the Rust README gave Lingua 4.33 and 9.84 sec and CLD 2 1.67 sec
- The March 2026 update slowed every Lingua row of the criterion table (low accuracy, common languages from 170.82 ms to 492.50 ms) while the CLD 2 row also changed (9.31 ms to 23.92 ms), so the run-to-run conditions are unclear
- No rustc version or OS details; first-party numbers
- An independent April 2026 run by the author of the competing papagan detector (Apple Silicon, 8 cores, median of 7) timed the Python lingua-language-detector with all languages at 3,700 ms on 35k tokens of Tatoeba sentences and 2,676 ms on 87k tokens of news paragraphs, against 224 and 121 ms for py3langid and 6,959 and 1,349 ms for langdetect: 16x and 22x slower than py3langid, 1.9x faster than langdetect on sentences and 2.0x slower on paragraphs (ratios derived from page data).

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> The results  below have been produced on an iMac 3.6 Ghz 8-Core Intel Core i9 with 40 GB RAM. Whichlang has the shortest processing time, Lingua the longest.
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> The benchmarks measure the processing time for classifying 2,000 sentences available  in the common 16 languages that are supported by each language detector.
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> | CLD 2                                         |      23.92 ms |          4.81 ms |
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> | Lingua (low accuracy mode, common languages)  |     492.50 ms |         62.01 ms | | Lingua (high accuracy mode, common languages) |     640.30 ms |        109.43 ms | | Lingua (low accuracy mode, all languages)     |     2.0448  s |        229.23 ms | | Lingua (high accuracy mode, all languages)    |     3.1243  s |        407.69 ms |
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> | CLD 2                                       |  1.70 sec |
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> | Lingua (low accuracy mode, multi-threaded)  | 11.81 sec | | Lingua (high accuracy mode, multi-threaded) | 21.13 sec |
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> This is why *Lingua* makes use of n-grams of sizes 1 up to 5 which results in much more accurate prediction of the correct language.
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> This is because the models are stored as finite-state transducers (FSTs).
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> *Lingua's* high detection accuracy comes at the cost of being noticeably slower than other language detectors.
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> you can enable a *low accuracy mode* that loads only a small subset of the language models into memory
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/README.md)

> Lingua in [multi-threaded mode](https://github.com/pemistahl/lingua-py#117-single-threaded-versus-multi-threaded-language-detection) is one of the fastest algorithms in this comparison.
>
> — [github.com/pemistahl/lingua-py/blob/754ce21122c083a7200763015fdaf7c…](https://github.com/pemistahl/lingua-py/blob/754ce21122c083a7200763015fdaf7cda8d85453/README.md)

> | CLD 2                                       |         8.65 sec | | CLD 3                                       |        16.77 sec | | Lingua (low accuracy mode, multi-threaded)  |        11.81 sec | | Lingua (high accuracy mode, multi-threaded) |        21.13 sec | | Simplemma                                   |  2 min 36.44 sec | | Langid                                      |  3 min 50.40 sec …
>
> — [github.com/pemistahl/lingua-py/blob/754ce21122c083a7200763015fdaf7c…](https://github.com/pemistahl/lingua-py/blob/754ce21122c083a7200763015fdaf7cda8d85453/README.md)

> | CLD 2                                         |       9.31 ms |          1.32 ms |
>
> — [github.com/pemistahl/lingua-rs/blob/7661624d09f394736920c5ef74fe7b6…](https://github.com/pemistahl/lingua-rs/blob/7661624d09f394736920c5ef74fe7b6ac403ea35/README.md)

> | Lingua (low accuracy mode, common languages)  |     170.82 ms |         22.75 ms |
>
> — [github.com/pemistahl/lingua-rs/blob/7661624d09f394736920c5ef74fe7b6…](https://github.com/pemistahl/lingua-rs/blob/7661624d09f394736920c5ef74fe7b6ac403ea35/README.md)

> | CLD 2                                        |  1.67 sec | | Lingua (low accuracy mode, multi-threaded)   |  4.33 sec | | Lingua (high accuracy mode, multi-threaded)  |  9.84 sec |
>
> — [github.com/pemistahl/lingua-rs/blob/7661624d09f394736920c5ef74fe7b6…](https://github.com/pemistahl/lingua-rs/blob/7661624d09f394736920c5ef74fe7b6ac403ea35/README.md)

> cld2 = { version = "1.0.2", optional = true }
>
> — [github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3…](https://github.com/pemistahl/lingua-rs/blob/3fd2c23ef4704cf18bfe58ed55f62c3a77592826/Cargo.toml)

> Measured on Darwin arm64, 2026-04-22, all-langs release build, 8 cores. Median of 7 full-sweep iterations per cell.
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> | Python | py3langid | 35k | 222 KB | 223.59 | 6 442 | — | — | — |
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> | Python | py3langid | 87k | 620 KB | 120.81 | 1 395 | — | — | — |
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> | Python | langdetect | 35k | 222 KB | 6 959.25 | 200 526 | — | — | — |
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> | Python | langdetect | 87k | 620 KB | 1 348.72 | 15 570 | — | — | — |
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> | Python | lingua (all langs) | 35k | 222 KB | 3 700.01 | 106 613 | — | — | — |
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> | Python | lingua (all langs) | 87k | 620 KB | 2 675.98 | 30 893 | — | — | — |
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> papagan-py/.venv/bin/pip install py3langid langdetect lingua-language-detector
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

</details>
