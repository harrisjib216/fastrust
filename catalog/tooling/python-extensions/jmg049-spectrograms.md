# spectrograms (FFT-based spectrograms in Rust with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings; realfft or FFTW backends)` · `MIT` · 🟢 active

> Rust spectrogram library for Python; 1.4-1.6x faster than plain NumPy for linear spectrograms and 3-6x for mel/ERB, against the author's naive NumPy references.

| | |
|---|---|
| **Beats** | The author's own 'straightforward' NumPy and SciPy reference implementations of each spectrogram (not librosa or torchaudio) |
| **Claimed result** | Average speedup vs NumPy / SciPy: db 1.363 / 1.755; erb 6.178 / 6.181 (0.601 ms vs 3.713 ms); loghz 3.068 / 2.996; magnitude 1.419 / 2.287; mel 3.506 / 3.406 (0.180 ms vs 0.630 ms); power 1.630 / 2.603 |
| **Workload** | Power, magnitude, dB, mel, log-frequency and ERB spectrograms of 1-second test signals (sines, noise, chirp, impulse); 10 warm-up and 100 timed iterations |
| **Metric** | Mean time per call (ms) |
| **Measured** | 2026-01-28 |
| **Last commit** | 2026-11-26 |
| **Platforms** | CPython wheels; Rust crate |
| **Install** | pip install spectrograms |
| **Links** | [repository](https://github.com/jmg049/spectrograms) · [documentation](https://docs.rs/spectrograms) · [benchmark](https://github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42ed3038de38/PYTHON_BENCHMARK.md) |

## Verdict

Average speedups are 1.4-1.6x over NumPy for plain power, magnitude and dB spectrograms and 3-6x for mel, log-frequency and ERB. The larger figures come from precomputing filterbanks once and applying them as sparse matrices, while the NumPy references rebuild dense filterbanks on every call; the page itself says the NumPy code can be optimized to match. Standard deviations are 60-190% of the means, and the comparison leaves out librosa, the usual Python choice for mel spectrograms.

**Why tier C:** First-party benchmark notebook in the repository; no hardware, Python or rustc versions stated.

## Use it when

- Computing many mel or ERB spectrograms with fixed parameters in Python
- Rust audio code that wants spectrograms with planned FFTs

## Skip it when

- You already cache filterbanks in NumPy or use librosa/torchaudio pipelines that do
- Single linear-frequency spectrograms, where the gain is under 2x

## How it is fast

A plan computes FFT plans and Mel/ERB/log-frequency filterbanks once and applies them as sparse matrices into preallocated buffers, all in Rust; the NumPy references recompute dense filterbanks and allocate on every call.

## What it costs

- Binary wheel dependency
- Parameter conventions may differ from librosa's

## Problems with the evidence

- Baselines are self-written naive NumPy/SciPy, not librosa
- High variance: standard deviations are a large fraction of the means
- No hardware stated

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> **spectrograms** (Rust implementation with Python bindings) against **straightforward NumPy reference implementations** and **SciPy implementations** for common audio spectrogram operations.
>
> — [github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42e…](https://github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42ed3038de38/PYTHON_BENCHMARK.md)

> While the likes of the NumPy implementations *can* be optimized to match spectrograms' performance
>
> — [github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42e…](https://github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42ed3038de38/PYTHON_BENCHMARK.md)

> |db       |0.257    |0.165   |0.350     |0.251    |0.451     |0.366    |1.363               |1.755               |
>
> — [github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42e…](https://github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42ed3038de38/PYTHON_BENCHMARK.md)

> |erb      |0.601    |0.437   |3.713     |2.703    |3.714     |2.723    |6.178               |6.181               |
>
> — [github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42e…](https://github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42ed3038de38/PYTHON_BENCHMARK.md)

> |loghz    |0.178    |0.149   |0.547     |0.998    |0.534     |0.965    |3.068               |2.996               |
>
> — [github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42e…](https://github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42ed3038de38/PYTHON_BENCHMARK.md)

> |magnitude|0.140    |0.089   |0.198     |0.133    |0.319     |0.277    |1.419               |2.287               |
>
> — [github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42e…](https://github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42ed3038de38/PYTHON_BENCHMARK.md)

> |mel      |0.180    |0.139   |0.630     |0.851    |0.612     |0.801    |3.506               |3.406               |
>
> — [github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42e…](https://github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42ed3038de38/PYTHON_BENCHMARK.md)

> |power    |0.126    |0.082   |0.205     |0.141    |0.327     |0.288    |1.630               |2.603               |
>
> — [github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42e…](https://github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42ed3038de38/PYTHON_BENCHMARK.md)

> - Runtime filterbank computation - Dense matrix operations - Per-call memory allocation
>
> — [github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42e…](https://github.com/jmg049/spectrograms/blob/9fc4453af5e7234d247c4b94e90e42ed3038de38/PYTHON_BENCHMARK.md)

</details>
