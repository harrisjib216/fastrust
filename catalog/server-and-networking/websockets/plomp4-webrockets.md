# webrockets (Rust WebSocket server for Python and Django)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [WebSockets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3) with Python handlers` · `MIT` · 🟢 active

> A WebSocket server for Python built on axum and fastwebsockets that echoes up to 14x more messages than a single Django Channels/Daphne process and accepts connection bursts far faster.

| | |
|---|---|
| **Beats** | Django Channels on Daphne (also FastAPI on uvicorn and python-websockets), each a single asyncio process |
| **Claimed result** | 100 connections, 20-byte messages: ~84,000 vs ~6,000 msg/sec for Django Channels (~14x; README: up to 10x). 10,000 connections, 1 KB: ~64,000 msg/sec vs ~37,000 (Django Channels), ~32,000 (python-websockets), ~22,000 (FastAPI/uvicorn). Accepting 10,000 connections: ~860ms vs ~133,000ms (~155x) |
| **Workload** | Echo server load test with a C (uSockets) client: 10-10,000 concurrent connections, 20-byte to 16 KB messages, in Docker on one host |
| **Metric** | messages per second; time to accept all connections |
| **Hardware** | Lenovo Thinkpad E16, Intel Core i7-1355U (12 cores), 16 GB RAM |
| **OS** | EndeavourOS Linux, kernel 6.12.61-1-lts |
| **Toolchain** | release profile lto = "fat"; axum 0.8, fastwebsockets 0.10, pyo3 0.27 |
| **Last commit** | 2026-10-16 |
| **Platforms** | CPython 3.10+ wheels |
| **Install** | pip install webrockets (webrockets[django] for the Django integration) |
| **Links** | [repository](https://github.com/plomp4/webrockets) · [documentation](https://webrockets.io/) · [benchmark](https://webrockets.io/benchmarks/) |

## Verdict

The 10-14x figure is a 100-connection echo test; at 10,000 connections the same page shows 64,000 vs 37,000 msg/s (about 1.7x) against Django Channels. webrockets runs Tokio's multi-threaded runtime across all cores while each Python server ran as one asyncio process, so part of the gap is core count rather than per-message efficiency; the connection-time gap (860 ms vs 133 s for 10,000 clients) is the larger practical win.

**Why tier C:** First-party; the C load generator, Docker setup and server code are in the repository and the hardware is stated, but no Python or server versions, worker counts or dates are given, and most numbers are in charts.

## Use it when

- Django or Python apps with many concurrent WebSocket clients or reconnect storms
- You want WebSockets without running a separate ASGI server process per core

## Skip it when

- Your handlers do heavy Python work per message, which the GIL serializes regardless of the server
- You already scale Channels or uvicorn across multiple worker processes

## How it is fast

Connection handling, framing and I/O run on Tokio's multi-threaded runtime in Rust, so connections spread over all cores; Python handler callbacks are invoked only for application logic.

## What it costs

- A separate server and API from Django Channels' consumers
- A compiled wheel

## Problems with the evidence

- Python servers were benchmarked as single processes against a multi-threaded Rust server
- The README's "up to 10x" and the site's "~14x" describe the same scenario
- Most per-scenario results are published only as charts

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> In a simple echo benchmark with 100 concurrent connections, webrockets achieves up to **10x higher throughput** compared to Django Channels with Daphne. See the [full benchmark results](https://webrockets.io/benchmarks/) for detailed comparisons across different scenarios.
>
> — [github.com/ploMP4/webrockets/blob/e26ed9519bcdd3ef6566338ae86dc9ecd…](https://github.com/ploMP4/webrockets/blob/e26ed9519bcdd3ef6566338ae86dc9ecd11e5b22/README.md)

> **Benchmark machine:** Thinkpad E16, Intel Core i7-1355U (12 cores), 16 GB RAM, EndeavourOS Linux (kernel 6.12.61-1-lts)
>
> — [github.com/ploMP4/webrockets/blob/e26ed9519bcdd3ef6566338ae86dc9ecd…](https://github.com/ploMP4/webrockets/blob/e26ed9519bcdd3ef6566338ae86dc9ecd11e5b22/README.md)

> webrockets achieves ~84,000 msg/sec Django Channels with Daphne achieves ~6,000 msg/sec webrockets is approximately 14x faster than Django Channels in this scenario
>
> — [webrockets.io/benchmarks/](https://webrockets.io/benchmarks/)

> webrockets handles 10,000 concurrent connections with ~64,000 msg/sec throughput Django Channels with Daphne achieves ~37,000 msg/sec python-websockets achieves ~32,000 msg/sec FastAPI with uvicorn achieves ~22,000 msg/sec
>
> — [webrockets.io/benchmarks/](https://webrockets.io/benchmarks/)

> webrockets connects all 10,000 clients in ~860ms Django Channels takes ~133,000ms (over 2 minutes) to accept all connections webrockets accepts connections ~155x faster
>
> — [webrockets.io/benchmarks/](https://webrockets.io/benchmarks/)

> Multi-threaded : Unlike Python’s asyncio event loop (which runs in a single thread by default), webrockets uses Tokio’s multi-threaded runtime to distribute connections across multiple CPU cores.
>
> — [webrockets.io/benchmarks/](https://webrockets.io/benchmarks/)

</details>
