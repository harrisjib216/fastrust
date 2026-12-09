# Axeon (Express-style web framework, against axum)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Express-style Rust web framework that beats Express 4-5x but runs 6-10% below axum and actix-web on the same benchmark.

| | |
|---|---|
| **Beats** | axum 0.8 on hyper and Tokio (the README's speed claim is against Express 5) |
| **Claimed result** | Apple M1, 128 keep-alive connections, req/s: plain text Axeon 188k vs axum 202k vs actix-web 208k vs Express 38k; JSON 176k vs 195k vs 207k vs 39k; path param 185k vs 197k vs 190k vs 45k |
| **Workload** | GET /plaintext, /json and /users/42 on tiny handlers, 4 parallel ab -k -c 32 clients per endpoint |
| **Metric** | requests per second, p99 latency, memory after load |
| **Hardware** | Apple M1 (8 cores) |
| **OS** | macOS |
| **Toolchain** | --release, lto = "fat", codegen-units = 1 |
| **Last commit** | 2026-10-27 |
| **Platforms** | Any Tokio-supported platform |
| **Install** | cargo add axeon |
| **Links** | [repository](https://github.com/axeon-rs/axeon) · [documentation](https://docs.rs/axeon) · [benchmark](https://github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594d651/benchmarks/README.md) |

## Verdict

The '4-5x the throughput' claim is against Express 5 on Node (176k vs 39k req/s for JSON), not against the Rust default. In the same table Axeon is slower than axum on every endpoint: 188k vs 202k req/s plain text, 176k vs 195k JSON and 185k vs 197k with a path parameter (6-10% slower, as the README says), with equal or better p99 latency and similar memory. It is not a faster choice than axum; its case is the Express-like API and built-in features.

**Why tier C:** First-party; the server code for every framework, the build profile (fat LTO, one codegen unit) and the ab load script are public and the machine is named, but the load generator shares the 8-core laptop with the server and results are best of three.

## Skip it when

- Choosing a framework for raw throughput: axum and actix-web are faster in its own table

## How it is fast

Runs on hyper and Tokio like axum; the per-request extras it adds by default (panic isolation, limits, connection tracking) cost a few percent against axum.

## What it costs

- More built-in middleware and an Express-like API in exchange for a few percent of throughput

## Problems with the evidence

- Load generator and server on the same laptop
- Tiny endpoints measure framework overhead only

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | actix-web 4 | 208k req/s | 207k req/s | 190k req/s | 5-9 ms | 10.6 MiB | | axum 0.8 | 202k req/s | 195k req/s | 197k req/s | 2-3 ms | 8.5 MiB | | **Axeon 1.0** | **188k req/s** | **176k req/s** | **185k req/s** | **2 ms** | **8.9 MiB** | | Express 5 (8 workers) | 38k req/s | 39k req/s | 45k req/s | 14-22 ms | 877 MiB |
>
> — [github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594…](https://github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594d651/benchmarks/README.md)

> Apple M1 (8 cores), macOS. Load: 4 parallel `ab -k -c 32 -n 50000` clients per endpoint (128 keep-alive connections).
>
> — [github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594…](https://github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594d651/benchmarks/README.md)

> is within roughly **6-10%** of the fastest Rust frameworks
>
> — [github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594…](https://github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594d651/benchmarks/README.md)

> Rust servers are built with `--release`, `lto = "fat"` and `codegen-units = 1`.
>
> — [github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594…](https://github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594d651/benchmarks/README.md)

> - **Fast and lean**: about 4-5x the throughput of Express on ~1/100th of the   memory, within ~10% of the fastest Rust frameworks
>
> — [github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594…](https://github.com/axeon-rs/axeon/blob/2bff812cbbdea7b67855b74fd34e923f5594d651/README.md)

</details>
