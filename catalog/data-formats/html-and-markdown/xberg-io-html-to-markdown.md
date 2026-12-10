# html-to-markdown-rs (Kreuzberg/Xberg HTML to Markdown converter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (bindings for Python, Node, Ruby, PHP, Go, Java, C# and others)` · `MIT` · 🟢 active

> Rust rewrite of a markdownify-derived Python converter; much faster than its Python v1 and than Turndown, but several times slower than mdream in mdream's benchmark.

| | |
|---|---|
| **Beats** | The project's own v1, a pure-Python fork of markdownify on BeautifulSoup/lxml; Turndown 7.2.2 (JavaScript, GFM plugin) in mdream's independent benchmark |
| **Claimed result** | v2.0.0 (2025-10-03) vs v1 on an Apple M4: Lists (Timeline) 129KB 0.62ms, 208 MB/s, 83x; Tables (Countries) 360KB 2.02ms, 178 MB/s, 71x; Mixed (Python wiki) 656KB 4.56ms, 144 MB/s, 58x; v1 at 2.5 MB/s throughout; summarized as 60-80x. Current README: 19–116 MB/s. 3.6.0 on Apple Silicon: medium_python.html 1.24 MB in 62.58 ms (19.0 MB/s), nuxt-example.html 3.6 KB in 0.029 ms (116.1 MB/s). mdream's benchmark, Node bindings of html-to-markdown 2.20.0: 166 KB 3.94ms, 420 KB 7.48ms, 1.8 MB 82.9ms, against Turndown 11.26ms, 13.63ms and 264.3ms and mdream's Rust engine 0.52ms, 0.76ms and 7.14ms. Against Turndown that is 2.9x, 1.8x and 3.2x faster; against v1's 2.5 MB/s the current 19-116 MB/s is 7.6x to 46x (derived from page data). |
| **Workload** | Converting real-world HTML pages (Wikipedia articles, a GitHub page, docs sites) of 3.6 KB to 1.8 MB to Markdown, in process |
| **Metric** | throughput |
| **Hardware** | Apple M4 (2.0 table); Apple Silicon (3.6.0 table); mdream's machine not stated |
| **OS** | macOS |
| **Toolchain** | cargo build --release (rustc version not stated); mdream's benchmark ran Node.js with @kreuzberg/html-to-markdown-node 2.20.0 |
| **Measured** | 2025-10 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target, plus WebAssembly and the language bindings |
| **Install** | cargo add html-to-markdown-rs (pip install html-to-markdown for Python) |
| **Links** | [repository](https://github.com/xberg-io/html-to-markdown) · [documentation](https://docs.rs/html-to-markdown-rs) · [benchmark](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/changelog-archive-5.md) |

## Verdict

The 60-80x headline compares the 2.0 Rust engine with the project's own Python v1, whose throughput is given as one flat 2.5 MB/s on every document. The current README claims 19-116 MB/s, and the 3.6.0 changelog measured 19.0 MB/s on a 1.24 MB Wikipedia page, so the gap over v1 is now nearer 8x to 46x (derived from page data). In mdream's benchmark through Node bindings, version 2.20.0 was 1.8x to 3.2x faster than Turndown but 7.6x to 11.6x slower than mdream's Rust engine.

**Why tier C:** The headline is first-party, on Apple Silicon with fixtures and a harness in the repository, but with no stated v1 measurement method. The only outside numbers come from mdream, a competitor, run through Node N-API bindings on unstated hardware.

## Use it when

- You are on Python markdownify or html-to-markdown v1 and want the same kind of conversion much faster, from Python or another language binding
- You need its extras, such as metadata extraction, GFM tables, Djot output or a visitor API, with fast conversion

## Skip it when

- Raw conversion speed is the priority: mdream's Rust engine was 7.6x to 11.6x faster in mdream's benchmark
- Byte-exact output stability matters across upgrades: the changelog records releases that changed rendered output for many fixtures

## How it is fast

Version 2 replaced the Python/BeautifulSoup implementation with a Rust core. Since 3.6 it dispatches in tiers: a classifier sends most inputs through a single-pass byte scanner, falls back to a DOM walk, and uses html5ever only to repair malformed HTML, with the output kept byte-identical across tiers.

## What it costs

- A large multi-language project with frequent breaking releases (2.x, 3.x and 4.x within about a year)

## Problems with the evidence

- v1 is given a single 2.5 MB/s throughput for all three documents, so the 58x to 83x figures look derived from one estimate rather than measured per document
- Throughput in later changelogs (19 to 116 MB/s on different fixtures) is well below the 144 to 208 MB/s claimed for 2.0; fixtures differ, so the two tables are not directly comparable
- The independent numbers are from a competitor's harness, through Node bindings, on version 2.20.0 rather than the current 4.x
- No comparison with the Rust htmd or html2md crates is published by the project
- In a benchmark by the competing pagesift project (release run of 2026-10-23, Intel Core i7-10700, 8,854 random real web pages), html-to-markdown-rs 3.18.6 had a median of 8.05 ms per page and a p95 of 48.90 ms, against 4.73 ms for the Rust converter htmd 0.5.6, 1.51 ms for pagesift itself and 149.44 ms for Python's MarkItDown 0.1.8 (about 19x slower than html-to-markdown-rs, derived from page data); the same table notes 126 pages with empty output from html-to-markdown-rs, and it does not compare against the project's own Python v1.

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-10</summary>

> ## [2.0.0] - 2025-10-03
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/changelog-archive-5.md)

