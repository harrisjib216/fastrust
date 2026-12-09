# JTON (JSON superset with a token-saving table syntax, Rust core for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟡 stale

> A JSON-compatible parser with a compact table syntax for LLM prompts; about 2x faster than json.loads but slower than orjson.

| | |
|---|---|
| **Beats** | Python's json module (stdlib); orjson also measured |
| **Claimed result** | loads: canada.json 132 vs 63 MB/s (2.1×), citm_catalog 346 vs 184 MB/s (1.9×), twitter 227 vs 154 MB/s (1.5×); orjson 235/459/428 MB/s. 338.1 MB file: parse 2.43 s vs stdlib 1.75 s; dump 0.81 s vs 1.78 s (2.2×) |
| **Workload** | loads/dumps of canada.json, citm_catalog.json and twitter.json, and a 338 MB object-heavy JSON file |
| **Metric** | throughput (MB/s) and wall time |
| **Toolchain** | Python 3.13, Rust 1.94, pyo3 0.20 |
| **Measured** | 2026-03-27 |
| **Last commit** | 2026-04-25 |
| **Platforms** | CPython 3.10+ wheels (AVX2 SIMD path on x86) |
| **Install** | pip install jton |
| **Links** | [repository](https://github.com/gowthamkumar-nandakishore/jton) · [documentation](https://pypi.org/project/jton/) · [benchmark](https://github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd723dcd9411e53c589213d/BENCHMARK_RESULTS.md) |

## Verdict

On the standard nativejson-benchmark files loads is 1.5-2.1x faster than json.loads, but orjson, measured in the same tables, is faster than JTON on every parse and dump (JTON reaches 0.53-0.75x of orjson's parse throughput). On a 338 MB object-heavy file the stdlib parses faster than JTON (1.75 s vs 2.43 s). The dumps speedup is stated as 1.5-5.5x in the results file but 1.0-4.3x in the README. As a faster JSON library it is dominated by orjson; its real point is the Zen Grid format's token savings for LLM prompts.

**Why tier C:** First-party; benchmark scripts and standard datasets are public with Python 3.13 and Rust 1.94 stated, but no machine is named ('this machine') and the two documents disagree on the dumps range.

## Use it when

- You want the Zen Grid syntax to cut LLM prompt tokens for tabular data and also read plain JSON

## Skip it when

- You only need fast JSON: orjson is faster at both loads and dumps
- Very large object-heavy documents, where the stdlib parsed faster in its own test

## How it is fast

A SIMD structural scan (AVX2/AVX-512) with lexical-core float parsing and ryu float formatting in Rust, building Python objects directly.

## What it costs

- Non-standard format extensions; Zen Grid output is not JSON

## Problems with the evidence

- Dumps speedup range differs between README (1.0-4.3x) and results file (1.5-5.5x)
- No machine stated

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | canada.json (2.25 MB, number-heavy) | **132 MB/s** | 63 MB/s | **2.1×** | 235 MB/s | 0.56× | | citm_catalog.json (1.78 MB, mixed) | **346 MB/s** | 184 MB/s | **1.9×** | 459 MB/s | 0.75× | | twitter.json (0.65 MB, string-heavy) | **227 MB/s** | 154 MB/s | **1.5×** | 428 MB/s | 0.53× |
>
> — [github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd7…](https://github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd723dcd9411e53c589213d/BENCHMARK_RESULTS.md)

> | Parse / decode | 2.43 s (**138.9 MB/s**) | **1.75 s (193.5 MB/s)** | stdlib | | Dump / encode (`zen_grid=False`) | **0.81 s (126.5 MB/s)** | 1.78 s (57.3 MB/s) | **JTON** |
>
> — [github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd7…](https://github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd723dcd9411e53c589213d/BENCHMARK_RESULTS.md)

> **Python**: 3.13 | **Rust**: 1.94 | **pyo3**: 0.20 (ABI3 forward compat)
>
> — [github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd7…](https://github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd723dcd9411e53c589213d/BENCHMARK_RESULTS.md)

> ### Large-file case study: `akbe_doc_classifier.json` (338.1 MB)
>
> — [github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd7…](https://github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd723dcd9411e53c589213d/BENCHMARK_RESULTS.md)

> **Date**: March 27, 2026
>
> — [github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd7…](https://github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd723dcd9411e53c589213d/BENCHMARK_RESULTS.md)

> > JTON JSON mode is **1.5–5.5× faster than stdlib** across all datasets.
>
> — [github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd7…](https://github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd723dcd9411e53c589213d/BENCHMARK_RESULTS.md)

> - JTON `dumps` JSON mode is **1.0–4.3× faster** than stdlib
>
> — [github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd7…](https://github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd723dcd9411e53c589213d/README.md)

> - orjson is faster on raw JSON; JTON's advantage is Zen Grid token reduction which orjson cannot provide
>
> — [github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd7…](https://github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd723dcd9411e53c589213d/README.md)

> | Dump / encode | 1.78 s (57.3 MB/s) | **0.81 s** (126.5 MB/s) | **JTON 2.2× faster** |
>
> — [github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd7…](https://github.com/gowthamkumar-nandakishore/jton/blob/08af2de3c59b738b5dd723dcd9411e53c589213d/README.md)

</details>
