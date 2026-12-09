# fastDigest (t-digest quantile sketches, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> A Rust t-digest for Python; builds a 1M-value digest and estimates the median 480x faster than the pure-Python tdigest package and 3.3x faster than pytdigest.

| | |
|---|---|
| **Beats** | tdigest (CamDavidsonPilon/tdigest, pure Python); pytdigest (C core with NumPy) |
| **Claimed result** | Construct a digest of 1,000,000 values and estimate the median: tdigest 9,773 ms (1x), pytdigest 66 ms (148x), fastdigest 20 ms (480x) |
| **Workload** | Construct a t-digest of 1,000,000 uniformly distributed random values and estimate the median, average of 10 consecutive runs. |
| **Metric** | time |
| **Hardware** | MacBook Pro (Apple M4 Pro) |
| **OS** | macOS 15.7.2 Sequoia |
| **Toolchain** | CPython 3.12.12 |
| **Last commit** | 2026-11-15 |
| **Platforms** | CPython 3.10+ wheels |
| **Install** | pip install fastdigest |
| **Links** | [repository](https://github.com/moritzmucha/fastdigest) · [documentation](https://pypi.org/project/fastdigest/) · [benchmark](https://github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d14c04fc7594f/README.md) |

## Verdict

Building a t-digest from 1,000,000 values and estimating the median took 20 ms with fastDigest against 9,773 ms with the pure-Python tdigest package (480x) and 66 ms with the C-backed pytdigest (about 3.3x). 'Up to hundreds of times faster than other Python implementations' holds against tdigest; the gap to the compiled alternative is a few times, not hundreds.

**Why tier C:** First-party; the benchmark script is in the repository and the machine and Python version are stated, but the table is the average of ten runs of a single task, with no library versions.

## Use it when

- You compute streaming or mergeable percentiles (latency p99, data profiling) from Python over large or many datasets
- You are migrating from tdigest: fastDigest reads tdigest's dicts and keeps a similar API

## Skip it when

- Data fits in memory and an exact numpy.percentile is fast enough

## How it is fast

Values are buffered and merged into centroids in Rust in batches, so the per-value work (insertion, compression, centroid search) never runs in the interpreter; the tdigest package does that per value in Python over a balanced tree of centroids.

## What it costs

- A compiled dependency
- Approximate quantiles, as with any t-digest

## Problems with the evidence

- First-party, one task, one machine
- The comparison with pytdigest (148x vs tdigest) shows a compiled alternative already gets most of the gain; fastDigest's lead over it is about 3.3x (derived from page data)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> - **Blazing fast**: Rust-powered performance, up to hundreds of times faster than other Python implementations.
>
> — [github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d…](https://github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d14c04fc7594f/README.md)

> - *Task:* Construct a digest of 1,000,000 uniformly distributed random values and estimate their median (average of 10 consecutive runs). - *Test environment:* Python 3.12.12, MacBook Pro (M4 Pro), macOS 15.7.2 Sequoia
>
> — [github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d…](https://github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d14c04fc7594f/README.md)

> | tdigest            | 9,773     | 1x             |
>
> — [github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d…](https://github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d14c04fc7594f/README.md)

> | pytdigest          | 66        | 148x           |
>
> — [github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d…](https://github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d14c04fc7594f/README.md)

> | **fastdigest**     | **20**    | **480x**       |
>
> — [github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d…](https://github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d14c04fc7594f/README.md)

> N = 1_000_000  # size of the dataset
>
> — [github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d…](https://github.com/moritzmucha/fastdigest/blob/34d322f073e48eadcf3c54ec112d14c04fc7594f/benchmark.py)

</details>
