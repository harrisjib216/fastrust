# multipart-rs (Rust-core drop-in for python-multipart)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3) parser core with a Python compatibility layer` · `Apache-2.0` · ⚪ unknown

> Rust state-machine replacement for python-multipart that parses in-memory form bodies 3.9-18.2x faster on an M4 Pro, from a first release with no public repository.

| | |
|---|---|
| **Beats** | python-multipart 0.0.26 (pure Python), the form parser used by Starlette and FastAPI |
| **Claimed result** | Apple M4 Pro, Python 3.13, median of 10 runs, python-multipart vs multipart-rs: small form (~2 KB) 50.6 µs vs 4.3 µs (11.7x); 100 small files (~100 KB) 3.14 ms vs 172.3 µs (18.2x); mixed fields+files (~5 MB) 833.9 µs vs 185.5 µs (4.5x); single 50 MB file 6.54 ms vs 1.58 ms (4.1x); querystring ~500 B 25.0 µs vs 5.4 µs (4.7x); querystring ~1 MB 1.42 ms vs 365.5 µs (3.9x); geometric mean 5.1x |
| **Workload** | Parsing generated multipart/form-data and urlencoded bodies held in memory (2 KB to 50 MB) through the python-multipart callback API |
| **Metric** | median time per parse (lower is better) |
| **Hardware** | Apple M4 Pro |
| **Toolchain** | Python 3.13; python-multipart 0.0.26; release build with fat LTO and codegen-units = 1 |
| **Measured** | 2026-04-12 |
| **Platforms** | CPython 3.10-3.14 (including free-threaded 3.13t/3.14t) and PyPy 3.11 wheels for Linux, macOS and Windows |
| **Install** | pip install multipart-rs |
| **Links** | [documentation](https://pypi.org/project/multipart-rs/) · [benchmark](https://pypi.org/pypi/multipart-rs/json) |

## Verdict

The 3.9-18.2x parser speedups are plausible for a Rust state machine that hands back event offsets, but they time parsing of in-memory bodies only, from a first release (0.0.1) with no public repository; a second results file in the sdist gives lower figures (2.75-16.72x, geometric mean 4.79x). The documented FastAPI/Starlette swap patches sys.modules['multipart'], which current Starlette only falls back to when python_multipart is not installed.

**Why tier C:** First-party; the machine and Python version are stated and the sdist contains the benchmark script and fixture generator, but there is no public repository and only one run per configuration is published.

## Use it when

- Form or upload parsing shows up in profiles of a Starlette/FastAPI service handling many small multipart or urlencoded bodies

## Skip it when

- Uploads are large and network- or disk-bound: python-multipart already reaches several GB/s on large parts
- You need a maintained package with a public repository and issue tracker

## How it is fast

The Rust parser scans the whole buffer in one call (memchr for boundaries) and returns a list of (event, start, end) tuples; Python then dispatches the python-multipart-style callbacks with slices of the original buffer, instead of running the byte-level state machine in Python.

## What it costs

- Callbacks still run in Python, so callback-heavy small forms keep Python overhead
- A compiled wheel instead of a pure-Python package

## Problems with the evidence

- No public repository; the PyPI page links none
- Parser-only timings on in-memory bodies, not request latency
- The sdist's benchmarks/RESULTS.md (2026-04-12) reports 3.92x-16.72x and a 4.79x geometric mean, lower than the README
- Starlette imports python_multipart first, so the README's sys.modules['multipart'] patch has no effect while python-multipart is installed

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked on Apple M4 Pro, Python 3.13 (median of 10 runs):
>
> — [pypi.org/pypi/multipart-rs/json](https://pypi.org/pypi/multipart-rs/json)

> | Small form (~2 KB) | 50.6 µs | 4.3 µs | **11.7x** | | 100 small files (~100 KB) | 3.14 ms | 172.3 µs | **18.2x** | | Mixed fields+files (~5 MB) | 833.9 µs | 185.5 µs | **4.5x** | | Single large file (50 MB) | 6.54 ms | 1.58 ms | **4.1x** | | Querystring small (~500 B) | 25.0 µs | 5.4 µs | **4.7x** | | Querystring large (~1 MB) | 1.42 ms | 365.5 µs | **3.9x** |
>
> — [pypi.org/pypi/multipart-rs/json](https://pypi.org/pypi/multipart-rs/json)

> **Geometric mean: 5.1x faster**
>
> — [pypi.org/pypi/multipart-rs/json](https://pypi.org/pypi/multipart-rs/json)

> multipart-rs exposes the exact same API as python-multipart v0.0.26.
>
> — [pypi.org/pypi/multipart-rs/json](https://pypi.org/pypi/multipart-rs/json)

> sys.modules["multipart"] = multipart_rs sys.modules["multipart.multipart"] = multipart_rs
>
> — [pypi.org/pypi/multipart-rs/json](https://pypi.org/pypi/multipart-rs/json)

> The Rust parser processes the entire buffer in a single call and returns a list of events `(event_type, start, end)`. The Python wrapper dispatches callbacks using the original buffer with zero-copy slicing.
>
> — [pypi.org/pypi/multipart-rs/json](https://pypi.org/pypi/multipart-rs/json)

>             import python_multipart as multipart             from python_multipart.exceptions import FormParserError
>
> — [github.com/encode/starlette/blob/3b1f01ec1e1900837158b08651377a41d2…](https://github.com/encode/starlette/blob/3b1f01ec1e1900837158b08651377a41d25e9817/starlette/formparsers.py)

</details>
