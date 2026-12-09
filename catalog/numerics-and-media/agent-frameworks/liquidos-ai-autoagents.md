# AutoAgents (Rust AI agent framework, against LangChain, LangGraph and other Python frameworks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [AI agent frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with Python bindings)` · `MIT OR Apache-2.0` · 🟢 active

> Rust agent framework: about 5x less memory than Python frameworks, but its latency lead over LangChain (5%) is within LLM API noise.

| | |
|---|---|
| **Beats** | LangChain, LangGraph, LlamaIndex and PydanticAI (Python) running the same ReAct tool-calling agent against gpt-5.1 |
| **Claimed result** | gpt-5.1, 50 requests, 10 concurrent: average latency AutoAgents 5714 ms vs LangChain 6046 ms, LangGraph 10154.9 ms; average LLM time 1865.5 vs 1821.06 ms (LangChain); tool time 26.4 vs 148.1 ms; peak memory 1046 MB vs 5705.58984375 MB (LangChain); throughput 4.969 vs 4.255 rps. Claim: 25% faster than the average Python framework, 43.7% faster than LangGraph |
| **Workload** | A ReAct-style agent that calls one tool to compute average trip duration from a Parquet file and formats the answer, 50 requests at concurrency 10 |
| **Metric** | end-to-end latency per request, throughput, peak RSS |
| **Measured** | 2026-02 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target with tokio; Python bindings |
| **Install** | cargo add autoagents |
| **Links** | [repository](https://github.com/liquidos-ai/AutoAgents) · [documentation](https://liquidos-ai.github.io/AutoAgents) · [benchmark](https://github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5cfd96a200b5f9b3edc/benchmark_results_tool.json) |

## Verdict

In a single run of 50 requests at concurrency 10 against OpenAI's API, AutoAgents averaged 5,714 ms end to end against 6,046 ms for LangChain (about 5%) and 10,155 ms for LangGraph. The raw results show the per-request LLM time was about the same or lower for LangChain (1,821 vs 1,866 ms); the measured difference is the parquet tool step (26 vs 148 ms) compounded by queueing, which is network noise plus a Rust-versus-pandas tool implementation rather than framework overhead. The memory gap (1,046 MB vs 5,706 MB peak) and cold start (4 ms vs 62 ms) are the more robust results, though the machine is not described.

**Why tier C:** First-party; the harness and raw JSON are public in autoagents-bench, but there is one run of 50 requests over a remote API, and no hardware, OS or library versions are given.

## Use it when

- Many agent instances per host, where Python frameworks' memory footprint is the limit
- Serverless agents where cold start matters

## Skip it when

- Latency is dominated by LLM calls, as in most agents: framework choice changes little
- You rely on the Python ecosystem of integrations around LangChain

## How it is fast

A compiled tokio runtime with no interpreter start-up, so cold start and resident memory are small, and tools written in Rust (here a Parquet aggregation) run faster than their pandas equivalents; LLM calls cost the same as in any framework.

## Problems with the evidence

- One 50-request run against a remote API; LLM time varies more between frameworks than the claimed gains
- Machine and library versions not stated

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> Model: gpt-5.1 (same across all frameworks)
>
> — [dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagen…](https://dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagents-rust-vs-langchain-langgraph-llamaindex-338f)

> Requests: 50 total, 10 concurrent
>
> — [dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagen…](https://dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagents-rust-vs-langchain-langgraph-llamaindex-338f)

> Machine: Same hardware for all runs, no process affinity pinning
>
> — [dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagen…](https://dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagents-rust-vs-langchain-langgraph-llamaindex-338f)

> The LLM network round-trip dominates, which is why all frameworks cluster between 5,700 and 7,000 ms.
>
> — [dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagen…](https://dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagents-rust-vs-langchain-langgraph-llamaindex-338f)

> AutoAgents beats the average Python framework by 25% on latency, and beats LangGraph by 43.7%.
>
> — [dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagen…](https://dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagents-rust-vs-langchain-langgraph-llamaindex-338f)

> AutoAgents peaks at 1,046 MB. The average Python framework peaks at 5,146 MB.
>
> — [dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagen…](https://dev.to/saivishwak/benchmarking-ai-agent-frameworks-in-2026-autoagents-rust-vs-langchain-langgraph-llamaindex-338f)

> "average_latency_ms": 5714.003813640001,     "average_llm_total_ms": 1865.5009218799996,
>
> — [github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5…](https://github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5cfd96a200b5f9b3edc/benchmark_results_tool.json)

> "average_tool_ms": 26.422214139999994,     "cold_start_ms": 4.017427,
>
> — [github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5…](https://github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5cfd96a200b5f9b3edc/benchmark_results_tool.json)

> "memory_peak_mb": 1046.11328125,
>
> — [github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5…](https://github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5cfd96a200b5f9b3edc/benchmark_results_tool.json)

> "average_latency_ms": 6046.395227079938,     "average_llm_total_ms": 1821.0600201798843,
>
> — [github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5…](https://github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5cfd96a200b5f9b3edc/benchmark_results_tool.json)

> "average_tool_ms": 148.107763299995,     "cold_start_ms": 61.97922599949379,
>
> — [github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5…](https://github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5cfd96a200b5f9b3edc/benchmark_results_tool.json)

> "memory_peak_mb": 5705.58984375,
>
> — [github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5…](https://github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5cfd96a200b5f9b3edc/benchmark_results_tool.json)

> "average_latency_ms": 10154.920656539944,
>
> — [github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5…](https://github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5cfd96a200b5f9b3edc/benchmark_results_tool.json)

> "throughput_rps": 4.9693351358051405,
>
> — [github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5…](https://github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5cfd96a200b5f9b3edc/benchmark_results_tool.json)

> "throughput_rps": 4.255333667772766,
>
> — [github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5…](https://github.com/liquidos-ai/autoagents-bench/blob/3ec9ca93c78c297a49f1a5cfd96a200b5f9b3edc/benchmark_results_tool.json)

</details>
