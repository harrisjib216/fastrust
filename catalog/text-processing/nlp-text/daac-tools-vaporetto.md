# Vaporetto (pointwise Japanese tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust reimplementation of KyTea's pointwise Japanese tokenizer: 5.7x faster than KyTea with the same model and 6.8x faster than MeCab with UniDic in its authors' paper.

| | |
|---|---|
| **Beats** | KyTea 2020-04-03 (C++), the original pointwise-prediction tokenizer, running the same model; MeCab 2020-09-14 (C++) with UniDic and IPADic, and sudachi.rs 0.6.4-a1 |
| **Claimed result** | Paper (Intel Core i7-8086K, rustc 1.60.0): average time to tokenize the test data, KyTea 136.6 ms, MeCab UniDic 161.5 ms, MeCab IPADic 65.4 ms, sudachi.rs 169.5 ms, Vaporetto with all optimizations 23.8 ms: 5.7 times faster than KyTea, 6.8 times faster than MeCab with the same dictionary and 7.1 times faster than sudachi.rs. Older wiki run of v0.4.0 on I Am a Cat: KyTea 219.6 ms, Vaporetto 29.0 ms, charwise 25.3 ms, MeCab IPADic 102.9 ms, MeCab UniDic 255.1 ms, Lindera 397.1 ms; the README's 8.7 times is the charwise figure. About 2.7x MeCab with IPADic in the paper (derived from page data) |
| **Workload** | Word segmentation of Japanese text with a pointwise linear model trained on BCCWJ short-unit words plus UniDic dictionary features: one held-out fold of 10-fold cross-validation in the paper, the novel I Am a Cat (100 runs) in the wiki. Model loading is excluded and the text is in memory; single thread. |
| **Metric** | elapsed time to tokenize the test text (ms) |
| **Hardware** | Intel Core i7-8086K @ 4 GHz (6 cores, 12 MiB L3), 64 GiB DDR4 |
| **OS** | CentOS Linux 7.5.1804 (wiki run) |
| **Toolchain** | rustc 1.60.0, opt-level=3; KyTea and MeCab built with GCC 11.2.0 |
| **Measured** | 2024-06 |
| **Last commit** | 2026-11-03 |
| **Platforms** | Any Rust target; no_std with alloc; an optional portable-simd feature for score summation needs nightly |
| **Install** | cargo add vaporetto |
| **Links** | [repository](https://github.com/daac-tools/vaporetto) · [documentation](https://docs.rs/vaporetto) · [benchmark](https://arxiv.org/html/2406.17185v1) |

## Verdict

The authors' paper, with stated CPU and rustc, has Vaporetto tokenizing 5.7x faster than KyTea with an identical model and identical scores, 6.8x faster than MeCab with UniDic and 7.1x faster than sudachi.rs. The README's '8.7 times' is the best case of an older 2022 run of v0.4.0 in its character-wise mode; the controlled comparison is 5.7x.

**Why tier A:** The code is public, and the paper states the CPU, the rustc version and opt-level, the GCC version for the C++ tools, and the measurement method. The authors are Vaporetto's developers.

## Use it when

- Tokenizing large volumes of Japanese text for search indexing or preprocessing, where throughput matters more than morphological detail
- You already use KyTea models: Vaporetto can convert and run them with identical boundary scores

## Skip it when

- You need full morphological analysis (lemmas, inflection) of the kind MeCab or Sudachi produce from a lattice: Vaporetto predicts boundaries and optional tags pointwise
- Your word unit must match IPADic: the paper's models use BCCWJ short-unit words, so its MeCab-IPADic comparison is not like for like

## How it is fast

KyTea classifies each character boundary independently from n-gram and dictionary features. Vaporetto turns that into array arithmetic: one pass of a double-array Aho-Corasick automaton finds every character n-gram and dictionary word with non-zero weight, each match adds a precomputed array of scores over the window of boundaries it affects, and n-gram scores, short dictionary words and character-type n-grams are merged or cached ahead of time, so far fewer additions remain at runtime.

## What it costs

- Model initialization, which loads parameters and precomputes the merged score arrays, is excluded from the published timings, so start-up cost against KyTea or MeCab is not compared
- Boundary and tag prediction only, with accuracy set by the trained model; the paper matches KyTea's F1 with the same features

## Problems with the evidence

- The README headline (8.7 times faster than KyTea) comes from a 2022 wiki run of v0.4.0 in character-wise mode; the paper's controlled comparison is 5.7x, and the plain mode in the wiki run was 7.6x (derived from the wiki's 219.6 and 29.0 ms)
- MeCab and Sudachi do lattice-based morphological analysis, a different and heavier task than KyTea-style boundary prediction, so the gaps to them mix speed with scope
- Benchmarks are from 2022 (wiki) and 2024 (paper) on a 2018 desktop CPU, with rustc 1.60.0

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> our method achieves 5.7 times faster than KyTea, 6.8 times faster than MeCab with the same dictionary
>
> — [arxiv.org/html/2406.17185v1](https://arxiv.org/html/2406.17185v1)

> and 7.1 times faster than sudachi.rs
>
> — [arxiv.org/html/2406.17185v1](https://arxiv.org/html/2406.17185v1)

> KyTea (2020-04-03) 136.6
>
> — [arxiv.org/html/2406.17185v1](https://arxiv.org/html/2406.17185v1)

> § 3.4 23.8
>
> — [arxiv.org/html/2406.17185v1](https://arxiv.org/html/2406.17185v1)

> MeCab (2020-09-14) IPADic 65.4 1.9 UniDic 161.5 7.3 sudachi.rs (0.6.4-a1) 169.5 3.4
>
> — [arxiv.org/html/2406.17185v1](https://arxiv.org/html/2406.17185v1)

> compiled by rustc 1.60.0 with optimization flag opt-level=3
>
> — [arxiv.org/html/2406.17185v1](https://arxiv.org/html/2406.17185v1)

> Intel Core i7-8086K CPU (4GHz, 6 cores, 32KiB L1, 256KiB L2, 12MiB L3) and 64GiB DDR4 RAM
>
> — [arxiv.org/html/2406.17185v1](https://arxiv.org/html/2406.17185v1)

> The same PLC model was used in both KyTea and our methods.
>
> — [arxiv.org/html/2406.17185v1](https://arxiv.org/html/2406.17185v1)

> Since the word unit of IPADic is not compatible with BCCWJ, we did not prepare the results of PLC models with IPADic.
>
> — [arxiv.org/html/2406.17185v1](https://arxiv.org/html/2406.17185v1)

> Vaporetto is 8.7 times faster than KyTea.
>
> — [github.com/daac-tools/vaporetto/blob/ea801a5fe05fb81d60339f88c7f739…](https://github.com/daac-tools/vaporetto/blob/ea801a5fe05fb81d60339f88c7f739ca0cbd71ff/README.md)

> | KyTea                |             219.6 |           2.9 | | Vaporetto            |          **29.0** |           0.6 | | Vaporetto (charwise) |          **25.3** |           0.4 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/vaporetto/Speed-Compariso…](https://raw.githubusercontent.com/wiki/daac-tools/vaporetto/Speed-Comparison.md)

> | MeCab (IPADic)       |             102.9 |           1.8 | | MeCab (UniDic)       |             255.1 |           3.1 | | Lindera              |             397.1 |           7.1 |
>
> — [raw.githubusercontent.com/wiki/daac-tools/vaporetto/Speed-Compariso…](https://raw.githubusercontent.com/wiki/daac-tools/vaporetto/Speed-Comparison.md)

> * [Vaporetto](https://github.com/daac-tools/vaporetto) (v0.4.0)
>
> — [raw.githubusercontent.com/wiki/daac-tools/vaporetto/Speed-Compariso…](https://raw.githubusercontent.com/wiki/daac-tools/vaporetto/Speed-Comparison.md)

> - OS: CentOS Linux release 7.5.1804 (Core)
>
> — [raw.githubusercontent.com/wiki/daac-tools/vaporetto/Speed-Compariso…](https://raw.githubusercontent.com/wiki/daac-tools/vaporetto/Speed-Comparison.md)

> model initialization (loading the parameters and preprocessing integrated scores) was omitted from the resulting measure
>
> — [arxiv.org/html/2406.17185v1](https://arxiv.org/html/2406.17185v1)

</details>
