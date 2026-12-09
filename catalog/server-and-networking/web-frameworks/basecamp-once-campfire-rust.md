# Campfire in Rust (port of ONCE Campfire)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of Basecamp's ONCE Campfire chat app on the same SQLite data and cookies; 9-26x the Rails app's page throughput and a 10x faster cold start.

| | |
|---|---|
| **Beats** | ONCE Campfire, Basecamp's Rails app (Ruby, Puma, Redis, Resque and Thruster), run from its production image on the same SQLite seed, CPUs and process settings |
| **Claimed result** | Final run (5 reps per app, server on 4 pinned CPUs), Rails vs Rust: room page at c=16 234 vs 2,577 req/s (11.0×), sidebar 581 vs 11,066 req/s (19.0×), message POST 273 vs 5,272 req/s (19.3×), cold start 2,457 vs 232 ms (10.6×), idle memory 309 vs 49.0 MB (6.3×); upload to thumbnail only 2.0×. README cross-port table, 16 concurrent clients: room page 4,101 (Rails) vs 106,494 (Rust) vs 137,524 (C) req/s; post a message 330 vs 8,037 vs 7,530 (Go 9,021) |
| **Workload** | The unmodified production Docker images of the Rails reference and the Rust port on a fresh copy of the same seed database: 8 HTTP routes at 1, 16 and 64 keep-alive clients for 8 s each, Action Cable fan-out to 100, 500 and 1,000 clients, five 505 KB uploads, cold start and idle memory. Both apps gzip responses (Rust at level 6 on zlib-rs, for parity with Rack::Deflater). |
| **Metric** | throughput (req/s), latency (p50/p99), cold-start time, memory |
| **Hardware** | AMD Ryzen 9 9955HX (16 cores, 32 threads), 91 GB, server pinned to CPUs 8-11 and load generator to CPUs 12-15 (final run); AMD Ryzen AI MAX+ 395, 32 GB, four cores per app (README table) |
| **OS** | Linux, kernel 7.2.5 (Omarchy), btrfs; Docker with --network host |
| **Toolchain** | Rust 1.98.1 (pinned through mise); release profile with fat LTO and codegen-units = 1, built by the production Dockerfile |
| **Measured** | 2026-09-27 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux servers (Docker images for amd64 and arm64) |
| **Install** | once deploy ghcr.io/basecamp/once-campfire-rust, or docker run ghcr.io/basecamp/once-campfire-rust |
| **Links** | [repository](https://github.com/basecamp/once-campfire-rust) · [benchmark](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/bench/results/final-20260927/report.md) |

## Verdict

In Basecamp's final run (5 interleaved reps, server pinned to 4 CPUs) the Rust port serves pages at 9-19x the Rails app's throughput at 16 clients, message POSTs at 19.3x, starts 10.6x faster and idles in 6.3x less memory; the README's later cross-port table puts the room page at 106,494 against 4,101 req/s. It is not the fastest port: Basecamp's C port serves more reads, and its Go port more message POSTs.

**Why tier A:** The benchmark harness (bench/run, the load generator and memory sampler), raw results, image digests, CPU pinning, host CPU and kernel are in the repository, and the Rust toolchain and release profile are pinned; the measurements are first-party.

## Use it when

- Self-hosting ONCE Campfire on a small server, or with many concurrent chat clients (22-26x the cable delivery throughput)
- You want one process instead of Puma, Redis, Resque and Thruster, with the existing database and sessions kept

## Skip it when

- You customize the Rails app: the port has its own codebase and port-owned frontend overrides
- You are choosing purely on speed: Basecamp's C port serves more reads and its Go port more message POSTs in the README table

## How it is fast

One native executable replaces Ruby, Puma, Redis, Resque and Thruster: requests, background jobs, the Action Cable-compatible WebSockets and the front server (TLS, HTTP/2, response cache) run in one process, with an in-process fragment cache in place of Rails' Redis cache store. With app work this cheap, gzip is 60-76% of the CPU on the large pages.

## What it costs

- A separate implementation that has to track upstream Campfire through its parity suite
- Higher memory than Rails under a long write-heavy run until the fragment cache is bounded in bytes

## Problems with the evidence

- First-party: Basecamp wrote both the port and the benchmark
- After the full HTTP suite the Rust process held about 1.37 GB against Puma's 0.7 GB, because its fragment cache is bounded at 50,000 entries rather than in bytes
- The two first-party setups differ widely in absolute numbers: the Rails room page is 234 req/s in the final report and 4,101 req/s in the README table
- Avatars and static CSS (4.2x and 3.2x) compare two front servers more than two apps, and upload-to-thumbnail (2.0x) is mostly libvips and ffmpeg in both

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> ## Headline (main run: 5 reps per app, interleaved)
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/bench/results/final-20260927/report.md)

> | Cold start, `docker run` → `/up` 200 (ms) | 2,457 [2,432–2,473] | 232 [222–234] | **10.6×** |  | | Idle memory, container `memory.current` (MB) | 309 [305–314] | 49.0 [47.0–50.0] | **6.3×** |  | | Room page, c=16 (req/s) | 234 [232–248] | 2,577 [2,564–2,598] | **11.0×** | 8,973 [8,927–9,020] |
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/bench/results/final-20260927/report.md)

> | Sidebar, c=16 (req/s) | 581 [569–603] | 11,066 [11,008–11,292] | **19.0×** | 19,881 [19,609–20,024] |
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/bench/results/final-20260927/report.md)

> | Message POST, c=16 (req/s) | 273 [262–282] | 5,272 [5,260–5,304] | **19.3×** | 5,515 [5,484–5,620] |
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/bench/results/final-20260927/report.md)

> | Upload 505 KB JPEG → thumbnail served (ms) | 55.4 [50.1–55.5] | 27.8 [27.6–28.7] | **2.0×** |  |
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/bench/results/final-20260927/report.md)

> host: 7.2.5-4-omarchy, AMD Ryzen 9 9955HX 16-Core Processor, 32 threads, 91GB server cpus: 8-11 (nproc 4); loadgen cpus: 12-15; network: host
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/bench/results/final-20260927/report.md)

> 2. **After the full HTTP suite, the Rust process holds about 1.37 GB** (Rails' Puma holds about    0.7 GB).
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/bench/results/final-20260927/report.md)

> Measured with 16 concurrent clients on an AMD Ryzen AI MAX+ 395 with 32 GB RAM, with four hardware cores allocated to each app.
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/README.md)

> | Room page | 4,101 | 1,507 | 3,872 | 42,636 | 5,350 | 53,060 | 106,494 | 137,524 |
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/README.md)

> | Post a message | 330 | 262 | 794 | 2,155 | 1,278 | 9,021 | 8,037 | 7,530 |
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/README.md)

> Check out the `reference/` submodule before building. Rust 1.98.1 is available through mise;
>
> — [github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaace…](https://github.com/basecamp/once-campfire-rust/blob/bf28c969d32a1b0a2beaacea2a6f1f748d1eee14/README.md)

</details>
