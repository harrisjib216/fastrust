# ohe-rs (one-hot encoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust one-hot encoder for Python that is 15-35x faster than scikit-learn's OneHotEncoder on 10M rows, about 5-7x of it on one thread.

| | |
|---|---|
| **Beats** | scikit-learn OneHotEncoder (sparse output) |
| **Claimed result** | End to end, 10M rows: K = 10 26 ms vs 381 ms (15x); K = 1,000 21 ms vs 740 ms (35x); K = 100,000 56 ms vs 1,310 ms (23x); single-thread 58 ms and 273 ms, about 6.6x and 4.8x over scikit-learn (derived from page data) |
| **Workload** | Category discovery plus one-hot encoding of 10M rows at cardinality 10 to 100,000 |
| **Metric** | Median wall time of 7 repeats |
| **Hardware** | 2x Intel Xeon Gold 6542Y (80 cores), 504 GB RAM, NVIDIA L4 |
| **OS** | Linux |
| **Toolchain** | 80 rayon threads, uint8 output |
| **Last commit** | 2026-04-16 |
| **Platforms** | Python 3.9+ wheels; optional CUDA |
| **Install** | pip install ohe-rs (or conda install -c bioconda ohe-rs) |
| **Links** | [repository](https://github.com/genpat-it/ohe-rs) · [benchmark](https://github.com/genpat-it/ohe-rs/blob/c0635759e4ec24aa801a25548b9d5c71ae0e350a/README.md) |

## Verdict

With 80 threads on 10M rows the table gives 26 ms vs 381 ms (15x) to 21 ms vs 740 ms (35x); the thread-scaling table shows 58 ms on one thread at K=10 and 273 ms at K=100,000, so about 5-7x of the gain survives without parallelism (derived). Medians of 7 with warm-up excluded, on a large server.

**Why tier C:** First-party, with benchmark scripts (benchmark.py, benchmark_threads.py) and the machine named, but no library versions.

## Use it when

- You one-hot encode tens of millions of rows or thousands of genomic loci

## Skip it when

- You need the scikit-learn transformer API inside a Pipeline

## How it is fast

Per-thread FxHashMap category discovery merged globally, direct CSR construction at about 13 bytes per row, and zero-copy NumPy hand-off through PyO3.

## Problems with the evidence

- Headline uses 80 threads against single-threaded scikit-learn
- Performance degrades beyond 16 threads on the test machine

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> **Machine:** 2x Intel Xeon Gold 6542Y (80 cores), 504 GB RAM, NVIDIA L4 (24 GB), Linux. **Protocol:** 10M rows, warm-up excluded, GC disabled, 7 repeats (median), uint8 output, 80 rayon threads.
>
> — [github.com/genpat-it/ohe-rs/blob/c0635759e4ec24aa801a25548b9d5c71ae…](https://github.com/genpat-it/ohe-rs/blob/c0635759e4ec24aa801a25548b9d5c71ae0e350a/README.md)

> | K = 10 | **26 ms** (387 M rows/s) | 381 ms | **15x** | | K = 1,000 | **21 ms** (468 M rows/s) | 740 ms | **35x** | | K = 100,000 | **56 ms** (179 M rows/s) | 1,310 ms | **23x** |
>
> — [github.com/genpat-it/ohe-rs/blob/c0635759e4ec24aa801a25548b9d5c71ae…](https://github.com/genpat-it/ohe-rs/blob/c0635759e4ec24aa801a25548b9d5c71ae0e350a/README.md)

> | 1 | 58 ms | 273 ms | 24 ms |
>
> — [github.com/genpat-it/ohe-rs/blob/c0635759e4ec24aa801a25548b9d5c71ae…](https://github.com/genpat-it/ohe-rs/blob/c0635759e4ec24aa801a25548b9d5c71ae0e350a/README.md)

</details>
