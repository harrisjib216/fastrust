# punkt (Punkt sentence tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> Rust port of NLTK's Punkt sentence tokenizer, 8-10x faster than NLTK in 2015, but nightly-only and unmaintained since 2019.

| | |
|---|---|
| **Beats** | NLTK's PunktSentenceTokenizer (Python), training on a document and then tokenizing it |
| **Claimed result** | Training on a document and tokenizing it, i5-4460: long document 129,877,668 ns/iter vs 1.3414202709775418 s for NLTK (~10.3x); medium 901,867 ns vs 7.25056 x 10^6 ns (~8.0x); short 702,976 ns vs 5.53262 x 10^6 ns (~7.87x) |
| **Workload** | Training Punkt parameters on a short, medium and long document and splitting the same document into sentences |
| **Metric** | time per iteration |
| **Hardware** | Intel Core i5-4460 @ 3.20GHz, 8 GB RAM, SSD |
| **OS** | Fedora 20 |
| **Toolchain** | Nightly rustc of mid-2015 (version not stated); NLTK and Python versions not stated |
| **Measured** | 2015-06 |
| **Last commit** | 2020-01-27 |
| **Platforms** | Nightly Rust only |
| **Install** | cargo add punkt (1.0.5, 2019; requires a nightly toolchain) |
| **Links** | [repository](https://github.com/ferristseng/rust-punkt) · [documentation](https://docs.rs/punkt) · [benchmark](https://github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811abb574f5ca82/README.md) |

## Verdict

In 2015 the Rust port trained and tokenized 7.9-10.3x faster than NLTK on the same documents, which is plausible for compiled code against pure Python. But the numbers are a decade old against an unstated NLTK and Python version, and the crate cannot build on stable Rust: it needs the nightly-only proc_macro_hygiene feature and depends on rustc-serialize and phf 0.7 macros. It has had no release since 2019.

**Why tier C:** First-party cargo bench numbers and an NLTK timeit script in the README, with the CPU and OS stated; no Rust, Python or NLTK versions.

## Use it when

- You can pin an old nightly and need NLTK-compatible Punkt sentence splitting in Rust.

## Skip it when

- You build on stable Rust: the crate uses #![feature(proc_macro_hygiene)].
- You need maintained sentence segmentation: Unicode sentence boundaries (unicode-segmentation) or a maintained NLP library are safer.

## How it is fast

The same unsupervised Punkt algorithm (abbreviation, collocation and sentence-starter statistics) runs as compiled code over borrowed string slices, with pretrained language data compiled into perfect-hash tables, instead of Python objects per token.

## What it costs

- Nightly-only, with deprecated dependencies (rustc-serialize, phf 0.7 macros).

## Problems with the evidence

- 2015 numbers against an unstated NLTK version; NLTK's alignment of sentence boundaries was turned off to match the Rust port.
- The Rust timings come from cargo bench and the Python ones from timeit, on the same machine.

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> * i5-4460 @ 3.20 x 4
>
> — [github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811…](https://github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811abb574f5ca82/README.md)

> test tokenizer::bench_sentence_tokenizer_train_on_document_long   ... bench: 129,877,668 ns/iter (+/- 6,935,294) test tokenizer::bench_sentence_tokenizer_train_on_document_medium ... bench:     901,867 ns/iter (+/- 12,984) test tokenizer::bench_sentence_tokenizer_train_on_document_short  ... bench:     702,976 ns/iter (+/- 13,554)
>
> — [github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811…](https://github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811abb574f5ca82/README.md)

> long    - 1.3414202709775418 s   = 1.34142 x 10^9 ns ~ 10.3283365927x improvement  medium  - 0.007250561956316233 s = 7.25056 x 10^6 ns ~ 8.03950245027x improvement short   - 0.005532620595768094 s = 5.53262 x 10^6 ns ~ 7.870283759x   improvement
>
> — [github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811…](https://github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811abb574f5ca82/README.md)

> *`False` is being passed into `tokenize` to prevent NLTK from aligning sentence boundaries. This functionality  is currently unimplemented.*
>
> — [github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811…](https://github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811abb574f5ca82/README.md)

> #![feature(proc_macro_hygiene)]
>
> — [github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811…](https://github.com/ferristseng/rust-punkt/blob/9c1573e9510aa12e5c9de74ef811abb574f5ca82/src/lib.rs)

</details>
