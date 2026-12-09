# lambroute (Python Lambda API router with a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Serverless functions](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Python with a Rust (PyO3) routing extension` · `MIT` · 🟢 active

> FastAPI-style router for Python Lambda functions; cold-starts in 28.5 ms vs 58.9 ms for Powertools and 177 ms for FastAPI + Mangum, mostly from importing less.

| | |
|---|---|
| **Beats** | AWS Lambda Powertools 3.41.0 event handler, and FastAPI 0.165.1 behind Mangum 0.22.0, on Python 3.13 |
| **Claimed result** | Basic API, cold start (init + first request): lambroute 28.5 ms vs Powertools 58.9 ms and FastAPI + Mangum 177.4 ms; warm GET 12 µs vs 21 µs and 113 µs; peak RSS 20.5 vs 25.7 and 43.0 MB. With Pydantic validation: 77.8 ms vs 139.0 ms and 177.8 ms. The post: 'about 2× faster than Powertools and 6× faster than FastAPI + Mangum (1.8× and 2.3× once Pydantic validation is added)'. Rust route matching alone 2.7-5.3× faster than pure Python, 1.1-1.2× over a whole request |
| **Workload** | Initialise a Python Lambda-style handler for a small REST API and serve the first request in a fresh interpreter (median of 30), then warm GET/POST requests; basic and Pydantic-validated variants of the same API |
| **Metric** | cold-start time (ms), warm request time (µs), peak RSS, package size |
| **Hardware** | Intel Xeon @ 2.30 GHz (general-purpose Linux VM) |
| **OS** | Linux x86_64 |
| **Toolchain** | Python 3.13.18; Rust extension built with PyO3 (rustc version not stated) |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-05 |
| **Platforms** | CPython 3.10-3.14 on Linux x86_64 and arm64 (glibc and musl); pure-Python fallback elsewhere |
| **Install** | pip install lambroute |
| **Links** | [repository](https://github.com/HAPPY-CHANDRU-RAJU/lambroute) · [benchmark](https://github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7be7956e9a1d996479d4/benchmarks/frameworks/results.md) |

## Verdict

The cold-start figures hold as published (28.5 ms vs 58.9 ms for Powertools and 177.4 ms for FastAPI + Mangum on a basic API), with versions, medians of 30 fresh interpreters and the harness in the repository. The author is explicit that the Rust part is not the reason: Rust route matching is 2.7-5.3x faster than the Python fallback but only 1.1-1.2x over a whole request; the start-up win comes from importing fewer modules.

**Why tier C:** First-party, with the harness, installed versions, CPU and raw results committed; measured on a general-purpose Linux VM rather than in AWS Lambda, and no rustc version given.

## Use it when

- Python APIs on AWS Lambda where cold-start time and package size matter
- You want FastAPI-like routes, validation and Swagger without pulling in FastAPI

## Skip it when

- Long-running servers, where warm per-request differences of tens of microseconds are noise next to I/O
- You need FastAPI's dependency injection, middleware and ecosystem

## How it is fast

It imports about a third as many modules as FastAPI + Mangum (156 vs 436), which is most of the cold-start gap; route matching runs in a small Rust segment trie called once per request through PyO3, which helps routing but is a minor share of request time.

## What it costs

- A smaller feature set than FastAPI or Powertools
- Native wheels only for listed platforms; elsewhere it falls back to pure Python

## Problems with the evidence

- Measured on a general-purpose VM, not inside Lambda, where package download and runtime start add the same cost to every framework
- Absolute times varied by up to 14% between runs; ratios by less than 2%
- The Rust core contributes little to the cold-start result, by the author's own account

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Python 3.13.18, Linux x86_64, Intel(R) Xeon(R) Processor @ 2.30GHz. Cold figures: median (p90) of 30 fresh interpreters.
>
> — [github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7b…](https://github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7be7956e9a1d996479d4/benchmarks/frameworks/results.md)

> | lambroute | 28.5 ms (33.0) | 28.4 ms | 0.1 ms | 20.5 MB | 12 µs | 0.26 / 0.6 MB | 156 | | Powertools | 58.9 ms (68.7) | 58.6 ms | 0.3 ms | 25.7 MB | 21 µs | 1.05 / 3.8 MB | 310 | | FastAPI + Mangum | 177.4 ms (202.7) | 176.9 ms | 0.5 ms | 43.0 MB | 113 µs | 3.16 / 9.6 MB | 436 |
>
> — [github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7b…](https://github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7be7956e9a1d996479d4/benchmarks/frameworks/results.md)

> | lambroute | 77.8 ms (90.6) | 77.4 ms | 0.5 ms | 31.0 MB | 17 µs | 17 µs | 2.94 / 7.9 MB | 245 | | Powertools | 139.0 ms (159.9) | 137.6 ms | 1.4 ms | 39.3 MB | 44 µs | 56 µs | 3.69 / 11.0 MB | 399 | | FastAPI + Mangum | 177.8 ms (201.6) | 177.3 ms | 0.5 ms | 43.2 MB | 108 µs | 111 µs | 3.16 / 9.6 MB | 436 |
>
> — [github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7b…](https://github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7be7956e9a1d996479d4/benchmarks/frameworks/results.md)

> - **powertools_basic**: aws-lambda-powertools 3.41.0
>
> — [github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7b…](https://github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7be7956e9a1d996479d4/benchmarks/frameworks/results.md)

> - These are **framework** costs measured on a general-purpose Linux VM, not inside AWS   Lambda.
>
> — [github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7b…](https://github.com/HAPPY-CHANDRU-RAJU/lambroute/blob/c6cb1e47bf57ae43012f7be7956e9a1d996479d4/benchmarks/frameworks/README.md)

> in my benchmark of a basic API it cold-starts about 2× faster than Powertools and 6× faster than FastAPI + Mangum (1.8× and 2.3× once Pydantic validation is added).
>
> — [dev.to/chandru_vinayagam_21/i-built-a-zero-dependency-api-router-fo…](https://dev.to/chandru_vinayagam_21/i-built-a-zero-dependency-api-router-for-aws-lambda-with-a-rust-core-heres-what-the-benchmarks-502p)

> On its own, route matching is 2.7–5.3× faster in Rust and stays flat from 10 to 10,000 routes. Across a whole request, that is only a 1.1–1.2× gain, because matching is about 1 µs of a roughly 10 µs pipeline. I'm saying that plainly: Rust is not why lambroute is fast to start.
>
> — [dev.to/chandru_vinayagam_21/i-built-a-zero-dependency-api-router-fo…](https://dev.to/chandru_vinayagam_21/i-built-a-zero-dependency-api-router-for-aws-lambda-with-a-rust-core-heres-what-the-benchmarks-502p)

</details>
