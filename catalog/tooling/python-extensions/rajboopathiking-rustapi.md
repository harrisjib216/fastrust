# RustAPI / pyrustapi (FastAPI-style Python web framework on Tokio/Hyper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Tokio, Hyper, PyO3, sqlx) with a Python API` · `MIT` · 🟢 active

> A FastAPI-style framework on a Rust HTTP core that is 1.25-3x FastAPI through Python handlers; its 10-30x figures come from routes that skip Python or compare with a plain Python loop.

| | |
|---|---|
| **Beats** | FastAPI on Uvicorn (uvloop + httptools); Express.js and Fastify for reference |
| **Claimed result** | oha c=32: sync JSON 10,178 vs FastAPI 3,417 req/s (3.0x); validated POST 8,621 vs 2,762 (3.1x); c=100: 7,571 vs 6,088 (1.25x); response model 1,928 vs 1,916. Native paths: rate-limit rejection 62,723.6 vs 2,092.4 req/s (30x); vector search 23.36 ms vs Python loop 247.45 ms (10.5x) |
| **Workload** | HTTP endpoints (static JSON, async JSON, Pydantic-validated POST, 50-item response model, SQLite query, cache hit, rate-limit rejection) under oha load at 32-100 concurrent connections |
| **Metric** | requests per second and mean latency from oha |
| **Hardware** | Apple Mac (M-series / x86_64 single machine), as stated |
| **OS** | macOS |
| **Toolchain** | FastAPI 0.158.1 on Uvicorn; Node.js v24.13.1 (Fastify); RustAPI v1.8.9 |
| **Last commit** | 2026-10-26 |
| **Platforms** | CPython wheels |
| **Install** | pip install pyrustapi |
| **Links** | [repository](https://github.com/rajboopathiking/rustapi) · [documentation](https://pypi.org/project/pyrustapi/) · [benchmark](https://github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89961808ef8cb5b/performance-reports/rustapi_vs_fastapi_vs_nodejs.md) |

## Verdict

Through Python handlers RustAPI is 1.25-3.1x FastAPI in the README's oha runs and ties it on a 50-item response model (1,928 vs 1,916 req/s); Fastify beats it on every row. The larger figures are not like-for-like: the 30x rate-limit case rejects requests in Tokio before Python runs; the 10.5x 'SIMD vector search' compares against a plain Python loop (247.45 ms for 10,000 x 128), where a NumPy matrix-vector product and top-10 took about 0.12 ms in our own check (NumPy float32, 4-vCPU Linux container); and the 96,386 req/s 'Native Tier 3' row bypasses Python entirely. Worker counts are not stated, the hardware is 'Apple Mac (M-series / x86_64 single machine)' while the vector row credits AVX2, the two reports give different FastAPI /json figures (3,417 vs 2,609.5 req/s), and the main table was measured on v1.8.9 while the package is at 2.0.1.

**Why tier C:** First-party, with benchmark apps and scripts in the repository, but ambiguous hardware, unstated worker/process counts and a version older than the release.

## Use it when

- You want FastAPI-like ergonomics with a faster HTTP layer for simple JSON endpoints

## Skip it when

- Your endpoints are dominated by Pydantic/response-model work (it tied FastAPI there)
- You need numeric work in handlers: NumPy is far faster than the 'SIMD vector search' baseline shown

## How it is fast

Hyper/Tokio handle HTTP parsing, routing, rate limiting and caching natively, call Python handlers through PyO3 with orjson serialization, and can serve 'native' routes without entering Python.

## What it costs

- Young framework re-implementing FastAPI's surface; ecosystem compatibility not shown

## Problems with the evidence

- Worker/process counts not stated
- Vector-search baseline is a Python loop, not NumPy
- Hardware description is ambiguous and conflicts with the AVX2 claim

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | **Sync JSON** (`GET /json`) | 3,417 req/s | 12,873 req/s | **10,178 req/s** *(⚡ 3.0x vs FastAPI)* | 17,063 req/s | **🚀 96,386 req/s** *(⚡ 7.5x vs Express)* |
>
> — [github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89…](https://github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89961808ef8cb5b/README.md)

> | **Validated POST** (`POST /items`) | 2,762 req/s | 10,529 req/s | **8,621 req/s** *(⚡ 3.1x vs FastAPI)* | 13,463 req/s | N/A |
>
> — [github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89…](https://github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89961808ef8cb5b/README.md)

> | **Response Model (50 items)** (`GET /users`) | 1,916 req/s | 10,072 req/s | **1,928 req/s** *(⚡ Lower p95)* | 11,145 req/s | N/A |
>
> — [github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89…](https://github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89961808ef8cb5b/README.md)

> | **High Concurrency** (`c=100`) | 6,088 req/s | 12,637 req/s | **7,571 req/s** *(⚡ 1.25x vs FastAPI)* | 15,523 req/s | N/A |
>
> — [github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89…](https://github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89961808ef8cb5b/README.md)

> | **DDoS / Rate Limit Shield** (`/rate-limit`) | **2,092.4 req/s** *(24.0 ms)* | **62,723.6 req/s** *(0.79 ms)* | **🚀 +2,897.6% (30x faster)** | Handled in Tokio before Python wakes up |
>
> — [github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89…](https://github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89961808ef8cb5b/README.md)

> | **SIMD Vector Search** (10k vectors × 128 dim) | **247.45 ms** *(Python loop)* | **23.36 ms** *(AVX2 registers)* | **🧠 +959.0% (10.5x faster)** | Native SIMD vector distance |
>
> — [github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89…](https://github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89961808ef8cb5b/README.md)

> | **Standard JSON Response** (`/json`) | **2,609.5 req/s** *(19.2 ms)* | **7,732.2 req/s** *(6.4 ms)* | **🔥 +196.3% (3x faster)** | Hyper Ingress + PyO3 C-bindings |
>
> — [github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89…](https://github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89961808ef8cb5b/README.md)

> - **Hardware**: Apple Mac (M-series / x86_64 single machine)
>
> — [github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89…](https://github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89961808ef8cb5b/performance-reports/rustapi_vs_fastapi_vs_nodejs.md)

> - **FastAPI**: 0.158.1 on Uvicorn (`uvloop` + `httptools`)
>
> — [github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89…](https://github.com/rajboopathiking/rustapi/blob/c221e1077169db52ae8d4a9cf89961808ef8cb5b/performance-reports/rustapi_vs_fastapi_vs_nodejs.md)

</details>
