# FrankenPandas (Rust reimplementation of the pandas API, against pandas)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings in progress)` · `MIT with an OpenAI/Anthropic rider (custom terms)` · 🟢 active

> Rust clone of the pandas API: about 4x faster than pandas on the benchmark lanes that passed its gate, timed from Rust, not through its Python binding.

| | |
|---|---|
| **Beats** | pandas 2.2.3 called from Python |
| **Claimed result** | Certified census vs pandas 2.2.3: overall geomean 3.970x over 146 certified lanes (of 364); strings 7.295x, groupby 4.718x (9 of 90 lanes certified); worst certified loss df_transpose_full_materialize 0.004x |
| **Workload** | Workloads across DataFrame ops, datetime, groupby, indexing, IO, joins, rolling windows and strings at 10k-10M rows |
| **Metric** | pandas time divided by FrankenPandas time (median, bootstrap CI), geometric mean over certified lanes |
| **OS** | Linux |
| **Toolchain** | release-perf profile (LTO, opt-level 3); pandas 2.2.3 |
| **Measured** | 2026-09-24 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Rust crate; Python wheels built with maturin |
| **Install** | cargo add frankenpandas |
| **Links** | [repository](https://github.com/Dicklesworthstone/frankenpandas) · [documentation](https://docs.rs/frankenpandas) · [benchmark](https://github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d930600d66a5da4d1bcdd776133/artifacts/perf/SCORECARD.md) |

## Verdict

The 3.970x geomean is real but narrow: it covers the 146 of 364 benchmark lanes that passed the statistical gate (the rest are counted, not averaged), times the Rust library from a Rust binary against pandas called from Python, and some wins pit multi-threaded FrankenPandas against single-threaded pandas. The Python binding a pandas user would actually swap in is not what is timed and is not yet a drop-in replacement, and certified losses include transpose at 0.004x.

**Why tier C:** First-party; the harness and committed result rows are public and gated by A/A nulls and bootstrap CIs, but the hardware is not named (rows come from local and remote VPS workers) and the comparison crosses languages.

## Use it when

- You want pandas semantics (index alignment, MultiIndex, pandas dtype rules) in a Rust program
- Rust services porting pandas-based logic

## Skip it when

- You plan to swap it into Python code: the binding is partial and its speed isn't measured
- Transpose- or .values-heavy code, which it measured hundreds of times slower
- You can adopt Polars or DuckDB instead

## How it is fast

Columns are stored as typed arrays with bitpacked null masks, index alignment is planned once before execution, group-bys use dense integer paths where keys allow, and kernels run as compiled Rust (some with Rayon threads) rather than through pandas' Python dispatch and object-dtype fallbacks.

## What it costs

- API breadth is huge and behaviour parity is still being established case by case

## Problems with the evidence

- Only 146 of 364 lanes are certified; undecidable and high-variance lanes are excluded from the geomean
- Rust binary against pandas in Python, so Python call overhead is in the baseline
- Some wins use several threads against single-threaded pandas
- Custom licence rider restricts some AI-company use

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - Bench corpus: 916 files, 1351 rows, 364 lanes; newest row 2026-09-09. - Certified lanes: **146** (oldest certified row still standing: 2026-08-06). - Overall certified geomean: **3.970x**.
>
> — [github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d93060…](https://github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d930600d66a5da4d1bcdd776133/artifacts/perf/SCORECARD.md)

> | groupby | 90 | 9 | 4.718x | 1.502x | 16.757x | 0 | FASTER 57, DROPPED_HIGH_CV 29, NULL_UNDECIDABLE 3, PARITY 1 |
>
> — [github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d93060…](https://github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d930600d66a5da4d1bcdd776133/artifacts/perf/SCORECARD.md)

> | strings | 24 | 13 | 7.295x | 1.357x | 46.687x | 0 | FASTER 20, NULL_UNDECIDABLE 4 |
>
> — [github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d93060…](https://github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d930600d66a5da4d1bcdd776133/artifacts/perf/SCORECARD.md)

> | 0.004x | dataframe_ops | `df_transpose_full_materialize` | 100k | float64 | 1 | 1 | `48f20936bf52` | 2026-08-28 |  |
>
> — [github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d93060…](https://github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d930600d66a5da4d1bcdd776133/artifacts/perf/SCORECARD.md)

> A win with FP on 8 threads against pandas on 1 is a real engine comparison, but not a single-threaded one
>
> — [github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d93060…](https://github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d930600d66a5da4d1bcdd776133/artifacts/perf/SCORECARD.md)

> Rows that failed the gate (NULL_UNDECIDABLE, DROPPED_HIGH_CV, CONTRACT_INVALID) are **counted, not averaged**.
>
> — [github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d93060…](https://github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d930600d66a5da4d1bcdd776133/artifacts/perf/SCORECARD.md)

> Runs identical workloads on both FrankenPandas (Rust, release-perf) and pandas 2.2.3
>
> — [github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d93060…](https://github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d930600d66a5da4d1bcdd776133/benches/vs_pandas_harness.py)

> it is not yet a drop-in replacement (the member coverage is counted by name, and behavioral parity is measured case by case in a differential pytest suite against pandas 2.2.3)
>
> — [github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d93060…](https://github.com/Dicklesworthstone/frankenpandas/blob/9757ebb966988d930600d66a5da4d1bcdd776133/README.md)

</details>
