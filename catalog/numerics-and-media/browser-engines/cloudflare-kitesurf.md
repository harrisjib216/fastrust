# Kitesurf (Cloudflare's Rust/WebAssembly browser engine for agents)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Browser engine components](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust compiled to WebAssembly (Blitz, Stylo, Boa, Linebender), with TypeScript Workers glue` · `Apache-2.0` · 🟢 active

> Cloudflare's agent browser built from Rust engine crates compiled to WebAssembly: 3-7x less CPU and memory than headless Chromium, but 1.7-1.8x slower per page.

| | |
|---|---|
| **Beats** | Headless Chromium from a warm pool in Cloudflare Browser Run |
| **Claimed result** | Medians of five Browser Run quick-action runs: CPU, screenshot 380 ms vs 1,173 ms (3.1× less); CPU, HTML extraction 229 ms vs 877 ms (3.8× less); memory, screenshot 57.8 MiB vs 271.0 MiB (4.7× less); memory, HTML extraction 39.4 MiB vs 273.7 MiB (7.0× less); wall time, screenshot 1,148 ms vs 637 ms (1.8× slower); wall time, HTML extraction 820 ms vs 472 ms (1.7× slower) |
| **Workload** | Browser Run quick actions (take a screenshot, extract HTML) on a 14-URL corpus, Kitesurf in Workers isolates vs Chromium from a warm pool |
| **Metric** | wall time, CPU time and memory per action |
| **Hardware** | Cloudflare's network (Workers isolates vs Browser Run containers) |
| **Toolchain** | Rust compiled to WebAssembly with wasm-bindgen (pinned nightly via Bazel) |
| **Measured** | 2026-08 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Cloudflare Workers (needs Dynamic Workers on the Workers Paid plan); local development with wrangler dev or Docker |
| **Install** | git clone https://github.com/cloudflare/kitesurf, pnpm install, pnpm run dev (or browser=kitesurf on Browser Run) |
| **Links** | [repository](https://github.com/cloudflare/kitesurf) · [documentation](https://developers.cloudflare.com/browser-run/) · [benchmark](https://blog.cloudflare.com/kitesurf/) |

## Verdict

On Cloudflare's 14-URL corpus Kitesurf used 3.1-3.8x less CPU and 4.7-7.0x less memory than warm headless Chromium, but took 1.7-1.8x longer per screenshot or HTML extraction. It is cheaper per session, not faster: Cloudflare itself says Chromium "wins the stopwatch", with most of the gap in rasterization and image encoding.

**Why tier C:** First-party launch post giving medians of five runs over a 14-URL corpus; the engine is open source, but the corpus, hardware and the Chromium version are not published.

## Use it when

- Running many concurrent agent browsing sessions where per-session memory and CPU drive cost more than latency does
- Screenshot or HTML extraction of mostly standards-conforming pages through a CDP client such as Puppeteer

## Skip it when

- Latency per page matters: warm Chromium was 1.7-1.8x faster
- You need full web compatibility; it is an experimental engine passing a subset of WPT
- Opening untrusted sites locally: the README warns workerd is not a hardened sandbox

## How it is fast

Instead of a full Chromium per session, Kitesurf runs a Rust engine (Blitz for HTML, DOM, layout and paint; Stylo for CSS; Boa for page JavaScript; Vello and Parley for rendering) compiled to WebAssembly inside V8 isolates on Workers, skipping the parts of a browser agents do not need. It saves memory and CPU per session; without a warm JIT or GPU rasterization it loses on latency.

## What it costs

- Slower wall time per action than a warm Chromium
- Requires Cloudflare's Dynamic Workers (Workers Paid plan) to run in production

## Problems with the evidence

- One first-party run set on a 14-URL corpus; the URLs, Chromium version and machine types are not given
- Chromium is measured from a warm pool, Kitesurf with a cold software renderer; the comparison is of deployment models as much as engines

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Below are the medians of five Browser Run quick-action runs across a 14-URL corpus comparing Chromium with Kitesurf
>
> — [blog.cloudflare.com/kitesurf/](https://blog.cloudflare.com/kitesurf/)

> Metric Kitesurf Chromium (warm pool) Kitesurf, relative CPU: screenshot 380 ms 1,173 ms 3.1× less CPU than Chromium CPU: HTML extraction 229 ms 877 ms 3.8× less than Chromium Memory: screenshot 57.8 MiB 271.0 MiB 4.7× less than Chromium Memory: HTML extraction 39.4 MiB 273.7 MiB 7.0× less than Chromium Wall time: screenshot 1,148 ms 637 ms 1.8× slower than Chromium Wall time: HTML extraction 820 m…
>
> — [blog.cloudflare.com/kitesurf/](https://blog.cloudflare.com/kitesurf/)

> Chromium wins the stopwatch because a JIT that has already seen this page always beats a cold software renderer
>
> — [blog.cloudflare.com/kitesurf/](https://blog.cloudflare.com/kitesurf/)

> Most of that gap comes from rasterization and JPEG/PNG encoding
>
> — [blog.cloudflare.com/kitesurf/](https://blog.cloudflare.com/kitesurf/)

> August 6, 2026
>
> — [blog.cloudflare.com/kitesurf/](https://blog.cloudflare.com/kitesurf/)

> For parsing the HTML and the CSS we use parts of Blitz , a modular rendering engine, and Stylo , Firefox's high-performance CSS parser, both written in Rust
>
> — [blog.cloudflare.com/kitesurf/](https://blog.cloudflare.com/kitesurf/)

> git clone https://github.com/cloudflare/kitesurf.git
>
> — [blog.cloudflare.com/kitesurf-open-source/](https://blog.cloudflare.com/kitesurf-open-source/)

> Kitesurf is an experimental browser engine that runs on Cloudflare Workers.
>
> — [github.com/cloudflare/kitesurf/blob/67cf825f89506139bdd632de1f6b79e…](https://github.com/cloudflare/kitesurf/blob/67cf825f89506139bdd632de1f6b79e11503430e/README.md)

> Kitesurf combines several open-source Rust projects:
>
> — [github.com/cloudflare/kitesurf/blob/67cf825f89506139bdd632de1f6b79e…](https://github.com/cloudflare/kitesurf/blob/67cf825f89506139bdd632de1f6b79e11503430e/README.md)

> Locally, Kitesurf runs page JavaScript in > `workerd`, which > [is not a hardened sandbox]
>
> — [github.com/cloudflare/kitesurf/blob/67cf825f89506139bdd632de1f6b79e…](https://github.com/cloudflare/kitesurf/blob/67cf825f89506139bdd632de1f6b79e11503430e/README.md)

</details>
