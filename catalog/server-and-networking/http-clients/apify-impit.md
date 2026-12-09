# impit for Node.js (browser-impersonating HTTP client in Rust, against got-scraping and undici)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP clients](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Apify's reqwest/rustls client that impersonates browser TLS and HTTP/2 fingerprints; faster than got-scraping, slower than plain undici.

| | |
|---|---|
| **Beats** | got-scraping (Apify's Node.js TLS impersonation client) for impersonation, and undici, Node.js's built-in HTTP client, without it |
| **Claimed result** | linux-x64, 2026-12-01, median of 11 runs of 2000 sequential requests to a local HTTP/2 server: impit 2162 req/s against got-scraping 1719, cycletls 397 and undici (no impersonation) 3702; that is 1.26x got-scraping but 0.58x undici (derived from page data) |
| **Workload** | 2000 sequential requests over one warm HTTP/2 connection to a local Node.js server returning 1 KiB JSON |
| **Metric** | requests per second (median of 11 runs) |
| **Hardware** | linux-x64 (CPU not stated) |
| **OS** | Linux |
| **Toolchain** | Latest published release of each client at run time; impit's Node.js package via napi-rs |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Rust crate, Node.js addon and Python wheels |
| **Install** | npm install impit |
| **Links** | [repository](https://github.com/apify/impit) · [documentation](https://www.npmjs.com/package/impit) · [benchmark](https://github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc985730/README.md) |

## Verdict

Apify's own comparison puts impit ahead of the impersonating clients it replaces (1.26x got-scraping), but at 0.58x of undici's request rate: a Rust client behind Node-API is slower per request than Node's pure-JavaScript client when no browser fingerprint is needed.

**Why tier C:** First-party benchmark with the harness in the repository and a date, but only 'linux-x64' for hardware and unpinned client versions (each run measures the latest release).

## Use it when

- You scrape sites that fingerprint TLS or HTTP/2 and need browser impersonation from Node.js
- You are on got-scraping or cycletls and want more requests per second and more browser profiles

## Skip it when

- You don't need impersonation: undici (fetch) did 1.7x the requests per second
- Install size matters: 10.8 MB against undici's 2.2 MB in the same table

## How it is fast

impit does HTTP and TLS in Rust on reqwest, rustls and tokio, with browser fingerprints applied at the TLS and HTTP/2 layers, rather than shaping Node's own TLS stack from JavaScript as got-scraping does or driving a Go subprocess as cycletls does. Each request still crosses Node-API and builds a response object on the way back, which on small sequential requests is plausibly why undici, running entirely in JavaScript, stays ahead.

## What it costs

- A native addon per platform and a larger install
- Impersonation profiles must be kept current as browsers change

## Problems with the evidence

- Sequential single-client requests to localhost isolate per-request overhead; concurrent or network-bound workloads may rank differently
- Client versions are not pinned, so the table changes as releases ship
- No CPU model is given

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> It is built on top of `reqwest`, `rustls` and `tokio` and supports HTTP/1.1, HTTP/2, and HTTP/3.
>
> — [github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc98573…](https://github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc985730/README.md)

> Median of 11 runs of 2000 sequential requests to a local HTTP/2 server, 1 KiB JSON responses over one warm connection.
>
> — [github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc98573…](https://github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc985730/README.md)

> | **`impit`** | 2162 | 10.8 MB | 21 | Rust | | [`got-scraping`](https://github.com/apify/got-scraping) | 1719 | 3.6 MB | 3 | Node.js TLS | | [`cycletls`](https://github.com/Danny-Dasilva/CycleTLS) | 397 | 133.0 MB | raw JA3 | Go subprocess | | `undici` (no impersonation) | 3702 | 2.2 MB | — | Node.js |
>
> — [github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc98573…](https://github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc985730/README.md)

> Measured by `benchmarks/` on linux-x64, 2026-12-01. Rerun it on your own hardware.
>
> — [github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc98573…](https://github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc985730/README.md)

> Nothing is pinned and no lockfile is committed, so every run measures the latest published release of each client, `impit` included.
>
> — [github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc98573…](https://github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc985730/benchmarks/README.md)

> Sequential single-client traffic isolates per-request client overhead, which is what differs between these libraries.
>
> — [github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc98573…](https://github.com/apify/impit/blob/2e39c2e1ef69f9ab7ad13ecf5e211380fc985730/benchmarks/README.md)

</details>
