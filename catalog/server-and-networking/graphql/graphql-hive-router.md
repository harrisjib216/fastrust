# Hive Router (The Guild's Rust GraphQL federation router)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [GraphQL servers, parsers and federation routers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> MIT-licensed Rust federation router that served about 4.3-4.8x Apollo Router's requests per second in both The Guild's and ChilliCream's 2026 benchmarks.

| | |
|---|---|
| **Beats** | Apollo Router (Rust, Apollo's current gateway) and Apollo Gateway (@apollo/gateway on Node.js), on the same machine and supergraph |
| **Claimed result** | The Guild, 50 constant VUs: Hive Router 1709 RPS vs Apollo Router 353 (4.8x) and Apollo Gateway 91 (18.8x), avg latency 29 ms vs 139 ms and 533 ms; ramp to 500 VUs: 1885 vs 403 (4.7x) and 117 (16.1x), p95 286 ms vs 1194 ms. ChilliCream, 50 VUs with 4 ms downstream latency: Hive Router v0.0.78 1,846 median RPS vs Apollo Router v2.16.0 432 (4.3x) and Apollo Gateway 261 (7.1x); Fusion 16.5 1,856 (ratios derived from page data) |
| **Workload** | Federated GraphQL queries through each gateway to Rust subgraphs, driven by k6. The Guild: 4 subgraphs and a heavy query, 50 constant VUs for 60 s or ramping to 500 VUs, gateway pinned to 3 cores and k6 to 1. ChilliCream: a complex query with lookups and requirements, 50 VUs, 4 ms added to each downstream call. |
| **Metric** | throughput |
| **Hardware** | The Guild: Azure Standard D4s v4 VM (4 vCPUs, 16 GiB); ChilliCream: 'dedicated hardware', not named |
| **OS** | The Guild: Linux (Ubuntu 24.04) |
| **Toolchain** | Release binaries: Hive Router v0.0.41, Apollo Router v2.6.0 and @apollo/gateway 2.13.1 with Node cluster workers (The Guild, March 2026); Hive Router v0.0.78, Apollo Router v2.16.0 and @apollo/gateway 2.14.2 (ChilliCream, July 2026) |
| **Measured** | 2026-03 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux and macOS binaries, Docker images; the query planner is also published as the hive-router crate |
| **Install** | curl -o- https://raw.githubusercontent.com/graphql-hive/router/main/install.sh \| sh |
| **Links** | [repository](https://github.com/graphql-hive/router) · [documentation](https://the-guild.dev/graphql/hive/docs/router) · [benchmark](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/constant-vus-over-time_result.md) |

## Verdict

In The Guild's own harness Hive Router served 4.8x Apollo Router's requests per second and 18.8x the Node Apollo Gateway's at 50 VUs, and 4.7x Apollo Router's under a 500-VU ramp. ChilliCream, which sells a competing gateway, measured 1,846 vs 432 RPS (4.3x) against a newer Apollo Router with 4 ms of subgraph latency, so the lead over Apollo Router holds outside The Guild's harness. It is not alone at the top: Grafbase and ChilliCream's own Fusion land within about 5% on these runs.

**Why tier B:** The headline numbers come from The Guild, which builds Hive Router, but with a public harness, pinned gateway versions and a stated Azure VM; ChilliCream's daily benchmark, run by a competing vendor, reproduces the margin over Apollo Router independently.

## Use it when

- You run Apollo Federation supergraphs and gateway CPU or latency is a cost driver
- You want an MIT-licensed replacement for Apollo Router or @apollo/gateway without the Elastic License

## Skip it when

- You depend on GraphOS-only router features (Apollo usage reporting, contracts, Apollo-specific plugins)
- You need a gateway with a long stable track record: Hive Router was still on 0.x releases when checked

## How it is fast

A Rust router with its own query planner (bundled as the hive-router crate) and an executor that plans once per operation and merges subgraph responses with little allocation; on The Guild's page it peaks at about 100 MB of memory and 150% CPU while Apollo Router uses more of both for a fifth of the throughput.

## What it costs

- Federation compatibility, not raw speed, decides most migrations: check The Guild's federation audit for the directives you use
- Extensibility is through Rust plugins and coprocessors rather than Apollo's Rhai scripts

## Problems with the evidence

- The main benchmark is built and published by The Guild, Hive Router's vendor; the website's commentary still labels an older run (Hive Router v0.0.5, Apollo Router v2.6.0) than the March 2026 tables
- The Guild's tables compare against Apollo Router v2.6.0, several minor releases old at the time; ChilliCream's July 2026 run used v2.16.0 and found a similar 4.3x gap
- Both benchmarks measured 0.0.x releases; the router has since moved to 0.3.x and was not rerun
- ChilliCream's Fusion 16.5 (.NET) narrowly topped Hive Router in ChilliCream's own benchmark

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> This scenario was running 50 VUs over 60s
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/constant-vus-over-time_result.md)

> | hive-router                 |  1709  | 103102 total, 0 failed |  avg: 29ms, p95: 50ms  | ✅    |
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/constant-vus-over-time_result.md)

