# Helicone AI Gateway

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [LLM gateways and routers](README.md)</sub>

**Tier B** (independent measurement) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Helicone's Rust LLM gateway, whose README comparison against a "Typical Setup" has no named or measured baseline behind it.

| | |
|---|---|
| **Beats** | An unnamed "Typical Setup" in the README; no gateway is named and no comparison run is published |
| **Claimed result** | README table, Helicone AI Gateway vs "Typical Setup": P95 latency <5ms vs ~60-100ms, memory ~64MB vs ~512MB, ~3,000 vs ~500 requests/sec, binary ~30MB vs ~200MB, cold start ~100ms vs ~2s. The linked benchmark measures Helicone alone: 3,000 RPS achieved, average response time 77.58ms and 95th percentile total request time 89.16ms against providers mocked at a 60ms median, with gateway overhead read from two traces as 0.54ms and 0.31ms |
| **Workload** | k6 from two clients at 1,500 requests/s each for 2 minutes through the gateway (auth on, logging off) to a mock provider with 60 ms median latency on a separate Fly.io machine; overhead taken as total request time minus provider time in two Tempo traces. |
| **Metric** | throughput and total request latency of Helicone alone; no baseline measurement |
| **Hardware** | Fly.io performance-2x (2 dedicated AMD EPYC vCPUs, 4 GB RAM) for the gateway and for the mock |
| **Toolchain** | Helicone AI Gateway 0.2.0-beta.14 |
| **Measured** | 2025-06-30 |
| **Last commit** | 2025-11-20 |
| **Platforms** | Linux containers, npx launcher, Helicone's hosted gateway |
| **Install** | npx @helicone/ai-gateway, or the helicone/ai-gateway Docker image |
| **Links** | [repository](https://github.com/Helicone/ai-gateway) · [documentation](https://docs.helicone.ai/ai-gateway/introduction) · [benchmark](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/benchmarks/README.md) |

## Verdict

The README's table puts Helicone's P95 latency at under 5 ms against ~60-100 ms for a "Typical Setup" that is never identified or measured, and the benchmark it links measures only Helicone: there the 95th percentile total request time was 89.16 ms against a mock with a 60 ms median, and the sub-millisecond overhead comes from two sampled traces. The project publishes no measurement against LiteLLM or any other gateway; the only one is by a competing gateway vendor (BiVelio, September 2026), which found Helicone well ahead of LiteLLM's Python proxy on a loopback mock. The repository has had no commits since November 2025.

**Why tier B:** Helicone's own numbers are first-party and its comparison column has no source, but a competing gateway vendor (BiVelio) published a September 2026 head-to-head against LiteLLM, Bifrost and Portkey with versions, machine, method and raw JSON stated.

## Skip it when

- You want vendor-neutral evidence that it is faster than LiteLLM or another gateway: the only comparison is by a competing gateway vendor.
- You need an actively maintained gateway; the repository has been quiet since November 2025 and never left beta.

## How it is fast

A Rust (Tokio and Tower) proxy with load-balancing, rate-limiting and caching middleware compiled into one binary, so a 2-vCPU machine sustained 3,000 requests a second in Helicone's own test. Nothing in the repository measures another gateway under the same conditions.

## What it costs

- Beta software with a smaller provider and feature set than LiteLLM; configuration is YAML with Helicone-specific concepts (routers, load-balancing strategies).

## Problems with the evidence

- The "Typical Setup" column names no product, version or test, and its P95 figure is compared with a Helicone P95 (<5 ms) that does not appear in Helicone's own benchmark, whose total p95 was 89.16 ms with a 60 ms mock.
- The sub-1 ms overhead is from two traces picked at random, not a distribution.
- The benchmark is from June 2025 on 0.2.0-beta.14.
- An independent but competing test by BiVelio, maker of the BV-SALA gateway (2026-09-27, Apple M4 Pro shared with other jobs, loopback mock upstream, Helicone 0.2.0-beta.30 against LiteLLM 1.102.1, two runs), measured Helicone's median added latency at 0.25-0.66 ms against 2.86-5.69 ms for LiteLLM, and at concurrency 32 Helicone served 37,327 and 34,439 requests/s (p50 0.78 and 0.87 ms, 60-62 MB resident) against 434 and 359 for LiteLLM (p50 70.93 and 84.11 ms, 386-393 MB); the single Node client topped out near Helicone's rate, so its figure is a floor.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> | Metric           | Helicone AI Gateway | Typical Setup |
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/README.md)

