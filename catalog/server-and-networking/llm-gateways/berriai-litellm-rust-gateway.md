# LiteLLM Rust gateway (LITELLM_RUST_FIRST)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [LLM gateways and routers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (axum gateway, router, transforms) in front of the Python proxy, which handles every request the Rust side does not admit` · `MIT` · 🟢 active

> LiteLLM's Rust front end for its Python proxy: far lower overhead in vendor runs, but the big ratios came from a toy forwarder and a branch, and the shipped path covers only /v1/messages.

| | |
|---|---|
| **Beats** | The LiteLLM Python proxy (FastAPI/uvicorn, 4 workers in the full-feature run) on the same pod size and the same mock upstream |
| **Claimed result** | June launch post: the Rust gateway adds about 0.05ms of overhead per request against about 7.5ms for the LiteLLM Python path, and serves about 15x the throughput (453 to 6,782 requests per second) on about 11x less memory (359MB to 32MB). July AIGatewayBench, local mock, no logging, spend tracking or persistence: p99 added latency 0.66 ms (Rust) vs 257.734 ms (Python), peak RSS 21.848 vs 329.454 MB; at concurrency 16 p99 added 0.327 vs 251.34 ms and 721.78 vs 158.38 requests/s; throughput ceiling at concurrency 64 2814.35 vs 177.47 requests/s. November full-feature run at 50 rps (virtual keys, budgets, rate limits, spend logs, Prometheus, S3 logs, header hooks): overhead p50 0.9 vs 79.3 ms, p99 1.8 vs 1,587.8 ms, CPU 0.15 vs 2.92 cores, peak memory 357 vs 9,553 MiB; Python served 78.9% of requests at 75 rps and 29.3% at 100 rps, Rust 100%. December v1.112.0 post: CPU per unary request from 16.1 ms to 0.7 ms and per larger stream from 34.2 ms to 1.15, median latency about 1.8 ms against 16 to 34 ms. Ratios: 150x (June), 390x p99 and 15.9x throughput (July, concurrency 64), 88x p50 and 882x p99 at 50 rps (November), 23x and 30x CPU per request (December) (derived from page data) |
| **Workload** | Gateway overhead against a mock LLM upstream. November run: Kubernetes on AWS, one 4-core 16 GiB pod per gateway, 5 minutes per rate from 10 to 100 rps, half /v1/chat/completions and half /v1/messages with half of each streamed, 10k-50k token contexts, scripted 200-800 ms time to first token and 1-5 s total, 20 model groups of 4 deployments (half of the messages groups via Bedrock), 1,000 virtual keys with budgets and limits; overhead is observed time minus the mock's scripted time minus a direct-to-mock run at the same rate. July run: one host, Anthropic Messages bodies to a Rust mock, closed-loop concurrency 1 to 64. June run: a thin axum forwarder vs litellm.acompletion over uvicorn at 10 concurrent clients. December: single-request quantiles on 2 cores, modelled into traffic mixes. |
| **Metric** | added latency (p50, p99), throughput, CPU and peak memory |
| **Hardware** | November: AWS m7i.4xlarge Kubernetes nodes, 4 dedicated cores and 16 GiB per gateway pod; July and June: one host, not described; December: 2 cores |
| **OS** | Linux (Kubernetes) for the November run; otherwise not stated |
| **Toolchain** | November: LiteLLM Rust built with fat LTO and LiteLLM Python, both from BerriAI/litellm commit 5990e10f, Python with 4 workers; the workspace pins rustc 1.98.0 today |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux; the standard LiteLLM Docker image |
| **Install** | Set LITELLM_RUST_FIRST=true on the standard LiteLLM image, v1.112.0 or later |
| **Links** | [repository](https://github.com/BerriAI/litellm) · [documentation](https://docs.litellm.ai/rust-migration) · [benchmark](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/README.md) |

## Verdict

Every published run has the Rust path adding a fraction of a millisecond to a few milliseconds where the Python proxy adds tens to thousands, so the direction is not in doubt. But the 150x launch figure came from a thin axum forwarder rather than LiteLLM's gateway, the 88x median and 882x p99 at 50 rps came from an unreleased branch implementing a subset of the features (derived from page data), and what shipped in v1.112.0 serves only /v1/messages for a handful of providers and key types, with the vendor reporting median latency of about 1.8 ms against 16 to 34 ms for Python.

**Why tier C:** First-party: LiteLLM's maintainers measured their own Rust and Python gateways. The harness, Kubernetes lane, generated configs and chart data are public with the commit, instance type and pod sizes stated, but every configuration is a single run, the Rust build benchmarked in November was a branch, and the per-request CPU and heap profiles are not in the repository. An August test by a competitor of the then-current rust: true hybrid mode found far smaller gains.

## Use it when

- You already run the LiteLLM proxy and most of your traffic is /v1/messages to Anthropic, Azure AI, Bedrock or Vertex AI with master keys, rate-limited virtual keys or JWT callers, which is what the Rust path admits today.
- Python worker CPU or memory is what limits your LiteLLM deployment: in the vendor's full-feature run the Python proxy needed 2.92 cores and 9.5 GiB at 50 rps and fell over at 75 rps.

## Skip it when

- Your traffic is mainly /v1/chat/completions, /v1/responses or other routes, or your keys carry team, owner, organization or project settings; those requests are forwarded to Python and get no speedup.
- You need the speedups in the June or November posts: the first measured a thin axum forwarder and the second an unreleased branch, and the December post says main still uses about twice the CPU per request of that branch.
- You depend on custom Python hooks or callbacks, which the Rust path does not run, so such configurations stay on Python.

## How it is fast

An axum server takes the public port and admits requests it can serve completely in Rust (auth from an in-process key cache, rate limits as parallel Redis calls, routing with in-memory cooldowns, request translation, spend logging); passthrough bodies are sent upstream without reserializing, and a stream holds about 0.47 MB of per-call state instead of several parsed and re-encoded copies of the body. Everything else is forwarded over loopback to the Python workers beside it.

## What it costs

- Two runtimes in one deployment: a Rust process takes one of the worker slots and proxies unsupported requests to Python over loopback, adding about 100 µs to those.
- Feature coverage is partial and grows release by release; a model group with any deployment on an unsupported provider falls back to Python entirely.

## Problems with the evidence

- The June 0.05 ms vs 7.5 ms (150x) result compared a thin Rust axum forwarding gateway with litellm.acompletion over uvicorn, not LiteLLM's gateway.
- The November full-feature Rust build was a branch implementing a subset of LiteLLM's features; the Python proxy ran custom callbacks as stand-ins for the Rust hooks. Single run per configuration, with runs drifting about 0.7 ms.
- In the July local runs Rust and Bifrost traded places across concurrency (Bifrost lower at 1 and 64, Rust at 4 and 16), so the "7x lower overhead than Bifrost" headline in that post is not borne out by its own sweep, as Bifrost's maintainers and a DEV write-up pointed out.
- In August, agentgateway's maintainers measured LiteLLM 1.98.0 with rust: true (the earlier hybrid mode, Python server with Rust transforms, 2 workers) at 984 QPS and 46.60 ms p99 at 900 QPS, so the gains belong to the newer Rust-first server, not to every Rust mode.
- The December figures are modelled from single-request quantiles on 2 cores against a mock, and the post's own traffic-mix example leaves the p99 close to Python's (21.61 ms vs 22.81 ms) when 30% of requests fall back.
- All runs use mock upstreams; against a real model the gateway's share of latency is small, which LiteLLM's hosted test against Anthropic showed (both LiteLLM arms within noise of direct).
- Open Gateway Bench, run by the competing einfachllm gateway project (December 2026, LiteLLM v1.112.0 image pinned by digest), independently confirmed that the Rust path admits only /v1/messages for Claude deployments on Anthropic, with the master key declared in the config file and spend logging on, and measured it at p50 6.2 ms and p99 14.3 ms including its fake upstream's time at 32 concurrent clients, without a Python-path run under the same conditions to compare.

## Evidence

<details>
<summary>32 quotes from the sources, checked 2026-12-10</summary>

> The Rust gateway serves about 15x the throughput (453 to 6,782 requests per second) on about 11x less memory (359MB to 32MB), and cuts per-request overhead from about 7.5ms on the Python path to about 0.05ms, well under the 1ms we commit to.
>
> — [docs.litellm.ai/blog/litellm-rust-launch](https://docs.litellm.ai/blog/litellm-rust-launch)

> We built a small harness: a mock upstream, a thin Rust forwarding gateway (axum), the same forwarding path running through LiteLLM today (litellm.acompletion over uvicorn), and a load client that times each request in microseconds. At 10 concurrent clients against the same mock, the Rust gateway adds about 0.05ms of overhead per request; the LiteLLM Python path adds about 7.5ms. That is roughly 15…
>
> — [docs.litellm.ai/blog/litellm-rust-launch](https://docs.litellm.ai/blog/litellm-rust-launch)

> Every gateway forwards the Anthropic Messages body with no logging callbacks, spend tracking, or persistence enabled.
>
> — [docs.litellm.ai/blog/rust-ai-gateway-benchmarks](https://docs.litellm.ai/blog/rust-ai-gateway-benchmarks)

> roughly 7x lower overhead and 9x less memory than the next-closest gateway (Bifrost)
>
> — [docs.litellm.ai/blog/rust-ai-gateway-benchmarks](https://docs.litellm.ai/blog/rust-ai-gateway-benchmarks)

> litellm-rust,0.66,21.848 litellm-python,257.734,329.454
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/overhead_comparison.csv)

> litellm-rust,16,22.673467,23.000501,0.32703400000000116,735.6020117118765,721.78633667653,0 litellm-python,16,22.673467,274.018319,251.34485200000003,735.6020117118765,158.38587626854624,0
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/latency_vs_concurrency.csv)

> litellm-rust,1,21.981512000000002,22.86892,0.8874079999999971,46.24469945691342,45.24563873819559,0
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/latency_vs_concurrency.csv)

> bifrost,1,21.981512000000002,22.73033,0.7488179999999964,46.24469945691342,44.82304680654159,0
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/latency_vs_concurrency.csv)

> litellm-rust,64,24.015417,64.299497,40.28408,2855.6946976456065,2722.165164657367,0
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/latency_vs_concurrency.csv)

