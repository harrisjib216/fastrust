# Apollo Router (GraphOS Router, Rust federation gateway)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [GraphQL servers, parsers and federation routers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · No open-source license · `Rust` · `Elastic-2.0` · 🟢 active

> Apollo's Rust federation gateway: claimed 8-10x the Node Apollo Gateway, measured 1.7-3.9x by other vendors in 2026.

| | |
|---|---|
| **Beats** | Apollo Gateway (@apollo/gateway on Node.js), the JavaScript federation gateway it replaces |
| **Claimed result** | Apollo's claim: 'it can process 8x the load of the JavaScript Apollo Gateway' at the first preview and '10x faster than Apollo Gateway with 10x higher throughput and 90% less variance in latency' at general availability. The Guild, constant 50 VUs: Apollo Router 353 RPS vs Apollo Gateway 91 RPS (3.9x), avg 139 ms vs 533 ms; stress to 500 VUs: 403 vs 117 RPS (3.4x). ChilliCream, 50 VUs with 4 ms of downstream latency: Apollo Router v2.16.0 432 median RPS vs Apollo Gateway 2.14.2 261 (1.66x) (ratios derived from page data) |
| **Workload** | Federated GraphQL queries through each gateway to Rust subgraphs, driven by k6. The Guild: 4 subgraphs and a heavy query, 50 constant VUs for 60 s or ramping to 500 VUs, gateway pinned to 3 cores and k6 to 1. ChilliCream: a complex query with lookups and requirements, 50 VUs, 4 ms added to each downstream call. Apollo 2021: four scenarios on an 8 vCPU Kubernetes node, six Gateway instances against one Router. |
| **Metric** | throughput |
| **Hardware** | The Guild: Azure Standard D4s v4 VM (4 vCPUs, 16 GiB); ChilliCream: 'dedicated hardware', not named; Apollo 2021: an 8 vCPU Kubernetes node |
| **OS** | The Guild: Linux (Ubuntu 24.04) |
| **Toolchain** | Release binaries: Apollo Router v2.6.0 and @apollo/gateway 2.13.1 (The Guild, run with Node cluster workers on every core); Apollo Router v2.16.0 and @apollo/gateway 2.14.2 (ChilliCream) |
| **Measured** | 2026-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (x86_64, aarch64), macOS, Windows; Docker images |
| **Install** | curl -sSL https://router.apollo.dev/download/nix/latest \| sh |
| **Links** | [repository](https://github.com/apollographql/router) · [documentation](https://www.apollographql.com/docs/graphos/routing) · [benchmark](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/constant-vus-over-time_result.md) |

## Verdict

Apollo said the Router handled 8x the load of the Node gateway (2021) and later 10x (2022), from its own benchmarks with no published code. Later benchmarks run by other vendors, with the Node gateway forked across all cores, measure 3.4-3.9x (The Guild, March 2026) and 1.66x (ChilliCream, July 2026, with 4 ms of latency added to every subgraph call). The Router is faster, but by much less than claimed, and newer Rust routers such as Hive Router and Grafbase are 4x faster still on the same tests.

**Why tier B:** The 8x and 10x figures are first-party blog numbers without published code; the 3.4-3.9x and 1.66x figures come from vendors independent of Apollo (both sell competing gateways), and The Guild's harness, gateway versions and VM size are public.

## Use it when

- You run Apollo Federation on @apollo/gateway and want more throughput and lower latency per core with Apollo's supported migration path
- You need GraphOS features (usage reporting, contracts, entity caching) that are tied to Apollo's router

## Skip it when

- Raw throughput per core is the goal: on both 2026 benchmarks Hive Router served about 4x Apollo Router's requests per second
- You need an OSI-licensed gateway: the Router is under the Elastic License 2.0

## How it is fast

A multi-threaded Tokio and hyper server replaces a single-threaded Node.js process per core, and query plans are cached, so request handling, response merging and serialization avoid the JavaScript engine and its garbage collector.

## What it costs

- Source-available under the Elastic License 2.0 rather than an open-source license
- Customization goes through Rhai scripts, coprocessors or native Rust plugins instead of JavaScript hooks

## Problems with the evidence

- The 8x and 10x claims come from Apollo's 2021 and 2022 blog posts, with no published harness, and predate many releases of both gateways
- Both 2026 benchmarks are run by vendors of competing gateways (The Guild's Hive Router, ChilliCream's Fusion)
- In The Guild's stress run Apollo Router returned 9 unexpected GraphQL errors, and its published results used Router v2.6.0 while the harness now pins a newer release
- With realistic subgraph latency (ChilliCream's 4 ms per call) the gap to the Node gateway narrows to 1.66x

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> Early benchmarks show that the Router adds less than 10ms of latency to each operation, and it can process 8x the load of the JavaScript Apollo Gateway.
>
> — [apollographql.com/blog/apollo-router-our-graphql-federation-runtime…](https://www.apollographql.com/blog/apollo-router-our-graphql-federation-runtime-in-rust)

> we run six instances to reliably saturate an 8 vCPU Kubernetes node; conversely, a single Apollo Router instance can fully saturate all of the resources on a node.
>
> — [apollographql.com/blog/apollo-router-our-graphql-federation-runtime…](https://www.apollographql.com/blog/apollo-router-our-graphql-federation-runtime-in-rust)

> In our benchmarks Apollo Router processed requests 10x faster than Apollo Gateway with 10x higher throughput and 90% less variance in latency
>
> — [apollographql.com/blog/apollo-router-is-now-generally-available](https://www.apollographql.com/blog/apollo-router-is-now-generally-available)

> This scenario was running 50 VUs over 60s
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

> | apollo-router               |  403   | 27135 total, 0 failed  | avg: 520ms, p95: 1194ms  | ❌ 9 unexpected GraphQL errors           |
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/ramping-vus_result.md)

> | apollo-gateway              |  117   |  8487 total, 0 failed  | avg: 1453ms, p95: 2869ms | ✅                                       |
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/ramping-vus_result.md)

> curl -sSL https://router.apollo.dev/download/nix/v2.6.0 | sh
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab500c5872c74513cd905a5b404c82f/gateways/apollo-router/install.sh)

> "@apollo/gateway": "2.13.1"
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab500c5872c74513cd905a5b404c82f/gateways/apollo-gateway/package.json)

> console.log(`Forking ${forkCount} workers...`);
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab500c5872c74513cd905a5b404c82f/gateways/apollo-gateway/index.ts)

> Azure's Standard D4s v4 VM - 4 vCPUs , 16 GiB memory , Linux (Ubuntu 24.04)
>
> — [the-guild.dev/graphql/hive/federation-gateway-performance](https://the-guild.dev/graphql/hive/federation-gateway-performance)

> the gateway is restricted to a designated set of CPU cores ( 3 cores )
>
> — [the-guild.dev/graphql/hive/federation-gateway-performance](https://the-guild.dev/graphql/hive/federation-gateway-performance)

> It runs a complex query across 50 concurrent virtual users (VUs), exercises lookups and requirements, and adds 4 ms of latency to every downstream call.
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> apollo-router v2.16.0 Rust 432 449 431 1.4%
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> apollo-gateway 2.14.2 TypeScript / Node.js 261 264 260 0.5%
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> hive-router v0.0.78 Rust 1,846 1,907 1,837 1.2%
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> Source code in this repository is covered by the Elastic License 2.0.
>
> — [github.com/apollographql/router/blob/9b2d82f24ae495aa61ee22c4c54558…](https://github.com/apollographql/router/blob/9b2d82f24ae495aa61ee22c4c545587794eb9949/LICENSE)

</details>
