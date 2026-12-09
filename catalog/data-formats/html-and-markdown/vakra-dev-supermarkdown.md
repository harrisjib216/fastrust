# supermarkdown (Rust HTML-to-Markdown converter on html5ever for Node.js, against Turndown and node-html-markdown)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust HTML-to-Markdown converter for Node.js: 4.9x faster than Turndown over 24 real web pages, and far ahead of node-html-markdown on large documents.

| | |
|---|---|
| **Beats** | Turndown 7.2 (the standard JavaScript HTML-to-Markdown converter), with node-html-markdown 2 also measured |
| **Claimed result** | Apple M5, Node v26.0.0, 24 real web pages (10.8MB), 100 iterations each: 159ms total against Turndown's 785ms (4.9x) and node-html-markdown's 33.6s; 67.8 MB/s against 13.8 MB/s; per fixture 2.5x (small-semver) to 8.2x (large-go-spec) over Turndown; Python re docs median 4.56ms against 26.25ms |
| **Workload** | Converting 24 downloaded documentation, Wikipedia and spec pages (9KB to 1.9MB) from HTML to Markdown with reused converter instances |
| **Metric** | median time per conversion, summed; throughput |
| **Hardware** | Apple M5 |
| **OS** | macOS |
| **Toolchain** | Node v26.0.0; turndown ^7.2.0, node-html-markdown ^2.0.0; supermarkdown via napi-rs on html5ever 0.27 and scraper 0.18 |
| **Measured** | 2026-09-12 |
| **Last commit** | 2026-09-12 |
| **Platforms** | Prebuilt napi-rs binaries for Windows, macOS and Linux (x64 and arm64); also a WebAssembly build, Rust crate and CLI |
| **Install** | npm install @vakra-dev/supermarkdown |
| **Links** | [repository](https://github.com/vakra-dev/supermarkdown) · [documentation](https://www.npmjs.com/package/@vakra-dev/supermarkdown) · [benchmark](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/bench/README.md) |

## Verdict

The ~5x claim matches the committed benchmark: 159ms against Turndown's 785ms over 24 real pages (4.9x), with every fixture between 2.5x and 8.2x faster. The commit that added the suite describes it as correcting earlier performance claims down to the verified ~5x.

**Why tier A:** Benchmark script, fixture URLs and methodology (10 warm-ups, 100 measured iterations, medians) are in the repository, with the machine and Node.js version stated. First-party.

## Use it when

- You convert many scraped web pages to Markdown (for LLM pipelines, crawlers) in Node.js with Turndown
- Your pages are large documentation pages, where node-html-markdown degrades badly

## Skip it when

- You rely on Turndown's plugin and custom rule API
- You run where native addons can't load and the WebAssembly build is too slow or too large

## How it is fast

HTML is parsed once with html5ever into a DOM and walked in a single pass in Rust, with list indices and selector matches precomputed, instead of Turndown's rule-by-rule processing over a JavaScript DOM; node-html-markdown's quadratic behaviour on large pages accounts for its much larger gap.

## What it costs

- A native addon per platform

## Problems with the evidence

- First-party benchmark on one Apple M5
- Output equivalence with Turndown is not measured, only speed

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> supermarkdown is **~5x faster** than Turndown and other JavaScript HTML-to-Markdown converters.
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/README.md)

> - **Accurate** - Handles malformed HTML gracefully via html5ever
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/README.md)

> Tested on Apple M5, Node v26.0.0, 24 real web pages totaling 10.8MB.
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/bench/README.md)

> | **TOTAL** | **10.8MB** | **159ms** | **785ms** | **33.6s** | **4.9x** | **210.9x** |
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/bench/README.md)

> | supermarkdown | 67.8 MB/s | | Turndown | 13.8 MB/s |
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/bench/README.md)

> | small-semver | 30.4KB | 0.447ms | 1.11ms | 0.888ms | 2.5x | 2.0x |
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/bench/README.md)

> | large-go-spec | 334KB | 6.20ms | 50.98ms | 296.5ms | 8.2x | 47.8x |
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/bench/README.md)

> | medium-python-re | 238KB | 4.56ms | 26.25ms | 47.99ms | 5.8x | 10.5x |
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/bench/README.md)

> - **Warmup**: 10 iterations discarded before measurement - **Iterations**: 100 measured iterations per fixture per converter
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/bench/README.md)

> - **node-html-markdown exhibits O(n^2) scaling** on large documents.
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/bench/README.md)

> "turndown": "^7.2.0"
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/bench/package.json)

> html5ever = "0.27"
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/Cargo.toml)

> license = "MIT"
>
> — [github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb6294…](https://github.com/vakra-dev/supermarkdown/blob/86bc62d0c1b3d400f753ceb62946e6921939efca/Cargo.toml)

</details>