> bifrost,64,24.015417,52.698799,28.683382,2855.6946976456065,2719.0810210934505,0
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/latency_vs_concurrency.csv)

> litellm-rust,64,2814.3531702101873,26.94463,0,21.075000000000003,0.29710336 litellm-python,64,177.47657272613287,557.355887,0,98.90089285714289,0.349659136
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/throughput_ceiling.csv)

> At 50 requests per second, with every gateway on its own 4-core, 16 GiB pod and the features production gateways run turned on (virtual keys, budgets and rate limits, spend logs, Prometheus metrics, S3 request logs and header hooks; Portkey's open-source gateway has none of these):
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/README.md)

> | LiteLLM (Rust) | 0.9 | 1.8 | 0.15 | 357 |
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/README.md)

> | LiteLLM (Python v1) | 79.3 | 1,587.8 | 2.92 | 9,553 |
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/README.md)

> Both LiteLLM arms are within noise of direct Anthropic
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/README.md)

> 75,LiteLLM Python,full,78.9,42230.2,119572.7,2.4,4.0,42227.8,119568.7,3.83,13753 100,LiteLLM Python,full,29.3,56917.1,173340,2.3,3.8,56914.8,173336.2,3.86,16076
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/better-benchmarks/sweep.csv)

> 100,LiteLLM Rust,full,100,2.7,4.7,2.3,3.8,0.4,0.9,0.26,659
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/better-benchmarks/sweep.csv)