> | apollo-router               |  353   | 21486 total, 0 failed  | avg: 139ms, p95: 183ms | ✅    |
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/constant-vus-over-time_result.md)

> | apollo-gateway              |   91   |  5647 total, 0 failed  | avg: 533ms, p95: 630ms | ✅    |
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/constant-vus-over-time_result.md)

> This scenario was running 500 VUs over 60s
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/ramping-vus_result.md)

> | hive-router                 |  1885  | 118169 total, 0 failed |  avg: 118ms, p95: 286ms  | ✅                                       |
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/ramping-vus_result.md)

> | apollo-router               |  403   | 27135 total, 0 failed  | avg: 520ms, p95: 1194ms  | ❌ 9 unexpected GraphQL errors           |
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/ramping-vus_result.md)

> | apollo-gateway              |  117   |  8487 total, 0 failed  | avg: 1453ms, p95: 2869ms | ✅                                       |
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/ramping-vus_result.md)

> curl -o- https://raw.githubusercontent.com/graphql-hive/router/main/install.sh | sh -s v0.0.41
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab500c5872c74513cd905a5b404c82f/gateways/hive-router/install.sh)

> curl -sSL https://router.apollo.dev/download/nix/v2.6.0 | sh
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab500c5872c74513cd905a5b404c82f/gateways/apollo-router/install.sh)

> "@apollo/gateway": "2.13.1"
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab500c5872c74513cd905a5b404c82f/gateways/apollo-gateway/package.json)

> Azure's Standard D4s v4 VM - 4 vCPUs , 16 GiB memory , Linux (Ubuntu 24.04)
>
> — [the-guild.dev/graphql/hive/federation-gateway-performance](https://the-guild.dev/graphql/hive/federation-gateway-performance)

> the gateway is restricted to a designated set of CPU cores ( 3 cores )
>
> — [the-guild.dev/graphql/hive/federation-gateway-performance](https://the-guild.dev/graphql/hive/federation-gateway-performance)

> Hive Router v0.0.5 1977.13 reqs/s
>
> — [the-guild.dev/graphql/hive/federation-gateway-performance](https://the-guild.dev/graphql/hive/federation-gateway-performance)

> It runs a complex query across 50 concurrent virtual users (VUs), exercises lookups and requirements, and adds 4 ms of latency to every downstream call.
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> fusion 16.5.0 C# / .NET 1,856 1,908 1,853 1.0%
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> hive-router v0.0.78 Rust 1,846 1,907 1,837 1.2%
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> apollo-router v2.16.0 Rust 432 449 431 1.4%
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> apollo-gateway 2.14.2 TypeScript / Node.js 261 264 260 0.5%
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> A fully open-source MIT-licensed GraphQL API router that can act as a [GraphQL federation](https://the-guild.dev/graphql/hive/federation) Router, built with Rust for maximum performance and robustness.
>
> — [github.com/graphql-hive/router/blob/839faefefeb425a32af7bb37f9149e1…](https://github.com/graphql-hive/router/blob/839faefefeb425a32af7bb37f9149e15f9ddbf54/README.md)

</details>
