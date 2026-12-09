# rustxes / r4pm (Rust XES event-log importer and process-mining bindings for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (process_mining crate) with PyO3/polars Python bindings` · `MIT OR Apache-2.0` · 🟢 active

> Rust XES event-log importer for Python process mining (now r4pm); 5-6x faster than PM4Py's default importer and 2.5-3x faster than its line-by-line one in its 2024 paper.

| | |
|---|---|
| **Beats** | PM4Py's XES importers: the default iterparse variant (certified against the XES standard) and the simpler line_by_line variant |
| **Claimed result** | XES import from Python, median: Road Traffic Fines rustxes 3.4589 s vs PM4Py line_by_line 9.0920 s vs iterparse 19.0315 s; across five logs 2.5–3x faster than line_by_line and 5–6x faster than iterparse. Alpha+++ discovery: 50x and more vs the initial Java and Python implementations (multithreaded Rust; single-threaded about 6x slower) |
| **Workload** | Importing five public XES event logs (Sepsis, BPI 2019 sample, BPI 2020 Request for Payment and Domestic Declarations, Road Traffic Fine Management with 561,470 events) from Python into a DataFrame; Alpha+++ process discovery on the same logs. |
| **Metric** | time (median of 10 runs) |
| **Hardware** | Laptop with AMD Ryzen 9 5900HX (8 cores/16 threads), 32 GB RAM |
| **Measured** | 2024-01 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Python 3.9+ wheels |
| **Install** | pip install r4pm (the repository's current package; the older rustxes package is still on PyPI); pm4py.read_xes(path, variant="rustxes") uses it from PM4Py |
| **Links** | [repository](https://github.com/aarkue/rustxes) · [documentation](https://docs.rs/process_mining/) · [benchmark](https://arxiv.org/html/2401.14149v1) |

## Verdict

The paper times importing five standard event logs from Python, including the Rust-to-Python transfer into a polars DataFrame: rustxes beats PM4Py's line_by_line importer by 2.5-3x and its default iterparse importer by 5-6x; on the largest log (Road Traffic Fines, 561k events) it takes 3.46 s against 9.09 s and 19.03 s. One caveat on equivalence: rustxes hands advanced XES attributes to Python only as JSON strings, while iterparse builds full objects. The paper's second result, Alpha+++ discovery 50x and more faster than the Java and Python versions, compares a multithreaded Rust port with unoptimized reference code, which the authors say is not a language comparison.

**Why tier C:** First-party (the library's authors). It states the laptop CPU and memory and reports medians, means and standard deviations over ten runs, but not the Rust, Python or PM4Py versions.

## Use it when

- Loading large XES or OCEL logs in Python process-mining pipelines
- You use PM4Py and want a drop-in faster importer (variant="rustxes")

## Skip it when

- You need PM4Py's full object model for nested XES attributes, which rustxes exposes only as JSON strings
- Small logs where import time is already negligible

## How it is fast

XES (an XML format) is parsed by a streaming Rust parser in the process_mining crate straight into columnar polars data, which crosses to Python as a DataFrame instead of building a Python object per event and attribute.

## What it costs

- Adds polars as a dependency for the data hand-off

## Problems with the evidence

- First-party benchmark from January 2024; library versions not stated
- The repository now publishes the r4pm package; the paper measured rustxes
- The Alpha+++ comparison is against unoptimized single-threaded reference implementations

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Across the considered event logs, rustxes consistently outperforms the naive PM4Py (line_by_line) implementation by a factor of 2.5–3 and the more advanced PM4Py (iterparse) implementation by a factor of 5–6.
>
> — [arxiv.org/html/2401.14149v1](https://arxiv.org/html/2401.14149v1)

> Road Traffic Fine Management Process rustxes 3.4589s 3.4166s 0.1948s PM4Py (line_by_line) 9.0920s 8.9453s 0.3792s PM4Py (iterparse) 19.0315s 19.0525s 1.0110s
>
> — [arxiv.org/html/2401.14149v1](https://arxiv.org/html/2401.14149v1)

> Note, that the reported durations for rustxes include all data transfer and data conversion from Rust to Python, and thus, in fact, demonstrate the potential speedup for a drop-in replacement.
>
> — [arxiv.org/html/2401.14149v1](https://arxiv.org/html/2401.14149v1)

> It can parse nested attributes, log globals and other advanced XES features, but currently only exposes such advanced information as JSON-encoded attribute value strings to the Python bindings.
>
> — [arxiv.org/html/2401.14149v1](https://arxiv.org/html/2401.14149v1)

> All evaluations were run on a laptop with an AMD Ryzen 9 5900HX CPU (8 cores/16 threads) and 32 GB of memory, and each measurement was computed N = 10 N=10 times.
>
> — [arxiv.org/html/2401.14149v1](https://arxiv.org/html/2401.14149v1)

> The Rust implementation consistently achieves speedups of 50 × 50\times and more in many configurations compared to the Java and Python implementation.
>
> — [arxiv.org/html/2401.14149v1](https://arxiv.org/html/2401.14149v1)

> As expected, the single-threaded mode performs worse, but only by a factor of around 6 6 , compared to the multithreaded mode.
>
> — [arxiv.org/html/2401.14149v1](https://arxiv.org/html/2401.14149v1)

> In particular, the Java and Python implementations were not separately optimized for performance after their initial creation.
>
> — [arxiv.org/html/2401.14149v1](https://arxiv.org/html/2401.14149v1)

> If both the rustxes and PM4Py package are installed, the Rust XES importer can be used directly from PM4Py.
>
> — [arxiv.org/html/2401.14149v1](https://arxiv.org/html/2401.14149v1)

> Python bindings for the Rust4PM Project: Process mining in Python with the speed of Rust
>
> — [github.com/aarkue/rustxes/blob/c9a2b9c611f9062c2bdffbbf505189924b1a…](https://github.com/aarkue/rustxes/blob/c9a2b9c611f9062c2bdffbbf505189924b1a7146/README.md)

</details>
