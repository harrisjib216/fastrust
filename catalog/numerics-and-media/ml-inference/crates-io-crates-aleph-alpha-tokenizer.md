# aleph-alpha-tokenizer (fst-based wordpiece-style tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> 2020 fst-based wordpiece-style tokenizer that beat Hugging Face tokenizers 0.10's WordPiece by 1.13-6.6x; the baseline is six years and many releases old.

| | |
|---|---|
| **Beats** | Hugging Face tokenizers 0.10 WordPiece model |
| **Claimed result** | Single-core µs, AlephAlphaTokenizer / as Model / wordpiece: #0 749.950 / 1274.923 / 2025.289; #3 2263.436 / 3598.771 / 12978.049; #5 2808.373 / 4456.960 / 18623.648; 'faster than huggingface's wordpiece tokenizer by at least 13%' as a Model and 'at least 60% faster' via the Rust interface |
| **Workload** | Eleven unnamed tokenization benchmarks with a BERT-style vocabulary |
| **Metric** | Single-core runtime in µs |
| **Hardware** | Intel Core i7-7600U @ 2.80GHz |
| **OS** | Fedora 32 (kernel 5.6.15-300.fc32.x86_64, mitigations enabled) |
| **Measured** | 2020-07 |
| **Platforms** | Any Rust target |
| **Install** | cargo add aleph-alpha-tokenizer |
| **Links** | [documentation](https://docs.rs/aleph-alpha-tokenizer) · [benchmark](https://static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenizer-0.3.1.html) |

## Verdict

On eleven single-core benchmarks the README has the tokenizer used through its own API 1.13-6.6x faster than Hugging Face's WordPiece (row 3: 2263.436 against 12978.049 µs), and 1.13-4.2x faster when plugged in as a tokenizers Model. The README attributes the largest gaps to WordPiece's quadratic behaviour on long multi-token words. The baseline is tokenizers 0.10 from 2020; the library has since been rewritten many times and is at 0.23. The benchmark code was never published in the crate, the GitHub repository no longer exists, and the tokenizer is 'wordpiece-inspired' rather than identical, with output equivalence not shown.

**Why tier C:** First-party table with CPU and kernel stated, but the benchmark source is unavailable and the inputs are not described.

## Use it when

- Rarely: only if you already depend on it

## Skip it when

- You need Hugging Face-identical tokenization or a maintained library (tokenizers 0.23)

## How it is fast

Looks up word pieces in an fst finite-state transducer and walks each word once instead of WordPiece's repeated longest-prefix retries, and its native API reuses output buffers instead of allocating Encoding objects.

## What it costs

- Only WordPiece-style vocabularies

## Problems with the evidence

- Baseline is tokenizers 0.10 (2020)
- Benchmark inputs and code unavailable; repository deleted
- Output equivalence with WordPiece not demonstrated

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> the huggingface wordpiece tokenizer performs quadratically worse with longer multi-token words.
>
> — [static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenize…](https://static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenizer-0.3.1.html)

> 0 749.950 1274.923 2025.289
>
> — [static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenize…](https://static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenizer-0.3.1.html)

> 3 2263.436 3598.771 12978.049
>
> — [static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenize…](https://static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenizer-0.3.1.html)

> 5 2808.373 4456.960 18623.648
>
> — [static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenize…](https://static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenizer-0.3.1.html)

> (This was measured on an Intel(R) Core(TM) i7-7600U CPU @ 2.80GHz running on a Fedora kernel 5.6.15-300.fc32.x86_64 with all mitigations enabled)
>
> — [static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenize…](https://static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenizer-0.3.1.html)

> As you can see, using our tokenizer as a model is faster than huggingface's wordpiece tokenizer by at least 13%, often more. Using the rustic interface, we can omit a lot of allocation and memory copying, so we are at least 60% faster.
>
> — [static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenize…](https://static.crates.io/readmes/aleph-alpha-tokenizer/aleph-alpha-tokenizer-0.3.1.html)

> tokenizers = { version = "0.10.1", optional = true }
>
> — [docs.rs/crate/aleph-alpha-tokenizer/0.3.1/source/Cargo.toml.orig](https://docs.rs/crate/aleph-alpha-tokenizer/0.3.1/source/Cargo.toml.orig)

</details>
