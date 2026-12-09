# acatrack-pdf-parser-rs (VTU exam-result PDF parser in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · No open-source license · `Rust (PyO3/maturin, Rayon, pdfsink-rs)` · `MIT` · 🟡 stale

> Parallel Rust parser for one university's exam-result PDF layout; 38.4x vs an unnamed sequential Python parser on private data.

| | |
|---|---|
| **Beats** | The project's earlier sequential Python parser (library not named) |
| **Claimed result** | 21.78 minutes vs 34.06 seconds for 1,308 PDFs (38.4x); 0.9992 s vs 0.0260 s per PDF; 71.5% lower RAM |
| **Workload** | Extracting student records and marks from 1,308 university provisional-result PDFs |
| **Metric** | Total parsing time and memory delta |
| **Last commit** | 2026-05-27 |
| **Platforms** | PyPI wheels |
| **Install** | pip install acatrack-pdf-parser-rs |
| **Links** | [repository](https://github.com/chetanuchiha16/acatrack-pdf-parser-rs) · [documentation](https://pypi.org/project/acatrack-pdf-parser-rs/) · [benchmark](https://github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e1647177968cb59cd60526c75dc631566/README.md) |

## Verdict

The 38.4x figure (21.78 minutes vs 34.06 seconds over 1,308 PDFs) compares a multi-threaded Rayon engine against a single-threaded Python parser. The README does not name the Python library, the core count or the machine, and the PDFs are private university result sheets. Part of the gap is just parallelism, and the tool only parses one specific results layout, so the number says little about general PDF extraction.

**Why tier D:** First-party totals on a private dataset; no script, unnamed baseline, no hardware or thread count.

## Use it when

- You parse VTU-style provisional result PDFs in bulk

## Skip it when

- You need general PDF text or table extraction: the parser targets one document layout

## How it is fast

Rust table extraction via pdfsink-rs, run across PDFs in parallel with Rayon and without the GIL, instead of a one-at-a-time Python loop.

## What it costs

- Narrow, layout-specific parsing logic

## Problems with the evidence

- Parallel Rust vs sequential Python
- Baseline library unnamed; private dataset

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | **Total Parsing Duration** | `21.78` minutes | **`34.06` seconds (~0.57 min)** | **`38.4x` Faster** 🚀 |
>
> — [github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e16471…](https://github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e1647177968cb59cd60526c75dc631566/README.md)

> | **Speed per PDF** | `0.9992` seconds | **`0.0260` seconds** | **`38.4x` Faster** 🚀 |
>
> — [github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e16471…](https://github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e1647177968cb59cd60526c75dc631566/README.md)

> | **Memory Net Impact** | `+268.48` MB | **`+76.43` MB** | **`71.5%` Lower RAM** 📉 |
>
> — [github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e16471…](https://github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e1647177968cb59cd60526c75dc631566/README.md)

> Tested over **1,308 PDFs** (across 4 ZIP upload requests) containing freshman provisional university results:
>
> — [github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e16471…](https://github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e1647177968cb59cd60526c75dc631566/README.md)

> runs **38.4x faster** than traditional sequential Python parsers.
>
> — [github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e16471…](https://github.com/chetanuchiha16/acatrack-pdf-parser-rs/blob/a6f5a83e1647177968cb59cd60526c75dc631566/README.md)

</details>