> Hardware for the sweep and the 1M runs: Kubernetes on AWS, m7i.4xlarge nodes, one pod per gateway with 4 dedicated cores and 16 GiB.
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/better-benchmarks/README.md)

> (Python with 4 workers), Bifrost and Portkey as pinned in `lanes/k8s`. Single run of each configuration.
>
> — [github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa…](https://github.com/BerriAI/ai-gateway-bench/blob/44365ca99307c2fde47c7ca0aa5e17c1665dcf38/results/better-benchmarks/README.md)

> The rust implementation is a branch which we used in order to flesh out how we would handle some of our richer featureset, if we are able to rethink it with performance in mind.
>
> — [docs.litellm.ai/blog/better-benchmarks](https://docs.litellm.ai/blog/better-benchmarks)

> Everything in this branch is compatible with a subset of LiteLLM's extensive featureset.
>
> — [docs.litellm.ai/blog/better-benchmarks](https://docs.litellm.ai/blog/better-benchmarks)

> LiteLLM Rust: built with fat LTO from commit 5990e10f
>
> — [docs.litellm.ai/blog/better-benchmarks](https://docs.litellm.ai/blog/better-benchmarks)

> A request that sends the response all at once drops from 16.1 ms of CPU to 0.7 ms, and a larger stream drops from 34.2 ms to just 1.15. Similarly, we're seeing median latency on the order of 1.8 ms, as compared to 16 to 34 ms on the Python proxy.
>
> — [docs.litellm.ai/blog/rust-messages-native-gateway](https://docs.litellm.ai/blog/rust-messages-native-gateway)

> Our experimental branch that we ran the benchmarks on is using roughly half the CPU per request as current main
>
> — [docs.litellm.ai/blog/rust-messages-native-gateway](https://docs.litellm.ai/blog/rust-messages-native-gateway)

> Modelled from single-request latency quantiles measured against a mock upstream on 2 cores.
>
> — [docs.litellm.ai/blog/rust-messages-native-gateway](https://docs.litellm.ai/blog/rust-messages-native-gateway)

> Today the gateway serves the master key, virtual keys whose only limits are rpm, tpm, tpd, parallel request and per-model limits, and JWT callers that belong to a team or name a user.
>
> — [docs.litellm.ai/blog/rust-messages-native-gateway](https://docs.litellm.ai/blog/rust-messages-native-gateway)

> v1.112.0 shipped on December 1 behind LITELLM_RUST_FIRST=true, serving Claude on Anthropic and Azure AI.
>
> — [docs.litellm.ai/rust-migration](https://docs.litellm.ai/rust-migration)

> LiteLLM: rust: true, 2 workers, image with 1.98.0
>
> — [agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litellm-rust-mode/)

> P99 was 1.45 ms versus 46.60 ms for LiteLLM.
>
> — [agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litel…](https://agentgateway.dev/blog/2026-08-13-benchmarking-agentgateway-vs-litellm-rust-mode/)

> The two trade places: Bifrost is lower at concurrency 1 and 64, LiteLLM Rust at 4 and 16.
>
> — [dev.to/therealmrmumba/is-litellm-rust-really-7x-faster-a-closer-loo…](https://dev.to/therealmrmumba/is-litellm-rust-really-7x-faster-a-closer-look-at-the-numbers-497m)

> - only `POST /v1/messages`, for a **Claude deployment on Anthropic** (Bedrock,   Vertex AI and Azure AI follow in 1.113);
>
> — [raw.githubusercontent.com/einfachllm/opengatewaybench/146170c1fc856…](https://raw.githubusercontent.com/einfachllm/opengatewaybench/146170c1fc856a001344e71b1d2ee339620a8f4740ec213e83d8cde71ca2a434/targets/litellm/NOTES.md)

> Measured on the fake, pinned digest, `/v1/messages`, 32 concurrent clients, 600 requests: **p50 6.2 ms / p99 14.3 ms** including the fake's own time.
>
> — [raw.githubusercontent.com/einfachllm/opengatewaybench/146170c1fc856…](https://raw.githubusercontent.com/einfachllm/opengatewaybench/146170c1fc856a001344e71b1d2ee339620a8f4740ec213e83d8cde71ca2a434/targets/litellm/NOTES.md)

</details>
