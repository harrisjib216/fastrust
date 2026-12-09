# adblock-rust (Brave's network ad-blocking engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Browser engine components](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Brave's Rust ad-block engine (ABP and uBlock syntax); 69x faster on average than the C++ engine it replaced in 2019, 5.7 μs per request with EasyList+EasyPrivacy.

| | |
|---|---|
| **Beats** | Brave's previous ad-block engine: C++ with a Bloom filter over request fragments, as shipped in Brave in mid-2019 |
| **Claimed result** | The new algorithm with an optimised rule set is 69x faster on average than the current (C++) engine; with EasyList + EasyPrivacy it spends 5.7 μs per request on average, and 4.6 μs through the browser-integrated API. |
| **Workload** | Classifying the 242,945 requests (top 500 sites, up to 3 pages each) from the Cliqz/Ghostery ad-blocker performance study against EasyList and EasyPrivacy (more than 55,000 network rules) |
| **Metric** | average matching time per request (μs) |
| **Hardware** | 2018 MacBook Pro, 2.6 GHz Intel Core i7, 32 GB RAM |
| **Toolchain** | adblock-rust 0.1.21, Criterion (rustc version not stated) |
| **Measured** | 2019-06-26 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Native or WASM; Rust crate, npm package (adblock-rs) and community Python bindings |
| **Install** | cargo add adblock |
| **Links** | [repository](https://github.com/brave/adblock-rust) · [documentation](https://docs.rs/adblock) · [benchmark](https://brave.com/blog/improved-ad-blocker-performance/) |

## Verdict

Brave measured the Rust rewrite at 69x lower average matching time than its C++ engine on 242,945 real requests with EasyList and EasyPrivacy (5.7 μs per request, 4.6 μs through the browser API) and then shipped it. The gain comes from a new token-bucketing algorithm rather than from the language.

**Why tier C:** First-party blog post with the hardware, dataset and library version (0.1.21) stated and Criterion benchmarks in the repository, but the old engine's absolute times appear only in a chart and no toolchain is given.

## Use it when

- You need ABP/uBlock-syntax network filtering in a browser, proxy, crawler or research tool
- You can hand the engine the request's hostname and party information from your own URL parsing, which saved another 20% in Brave

## Skip it when

- You call it per request from Node.js: the post found Node's native-call overhead large enough to put it in the same ballpark as Cliqz's JavaScript blocker
- You only need a handful of host rules, where a hash set of domains is simpler

## How it is fast

Each rule is reduced to hashed alphanumeric tokens and filed under its least common token; a request URL is tokenized the same way and only the rules in its tokens' buckets are checked, as in uBlock Origin and Ghostery. The old engine's Bloom filter only helped for the requests that should pass, and 39% of requests were blocked.

## What it costs

- Building the token index costs memory and start-up time; Brave later added serialization of the compiled engine
- Cosmetic filtering and resource replacement need browser integration beyond request matching

## Problems with the evidence

- 2019 measurements of version 0.1.21 against an engine that no longer exists; the old engine's absolute times are only in a chart
- The 69x combines a new algorithm with an optimised rule set, so it is not a C++-versus-Rust comparison
- First-party, one laptop

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Even though Brave’s ad-blocker was already implemented in heavily optimized C++ handling requests with sub-millisecond overhead, we found that we can further optimise it for a 69x average improvement.
>
> — [brave.com/blog/improved-ad-blocker-performance/](https://brave.com/blog/improved-ad-blocker-performance/)

> It used the Bloom Filter data structure that tracks fragments of requests that may match and quickly rule out any that are clean.
>
> — [brave.com/blog/improved-ad-blocker-performance/](https://brave.com/blog/improved-ad-blocker-performance/)

> The new algorithm with optimised set of rules is 69x faster on average than the current engine.
>
> — [brave.com/blog/improved-ad-blocker-performance/](https://brave.com/blog/improved-ad-blocker-performance/)

> For the popular filter list combination of EasyList and EasyPrivacy it achieves class-leading performance of spending only 5.7μs on average per request.
>
> — [brave.com/blog/improved-ad-blocker-performance/](https://brave.com/blog/improved-ad-blocker-performance/)

> cutting average request processing time down to 4.6μs.
>
> — [brave.com/blog/improved-ad-blocker-performance/](https://brave.com/blog/improved-ad-blocker-performance/)

> For performance measurements in this study we used a 2018 MacBook Pro laptop with 2.6 GHz Intel Core i7 CPU and 32GB RAM.
>
> — [brave.com/blog/improved-ad-blocker-performance/](https://brave.com/blog/improved-ad-blocker-performance/)

> All the benchmarks were performed on the adblock-rust library version 0.1.21
>
> — [brave.com/blog/improved-ad-blocker-performance/](https://brave.com/blog/improved-ad-blocker-performance/)

> including 242,945 requests across 500 popular websites
>
> — [brave.com/blog/improved-ad-blocker-performance/](https://brave.com/blog/improved-ad-blocker-performance/)

> Out of the 242,944 requests, 39% were blocked when using the popular combination of EasyList and EasyPrivacy.
>
> — [brave.com/blog/improved-ad-blocker-performance/](https://brave.com/blog/improved-ad-blocker-performance/)

</details>
