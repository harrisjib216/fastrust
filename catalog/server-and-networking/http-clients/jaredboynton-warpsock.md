# Warpsock (Rust HTTP/1.1, HTTP/2, HTTP/3 and WebSocket client with Chrome/Firefox wire fingerprints; @postman-cs/warpsock on npm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP clients](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (custom HTTP/2 implementation, BoringSSL), with Node and Python bindings` · `MIT` · 🟢 active

> A browser-fingerprinting Rust HTTP client that streams 11-18% faster than reqwest with lower first-byte latency on loopback, and matches tokio-tungstenite on WebSocket echo.

| | |
|---|---|
| **Beats** | reqwest 0.12 (and fastwebsockets 0.10 / tokio-tungstenite 0.24 for WebSockets; tokio-quiche, h3-quinn and reqwest HTTP/3 for H3) |
| **Claimed result** | Streaming re-baseline (Warpsock / reqwest medians): H1 request-body TTFB 0.085 / 0.098 ms, throughput 479.2 / 419.5 MB/s (+15.48%); H2 request-body 0.127 / 0.293 ms, 323.8 / 139.8 MB/s (+132.81%); H1 response-body 0.041 / 0.115 ms (+63.64% TTFB), 5308.7 / 4784.5 MB/s (+10.96%); H2 response-body 0.070 / 0.093 ms, 2545.8 / 2129.4 MB/s (+17.83%). WebSocket echo: −6.3% to +0.4% vs fastwebsockets (parity). |
| **Workload** | Localhost H1/H2 fixtures streaming paced request bodies (5 x 1024 B, 2 ms pacing, 8 requests) and response bodies; 3 repeats of 100 paired interleaved samples after 5 warmups; plus 1 KiB WebSocket echoes. |
| **Metric** | median time to first byte (ms) and streaming throughput (MB/s) |
| **Hardware** | AWS c8g-class Graviton4 (aarch64), 48 vCPU |
| **OS** | Linux |
| **Toolchain** | rustc 1.96.0; bench profile thin LTO, codegen-units = 1; BoringSSL |
| **Measured** | 2026-06-03 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Rust crate; Node.js and Python bindings |
| **Install** | cargo add warpsock; npm install @postman-cs/warpsock |
| **Links** | [repository](https://github.com/jaredboynton/warpsock) · [benchmark](https://github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060960b26654ab/docs/benchmarks/2026-06-03-streaming/README.md) |

## Verdict

On a quiet AWS Graviton4 host with rustc 1.96.0, Warpsock beat reqwest 0.12 on loopback request- and response-body streaming over H1 and H2 in all four workloads, with paired Wilcoxon p near zero: TTFB 0.041 vs 0.115 ms and 0.070 vs 0.093 ms for responses, throughput 11%-18% higher for responses and 15%-133% for small paced uploads. The gains are tens of microseconds per request on localhost, and the README reports WebSocket echo throughput as parity with fastwebsockets and tokio-tungstenite.

**Why tier A:** Raw JSON artifacts with rustc 1.96.0, crate versions and commit, stated host (Graviton4, 48 vCPU), build profile and reproduce commands; first-party.

## Use it when

- You need browser-accurate TLS/HTTP fingerprints and want streaming at least as fast as reqwest
- Per-request overhead on many small streamed requests matters

## Skip it when

- You need a general-purpose client and do not need fingerprinting: the gains are microseconds on localhost
- You expect faster WebSocket throughput: loopback echo is parity

## How it is fast

Its own HTTP/2 implementation (no hyper or h2) has lower fixed per-request cost, which shows most on small, paced request bodies and on time to first byte.

## What it costs

- Depends on a prebuilt BoringSSL
- Custom protocol stack instead of hyper/h2

## Problems with the evidence

- Loopback fixtures; real-network results will vary
- Live LLM endpoint comparisons use only 10-50 samples

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - Host: AWS `c8g`-class Graviton4 (aarch64), 48 vCPU, load average 0.18-0.71 during the run
>
> — [github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060…](https://github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060960b26654ab/docs/benchmarks/2026-06-03-streaming/README.md)

> | H1 request-body | 0.085 ms | 0.098 ms | 479.2 MB/s | 419.5 MB/s | | H2 request-body | 0.127 ms | 0.293 ms | 323.8 MB/s | 139.8 MB/s | | H1 response-body | 0.041 ms | 0.115 ms | 5308.7 MB/s | 4784.5 MB/s | | H2 response-body | 0.070 ms | 0.093 ms | 2545.8 MB/s | 2129.4 MB/s |
>
> — [github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060…](https://github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060960b26654ab/docs/benchmarks/2026-06-03-streaming/README.md)

> | Request-body | H1 | +13.40% (9.54%) | +15.48% (10.55%) | ~0 | -11.52% (improved) | pass | | Request-body | H2 | +57.05% (56.81%) | +132.81% (131.55%) | ~0 | -91.44% (improved) | pass | | Response-body | H1 | +63.64% (63.51%) | +10.96% (10.62%) | ~0 | -11.25% (improved) | pass | | Response-body | H2 | +24.25% (23.58%) | +17.83% (17.57%) | ~0 | -17.75% (improved) | pass |
>
> — [github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060…](https://github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060960b26654ab/docs/benchmarks/2026-06-03-streaming/README.md)

> rustc 1.96.0 (ac68faa20 2026-05-25)
>
> — [github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060…](https://github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060960b26654ab/docs/benchmarks/2026-06-03-streaming/h1-resp-rep1.json)

> Warpsock ranges −6.3% to +0.4% against fastwebsockets and −3.6% to +3.3% against tokio-tungstenite, so loopback message-rate is parity.
>
> — [github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060…](https://github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060960b26654ab/README.md)

> - Bench profile: thin LTO + `codegen-units = 1`
>
> — [github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060…](https://github.com/jaredboynton/warpsock/blob/2fc33fa78d18f1ee9fa9af1dba060960b26654ab/docs/benchmarks/2026-06-03-streaming/README.md)

</details>
