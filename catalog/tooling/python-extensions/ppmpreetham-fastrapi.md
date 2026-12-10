# FastrAPI (FastAPI-compatible Python web framework on Axum and PyO3)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Axum, Tokio, PyO3) with a Python API` · `MIT` · 🟢 active

> A FastAPI look-alike served by Axum through PyO3; its 6-33x FastAPI claims rest on one 2025 hello-world table with a weak FastAPI baseline and no published harness.

| | |
|---|---|
| **Beats** | FastAPI behind Gunicorn ('Guvicorn' in the README) with 1 and 16 workers, versions not recorded |
| **Claimed result** | k6, 20 VUs, 30 s, Ryzen 7 7735HS: FastrAPI 31360 req/s (avg 0.59 ms, p99 11.12 ms) vs FastAPI + Gunicorn 1 worker 937 req/s (21.08 ms, p99 93.42 ms) and 16 workers 3882 req/s (4.84 ms, p99 81.20 ms). README headline 'up to 6x'; an earlier README said '~32×' against 1 worker. (8.1x against 16 workers and 33x against 1 worker are ratios derived from page data.) December 2026, FastrAPI only, Ryzen 7 5800U: const 60,573, sync_uncached 51,691, pydantic_post 44,030 req/s |
| **Workload** | A hello-world GET route returning {"Hello": "World"} hammered by k6 with 20 virtual users for 30 seconds on the same machine as the server. |
| **Metric** | throughput |
| **Hardware** | AMD Ryzen 7 7735HS (8 cores, 16 threads), 15 GB RAM; later FastrAPI-only runs on a Ryzen 7 5800U |
| **OS** | Arch Linux (kernel 6.16.8); later runs on Windows 11 |
| **Toolchain** | Release build via maturin; Python, FastAPI and Gunicorn versions not stated |
| **Measured** | 2025-10-28 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS and Windows (PyPI wheels) |
| **Install** | pip install fastrapi (0.4.0) |
| **Links** | [repository](https://github.com/ppmpreetham/fastrapi) · [documentation](https://pypi.org/project/fastrapi/) · [benchmark](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md) |

## Verdict

The only FastAPI comparison is an October 2025 k6 table (31,360 req/s vs 937 with one FastAPI worker and 3,882 with 16) whose harness was not in the repository at the time; the README's own headline says 'up to 6x', its October 2025 text said '~32x', and the table works out to 8.1x against 16 workers. The FastAPI baseline looks throttled: 16 workers gave only 4.1x one worker, with k6 generating load on the same 16-thread laptop. In the harness added since, the headline 'const' scenario uses @app.const_get, which renders the response once and reuses it, while the FastAPI version calls its handler on every request; current per-scenario results are published for FastrAPI alone.

**Why tier C:** First-party: CPU, kernel and k6 settings are given and a per-scenario harness now exists, but the published FastAPI numbers predate that harness, no FastAPI, Gunicorn or Python versions are recorded, and the newer results have no FastAPI column.

## Use it when

- Python APIs whose handlers are cheap enough that framework and server overhead dominate
- Endpoints that return a constant or cacheable response, where const_get removes Python from the request path

## Skip it when

- You depend on FastAPI features in the 8-9% of FastAPI's test suite that still fails (see PARITY.md)
- Handlers that do real work (database calls, heavy Pydantic models), where the framework share of each request is small

## How it is fast

HTTP parsing, routing and response writing run in Rust on Tokio and Axum, and only the handler body is a Python call; routes marked const_get or cache_resp skip Python entirely after the first request by reusing the rendered response.

## What it costs

- A compiled extension in place of a pure-Python framework, with remaining behavioural differences from FastAPI

## Problems with the evidence

- The FastAPI comparison is from October 2025 and has no committed harness from that time; FastAPI, Python and Gunicorn versions are not given
- Three different multiples appear in the README's history: 'up to 6x', '~32×' and the table's 8.1x against 16 workers
- The current 'const' benchmark is a cached response on the FastrAPI side (@app.const_get) and a per-request handler call on the FastAPI side
- The server and k6 shared one 16-thread machine, and FastAPI with 16 workers scaled only 4.1x over 1 worker, so the baseline was probably not CPU-bound on FastAPI itself
- FastAPI 0.162.0's own test suite passed at 91.4% (4,214 of 4,612) on 2026-12-07, so it is not yet a full drop-in replacement

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> offering familiar syntax with up to 6x faster performance
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> - **CPU:** AMD Ryzen 7 7735HS (16 cores, 4.83 GHz)
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> - **Load Test:** 20 Virtual Users (VUs), 30s
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> | Framework                        | Avg Latency (ms) | Median Latency (ms) | Requests/sec | P95 Latency (ms) | P99 Latency (ms) |
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> | **FASTRAPI**                     | **0.59**         | **0.00**            | **31360**    | **2.39**         | **11.12**        |
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> | FastAPI + Guvicorn (workers: 1)  | 21.08            | 19.67               | 937          | 38.47            | 93.42            |
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> | FastAPI + Guvicorn (workers: 16) | 4.84             | 4.17                | 3882         | 10.22            | 81.20            |
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> These numbers are historical, machine-specific results, not a universal guarantee.
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> python benchmarks/run_benchmark.py --benchmark const --framework both
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> | `const`           | 60,573       |
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> | `sync_uncached`   | 51,691       |
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> on Windows 11 with an AMD Ryzen 7 5800U (8 cores, 16 threads) and 15 GB of RAM.
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> | `pydantic_post`   | 44,030       |
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> On 2026-12-07, **4,214 tests passed (91.4%)**
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/README.md)

> making it **~32× faster** than FastAPI + Guvicorn with 1 worker.
>
> — [github.com/ppmpreetham/fastrapi/blob/147a2ddef628338061683d188e09f0…](https://github.com/ppmpreetham/fastrapi/blob/147a2ddef628338061683d188e09f0de01630c6c/README.md)

> @app.const_get("/")
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/benchmarks/const/fastrapi_const.py)

> def hello():     return {"Hello": "World"}
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/benchmarks/const/fastapi_const.py)

> // The same as `get(path, cache_resp=True)`: the response is rendered once and then reused.
>
> — [github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea65…](https://github.com/ppmpreetham/fastrapi/blob/974836946160e8a386630eb34bea6510c007cd61/src/ffi/decorators/api.rs)

</details>
