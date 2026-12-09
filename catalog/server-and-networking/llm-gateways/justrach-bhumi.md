# Bhumi (Python LLM API client with a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [LLM gateways and routers](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (Tokio and reqwest) with a Python API` · `Apache-2.0` · 🟢 active

> Python LLM client with a Rust networking core; its speed claims rest on a few hosted-API calls, and its own analysis finds async calls 2.3x slower than the openai library.

| | |
|---|---|
| **Beats** | LiteLLM's Python client, the official openai Python library, and Google's GenAI SDK |
| **Claimed result** | Gemini comparison: response time LiteLLM 13.79s, native 5.55s, Bhumi 4.26s, Google GenAI 6.76s; throughput 3.48, 8.65, 11.27 and 7.10 requests/s; peak memory 275.9MB, 279.6MB, 284.3MB, 284.8MB; 'up to 3.2x'. Against the openai library (5 requests): sync 6.630s vs 10.582s (1.60x faster), async 4.957s vs 2.140s (2.3x slower) |
| **Workload** | Chat completion requests to hosted Gemini and OpenAI models from Python, sequential and with asyncio.gather |
| **Metric** | response time, requests per second, peak memory |
| **Measured** | 2025-01-31 |
| **Last commit** | 2026-01-22 |
| **Platforms** | Python 3.8+ wheels for Linux, macOS and Windows |
| **Install** | pip install bhumi |
| **Links** | [repository](https://github.com/justrach/bhumi) · [documentation](https://pypi.org/project/bhumi/) · [benchmark](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/README.md) |

## Verdict

The README's '2-3x faster' and 'up to 3.2x' throughput rest on calls to hosted LLM APIs, where response time is set by the provider's generation, not by the client; the January 2025 Gemini comparison gives Bhumi 4.26 s mean response against 5.55 s for the native SDK and 13.79 s for LiteLLM, with no request count or variance. The repository's own later analysis, from 5 requests to OpenAI, has Bhumi 1.60x faster in sync mode but 2.3x slower in async mode than the openai library, and blames the Rust core's extra async layer. Memory use is the same as the alternatives.

**Why tier D:** First-party, a handful of live API calls whose latency is dominated by the remote model; the headline figures come from a chart image and a summary list without method.

## Use it when

- You want one client for several LLM providers and sync calls are your pattern

## Skip it when

- Async workloads: the repository's own measurement has it 2.3x slower than the openai library
- You expect client-side speedups on calls dominated by model latency

## How it is fast

Requests go from Python through PyO3 to a Tokio runtime and reqwest, with buffering and batching tuned by an evolutionary search; for remote LLM calls the provider's generation time dominates whatever the client saves.

## What it costs

- Extra async layers (Python to Rust to Tokio) add overhead per request

## Problems with the evidence

- 5 requests per mode in the later analysis; no request count for the Gemini chart
- Live API latency varies run to run
- Gemini numbers dated January 2025 from a chart filename

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> - 🚀 **Fastest AI inference client** – Outperforms alternatives with **2-3x higher throughput**
>
> — [github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa30…](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/README.md)

> !alt text
>
> — [github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa30…](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/README.md)

> - LiteLLM: 13.79s - Native: 5.55s - Bhumi: 4.26s - Google GenAI: 6.76s
>
> — [github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa30…](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/README.md)

> - LiteLLM: 3.48 - Native: 8.65 - Bhumi: 11.27 - Google GenAI: 7.10
>
> — [github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa30…](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/README.md)

> - LiteLLM: 275.9MB - Native: 279.6MB - Bhumi: 284.3MB - Google GenAI: 284.8MB
>
> — [github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa30…](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/README.md)

> These benchmarks demonstrate Bhumi's superior performance, particularly in throughput where it outperforms other solutions by up to 3.2x.
>
> — [github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa30…](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/README.md)

> Sync:  10.582s total, 2.116s avg    Async: 2.140s total, 1.324s avg
>
> — [github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa30…](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/PERFORMANCE_ANALYSIS.md)

> Sync:  6.630s total, 1.326s avg  ✅ 1.60x FASTER    Async: 4.957s total, 1.597s avg  ❌ 0.43x slower (2.3x slower)
>
> — [github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa30…](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/PERFORMANCE_ANALYSIS.md)

> Bhumi's async performance is slower because of **architectural overhead** in the current implementation:
>
> — [github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa30…](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/PERFORMANCE_ANALYSIS.md)

> def benchmark_openai_sync(num_requests: int = 5):
>
> — [github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa30…](https://github.com/justrach/bhumi/blob/355545d6b8ec2e35b9976ae8e2977c76fa303f1d/benchmark_openai_vs_bhumi.py)

</details>
