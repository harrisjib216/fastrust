# Vibrato (MeCab-compatible Japanese tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust reimplementation of the MeCab Japanese tokenizer that runs about 2x faster than MeCab on the same IPADIC or UniDic dictionary in its authors' benchmark.

| | |
|---|---|
| **Beats** | MeCab (the C++ morphological analyser, 2020-09-14 release) with the same IPADIC 2.7.0 or UniDic 3.1.1 dictionary |
| **Claimed result** | Elapsed time to tokenize 2,346 sentences, mean of 100 runs: Vibrato 0.5.0 with ipadic-mecab 2.7.0 42 ms vs MeCab 87 ms; with unidic-cwj 3.1.1 75 ms vs MeCab 179 ms; compact unidic dual-connector 170 ms, raw-connector 1364 ms. Other tokenizers: Lindera 0.23.0 97 ms (ipadic) and 156 ms (unidic), sudachi.rs 220 ms. About 2.1x (IPADIC) and 2.4x (UniDic) faster than MeCab; the raw-connector model about 7.6x slower (derived from page data) |
| **Workload** | Tokenize every sentence of Natsume Soseki's I Am a Cat from Aozora Bunko (2,346 sentences, 158.8 characters per sentence on average) and report elapsed time averaged over 100 runs, for each tokenizer and system dictionary. |
| **Metric** | time |
| **Hardware** | Intel Core i9-12900K, 64 GB DDR5 |
| **OS** | Ubuntu 22.04 |
| **Measured** | 2023 |
| **Last commit** | 2026-10-25 |
| **Platforms** | Any Rust target; a Python wrapper (python-vibrato) and a Wasm demo exist |
| **Install** | cargo add vibrato, plus a precompiled dictionary from the project's releases (pip install vibrato for Python) |
| **Links** | [repository](https://github.com/daac-tools/vibrato) · [documentation](https://docs.rs/vibrato) · [benchmark](https://raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md) |

## Verdict

On the authors' benchmark Vibrato 0.5.0 tokenizes the same novel in 42 ms against MeCab's 87 ms with IPADIC and 75 ms against 179 ms with UniDic, about 2.1x and 2.4x (derived from page data), with output that can be made identical to MeCab's. The win depends on the dictionary build: the compact raw-connector UniDic model is about 7.6x slower than MeCab (1364 vs 179 ms, derived from page data) and the default UniDic model is 717 MB.

**Why tier B:** The headline numbers are first-party (CPU, RAM and OS stated, benchmark code public, but no rustc version or build flags), and an independent 2023 paper by the author of the competing Jagger analyzer reproduced Vibrato 0.5.0 running about twice as fast as MeCab with the same dictionaries on a stated M2 MacBook Air.

## Use it when

- You tokenize large volumes of Japanese text with MeCab dictionaries and want MeCab-compatible output from Rust or Python
- You use UniDic, where the gap to MeCab is largest (75 vs 179 ms in the benchmark)

## Skip it when

- You need the compact raw-connector UniDic model to save memory: it ran in 1364 ms, far slower than MeCab
- You only need word segmentation without part-of-speech lattices: the pointwise Vaporetto was faster still (21 ms) in the same table

## How it is fast

Same Viterbi lattice algorithm as MeCab, with a simplified implementation and cache-efficient id mappings for the connection-cost matrix, which matters most for dictionaries with a large matrix such as UniDic's 459 MiB one.

## What it costs

- The fast default UniDic model is 717 MB; the 252 MB and 300 MB compact models trade speed for size
- Dictionaries must be compiled into Vibrato's own format (precompiled ones are on the releases page)

## Problems with the evidence

- First-party benchmark of Vibrato 0.5.0 against MeCab, Lindera 0.23.0 and sudachi.rs 0.6.4-a1, all of which have moved on; the crate is now 0.5.3
- Published on the project wiki rather than in the repository; the README shows the same comparison only as an image
- One corpus (a single novel) and mean of 100 runs; the rustc version and build flags are not given
- The date is inferred from the versions compared, not stated
- Independently, Naoki Yoshinaga (University of Tokyo) timed Vibrato 0.5.0 against MeCab with the same jumandic dictionaries in his 2023 paper on Jagger, a competing analyzer (M2 MacBook Air, median of three runs over 1,000 copies of the Kyoto and KWDLC test sets): Vibrato took 12.47 s vs 26.83 s and 11.51 s vs 23.83 s with jumandic-5.1, and 16.01 s vs 29.99 s and 15.01 s vs 26.90 s with the larger jumandic-7.0, about 1.8x to 2.2x faster, while using about 1.75x to 2.15x MeCab's peak memory (ratios derived from page data).

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> We tokenize all sentences in *[I Am a Cat (by Soseki Natsume)](https://www.aozora.gr.jp/cards/000148/card789.html)*, which is available at Aozora Bunko, and report the elapsed time averaged on 100 runs.   - Number of sentences: 2,346  - Number of characters per sentence: 158.8
>
> — [raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md](https://raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md)

> - CPU: Intel Core i9-12900K (L3: 30MB cache, 16 Core, 3.2GHz-5.2GHz)  - RAM: 64GB (2×32GB, DDR5)  - OS: Ubuntu 22.04
>
> — [raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md](https://raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md)

> | Vibrato 0.5.0 (ipadic-mecab 2.7.0) | 42 | 1.24 | | Vibrato 0.5.0 (unidic-cwj 3.1.1) | 75 | 1.71 | | Vibrato 0.5.0 (unidic-cwj 3.1.1, raw-connector) | 1364 | 5.14 | | Vibrato 0.5.0 (unidic-cwj 3.1.1, dual-connector) | 170 | 2.50 | | MeCab 2020-09-14 (ipadic-mecab 2.7.0) | 87 | 1.24 | | MeCab 2020-09-14 (unidic-cwj 3.1.1) | 179 | 2.88 | | Lindera 0.23.0 (ipadic) | 97 | 1.13 | | Lindera 0.23.0 (uni…
>
> — [raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md](https://raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md)

> | Vaporetto 0.6.1 (jp-0.4.7-5) | 21 | 0.51 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md](https://raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md)

> | Vibrato 0.5.0 (unidic-cwj 3.1.1) | 717 | | Vibrato 0.5.0 (unidic-cwj 3.1.1, raw-connector) | 252 | | Vibrato 0.5.0 (unidic-cwj 3.1.1, dual-connector) | 300 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md](https://raw.githubusercontent.com/wiki/daac-tools/vibrato/Speed-Comparison.md)

> Vibrato is a Rust reimplementation of the fast tokenizer [MeCab](https://taku910.github.io/mecab/), although its implementation has been simplified and optimized for even faster tokenization. Especially for language resources with a large matrix (e.g., [`unidic-cwj-3.1.1`](https://clrd.ninjal.ac.jp/unidic/back_number.html#unidic_cwj) with a matrix of 459 MiB), Vibrato will run faster thanks to cac…
>
> — [github.com/daac-tools/vibrato/blob/88ab4ec74ce2ab416fbc18de3a94f8e9…](https://github.com/daac-tools/vibrato/blob/88ab4ec74ce2ab416fbc18de3a94f8e9f1fcfc0e/README.md)

> version = "0.5.3"
>
> — [github.com/daac-tools/vibrato/blob/88ab4ec74ce2ab416fbc18de3a94f8e9…](https://github.com/daac-tools/vibrato/blob/88ab4ec74ce2ab416fbc18de3a94f8e9f1fcfc0e/vibrato/Cargo.toml)

> I also compared Jagger with Vibrato (ver. 0.5.0)
>
> — [arxiv.org/html/2305.19045v1](https://arxiv.org/html/2305.19045v1)

> MeCab 26.83 66,455 55.81 Vibrato 12.47 142,983 97.75
>
> — [arxiv.org/html/2305.19045v1](https://arxiv.org/html/2305.19045v1)

> MeCab 29.99 59,453 77.98 Vibrato 16.01 111,367 164.20
>
> — [arxiv.org/html/2305.19045v1](https://arxiv.org/html/2305.19045v1)

> MeCab 23.83 92,110 53.88 Vibrato 11.51 190,703 97.92
>
> — [arxiv.org/html/2305.19045v1](https://arxiv.org/html/2305.19045v1)

> MeCab 26.90 81,598 76.38 Vibrato 15.01 146,235 163.99
>
> — [arxiv.org/html/2305.19045v1](https://arxiv.org/html/2305.19045v1)

> Although Vibrato is twice as fast as MeCab and shows comparable speed to Vaporetto for morphological analysis, Jagger is even faster and is more space-efficient than Vibrato.
>
> — [arxiv.org/html/2305.19045v1](https://arxiv.org/html/2305.19045v1)

> All experiments were done on an M2 MacBook Air with a 3.5-GHz CPU and 24-GB main memory.
>
> — [arxiv.org/html/2305.19045v1](https://arxiv.org/html/2305.19045v1)

> I processed 1000 copies of the test data and measured the time, speed, and maximum memory consumption three times with the /usr/bin/time -l command.
>
> — [arxiv.org/html/2305.19045v1](https://arxiv.org/html/2305.19045v1)

</details>
