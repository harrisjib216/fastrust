# changeforest (random-forest multiple change point detection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core with Python and R bindings` · `BSD-3-Clause` · 🟢 active

> Rust random-forest change point detector for Python and R; 2.6 s where R's ecp takes 5356 s on a 13,611-observation data set, and the most accurate method in its study.

| | |
|---|---|
| **Beats** | The R package ecp (e.divisive energy-distance change points), plus KCP from the Python package ruptures, MultiRank and MNWBS |
| **Claimed result** | Average seconds on Dry Beans (n=13611, d=16): changeforest 2.6, ecp 5356, kcp 31, changeknn 24; Wine: 0.89 vs ecp 741, kcp 6.6; Abalone: 0.86 vs ecp 386, kcp 2.5; Iris: 0.03 vs kcp 0.02 |
| **Workload** | Multiple change point detection on simulated multivariate data sets built from classification data (CIM, CIC, Dirichlet, Iris, Glass, Breast Cancer, Abalone, Wine, Dry Beans; n from 150 to 13,611, d up to 20). |
| **Metric** | time |
| **Hardware** | 8 Intel Xeon 2.3 GHz cores, 4 GB RAM per core |
| **Measured** | 2023-08 |
| **Last commit** | 2025-11-09 |
| **Platforms** | Linux, macOS, Windows (conda-forge and PyPI packages, R package) |
| **Install** | pip install changeforest, conda install -c conda-forge changeforest (R: r-changeforest; Rust: cargo add changeforest) |
| **Links** | [repository](https://github.com/mlondschien/changeforest) · [documentation](https://docs.rs/changeforest) · [benchmark](https://arxiv.org/html/2205.04997v2) |

## Verdict

In the paper's simulations changeforest is the fastest nonparametric multivariate method on large data and also the most accurate overall. On Dry Beans (n=13,611, d=16) it averages 2.6 s against 5356 s for ecp and 31 s for KCP (ruptures); MNWBS did not finish. It scales roughly linearly while the others scale quadratically or worse. The gain is mostly algorithmic: binary segmentation with a two-step search, and only a handful of random-forest fits. On small data sets KCP is as fast or faster (0.02 vs 0.03 s on Iris).

**Why tier C:** First-party; the simulation code is public and the machine is described, but no package versions or toolchain are given.

## Use it when

- Nonparametric multiple change point detection on multivariate data with thousands of observations or more
- You want one implementation callable from Python and R

## Skip it when

- Very small data sets, where KCP from ruptures is as fast
- Pure mean shifts, where a parametric change-in-mean method is orders of magnitude faster

## How it is fast

A classifier log-likelihood ratio is estimated from out-of-bag random-forest predictions, and a two-step search inside binary segmentation needs only a few forest fits per split instead of a grid search; significance uses a pseudo-permutation of predictions rather than refitting. ecp instead computes energy distances with permutation tests.

## What it costs

- Random-forest based: results depend on forest hyperparameters (the paper finds low sensitivity)

## Problems with the evidence

- First-party benchmark; versions of the competing packages are not given
- The speedup comes from a different algorithm, not from reimplementing ecp in Rust

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Table 2: Average computation times in seconds on 8 Intel Xeon 2.3 GHz cores. CIM CIC Dirichlet Iris Glass Breast Abalone Wine Dry Cancer Beans n , d n,d 600, 5 600, 5 1000, 20 150, 4 214, 8 699, 9 4066, 9 6462, 12 13611, 16
>
> — [arxiv.org/html/2205.04997v2](https://arxiv.org/html/2205.04997v2)

> changeknn 0.04 0.04 0.15 <0.01 0.01 0.05 1.8 4.7 24 ecp 4.2 4.5 18 0.37 0.72 4.3 386 741 5356 kcp 0.08 0.09 0.18 0.02 0.04 0.10 2.5 6.6 31 multirank 0.77 0.91 2.1 0.10 0.17 1.0 34 90 mnwbs 2132 2143 14261 115 207 3211 changeforest 0.08 0.10 0.43 0.03 0.06 0.07 0.86 0.89 2.6
>
> — [arxiv.org/html/2205.04997v2](https://arxiv.org/html/2205.04997v2)

> changeforest is the fastest nonparametric method on the dry beans simulation setup, requiring around 2.6 seconds on average. On the other hand, MNWBS and ECP are prohibitively slow.
>
> — [arxiv.org/html/2205.04997v2](https://arxiv.org/html/2205.04997v2)

> For both change in mean and changeforest , time complexity appears to scale approximately linear in the number of observations. Meanwhile, changeKNN, MultiRank, KCP, and MNWBS scale approximately quadratic, while ECP appears to have worse than quadratic time complexity.
>
> — [arxiv.org/html/2205.04997v2](https://arxiv.org/html/2205.04997v2)

> An implementation of ECP is available through the R -package ecp ( James and Matteson, 2015 ) , which we use in the simulations.
>
> — [arxiv.org/html/2205.04997v2](https://arxiv.org/html/2205.04997v2)

> An efficient implementation can be found in the Python package ruptures ( Truong et al., 2020 ) .
>
> — [arxiv.org/html/2205.04997v2](https://arxiv.org/html/2205.04997v2)

</details>
