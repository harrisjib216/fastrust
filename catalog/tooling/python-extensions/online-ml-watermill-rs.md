# watermill (online statistics in Rust, as River's stats bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings live in River)` · `MIT` · 🟡 stale

> River's online statistics rewritten in Rust; its author's table shows 10-27x over pure Python for quantiles, IQR and moments but 1.5x for a running mean, with three inconsistent rows.

| | |
|---|---|
| **Beats** | River's pure-Python stats module (River is the Python online machine-learning library) |
| **Claimed result** | Total time for 1 million updates from Python, pure-Python River vs Rust binding: Quantile 2.359 vs 0.148 s (15.955x); Peak To Peak 0.216 vs 0.47 s (4.609x as printed); EWMean 0.158 vs 0.105 s (1.512x); EWVar 0.426 vs 0.104 s (4.075x); IQR 4.541 vs 0.169 s (26.846x); Kurtosis 1.785 vs 0.106 s (16.872x); Skewness 1.086 vs 0.105 s (10.354x). Rolling statistics with a window of 1 million and 2 million updates: Rolling Quantile 323.520 vs 77.247 s (4.573x as printed), Rolling IQR 636.528 vs 76.688 s (9.113x as printed). Recomputed from the times, the rolling rows are about 4.2x and 8.3x, and Peak To Peak is about 0.46x (derived from page data) |
| **Workload** | Updating each River statistic one value at a time from Python, 1 million values, once with River's pure-Python implementation and once through PyO3 bindings to watermill; rolling quantile and IQR use a 1-million window over 2 million updates. |
| **Metric** | time |
| **Measured** | 2022-12-23 |
| **Last commit** | 2025-07-31 |
| **Platforms** | Any Rust target; from Python, through River's wheels |
| **Install** | cargo add watermill; Python users get the Rust statistics through pip install river |
| **Links** | [repository](https://github.com/online-ml/watermill.rs) · [documentation](https://docs.rs/watermill) · [benchmark](https://boring-guy.sh/posts/river-rust/) |

## Verdict

The December 2022 table shows real gains for order statistics and higher moments (about 16x for quantile and kurtosis, 27x for IQR), but only 1.5x for an exponentially weighted mean, and three rows don't add up: Peak To Peak lists 0.216 s in Python and 0.47 s in Rust next to a 4.609x improvement (as printed, Rust is slower), rolling quantile 323.520 / 77.247 s is about 4.2x rather than 4.573, and rolling IQR 636.528 / 76.688 s is about 8.3x rather than 9.113. No hardware, versions or benchmark script are given.

**Why tier C:** First-party proof-of-concept numbers in a blog post by the crate's author; no hardware, Python or Rust versions, build flags or benchmark code are published.

## Use it when

- You compute streaming quantiles, IQR, skewness or kurtosis over many values in River
- You need serializable online statistics in a Rust program (watermill derives serde)

## Skip it when

- Your statistics are cheap running sums or means: the post shows 1.5x for EWMean, since the per-call Python overhead remains
- You can batch the data: vectorized NumPy or pandas rolling functions avoid a call per value altogether

## How it is fast

Each statistic is a small Rust struct updated in compiled code instead of a Python object updated in the interpreter; quantiles use the P-square streaming estimator and the rolling quantile and IQR keep a sorted window in Rust. The Python side still crosses the PyO3 boundary on every update, which is why cheap statistics like an exponentially weighted mean gain little.

## What it costs

- River's wheels need a Rust toolchain to build from source
- A call across the Python/Rust boundary per update caps the gain for cheap statistics

## Problems with the evidence

- The table is internally inconsistent: Peak To Peak's printed times (0.216 s vs 0.47 s) contradict its 4.609x, and the two rolling rows' ratios don't match their times
- No hardware, versions, build flags or benchmark script; a single run per statistic is implied
- Measured in December 2022 against River's Python code of the time
- River no longer depends on the watermill crate: its Cargo.toml lists pyo3, bincode, serde and others, and its rust_src carries the statistics directly, so the crate itself sees little use from Python

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Taking this idea forward, I developed the watermill crate (Rust library), which contains the stats module of River implemented in Rust.
>
> — [boring-guy.sh/posts/river-rust/](https://boring-guy.sh/posts/river-rust/)

> Statistics Pure Python (s) Rust binding (s) x times improvement Quantile 2.359 0.148 15.955 Peak To Peak 0.216 0.47 4.609 EWMean 0.158 0.105 1.512 EWVar 0.426 0.104 4.075 IQR 4.541 0.169 26.846 Kurtosis 1.785 0.106 16.872 Skewness 1.086 0.105 10.354 Rolling Quantile 323.520 77.247 4.573 Rolling IQR 636.528 76.688 9.113
>
> — [boring-guy.sh/posts/river-rust/](https://boring-guy.sh/posts/river-rust/)

> The benchmark is the total time to update 1 million of data. For rolling statistics, the window is 1 million and there are 2 million updates.
>
> — [boring-guy.sh/posts/river-rust/](https://boring-guy.sh/posts/river-rust/)

> Dec 23, 2022
>
> — [boring-guy.sh/posts/river-rust/](https://boring-guy.sh/posts/river-rust/)

> **`watermill` is crate 🦀 for Blazingly fast, generic and serializable online statistics.**
>
> — [github.com/online-ml/watermill.rs/blob/48e1f819298f4158b4c5eb634d06…](https://github.com/online-ml/watermill.rs/blob/48e1f819298f4158b4c5eb634d06ae1f485bf57d/README.md)

> [dependencies] pyo3 = "0.29.2" bincode = "1.3.3"
>
> — [github.com/online-ml/river/blob/f9b5e404436a378483bccf3f1bb1d324528…](https://github.com/online-ml/river/blob/f9b5e404436a378483bccf3f1bb1d32452832c58/Cargo.toml)

> // River: blazingly fast, generic and serializable online statistics.
>
> — [github.com/online-ml/river/blob/f9b5e404436a378483bccf3f1bb1d324528…](https://github.com/online-ml/river/blob/f9b5e404436a378483bccf3f1bb1d32452832c58/rust_src/lib.rs)

</details>
