# varlingam-rs (LiNGAM causal discovery, against Python lingam)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (nalgebra, rayon) with PyO3 Python bindings` · `MIT OR Apache-2.0` · 🟡 stale

> Rust rewrite of Python lingam's VarLiNGAM, DirectLiNGAM and RCD, claiming 15-50x speedups with no published benchmark code.

| | |
|---|---|
| **Beats** | The Python lingam package 1.8.3 (VARLiNGAM, DirectLiNGAM) |
| **Claimed result** | Apple M2 Pro, Python lingam vs varlingam-rs: 3 vars/200 samples 180ms vs 12ms (15x); 5 vars/500 samples 850ms vs 45ms (19x); 10 vars/1000 samples 4.2s vs 180ms (23x); bootstrap (100 resamples) 42s vs 1.8s (23x); 20 vars/2000 samples 35s vs 700ms (50x). Headline: 14-50x faster |
| **Workload** | VarLiNGAM causal discovery on multivariate time series of 3 to 20 variables and 200 to 2,000 samples, plus a 100-resample bootstrap |
| **Metric** | wall time per fit |
| **Hardware** | Apple M2 Pro |
| **OS** | macOS |
| **Last commit** | 2026-02-17 |
| **Platforms** | Any Rust target; Python bindings built from source with maturin (no PyPI or crates.io release) |
| **Install** | git clone https://github.com/edy-os/varlingam-rs && cd varlingam-rs && maturin develop --release |
| **Links** | [repository](https://github.com/edy-os/varlingam-rs) · [benchmark](https://github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe5c11bc30a/README.md) |

## Verdict

The README reports 15x-50x over lingam 1.8.3 on an M2 Pro (for example 20 variables and 2,000 samples, 35 s vs 700 ms), but the repository contains no benchmark script, no Python-side harness and no accuracy comparison against lingam, so neither the timings nor the 'same accuracy' claim can be reproduced. The numbers are rounded, the headline's 14x does not appear in the table (smallest row 15x), and the bootstrap row likely benefits from rayon parallelism against single-threaded Python.

**Why tier C:** First-party table with the lingam version and CPU named, but no benchmark code, run counts or toolchain in the repository.

## Use it when

- VarLiNGAM on larger variable counts or many bootstrap resamples is too slow in Python and you can validate results against lingam yourself

## Skip it when

- You need lingam's full algorithm set or a maintained, published package

## How it is fast

Compiled linear algebra on nalgebra instead of NumPy calls from Python loops, with rayon parallelising bootstrap resamples and per-variable regressions.

## Problems with the evidence

- No benchmark harness or accuracy comparison in the repository
- Rounded timings from a single machine
- Not on PyPI or crates.io; build from source

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> **High-performance causal discovery for time series. 14-50x faster than Python.**
>
> — [github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe…](https://github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe5c11bc30a/README.md)

> `varlingam-rs` is a ground-up Rust rewrite. Same algorithms, same accuracy, 14-50x faster.
>
> — [github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe…](https://github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe5c11bc30a/README.md)

> Benchmarked against Python `lingam` 1.8.3 on Apple M2 Pro:
>
> — [github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe…](https://github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe5c11bc30a/README.md)

> | 3 vars, 200 samples | 180ms | 12ms | **15x** | | 5 vars, 500 samples | 850ms | 45ms | **19x** | | 10 vars, 1000 samples | 4.2s | 180ms | **23x** | | Bootstrap (100 resamples) | 42s | 1.8s | **23x** | | 20 vars, 2000 samples | 35s | 700ms | **50x** |
>
> — [github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe…](https://github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe5c11bc30a/README.md)

> maturin develop --release
>
> — [github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe…](https://github.com/edy-os/varlingam-rs/blob/ec09309293ad57c2d4a95d20d8f15fe5c11bc30a/README.md)

</details>