> | **P95 Latency**  | <5ms                | ~60-100ms     | | **Memory Usage** | ~64MB               | ~512MB        | | **Requests/sec** | ~3,000              | ~500          | | **Binary Size**  | ~30MB               | ~200MB        | | **Cold Start**   | ~100ms              | ~2s           |
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/README.md)

> Public%20Beta
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/README.md)

> **Test Date**: June 30, 2025
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/benchmarks/README.md)

> Each provider is configured to have a median latency of `60ms`
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/benchmarks/README.md)

> Hardware: Flyio's `performance-2x w/4GB RAM` server with AMD EYPC CPU
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/benchmarks/README.md)

> Two clients, both running `test.js` with a `rate` of `1500`:
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/benchmarks/README.md)

> | **Achieved RPS** | `3,000` |
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/benchmarks/README.md)

> | **Avg Response Time** | `77.58ms` |
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/benchmarks/README.md)

> | **95th Percentile Total Request Time** | `89.16ms` |
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/benchmarks/README.md)

> | 1 | `64.81ms` | `64.27ms` | `64.81ms - 64.27ms = 0.54ms` | | 2 | `75.8ms` | `75.49ms` | `75.8ms - 75.49ms = 0.31ms` |
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/benchmarks/README.md)

> These are not cherry-picked results, just a random sampling.
>
> — [github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102…](https://github.com/Helicone/ai-gateway/blob/9649b27bdc9fb0907d359e899894102a15f3a085/benchmarks/README.md)

> Apple M4 Pro, 14 núcleos, 48 GB, macOS 15.7.4; Node 25.9.0 para el arnés, BV‑SALA y Portkey; Python 3.13.7 para LiteLLM.
>
> — [raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79a…](https://raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79ae17b68d07062b3e850af77be0a247/docs/investigacion/2026-09-27/inteligencia-competitiva.md)

> | LiteLLM 1.102.1 | 3,48 [3,45–3,52] · 2,86 [2,85–2,87] | 4,95 [4,84–5,08] · 5,21 [5,12–5,32] | 4,75 [4,65–4,94] · 4,16 [4,13–4,19] | 5,69 [5,53–5,82] · 5,19 [5,15–5,24] |
>
> — [raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79a…](https://raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79ae17b68d07062b3e850af77be0a247/docs/investigacion/2026-09-27/inteligencia-competitiva.md)

> | Helicone 0.2.0‑b30 | 0,31 [0,31–0,32] · 0,25 [0,25–0,26] | 0,38 [0,35–0,40] · 0,37 [0,34–0,39] | 0,66 [0,63–0,68] · 0,58 [0,57–0,59] | 0,64 [0,60–0,68] · 0,64 [0,62–0,67] |
>
> — [raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79a…](https://raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79ae17b68d07062b3e850af77be0a247/docs/investigacion/2026-09-27/inteligencia-competitiva.md)

> | LiteLLM 1.102.1 | 434 · 359 | 70,93 · 84,11 | 160,25 · 210,80 | 386 · 393 |
>
> — [raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79a…](https://raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79ae17b68d07062b3e850af77be0a247/docs/investigacion/2026-09-27/inteligencia-competitiva.md)

> | Helicone 0.2.0‑b30 | 37327 · 34439 | 0,78 · 0,87 | 2,33 · 2,37 | 60 · 62 |
>
> — [raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79a…](https://raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79ae17b68d07062b3e850af77be0a247/docs/investigacion/2026-09-27/inteligencia-competitiva.md)

> El «P95 <10ms» de Helicone [23] se cumple con holgura (p99 a concurrencia 1: 0,64–0,70 ms con 1 KB).
>
> — [raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79a…](https://raw.githubusercontent.com/BiVelio/bivelio-savings-layer/81434f5e79ae17b68d07062b3e850af77be0a247/docs/investigacion/2026-09-27/inteligencia-competitiva.md)

</details>
