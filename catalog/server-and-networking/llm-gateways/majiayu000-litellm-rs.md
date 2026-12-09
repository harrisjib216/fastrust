# litellm-rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [LLM gateways and routers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Independent Rust reimplementation of the LiteLLM gateway that served 16-21x the LiteLLM proxy's requests per second in a carefully recorded same-host run.

| | |
|---|---|
| **Beats** | The LiteLLM proxy (litellm[proxy] 1.103.2, Python), 4 workers, auth, storage, caching, rate limits, guardrails and spend logging disabled |
| **Claimed result** | README: roughly 16–21x LiteLLM's throughput in each round. Per round: requests/s litellm-rs 18,152–18,272, LiteLLM proxy 883–1,110, direct to mock 20,141–20,580; p50 latency 2.63–2.70 ms vs 56.51–69.49 ms (direct 2.31–2.38 ms); peak process-tree RSS 95.1–97.0 MiB vs 1,716–1,721 MiB. Round table p99: litellm-rs 12.23, 12.41 and 12.35 ms, LiteLLM 147.24, 171.51 and 82.06 ms. litellm-rs ran at 88.8% to 90.1% of the direct-to-mock rate, and LiteLLM's p50 was 21x to 26x litellm-rs's (derived from page data) |
| **Workload** | Non-streaming chat completions (one short user message, model gpt-4) through each gateway to a deterministic localhost OpenAI-compatible mock at concurrency 64 with oha, 10 s warmup then 60 s sample, three rounds alternating Rust and Python order, each gateway freshly started per sample; the mock, load generator and gateway share the machine. |
| **Metric** | throughput (requests/s), client-observed latency percentiles including the mock, sampled process-tree RSS |
| **Hardware** | Apple M3 Max, 16 logical CPUs, 128 GiB RAM (shared workstation) |
| **OS** | macOS 26.5.1 (arm64) |
| **Toolchain** | litellm-rs commit 93f4e090, cargo build --locked --release (release profile: lto = true, codegen-units = 1, panic = abort), rustc 1.96.1 per the evidence bundle; litellm[proxy] 1.103.2 on Python 3.12.13; oha 1.16.0 |
| **Measured** | 2026-10-03 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS |
| **Install** | cargo add litellm-rs for the library kernel; build the gateway binary from the repository |
| **Links** | [repository](https://github.com/majiayu000/litellm-rs) · [documentation](https://docs.rs/litellm-rs) · [benchmark](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/docs/benchmarks/litellm-comparison.md) |

## Verdict

In three recorded rounds litellm-rs served 16.4x to 20.7x LiteLLM's requests per second at about a 21x to 26x lower median latency (derived from page data), every request succeeded, all rounds are reported, and the run is tied to a commit, a binary hash and pinned tool versions. The author is careful to call it one workload rather than a general speedup; LiteLLM was run with its features off, as was litellm-rs.

**Why tier A:** First-party, but the comparison runner is in the repository, the evidence bundle records the commit, build command, rustc 1.96.1, oha 1.16.0, the Python dependency freeze and the host (Apple M3 Max, 16 logical CPUs, 128 GiB, macOS 26.5.1), and all three rounds with raw output are published. The host was a shared workstation and nobody independent has rerun it.

## Use it when

- You want an OpenAI-compatible self-hosted gateway in Rust and your traffic is many short requests where gateway time per request is visible.
- Memory per gateway instance matters: about 96 MiB against about 1.7 GiB for four LiteLLM workers in this run.

## Skip it when

- You need LiteLLM itself: despite the name this is a separate project by another author, with its own provider coverage, configuration format and admin API.
- Your workload is streaming, authenticated or logged; the comparison disabled auth, storage, caching, rate limits, guardrails and spend logging and did not test streaming.

## How it is fast

An actix-web server on Tokio (four workers in this run, threads in one process) with pooled upstream connections and serde-based request translation, against LiteLLM's four Python worker processes doing the same translation in the interpreter; at 64 concurrent requests litellm-rs ran close to the mock's own ceiling while LiteLLM saturated.

## What it costs

- A young project with a different configuration surface from LiteLLM, so moving from LiteLLM is a migration, not a drop-in swap.
- Smaller community and provider coverage than LiteLLM's 100+ providers.

## Problems with the evidence

- litellm-rs ran at about 89-90% of the direct-to-mock rate, so the mock and load generator, which share the CPU, cap the measured ratio.
- One shared workstation, not an isolated machine; the second Python round ran with higher whole-host CPU and posted the worst LiteLLM numbers.
- Latency is end-to-end client-observed, not overhead with the mock subtracted.
- Memory is a sampled sum of RSS across each gateway's process tree, which can double-count pages shared between LiteLLM's workers.
- The host CPU model was identified during a later review rather than captured at measurement time, as the document notes.
- Startup time, TLS, authentication, streaming and storage were not benchmarked.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> | Requests/s | 18,152–18,272 | 883–1,110 | 20,141–20,580 |
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/README.md)

