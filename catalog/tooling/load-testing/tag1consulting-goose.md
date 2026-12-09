# Goose (load testing framework)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [HTTP load testing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Locust-style load testing framework in Rust; in Tag1's own two-core test it sent 21,400 req/s against Locust's 8,400 and k6's 15,800.

| | |
|---|---|
| **Beats** | Locust 2.47.0 run with FastHttpUser and one worker process per core, with k6 2.3.0 in the same comparison |
| **Claimed result** | Goose Book, citing Tag1's latest release post: given the same two cores and 1,000 users over HTTPS, Goose 21,400 requests per second vs k6 15,800 vs Locust 8,400; Goose about 2.5x Locust and 1.35x k6 (derived from page data) |
| **Workload** | Per Tag1's November 2026 post: 1,000 users requesting one tiny page from a small Rust web server on another machine as fast as they could, over HTTPS with certificates checked, each tool limited to the same two cores. Locust used FastHttpUser with two worker processes; k6 used the constant-vus executor and discarded response bodies. Plain HTTP was also run but only the HTTPS figures were published. |
| **Metric** | throughput (requests per second from one generator), with CPU time and peak memory per tool |
| **Hardware** | Two cores of an arm64 machine in Tag1's Kubernetes cluster (per the Tag1 post); CPU model not stated |
| **Toolchain** | Goose 0.19.0, k6 2.3.0, Locust 2.47.0 (per the Tag1 post); Rust version not stated |
| **Measured** | 2026-11-05 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Wherever Tokio and reqwest build (Linux, macOS, Windows); Tag1's published runs are on Linux |
| **Install** | A load test is its own Rust binary: cargo add goose (and tokio), write scenarios and transactions, then cargo run --release -- --host ... --users ... |
| **Links** | [repository](https://github.com/tag1consulting/goose) · [documentation](https://docs.rs/goose) · [benchmark](https://www.tag1.com/blog/goose-0-19-watch-your-load-test-while-it-runs/) |

## Verdict

Goose does generate more load per core than Locust and k6, but the margin in Tag1's newest like-for-like test is far smaller than its earlier marketing: on the same two cores with 1,000 users over HTTPS, Goose 0.19 sent 21,400 requests per second against 8,400 for Locust and 15,800 for k6, about 2.5x and 1.35x (derived from page data). The older '10 - 20x faster than Locust' (2020) and 'at least 11x as much traffic per CPU core' (2021) figures compared Goose with a single-threaded Locust process. All numbers are Tag1's own, with no published harness and no independent replication.

**Why tier C:** First-party: Tag1 builds Goose and ran the comparison. The post names the versions, core count and client settings, but not the run length, the number of runs or the response size, and the scripts are not published.

## Use it when

- You want scripted, stateful user journeys (log in, read form tokens, post) at high request rates from few load-generator machines
- You are moving off Locust because a single generator box cannot produce enough load, and your team is comfortable writing tests in Rust

## Skip it when

- You only need to hammer one URL as fast as possible: wrk or oha need no compiled test program
- Your testers write Python or JavaScript and the generator is not the bottleneck; Locust or k6 scripts are quicker to write and change
- You need an independent measurement before buying the speed claim: none has been published

## How it is fast

Each simulated user is an async task on Tokio's multi-threaded runtime, so one process spreads thousands of users over every core; requests go through reqwest/hyper with rustls, and response bodies a test does not read are drained without decompression. Locust's Python workers are single-threaded, so it needs one worker process per core and pays interpreter overhead per request; k6 runs each virtual user's JavaScript in a goja VM.

## What it costs

- Load tests are Rust programs that must be compiled; edits mean a rebuild, and testers need Rust
- Smaller ecosystem of plugins, integrations and hosted services than k6 or Locust

## Problems with the evidence

- First-party benchmark from Tag1, who build and sell services around Goose; no harness, run count or run length published
- tag1.com refuses non-browser clients (HTTP 403), so the quotes here come from the Goose Book, which rounds the figures; the post itself gives 21,432, 15,838 and 8,415 requests per second, CPU per request (tool plus kernel) of 93, 126 and 238 µs, and peak memory of 198, 1,388 and 919 MiB for Goose, k6 and Locust
- Locust was given one worker process per core, which is the fair setup; Tag1's earlier claims ('10 - 20x faster than Locust' in May 2020 with Goose 0.5.8, and 'at least 11x as much traffic as Locust per-CPU-core' in February 2021) compared against a single Locust process or per core and measured network Mbit/s
- The target was one tiny page; Tag1 notes that kernel network processing (about 50 µs a request) is a large shared share of the cost, and the gap should widen when the load test does more work per request, which was not measured
- Two cores is a small generator; how the ratio changes at 8 or 32 cores was not published for k6 or Locust

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> given the same two cores and 1,000 users over HTTPS, Goose sent 21,400&nbsp;requests per&nbsp;second, against 15,800 for k6 and 8,400 for Locust.
>
> — [github.com/tag1consulting/goose/blob/43728d1bb78334876f64a8ead682b3…](https://github.com/tag1consulting/goose/blob/43728d1bb78334876f64a8ead682b362390bc1f0/src/docs/goose-book/src/index.md)

> Locust needs a process per core to do the same.
>
> — [github.com/tag1consulting/goose/blob/43728d1bb78334876f64a8ead682b3…](https://github.com/tag1consulting/goose/blob/43728d1bb78334876f64a8ead682b362390bc1f0/src/docs/goose-book/src/index.md)

> peak memory cut to a quarter or less, plus benchmarks against k6 and Locust.
>
> — [github.com/tag1consulting/goose/blob/43728d1bb78334876f64a8ead682b3…](https://github.com/tag1consulting/goose/blob/43728d1bb78334876f64a8ead682b362390bc1f0/src/docs/goose-book/src/index.md)

> given the same two cores and 1,000 users over HTTPS, Goose sent 21,400 requests per second, against 15,800 for k6 and 8,400 for Locust.
>
> — [goose.rs/](https://www.goose.rs/)

</details>
