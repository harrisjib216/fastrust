# Cblt (static file server and reverse proxy, against Nginx)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Tokio web server whose '10x faster than Nginx' is one ApacheBench run in Docker on Windows; on a 5 MB file it ties Nginx.

| | |
|---|---|
| **Beats** | nginx:latest Docker image (1.27.2 in the article) with its stock configuration, serving the same files |
| **Claimed result** | 23 KB file, ab -c 1000 -n 3000, latency percentiles in ms: 50% 179 vs 1209, 100% 200 vs 2146; 5 MB file, ab -c 100 -n 300: 50% 1956 (Cblt) vs 1941 (Nginx) vs 1768 (Caddy) |
| **Workload** | ApacheBench against a 23 KB and a 5 MB PNG served from each server running in Docker on the same host |
| **Metric** | request latency percentiles (ms) |
| **Hardware** | Lenovo laptop (unspecified) |
| **OS** | Windows (Docker; MINGW64 shell) |
| **Last commit** | 2025-06-04 |
| **Platforms** | Linux, macOS, Windows; Docker image |
| **Install** | cargo install cblt |
| **Links** | [repository](https://github.com/evgenyigumnov/cblt) · [documentation](https://docs.rs/cblt) · [benchmark](https://github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b508900b6/README.md) |

## Verdict

'10 times faster than Nginx for small content' rests on one ApacheBench run of 3,000 requests at 1,000 concurrent connections for a 23 KB image, where the median request took 179 ms on Cblt and 1209 ms on Nginx. Both servers ran in Docker on a Windows laptop (the article's transcripts are from MINGW64), with Nginx left at the image's default configuration and no repetitions; a 1.2 s median for a 23 KB file says more about that setup than about Nginx. In the same author's 5 MB test, Cblt was slightly slower than Nginx (median 1956 vs 1941 ms) and slower than Caddy.

**Why tier C:** First-party; the Dockerfiles and ab commands are published, but there is one run per server, no hardware details and no tuning of the baseline.

## Use it when

- A small Rust static server or reverse proxy with Caddy-style config and Docker-label routing

## Skip it when

- You want measured throughput gains over a tuned Nginx or Caddy

## How it is fast

Async Tokio server with a simple Caddyfile-like config; no specific mechanism is documented for the small-file gap.

## What it costs

- Much smaller feature set and user base than Nginx

## Problems with the evidence

- Single ab run per server
- Docker Desktop on Windows
- Nginx stock config
- Large-file test shows parity

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> **10 times faster than Nginx for small content under 100KB**
>
> — [github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b…](https://github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b508900b6/README.md)

> Do test with Apache Benchmark (ab) for 3000 requests with 1000 concurrent connections. Download 23kb image from 127.0.0.1/logo.png
>
> — [github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b…](https://github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b508900b6/README.md)

> | Percent | Cblt | Nginx | |---------|------|-------| | 50%     | 179 | 1209  | | 75%     | 194 | 1655  | | 100%    | 200 | 2146  |
>
> — [github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b…](https://github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b508900b6/README.md)

> | Percent | Cblt | Nginx | Caddy | |---------|------|-------|-------| | 50%     | 1956 | 1941  | 1768  | | 75%     | 2101 | 2065  | 1849  | | 100%    | 2711 | 2360  | 2270  |
>
> — [github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b…](https://github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b508900b6/article-en.md)

> I conducted a test with Apache Benchmark (ab) for 300 requests with 100 concurrent connections. Loading an image sized 5 MB from example.com/logo_huge.png.
>
> — [github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b…](https://github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b508900b6/article-en.md)

> igumn@lenovo MINGW64 ~/cblt/benchmark/nginx (main)
>
> — [github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b…](https://github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b508900b6/article-en.md)

> Server Software:        nginx/1.27.2
>
> — [github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b…](https://github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b508900b6/article-en.md)

> FROM nginx:latest
>
> — [github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b…](https://github.com/evgenyigumnov/cblt/blob/7e5bac6eadb4bc2fd03b21345d2a552b508900b6/benchmark/nginx/Dockerfile)

</details>