> Real-world performance improvements over v1 (Apple M4):  | Document Type       | Size  | V2 Latency | V2 Throughput | Speedup vs V1 (2.5 MB/s) | | ------------------- | ----- | ---------- | ------------- | ------------------------ | | Lists (Timeline)    | 129KB | 0.62ms     | 208 MB/s      | **83x**                  | | Tables (Countries)  | 360KB | 2.02ms     | 178 MB/s      | **71x**           …
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/changelog-archive-5.md)

> | **HTML Parser**  | BeautifulSoup4 / lxml      | html5ever (Rust)         |
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/changelog-archive-5.md)

> html-to-markdown began as a Python library — a fork of [markdownify](https://github.com/matthewwithanm/python-markdownify) — focused on converting HTML to Markdown.
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/docs-site/src/content/docs/migration.mdx)

> | **Fast** | 19–116 MB/s on the Wikipedia/mdream corpus; per-group regression thresholds enforced on every PR |
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/README.md)

> Measured throughput on the harness corpus (29 fixtures,   6.4 MB total; Apple Silicon, `cargo build --release`):
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/changelog-archive-3.md)

> | `real-world/wikipedia/medium_python.html` | 1.24 MB | 62.58 ms  | 19.0 MB/s  |
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/changelog-archive-3.md)

> | `mdream/nuxt-example.html`               | 3.6 KB |  0.029 ms | 116.1 MB/s |
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/changelog-archive-3.md)

> The classifier   decides per-input whether Tier-1's single-pass byte scanner runs; on bail, the dispatcher   falls back to Tier-2 transparently.
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/changelog-archive-3.md)

> | **Tiered dispatch** | Byte scanner → DOM walker → `html5ever` repair, with byte-equal output across tiers |
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/README.md)

> | [html-to-markdown](https://github.com/nickmass/html2md-rs) | 2.20.0 | Rust (native) | Via `@kreuzberg/html-to-markdown-node` napi-rs bindings |
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/README.md)

> | Input Size | mdream (rust) | html-to-markdown (rust) | |------------|---------------|-------------------------| | **166 KB** | 🏆 **0.52ms** | 3.94ms *(7.6x)* | | **420 KB** | 🏆 **0.76ms** | 7.48ms *(9.8x)* | | **1.8 MB** | 🏆 **7.14ms** | 82.9ms *(11.6x)* |
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/README.md)

> | **166 KB** | 🏆 **3.26ms** | 11.26ms *(3.5x)* | 14.31ms *(4.4x)* | 35.19ms *(10.8x)* | | **420 KB** | 🏆 **6.38ms** | 13.63ms *(2.1x)* | 17.11ms *(2.7x)* | 62.10ms *(9.7x)* | | **1.8 MB** | 🏆 **57.2ms** | 264.3ms *(4.6x)* | 💀 26,072ms *(456x)* | 826.7ms *(14.5x)* |
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/README.md)

> | [turndown](https://github.com/mixmark-io/turndown) | 7.2.2 | JavaScript | With [GFM plugin](https://github.com/mixmark-io/turndown-plugin-gfm) (tables, strikethrough, task lists) |
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/README.md)

> 64 of the 116 snapshots changed in total.
>
> — [github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25…](https://github.com/xberg-io/html-to-markdown/blob/969e68dc148fe1610c4dbbb25366a63c1c343590/changelog-archive-2.md)

> **Release run (0.30.0, 2026-10-23):** expanded benchmark suite covering 8,854 random real pages
>
> — [github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff391…](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/docs/benchmarks.md)

> **Machine:** Intel Core i7-10700 (8 cores / 16 threads), 15 GB RAM, NVMe SSD, Ubuntu (Linux 7.0).
>
> — [github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff391…](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/docs/benchmarks.md)

> | `html-to-markdown-rs 3.18.6` (Kreuzberg，新测) | Rust (纯HTML转MD) | 8.05 ms | 48.90 ms | 慢 **5.3×**（126 页空） |
>
> — [github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff391…](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/benchmarks/common/fresh/results-0.30.0.md)

> | `htmd 0.5.6`（新测） | Rust (纯HTML转MD) | 4.73 ms | 22.77 ms | 慢 **3.1×** |
>
> — [github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff391…](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/benchmarks/common/fresh/results-0.30.0.md)

> | `MarkItDown 0.1.8` | Python (纯HTML转MD) | 149.44 ms | 609.89 ms | 慢 **99×** |
>
> — [github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff391…](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/benchmarks/common/fresh/results-0.30.0.md)

</details>
