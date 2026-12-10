# jieba-rs (Chinese word segmentation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of the jieba Chinese segmenter: about 10x Python jieba through its Python binding in 2020, ahead of cppjieba in 2019, and 2.4x faster again since.

| | |
|---|---|
| **Beats** | Python jieba (the original implementation), called from Python against the rjieba binding of jieba-rs 0.6.1; cppjieba (C++) on its own weicheng load test |
| **Claimed result** | Weicheng novel via Python, MacBook Pro 2018: Python jieba 1.1 s, cjieba 225 ms, rjieba (jieba-rs 0.6.1) 106 ms per full cut. 2019, cppjieba's 50-pass weicheng test on a 2017 MacBook Pro: jieba-rs master 4330ms and an unmerged double-array-trie branch 4138ms against cppjieba's 6.219 seconds, reported as 33% faster. About 10.4x Python jieba and 2.1x cjieba in 2020, 1.44x cppjieba in 2019 on master (derived from page data). Since then, on an Apple M4 Max: core segmentation since v0.7.2 went from 2.85 µs to 1.32 µs per call with HMM and from 2.21 µs to 0.94 µs without |
| **Workload** | Segmenting the full text of the novel Weicheng (Fortress Besieged) in default mode with HMM; for cppjieba, its load_test binary run against jieba-rs's weicheng example, which cuts the text 50 times. The 2026 figures are a criterion microbenchmark on one sentence, jieba-rs against its own earlier versions. |
| **Metric** | wall time (IPython %timeit mean; single program runs for cppjieba; criterion median per call in 2026) |
| **Hardware** | MacBook Pro 15-inch 2018, 2.2 GHz 6-core Intel Core i7 (Python comparison); MacBook Pro 13-inch 2017, 2.5 GHz Intel Core i7 (cppjieba comparison); Apple M4 Max (2026 self-comparison) |
| **OS** | macOS |
| **Measured** | 2020-09-15 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target; bindings for Python (rjieba), Node.js, PHP, R and WebAssembly |
| **Install** | cargo add jieba-rs |
| **Links** | [repository](https://github.com/messense/jieba-rs) · [documentation](https://docs.rs/jieba-rs) · [benchmark](https://github.com/messense/rjieba-py/blob/8cc8808dbae251afc50a88f11ba8143283a6c6b1/README.md) |

## Verdict

The published numbers are old but point one way: in September 2020, segmenting the novel Weicheng through the Python binding took 106 ms against 1.1 s for Python jieba (about 10x) and 225 ms for the cppjieba-based cjieba; in 2019 the master branch beat cppjieba's own load test, 4,330 ms against 6,219 ms. The maintainer's April 2026 write-up reports a further 2.16x to 2.35x speedup of the core segmentation since v0.7.2, so current releases should be ahead by more.

**Why tier B:** The 2019 and 2020 numbers are first-party (the maintainer and a core contributor), with hardware stated but no toolchain; a 2026 third-party R binding re-measured jieba-rs 0.11 against cppjieba (through jiebaR) on the same Weicheng novel, with machine, R and package versions stated.

## Use it when

- Segmenting Chinese text for search indexing or NLP in Rust, or from Python through rjieba where jieba's speed is the bottleneck
- You want jieba's dictionary and output format without the Python runtime

## Skip it when

- You need segmentation accuracy beyond jieba's dictionary-plus-HMM approach: the speed comparisons say nothing about quality
- Small amounts of text where Python jieba's 0.7 s model load and per-call cost don't matter

## How it is fast

The dictionary lives in a trie rather than Python dicts; the DAG of candidate words is a Vec indexed by byte offset; Viterbi decoding for unknown words tracks back-pointers instead of copying paths and reuses thread-local working memory; and the 2025-2026 work replaced regex-based character-class checks and HashMap DAG storage with direct lookups, the two changes the maintainer credits with most of the 2.4x.

## What it costs

- Keyword extraction (TF-IDF, TextRank) sits behind optional features
- The default-dict feature embeds jieba's 5 MB dictionary, compressed, in the binary; disable it to load your own

## Problems with the evidence

- The project's cross-implementation numbers are from 2019 and 2020, with jieba-rs 0.6.1 and unspecified versions of Python jieba and cppjieba; the project has not rerun them against current releases
- The 33% headline came from an unmerged double-array-trie branch (4138ms); master at the time was 4330ms
- The Python comparison includes building Python lists of strings on both sides, so it measures the binding, not pure Rust
- The 2026 numbers compare jieba-rs only with itself, on one sentence
- An independent R package built on jieba-rs 0.11 (jiebaRS 0.4.0, by a third party who offers it as a replacement for the cppjieba-based jiebaR; Apple M5, R 4.6.2, late 2026) segmented the whole Weicheng novel in 3.8 ms against jiebaR 0.11's 43.0 ms (11.3x), but jiebaRS splits long text and segments it in parallel; called once per sentence, the margin was 2.9x (54.2 ms against 154.3 ms), and per-sentence part-of-speech tagging was slower (220.2 ms against 155.6 ms)

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-10</summary>

> Running on MacBook Pro (15-inch, 2018) 2.2 GHz 6-Core Intel Core i7
>
> — [github.com/messense/rjieba-py/blob/8cc8808dbae251afc50a88f11ba81432…](https://github.com/messense/rjieba-py/blob/8cc8808dbae251afc50a88f11ba8143283a6c6b1/README.md)

> In [7]: %timeit list(jieba.cut(txt)) 1.1 s ± 10.6 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)  In [8]: %timeit cjieba.cut(txt) 225 ms ± 3.95 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)  In [9]: %timeit rjieba.cut(txt) 106 ms ± 2.01 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
>
> — [github.com/messense/rjieba-py/blob/8cc8808dbae251afc50a88f11ba81432…](https://github.com/messense/rjieba-py/blob/8cc8808dbae251afc50a88f11ba8143283a6c6b1/README.md)

> jieba-rs = "0.6.1"
>
> — [github.com/messense/rjieba-py/blob/f984611d7b37475baf9388eb3f2f0f1b…](https://github.com/messense/rjieba-py/blob/f984611d7b37475baf9388eb3f2f0f1b61f96281/Cargo.toml)

> MacBook Pro (13-inch, 2017, Two Thunderbolt 3 ports) 2.5 GHz Intel Core i7 16 GB 2133 MHz LPDDR3
>
> — [blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percent…](https://blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percents-faster-than-cppjieba.html)

> by running the word segmentation on the weicheng script for 50 times and times the running time
>
> — [blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percent…](https://blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percents-faster-than-cppjieba.html)

> ./target/release/weicheng 4138ms
>
> — [blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percent…](https://blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percents-faster-than-cppjieba.html)

> ./target/release/weicheng 4330ms
>
> — [blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percent…](https://blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percents-faster-than-cppjieba.html)

> Cut: [6.219 seconds]time consumed.
>
> — [blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percent…](https://blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percents-faster-than-cppjieba.html)

> with the double array trie implementation adopted (not yet merged into the master)
>
> — [blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percent…](https://blog.paulme.ng/posts/2019-06-30-optimizing-jieba-rs-to-be-33percents-faster-than-cppjieba.html)

> Back in 2019, Paul Meng wrote a post about getting jieba-rs 33% faster than cppjieba.
>
> — [messense.me/making-jieba-rs-2-4x-faster](https://messense.me/making-jieba-rs-2-4x-faster)

> seven PRs took the core segmentation from 2.85 µs down to 1.32 µs per call on the HMM path. That's 2.16x faster. The non-HMM path did even better: 2.21 µs to 0.94 µs, or 2.35x.
>
> — [messense.me/making-jieba-rs-2-4x-faster](https://messense.me/making-jieba-rs-2-4x-faster)

> Apple M4 Max 128 GB RAM macOS 26.4.1 Rust nightly, jemalloc, criterion
>
> — [messense.me/making-jieba-rs-2-4x-faster](https://messense.me/making-jieba-rs-2-4x-faster)

> it'd be "stop using HashMap for sequential integer keys" and "stop using regex for character class checks."
>
> — [messense.me/making-jieba-rs-2-4x-faster](https://messense.me/making-jieba-rs-2-4x-faster)

> jiebaRS 与 jiebaR 都基于 jieba 的分词算法，但在 Rust 后端（jieba-rs）和 C++ 后端（cppjieba）的实现上不可避免地存在细微差异。
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README.md)

> | 《围城》 | 分词 | 整本（1 条） | 43.0 | 3.8 | 3.9 | 11.3x | 11.1x |
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README.md)

> | 《围城》 | 分词 | 按句子（8,849 条） | 154.3 | 54.2 | 6.1 | 2.9x | 25.1x |
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README.md)

> | 《围城》 | 词性标注 | 按句子（8,849 条） | 155.6 | 220.2 | 29.3 | 0.7x | 5.3x |
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README.md)

> 整本单文本时，jiebaRS 会自动把长文本在不影响结果的位置拆分并行处理
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README.md)

> 测试环境：Apple M5，macOS Golden Gate 27.2.1，R version 4.6.2 (2026-10-29)，jiebaRS 0.4.0，jiebaR 0.11。
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/README.md)

> jieba-rs = { version = "0.11", features = ["textrank", "tfidf"] }
>
> — [github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b…](https://github.com/Yousa-Mirage/jiebaRS/blob/6b8852003b239a41eab1387c8e224b269d00c001/src/rust/Cargo.toml)

</details>
