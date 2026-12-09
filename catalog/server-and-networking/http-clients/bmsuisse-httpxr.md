# httpxr (httpx-compatible HTTP client with a Rust transport)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP clients](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A port of httpx's API onto a Rust networking, TLS and compression stack, two to three times faster than httpx for sequential requests and much faster under concurrency.

| | |
|---|---|
| **Beats** | httpx (also aiohttp, urllib3, niquests and Rust-backed clients) |
| **Claimed result** | Median ms: Single GET 0.23 vs httpx 0.34; 50 sequential GETs 7.05 vs 19.13 (~2.3× claimed); 50 concurrent GETs 4.83 vs 70.51 (~12× claimed). pyreqwest 6.10 ms on 50 sequential GETs, httpr 0.15 ms on a single GET |
| **Workload** | GET requests to a local ASGI server (uvicorn): a single GET, 50 sequential GETs and 50 concurrent GETs, 100 rounds each, against 10 HTTP libraries |
| **Metric** | median wall time per scenario (ms) |
| **Last commit** | 2026-03-08 |
| **Platforms** | CPython 3.10-3.13 |
| **Install** | pip install httpxr |
| **Links** | [repository](https://github.com/bmsuisse/httpxr) · [documentation](https://bmsuisse.github.io/httpxr/) · [benchmark](https://github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md#benchmarks) |

## Verdict

Against a local uvicorn server, 50 sequential GETs take 7.05 ms against 19.13 ms for httpx and 50 concurrent GETs 4.83 ms against 70.51 ms, so the README's ~2.3x and ~12x are, if anything, below its own table. A single GET is only 0.23 vs 0.34 ms, and minimal Rust clients (httpr, pyreqwest) are faster on single and sequential requests.

**Why tier C:** First-party; the pytest-benchmark harness and reproduction commands are in the README, but no hardware, Python or httpx version and no date.

## Use it when

- Code written against httpx that makes many requests, especially concurrently
- You want httpx's API (auth flows, hooks, mounts) rather than a minimal Rust client

## Skip it when

- Single requests where latency is dominated by the network
- Lowest per-request overhead matters more than httpx compatibility; minimal clients like pyreqwest are faster

## How it is fast

Connections, TLS, HTTP parsing and decompression run in Rust outside the GIL, so concurrent requests are not serialized through httpx's Python transport, while the Python layer still builds full httpx-style Response, URL and Headers objects.

## What it costs

- A reimplementation of httpx that must track upstream behaviour
- Native wheels rather than pure Python

## Problems with the evidence

- Local-loopback server; real network latency shrinks the relative gain
- No hardware or versions stated
- The README's ~2.3x and ~12x do not match its own table (19.13/7.05 and 70.51/4.83 are larger)

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> All benchmarks run against **10 HTTP libraries** on a local ASGI server (uvicorn), 100 rounds each.
>
> — [github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d0…](https://github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md)

> | Single GET | **0.23** | 0.15 | 0.17 | 0.19 | 0.22 | 0.23 | 0.31 | 0.33 | 0.34 | 0.43 | | 50 Sequential GETs | **7.05** | 6.73 | 6.10 | 9.34 | 9.50 | 12.35 | 13.34 | 15.80 | 19.13 | 19.28 | | 50 Concurrent GETs | **4.83** | 7.40 | 6.53 | 7.39 | 6.63 | 11.39 | 14.19 | 9.50 | 70.51 | 20.62 |
>
> — [github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d0…](https://github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md)

> | Scenario | httpxr | httpr | pyreqwest | ry | aiohttp | curl_cffi | urllib3 | rnet | httpx | niquests |
>
> — [github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d0…](https://github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md)

> **~2.3× faster** than httpx for sequential workloads
>
> — [github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d0…](https://github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md)

> **~12× faster** than httpx under concurrency (GIL-free Rust)
>
> — [github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d0…](https://github.com/bmsuisse/httpxr/blob/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md)

</details>
