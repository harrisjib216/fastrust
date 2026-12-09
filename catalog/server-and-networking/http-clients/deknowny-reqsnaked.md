# Reqsnaked (asyncio HTTP client on reqwest)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP clients](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 over reqwest)` · `No license file in the repository` · 🔴 abandoned

> Rust reqwest-based asyncio HTTP client measured about 15% faster than aiohttp on ten sequential local requests in 2023; abandoned since.

| | |
|---|---|
| **Beats** | aiohttp (version not stated) |
| **Claimed result** | 10 sequential requests per iteration: reqsnaked 30.5369 ms mean vs aiohttp 35.0434 ms (1.15) |
| **Workload** | Ten sequential GET /anything requests over TLS to a local httpbin, JSON-decoding each response, new client per iteration |
| **Metric** | Mean milliseconds per iteration |
| **OS** | macOS |
| **Toolchain** | Python 3.8.2, pytest-benchmark 4.0.0 |
| **Measured** | 2023 |
| **Last commit** | 2023-04-16 |
| **Platforms** | CPython wheels on PyPI (2023 builds) |
| **Install** | pip install reqsnaked |
| **Links** | [repository](https://github.com/deknowny/reqsnaked) · [documentation](https://deknowny.github.io/reqsnaked/devel/) · [benchmark](https://github.com/deknowny/reqsnaked/blob/259498f5a78aa9cfc1c8b92215b0b4a68980ba1d/benchmarks/README.md) |

## Verdict

The '15% faster than aiohttp' rests on one 2023 benchmark: ten sequential GETs to a local httpbin container, including session creation and the TLS handshake, take 30.5369 ms mean against 35.0434 ms (about 1.15x). That is one small-response workload on Python 3.8 on a Mac, with run-to-run spread of several milliseconds; it says nothing about concurrency, large bodies or current aiohttp. The project has been idle since April 2023 at 0.1.0-beta1.

**Why tier C:** First-party pytest-benchmark run with the script public; Python 3.8 on macOS is stated but not the machine or aiohttp version.

## Use it when

- Experiments only: the project is beta and unmaintained

## Skip it when

- Production code: use aiohttp or httpx, or a maintained Rust-backed client

## How it is fast

Connection handling, TLS and HTTP parsing run in reqwest on a Rust runtime, with JSON parsed lazily, so less Python code runs per request.

## What it costs

- Own API, not aiohttp- or requests-compatible

## Problems with the evidence

- One small workload, 2023, Python 3.8
- No license stated

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Works 15% faster than `aiohttp` on average
>
> — [github.com/deknowny/reqsnaked/blob/259498f5a78aa9cfc1c8b92215b0b4a6…](https://github.com/deknowny/reqsnaked/blob/259498f5a78aa9cfc1c8b92215b0b4a68980ba1d/README.md)

> test_reqsnaked_x10_linear     25.9375 (1.0)      40.9148 (1.0)      30.5369 (1.0)
>
> — [github.com/deknowny/reqsnaked/blob/259498f5a78aa9cfc1c8b92215b0b4a6…](https://github.com/deknowny/reqsnaked/blob/259498f5a78aa9cfc1c8b92215b0b4a68980ba1d/benchmarks/README.md)

> test_aiohttp_x10_linear       28.2000 (1.09)     63.7135 (1.56)     35.0434 (1.15)
>
> — [github.com/deknowny/reqsnaked/blob/259498f5a78aa9cfc1c8b92215b0b4a6…](https://github.com/deknowny/reqsnaked/blob/259498f5a78aa9cfc1c8b92215b0b4a68980ba1d/benchmarks/README.md)

> platform darwin -- Python 3.8.2, pytest-7.2.1
>
> — [github.com/deknowny/reqsnaked/blob/259498f5a78aa9cfc1c8b92215b0b4a6…](https://github.com/deknowny/reqsnaked/blob/259498f5a78aa9cfc1c8b92215b0b4a68980ba1d/benchmarks/README.md)

</details>
