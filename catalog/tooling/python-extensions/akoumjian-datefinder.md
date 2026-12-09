# datefinder 1.x (date extraction from text, Rust v2 engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Python API over a Rust (PyO3) kernel, rust/datefinder-kernel` · `MIT` · 🟢 active

> Python date-in-text extractor whose 1.0 Rust engine is 7.5-12.9x faster than its old pure-Python engine and 21-767x faster than dateparser's search_dates in its own benchmark.

| | |
|---|---|
| **Beats** | datefinder's original pure-Python engine (find_dates_legacy) and dateparser's search_dates |
| **Claimed result** | Medians, v2 vs legacy vs dateparser: core_corpus (498 bytes) 0.000236 s vs 0.003042 s (12.91x) vs 0.180596 s (766.74x); seattle_html_76k (74,838 bytes) 0.037436 s vs 0.281466 s (7.52x) vs 0.771712 s (20.61x); test_data_560k (552,301 bytes) 0.239391 s vs 2.840845 s (11.87x) |
| **Workload** | Extracting all dates from three text corpora (a 498-byte core corpus, a 76 KB Seattle HTML page and a 560 KB test-data file) with datefinder.extract (v2), find_dates_legacy, dateparser.search.search_dates and a Duckling HTTP server; median of repeated runs. |
| **Metric** | median wall time per corpus |
| **Measured** | 2026-03-19 |
| **Last commit** | 2026-03-25 |
| **Platforms** | Prebuilt wheels; other platforms build from source with a Rust toolchain |
| **Install** | pip install datefinder |
| **Links** | [repository](https://github.com/akoumjian/datefinder) · [documentation](https://pypi.org/project/datefinder/) · [benchmark](https://github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f2848fe8ccaf5/bench/benchmark_results.md) |

## Verdict

The committed benchmark table has the Rust v2 engine 7.52x-12.91x faster than the legacy pure-Python engine on three corpora and 20.61x-766.74x faster than dateparser.search_dates on two. The engines do not return the same matches, so these are speeds for related, not identical, jobs.

**Why tier C:** First-party; the harness (bench/bench_readme_compare.py) and raw results are committed, but no hardware, OS or Python version is recorded and the README calls the numbers directional.

## Use it when

- You scan large amounts of free text or HTML for dates from Python
- You used datefinder 0.x or dateparser.search_dates and the extraction step dominates

## Skip it when

- You need the old engine's exact matches: v2 changes behaviour, which is why find_dates_legacy is kept
- You need relative or duration expressions that dateparser or Duckling handle and v2 does not target

## How it is fast

Candidate date spans are found and parsed in a compiled Rust kernel in one pass over the text, rather than by the legacy engine's large Python regular expression followed by dateutil parsing of every candidate.

## What it costs

- Native wheels; a source build needs Rust
- Behaviour differs from 0.x; migration goes through find_dates_legacy or find_dates_compat

## Problems with the evidence

- No machine or Python version recorded; the README says to treat the results as directional
- Match counts differ across engines, so the comparison is not like-for-like output
- dateparser and Duckling were not run on the 560 KB corpus

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> # Benchmark Results (2026-03-19 17:48:32Z)
>
> — [github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f28…](https://github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f2848fe8ccaf5/bench/benchmark_results.md)

> | core_corpus | 498 | 0.000236 | 0.003042 | 0.180596 | 0.050266 | 12.91x | 766.74x | 213.41x |
>
> — [github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f28…](https://github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f2848fe8ccaf5/bench/benchmark_results.md)

> | seattle_html_76k | 74838 | 0.037436 | 0.281466 | 0.771712 | 25.353595 | 7.52x | 20.61x | 677.24x |
>
> — [github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f28…](https://github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f2848fe8ccaf5/bench/benchmark_results.md)

> | test_data_560k | 552301 | 0.239391 | 2.840845 | n/a | n/a | 11.87x | n/a | n/a |
>
> — [github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f28…](https://github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f2848fe8ccaf5/bench/benchmark_results.md)

> - `legacy` uses `datefinder.find_dates_legacy(...)`. - `dateparser` uses `dateparser.search.search_dates` when installed.
>
> — [github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f28…](https://github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f2848fe8ccaf5/bench/benchmark_results.md)

> - Match counts differ across engines because behavior targets differ (e.g. relative/duration support and false-positive tolerance). - Results are hardware/environment dependent and should be treated as directional.
>
> — [github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f28…](https://github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f2848fe8ccaf5/README.rst)

> Rust kernel source is under ``rust/datefinder-kernel`` and is required for v2/default
>
> — [github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f28…](https://github.com/akoumjian/datefinder/blob/e4777a04fce8677aa816f6fc016f2848fe8ccaf5/README.rst)

</details>
