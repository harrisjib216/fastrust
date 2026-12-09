# Datadog Lambda Extension, next generation (Bottlecap, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Serverless functions](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (bottlecap)` · `Apache-2.0` · 🟢 active

> Datadog's Lambda extension rewritten in Rust: cold-start overhead down from about 450 ms to 50-70 ms and memory down 40% against the Go agent-based version.

| | |
|---|---|
| **Beats** | Datadog's first-generation Lambda extension, built on the Go Datadog Agent |
| **Claimed result** | Cold-start overhead: "from approximately 450 ms to 70 ms" ("an 82 percent cold start performance improvement"); the launch announcement says "from around 450ms to approximately 50ms". Memory "from 128 mib to 77 mib" ("almost 40 percent"); binary size "from 55 mb down to 7 mb". The Go extension's tuned floor was "around 450-500 ms of additional cold start latency" |
| **Workload** | AWS Lambda functions with the Datadog extension layer collecting metrics, traces and logs; overhead added to cold-start init and memory |
| **Metric** | latency (cold-start overhead), memory, binary size |
| **Hardware** | AWS Lambda |
| **OS** | Amazon Linux (Lambda) |
| **Measured** | 2025-04 |
| **Last commit** | 2026-12-08 |
| **Platforms** | AWS Lambda on x86_64 and arm64 |
| **Install** | Add the Datadog-Extension Lambda layer (v88+ is Rust-only; v67 to v87 can opt out with DD_EXTENSION_VERSION=compatibility) |
| **Links** | [repository](https://github.com/DataDog/datadog-lambda-extension) · [documentation](https://docs.datadoghq.com/serverless/libraries_integrations/extension) · [benchmark](https://www.datadoghq.com/blog/engineering/datadog-lambda-extension-rust/) |

## Verdict

Datadog measured the extension's cold-start overhead falling from about 450 ms to 70 ms (82%), memory from 128 MiB to 77 MiB and the binary from 55 MB to 7 MB after the Rust rewrite, and the README now ships it as the default (v88+ supports only it). The comparison is against a repurposed full Datadog Agent, so much of the win is from building a small purpose-built program rather than from Rust; Datadog's own announcement gives a different after-figure (about 50 ms).

**Why tier C:** First-party blog posts with dashboard numbers; the extension is open source, but the benchmark functions, runtimes and memory sizes are not published.

## Use it when

- You run Datadog on AWS Lambda and cold-start latency or memory headroom matters (it is the default from v88)

## Skip it when

- You need a feature the next-generation extension does not support yet; it fails over to the legacy extension in versions that still bundle it
- You want evidence for Rust over Go in general: the baseline was a repurposed full agent, not an equivalent Go rewrite

## How it is fast

The old extension was the general Datadog Agent (designed for hosts and clusters) trimmed down; Bottlecap is a small single-purpose Rust binary that starts quickly, does not run a garbage collector, and flushes telemetry after the invocation response where possible so the function is not held up. Every PR was benchmarked against cold-start overhead.

## What it costs

- Feature parity with the agent-based extension took time; incompatible configurations triggered a fallback to the legacy extension during rollout

## Problems with the evidence

- Two different after-figures (70 ms in the engineering post, about 50 ms in the announcement) and no published benchmark setup
- The rewrite also changed architecture (purpose-built, fewer features, flush strategies), so Go vs Rust is not isolated

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> cutting cold starts by 82 percent, reducing memory usage by 40 percent, and shrinking the binary size from 55 MB to just 7 MB
>
> — [datadoghq.com/blog/engineering/datadog-lambda-extension-rust/](https://www.datadoghq.com/blog/engineering/datadog-lambda-extension-rust/)

> We found our direct cold start impact dropped dramatically from approximately 450 ms to 70 ms when compared with our first-generation Lambda extension. This meant that we realized an 82 percent cold start performance improvement
>
> — [datadoghq.com/blog/engineering/datadog-lambda-extension-rust/](https://www.datadoghq.com/blog/engineering/datadog-lambda-extension-rust/)

> We were also able reduce our memory impact by almost 40 percent, dropping from 128 MiB to 77 MiB
>
> — [datadoghq.com/blog/engineering/datadog-lambda-extension-rust/](https://www.datadoghq.com/blog/engineering/datadog-lambda-extension-rust/)

> we reduced our size impact from 55 MB down to 7 MB
>
> — [datadoghq.com/blog/engineering/datadog-lambda-extension-rust/](https://www.datadoghq.com/blog/engineering/datadog-lambda-extension-rust/)

> we found the performance floor to still be around 450-500 ms of additional cold start latency
>
> — [datadoghq.com/blog/engineering/datadog-lambda-extension-rust/](https://www.datadoghq.com/blog/engineering/datadog-lambda-extension-rust/)

> Initially, the Datadog Lambda Extension was built on top of our existing Datadog Agent , which is designed to collect resources for multiple hosts, pods, or even entire clusters
>
> — [datadoghq.com/blog/engineering/datadog-lambda-extension-rust/](https://www.datadoghq.com/blog/engineering/datadog-lambda-extension-rust/)

> Published Apr 9, 2025
>
> — [datadoghq.com/blog/engineering/datadog-lambda-extension-rust/](https://www.datadoghq.com/blog/engineering/datadog-lambda-extension-rust/)

> Every PR would be benchmarked
>
> — [datadoghq.com/blog/engineering/datadog-lambda-extension-rust/](https://www.datadoghq.com/blog/engineering/datadog-lambda-extension-rust/)

> we improved our average cold start time from around 450ms to approximately 50ms
>
> — [datadoghq.com/blog/datadog-next-gen-lambda-extension/](https://www.datadoghq.com/blog/datadog-next-gen-lambda-extension/)

> This new extension is packaged alongside our existing extension, yet offers substantially faster cold starts as well as lower resource consumption.
>
> — [github.com/DataDog/datadog-lambda-extension/blob/babb69196d4d78b44d…](https://github.com/DataDog/datadog-lambda-extension/blob/babb69196d4d78b44dcdfea318e957d5b8d70683/README.md)

> `v88+` only supports the next-generation Lambda Extension.
>
> — [github.com/DataDog/datadog-lambda-extension/blob/babb69196d4d78b44d…](https://github.com/DataDog/datadog-lambda-extension/blob/babb69196d4d78b44dcdfea318e957d5b8d70683/README.md)

</details>
