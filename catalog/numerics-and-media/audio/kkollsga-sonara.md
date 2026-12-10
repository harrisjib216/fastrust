# sonara (Rust audio feature extraction for Python, against librosa)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Python bindings via PyO3)` · `MIT` · 🟢 active

> Rust audio-analysis library with a librosa-like Python API that claims about 3-4x faster mel, MFCC, beat and onset extraction than librosa, in rounded and unsourced figures.

| | |
|---|---|
| **Beats** | librosa (Python, NumPy/SciPy FFTs) called with matching parameters for mel spectrograms, MFCCs, beat tracking and onset detection |
| **Claimed result** | vs Python/librosa: Mel spectrogram ~3x; MFCC ~3x; Beat tracking ~4x; Onset detection ~3x; Cold start (first call) ~20-30x; Batch analysis (parallel) ~5x |
| **Workload** | Audio feature extraction from decoded tracks: mel spectrogram, MFCC, beat tracking, onset detection, first-call latency in a fresh process, and multi-file batch analysis |
| **Metric** | Speedup ratio (librosa time / sonara time); the script takes the median of 20 runs after 3 warm-ups |
| **Toolchain** | Release profile with fat LTO, codegen-units=1, opt-level=3; rustc and librosa versions not stated |
| **Last commit** | 2026-08-17 |
| **Platforms** | Python 3.10+ wheels |
| **Install** | pip install sonara |
| **Links** | [repository](https://github.com/kkollsga/sonara) · [benchmark](https://github.com/kkollsga/sonara/blob/15fb81d34e4e6ca856508e5520a84b1a4ab42b6e/README.md) |

## Verdict

The README gives only rounded speedups (~3x mel and MFCC, ~4x beat tracking, ~3x onset, ~5x parallel batch) with no timings, input length, librosa version or CPU, and no saved output from the bundled comparison script. A 3-5x gain is plausible for a fused f32 pipeline with Rayon-parallel frames against librosa's single-threaded f64 NumPy path, but it cannot be checked from what is published, and the ~20-30x cold-start figure is mostly librosa's import and first-call JIT cost rather than analysis speed.

**Why tier C:** First-party. The comparison script (examples/benchmark_vs_librosa.py: 3 warm-ups, median of 20 runs, plus an accuracy check against librosa) is in the repository, but its results are not published; the README table has approximate multipliers only and names no hardware for them (the separate pipeline table says Apple Silicon).

## Use it when

- You extract many spectral and rhythm features per track for playlist or catalog analysis and librosa's per-feature passes and import time dominate
- Short-lived processes or serverless calls where librosa's cold start (imports and first-call compilation) is the bulk of the cost

## Skip it when

- You need f64 results that match librosa bit for bit: sonara computes in f32
- A single feature on a few files, where a ~3x saving on milliseconds does not matter

## How it is fast

One FFT per frame feeds every spectral feature at once (mel, chroma, centroid, contrast and more) without storing a power-spectrum matrix; f32 arithmetic, sparse mel and chroma filterbanks, a cached DCT matrix for MFCCs, Rayon parallelism across frames, and thread-local caches of FFT plans and filterbanks.

## What it costs

- f32 precision throughout, and a fused pipeline that differs in structure from librosa's per-feature functions

## Problems with the evidence

- Approximate multipliers only; no timings, track length, librosa version or CPU for the feature table
- The comparison script exists but its output is not published
- Frame-level Rayon parallelism means part of the gain depends on core count, while librosa runs these paths on one thread
- Cold-start speedup mostly measures Python import and JIT warm-up, not analysis

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> ### Feature benchmarks (vs Python/librosa)  | Feature | Speedup | |---------|---------| | Mel spectrogram | ~3x | | MFCC | ~3x | | Beat tracking | ~4x | | Onset detection | ~3x | | Cold start (first call) | ~20-30x | | **Batch analysis (parallel)** | **~5x** |
>
> — [github.com/kkollsga/sonara/blob/15fb81d34e4e6ca856508e5520a84b1a4ab…](https://github.com/kkollsga/sonara/blob/15fb81d34e4e6ca856508e5520a84b1a4ab42b6e/README.md)

> - **Parallel FFT frames** — rayon parallelism across frames (for signals > 32 frames)
>
> — [github.com/kkollsga/sonara/blob/15fb81d34e4e6ca856508e5520a84b1a4ab…](https://github.com/kkollsga/sonara/blob/15fb81d34e4e6ca856508e5520a84b1a4ab42b6e/README.md)

> N_WARMUP = 3 N_RUNS = 20
>
> — [github.com/kkollsga/sonara/blob/15fb81d34e4e6ca856508e5520a84b1a4ab…](https://github.com/kkollsga/sonara/blob/15fb81d34e4e6ca856508e5520a84b1a4ab42b6e/examples/benchmark_vs_librosa.py)

</details>
