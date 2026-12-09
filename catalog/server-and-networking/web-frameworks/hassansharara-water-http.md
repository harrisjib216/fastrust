# water_http

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Macro-driven HTTP/1 and HTTP/2 framework claiming 2.3x actix-web's throughput, from rounded local numbers with no setup described.

| | |
|---|---|
| **Beats** | actix-web and xitca-web (axum, the usual default, is not in the comparison) |
| **Claimed result** | ~780 k/s vs xitca-web ~620 k/s and actix-web ~340 k/s; average latency 0.21 ms vs 0.29 ms and 0.84 ms |
| **Workload** | Unspecified HTTP endpoint under wrk/hey load on one machine |
| **Metric** | requests per second and average latency |
| **Last commit** | 2026-11-26 |
| **Platforms** | Linux (io_uring backend optional), other Tokio targets |
| **Install** | cargo add water_http |
| **Links** | [repository](https://github.com/HassanSharara/water_http) · [documentation](https://docs.rs/water_http) · [benchmark](https://github.com/HassanSharara/water_http/blob/a429f4fdada8eb1edb95d86bac9e0db772419118/README.md) |

## Verdict

The README shows about 780k req/s against 620k for xitca-web and 340k for actix-web, but as rounded bars from 'local benchmarks' with no hardware, route, payload, connection count or competitor configuration, and the repository's benchmark folders only hold generic wrk/autocannon instructions. 'Faster than anything else in the Rust ecosystem' is not shown, and its TechEmpower results are not yet published.

**Why tier D:** First-party rounded figures in ASCII bar charts, with no machine, workload or competitor setup described.

## Use it when

- You are writing a throughput-bound HTTP service and will benchmark it yourself against your current framework

## Skip it when

- You need a large middleware ecosystem: axum and actix-web have far more
- You need evidence before switching: none beyond the README bars is published

## How it is fast

Requests are parsed by slicing reused per-connection buffers, headers and query parameters live in stack-allocated const-generic arrays, and it can run thread-per-core with CPU pinning or on io_uring.

## What it costs

- Fixed-size stack header and query storage set limits at compile time
- Smaller ecosystem than the mainstream frameworks

## Problems with the evidence

- No hardware, OS, route, payload, concurrency or competitor configuration is given
- axum, the common default, is not compared
- The README says it is merged into TechEmpower but official round numbers are not yet published

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> Results from local benchmarks using `wrk` and `hey` under sustained concurrent load on the same hardware.
>
> — [github.com/HassanSharara/water_http/blob/a429f4fdada8eb1edb95d86bac…](https://github.com/HassanSharara/water_http/blob/a429f4fdada8eb1edb95d86bac9e0db772419118/README.md)

> water_http  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  ~780 k/s xitca-web   ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░  ~620 k/s actix-web   ▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░  ~340 k/s
>
> — [github.com/HassanSharara/water_http/blob/a429f4fdada8eb1edb95d86bac…](https://github.com/HassanSharara/water_http/blob/a429f4fdada8eb1edb95d86bac9e0db772419118/README.md)

> water_http  ▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░  0.21 ms xitca-web   ▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░  0.29 ms actix-web   ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░  0.84 ms
>
> — [github.com/HassanSharara/water_http/blob/a429f4fdada8eb1edb95d86bac…](https://github.com/HassanSharara/water_http/blob/a429f4fdada8eb1edb95d86bac9e0db772419118/README.md)

> **water_http is officially merged into TechEmpower Framework Benchmarks.** Official round numbers will be published soon.
>
> — [github.com/HassanSharara/water_http/blob/a429f4fdada8eb1edb95d86bac…](https://github.com/HassanSharara/water_http/blob/a429f4fdada8eb1edb95d86bac9e0db772419118/README.md)

</details>
