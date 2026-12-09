# rxpress (Express 5-compatible Node.js server with an HTTP/TLS engine in Rust via N-API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Express 5's API on a Rust HTTP engine: 37-87% less CPU per request and about a third to a half less peak memory than Express 5 on minimal handlers, by its own careful benchmarks.

| | |
|---|---|
| **Beats** | Express 5 (the default Node.js web framework), running the same 45-route app; Fastify is also measured |
| **Claimed result** | CPU per request vs Express 5: 37-51% less on dynamic routes (macOS) and 82-87% less (Linux), 92-97% less on static files; peak RSS 88 MB vs 189 MB (macOS). Plain keep-alive throughput, Linux: /json 351,777 vs Express 15,074 (23.34x) and Fastify 62,298 (5.65x) req/s. Pipelined: up to 40.85x Express, 362.98x on express.static |
| **Workload** | A 45-route Express 5 app (plain text, JSON, route params, JSON body echo, cors middleware, express.static) under wrk load |
| **Metric** | CPU time per request (µs); peak RSS; requests per second |
| **Hardware** | Apple M1 Pro laptop; GCP c3-standard-8 (8 vCPUs Intel Xeon Platinum 8481C @ 2.70 GHz, 32 GB) |
| **OS** | macOS; Ubuntu 24.04 LTS (Linux 7.0) |
| **Toolchain** | Node.js v24 (macOS) and v22.23.5 (Linux); wrk -t4 -c64 or -c128; rxpress ioThreads 1 (resource runs) or 4 (throughput tables) |
| **Last commit** | 2026-11-26 |
| **Platforms** | Prebuilt N-API binaries for macOS, Linux (x64 and arm64, glibc and musl) and Windows (no WebSocket upgrade on Windows) |
| **Install** | npm install @rxpress/rxpress |
| **Links** | [repository](https://github.com/denerFernandes/rxpress) · [documentation](https://www.npmjs.com/package/@rxpress/rxpress) · [benchmark](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/README.md) |

## Verdict

The README leads with CPU per request, not peak throughput, and says plainly that real handlers will shrink the gain. Its numbers back that framing. On the M1 Pro, CPU per request falls 37-51% on dynamic routes (/json 22.1 vs 13.3 µs). On the Linux VM it falls 82-87%, and peak memory under load is 34-54% lower. The large ratios (up to 40.85x on Linux and 362.98x on static files) come from pipelined wrk runs with 4 I/O threads and from a native in-memory static-file cache, so they do not apply to typical apps. Against Fastify the plain keep-alive gain is 3.3x to 6.4x (ratios from the README table) on dynamic routes.

**Why tier A:** Benchmark scripts and npm run commands are in the repository; hardware (Apple M1 Pro; GCP c3-standard-8 with Xeon Platinum 8481C), OS, Node versions, wrk settings and median-of-5 methodology are stated. First-party.

## Use it when

- You run an Express 5 app whose CPU or memory per instance is a cost, and want to keep the Express API and middleware
- You serve many small static files from Node

## Skip it when

- Your handlers spend most of their time in your own code or the database, where the README says the gain shrinks
- You need WebSocket upgrade on Windows

## How it is fast

HTTP parsing, TLS, body limits, static files and static-route matching run in Rust on Tokio. Requests reach JS in batches through a lock-free queue and a preallocated slot table, and headers, query, params and body are only parsed in JS when a handler reads them. express.static is served from a native per-thread cache, so it never reaches JS.

## What it costs

- A native addon per platform; idle RSS 14% higher on Linux
- Not every Express internal is reimplemented; RegExp and dynamic routes fall back to a JS router

## Problems with the evidence

- First-party, minimal handlers
- The macOS runs were on a laptop running other programs
- Express used about 3.5x more CPU per request on the Linux VM than on the laptop, which the README does not explain
- Peak-throughput tables use pipelining depth 10 and 4 I/O threads

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | **CPU per request**, dynamic routes | **37-51% less** | **82-87% less** | | **CPU per request**, static files | **92% less** | **97% less** | | **Memory at peak load** | **54% less** | **34% less** |
>
> — [github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f911…](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/README.md)

> | Peak under load | 189 MB | **88 MB** | **54% less** |
>
> — [github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f911…](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/README.md)

> | `GET /json` (JSON API) | 22.1 µs | **13.3 µs** | **40%** |
>
> — [github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f911…](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/README.md)

> Ubuntu 24.04 LTS, Linux 7.0, a dedicated GCP `c3-standard-8` VM (8 vCPUs Intel Xeon Platinum 8481C @ 2.70 GHz, 32 GB RAM), Node.js v22.23.5, Express 5, `wrk -t4 -c64` (512 connections in the last row), 8 s per scenario, median of 5 runs
>
> — [github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f911…](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/README.md)

> | `GET /json` (JSON API) | 15,074 req/s | 62,298 req/s | **351,777 req/s** | **23.34x** | **5.65x** |
>
> — [github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f911…](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/README.md)

> | `GET /ping` (plain text) | 16,892 req/s | 84,724 req/s | **689,964 req/s** | **40.85x** | **8.14x** |
>
> — [github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f911…](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/README.md)

> | `GET /static/sample.json` (`express.static`) | 6,951 req/s | 12,418 req/s | **2,523,045 req/s** | **362.98x** | **203.17x** |
>
> — [github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f911…](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/README.md)

> They measure the server on minimal handlers. In a real application your code, middleware, database and network calls dominate, and the saving shrinks accordingly.
>
> — [github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f911…](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/README.md)

> Median of 5 runs, 6 s of load per scenario, Node.js v24, Apple M1 Pro.
>
> — [github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f911…](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/README.md)

> license = "MIT"
>
> — [github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f911…](https://github.com/denerFernandes/rxpress/blob/f6deb9dbea79e8ac3a766b76f9110425a9cf8a32/Cargo.toml)

</details>
