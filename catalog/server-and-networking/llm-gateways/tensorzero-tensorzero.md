# TensorZero Gateway

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [LLM gateways and routers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (gateway), with Python and Node clients and a TypeScript UI` · `Apache-2.0` · 🔴 abandoned

> Rust LLM gateway that measured far lower latency than the LiteLLM proxy, though by less than its docs claim, and whose repository was archived in June 2026.

| | |
|---|---|
| **Beats** | LiteLLM Proxy 1.74.9 (Python) with 4 workers, on the same 4-vCPU AWS instance against the same mock OpenAI provider |
| **Claimed result** | Docs: TensorZero achieves sub-millisecond latency overhead even at 10,000 QPS, while LiteLLM degrades at hundreds of QPS and fails entirely at 1,000 QPS; FAQ and comparison page: LiteLLM @ 100 QPS adds 25-100x+ more latency than the TensorZero Gateway @ 10,000 QPS, and README: <1ms p99 latency overhead at 10k+ QPS. Table (round-trip latency through each gateway to the mock): LiteLLM at 100 QPS mean 4.91ms, p50 4.83ms, p90 5.26ms, p95 5.41ms, p99 5.87ms; LiteLLM at 500 QPS mean 7.45ms, p50 5.81ms, p90 10.02ms, p95 13.40ms, p99 39.69ms; LiteLLM at 1,000 QPS Failure; TensorZero at 10,000 QPS mean 0.37ms, p50 0.35ms, p90 0.50ms, p95 0.58ms, p99 0.94ms. LiteLLM at 100 QPS is 13.3x TensorZero's mean, 13.8x its p50 and 6.2x its p99, and at 500 QPS 20.1x its mean and 42.2x its p99 (derived from page data) |
| **Workload** | Non-streaming OpenAI-style chat completion requests from vegeta at a fixed rate for 30 s with a 1 s timeout, through each gateway to a Rust mock OpenAI provider that answers immediately; load generator, gateway and mock all on one instance. TensorZero with observability (database logging) disabled; LiteLLM started from its CLI with 4 workers and a one-model config. |
| **Metric** | latency (mean and percentiles of the full round trip, including the mock) at a fixed request rate; success rate |
| **Hardware** | AWS c7i.xlarge (4 vCPUs, 8 GB RAM) |
| **OS** | Ubuntu 24.04.2 LTS |
| **Toolchain** | TensorZero 2025.5.7 built with cargo --profile performance (release with fat LTO, codegen-units 1); the reproduction guide says Rust 1.80.1; LiteLLM 1.74.9 on Python 3.10.14; vegeta |
| **Measured** | 2025-07-30 |
| **Last commit** | 2026-06-04 |
| **Platforms** | Linux, macOS; Docker images |
| **Install** | docker run tensorzero/gateway, or build crates/gateway from the archived repository |
| **Links** | [repository](https://github.com/tensorzero/tensorzero) · [documentation](https://www.tensorzero.com/docs/gateway/benchmarks) · [benchmark](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx) |

## Verdict

TensorZero's own table does show it much faster, but by less than its docs say: at 100 QPS LiteLLM's latencies are 6.2x (p99) to 13.8x (p50) TensorZero's, not the 25-100x+ the FAQ and comparison page claim, and only at 500 QPS does the p99 gap reach 42x (derived from page data). The two gateways were also run at different loads (TensorZero at 10,000 QPS, LiteLLM at 100 and 500), and the repository was archived in June 2026, so the gateway is no longer maintained.

**Why tier A:** First-party, but the load scripts, configs and Rust mock provider are in the repository and the docs state the instance type, OS, TensorZero, LiteLLM and Rust versions and the fat-LTO performance profile. No raw vegeta output is published, the scripts in the repository use rates (1,000 and 300 QPS) other than those in the table, and nobody independent has rerun it.

## Use it when

- You already run TensorZero and can maintain a fork, and want a gateway whose own measurements put round-trip latency through it under 1 ms at 10,000 QPS on 4 vCPUs.

## Skip it when

- You are picking a gateway today: the repository was archived on 2026-06-12 and receives no fixes, including security fixes for provider integrations.
- You need the 25-100x figure for a decision: the published table supports 6x to 14x at 100 QPS and up to 42x at the p99 at 500 QPS.
- You need gateway-side authentication; a competing gateway maker's 2025 review excluded TensorZero because it had no auth story.

## How it is fast

A compiled Rust (Tokio, axum) gateway with pooled connections to providers, templates and schemas compiled at startup and inference logging to ClickHouse or Postgres done asynchronously off the request path; LiteLLM's proxy is Python (FastAPI and uvicorn workers) and does its translation, routing and callbacks in the interpreter.

## What it costs

- Requests go through TensorZero's own function/variant configuration model as well as an OpenAI-compatible endpoint, a different configuration surface from LiteLLM's model list.
- Fewer providers and fewer proxy features (virtual keys, budgets, team management) than LiteLLM.

## Problems with the evidence

- The latencies are full round trips through the gateway to a mock that answers immediately, not overhead with a direct-to-mock baseline subtracted, so the table cannot by itself separate gateway time from mock and network time; the 25-100x+ claim does not follow from the table.
- TensorZero was measured at 10,000 QPS and LiteLLM only at 100, 500 and 1,000 QPS, so no row compares the two at the same rate.
- LiteLLM's 1,000 QPS "Failure" means requests exceeded vegeta's 1 s timeout with 4 LiteLLM workers on a 4-vCPU box that also ran the load generator and the mock.
- The run.sh scripts at this commit attack at 1,000 QPS (TensorZero) and 300 QPS (LiteLLM), not the rates in the table, and no raw output is committed.
- LiteLLM 1.74.9 is from July 2025; LiteLLM has since started moving its hot path to Rust (LITELLM_RUST_FIRST, v1.112.0 onward).
- TensorZero ran with observability disabled, so the numbers exclude its ClickHouse or Postgres inference logging.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> TensorZero achieves sub-millisecond latency overhead even at 10,000 QPS.
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> LiteLLM degrades at hundreds of QPS and fails entirely at 1,000 QPS.
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> In a `c7i.xlarge` instance on AWS (4 vCPUs, 8 GB RAM), LiteLLM fails when concurrency reaches 1,000 QPS with the vast majority of requests timing out.
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> | Latency | LiteLLM Proxy <br /> (100 QPS) | LiteLLM Proxy <br /> (500 QPS) | LiteLLM Proxy <br /> (1,000 QPS) | TensorZero Gateway <br /> (10,000 QPS) |
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> | Mean | 4.91ms | 7.45ms | Failure | 0.37ms |
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> | 50% | 4.83ms | 5.81ms | Failure | 0.35ms |
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> | 90% | 5.26ms | 10.02ms | Failure | 0.50ms |
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> | 95% | 5.41ms | 13.40ms | Failure | 0.58ms |
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> | 99% | 5.87ms | 39.69ms | Failure | 0.94ms |
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> We use a `c7i.xlarge` instance on AWS (4 vCPUs, 8 GB RAM) running Ubuntu 24.04.2 LTS.
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> The load generator, both gateways, and the mock inference provider all run on the same instance.
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> We configured `observability.enabled = false` (i.e. disabled logging inferences to your database) in the TensorZero Gateway to make the scenarios comparable.
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> The most recent benchmark run was conducted on July 30, 2025. It used TensorZero `2025.5.7` and LiteLLM `1.74.9`.
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/gateway/benchmarks.mdx)

> LiteLLM @ 100 QPS adds 25-100x+ more latency than the TensorZero Gateway @ 10,000 QPS.
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/faq.mdx)

> LiteLLM is built in Python, resulting in 25-100x+ latency overhead and much lower throughput.
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/docs/comparison/litellm.mdx)

> <1ms p99 latency overhead at 10k+ QPS
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/README.md)

> Install LiteLLM: `pip install 'litellm[proxy]'==1.74.9`
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/crates/gateway/benchmarks/README.md)

> Install Rust 1.80.1.
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/crates/gateway/benchmarks/README.md)

> litellm --config crates/tensorzero-core/tests/load/simple-litellm/config.yaml --num_workers=4
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/crates/gateway/benchmarks/README.md)

> -rate=1000 \     -timeout=1s \
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/crates/tensorzero-core/tests/load/simple/run.sh)

> -rate=300 \     -timeout=1s \
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/crates/tensorzero-core/tests/load/simple-litellm/run.sh)

> [profile.performance] inherits = "release" lto = "fat" codegen-units = 1
>
> — [github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8…](https://github.com/tensorzero/tensorzero/blob/62eb8f63e8ec62018d70420dbf1a8c5d1c026315/crates/Cargo.toml)

> The official repository was archived on June 12, 2026.
>
> — [apitracker.io/llm-routers/tensorzero](https://apitracker.io/llm-routers/tensorzero)

> No authentication story.
>
> — [docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark](https://docs.doubleword.ai/conceptual/21-19-2025-dwctl-benchmark)

</details>
