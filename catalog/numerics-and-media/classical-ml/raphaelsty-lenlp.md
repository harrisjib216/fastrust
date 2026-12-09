# LeNLP (Rust-backed text vectorizers and FlashText for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (Python bindings via PyO3)` · `MIT (README badge; no license file in the repository)` · 🟢 active

> Rust CountVectorizer, TfidfVectorizer, BM25 and FlashText for Python; about 2x scikit-learn in its original charts, with the newer charts extrapolated rather than measured.

| | |
|---|---|
| **Beats** | scikit-learn's CountVectorizer and TfidfVectorizer (char analyzer, fit_transform), and the pure-Python flashtext package |
| **Claimed result** | Chart data, seconds at 82928 documents: CountVectorizer (char) Sklearn 28.8 vs LeNLP 14.0, the LeNLP curve then divided by 4.56; TfidfVectorizer Sklearn 26.2 vs LeNLP 12.1, divided by 4.03; FlashText at 420000 documents Python 5.9 vs LeNLP 1.9, divided by 1.56. The original curves give about 2.1x, 2.2x and 3.1x, and the redrawn charts about 9.4x, 8.7x and 4.8x (derived from page data) |
| **Workload** | fit_transform with a char analyzer over 5,183 to 82,928 documents (the scifact corpus for the 1.3.0 ratios), and keyword extraction over 5,000 to 420,000 documents. |
| **Metric** | time |
| **Hardware** | Apple M3 Pro (for the 1.3.0 ratios; the original 2024 curves' machine is not stated) |
| **Toolchain** | PyO3 0.29 extension built with maturin |
| **Measured** | 2026-06-09 |
| **Last commit** | 2026-08-08 |
| **Platforms** | Python wheels (PyPI) |
| **Install** | pip install lenlp |
| **Links** | [repository](https://github.com/raphaelsty/LeNLP) · [benchmark](https://github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14974eb2/docs/generate_charts.py) |

## Verdict

The README's only evidence is four charts, and the script that draws them shows they are not direct measurements: the scikit-learn and Python FlashText curves are kept from the original 2024 charts, and the LeNLP curves are the 2024 values divided by speedups the 1.3.0 branch measured against the previous LeNLP release (4.56x, 4.03x, 4.04x and 1.56x). The original curves had LeNLP about 2.1x faster than scikit-learn's char CountVectorizer and TfidfVectorizer and about 3.1x faster than Python FlashText; the redrawn charts imply roughly 9x and 5x (derived from page data), but the baseline was never re-run on the new machine and the benchmark script is not in the repository.

**Why tier D:** Numbers exist only as chart data in a plotting script that combines old baseline curves with ratios from an unpublished benchmark script.

## Use it when

- Char n-gram CountVectorizer or TF-IDF features over tens of thousands of documents in Python, where scikit-learn's vectorizer is the bottleneck

## Skip it when

- You need scikit-learn's full vectorizer options and pipeline compatibility
- You need a measured, reproducible speedup: none is published

## How it is fast

Tokenizing, n-gram generation and counting run in Rust with FxHash maps and rayon threads, handing back SciPy sparse matrices, and FlashText's trie walk runs in compiled code instead of a Python loop.

## What it costs

- Covers a subset of scikit-learn's vectorizer options

## Problems with the evidence

- README charts are synthetic: old baseline curves with LeNLP scaled by branch-versus-main ratios
- benchmark.py is not in the repository
- Baselines were not re-measured on the M3 Pro

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> The published baselines (Sklearn / Python FlashText) are kept unchanged so the comparison reference is stable; only the LeNLP curves move, scaled down by the speedups measured by ``benchmark.py`` on this branch (Apple M3 Pro, scifact):
>
> — [github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14…](https://github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14974eb2/docs/generate_charts.py)

> CountVectorizer  char fit_transform   4.56x     TfidfVectorizer  char fit_transform   4.03x     BM25Vectorizer   char fit_transform   4.04x     flash.extract                         1.56x
>
> — [github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14…](https://github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14974eb2/docs/generate_charts.py)

> DOCS = [5183, 10000, 20000, 30000, 40000, 50000, 60000, 70000, 82928]
>
> — [github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14…](https://github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14974eb2/docs/generate_charts.py)

> DOCS_FLASH = [5000, 50000, 100000, 150000, 200000, 250000, 300000, 350000, 400000, 420000]
>
> — [github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14…](https://github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14974eb2/docs/generate_charts.py)

> sklearn = [8.3, 10.5, 13.5, 16.7, 20.0, 23.0, 25.5, 27.3, 28.8]     lenlp = [3.0, 4.2, 5.7, 7.2, 8.5, 9.7, 11.0, 12.1, 14.0]
>
> — [github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14…](https://github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14974eb2/docs/generate_charts.py)

> sklearn = [8.5, 12.0, 15.7, 18.2, 19.8, 20.7, 21.6, 23.0, 26.2]     lenlp = [3.2, 4.3, 5.7, 7.0, 8.1, 9.1, 10.0, 11.0, 12.1]
>
> — [github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14…](https://github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14974eb2/docs/generate_charts.py)

> python_ft = [0.65, 2.1, 2.8, 3.5, 4.0, 4.5, 5.1, 5.6, 5.95, 5.9]     lenlp = [0.18, 0.55, 0.85, 0.95, 1.15, 1.3, 1.45, 1.6, 1.75, 1.9]
>
> — [github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14…](https://github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14974eb2/docs/generate_charts.py)

> LeNLP CountVectorizer versus Sklearn CountVectorizer `fit_transform` with `char` analyzer.
>
> — [github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14…](https://github.com/raphaelsty/LeNLP/blob/b14a4b480889482ee381a416a9093d9b14974eb2/README.md)

</details>
