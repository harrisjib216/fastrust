# agentgateway (LLM proxy mode)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [LLM gateways and routers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Linux Foundation Rust proxy for LLM, MCP and agent traffic whose maintainers measured 54-70x lower latency than the LiteLLM proxy at the same 3,000 QPS against a mock.

| | |
|---|---|
| **Beats** | The LiteLLM proxy (ghcr.io/berriai/litellm main-latest, 18 workers) forwarding OpenAI chat completions to the same mock; in a follow-up, LiteLLM 1.98.0 with rust: true and 2 workers on Anthropic Messages |
| **Claimed result** | Part 1 (maximum throughput, 32 connections, 3 s): agentgateway 36933.62 QPS at p50 0.831ms, p90 1.533ms, p99 1.970ms; LiteLLM 3198.48 QPS at p50 7.076ms, p90 17.986ms, p99 32.192ms; peak memory 28.79 MiB vs 11.81 GiB; the post sums this up as ~11.5× higher throughput and ~500× lower memory usage. Part 2 (target 3,000 QPS, 30 s): agentgateway 2998.94 QPS at p50 0.227ms, p90 0.249ms, p99 0.436ms, average CPU 13.42%, peak memory 17.07 MiB; LiteLLM 2465.89 QPS at p50 12.318ms, p90 19.739ms, p99 30.626ms, average CPU 345.51%, peak memory 11.69 GiB. Against LiteLLM 1.98.0 with rust: true (Anthropic Messages, 2 workers): 35501.62 vs 983.56 QPS at maximum throughput, and at 900 QPS p99 1.45 ms vs 46.60 ms. Part 2 ratios: 54x lower p50, 70x lower p99, 26x less average CPU; Rust-mode run: 36x the throughput and 32x lower p99 at 900 QPS (derived from page data) |
| **Workload** | Fortio with 32 connections sending ~1 KB non-streaming chat requests through each gateway to howardjohn/hyper-server, a mock that returns a fixed response immediately; all three containers under Docker Compose on one host. Maximum-throughput runs last 3 s per gateway, fixed-rate runs 30 s. LiteLLM runs with a one-model config and no database; agentgateway with its llm config pointing at the mock. |
| **Metric** | throughput (QPS) and client-observed latency percentiles, including the mock hop; container CPU and memory |
| **Hardware** | Not stated; the harness sets LiteLLM's workers to the host CPU count (sysctl hw.ncpu, so likely a Mac) and the June runs logged 18 workers |
| **OS** | Docker Compose on the author's machine; not stated |
| **Toolchain** | agentgateway release images (1.3-era in June, 1.4.0 in August; the compose file now pins v1.4.1); LiteLLM ghcr.io/berriai/litellm:main-latest (June) and 1.98.0 (August); Fortio |
| **Measured** | 2026-06-26 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS binaries, container images, Kubernetes (Gateway API) controller |
| **Install** | docker run ghcr.io/agentgateway/agentgateway, the install script from agentgateway.dev, or the Helm chart for Kubernetes |
| **Links** | [repository](https://github.com/agentgateway/agentgateway) · [documentation](https://agentgateway.dev/docs/) · [benchmark](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm-part-2/) |

## Verdict

At the same 3,000 QPS target agentgateway's median and p99 were 54x and 70x lower than LiteLLM's (derived from page data), LiteLLM fell 18% short of the rate, and the scripts, configs and raw Fortio output are public. The size of the gap matches what LiteLLM's own maintainers measured for their Python proxy, though these are the agentgateway maintainers' runs on one unnamed machine with the mock and load generator alongside.

**Why tier C:** First-party: the posts are on agentgateway's blog by one of its maintainers. The harness (Docker Compose, Fortio wrapper, configs) and every run's raw results are in a public repository, but the host is not described beyond what the worker count implies, the LiteLLM image is the floating main-latest tag in the first two posts, and each configuration was run once, the maximum-throughput runs for only 3 seconds.

## Use it when

- You need a self-hosted LLM gateway whose own overhead stays under a millisecond at thousands of requests a second, for example for embeddings, classifiers or agent loops with many short calls.
- Memory per instance matters: agentgateway stayed under 35 MiB in every run, while LiteLLM with 18 workers held about 11.7 GiB.

## Skip it when

- You rely on LiteLLM's control plane (virtual keys with budgets, spend tracking, its admin UI and callbacks); none of that was enabled in these runs, so they compare bare forwarding.
- Your requests wait hundreds of milliseconds or seconds on a model; the posts note the difference then matters much less.

## How it is fast

A single multi-threaded Rust process (Tokio and hyper) that translates and forwards LLM requests without per-worker interpreter processes; LiteLLM runs one Python process per worker, each holding its own copy of the proxy, which is where most of the 11-12 GB in these runs went.

## What it costs

- Fewer LLM-specific control-plane features than LiteLLM; the project publishes a guide for migrating LiteLLM proxy configurations, but these runs did not compare features.
- Configuration is YAML or Kubernetes Gateway API resources rather than LiteLLM's model list and database-backed keys.

## Problems with the evidence

- The benchmark is the agentgateway maintainers' own, run once per configuration on an unnamed machine with the gateways, mock and Fortio sharing it under Docker.
- LiteLLM was given one worker per CPU (18) in June and only 2 in the August Rust-mode run, which is why its memory and throughput differ so much between the posts.
- Latencies include the mock hop; there is no direct-to-mock baseline to subtract.
- The maximum-throughput runs last 3 seconds per gateway, short for a Python proxy that is still warming up.
- The June LiteLLM image is the floating main-latest tag, so the exact LiteLLM version is not recorded in those posts.
- LiteLLM's rust: true mode measured in August was the earlier hybrid design; LiteLLM's Rust-first server (v1.112.0, December 2026) was not tested.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> A mock LLM server immediately returns a fixed response so the benchmark measures proxy overhead rather than model inference time.
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/)

