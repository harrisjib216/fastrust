# rws (rust-web-server: static files, reverse proxy, automatic HTTPS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Single-binary Rust web server and reverse proxy that served 2.6x to 5.2x Caddy's requests per second in its own CI benchmark, roughly matching nginx.

| | |
|---|---|
| **Beats** | Caddy 2.11 (and nginx with open_file_cache) serving the same files and proxy routes |
| **Claimed result** | Requests/s (p99), rws vs Caddy 2.11 vs nginx: static 1 KiB 96,670 (1.7 ms) vs 18,592 (13.5 ms) vs 81,161 (3.1 ms); static 1 MiB 9,511 vs 2,398 vs 9,767; reverse proxy 1 KiB 34,260 vs 13,402 vs 33,942; HTTP/2 1 KiB 66,141 vs 13,604 vs 51,416; 1 MiB over HTTPS 1,602 vs 1,460 vs 1,311. README: "2.6–5.2× faster than Caddy (1.1× for large files over HTTPS)" |
| **Workload** | oha load test against a static file (1 KiB and 1 MiB), a 1 KiB reverse-proxied response, HTTP/2 and HTTPS, 64 keep-alive connections, 20 s per scenario, no compression, access logs off |
| **Metric** | throughput (requests/s) and p99 latency |
| **Hardware** | 4-CPU GitHub Actions runner (AMD EPYC), load generator on the same machine |
| **OS** | Linux (GitHub Actions) |
| **Toolchain** | Release build with the mimalloc allocator (rustc version not stated; MSRV 1.99) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux, macOS, Windows (prebuilt binaries and a Docker image) |
| **Install** | cargo install rust-web-server (binary rws) |
| **Links** | [repository](https://github.com/bohdaq/rust-web-server) · [documentation](https://docs.rs/rust-web-server) · [benchmark](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md) |

## Verdict

In the October 2026 run, rws served 2.6x to 5.2x the requests per second of Caddy 2.11 on plain and HTTP/2 traffic with much lower p99, narrowing to 1.1x for 1 MiB files over HTTPS, as claimed. Against nginx, the faster default, it is roughly on par: ahead on small files and HTTP/2, 3% behind on large plain files.

**Why tier C:** First-party, but the benchmark script is public and the setup is stated (4-CPU GitHub Actions runner, oha with 64 keep-alive connections, 20 s per scenario, release build with mimalloc); no rustc version is given and the load generator shares the machine.

## Use it when

- You want a Caddy-style single binary (automatic HTTPS, static files, reverse proxy) with lower CPU per request
- You want the same server usable as a Rust library

## Skip it when

- You need Caddy's plugin ecosystem or nginx's module ecosystem and long production track record
- Peak memory matters: it used 34-66 MiB against nginx's 23-42 MiB

## How it is fast

Its own HTTP/1.1 and HTTP/2 implementations (no hyper/Tower), rustls for TLS and mimalloc in release builds; the README credits lower CPU per request (16.9 µs per 1 KiB static request against 154 µs for Caddy).

## What it costs

- A much younger codebase with its own HTTP stack rather than battle-tested hyper or nginx
- Higher memory than nginx with mimalloc

## Problems with the evidence

- First-party benchmark on shared CI runners, which the README itself calls noisy; the load generator runs on the same 4 CPUs
- The Caddy numbers (18,592 requests/s for a 1 KiB file) are low enough that Caddy tuning, such as GOMAXPROCS on a shared runner, may matter; no independent replication
- Against nginx the gap is small and reverses on large plain files and on Intel runners, per the README

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Requests per second (p99 latency), on one 4-CPU GitHub Actions runner with the load generator on the same machine: `oha`, 64 keep-alive connections, 20 s per scenario, no compression, access logs off; nginx with `open_file_cache`.
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> | Static file, 1 KiB | **96,670** (**1.7 ms**) | 18,592 (13.5 ms) | 81,161 (3.1 ms) |
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> | Static file, 1 MiB | 9,511 (**14.0 ms**) | 2,398 (124 ms) | **9,767** (14.1 ms) |
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> | Reverse proxy, 1 KiB | **34,260** (**3.9 ms**) | 13,402 (14.2 ms) | 33,942 (4.5 ms) |
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> | HTTP/2, 1 KiB | **66,141** (**2.4 ms**) | 13,604 (14.2 ms) | 51,416 (4.5 ms) |
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> | 1 MiB over HTTPS | **1,602** (**49 ms**) | 1,460 (108 ms) | 1,311 (101 ms) |
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> | Scenario | rws | Caddy 2.11 | nginx |
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> `rws` is 2.6–5.2× faster than Caddy (1.1× for large files over HTTPS) and has the lowest p99 of the three in every scenario.
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> | CPU per request (1 KiB / 1 MiB / proxy / HTTP/2 / 1 MiB HTTPS) | **16.9** / **210** / **44.6** / **27.4** / **924** µs | 154 / 1,195 / 191 / 216 / 1,484 µs |
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> | Peak memory | 34–66 MiB | 66–109 MiB | **23–42 MiB** |
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> Shared CI runners are noisy, so compare servers within a run, not across runs.
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/README.md)

> "$CADDY" run --config "$WORK/Caddyfile" --adapter caddyfile
>
> — [github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1…](https://github.com/bohdaq/rust-web-server/blob/d9a6f7bb257da091b4ecfe26aff1e17637eb9488/bench/run.sh)

</details>
