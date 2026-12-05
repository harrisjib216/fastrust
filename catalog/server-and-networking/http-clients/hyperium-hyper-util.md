# hyper-util (hyper's own client, used directly instead of reqwest)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP clients](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> hyper's connection-pooling client without reqwest's layers: 1.4-1.6x the throughput at thousands of concurrent h2c requests on one core, but level with reqwest on sequential requests.

| | |
|---|---|
| **Beats** | reqwest 0.13.1 (h2c, many concurrent requests, uptimepage 2026); reqwest 0.11.18 (sequential HTTP/1.1, zig-http-benchmarks 2023); reqwest in a load generator against a public site (rwrk 2025) |
| **Claimed result** | uptimepage, Apple M1 Pro, loopback h2c, one core: single request 47 µs and 22.8 K rps with reqwest vs 37 µs and 26.8 K rps with hyper-util (+17% rps); 100 concurrent 83 K vs 128 K rps (+54% rps); 1,000 concurrent 86 K vs 134 K rps (+56% rps); the author puts the gain at +44–56% throughput. zig-http-benchmarks, 1,000 sequential HTTP/1.1 requests: hyper 107.6 ± 1.3 ms vs reqwest 108.7 ± 2.2 ms, 1.01 ± 0.02 times faster. rwrk load generator: 5,835 to 6,048 req/sec (+3.6%) after replacing reqwest with hyper. Ratios: 1.18x, 1.54x and 1.56x for uptimepage, 1.04x for rwrk (derived from page data) |
| **Workload** | uptimepage: criterion benchmark of the service's execute_http_check function against an in-process axum mock returning a static "ok", HTTP/2 prior knowledge over loopback without TLS, server and client on one current_thread Tokio runtime, 1 to 50,000 concurrent calls via join_all. zig-http-benchmarks: one process sends 1,000 sequential HTTP/1.1 keep-alive GETs to 127.0.0.1, timed with hyperfine. rwrk: a wrk-style load generator with about 1,000 async workers against a public website. |
| **Metric** | throughput |
| **Hardware** | uptimepage: Apple M1 Pro, 10 cores, 16 GB (the reqwest run says only "M-class Mac"); zig-http-benchmarks: GitHub Actions ubuntu-latest runner; rwrk: 16-core Mac |
| **OS** | macOS (uptimepage, rwrk); Ubuntu (zig-http-benchmarks) |
| **Toolchain** | uptimepage: cargo bench with the release profile's opt-level 3, lto = "fat", codegen-units = 1, reqwest 0.13.1 vs hyper 1.9.0 / hyper-util 0.1.20; rustc version not stated. zig-http-benchmarks: hyper 0.14.27 client vs reqwest 0.11.18, release build with LTO. |
| **Measured** | 2026-05-14 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Any platform Tokio supports |
| **Install** | cargo add hyper hyper-util --features hyper-util/client-legacy,hyper-util/http1,hyper-util/http2,hyper-util/tokio (plus hyper-rustls or hyper-tls for HTTPS) |
| **Links** | [repository](https://github.com/hyperium/hyper-util) · [documentation](https://docs.rs/hyper-util) · [benchmark](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md) |

## Verdict

Going straight to hyper-util's client pays off only when the client's own CPU cost is the bottleneck: one service that swapped reqwest 0.13.1 for it measured 1.44x to 1.56x the throughput with thousands of concurrent HTTP/2 requests on one core, and 1.18x for single requests. On sequential HTTP/1.1 keep-alive requests the two finish within 1% of each other, inside the error bars, and a load generator hitting a real server saw 3.6%. Once a real network round trip is involved, reqwest's overhead stops mattering.

**Why tier B:** Independent of hyper's and reqwest's authors: a third-party service's published criterion results with its bench code, Cargo profile and CPU in the repository, plus the hyperfine benchmark already cited for ureq. No rustc version is stated, and the main result compares two commits of one application rather than a controlled A/B.

## Use it when

- A service makes very many small requests concurrently (health checkers, proxies, load generators, fan-out to internal services) and profiling shows client CPU, not the network, is the limit
- You already need control over the connector (custom DNS, connect/TLS timing, pool metrics) and would be bypassing reqwest's conveniences anyway

## Skip it when

- Requests go over a real network: one round trip costs far more than the 10 µs per request uptimepage saved
- You rely on reqwest's redirects, cookies, proxy handling, decompression, JSON or multipart helpers, which you would have to rebuild
- Sequential requests to one host: the measured difference is 1%, within error

## How it is fast

reqwest is built on the same client (its async Client wraps hyper_util::client::legacy::Client), so the HTTP/1 and HTTP/2 code is identical. What using hyper-util directly removes is reqwest's per-request work: the tower stack for redirects, timeouts, decompression, cookies and proxies, and URL handling. In uptimepage's profile the largest reqwest-specific cost was the redirect policy re-parsing each request's URI into a Url (7.5% of the client thread), which reqwest does even with redirects turned off.

## What it costs

- Much lower-level API: you build requests from http types, collect bodies yourself, and wire up TLS, timeouts, redirects and decompression
- The pooled client lives in hyper_util::client::legacy, a module name that signals the API may change

## Problems with the evidence

- The uptimepage comparison is before and after a migration in one application: the reqwest numbers were published on 2026-05-12 and the hyper-util numbers on 2026-05-14, and the migration also added a custom connector, so it is not a pure library swap
- The reqwest run's machine is described only as an "M-class Mac"; the hyper-util run names an M1 Pro. The page itself warns that the numbers are for regression detection on a laptop, not capacity planning
- Loopback, no TLS, a mock server returning a static string: this isolates client overhead and is the best case for removing it
- zig-http-benchmarks used hyper 0.14's built-in client and reqwest 0.11.18 in 2023, and includes process start-up in each run
- The rwrk figure is a single step in a hobby project's optimisation log, measured against a public website over the internet, and was dropped from later versions of the report
- reqwest 0.13.5 still parses the URL in its redirect policy on every request, so the main cost uptimepage found has not been removed upstream

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-05</summary>

> Criterion micro-benchmarks under `benches/`. Measure `execute_http_check` end-to-end through the same `hyper-util` client path the service uses in production.
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md)