> litellm,fortio,0,32,3,1104,10186,3198.48qps,7.076ms,17.986ms,32.192ms
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/)

> agentgateway,fortio,0,32,3,1104,110831,36933.62qps,0.831ms,1.533ms,1.970ms
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/)

> perf-agentgateway,4,104.80%,243.02%,22.38MiB,28.79MiB
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/)

> perf-litellm,4,330.79%,1075.38%,11.81GiB,11.81GiB
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/)

> ==> LiteLLM workers: 18
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/)

> ~11.5× higher throughput
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/)

> ~500× lower memory usage
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm/)

> litellm,fortio,3000,32,30,1104,74008,2465.89qps,12.318ms,19.739ms,30.626ms
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm-part-2/)

> agentgateway,fortio,3000,32,30,1104,89984,2998.94qps,0.227ms,0.249ms,0.436ms
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm-part-2/)

> perf-agentgateway,21,13.42%,29.47%,13.15MiB,17.07MiB
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm-part-2/)

> perf-litellm,21,345.51%,1158.47%,11.67GiB,11.69GiB
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm-part-2/)

> It averaged 2,466 QPS, about 18% below the requested throughput, completing 74,008 requests during the same period.
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm-part-2/)

> If your application spends hundreds of milliseconds waiting for an LLM response, proxy latency becomes less significant.
>
> — [agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-06-26-benchmarking-agentgateway-vs-litellm-part-2/)

> litellm,fortio,0,32,3,1114,2982,983.56qps,32.139ms,48.528ms,71.451ms
>
> — [agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litellm-rust-mode/)

> agentgateway,fortio,0,32,3,1114,106525,35501.62qps,0.863ms,1.644ms,1.972ms
>
> — [agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litellm-rust-mode/)

> P99 was 1.45 ms versus 46.60 ms for LiteLLM.
>
> — [agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litellm-rust-mode/)

> LiteLLM: rust: true, 2 workers, image with 1.98.0
>
> — [agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litellm-rust-mode/)

> | LiteLLM workers | CPU count | Set via `DEFAULT_NUM_WORKERS_LITELLM_PROXY` |
>
> — [github.com/linsun/litellm-agw-perf/blob/a21a91e1413fc62f0f166191ad4…](https://github.com/linsun/litellm-agw-perf/blob/a21a91e1413fc62f0f166191ad4aa1b5b7d0ec05/README.md)

> LITELLM_WORKERS="$(sysctl -n hw.ncpu 2>/dev/null || nproc)"
>
> — [github.com/linsun/litellm-agw-perf/blob/a21a91e1413fc62f0f166191ad4…](https://github.com/linsun/litellm-agw-perf/blob/a21a91e1413fc62f0f166191ad4aa1b5b7d0ec05/scripts/run-benchmark.sh)

> image: ghcr.io/berriai/litellm:main-latest
>
> — [github.com/linsun/litellm-agw-perf/blob/a21a91e1413fc62f0f166191ad4…](https://github.com/linsun/litellm-agw-perf/blob/a21a91e1413fc62f0f166191ad4aa1b5b7d0ec05/docker-compose.yml)

> Running fortio to litellm at 900 QPS for 30s and 32 connections...
>
> — [agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litellm-rust-mode/)

</details>
