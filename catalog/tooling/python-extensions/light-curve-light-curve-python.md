# light-curve (astronomical light-curve feature extraction for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust (light-curve-feature crate) with Python bindings (PyO3)` · `GPL-3.0-or-later` · 🟢 active

> Python wrapper of the Rust light-curve-feature crate for astronomical time series; 1.5-50x faster per feature than the pure-Python feets in its authors' 2023 benchmark (chart-only).

| | |
|---|---|
| **Beats** | feets, the pure-Python feature extraction library (NumPy, SciPy, statsmodels), and light-curve's own pure-Python implementation |
| **Claimed result** | Rust implementation outperforms feets and the pure-Python implementation by a factor 1.5-50 per feature; the full feature set with periodogram and Bazin/Villar fits takes about 25 ms per CPU for six LSST light curves |
| **Workload** | Extract each feature shared by light-curve and feets from a randomly generated light curve of 1,000 observations; scaling with observations; 10,000 light curves across CPU cores with joblib or built-in Rust multithreading. |
| **Metric** | time |
| **Hardware** | Dual Intel Xeon Gold 5118 server |
| **Measured** | 2023-02 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Python wheels for Linux, macOS and Windows; conda-forge |
| **Install** | pip install light-curve |
| **Links** | [repository](https://github.com/light-curve/light-curve-python) · [documentation](https://pypi.org/project/light-curve/) · [benchmark](https://arxiv.org/html/2302.10837v1) |

## Verdict

The light-curve conference paper extracts the features shared with feets from a 1,000-point light curve and reports the Rust-backed package 1.5x to 50x faster than the other implementations, per feature. The timings are shown only as box plots, so the per-feature spread cannot be read from the text, and the measurements date from early 2023.

**Why tier D:** First-party (the package's authors), and the per-feature results are only in figures; the text gives the 1.5-50x range and the server CPU, but no versions.

## Use it when

- You extract features from millions of light curves (ZTF, LSST alert streams)
- You want multithreaded extraction without joblib's serialization overhead

## Skip it when

- You need a feature only implemented in feets or in light-curve's experimental pure-Python sub-package

## How it is fast

Feature extractors are compiled Rust over contiguous arrays, evaluated in one pass where possible, and a built-in many() method parallelizes across light curves with threads instead of Python multiprocessing; feets pays interpreter and per-call NumPy/statsmodels overhead.

## What it costs

- GPL-3.0 license
- Compiled wheels; new experimental features appear first in the slower pure-Python sub-package

## Problems with the evidence

- First-party, chart-only results from a 2023 conference paper
- feets is pure Python, so the gap mostly measures Python vs compiled code

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> The results of the test show that the Rust version of ”light-curve” package outperforms other implementations by a factor 1.5-50.
>
> — [arxiv.org/html/2302.10837v1](https://arxiv.org/html/2302.10837v1)

> The time to extract the feature set, including the periodogram, Bazin and Villar fits, is ≈ 25 \approx 25 ms × \times CPU for six ugrizy LSST 3-year light curves.
>
> — [arxiv.org/html/2302.10837v1](https://arxiv.org/html/2302.10837v1)

> For the first benchmark, we used the subset of features, which are implemented in both ”light-curve” and ”feets” packages. Each feature was extracted from a randomly generated light curve consisting of 1,000 observations.
>
> — [arxiv.org/html/2302.10837v1](https://arxiv.org/html/2302.10837v1)

> The hardware setup for the benchmarking was a dual-CPU Intel Xeon Gold 5118 server.
>
> — [arxiv.org/html/2302.10837v1](https://arxiv.org/html/2302.10837v1)

> compare its performance with another tool – ”feets” library ( Cabral et al., 2018 ) , which is written entirely in Python
>
> — [arxiv.org/html/2302.10837v1](https://arxiv.org/html/2302.10837v1)

> A Python wrapper for the [`light-curve-feature`](https://github.com/light-curve/light-curve-feature) and
>
> — [github.com/light-curve/light-curve-python/blob/5a7d5f41e349362da75d…](https://github.com/light-curve/light-curve-python/blob/5a7d5f41e349362da75df20eb291c4df5e2a3397/light-curve/README.md)

</details>
