# Evalica (Rust-core Elo and Bradley-Terry leaderboards, against Chatbot Arena's and Arena-Hard's Python code)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (with Python bindings via PyO3, and a WebAssembly build)` · `Apache-2.0` · 🟢 active

> Rust-core toolkit for Elo and Bradley-Terry leaderboards: about 44x faster than Chatbot Arena's scikit-learn Bradley-Terry fit, but only 1.2-2.4x faster than NumPy for most methods.

| | |
|---|---|
| **Beats** | The Python ranking code used by the Chatbot Arena and Arena-Hard benchmarks (a pure-Python online Elo loop and a scikit-learn logistic-regression Bradley-Terry fit), plus Evalica's own NumPy reference implementations of each method |
| **Claimed result** | Chatbot Arena dataset, 10 runs: BT in Evalica 1.174 s vs BT from Chatbot Arena 51.949 s (about 44x, derived from page data); Elo in Evalica 1.256 s vs Elo from Arena-Hard 3.778 s (about 3x, derived from page data); "up to 46 times". Rust core vs naive NumPy Python on LLMFAO (9K pairs): Elo 0.005 vs 0.484 s ("more than 96 times faster"); Bradley-Terry 0.005 vs 0.012 s; Counting 0.005 vs 0.009 s; PageRank and Eigenvalue 0.005 vs 0.006 s |
| **Workload** | Computing model leaderboards (Elo, Bradley-Terry, PageRank, eigenvalue, Newman, counting, average win rate) from pairwise LLM comparisons: the 1.7M-pair August 2024 Chatbot Arena dump and the 9K-pair LLMFAO crowdsourced dataset, called from Python |
| **Metric** | Wall time in seconds per full ranking computation, mean with 95% bootstrap interval over 10 runs |
| **Hardware** | Intel Core i5-8500, 32 GB RAM |
| **OS** | macOS 15.2 |
| **Toolchain** | CPython 3.13.1, NumPy 2.2.0, Evalica 0.3.2 wheel (scikit-learn 1.6.0 for the baseline); rustc version and flags not stated |
| **Measured** | 2024-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Python 3.10+ wheels (abi3) on Linux, macOS and Windows; conda-forge; Rust crate |
| **Install** | pip install evalica (or conda install conda-forge::evalica) |
| **Links** | [repository](https://github.com/dustalov/evalica) · [documentation](https://docs.rs/evalica) · [benchmark](https://arxiv.org/html/2412.11314v1) |

## Verdict

The paper's claims hold as stated and are scoped honestly. On the 1.7M-pair Chatbot Arena dump, Evalica's Bradley-Terry took 1.174 s against 51.949 s for the scikit-learn fit (about 44x on means; the paper's "up to 46 times" uses the interval ends), and its Elo took 1.256 s against 3.778 s. Against Evalica's own NumPy versions on a 9K-pair dataset, every method except Elo was only 1.2-2.4x faster at a few milliseconds each, which the paper attributes to NumPy already being compiled; Elo, a sequential loop, was 96x faster.

**Why tier A:** Peer-reviewed first-party paper (COLING 2025 demos, arXiv 2412.11314). The repository's coling2025 directory holds the timing scripts and raw per-run CSVs, with pinned Python package versions; the paper states CPU, RAM, OS, CPython, NumPy and Evalica versions and 10 runs with bootstrap intervals. The rustc version and build flags are not stated (the published 0.3.2 wheel was timed), and the Chatbot Arena Elo baseline must be pasted in from the arena notebook to rerun.

## Use it when

- You recompute Elo ratings over hundreds of thousands of comparisons, often with bootstrap resampling, where a Python loop is the bottleneck
- You fit Bradley-Terry scores with scikit-learn's LogisticRegression as Arena-Hard did and want the same ranking in about a second

## Skip it when

- Your ranking method is already vectorized NumPy (PageRank, eigenvalue, counting): the measured gain was a millisecond or two
- You need the exact scikit-learn regularized fit rather than an equivalent Bradley-Terry estimate

## How it is fast

Single-threaded Rust routines over integer-indexed comparison arrays: the sequential Elo update loop runs compiled instead of in the interpreter, and Bradley-Terry is solved with a dedicated iterative algorithm instead of a general logistic-regression fit. Python only maps model names to indices.

## What it costs

- Results match the Python reference implementations within tests, but Evalica's Bradley-Terry estimate need not equal a regularized scikit-learn fit

## Problems with the evidence

- First-party benchmark from the library's author, on one 2018 desktop CPU
- Table 1 labels the Elo baseline as from Arena-Hard and the BT baseline as from Chatbot Arena, while the text and the raw CSV attribute the pure-Python Elo to Chatbot Arena and the scikit-learn BT to Arena-Hard
- The Bradley-Terry comparison is a dedicated solver against a general logistic-regression fit, so part of the 44x is algorithmic, not language
- The LLMFAO times bottom out at about 5 ms, so call overhead dominates the per-method comparison
- Measured with Evalica 0.3.2 in December 2024; the library has since reached 0.5

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> All the experiments were run using CPython 3.13.1, NumPy 2.2.0, and Evalica 0.3.2 on macOS 15.2 (Intel ® Core ™ i5-8500 CPU, 32 GB RAM).
>
> — [arxiv.org/html/2412.11314v1](https://arxiv.org/html/2412.11314v1)

> BT in Evalica 1.174 ± 0.009 1.174\pm 0.009 Elo in Evalica 1.256 ± 0.019 1.256\pm 0.019 Elo from Arena-Hard 3.778 ± 0.322 3.778\pm 0.322 BT from Chatbot Arena 51.949 ± 1.797
>
> — [arxiv.org/html/2412.11314v1](https://arxiv.org/html/2412.11314v1)

> Average Win Rate 0.005 ± 0.000 0.005\pm 0.000 0.006 ± 0.000 0.006\pm 0.000 Bradley–Terry 0.005 ± 0.000 0.005\pm 0.000 0.012 ± 0.000 0.012\pm 0.000 Counting 0.005 ± 0.000 0.005\pm 0.000 0.009 ± 0.000 0.009\pm 0.000 Eigenvalue 0.005 ± 0.000 0.005\pm 0.000 0.006 ± 0.000 0.006\pm 0.000 Elo 0.005 ± 0.000 0.005\pm 0.000 0.484 ± 0.004 0.484\pm 0.004
>
> — [arxiv.org/html/2412.11314v1](https://arxiv.org/html/2412.11314v1)

> PageRank 0.005 ± 0.000 0.005\pm 0.000 0.006 ± 0.000 0.006\pm 0.000 Table 2: Running time comparison of core Rust and naïve Python implementations of methods in Evalica on the LLMFAO dataset.
>
> — [arxiv.org/html/2412.11314v1](https://arxiv.org/html/2412.11314v1)

> Evalica’s implementations of ranking methods outperformed the current ones as used in the benchmarks by up to 46 times without any involvement of multi-threading processing.
>
> — [arxiv.org/html/2412.11314v1](https://arxiv.org/html/2412.11314v1)

> One important exception was Elo, whose equivalent implementation in Rust appeared to be more than 96 times faster than in Python due to the efficient compiler optimizations.
>
> — [arxiv.org/html/2412.11314v1](https://arxiv.org/html/2412.11314v1)

> evalica==0.3.2 numpy==2.2.0 pandas==2.2.3 pyarrow==18.1.0 scikit-learn==1.6.0
>
> — [github.com/dustalov/evalica/blob/4c31c7d4ff5a33ea61f912a769a7abc272…](https://github.com/dustalov/evalica/blob/4c31c7d4ff5a33ea61f912a769a7abc2724368a1/coling2025/README.md)

</details>
