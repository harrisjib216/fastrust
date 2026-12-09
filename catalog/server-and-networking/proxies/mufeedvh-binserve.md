# binserve (static web server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Rust static web server that tied tuned NGINX and beat untuned NGINX 1.7x in its author's 2022 laptop wrk run.

| | |
|---|---|
| **Beats** | NGINX serving the same static page, both with its default configuration and tuned per the denji/nginx-tuning guide, with Lighttpd, Caddy and Apache2 in the same runs |
| **Claimed result** | wrk -c 500 -t 12 -d 5s on one static page, best of 3 runs: binserve 202074.22 requests/sec, NGINX tuned 201407.17, NGINX default 116415.16, Lighttpd 75915.69, Caddy 65706.52, Apache2 62124.60. binserve 1.003x tuned NGINX, 1.7x default NGINX, 2.7x Lighttpd, 3.1x Caddy and 3.3x Apache2 (derived from page data) |
| **Workload** | One static page served over HTTP/1.1 on loopback, wrk with 500 connections and 12 threads for 5 seconds on the same machine, each server run three times and the best run kept; binserve with its in-memory file cache (fast_mem_cache) on. |
| **Metric** | throughput (requests per second) |
| **Hardware** | Intel Core i7-8550U @ 1.80GHz (8 logical CPUs), 25.1 GB RAM |
| **OS** | Linux, kernel 5.17.5-76051705-generic |
| **Toolchain** | binserve 0.2.0 on actix-web; NGINX, Lighttpd, Caddy and Apache2 versions not stated; Rust toolchain not stated |
| **Measured** | 2022-06 |
| **Last commit** | 2024-02-18 |
| **Platforms** | Cross-platform per its README, which says it runs on a Raspberry Pi or an Android phone; built on actix-web |
| **Install** | Release binaries, or cargo install --git https://github.com/mufeedvh/binserve.git (not on crates.io) |
| **Links** | [repository](https://github.com/mufeedvh/binserve) · [documentation](https://github.com/mufeedvh/binserve#readme) · [benchmark](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md) |

## Verdict

binserve's own 2022 wrk run puts it level with tuned NGINX (1.003x, within noise) and 1.7x NGINX's default configuration, 3.1x Caddy and 3.3x Apache2 (derived from page data). The "fast" claim holds only against untuned servers, on a laptop with wrk sharing the CPU, best-of-three 5-second runs, and binserve answering from an in-memory cache.

**Why tier C:** First-party; the CPU, kernel and wrk command are stated and the raw wrk output is published, but no versions of any server, no configs for NGINX default, Caddy, Lighttpd or Apache2, and no Rust toolchain or build flags.

## Use it when

- You want a single-binary static site server with TLS, hot reload, routes and templating in one JSON file, for a small site that fits in memory

## Skip it when

- You are choosing it for speed over a tuned NGINX: the author's own run shows a tie
- You need an actively maintained server: there has been no release since 2022
- You serve large or many files: the speed path holds every file in memory

## How it is fast

binserve is a thin layer over actix-web. With fast_mem_cache on it reads every file at startup into a DashMap keyed by route, with its MIME type, ETag and Last-Modified computed ahead of time, so a request is a map lookup and a memory write with no disk access or header work; a background thread rebuilds entries when files change.

## What it costs

- Far less general than NGINX or Caddy: a static file server with no reverse proxying, from a small single-maintainer project
- Memory use grows with the size of the site when the in-memory cache is on

## Problems with the evidence

- One laptop, loopback, with wrk competing with the servers for the same 8 logical CPUs; 5-second runs, best of three
- binserve served from memory, while the other servers read files through the OS page cache; tuned NGINX matched it anyway
- The default-config comparisons are against servers not set up for throughput; Caddy was benchmarked at localhost while the others used 127.0.0.1, and Apache2's 178.92 ms mean latency suggests a mis-sized worker setup
- From June 2022 against unstated server versions; all of them have had many releases since

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> A [**fast**](#benchmarks) static web server with **TLS** (HTTPS), **Routing**, **Hot Reloading**, **Caching**, **Templating**, and **Security** in a single-binary you can set up with zero code.
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/README.md)

> Benchmarks are performed with [wrk](https://github.com/wg/wrk). All of the servers tested serve the same static page, benchmark is ran 3 times and the best one of them is chosen.
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> > Linux Kernel Version: 5.17.5-76051705-generic >  > CPU Description: Intel(R) Core(TM) i7-8550U CPU @ 1.80GHz
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> > CPUs Available:  8 >  > Total Memory: 25.1 GB
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> $ wrk -c 500 -t 12 -d 5s http://127.0.0.1:1337/
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> Requests/sec: 202074.22
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> ## NGINX Tuned:  **Source:** https://github.com/denji/nginx-tuning
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> Requests/sec: 201407.17
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> ## NGINX Default:
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> Requests/sec: 116415.16
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> Requests/sec:  75915.69
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> $ wrk -c 500 -t 12 -d 5s http://localhost:2015/
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> Requests/sec:  65706.52
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> Latency   178.92ms  244.04ms 804.40ms   79.40%
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> Requests/sec:  62124.60
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/BENCHMARKS.md)

> With `fast_mem_cache` enabled, all files are stored in-memory mapped to it's route index and response on initialization and will not perform any disk reads at runtime.
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/README.md)

> cargo install --git https://github.com/mufeedvh/binserve.git
>
> — [github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c…](https://github.com/mufeedvh/binserve/blob/1e32f943c20d70b4dcc08e03eeab9429c0ad9273/README.md)

</details>
