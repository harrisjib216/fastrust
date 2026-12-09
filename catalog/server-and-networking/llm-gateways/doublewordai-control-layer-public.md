# Doubleword Control Layer (dwctl)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [LLM gateways and routers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (gateway and the onwards proxy crate), TypeScript dashboard` · `MIT OR Apache-2.0` · 🟢 active

> Rust AI gateway with auth and user management that added far less latency than LiteLLM in its maker's 2025 tests, with headline 450x and 15.3x figures each taken from a different best case.

| | |
|---|---|
| **Beats** | The LiteLLM proxy (Python; version and worker count not stated), with Bifrost (Go) in the same runs, each as a single instance on a GCP e2-medium |
| **Claimed result** | README: 450x less overhead than LiteLLM; launch announcement: 15.3× faster throughput than LiteLLM and 450× lower latency overhead, adding just 2ms at 100 concurrent users. Blog tables (Baseline, dwctl, Bifrost, LiteLLM): 100 users, 0.5 s wait: requests/sec 197.64, 179.72, 154.09, 59.29, P50 502, 504, 577, 1402 ms, P99 527, 892, 908, 3137 ms; 100 users, 0.1 s wait: requests/sec 964.76, 832.55, 160.28, 54.41, P50 102, 110, 489, 1669 ms, P99 106, 154, 1362, 2659 ms; 50 users, 2.0 s wait: requests/sec 24.96, 24.78, 24.80, 22.47, P50 2002, 2003, 2005, 2059 ms, P99 2006, 2259, 2045, 4431 ms. Over the baseline, median overhead is 2 vs 900 ms (450x), 8 vs 1567 ms and 1 vs 57 ms, and p99 overhead 365 vs 2610 ms (7x), 48 vs 2553 ms (53x) and 253 vs 2425 ms (10x), Bifrost's being 39 ms in the last case (derived from page data) |
| **Workload** | A load generator with N workers draining a fixed queue of ~1 KB OpenAI chat requests through each gateway to an axum mock that waits a fixed time before a canned response; three scenarios: 100 users with 0.5 s wait, 100 users with 0.1 s wait, 50 users with 2.0 s wait. Request logging left on at info level; source, gateway and sink on separate machines; one gateway instance each. |
| **Metric** | throughput (requests/sec) and latency percentiles including the mock's wait |
| **Hardware** | GCP e2-medium instances (2 shared vCPUs) for the load source, the gateway under test and the mock sink |
| **Measured** | 2025-10-21 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux containers; Postgres required |
| **Install** | docker compose with the repository's docker-compose.yml (dwctl plus Postgres) |
| **Links** | [repository](https://github.com/doublewordai/control-layer-public) · [documentation](https://doublewordai.github.io/control-layer-public/) · [benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark) |

## Verdict

dwctl did add far less latency than LiteLLM in all three published scenarios, but the two headline figures are each the best case from a different scenario: 450x is the median overhead at 0.5 s upstream wait (2 ms vs 900 ms) and 15.3x the throughput at 0.1 s wait. At the p99 the overhead ratios are 7x, 53x and 10x, and in the low-load scenario dwctl's p99 overhead was 6.5x Bifrost's (derived from page data); the benchmark code linked from the post is no longer public.

**Why tier C:** First-party (written by Doubleword's CTO to launch the product). Machine type, request size, concurrency and upstream wait are stated and the source, sink and gateway ran on separate machines, but no versions of LiteLLM, Bifrost or dwctl, no LiteLLM worker count and no run count are given, and the linked benchmark repository cannot be cloned anonymously.

## Use it when

- You want a self-hosted gateway that puts bearer-token auth and user controls in front of self-hosted models (vLLM, SGLang) with little added latency on small instances.
- Your upstream answers quickly (100 ms or less) at around 100 concurrent requests, the case where dwctl kept within about 8 ms of the baseline median and LiteLLM fell to 54 requests a second.

## Skip it when

- You need LiteLLM's provider coverage and spend, budget and callback features; the post itself describes dwctl as more minimal.
- You are comparing against Bifrost on tail latency at low load: in the 50-user scenario Bifrost's p99 was closer to the baseline than dwctl's.

## How it is fast

A multi-threaded Rust reverse proxy (the onwards crate on Tokio) specialised to OpenAI-style requests, with keys checked against Postgres-backed state, so one small instance uses both vCPUs; LiteLLM on the same 2-vCPU machine runs Python workers that do translation and callbacks in the interpreter.

## What it costs

- Fewer providers and gateway features than LiteLLM; it requires Postgres.
- Built around Doubleword's own inference stack, though it proxies any OpenAI-compatible upstream.

## Problems with the evidence

- The 450x and 15.3x come from different scenarios (median overhead at 0.5 s wait, throughput at 0.1 s wait); no single scenario shows both.
- LiteLLM's version, worker count and configuration are not given; the author chose small 2-vCPU machines partly so as not to disadvantage LiteLLM's Python workers, which also limits every gateway.
- Request logging was left on at info level for all gateways.
- The post's code link (doublewordai/benchmark) no longer clones anonymously, so the harness can't be rerun from the published link.
- Results are from October 2025 against the LiteLLM and Bifrost releases of that time; both have changed since, and LiteLLM now has a Rust-first path for /v1/messages.
- The author notes a probable random blip in dwctl's p99 in the 50-user scenario and did not rerun it.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> The Doubleword Control Layer (dwctl) is the world’s fastest AI model gateway (450x less overhead than LiteLLM).
>
> — [github.com/doublewordai/control-layer-public/blob/481dd70e1810e0491…](https://github.com/doublewordai/control-layer-public/blob/481dd70e1810e0491e53e6f397b6f8a92245bd0d/README.md)

> 15.3× faster throughput than LiteLLM
>
> — [doubleword.ai/resources/doubleword-open-sources-the-worlds-fastest-…](https://www.doubleword.ai/resources/doubleword-open-sources-the-worlds-fastest-ai-gateway)

> 450× lower latency overhead than LiteLLM, adding just 2ms at 100 concurrent users
>
> — [doubleword.ai/resources/doubleword-open-sources-the-worlds-fastest-…](https://www.doubleword.ai/resources/doubleword-open-sources-the-worlds-fastest-ai-gateway)

> We use GCP’s “e2-medium” instances for all three components: the source, the system under test, and the sink.
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> We leave request logging enabled on all the servers, since the docs for each say that it doesn’t cause overhead.
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> First benchmark: 100 concurrent users, 1KB request sizes, wait: 0.5s
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> Requests/sec 200.00 197.64 179.72 154.09 59.29
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> P50 Latency (ms) 500 502 504 577 1402
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> P99 Latency (ms) 500 527 892 908 3137
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> Faster upstream: 100 users, 1KB request sizes, wait: 0.1s
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> Requests/sec 1000.00 964.76 832.55 160.28 54.41
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> P50 Latency (ms) 100 102 110 489 1669
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> P99 Latency (ms) 100 106 154 1362 2659
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> Backing off: 50 concurrent users, 1KB request sizes, wait: 2.0s
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> Requests/sec 25.00 24.96 24.78 24.80 22.47
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> P50 Latency (ms) 2000 2002 2003 2005 2059
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> P99 Latency (ms) 2000 2006 2259 2045 4431
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> I’d suspect we had some random blip here for dwctl that’s increasing the tail latency, but I don’t want to get into redoing experiments
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

> dwctl: Rust, even more minimal (for now).
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

</details>
