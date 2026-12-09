# JustAPI (Rust-core Python web framework, against FastAPI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (Tokio, matchit; PyO3 bindings) with Python handlers` · `MIT` · 🟢 active

> Rust-core Python web framework: 766k req/s vs FastAPI's 36k only on Rust-native schema routes; Python-handler routes run about 60k req/s.

| | |
|---|---|
| **Beats** | FastAPI 0.109.0 on Uvicorn 0.27.0 with 4 workers (Granian 2.7.8 and Robyn 0.88 also measured) |
| **Claimed result** | Hello-world, 100 concurrent connections: native fast path 766k req/s vs FastAPI + Uvicorn 36k and Granian 314k; JSON echo 782k vs 33k. Python-handler routes: ~60k req/s (hello-world 60,297 vs Robyn 39,103); schema-checked Python handler 3,531 req/s vs 724,038 on the native path |
| **Workload** | oha load tests (100 connections) against hello-world, JSON echo and schema-validated JSON endpoints, single-process JustAPI against multi-worker baselines |
| **Metric** | requests per second, p99 latency, RSS |
| **Hardware** | 13th Gen Intel Core i5-13600K (6P+8E cores, 20 threads), 31 GiB |
| **OS** | CachyOS, Linux 7.1.2 |
| **Toolchain** | oha 1.14.0; fastapi 0.109.0, uvicorn 0.27.0, granian 2.7.8; JustAPI release build via maturin |
| **Measured** | 2026-07 |
| **Last commit** | 2026-08-09 |
| **Platforms** | CPython wheels; free-threaded 3.14t supported |
| **Install** | pip install justapi |
| **Links** | [repository](https://github.com/swadhinbiswas/JustAPI) · [benchmark](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/BENCHMARKS.md) |

## Verdict

The 766k req/s headline against FastAPI's 36k is the native fast path, where a schema-backed route is validated and echoed entirely in Rust with no Python handler; the README's own caveats put ordinary Python-handler routes at about 60k req/s, and a schema-checked Python handler measured 3,531 req/s against 724,038 on the native path. Against Robyn, Python-handler routes were 1.2-1.5x faster on release builds. Real, but far smaller than the headline for apps whose logic is in Python; FastAPI 0.109 and Uvicorn 0.27 are also early-2024 releases.

**Why tier A:** First-party, but an append-only ledger in the repository gives the machine (i5-13600K), kernel, tool versions, commands (oha) and history, including runs where JustAPI lost.

## Use it when

- Services with many schema-validated pass-through endpoints that fit the native path
- Replacing FastAPI where the Python handler is a thin layer

## Skip it when

- Endpoints whose work is in Python: throughput is GIL-bound (about 60k req/s, 3.5k with schema checks in Python)
- You need FastAPI's ecosystem and maturity

## How it is fast

Routing, HTTP, validation and serialization run in Rust on Tokio; routes registered with native=True and a schema are validated and answered entirely in Rust without entering Python or taking the GIL.

## What it costs

- Native path only echoes the validated body; transforms need a Python handler

## Problems with the evidence

- Headline compares a Rust-only path with Python handlers in FastAPI
- Baseline FastAPI 0.109.0 and Uvicorn 0.27.0 date from early 2024
- Ledger figures for the Python path vary between entries

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Hello-world, 100 concurrent connections, 30s, same hardware.
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/README.md)

> | **JustAPI (native fast path)** | **766k req/s** | **782k req/s** | **0.48 ms** | **12 MB** |
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/README.md)

> | Granian (ASGI) | 314k | 145k | 0.74 ms | 37 MB |
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/README.md)

> | FastAPI + Uvicorn | 36k | 33k | 24.63 ms | 29 MB |
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/README.md)

> Routes without a `Schema` fall back to the Python handler path (~60k req/s). The ~700k numbers apply to routes with `native=True` + `Schema`.
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/README.md)

> - **CPU:** 13th Gen Intel Core i5-13600K (6P+8E cores, 20 threads)
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/BENCHMARKS.md)

> | fastapi | 0.109.0 | `pip install fastapi` |
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/BENCHMARKS.md)

> ### Verdict vs Uvicorn+FastAPI baseline (same hardware, 4 workers)
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/BENCHMARKS.md)

> | hello-world (GET, tiny JSON) | 60,297 | 39,103 | **JustAPI ×1.54** |
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/BENCHMARKS.md)

> Registering a route with `native=True` (and a `Schema`) serves it entirely in Rust — the request body is validated against the JSON schema via the Rust validator and, on success, echoed back as the response. No Python handler is invoked and no `Request` object is built.
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/BENCHMARKS.md)

> | Python handler + schema check | `/validate` | 3,531 | 421.5 ms |
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/BENCHMARKS.md)

> | **Native Rust handler** (`native=True`) | `/validate_native` | **724,038** | — |
>
> — [github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514…](https://github.com/swadhinbiswas/JustAPI/blob/c682305ea398872af9c770e549514c0cffcf609f/BENCHMARKS.md)

</details>
