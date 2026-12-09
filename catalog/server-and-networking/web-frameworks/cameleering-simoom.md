# simoom (embeddable HTTP/1.1, HTTP/2 and HTTP/3 server without external crates)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Dependency-free embeddable HTTP server that beat hyper on start-up, per-connection memory and CPU per request in a same-droplet campaign, with its losses published.

| | |
|---|---|
| **Beats** | hyper (and axum + rustls for HTTPS), alongside 19 other servers including nginx, actix-web, may-minihttp and H2O |
| **Claimed result** | Start-up to first answer 0.94 ms vs hyper 1.48 ms; memory per idle connection 573 vs 17,790 bytes; CPU per request at 50,000 req/s 23.6 vs 32.6 µs; status endpoint at 256 clients 137,889 vs 110,931 req/s; HTTPS API 134,004 vs axum + rustls 88,990 req/s |
| **Workload** | Benchmark campaign 4: status endpoint, JSON API, HTTPS, HTTP/2, HTTP/3, idle connections, traffic spikes, slow attackers and start-up, open-loop load |
| **Metric** | start-up time, memory per connection, CPU per request, requests/s with 99% within 1 ms |
| **Hardware** | DigitalOcean c-4 droplets (4 dedicated vCPUs, Xeon Platinum 8280) |
| **OS** | Ubuntu 24.04 |
| **Measured** | 2026-11-12 |
| **Last commit** | 2026-11-20 |
| **Platforms** | Linux (io_uring optional), macOS, Windows; Rust 1.89+ |
| **Install** | cargo add simoom |
| **Links** | [repository](https://github.com/Cameleering/simoom) · [documentation](https://docs.rs/simoom) · [benchmark](https://github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e01bfa09e/README.md) |

## Verdict

In a campaign where every server ran against simoom on the same DigitalOcean droplet in the same round, simoom started to its first answer in 0.94 ms against hyper's 1.48 ms, used 573 bytes per idle connection against hyper's 17,790, 23.6 against 32.6 µs of CPU per request, and served 137,889 against 110,931 req/s within a 1 ms p99 target. The README lists its losses: may-minihttp has more plain throughput, H2O leads HTTP/2 and HTTP/3, its full TLS + HTTP/3 build starts no faster than hyper, it was 10th of 19 under a traffic spike, and hyper used less memory at rest than simoom's full server.

**Why tier C:** First-party but unusually thorough: raw records, scripts and competitor programs are committed and the machines are named; no compiler version is given.

## Use it when

- Serverless functions or embedded devices where start-up time and idle memory count
- Embedding an HTTP or WebSocket endpoint in an app without pulling in tokio

## Skip it when

- You need hyper's maturity and ecosystem
- Maximum HTTP/2 or HTTP/3 throughput (H2O led)
- Workloads with traffic spikes, where simoom was 10th of 19

## How it is fast

A small event loop with its own HTTP/1.1, HTTP/2, HTTP/3, TLS 1.3 and QUIC implementations on std alone, an offload pool for slow handlers, and features compiled in only when used.

## What it costs

- Its own TLS and QUIC stacks instead of rustls/quinn
- Young project without production history

## Problems with the evidence

- First-party campaign; most per-server figures are one or three rounds
- Version 0.2.0; the repository carries AI-agent instruction files
- Full TLS + HTTP/3 build starts no faster than hyper and uses more memory at rest

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | Start-up to the first answer, default build (HTTP/1.1, HTTP/2, WebSocket) | **0.94 ms**, 1st of 21 | hyper 1.48 ms; the median of the 20 others 6.4x slower |
>
> — [github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e…](https://github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e01bfa09e/README.md)

> | Start-up, full server with TLS 1.3 and HTTP/3 | 1.49 ms | hyper 1.48 ms (level) |
>
> — [github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e…](https://github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e01bfa09e/README.md)

> | Memory per idle connection, 10,000 open | **573 bytes**, 2nd of 19 | nginx 538 bytes (6% less); hyper 17,790 bytes |
>
> — [github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e…](https://github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e01bfa09e/README.md)

> | CPU time per request at 50,000 requests per second | **23.6 µs**, 1st of 19 | hyper 32.6 µs |
>
> — [github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e…](https://github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e01bfa09e/README.md)

> | Status endpoint, 256 clients, requests per second with 99% within 1 ms | 137,889, 2nd of 19 | may-minihttp 6% more; hyper 110,931 |
>
> — [github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e…](https://github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e01bfa09e/README.md)

> | HTTPS API, 256 clients, requests per second with 99% within 1 ms | **134,004**, 1st of 8 | axum + rustls 88,990; simoom also 30% ahead of H2O |
>
> — [github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e…](https://github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e01bfa09e/README.md)

> - **Machines:** DigitalOcean `c-4` droplets: 4 dedicated vCPUs, Xeon Platinum 8280, Bangalore, Ubuntu 24.04
>
> — [github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e…](https://github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e01bfa09e/README.md)

> axum, xitca-web and Cameleer's old server used less memory at rest than simoom's full server
>
> — [github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e…](https://github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e01bfa09e/README.md)

> At 195,000 requests per second offered, simoom was 10th of 19 on answers within 1 ms
>
> — [github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e…](https://github.com/Cameleering/simoom/blob/fc1cd2c4e83848f72d137a6a35cb262e01bfa09e/README.md)

</details>