> | p50 latency | 2.63–2.70 ms | 56.51–69.49 ms | 2.31–2.38 ms |
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/README.md)

> | Peak process-tree RSS | 95.1–97.0 MiB | 1,716–1,721 MiB | 25.3–26.7 MiB |
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/README.md)

> That is roughly 16–21x LiteLLM's throughput in each round. Conditions: non-streaming chat completions to a deterministic localhost OpenAI-compatible mock (no real model API), concurrency 64, 10 s warmup plus 60 s sample, four workers per gateway, auth, storage, caching, rate limits, guardrails and spend logging disabled.
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/README.md)

> litellm-rs at commit `93f4e090`, `litellm[proxy]==1.103.2`, oha 1.16.0, on a shared Apple M3 Max workstation (macOS 26.5.1, 16 logical CPUs, 128 GiB RAM).
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/README.md)

> | 1 | upstream | 20580 | 2.38 | 8.02 | 11.57 | 25.3 | 18.3% | | 1 | rust | 18272 | 2.63 | 8.71 | 12.23 | 95.1 | 20.2% | | 1 | litellm | 1069 | 57.52 | 69.78 | 147.24 | 1716.2 | 21.6% |
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/docs/benchmarks/litellm-comparison.md)

> | 2 | upstream | 20141 | 2.31 | 8.32 | 11.97 | 26.6 | 14.7% | | 2 | litellm | 883 | 69.49 | 87.89 | 171.51 | 1719.0 | 30.3% | | 2 | rust | 18152 | 2.70 | 8.72 | 12.41 | 97.0 | 21.6% |
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/docs/benchmarks/litellm-comparison.md)

> | 3 | upstream | 20297 | 2.37 | 8.14 | 11.71 | 26.7 | 17.8% | | 3 | rust | 18159 | 2.68 | 8.73 | 12.35 | 96.9 | 22.7% | | 3 | litellm | 1110 | 56.51 | 64.08 | 82.06 | 1721.2 | 21.7% |
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/docs/benchmarks/litellm-comparison.md)

> Rust runs close to the direct-upstream ceiling here, so the mock/load-generator capacity also constrains the result. The host was a shared workstation, not an isolated benchmark machine; other processes were present and the second Python sample had higher whole-host CPU utilization.
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/docs/benchmarks/litellm-comparison.md)

> Memory is the sampled sum of RSS for the gateway parent and descendants at 100 ms intervals. It may double-count shared pages and miss shorter peaks; it is not unique memory.
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/docs/benchmarks/litellm-comparison.md)

> The host CPU was identified as **Apple M3 Max** during review on the same workstation.
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/docs/benchmarks/litellm-comparison.md)

> [profile.release] lto = true codegen-units = 1 panic = "abort"
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/Cargo.toml)

> Inspired by [LiteLLM](https://github.com/BerriAI/litellm) (Python).
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/README.md)

> | Round | Path | Requests/s | p50 ms | p95 ms | p99 ms | Peak process-tree RSS MiB | Mean host CPU |
>
> — [github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376b…](https://github.com/majiayu000/litellm-rs/blob/50e0c5377987eec1578cde510376be3cfa5086d7/docs/benchmarks/litellm-comparison.md)

</details>
