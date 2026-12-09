# Rivet Guard (gateway, against Traefik)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rivet's Rust gateway that replaced Traefik; its 2,000x is how fast new routes go live, gained by lazy lookups instead of config polling.

| | |
|---|---|
| **Beats** | Traefik configured through its HTTP provider (500 ms poll interval) |
| **Claimed result** | Worst-case routing latency 1 millisecond vs a 2 second wait for Traefik to propagate routes (2,000x); route lookups take 0.1-1 ms |
| **Workload** | Time from provisioning a new actor or container until requests can be routed to it |
| **Metric** | route propagation latency |
| **Measured** | 2025-06-02 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Part of the Rivet engine (Linux servers) |
| **Install** | Not published separately (rivet-guard-core has publish = false); runs as part of a Rivet deployment |
| **Links** | [repository](https://github.com/rivet-gg/rivet) · [benchmark](https://rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our-traefik-gateway-in-rust/) |

## Verdict

The 2,000x is route propagation delay, not proxy speed: Traefik took 1-2 seconds to pick up polled routes, so Rivet waited a fixed 2 seconds, while Rivet Guard looks each route up lazily in FoundationDB on the first request, at 0.1-1 ms. The gain comes from replacing polling with an on-demand lookup, which a gateway in any language could do; the post gives no request throughput or proxy latency comparison with Traefik. Guard is an internal, unpublished crate of the Rivet platform.

**Why tier C:** First-party engineering post with production-derived figures; no benchmark method, hardware or load numbers.

## Use it when

- You run Rivet and want to know why new actors are routable immediately

## Skip it when

- You need a general-purpose reverse proxy: Guard is an unpublished internal component
- You expect higher proxy throughput than Traefik: none was measured

## How it is fast

A user-supplied routing function resolves each route on first request with a single FoundationDB key read and caches it, instead of Traefik polling a multi-megabyte JSON route table every 500 ms.

## What it costs

- Routing depends on a FoundationDB lookup on the first request per route

## Problems with the evidence

- Architecture change (polling to lazy lookup), not a like-for-like proxy benchmark
- The 2 second figure is a fixed wait Rivet added, against Traefik's observed 1-2 s

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> 2,000x faster route propagation by rewriting our Traefik gateway in Rust
>
> — [rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our…](https://rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our-traefik-gateway-in-rust/)

> Route lookups are a single key get operation, which takes between 0.1-1 ms. That means that our worst-case routing latency is 1 millisecond
>
> — [rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our…](https://rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our-traefik-gateway-in-rust/)

> which is 2,000x faster than our previous 2 second latency.
>
> — [rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our…](https://rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our-traefik-gateway-in-rust/)

> Despite being configured as such, Traefik does not expose routes within 500 ms in practice. Instead, we found it reliably taking between 1-2 seconds. Therefore, we had to add an artificial timeout of 2 seconds
>
> — [rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our…](https://rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our-traefik-gateway-in-rust/)

> June 2, 2025
>
> — [rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our…](https://rivet.dev/blog/2025-06-02-faster-route-propagation-by-rewriting-our-traefik-gateway-in-rust/)

> name = "rivet-guard-core" publish = false
>
> — [github.com/rivet-gg/rivet/blob/b5cd937ba9a45b0773345ccb88cb1865d687…](https://github.com/rivet-gg/rivet/blob/b5cd937ba9a45b0773345ccb88cb1865d6878c19/engine/packages/guard-core/Cargo.toml)

</details>
