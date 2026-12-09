# loadgen-rs (h2load-compatible HTTP load generator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [HTTP load testing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0` · 🟢 active

> h2load-compatible HTTP/1.1, HTTP/2 and HTTP/3 load generator; it matches h2load's H1/H2 throughput but has higher H2 latency, 25% lower H3 throughput and several times the memory.

| | |
|---|---|
| **Beats** | h2load from nghttp2 (ngtcp2/nghttp3 for HTTP/3), run in a container on the same host |
| **Claimed result** | -c 512 -t 8 -m 8, 30 s, 256 KB responses, h2load vs loadgen-rs: H1 18,851 vs 19,148 RPS (101.6%), mean latency 27.07 ms vs 25.69 ms; H2 17,837 vs 18,025 RPS (101.1%), 125.59 ms vs 223.91 ms; H3 9,006 vs 6,702 RPS (74.4%), 450.15 ms vs 604.17 ms. Peak memory: h2load around 2.3 MB to 3.0 MB, loadgen-rs around 15 MB to 39 MB |
| **Workload** | HTTPS GETs of a 256 KB body from a local server at 512 connections, 8 threads and 8 streams per connection, 30 s per run with 30 s cooldowns |
| **Metric** | requests per second and mean latency |
| **OS** | Linux (Podman containers) |
| **Toolchain** | cargo build --release; rustc version not stated |
| **Measured** | 2026-03-01 |
| **Last commit** | 2026-03-02 |
| **Platforms** | Linux (container image provided); Deno FFI for distributed and scripted runs |
| **Install** | cargo build --release from the repository, or the Containerfile |
| **Links** | [repository](https://github.com/git001/loadgen-rs) · [documentation](https://blog.none.at/blog/2026/2026-03-01-loadgen-rs/) · [benchmark](https://blog.none.at/blog/2026/2026-03-01-loadgen-rs/) |

## Verdict

The author's own A/B run shows parity rather than a win: HTTP/1.1 throughput 101.6% of h2load and HTTP/2 101.1%, but HTTP/2 mean latency 1.8x higher and HTTP/3 throughput 25% lower, with 5x to 14x more peak memory. It is a broader tool (one binary for H1/H2/H3, JSONL output, distributed mode), not a faster one.

**Why tier C:** First-party; commands and setup are published and the code is public, but the hardware is not described and each configuration was a single 30-second run.

## Use it when

- You want one binary for H1, H2 and H3 with machine-readable JSONL/CSV output and h2load-style flags
- You need distributed load generation with correctly merged latency histograms

## Skip it when

- You need the highest HTTP/3 request rate, where h2load was about 25% faster
- You measure HTTP/2 latency at high concurrency, where its own architecture added about 1.8x mean latency

## How it is fast

HTTP/1.1 uses raw TCP with httparse and pre-built request templates, HTTP/2 uses the h2 crate directly without hyper, and each worker thread runs its own current-thread Tokio runtime with local HdrHistograms, so there is no cross-thread synchronization on the hot path.

## What it costs

- AGPL-3.0 license
- Higher memory use than h2load from Tokio and per-worker histograms

## Problems with the evidence

- Hardware is not described; each protocol is one 30-second run, and the post notes h2load was sometimes better and sometimes worse
- Memory figures come from a separate low-concurrency run (c=4, t=2)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Duration: 30 seconds per run, 30-second cooldown between runs
>
> — [blog.none.at/blog/2026/2026-03-01-loadgen-rs/](https://blog.none.at/blog/2026/2026-03-01-loadgen-rs/)

> Configuration: -c 512 -t 8 -m 8
>
> — [blog.none.at/blog/2026/2026-03-01-loadgen-rs/](https://blog.none.at/blog/2026/2026-03-01-loadgen-rs/)

> Target: https://127.0.0.1:8082/?s=256k (256 KB response body)
>
> — [blog.none.at/blog/2026/2026-03-01-loadgen-rs/](https://blog.none.at/blog/2026/2026-03-01-loadgen-rs/)

> H1 18,851 19,148 101.6% 27.07 ms 25.69 ms H2 17,837 18,025 101.1% 125.59 ms 223.91 ms H3 9,006 6,702 74.4% 450.15 ms 604.17 ms
>
> — [blog.none.at/blog/2026/2026-03-01-loadgen-rs/](https://blog.none.at/blog/2026/2026-03-01-loadgen-rs/)

> H2: Throughput is essentially identical. However, mean latency is ~1.8x higher in loadgen-rs due to an architectural difference
>
> — [blog.none.at/blog/2026/2026-03-01-loadgen-rs/](https://blog.none.at/blog/2026/2026-03-01-loadgen-rs/)

> h2load: around 2.3 MB to 3.0 MB
>
> — [blog.none.at/blog/2026/2026-03-01-loadgen-rs/](https://blog.none.at/blog/2026/2026-03-01-loadgen-rs/)

> loadgen-rs: around 15 MB to 39 MB
>
> — [blog.none.at/blog/2026/2026-03-01-loadgen-rs/](https://blog.none.at/blog/2026/2026-03-01-loadgen-rs/)

> To be fair, h2load was sometimes better than loadgen-rs, and vice versa.
>
> — [blog.none.at/blog/2026/2026-03-01-loadgen-rs/](https://blog.none.at/blog/2026/2026-03-01-loadgen-rs/)

</details>
