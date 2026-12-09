# FlowState (Rust as-of joins and streaming temporal alignment, PyPI: flowstate-asof)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, Arrow)` · `Apache-2.0` · 🟢 active

> A Rust as-of join and streaming alignment library that beats pandas merge_asof 4-6x but is about 1.4x slower than Polars, as its README says.

| | |
|---|---|
| **Beats** | pandas merge_asof and Polars join_asof |
| **Claimed result** | 1M × 500K: FlowState 12.3 ms vs pandas 74.8 ms, Polars 8.7 ms; 10M × 5M: 182.1 vs 756.8 ms, Polars 128.7 ms (FlowState 0.71x vs polars) |
| **Workload** | Backward grouped as-of join, 1,000 symbols, synthetic quotes, inputs sorted by timestamp |
| **Metric** | ms, median of 5 runs |
| **Hardware** | Apple M4 (10 cores, 32 GB) |
| **OS** | macOS 26.6 |
| **Toolchain** | Python 3.14.3, rustc 1.94.0; Polars 1.38.1, pandas 3.0.6, pyarrow 23.0.1 |
| **Measured** | 2026-10-04 |
| **Last commit** | 2026-11-12 |
| **Platforms** | CPython wheels |
| **Install** | pip install flowstate-asof |
| **Links** | [repository](https://github.com/ryanjhamby/flowstate) · [documentation](https://pypi.org/project/flowstate-asof/) · [benchmark](https://github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cbfa32575be0/README.md) |

## Verdict

The README table matches the committed output.log: on a backward grouped as-of join with 1,000 symbols, FlowState takes 12.3 ms vs pandas merge_asof 74.8 ms at 1M × 500K rows and 182.1 vs 756.8 ms at 10M × 5M. That is about 6x and 4x faster than pandas (derived from page data), with every engine's output checked against Polars before timing. Polars is faster than FlowState in both rows (8.7 and 128.7 ms; 0.71x in the log), and the README says so plainly. It also says an earlier 1.8x-over-Polars claim was withdrawn because it could not be reproduced. The data is synthetic random-walk quotes; the timings are medians of 5 runs after 2 warm-ups on an Apple M4. Multi-stream alignment and the streaming join, which the authors give as the project's real value, have no published speed comparison.

**Why tier A:** First-party, with a reproduce script, committed raw output with environment (rustc 1.94.0, library versions) and stated hardware.

## Use it when

- You need watermark-based streaming alignment or partitioned replay around as-of joins

## Skip it when

- You only need a fast batch as-of join (Polars was faster)

## How it is fast

Runs grouped as-of joins in a Rust kernel over Arrow columns instead of pandas' merge_asof path.

## What it costs

- Early 0.1.0 release

## Problems with the evidence

- Synthetic data
- Polars faster on the headline workload
- No published numbers for streaming features

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | 1M × 500K | **8.7 ms** | 12.3 ms | 74.8 ms |
>
> — [github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cb…](https://github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cbfa32575be0/README.md)

> | 10M × 5M | **128.7 ms** | 182.1 ms | 756.8 ms |
>
> — [github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cb…](https://github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cbfa32575be0/README.md)

> **On this workload Polars is about 1.4x faster than FlowState** and both are 6–8x faster than
>
> — [github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cb…](https://github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cbfa32575be0/README.md)

> Earlier README numbers claiming a 1.8x lead over Polars could not be reproduced
>
> — [github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cb…](https://github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cbfa32575be0/README.md)

> Measured 2026-10-04 on **Apple M4 (10 cores, 32 GB)**, macOS 26.6, Python 3.14.3,
>
> — [github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cb…](https://github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cbfa32575be0/README.md)

> flowstate       182.1 ms   (0.71x vs polars)
>
> — [github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cb…](https://github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cbfa32575be0/results/2026-10-04-1729-asof-join-vs-polars-pandas/output.log)

> rustc: rustc 1.94.0
>
> — [github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cb…](https://github.com/ryanjhamby/flowstate/blob/4da94dffd3dd255ada211414f7f6cbfa32575be0/results/2026-10-04-1729-asof-join-vs-polars-pandas/env.txt)

</details>
