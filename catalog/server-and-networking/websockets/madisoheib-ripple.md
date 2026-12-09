# Ripple (Pusher-protocol WebSocket server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [WebSockets](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pusher-compatible WebSocket server in Rust: p99 32 ms against 254 ms for Laravel Reverb at 50k deliveries/s, with 40% less memory.

| | |
|---|---|
| **Beats** | Laravel Reverb (PHP 8.3, the official Laravel Pusher-protocol WebSocket server), tuned with ext-ev and raised connection limits |
| **Claimed result** | Sustained 50k deliveries/s: p50/p99 14.7/32 ms vs Reverb 24.6/254 ms; memory at 40k connections 512 MiB vs 834 MiB; fan-out of 1 event to 10k subscribers p50 94 ms vs 122 ms |
| **Workload** | Pusher-protocol broadcasting on loopback: idle connection density up to 60,000, one event fanned out to 10,000 subscribers, and 2,000 subscribers x 25 events/s sustained for 15 s; each server pinned to 2 cores. |
| **Metric** | delivery latency (p50/p99), RSS, server CPU |
| **Hardware** | AWS c6i.xlarge (4 vCPU Ice Lake, 8 GB), servers pinned to 2 cores |
| **OS** | Ubuntu 20.04 |
| **Toolchain** | Ripple release binary, stock config |
| **Measured** | 2026-07-11 |
| **Last commit** | 2026-07-12 |
| **Platforms** | Linux, macOS; static binary and FROM-scratch Docker image |
| **Install** | docker run -p 8080:8080 ghcr.io/madisoheib/ripple:latest |
| **Links** | [repository](https://github.com/madisoheib/ripple) · [benchmark](https://github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71ae6b3a62/bench/RESULTS.md) |

## Verdict

At 50,000 deliveries/s Ripple held p50/p99 latency at 14.7/32 ms against 24.6/254 ms for a tuned Reverb, used 512 MiB against 834 MiB at 40,000 idle connections, and was slightly faster on a 10,000-subscriber fan-out (94 vs 122 ms p50). Ripple used both pinned cores while single-threaded Reverb could use one, which is the architecture difference the project claims.

**Why tier A:** Public harness (qa/bench) with a stated AWS c6i.xlarge host, CPU pinning, kernel tuning and Reverb's versions and settings; first-party.

## Use it when

- Laravel or Pusher-protocol apps that outgrow one Reverb process
- Self-hosting Pusher-compatible broadcasting on a small box

## Skip it when

- You need horizontal scaling across servers today: Ripple is v0 and single-node
- Load is low enough that Reverb's one core is not saturated

## How it is fast

Multi-threaded Tokio server with bounded per-connection queues, so fan-out uses every core and slow clients are disconnected instead of buffering without limit as Reverb's single-threaded PHP event loop does.

## What it costs

- Early (v0) software

## Problems with the evidence

- First-party, single machine over loopback; end-to-end latencies are dominated by the load generator
- Reverb can use only one core while Ripple used two
- Soketi not measured

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | Sustained 50k deliveries/s — p50 / p99 | **14.7 / 32 ms** | 24.6 / **254 ms** |
>
> — [github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71a…](https://github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71ae6b3a62/README.md)

> | Memory @ 40k connections | **512 MiB** (~12.8 KB/conn) | 834 MiB (~20 KB/conn) |
>
> — [github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71a…](https://github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71ae6b3a62/README.md)

> | Fan-out 1 event → 10k subs | p50 94 ms | p50 122 ms |
>
> — [github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71a…](https://github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71ae6b3a62/README.md)

> **Date:** 2026-07-11 · **Host:** AWS c6i.xlarge (4 vCPU Ice Lake, 8 GB), Ubuntu 20.04
>
> — [github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71a…](https://github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71ae6b3a62/bench/RESULTS.md)

> | Ripple | 100% | **14.7 ms** | **32 ms** | 27% / 33% *of 200% (2 cores)* |
>
> — [github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71a…](https://github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71ae6b3a62/bench/RESULTS.md)

> | Reverb | 100% | 24.6 ms | 254 ms | 62% / 75% *of 100% (1 core)* |
>
> — [github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71a…](https://github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71ae6b3a62/bench/RESULTS.md)

> Reverb: Laravel 13 + `laravel/reverb` on PHP 8.3 **with `ext-ev`, `memory_limit=-1` and `REVERB_APP_MAX_CONNECTIONS=100000`**
>
> — [github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71a…](https://github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71ae6b3a62/bench/RESULTS.md)

> | Ripple | 10,000/10,000 | **94 ms** | 139 ms |
>
> — [github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71a…](https://github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71ae6b3a62/bench/RESULTS.md)

> | Reverb | 10,000/10,000 | 122 ms | 164 ms |
>
> — [github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71a…](https://github.com/madisoheib/Ripple/blob/08f9a70f3f5fbed3aa53a7bc1b4c6e71ae6b3a62/bench/RESULTS.md)

</details>
