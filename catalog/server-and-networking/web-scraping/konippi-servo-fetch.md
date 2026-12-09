# servo-fetch (headless page fetcher and extractor on the Servo engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web crawling and scraping frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Single-binary JS-rendering page fetcher built on Servo; 2.4x to 2.8x faster than Node.js Playwright per fetch, but on par with chrome-headless-shell invoked directly.

| | |
|---|---|
| **Beats** | Playwright 1.59.1 driving Chromium from Node.js ('playwright:optimized'); chrome-headless-shell 148 invoked directly as the engine-level peer |
| **Claimed result** | vs Playwright: static-small ~231 ms vs ~645 ms, spa-light ~235 vs ~553 ms, spa-heavy ~331 vs ~798 ms, parallel N=8 ~307 vs ~664 ms; peak memory 64 MB vs 328 MB (static-small) and ~96 MB vs 350 MB (spa-heavy). Engine-to-engine vs chrome-headless-shell: ~239 vs ~265 ms, ~235 vs ~254 ms, ~272 vs ~284 ms; one spa-heavy run 330.7 ± 119.9 ms vs 314.4 ± 16.6 ms |
| **Workload** | Fetching and rendering three local fixture pages (static-small, spa-light, spa-heavy) served from 127.0.0.1 and dumping their content, one process per fetch |
| **Metric** | Wall-clock per fetch (hyperfine mean, warmup 3, min-runs 10) and peak RSS |
| **Hardware** | Apple M3 Pro (11P / 11L, 18 GiB) |
| **OS** | macOS 26.3 |
| **Toolchain** | cargo build --release (servo-fetch 0.7.1); rustc version not stated |
| **Measured** | 2026-05-06 |
| **Last commit** | 2026-11-25 |
| **Platforms** | macOS and Linux (benchmarks); CLI, Rust library, Python API and MCP server |
| **Install** | cargo install servo-fetch-cli (CLI), cargo add servo-fetch (library) or pip install servo-fetch |
| **Links** | [repository](https://github.com/konippi/servo-fetch) · [documentation](https://docs.rs/servo-fetch) · [benchmark](https://github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fbef9194548/benchmarks/README.md) |

## Verdict

The README's 2.4x to 2.8x wall-clock win over Playwright mostly measures Node.js and Playwright startup per fetch: invoked the same way, Chrome's chrome-headless-shell took ~265 ms against servo-fetch's ~239 ms on a static page and ~284 vs ~272 ms on a heavy SPA, and a full spa-heavy result file has chrome-headless-shell slightly ahead (314.4 vs 330.7 ms mean). The memory gap (64 vs 328 MB) is real but measured on macOS, where the authors say Chromium's process tree is not reliably captured.

**Why tier A:** Public hyperfine-based harness with local fixtures, pinned peer versions and machine spec (Apple M3 Pro, macOS 26.3); first-party and, by the authors' own caveat, biased toward cases servo-fetch handles well. The numbers are from servo-fetch 0.7.1, eight minor versions back.

## Use it when

- An AI agent or script fetches pages one process at a time and Playwright's startup and memory dominate
- You want readable-text extraction and screenshots from a single binary without a GPU or a Node.js toolchain

## Skip it when

- You already keep a warm Chromium (Playwright browser context or chrome-headless-shell): the engine itself was no faster
- Sites depend on Chromium-specific behaviour Servo does not yet implement

## How it is fast

One native binary embeds Servo (Stylo and SpiderMonkey) and its extractor, so a fetch pays no Node.js runtime, Playwright driver or separate Chromium process launch, and a smaller engine keeps peak memory at a fifth of Chromium's.

## What it costs

- Servo's web compatibility is narrower than Chromium's
- Windows is not supported by the benchmark harness

## Problems with the evidence

- Fixtures are local and loopback-only; real-network fetches add DNS, TLS and latency for every tool
- Playwright memory on macOS may miss detached Chromium helpers, per the authors
- Published results date from servo-fetch 0.7.1 (May 2026); the current release is 0.15.2

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Apple M3 Pro, versus Playwright (the typical AI-agent stack):  | Benchmark           | servo-fetch | playwright:optimized | | ------------------- | ----------: | -------------------: | | Time — static-small |     ~231 ms |              ~645 ms | | Time — spa-heavy    |     ~331 ms |              ~798 ms | | Memory (peak RSS)   |    51–64 MB |           300–328 MB |
>
> — [github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fb…](https://github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fbef9194548/README.md)

> Apple M3 Pro (11P / 11L, 18 GiB), macOS 26.3, servo-fetch 0.7.1, Chrome for Testing 148.0.7778.96, Playwright 1.59.1, Lightpanda nightly, on 2026-05-06.
>
> — [github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fb…](https://github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fbef9194548/benchmarks/README.md)

> | Benchmark           | servo-fetch | chrome-headless-shell | lightpanda | | ------------------- | ----------: | --------------------: | ---------: | | Time — static-small |     ~239 ms |               ~265 ms |    ~289 ms | | Time — spa-light    |     ~235 ms |               ~254 ms |    ~255 ms | | Time — spa-heavy    |     ~272 ms |               ~284 ms |    ~289 ms |
>
> — [github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fb…](https://github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fbef9194548/benchmarks/README.md)

> | Time — spa-light              |     ~235 ms |              ~553 ms | | Time — spa-heavy              |     ~331 ms |              ~798 ms | | Parallel N=8 (spa-light)      |     ~307 ms |              ~664 ms | | Memory — static-small (peak)  |       64 MB |              328 MB  | | Memory — spa-heavy (peak)     |      ~96 MB |              350 MB  |
>
> — [github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fb…](https://github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fbef9194548/benchmarks/README.md)

> node + playwright → chromium           # representative AI-agent stack
>
> — [github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fb…](https://github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fbef9194548/benchmarks/README.md)

> These numbers are produced by servo-fetch's author and are biased toward cases servo-fetch handles well.
>
> — [github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fb…](https://github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fbef9194548/benchmarks/README.md)

> | `servo-fetch` | 330.7 ± 119.9 | 255.7 | 613.5 | 1.05 ± 0.39 | | `chrome-headless-shell` | 314.4 ± 16.6 | 301.3 | 360.1 | 1.00 |
>
> — [github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fb…](https://github.com/konippi/servo-fetch/blob/f9530cbf5502a639b9a2abec810f3fbef9194548/benchmarks/results/published-time-spa-heavy.md)

</details>
