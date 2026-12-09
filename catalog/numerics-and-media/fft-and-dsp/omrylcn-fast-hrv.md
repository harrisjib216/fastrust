# fast-hrv (Rust ECG heart-rate-variability pipeline with a Python binding, against NeuroKit2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust with a PyO3 Python binding (fast-hrv on PyPI)` · `MIT OR Apache-2.0` · 🟢 active

> Rust HRV pipeline matching NeuroKit2's results; its 42-182x headline rests on NeuroKit2 computing extra entropy and fractal metrics, while like-for-like steps run 1-12x faster.

| | |
|---|---|
| **Beats** | NeuroKit2 0.3.0, the usual Python toolbox for ECG cleaning, R-peak detection and HRV metrics |
| **Claimed result** | Full pipeline (clean, peaks, Kubios, nk.hrv): 1 min ECG 34.2 ms vs 0.82 ms (42×), 5 min 433 ms vs 6.0 ms (72×), 30 min 15.3 s vs 105 ms (146×), 60 min 54.8 s vs 300 ms (182×). Per step at 60 min (NeuroKit2 vs fast-hrv, ms): clean 61.015 vs 42.7177, peaks 160.53 vs 13.6898, Kubios 96.706 vs 4.2269, nk.hrv 54442.94 vs 239.8154 (ratios derived from page data) |
| **Workload** | Synthetic 512 Hz ECG (nk.ecg_simulate, 70 bpm) of 1, 5, 30 and 60 minutes: zero-phase cleaning, NeuroKit R-peak detection, Kubios peak correction, time-domain, frequency-domain and all HRV metrics |
| **Metric** | median wall time per step (21 runs up to 5 minutes, 7 beyond; nk.hrv a third as many), one thread |
| **Hardware** | Intel Core i7-9700K |
| **Toolchain** | fast-hrv 0.10.0 (Rust release build); NeuroKit2 0.3.0, NumPy 2.5.5, Python 3.12.3 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Rust crate; Python wheels on PyPI |
| **Install** | pip install fast-hrv (import fast_hrv_rs), or cargo add fast-hrv |
| **Links** | [repository](https://github.com/omrylcn/fast_hrv) · [documentation](https://docs.rs/fast-hrv) · [benchmark](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/img/data/neurokit_benchmark.json) |

## Verdict

The 42-182x pipeline headline is dominated by nk.hrv, which also computes multiscale and fuzzy entropy, MFDFA, Higuchi/Katz and Lempel-Ziv indices that fast-hrv leaves out; that step alone is 27.15 ms of the 34.2 ms at 1 minute and 54.4 s of the 54.8 s at 60 minutes. On the steps that do the same work and agree numerically, the published medians are 1-3x for cleaning (61.0 vs 42.7 ms at 60 minutes), 5-12x for R-peak detection and 23-121x for Kubios artifact correction. Results agree with NeuroKit2 (peaks within 2 samples, RMSSD/SDNN/SampEn to about 1e-14), and the Rust side was timed as a native binary, not through the Python binding.

**Why tier A:** First-party, but the benchmark script, raw JSON with versions, CPU and thread count, and the parity checks are published; the JSON notes a load average of 3-4 on 8 cores during the run.

## Use it when

- You compute standard HRV metrics (time domain, Welch/Lomb frequency, SampEn, DFA) over many short ECG windows and NeuroKit2's per-call overhead dominates
- You need streaming HRV that equals the batch result

## Skip it when

- You need NeuroKit2's complexity measures (multiscale or fuzzy entropy, MFDFA, fractal dimensions, RQA), which fast-hrv does not compute
- Cleaning dominates your workload: it was only 1-3x faster

## How it is fast

Cleaning, peak detection, Kubios correction and the metrics run as straight-line Rust over f64 slices instead of NeuroKit2's pandas and SciPy calls, so short records avoid Python and DataFrame overhead; the all-metrics call also computes a smaller nonlinear set (no multiscale or fuzzy entropy, MFDFA or fractal dimensions), which is where most of the long-record gap comes from.

## What it costs

- Fewer nonlinear metrics than NeuroKit2
- Default frequency method follows Task Force / Kubios practice and differs from NeuroKit2 unless the NeuroKit-compatible preset is used

## Problems with the evidence

- Pipeline totals compare nk.hrv's full metric catalogue with fast-hrv's smaller set
- Rust timings come from a native binary; the Python binding adds call overhead not measured here
- One synthetic ECG per length on a desktop CPU with a load average of 3-4 during the run
- Under 180 s fast-hrv skips LF, so its 1-minute frequency-domain time is not comparable

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Full pipeline time, NeuroKit2 vs fast-hrv 0.10.0: 1 min ECG 34.2 ms vs 0.82 ms (42× faster), 5 min 433 ms vs 6.0 ms (72×), 30 min 15.3 s vs 105 ms (146×), 60 min 54.8 s vs 300 ms (182×)
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/README.md)

> Cleaning, R peaks, Kubios correction and all HRV metrics on a 512 Hz synthetic ECG, one thread, NeuroKit2 0.3.0 vs the Rust crate 0.10.0 (Intel i7-9700K).
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/README.md)

> "cpu": "Intel i7-9700K"
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/img/data/neurokit_benchmark.json)

> "note": "load average about 3-4 on 8 cores during the run (affects both tools)"
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/img/data/neurokit_benchmark.json)

> "neurokit_ms": {     "clean": 61.015
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/img/data/neurokit_benchmark.json)

> "peaks": 160.53
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/img/data/neurokit_benchmark.json)

> "kubios": 96.706
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/img/data/neurokit_benchmark.json)

> "hrv_all": 54442.94
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/img/data/neurokit_benchmark.json)

> "fasthrv_ms": {     "clean": 42.7177,     "peaks": 13.6898,     "kubios": 4.2269,
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/img/data/neurokit_benchmark.json)

> "hrv_all": 239.8154
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/img/data/neurokit_benchmark.json)

> | Multiscale / fuzzy / Shannon entropy | ✗ | ✓ |
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/feature-matrix.md)

> | MFDFA, Higuchi/Katz, Lempel-Ziv | ✗ | ✓ |
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/docs/feature-matrix.md)

>   hrv_all    nk.hrv (time + frequency + nonlinear)  -> hrv
>
> — [github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f649700…](https://github.com/omrylcn/fast_hrv/blob/fc126f6cf9a6a7d4165f591c9c0f6497009a44f9/fast_hrv_rs/tools/neurokit_benchmark.py)

</details>
