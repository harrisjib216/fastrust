# BustAPI (Flask-style Python web framework on Actix-Web)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, Actix-Web) with a Python API` · `MIT` · 🟢 active

> Flask-like Python API over Actix-Web; 21x Flask on hello-world routes, but it used two cores to the others' one and is about 2.5x Sanic or BlackSheep.

| | |
|---|---|
| **Beats** | Flask on gunicorn with one sync worker (FastAPI, Sanic, Falcon, Bottle, Django and BlackSheep also in the table) |
| **Claimed result** | wrk, 4 threads, 100 connections, one worker each: / BustAPI 33,241 RPS vs Flask 1,563, FastAPI 2,803, Sanic 13,524, BlackSheep 12,271; /json 32,392 vs Flask 1,486; CPU use 209% vs 92-97%. README: 20,000+ RPS, 5x faster than Flask |
| **Workload** | Hello-world text, a small JSON object and a path-parameter route, each hit by wrk for 10 s after a warm-up |
| **Metric** | requests per second |
| **Hardware** | Intel Core i5-8365U @ 1.60GHz (8 threads), 15.4 GB RAM |
| **OS** | Linux 7.0.0-28-generic |
| **Toolchain** | Python 3.13.11 |
| **Measured** | 2026-07-23 |
| **Last commit** | 2026-11-09 |
| **Platforms** | CPython 3.10-3.14 on Linux, macOS and Windows |
| **Install** | pip install bustapi |
| **Links** | [repository](https://github.com/RUSTxPY/BustAPI) · [benchmark](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/benchmarks/README.md) |

## Verdict

On hello-world endpoints BustAPI served about 21x Flask's requests per second (derived from page data), but every framework was limited to one worker while BustAPI's Rust runtime used 209% CPU against about 95% for the others. Against the fastest Python frameworks in the same table, Sanic and BlackSheep at one worker each, the gap is about 2.5-2.7x, roughly what the extra core accounts for. The README's own headline is '5x faster than Flask', and the endpoints do no database or template work.

**Why tier C:** First-party; the wrk-driven script, CPU, Python version and date are published, but only trivial endpoints are measured and CPU use is unequal.

## Use it when

- Simple JSON APIs where Flask's per-request overhead dominates and you want to keep Flask-style decorators

## Skip it when

- Your handlers spend their time in databases, templates or business logic
- You need the Flask extension ecosystem as-is

## How it is fast

HTTP parsing, routing and JSON serialization run in Rust on Actix-Web's threads; Python handlers are called only for the route body, and 'turbo' routes skip the request context and middleware.

## What it costs

- Turbo routes drop middleware, sessions and request context

## Problems with the evidence

- BustAPI used 209% CPU while each 'one worker' competitor was held to one core
- Hello-world endpoints only
- README claims (5x, 20,000+ RPS) differ from the benchmark table

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> > **Date:** 2026-07-23 | **Tool:** `wrk`
>
> — [github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b10…](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/benchmarks/README.md)

> - **CPU:** `Intel(R) Core(TM) i5-8365U CPU @ 1.60GHz` (8 Cores)
>
> — [github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b10…](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/benchmarks/README.md)

> - **Python:** `3.13.11`
>
> — [github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b10…](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/benchmarks/README.md)

> | Endpoint | Metrics | BustAPI (1w) | Flask (1w) | FastAPI (1w) | Sanic (1w) | Falcon (1w) | Bottle (1w) | Django (1w) | BlackSheep (1w) |
>
> — [github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b10…](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/benchmarks/README.md)

> | **`/`** | 🚀 RPS | 🥇 **33,241** | **1,563** | **2,803** | **13,524** | **4,140** | **3,526** | **1,165** | **12,271** |
>
> — [github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b10…](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/benchmarks/README.md)

> |  | 🔥 CPU Usage | 209% | 97% | 92% | 95% | 96% | 96% | 94% | 95% |
>
> — [github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b10…](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/benchmarks/README.md)

> | **`/json`** | 🚀 RPS | 🥇 **32,392** | **1,486** |
>
> — [github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b10…](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/benchmarks/README.md)

> - 🚀 **20,000+ RPS** out of the box — 5x faster than Flask
>
> — [github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b10…](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/README.md)

> "Flask": [         "gunicorn",         "-w",
>
> — [github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b10…](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/benchmarks/benchmark_all.py)

> WRK_THREADS = 4 WRK_CONNECTIONS = 100
>
> — [github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b10…](https://github.com/RUSTxPY/BustAPI/blob/1851a33a0ad699574aea4a49e2911606b1040152/benchmarks/benchmark_all.py)

</details>
