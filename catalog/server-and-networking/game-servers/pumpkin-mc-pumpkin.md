# Pumpkin (Minecraft Java Edition server in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Game servers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Minecraft Java server in Rust that starts in ~10 ms and idles at 60 MiB; its own harness shows 2-5x lower tick time than Paper, though it lacks some vanilla mechanics.

| | |
|---|---|
| **Beats** | Paper 26.3 (the common Java Minecraft server fork), and Folia 26.3 for multi-region tests, with Aikar's flags or a dynamic heap |
| **Claimed result** | Ryzen 9 9950X, Minecraft 26.3: cold start 9.6 ms – 12.9 ms vs 3,707 ms – 4,905 ms (Paper and Folia); idle RAM 60.0 MiB vs 10,825 MiB (Paper, Aikar's 10G); 4 cores/8 vCPUs, one region: MSPT 1.86 ms vs 10.70 ms (Paper) at 50 players and 13.17 ms vs 41.80 ms at 300, max players at 20 TPS 700+ vs 300; 2x – 4x less process CPU and 2x – 5x lower MSPT at 50 – 300 players. 8 regions on 16 vCPUs: 600 players (Pumpkin) vs 100 (Paper) vs 1,200+ (Folia, split clocks) |
| **Workload** | Scripted bot clients (20 Hz movement and arm swings) joining a pre-generated seed-42 Overworld with mob spawning, AI, collisions, chunk loading and compression on; server pinned to 2, 8 or 16 logical CPUs on one CCD and bots on the other; cold start, shutdown, MSPT/TPS, process CPU and RSS sampled per step. |
| **Metric** | start-up time, tick time (MSPT/TPS), CPU and memory |
| **Hardware** | AMD Ryzen 9 9950X 16-core, 2x16 GB DDR5-6000, Samsung 990 PRO |
| **OS** | Manjaro Linux, kernel 7.2.15 |
| **Toolchain** | rustc 1.99.1, --release; OpenJDK 27.0.1 for Paper 26.3 build 244 and Folia 26.3 build 6 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | Prebuilt binaries or Docker image from the project, or cargo build --release |
| **Links** | [repository](https://github.com/Pumpkin-MC/Pumpkin) · [documentation](https://docs.pumpkinmc.org/) · [benchmark](https://docs.pumpkinmc.org/about/benchmarks.html) |

## Verdict

The project's own harness shows Pumpkin booting in about 10 ms instead of 4 s, idling at 60 MiB instead of 1.6-10.8 GiB, and ticking a shared region with 2-5x lower MSPT than Paper, holding 700+ bots at 20 TPS on 8 vCPUs against Paper's 300. The page itself warns the server does not implement every vanilla mechanic, which lowers its baseline cost, the players are scripted bots walking in circles, and Folia's split region clocks out-scale Pumpkin's unified tick in the multi-region test (1,200+ vs 600 players). Expect a large footprint gain but treat the tick numbers as an upper bound until feature parity.

**Why tier A:** First-party, but the harness script, raw JSON results, server configs, exact builds, rustc and JDK versions, CPU pinning and hardware are all published with the page.

## Use it when

- Lobbies, hubs, events or minigame servers where many players share one region and the missing mechanics do not matter
- Memory-constrained hosts or containers where a JVM heap of several GiB per server is the cost driver

## Skip it when

- Survival servers that depend on full vanilla behaviour or Bukkit/Paper plugins
- Players spread over many distant regions, where Folia's independent region clocks scaled further

## How it is fast

A native binary with no JVM start-up, heap or garbage collector, and work that Paper does on one main thread (movement broadcasting, packet encoding, entity tracking, chunk ticks, independent entity groups) spread across Rayon worker threads while keeping one global tick.

## What it costs

- Incomplete vanilla feature set and a young plugin API
- The standalone binary (103.3 MiB) is larger than Paper's jar

## Problems with the evidence

- The project's own page warns that missing mechanics can reduce baseline overhead compared with mature vanilla forks
- Players are bots moving in small circles, not real gameplay
- Offline mode, encryption off and a raised packet limit on all servers

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Feature completeness note: While Pumpkin implements terrain generation, lighting, chunk loading, mob spawning, AI goals, and entity physics, it does not yet implement every vanilla mechanic. Missing mechanics can reduce baseline overhead compared to mature vanilla forks.
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> Pumpkin boots and accepts TCP connections in 9.6 ms – 12.9 ms (vs. 3,707 ms – 4,905 ms on Paper and Folia)
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> At 50 – 300 players in a shared region, Pumpkin uses 2x – 4x less total process CPU and maintains 2x – 5x lower MSPT than Paper and Folia
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> Idle Memory (Aikar's 10G Pre-Touched) 60.0 MiB 10,825 MiB 10,826 MiB
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> 50 1.86 ms ( 20.0 TPS ) 3.5 ms 10.70 ms ( 20.0 TPS ) 4.13 ms ( 20.0 TPS )
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> 300 13.17 ms ( 20.0 TPS ) 19.7 ms 41.80 ms ( 20.0 TPS ) 30.93 ms ( 20.0 TPS )
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> Max @ 20 TPS 700+ players 300 players 300 players
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> Max @ 20 TPS 600 players (Unified Tick) 100 players (Unified Tick) 1,200+ players (Split Clocks)
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> Tier 3: Multi-Region Dispersion ( 8 Physical Cores / 16 vCPUs , 8 Regions Spaced 8,192 Blocks Apart)
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> Tier 2: Quad Core ( 4 Physical Cores / 8 vCPUs , Single Region)
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> CPU: AMD Ryzen 9 9950X 16-Core
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> Rust Compiler: rustc 1.99.1 (58cf8f9c3 2026-10-13)
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> Minecraft version: 26.3
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

> Benchmark Harness Script (Python 3 asyncio + multiprocessing ): /benchmarks/benchmark_suite.py
>
> — [docs.pumpkinmc.org/about/benchmarks.html](https://docs.pumpkinmc.org/about/benchmarks.html)

</details>