> laptop (Apple M1 Pro, 10 cores, 16 GB)
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md)

> ## Single-core results (hyper-util, 2026-05-14)
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md)

> | `http_check_single/1c` | **37 µs** | 26.8 K rps | −21% latency · +17% rps |
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md)

> | `http_check_throughput/1c/c_100` | 778 µs | **128 K rps** | −35% latency · **+54% rps** |
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md)

> | `http_check_throughput/1c/c_1000` | 7.45 ms | **134 K rps** | −36% latency · **+56% rps** |
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md)

> The largest reqwest-specific cost — 7.5% on `url::parse` inside `reqwest::redirect::TowerRedirectPolicy` — disappeared with the hyper-util migration and explains a big chunk of the +44–56% throughput gain documented above.
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md)

> URL re-parsed per request even with `redirect::Policy::none()` — removed post-migration
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md)

> **Mock returns `&'static str`** — no JSON, no allocation, no body parsing. Isolates client-side cost.
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md)

> across commits — **not** for production capacity planning.
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/docs/benchmarks.md)

> Criterion micro-benchmarks under `benches/`. Measure `execute_http_check` end-to-end through the same `reqwest` client path the service uses in production.
>
> — [github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295d…](https://github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295dbc0af6267b2/docs/benchmarks.md)

> M-class Mac, loopback h2c, mock returns `200 ok`:
>
> — [github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295d…](https://github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295dbc0af6267b2/docs/benchmarks.md)

> | `http_check_single/1c` | **47 µs** | 22.8 K rps |
>
> — [github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295d…](https://github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295dbc0af6267b2/docs/benchmarks.md)

> | `http_check_throughput/1c/c_100` | 1.20 ms | 83 K rps |
>
> — [github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295d…](https://github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295dbc0af6267b2/docs/benchmarks.md)

> | `http_check_throughput/1c/c_1000` | 11.6 ms | 86 K rps |
>
> — [github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295d…](https://github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295dbc0af6267b2/docs/benchmarks.md)

> name = "reqwest" version = "0.13.1"
>
> — [github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295d…](https://github.com/uptimepage/uptimepage/blob/b96e5984b5a4d188d86d6cc39295dbc0af6267b2/Cargo.lock)

> name = "hyper-util" version = "0.1.20"
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/Cargo.lock)

> [profile.release] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d9…](https://github.com/uptimepage/uptimepage/blob/8ac0036943418f661eefa3c2da1d92aad7b10345/Cargo.toml)

> | `rust-hyper`          |  107.6 ± 1.3 |    104.4 |    114.8 |         1.00 |
>
> — [github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd7…](https://github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd747162fa0310e142/README.md)

> | `rust-reqwest`        |  108.7 ± 2.2 |    105.4 |    123.7 |  1.01 ± 0.02 |
>
> — [github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd7…](https://github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd747162fa0310e142/README.md)

> 1.01 ± 0.02 times faster than rust-reqwest
>
> — [github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd7…](https://github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd747162fa0310e142/README.md)

> The results are coming from a GitHub runner (`ubuntu-latest`)
>
> — [github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd7…](https://github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd747162fa0310e142/README.md)

> hyper = { version = "0.14.27", features = ["client", "http1", "runtime"] }
>
> — [github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd7…](https://github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd747162fa0310e142/rust-hyper/Cargo.toml)

> reqwest = { version = "0.11.18", default-features = false }
>
> — [github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd7…](https://github.com/orhun/zig-http-benchmarks/blob/65d56a5a2b611c07854467fd747162fa0310e142/rust-reqwest/Cargo.toml)

> **Solution**: Replace reqwest with hyper (low-level HTTP client) **Impact**: Performance increased from 5,835 to 6,048 req/sec (+3.6%)
>
> — [github.com/arch7tect/rwrk/blob/cea4882ba7d5e262dd8a62fa93ab52bec9ca…](https://github.com/arch7tect/rwrk/blob/cea4882ba7d5e262dd8a62fa93ab52bec9caf3c0/PERFORMANCE.md)

> - **Platform**: macOS (Darwin 24.6.0) - **CPU**: 16 cores - **Target**: https://exposeme.org/
>
> — [github.com/arch7tect/rwrk/blob/cea4882ba7d5e262dd8a62fa93ab52bec9ca…](https://github.com/arch7tect/rwrk/blob/cea4882ba7d5e262dd8a62fa93ab52bec9caf3c0/PERFORMANCE.md)

> type HyperClient = hyper_util::client::legacy::Client<Connector, super::Body>;
>
> — [github.com/seanmonstar/reqwest/blob/de55373434f07f42926599dbb5a8855…](https://github.com/seanmonstar/reqwest/blob/de55373434f07f42926599dbb5a88550d8e55112/src/async_impl/client.rs)

> fn on_request(&mut self, req: &mut http::Request<async_impl::body::Body>) {         if let Ok(next_url) = Url::parse(&req.uri().to_string()) {
>
> — [github.com/seanmonstar/reqwest/blob/de55373434f07f42926599dbb5a8855…](https://github.com/seanmonstar/reqwest/blob/de55373434f07f42926599dbb5a88550d8e55112/src/redirect.rs)

</details>
