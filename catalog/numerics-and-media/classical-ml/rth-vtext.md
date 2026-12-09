# vtext

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with Python bindings (PyO3)` · `Apache-2.0` · 🔴 abandoned

> Rust text vectorizers with Python bindings that built bag-of-words matrices 5x faster than scikit-learn 0.20 on one core.

| | |
|---|---|
| **Beats** | scikit-learn 0.20.1 CountVectorizer and HashingVectorizer; spaCy 2.1 tokenizer |
| **Claimed result** | CountVectorizer.fit_transform: vtext 70 MB/s vs scikit-learn 14 MB/s; fit 104 MB/s (225 MB/s with 4 jobs); HashingVectorizer.transform 89 MB/s (309 MB/s with 4 jobs) vs 19 MB/s; English tokenization 2.1 million tokens/s vs 0.14 for spaCy 2.1 (3.1 for a plain regexp) |
| **Workload** | Convert the 20 newsgroups dataset (91 MB) to a sparse document-term matrix; tokenize English text |
| **Metric** | throughput (MB/s, tokens/s) |
| **Hardware** | Intel Xeon E3-1270 v6 @ 3.80GHz |
| **Measured** | 2019-05 |
| **Last commit** | 2020-06-18 |
| **Platforms** | Linux, macOS and Windows; Python wheels for 3.6-3.8 |
| **Install** | cargo add vtext (Rust) or pip install vtext (Python) |
| **Links** | [repository](https://github.com/rth/vtext) · [documentation](https://docs.rs/crate/vtext) · [benchmark](https://github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/README.md) |

## Verdict

On the 20 newsgroups data vtext's CountVectorizer.fit_transform ran at 70 MB/s against 14 MB/s for scikit-learn 0.20.1 (5x, derived from page data) and HashingVectorizer at 89 MB/s against 19 MB/s on one thread. The benchmark script only times scikit-learn's fit_transform, so the 14 MB/s listed for fit and transform separately is the same number; tokenizers also differ. The project stopped in 2020 at version 0.2 and supports, as the README says, only a fraction of scikit-learn's functionality.

**Why tier C:** First-party throughput table with the CPU stated and the benchmark script in the repository; Rust toolchain and Python versions aren't stated.

## Use it when

- You need plain count or hashing vectorization of large corpora from Python and accept the limited options

## Skip it when

- You rely on scikit-learn's n-grams, stop-word handling, custom analyzers or tf-idf pipeline options
- You need a maintained package for current Python versions

## How it is fast

Tokenization and counting run in compiled Rust with hashbrown hash maps, and fit/transform can be split across threads with rayon; scikit-learn 0.20 tokenized with a Python regex and built the vocabulary in Python dicts.

## What it costs

- Only a fraction of scikit-learn's vectorizer features
- No releases since 2020

## Problems with the evidence

- scikit-learn's fit and transform rows repeat its fit_transform figure; only fit_transform was timed
- Tokenizers differ between the two libraries
- Single timing per configuration
- scikit-learn 0.20.1 from 2018

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> run on Intel(R) Xeon(R) CPU E3-1270 v6 @ 3.80GHz,
>
> — [github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/…](https://github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/README.md)

> | Speed (MB/s)                  | scikit-learn 0.20.1 | vtext (n_jobs=1) | vtext (n_jobs=4) |
>
> — [github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/…](https://github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/README.md)

> | CountVectorizer.fit           |  14                 | 104              | 225              | | CountVectorizer.transform     |  14                 | 82               | 303              | | CountVectorizer.fit_transform |  14                 | 70               | NA               | | HashingVectorizer.transform   |  19                 | 89               | 309              |
>
> — [github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/…](https://github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/README.md)

> | **Speed** (10⁶ tokens/s) | 3.1   | 0.14      | 2.1   |
>
> — [github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/…](https://github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/README.md)

> Note however that these two estimators in vtext currently support only a fraction of scikit-learn's functionality.
>
> — [github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/…](https://github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/README.md)

> "CountVectorizer().fit_transform [scikit-learn]",             skt.CountVectorizer(lowercase=True),             "fit_transform",
>
> — [github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/…](https://github.com/rth/vtext/blob/908f9dd53b4c779b03e5b1081f77e101839bcba2/benchmarks/bench_vectorizers.py)

</details>
