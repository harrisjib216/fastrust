# Condure (Pushpin's connection manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Rust connection manager that replaced Mongrel2 in Pushpin and cut production CPU use by a reported 90%; now archived and merged into Pushpin.

| | |
|---|---|
| **Beats** | Mongrel2, the C server Pushpin used as its connection manager before Condure |
| **Claimed result** | 90% reduction in CPU usage compared to Mongrel2 on Fanout's production systems; 1 million client connections to a single instance; ~16k HTTP requests/second with a single ZeroMQ handler |
| **Workload** | Pushpin's HTTP and WebSocket connection handling on Fanout Cloud production traffic |
| **Metric** | CPU usage |
| **Measured** | 2020-08 |
| **Last commit** | 2025-01-07 |
| **Platforms** | Builds wherever mio and ZeroMQ do; run on Linux in Fanout's production |
| **Install** | Use Pushpin, which now ships it as pushpin-connmgr (the standalone crate is cargo install condure) |
| **Links** | [repository](https://github.com/fanout/condure) · [documentation](https://docs.rs/condure) · [benchmark](https://blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-rust/) |

## Verdict

Fanout reported a 90% reduction in CPU usage against Mongrel2 on its production systems, 1 million client connections on one instance and about 16k HTTP requests/second through one ZeroMQ handler, but the detailed benchmarks it promised were never published in the post or the README. The comparison is against Mongrel2, not a mainstream proxy, and Condure is now archived: its code continues inside Pushpin as pushpin-connmgr.

**Why tier C:** First-party production observation; no workload, hardware or measurement method published.

## Use it when

- You run Pushpin, where it is now the built-in connection manager
- You need to hold very many HTTP or WebSocket connections and hand them to other processes over ZeroMQ

## Skip it when

- You want a general reverse proxy or load balancer; it has no routing and isn't meant as a shared server
- You need the standalone project: it is archived

## How it is fast

Multiple worker threads each run their own mio poll loop (Mongrel2 is single-threaded), with no async runtime. Protocol parsing and generation are allocation-free, connection memory is preallocated at startup and managed in fixed-size arenas, and it uses ring buffers, vectored I/O, hierarchical timing wheels and slabs.

## What it costs

- Applications must speak ZHTTP over ZeroMQ
- HTTP/1 and WebSockets only; no HTTP/2 or HTTP/3

## Problems with the evidence

- No published benchmark behind the 90% figure; the post promised one later
- The baseline, Mongrel2, was already little used by 2020

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> We were able to establish 1 million client connections to a single instance.
>
> — [blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-…](https://blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-rust/)

> We load tested ~16k HTTP requests/second using a single ZeroMQ handler.
>
> — [blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-…](https://blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-rust/)

> We are seeing a 90% reduction in CPU usage compared to Mongrel2 on our production systems.
>
> — [blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-…](https://blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-rust/)

> We’ll publish more detailed benchmarks in the future
>
> — [blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-…](https://blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-rust/)

> Minimal heap allocations. Currently, the only runtime allocations are for ZeroMQ message I/O.
>
> — [blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-…](https://blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-rust/)

> As of Pushpin 1.30.0, Condure can be optionally enabled, however Mongrel2 is still the default.
>
> — [blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-…](https://blog.fanout.io/2020/08/11/rewriting-pushpins-connection-manager-in-rust/)

> **UPDATE**: This project has been merged into [Pushpin](https://github.com/fastly/pushpin) and the repository has been archived. The `pushpin-connmgr` program can be used as a drop-in substitute.
>
> — [github.com/fanout/condure/blob/d70f63b6ed4b60e85fcbf4284a0eab964c94…](https://github.com/fanout/condure/blob/d70f63b6ed4b60e85fcbf4284a0eab964c94df38/README.md)

> Over 1M concurrent connections have been tested on a single instance using just 2 workers (4 threads total).
>
> — [github.com/fanout/condure/blob/d70f63b6ed4b60e85fcbf4284a0eab964c94…](https://github.com/fanout/condure/blob/d70f63b6ed4b60e85fcbf4284a0eab964c94df38/README.md)

</details>
