# MaskOps (PII masking plugin for Polars)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3 Polars plugin) with a Python API` · `MPL-2.0` · 🟢 active

> A Rust Polars plugin that masks structured PII (IBANs, cards, national IDs, emails) with check-digit validation, about 2x to over 100x faster than looping Python's re over the rows.

| | |
|---|---|
| **Beats** | A pure-Python loop applying the same patterns with the standard library's re.sub to each row of the column; Microsoft Presidio (regex recognizers and the spaCy NER pipeline) in a separate benchmark |
| **Claimed result** | 1M rows vs Python re, mask_pii: all 15 families clean 0.114 s vs 18.681 s (163.4x), dense 4.693 s vs 12.659 s (2.7x), mixed 5.239 s vs 10.620 s (2.0x); EU patterns mixed 1.159 s vs 2.085 s (1.8x); credit cards clean 11.5x, dense 1.3x, mixed 1.7x; European IDs dense 1.541 s vs 1.392 s (0.9x). Vs Presidio like-for-like (same 5 entities, regex): 1.73 s vs 10.0 min per 1M rows (~348x); loaded-machine reruns ~519x and ~198x |
| **Workload** | Mask PII in a 1M-row text column under three data profiles (clean: no PII; mixed: half the rows; dense: every row), per pattern family and with all 15 families at once, restricting MaskOps to the same families the Python regex covers; a separate run against Presidio on the same five entity types. |
| **Metric** | time and rows per second |
| **Hardware** | Intel i-series desktop (model not stated) |
| **OS** | Windows |
| **Toolchain** | Python 3.14 for the re baseline runs; maturin wheel; rustc not stated |
| **Last commit** | 2026-11-10 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install maskops |
| **Links** | [repository](https://github.com/fcarvajalbrown/MaskOps) · [benchmark](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md) |

## Verdict

Against like-for-like Python re masking on 1M rows it is faster in 20 of 21 family/profile cells: 11.5-163.4x on PII-free text, where a byte prefilter skips most rows, 1.2-3.2x on realistic mixed text and 0.9-2.7x on dense PII, with the one loss (European IDs, dense) published; against Presidio's regex recognizers it is about 348x on a quiet machine.

**Why tier C:** First-party; benchmark scripts and their regexes are in benchmarks/, and the author published the losing row and unstable reruns, but the hardware is 'Intel i-series CPU' on Windows with no model or compiler stated.

## Use it when

- PII masking or detection over large Polars dataframes or Parquet/CSV exports
- Air-gapped pipelines that cannot call an external service
- Data that is mostly PII-free, where the prefilter skips most rows

## Skip it when

- Free text that needs named-entity recognition (names, places): it has no NER
- Dense data with only European ID formats, where a single combined Python regex was slightly faster

## How it is fast

It runs compiled Rust regexes over the Arrow buffers of a whole Polars column with no per-row Python objects, skips any row that lacks a digit or '@' before running a regex, and keeps throughput roughly flat as families are added where a Python alternation slows down with each pattern.

## What it costs

- Pattern-based: only the formats it knows, no contextual detection
- Ties masking to Polars

## Problems with the evidence

- The 163.4x headline is the PII-free profile, where the byte prefilter does most of the work; the baseline has no such prefilter
- MaskOps uses all cores through Polars while the Python baseline is single-threaded
- Presidio ratios swung from ~198x to ~519x between reruns under background load; the author asks for idle-machine reruns
- Hardware stated only as an Intel i-series Windows desktop

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> Tested on 1,000,000 rows, Intel i-series CPU, Python 3.14, Windows.
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> | clean | `mask_pii` | 0.114s | 18.681s | **163.4×** |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> | dense | `mask_pii` | 4.693s | 12.659s | **2.7×** |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> | mixed | `mask_pii` | 5.239s | 10.620s | **2.0×** |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> | mixed | `mask_pii` | 1.159s | 862,821 | 2.085s | **1.8×** |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> | clean | `mask_pii` | 0.107s | 9,331,431 | 1.233s | **11.5×** |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> | dense | `mask_pii` | 1.061s | 942,647 | 1.337s | **1.3×** |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> | mixed | `mask_pii` | 0.819s | 1,220,878 | 1.371s | **1.7×** |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> | dense | `mask_pii` | 1.541s | 649,021 | 1.392s | 0.9× |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> | mixed | `mask_pii` | 0.699s | 1,430,777 | 2.211s | **3.2×** |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> | mixed | `mask_pii` | 1.248s | 800,992 | 1.472s | **1.2×** |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> > **Why the clean profile is so fast:** every supported pattern requires at least one > digit or an `@`, so maskops short-circuits any row without those bytes before running > a single regex.
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/README.md)

> pattern.sub(lambda m: "*" * len(m.group()), s)         for s in df["text"].to_list()
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/benchmarks/benchmark.py)

> | **Like-for-like** (same 5 entities, regex vs regex) | **1.73s** (578,830 rows/s) | 10.0 min (1,665 rows/s) | **~348x** |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/benchmarks/RESULTS.md)

> | A | 394,259 rows/s | 760 rows/s | ~519x | | B | 254,677 rows/s | 1,284 rows/s | ~198x |
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/benchmarks/RESULTS.md)

> Background load slows single-threaded Presidio and all-core MaskOps by different amounts
>
> — [github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe696…](https://github.com/fcarvajalbrown/maskops/blob/b27dd05307fec985414123dbe69606d6a6a1ea43/benchmarks/RESULTS.md)

</details>
