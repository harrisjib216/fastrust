# rpxy (HTTP reverse proxy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Rust HTTP reverse proxy whose "30-60% faster than NGINX" claim was withdrawn by its author in 2026 as an artifact of Docker Desktop on macOS.

| | |
|---|---|
| **Beats** | NGINX (the nginx:alpine Docker image) as a plain HTTP/1.1 reverse proxy, with Caddy 2 and a locally built Sozu in the same runs |
| **Claimed result** | Former README: "30% ~ 60% or more faster than NGINX". Withdrawn May 2025 results, rewrk -c 512 -t 4 -d 15s: Mac mini M4 Pro (arm64), rpxy 73866.03 req/s vs nginx 43666.56 (with "512 Errors: connection closed") vs Caddy 5798.35; Intel iMac (amd64), rpxy 32445.33 vs nginx 21236.67 vs Caddy 6792.16, and with wrk rpxy 33267.61 vs nginx 22014.96 vs Sozu 14699.17 vs Caddy 4505.12. That is rpxy 1.69x nginx on arm64 and 1.53x and 1.51x on amd64 (derived from page data) |
| **Workload** | Plain HTTP/1.1 reverse proxying to one nginx backend container serving its default page, each proxy in its own container under Docker Desktop, driven from the macOS host with rewrk (512 connections, 4 threads, 15 s) and, on amd64, also wrk because Sozu rejected rewrk's requests. Access logging off in the proxies. |
| **Metric** | throughput |
| **Hardware** | Mac mini (2024, M4 Pro, 64GB RAM) for arm64; iMac 27-inch (2020, 10-core Intel Core i9, 128GB RAM) for amd64 |
| **OS** | macOS host running the proxies in Docker Desktop 4.41.2's Linux VM |
| **Toolchain** | rpxy commit e259e0b5 from the jqtype/rpxy image; nginx:alpine and caddy:2 official images; ReWrk 0.3.2, Wrk 0.4.2 |
| **Measured** | 2025-05-20 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Builds on Linux, macOS and some other Unix-like systems; on Windows only through the Docker image (amd64 and arm64 images) |
| **Install** | Docker image jqtype/rpxy or ghcr.io/junkurihara/rust-rpxy, release binaries, or build from source (not on crates.io) |
| **Links** | [repository](https://github.com/junkurihara/rust-rpxy) · [documentation](https://rpxy.io) · [benchmark](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md) |

## Verdict

rpxy's README used to say it was "30% ~ 60% or more faster than NGINX", based on runs under Docker Desktop on two Macs where rpxy served 1.69x and 1.53x NGINX's requests per second (derived from page data). In June 2026 the author removed the numbers and the claim, writing that they were not reliable: the runs measured Docker Desktop's VM networking and the load generator more than the proxies, and NGINX was failing with connection errors. No replacement measurements have been published.

**Why tier C:** First-party numbers, with the harness, configs, proxy images and Mac hardware published, but run inside Docker Desktop's Linux VM on macOS, single 15-second runs, and now withdrawn by the author as unreliable.

## Use it when

- You want a small Rust reverse proxy with automatic ACME certificates, HTTP/3, SNI/Host consistency checks and mTLS to clients, configured by one TOML file

## Skip it when

- You are choosing it for speed over NGINX: the only numbers were withdrawn by the author and nothing has replaced them
- You need a long-stable configuration surface: the README still calls the project work in progress, and 0.14 removed deprecated options

## How it is fast

rpxy is a hyper and Tokio reverse proxy with rustls (and optional s2n-quic or quinn for HTTP/3), pooled keep-alive connections to upstreams, and a small TOML configuration. No mechanism for beating NGINX is documented, and the published comparison gave NGINX an upstream block without keepalive, so NGINX opened a new backend connection per request while rpxy reused them.

## What it costs

- Not published to crates.io; install from images or release binaries
- Far smaller ecosystem and operational track record than NGINX, HAProxy or Caddy

## Problems with the evidence

- The author removed the figures on 2026-06-13 because the runs were in Docker Desktop's VM on macOS, the load generator could be client- or network-bound, and NGINX was showing connection errors
- The withdrawn nginx config proxies to an upstream with no keepalive directive, so NGINX connected to the backend afresh for every request; its 512 connection-closed errors point to a connection limit, not proxy speed
- Single 15-second runs with no repeats, and Caddy timing out in the wrk run, mean the ranking was noise-sensitive even before the withdrawal
- The Cargo.toml description still calls rpxy "ultrafast"

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> Furthermore, it *significantly outperforms* NGINX and Caddy, e.g., *30% ~ 60% or more faster than NGINX*, in very simple HTTP reverse-proxy scenarios (See `bench` directory).
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/README.md)

> rewrk -c 512 -t 4 -d 15s -h http://localhost:8080 --pct
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> - Mac mini (2024, M4 Pro, 64GB RAM)
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> - iMac '27 (2020, 10-Core Intel Core i9, 128GB RAM)
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> - Docker Desktop 4.41.2 (191736) - ReWrk 0.3.2
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> - `rpxy` commit id: `e259e0b58897258d98fdb7504a1cbcbd7c5b37db`
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Total: 1107885 Req/Sec: 73866.03
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Total: 654978  Req/Sec: 43666.56
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> 512 Errors: connection closed
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Total:  86963  Req/Sec: 5798.35
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Total: 486635  Req/Sec: 32445.33
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Total: 318516  Req/Sec: 21236.67
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Total: 101893  Req/Sec: 6792.16
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Requests/sec:  33267.61
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Requests/sec:  22014.96
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Requests/sec:   4505.12
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Requests/sec:  14699.17
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> Done at May 20, 2025
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/README.md)

> upstream backend {         ## Can be connected with "bench-nw" network         # backend-nginx         server 192.168.100.100:80; }
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/nginx.conf)

> image: nginx:alpine
>
> — [github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d5704…](https://github.com/junkurihara/rust-rpxy/blob/878fd1e96853faffa7825865d570453bfc930ac3/bench/docker-compose.yml)

> **The benchmark numbers previously published here have been removed because they are not reliable.**
>
> — [github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e5…](https://github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e54a34813ba26/bench/README.md)

> In short, those figures measured the environment, not the proxies.
>
> — [github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e5…](https://github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e54a34813ba26/bench/README.md)

> In those runs the **nginx side showed connection errors / degraded behavior**
>
> — [github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e5…](https://github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e54a34813ba26/bench/README.md)

> so we make no performance-ranking claim here
>
> — [github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e5…](https://github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e54a34813ba26/README.md)

> description = "`rpxy`: a simple and ultrafast http reverse proxy"
>
> — [github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e5…](https://github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e54a34813ba26/rpxy-bin/Cargo.toml)

> We do not have an installation option via [`crates.io`](https://crates.io/), i.e., `cargo install`, at this point
>
> — [github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e5…](https://github.com/junkurihara/rust-rpxy/blob/b304c5c37dac21035c0d56e1fd5e54a34813ba26/README.md)

</details>
