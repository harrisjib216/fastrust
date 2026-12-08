# Grafbase Gateway (Rust GraphQL federation gateway)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [GraphQL servers, parsers and federation routers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🔴 abandoned

> Rust federation gateway measured at 3-4.6x Apollo Router's throughput by other vendors, now in maintenance mode after The Guild acquired Grafbase.

| | |
|---|---|
| **Beats** | Apollo Router (Rust) and Apollo Gateway (@apollo/gateway on Node.js), on the same machine and supergraph |
| **Claimed result** | Grafbase's claim: 'up to 40% faster response times vs Apollo'. The Guild, 50 constant VUs: Grafbase 1625 RPS vs Apollo Router 353 (4.6x) and Apollo Gateway 91 (17.9x), avg latency 30 ms vs 139 ms; ramp to 500 VUs: 1614 vs 403 (4.0x). ChilliCream, 50 VUs with 4 ms downstream latency: Grafbase 0.53.5 1,321 median RPS vs Apollo Router v2.16.0 432 (3.1x) and Apollo Gateway 261 (5.1x) (ratios derived from page data) |
| **Workload** | Federated GraphQL queries through each gateway to Rust subgraphs, driven by k6. The Guild: 4 subgraphs and a heavy query, 50 constant VUs for 60 s or ramping to 500 VUs, gateway pinned to 3 cores. ChilliCream: a complex query with lookups and requirements, 50 VUs, 4 ms added to each downstream call. |
| **Metric** | throughput |
| **Hardware** | The Guild: Azure Standard D4s v4 VM (4 vCPUs, 16 GiB); ChilliCream: 'dedicated hardware', not named |
| **OS** | The Guild: Linux (Ubuntu 24.04) |
| **Toolchain** | Release binaries: Grafbase Gateway 0.50.1, Apollo Router v2.6.0, @apollo/gateway 2.13.1 (The Guild, March 2026); Grafbase 0.53.5, Apollo Router v2.16.0, @apollo/gateway 2.14.2 (ChilliCream, July 2026) |
| **Measured** | 2026-03 |
| **Last commit** | 2026-05-11 |
| **Platforms** | Linux (x86_64, aarch64 musl) and macOS binaries, Docker images |
| **Install** | Release binaries from the grafbase/grafbase GitHub releases (gateway-<version>) |
| **Links** | [repository](https://github.com/grafbase/grafbase) · [documentation](https://grafbase.com/docs) · [benchmark](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/constant-vus-over-time_result.md) |

## Verdict

The speed holds up, and Grafbase's own 'up to 40% faster' than Apollo undersells it: other vendors measured 4.6x Apollo Router's requests per second (The Guild) and 3.1x (ChilliCream). But The Guild acquired Grafbase, put the gateway in maintenance mode with only high-severity fixes, and scheduled the repository for archiving by the end of May 2026, pointing users to Hive Router.

**Why tier B:** Grafbase's own claim is a percentage with no numbers in the repository; the throughput figures come from The Guild's public harness (pinned versions, stated Azure VM) and ChilliCream's benchmark, neither run by Grafbase, though The Guild later acquired it.

## Use it when

- You already run Grafbase Gateway and need time to migrate: it still receives high-severity security fixes

## Skip it when

- New deployments: the gateway is in maintenance mode and the repository was scheduled to be archived; its maintainers point to Hive Router, which was faster in the same benchmarks

## How it is fast

A Rust engine with its own query planner (a Steiner-tree solver over the supergraph) and an executor that plans once per operation and writes subgraph responses into a shared response structure without a JavaScript runtime or garbage collector.

## What it costs

- No new features or non-critical fixes after the move to maintenance mode

## Problems with the evidence

- Grafbase's own README gives only an 'up to 40% faster' percentage and a qualitative table, with no numbers
- The Guild's benchmark predates or coincides with its acquisition of Grafbase; ChilliCream sells a competing gateway
- The Guild's tables compare against Apollo Router v2.6.0, several minor releases old by March 2026

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> Grafbase delivers up to 40% faster response times vs Apollo and other gateways with lower memory usage and CPU consumption.
>
> — [github.com/grafbase/grafbase/blob/b8223903090f38b50d74c6678656d90d4…](https://github.com/grafbase/grafbase/blob/b8223903090f38b50d74c6678656d90d4e8dadb7/README.old.md)

> Grafbase Gateway, Grafbase CLI and other components in this repository are currently on maintenanace mode. During maintenance mode, only high severity security releases and fixes will be made.
>
> — [github.com/grafbase/grafbase/blob/b8223903090f38b50d74c6678656d90d4…](https://github.com/grafbase/grafbase/blob/b8223903090f38b50d74c6678656d90d4e8dadb7/README.md)

> Grafbase Gateway, Grafbase CLI, and this repository will be archived by end of May 2026.
>
> — [github.com/grafbase/grafbase/blob/b8223903090f38b50d74c6678656d90d4…](https://github.com/grafbase/grafbase/blob/b8223903090f38b50d74c6678656d90d4e8dadb7/README.md)

> [The Guild](https://the-guild.dev) has acquired Grafbase!
>
> — [github.com/grafbase/grafbase/blob/b8223903090f38b50d74c6678656d90d4…](https://github.com/grafbase/grafbase/blob/b8223903090f38b50d74c6678656d90d4e8dadb7/README.md)

> This scenario was running 50 VUs over 60s
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/constant-vus-over-time_result.md)

> | grafbase                    |  1625  | 98205 total, 0 failed  |  avg: 30ms, p95: 52ms  | ✅    |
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

> | grafbase                    |  1614  | 102451 total, 0 failed |  avg: 136ms, p95: 325ms  | ✅                                       |
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/ramping-vus_result.md)

> | apollo-router               |  403   | 27135 total, 0 failed  | avg: 520ms, p95: 1194ms  | ❌ 9 unexpected GraphQL errors           |
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc480…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/f26588bc48094fd7ebb5da27175cbbc91bba56ee/ramping-vus_result.md)

> VERSION="0.50.1"
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab500c5872c74513cd905a5b404c82f/gateways/grafbase/install.sh)

> curl -sSL https://router.apollo.dev/download/nix/v2.6.0 | sh
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab500c5872c74513cd905a5b404c82f/gateways/apollo-router/install.sh)

> "@apollo/gateway": "2.13.1"
>
> — [github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab…](https://github.com/graphql-hive/graphql-gateways-benchmark/blob/67f75b83dab500c5872c74513cd905a5b404c82f/gateways/apollo-gateway/package.json)

> Azure's Standard D4s v4 VM - 4 vCPUs , 16 GiB memory , Linux (Ubuntu 24.04)
>
> — [the-guild.dev/graphql/hive/federation-gateway-performance](https://the-guild.dev/graphql/hive/federation-gateway-performance)

> It runs a complex query across 50 concurrent virtual users (VUs), exercises lookups and requirements, and adds 4 ms of latency to every downstream call.
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> grafbase 0.53.5 Rust 1,321 1,355 1,309 1.2%
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> apollo-router v2.16.0 Rust 432 449 431 1.4%
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

> apollo-gateway 2.14.2 TypeScript / Node.js 261 264 260 0.5%
>
> — [chillicream.com/blog/2026-07-12-fusion-16-5](https://chillicream.com/blog/2026-07-12-fusion-16-5)

</details>
