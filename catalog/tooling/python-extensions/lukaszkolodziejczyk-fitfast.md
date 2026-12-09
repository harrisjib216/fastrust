# fitfast (Garmin FIT file decoder for Python, Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3) returning NumPy arrays or Python dicts` · `BSD-3-Clause` · 🟢 active

> A Rust FIT decoder for Python that decodes Garmin activity files about 17x faster than the official pure-Python SDK, like for like.

| | |
|---|---|
| **Beats** | The official pure-Python garmin-fit-sdk, plus fitdecode and fitparse |
| **Claimed result** | Dict decode 0.15 s vs garmin-fit-sdk 2.57 s (17x), fitdecode 3.88 s (26x), fitparse 6.72 s (45x); headline FIT to NumPy 0.075 s vs 2.68 s (36x, conversion step not in the script); count 0.043 s vs full SDK decode 2.57 s (60x) |
| **Workload** | Decode a 3.6 MB, 147,482-message FIT activity file (77 km, 35k GPS records) in process |
| **Metric** | median wall time of repeated in-process runs after one warm-up |
| **Hardware** | Apple M-series (model not given) |
| **OS** | macOS |
| **Last commit** | 2026-08-29 |
| **Platforms** | abi3 wheels for Linux, macOS and Windows, CPython 3.10+ |
| **Install** | pip install fitfast |
| **Links** | [repository](https://github.com/lukaszkolodziejczyk/fitfast) · [documentation](https://pypi.org/project/fitfast/) · [benchmark](https://github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cbdef1153631e276d3b/README.md#benchmarks) |

## Verdict

The like-for-like dict decode holds up: on a 3.6 MB, 147,482-message file, fitfast.parse() takes 0.15 s vs 2.57 s for garmin-fit-sdk (17x), 3.88 s for fitdecode and 6.72 s for fitparse, all single-threaded and warm. The headline 36x (0.075 s vs 2.68 s) adds a 'NumPy conversion' step after the SDK decode, but that step is not in the committed benchmarks/bench.py, so it cannot be reproduced. The 60x 'validate' row times fitfast.count() against a full SDK decode (the same 2.57 s), not a validation-only call. The hardware is only 'Apple M-series' and the test file is not published.

**Why tier C:** First-party; the script is committed, but the hardware is vague, the input file is private, and the headline row is not in the script.

## Use it when

- You batch-process Garmin/FIT activity archives from Python
- You want record streams as NumPy columns for pandas or polars

## Skip it when

- You need FIT encoding (decode only)

## How it is fast

Decodes the binary FIT stream in Rust and builds NumPy columns directly, so no per-message Python objects are created on the columnar path.

## What it costs

- Columnar output is float64 for every numeric field

## Problems with the evidence

- The 36x headline includes an SDK-to-NumPy conversion that the committed script does not contain
- The 60x validate row compares against a full SDK decode
- One private input file; hardware given only as Apple M-series

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | `fitfast.parse()` | **0.15 s** | **1×** | | `garmin-fit-sdk` (official, pure Python) | 2.57 s | 17× slower | | `fitdecode` | 3.88 s | 26× slower | | `fitparse` | 6.72 s | 45× slower |
>
> — [github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cb…](https://github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cbdef1153631e276d3b/README.md)

> | `fitfast.records()` | **0.075 s** | **1×** | | `garmin-fit-sdk` (official) + NumPy conversion | 2.68 s | 36× slower |
>
> — [github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cb…](https://github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cbdef1153631e276d3b/README.md)

> | `fitfast.count()` | **0.043 s** | **1×** | | `garmin-fit-sdk` (official) | 2.57 s | 60× slower |
>
> — [github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cb…](https://github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cbdef1153631e276d3b/README.md)

> Decoding a 3.6 MB, 147,482-message activity file (a 77 km ultra with 35k GPS records), Apple M-series, median of repeated in-process runs:
>
> — [github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cb…](https://github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cbdef1153631e276d3b/README.md)

>         bench("garmin-fit-sdk (official)", garmin, 3)
>
> — [github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cb…](https://github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cbdef1153631e276d3b/benchmarks/bench.py)

>     bench("fitfast.count", lambda: fitfast.count(data), 20)
>
> — [github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cb…](https://github.com/lukaszkolodziejczyk/fitfast/blob/62b6edb455b827b4cf6b6cbdef1153631e276d3b/benchmarks/bench.py)

</details>
