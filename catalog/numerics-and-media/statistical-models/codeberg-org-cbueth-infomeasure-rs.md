# infomeasure-rs (information-theoretic measures and estimators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust port of the infomeasure entropy/MI/transfer-entropy estimators; single-threaded it averages 9.3x faster than the Python reference and 3.7-34.5x faster than JIDT per measure.

| | |
|---|---|
| **Beats** | The Python infomeasure 0.6.3 reference package, and JIDT 1.6.1 (Java Information Dynamics Toolkit), plus pyinform, pyitlib, dit and other Python/Julia/R packages |
| **Claimed result** | Geometric-mean speed-up of infomeasure-rs, single thread: vs infomeasure (Python) 9.3x over 1320 configurations (discrete entropy 50.9, KL entropy 3.34, Gaussian-kernel entropy 1.68, discrete MI 244, discrete TE 375); vs JIDT discrete entropy 7.44, KL entropy 34.5, discrete MI 8.58, KSG MI 6.41, KSG CMI 5.10, discrete CMI 3.66; vs pyitlib 652 (discrete entropy); vs dit 727 |
| **Workload** | Entropy, mutual information, conditional MI, transfer entropy and conditional TE with discrete, k-nearest-neighbour (KL/KSG), box-kernel and Gaussian-kernel estimators on identical generated data, one CPU core, computation only. |
| **Metric** | time |
| **Toolchain** | infomeasure-rs 0.5.0; Python 3.12; JIDT 1.6.1, pyinform 0.2.0, pyitlib 0.3.1, dit 2.2; all with one thread |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Any Rust target; optional GPU path through wgpu and a Rayon multi-threaded path |
| **Install** | cargo add infomeasure |
| **Links** | [repository](https://codeberg.org/cbueth/infomeasure-rs) · [documentation](https://docs.rs/infomeasure) · [benchmark](https://arxiv.org/html/2610.27951v2) |

## Verdict

The infomeasure-rs paper times every package on the same data on one CPU core. Over 1320 matched configurations it is a geometric-mean 9.3x faster than the Python reference and faster in 99.8% of them; per family the margin ranges from 1.68x (Gaussian kernel entropy) to 375x (discrete transfer entropy). Against JIDT, the established Java toolkit, it is 3.66x-34.5x faster depending on measure and estimator, though JIDT is marginally ahead for discrete entropy at alphabet sizes of about 10-25. Packages such as pyitlib and dit are hundreds of times slower.

**Why tier C:** First-party (single author of both the Rust and Python packages); the harness and per-configuration results are public and package versions are listed, but the CPU for the cross-package run is not stated.

## Use it when

- You estimate entropy, mutual or transfer information over many configurations or surrogate tests
- You need discrete or ordinal estimators, where the gain over Python is largest

## Skip it when

- Gaussian-kernel estimators on small data, where the gain over the Python reference is under 2x
- You already use JIDT for discrete entropy with alphabets of 10-25 symbols, where JIDT was marginally ahead

## How it is fast

Estimators are monomorphized Rust over ndarray with a k-d tree (kiddo) for nearest-neighbour counts, instead of Python with NumPy/SciPy calls per step; discrete estimators avoid per-symbol Python overhead, which is where the 50-375x margins are. Optional Rayon and GPU paths add a further 33.5-200x on kernel estimators.

## What it costs

- A Rust crate: Python users keep the Python package, which stays the reference implementation

## Problems with the evidence

- First-party benchmark by the author of both packages
- The cross-package machine is not stated (runs in the project's CI); the GPU and scaling runs used an Apple M4 Pro
- Geometric means over each package's shared configurations, so rows are not comparable with each other

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Across 1320 matched configurations, infomeasure-rs is a geometric-mean 9.3 ± ± 0.9 9.3\pm\pm 0.9 times faster than the Python reference on a single thread; that is, it needs 0.107 ± ± 0.010 0.107\pm\pm 0.010 of the reference runtime, and it is faster in 99.8% of them.
>
> — [arxiv.org/html/2610.27951v2](https://arxiv.org/html/2610.27951v2)

> Entropy MI CMI TE CTE Package Disc. KL Box Gauss Disc. KSG Box Gauss Disc. KSG Box Gauss Disc. KSG Box Gauss Disc. KSG Box Gauss infomeasure (Python) 50.9 3.34 3.58 1.68 244 22.9 5.00 1.68 120 32.4 7.79 1.67 375 7.55 7.86 1.69 282 7.67 11.9 1.64 JIDT 7.44 34.5 24.9 – 8.58 6.41 21.0 – 3.66 5.10 – – 7.21 4.44 11.0 – 4.71 4.90 – –
>
> — [arxiv.org/html/2610.27951v2](https://arxiv.org/html/2610.27951v2)

> pyitlib 652 – – – 1098 – – – 324 – – – – – – – – – – – DiscreteEntropy.jl 55.4 – – – 75.1 – – – – – – – – – – – – – – – dit 727
>
> — [arxiv.org/html/2610.27951v2](https://arxiv.org/html/2610.27951v2)

> This is the one view where a competitor is marginally ahead, with JIDT for alphabet sizes around ten to twenty-five.
>
> — [arxiv.org/html/2610.27951v2](https://arxiv.org/html/2610.27951v2)

> Every package is run on exactly the same data, with the same parameters, on a single CPU core, and only the computation of the measure itself is timed.
>
> — [arxiv.org/html/2610.27951v2](https://arxiv.org/html/2610.27951v2)

> The compared versions were infomeasure (Python) 0.6.3, infomeasure-rs 0.5.0, JIDT 1.6.1, PyInform 0.2.0, pyitlib 0.3.1, dit 2.2
>
> — [arxiv.org/html/2610.27951v2](https://arxiv.org/html/2610.27951v2)

> Enabling the GPU makes it a further factor of 33.5 to 200 faster than the single-thread CPU path.
>
> — [arxiv.org/html/2610.27951v2](https://arxiv.org/html/2610.27951v2)

> | An order of magnitude faster on average, up to >100× on discrete/ordinal | Flexible, scriptable interface |
>
> — [codeberg.org/cbueth/infomeasure-rs/raw/commit/25eda30b326a72db9171e…](https://codeberg.org/cbueth/infomeasure-rs/raw/commit/25eda30b326a72db9171ebe765cbf23c0debfd1a/README.md)

</details>
