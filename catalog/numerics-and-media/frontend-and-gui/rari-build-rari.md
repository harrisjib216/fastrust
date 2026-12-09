# rari (React Server Components framework on a Rust runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (deno_core runtime) and TypeScript` · `MIT` · 🟢 active

> React Server Components framework whose server runs on a Rust/V8 runtime; it serves a static test page 4x to 60x faster than Next.js, but ties it on a Suspense streaming route.

| | |
|---|---|
| **Beats** | Next.js (16.x with Turbopack in the current benchmark repository) serving the same app router pages |
| **Claimed result** | October 2025 post: avg response 0.69ms vs 2.58ms (3.8x faster), throughput 20,226 req/sec vs 1,934 req/sec (10.5x higher), P99 latency 4ms vs 48ms (12x faster). Benchmark README (November 20, 2026, rari v0.17.11): average response 0.10ms vs 1.49ms, load-test throughput 104,753.61 req/sec vs 1,701.45 req/sec; streaming route throughput 24.99 req/s for both (1.00x) and first content 118ms vs 109ms (0.93x) |
| **Workload** | Homepage with 8 server components: 20 sequential requests after 50 warmups, and a 30 s oha load test at 50 concurrent connections; a /stream route with 10 Suspense boundaries (100 ms to 1 s delays) at 25 connections for 15 s |
| **Metric** | latency and throughput |
| **Hardware** | MacBook Pro M2, 8 GB RAM (October 2025 post); not stated for the November 2026 run |
| **OS** | macOS |
| **Toolchain** | Production builds of both apps; Node.js 22+ for Next.js |
| **Measured** | 2026-11-20 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Node.js tooling on macOS, Linux and Windows; npm package with native binaries |
| **Install** | npm create rari-app@latest |
| **Links** | [repository](https://github.com/rari-build/rari) · [documentation](https://rari.build) · [benchmark](https://github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f157619382d9/README.md) |

## Verdict

The numbers are as published, and in the November 2026 run rari served the static homepage at 104,753 requests/s against Next.js's 1,701. But the test page is 8 static server components, rari's response was 62% larger than Next.js's, and on the streaming route, where Suspense delays dominate, both frameworks tied at 24.99 req/s with first content and last byte within 10%; the gap measures framework overhead on a trivial page, not real app rendering.

**Why tier C:** First-party; the benchmark apps and scripts are public and the October 2025 post states a MacBook Pro M2 with 8 GB, but the current README results give no hardware and few configuration details.

## Use it when

- You serve mostly static or cacheable React Server Component pages and request throughput per server matters
- You want faster production builds than Next.js with Turbopack (0.74s vs 2.63s in the benchmark app)

## Skip it when

- Your pages wait on data fetching or Suspense boundaries, where the streaming benchmark showed no difference
- You depend on the Next.js ecosystem (middleware, image optimization, hosting integrations)

## How it is fast

The HTTP server, routing and RSC streaming are Rust (on Tokio) with React running in an embedded deno_core V8 isolate, so per-request work outside React avoids Node.js's server stack; builds use Rolldown via Vite.

## What it costs

- A young framework with a much smaller ecosystem than Next.js
- Runs React in an embedded V8 rather than Node.js, so Node-specific server libraries may not work

## Problems with the evidence

- The homepage is 8 server components with no per-request data; rari returned 52,279 bytes against Next.js's 32,328
- The latest README results state no hardware; the earlier post used an 8 GB MacBook Pro M2
- First-party benchmark by rari's author

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> avg response 0.69ms 2.58ms 3.8x faster
>
> — [ryanskinner.com/posts/the-rari-ssr-breakthrough-12x-faster-10x-high…](https://ryanskinner.com/posts/the-rari-ssr-breakthrough-12x-faster-10x-higher-throughput-than-nextjs)

> throughput 20,226 req/sec 1,934 req/sec 10.5x higher
>
> — [ryanskinner.com/posts/the-rari-ssr-breakthrough-12x-faster-10x-high…](https://ryanskinner.com/posts/the-rari-ssr-breakthrough-12x-faster-10x-higher-throughput-than-nextjs)

> p99 latency 4ms 48ms 12x faster
>
> — [ryanskinner.com/posts/the-rari-ssr-breakthrough-12x-faster-10x-high…](https://ryanskinner.com/posts/the-rari-ssr-breakthrough-12x-faster-10x-higher-throughput-than-nextjs)

> Hardware: MacBook Pro M2, 8GB RAM
>
> — [ryanskinner.com/posts/the-rari-ssr-breakthrough-12x-faster-10x-high…](https://ryanskinner.com/posts/the-rari-ssr-breakthrough-12x-faster-10x-higher-throughput-than-nextjs)

> October 22, 2025
>
> — [ryanskinner.com/posts/the-rari-ssr-breakthrough-12x-faster-10x-high…](https://ryanskinner.com/posts/the-rari-ssr-breakthrough-12x-faster-10x-higher-throughput-than-nextjs)

> Based on the latest benchmark run (November 20, 2026) (rari v0.17.11):
>
> — [github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f…](https://github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f157619382d9/README.md)

> | Average Response Time | 0.10ms       | 1.49ms       | 93.0% faster |
>
> — [github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f…](https://github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f157619382d9/README.md)

> | Response Size         | 52,279 bytes | 32,328 bytes | 61.7% larger |
>
> — [github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f…](https://github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f157619382d9/README.md)

> | Throughput      | 104,753.61 req/sec | 1,701.45 req/sec | 6,056.7% higher   |
>
> — [github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f…](https://github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f157619382d9/README.md)

> | First content       | 118ms       | 109ms       | 0.93x  |
>
> — [github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f…](https://github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f157619382d9/README.md)

> | Throughput (15s/25) | 24.99 req/s | 24.99 req/s | 1.00x  |
>
> — [github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f…](https://github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f157619382d9/README.md)

> | Build Time    | 0.74s               | 2.63s               | 71.7% faster  |
>
> — [github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f…](https://github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f157619382d9/README.md)

> - **Homepage (`/`)** — 8 Server Components rendered statically
>
> — [github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f…](https://github.com/rari-build/benchmarks/blob/1a2837dcc53ea931ca135d91be21f157619382d9/README.md)

</details>
