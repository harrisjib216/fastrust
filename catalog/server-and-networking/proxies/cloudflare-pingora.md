# Pingora (Cloudflare's proxy framework)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Cloudflare's Rust proxy framework; cut CPU 70% vs its NGINX/Lua service, but a third-party one-core test puts it at 0.62x stock NGINX on plain HTTP/1.1.

| | |
|---|---|
| **Beats** | NGINX: Cloudflare's NGINX/OpenResty (Lua) origin-facing service in the 2022 blog post; stock nginx 1.31, HAProxy 3.4 and Envoy 1.40 in zoxy's nightly proxy benchmark |
| **Claimed result** | Cloudflare, Pingora vs its old NGINX/OpenResty service on the same traffic: "about 70% less CPU and 67% less memory"; "5ms reduction on median TTFB and 80ms reduction on the 95th percentile"; "only a third as many new connections per second"; for one customer connection reuse went from 87.1% to 99.92% (160x fewer new connections). zoxy nightly run 20261208-094236, sustained req/s with one pinned core per proxy, Pingora vs nginx vs HAProxy vs Envoy: c1k (plaintext HTTP/1.1, 1,000 connections) 10606 vs 17080 vs 16879 vs 7949; c1k-tls 8456 vs 7466 vs 12619 vs 7382; c1k-h2 7950 vs 8119 vs 12162 vs 6633. Pingora vs nginx is 0.62x, 1.13x and 0.98x, and vs HAProxy 0.63x, 0.67x and 0.65x; the medians over the 20 to 22 nightly runs since the 2026-11-16 setup change are 0.65x, 1.16x and 0.96x against nginx (derived from page data) |
| **Workload** | Cloudflare: all origin-bound HTTP traffic (cache misses and the like) through Pingora vs the NGINX/OpenResty service it replaced, measured in production. zoxy benchmark: each proxy, alone on one pinned core with every thread knob set to 1, round-robins over a pool of four nginx origins serving the same 10 KiB response; an open-loop ramp from 200 to 40,000 req/s over 300 s at 1,000 connections, plaintext HTTP/1.1, TLS 1.3, or HTTP/2 over TLS to the client (HTTP/1.1 upstream). Every proxy writes an access log line per request. "Sustained" is the highest 1-second rate at which the proxy still kept up with the offered rate. |
| **Metric** | throughput |
| **Hardware** | Cloudflare: its production edge fleet (not stated). zoxy: Yandex Cloud standard-v3 VMs, the proxy pinned to one core of a 4-core VM, four 2-core origin VMs and a 4-core load generator |
| **OS** | zoxy: Ubuntu 24.04 VMs, each proxy run as a systemd unit from its image |
| **Toolchain** | zoxy's Pingora proxy: pingora-core and pingora-proxy 0.9 with OpenSSL, built in rust:1.100-bookworm with opt-level 3, codegen-units 1 and target-cpu=x86-64-v3; nginx:1.31-alpine, haproxy:3.4-alpine and envoy v1.40 stock images |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux is tier 1; most code builds on other Unix systems such as macOS; Windows support is preliminary. MSRV 1.85 |
| **Install** | cargo add pingora --features openssl,lb (a framework: you write the proxy logic in Rust) |
| **Links** | [repository](https://github.com/cloudflare/pingora) · [documentation](https://docs.rs/pingora) · [benchmark](https://zoxy-io.github.io/benchmark/history.ndjson) |

## Verdict

Cloudflare's 70% less CPU, 67% less memory and faster TTFB are production numbers from replacing a Lua-on-NGINX service with a purpose-built Rust one, and Cloudflare says the TTFB gain comes from connection reuse across threads, not from running code faster. In a reproducible one-core benchmark run by a competing proxy's authors, a minimal Pingora 0.9 proxy sustained 0.62x NGINX's rate on plaintext HTTP/1.1, 1.13x on TLS and about the same on HTTP/2, and stayed behind HAProxy in all three while beating Envoy (derived from page data).

**Why tier A:** The headline numbers are Cloudflare's own production measurements (tier C on their own). The comparison against stock NGINX and HAProxy is zoxy's nightly benchmark: public harness and proxy code, the Pingora build flags and Rust image, the VM platform and core pinning are all in its repository, and every night's results are published.

## Use it when

- You are building a programmable proxy and would otherwise write NGINX modules or OpenResty Lua; Cloudflare's savings came from replacing exactly that
- Origin connection reuse matters: many cores, many origins, and TLS to the origin, where a pool shared across threads saves handshakes that per-worker pools repeat
- You want to terminate TLS in Rust code you control; in zoxy's TLS profile it was ahead of stock nginx in every one of 22 nightly runs since 2026-11-16 (derived from page data)

## Skip it when

- You need a configurable proxy, not a library: Pingora has no config language, and River, the Pingora-based reverse proxy, has not had a commit since September 2024
- Raw HTTP/1.1 forwarding per core is the bottleneck: stock nginx and HAProxy both sustained about 1.6x Pingora's rate on plaintext in zoxy's runs (derived from page data)
- You need HTTP/3 to clients, which Pingora does not serve (it sits out zoxy's HTTP/3 profile)

## How it is fast

Pingora runs proxies as multithreaded Tokio services with work stealing, so one connection pool to origins is shared by every thread instead of being split per NGINX worker process; at Cloudflare that raised connection reuse and removed TCP and TLS handshakes, which is where both the TTFB and much of the CPU saving came from. The rest of the CPU and memory saving came from replacing Lua scripts, which copy headers out of NGINX's C structs into Lua strings, with compiled Rust that reads shared data through atomic reference counts.

## What it costs

- It is a framework: routing, load balancing, health checks and logging are Rust code you write and maintain, and an access log is not included
- Linux-first; TLS needs OpenSSL or BoringSSL (or the rustls feature) and their native build tooling
- Work-stealing threads trade NGINX's process isolation for shared state, so a panic or a blocking call in your code affects every connection on the server

## Problems with the evidence

- Cloudflare's numbers come from its own production fleet and are not reproducible; the baseline was NGINX running Cloudflare's Lua code, not stock NGINX, and Cloudflare says the TTFB gain is not from running code faster
- The blog post is from September 2022, before Pingora was open-sourced; the open-source framework has not published numbers of its own
- zoxy's benchmark is run by the authors of zoxy, a competing proxy, who also wrote the Pingora proxy it measures (an atomic round-robin counter and a hand-written access log); NGINX, HAProxy and Envoy run their stock images
- Every proxy is limited to one thread on one core, which measures per-core efficiency and removes the cross-thread connection-pool sharing that Cloudflare credits for its gains
- Only the latest run's report page is published, and its numbers change nightly; the figures here are one night's rows from the cumulative history file, checked against the medians of the 20 to 22 runs since the 2026-11-16 body and ramp change
- Pingora is built for x86-64-v3 while the stock images are generic builds, and HAProxy's log goes to a redirected stdout rather than a file path

## Evidence

<details>
<summary>31 quotes from the sources, checked 2026-12-08</summary>

> In production, Pingora consumes about 70% less CPU and 67% less memory compared to our old service with the same traffic load.
>
> — [blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cl…](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/)

> Overall traffic on Pingora shows 5ms reduction on median TTFB and 80ms reduction on the 95th percentile. This is not because we run code faster.
>
> — [blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cl…](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/)

> Across all customers, Pingora makes only a third as many new connections per second compared to the old service. For one major customer, it increased the connection reuse ratio from 87.1% to 99.92%, which reduced new connections to their origins by 160x.
>
> — [blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cl…](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/)

> However, the NGINX connection pool is per worker.
>
> — [blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cl…](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/)

> We chose multithreading over multiprocessing in order to share resources, especially connection pools, easily.
>
> — [blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cl…](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/)

> in NGINX/OpenResty, when the Lua code wants to access an HTTP header, it has to read it from the NGINX C struct, allocate a Lua string and then copy it to the Lua string.
>
> — [blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cl…](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/)

> "datePublished":"2022-09-14T13:00:00.000Z"
>
> — [blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cl…](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k","proxy":"nginx","status":"ok","sustained":17080.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k","proxy":"haproxy","status":"ok","sustained":16879.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k","proxy":"pingora","status":"ok","sustained":10606.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k","proxy":"envoy","status":"ok","sustained":7949.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k-tls","proxy":"haproxy","status":"ok","sustained":12619.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k-tls","proxy":"pingora","status":"ok","sustained":8456.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k-tls","proxy":"nginx","status":"ok","sustained":7466.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k-tls","proxy":"envoy","status":"ok","sustained":7382.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k-h2","proxy":"haproxy","status":"ok","sustained":12162.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k-h2","proxy":"nginx","status":"ok","sustained":8119.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k-h2","proxy":"pingora","status":"ok","sustained":7950.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> {"runid":"20261208-094236","ts":"2026-12-08T11:31:50Z","profile":"c1k-h2","proxy":"envoy","status":"ok","sustained":6633.0,
>
> — [zoxy-io.github.io/benchmark/history.ndjson](https://zoxy-io.github.io/benchmark/history.ndjson)

> Compares **zoxy** against **HAProxy**, **nginx**, **Envoy** and **Pingora**: every proxy gets the *identical* linearly-growing **open-loop** load ramp until it stops keeping up
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/README.md)

> **Every request fetches the same 10 KiB response, and nothing else is measured.**
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/README.md)

> thread counts hardcoded to 1   (`nbthread 1`, `--concurrency 1`, `worker_processes 1`, pingora `threads=1`).
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/docs/METHODOLOGY.md)

> one ramp: 200 → 40 000 req/s in 300 s (`smoke` excepted).
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/docs/RUNNING.md)

> pub const c1k: Profile = .{     .name = "c1k",     .connections = 1000,
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/bench/src/profile.zig)

> FROM rust:1.100-bookworm AS build
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/proxies/pingora/Dockerfile)

> pingora-proxy = { version = "0.9", features = ["openssl"] }
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/proxies/pingora/Cargo.toml)

> Strict round-robin over a fixed pool (an atomic counter, not //! pingora-load-balancing, to avoid health-check machinery no other proxy //! runs here).
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/proxies/pingora/src/main.rs)

> default = "standard-v3" # keep every role on ONE platform
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/cloud/variables.tf)

> image: nginx:1.31-alpine
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/compose.yaml)

> image: haproxy:3.4-alpine
>
> — [github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac…](https://github.com/zoxy-io/benchmark/blob/2da8670285bb200e496f78cdb8ea9a9ac7068457/compose.yaml)

> Linux is our tier 1 environment and main focus.
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/README.md)

</details>
