# Obscura (headless browser engine for scraping and AI agents)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web crawling and scraping frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust headless browser on V8; 9-16x faster than cold headless Chrome on small test pages, but about 2.5x slower at the median on 98 live sites, with 3x less memory.

| | |
|---|---|
| **Beats** | Headless Google Chrome (google-chrome --headless --dump-dom), launched as a fresh process per page |
| **Claimed result** | README page load, Obscura vs Chrome: static HTML 51 ms vs ~500 ms; JS + XHR + fetch 84 ms vs ~800 ms; dynamic scripts 78 ms vs ~700 ms. Benchmark repository, cold process per page: react 81 ms, 30 MB vs 815 ms, 190 MB (10x faster); preact 45 ms vs 745 ms (16x); vue 86 ms vs 796 ms (9x); median ~21x faster across 33 obstacle-course fixtures. Throughput, 24 React-app loads: 12 vs 1.2 pg/s with 1 worker, 40 vs 3.0 pg/s with 4. Live corpus of 98 public pages: median latency 5.2 s for Obscura vs 2.1 s for headless Chrome; median peak RSS 64.2 MB vs 201.2 MB. |
| **Workload** | Fresh process per page that loads the page, runs its JavaScript until it settles and serializes the DOM (obscura fetch --dump html vs chrome --headless --dump-dom): local fixtures (static HTML, XHR/fetch, React/Preact/Vue apps) and 98 live public web pages |
| **Metric** | wall-clock latency per page (median of validated runs), peak RSS, pages per second under concurrency |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux x86_64 and ARM64, macOS Apple Silicon, Windows x86_64 |
| **Install** | brew install obscura (or the release archives; cargo build needs V8 compiled from source) |
| **Links** | [repository](https://github.com/h4ckf0r0day/obscura) · [documentation](https://github.com/h4ckf0r0day/obscura/blob/59584379b2334ee8eb708da9fd0f0a6dd91c1473/README.md) · [benchmark](https://github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f770938192e3cede87dbd/README.md) |

## Verdict

The README's 51 to 84 ms vs ~500 to 800 ms page loads, and the benchmark repository's 9x to 16x on React, Preact and Vue fixtures, are cold-process loads of small local test pages, where Chrome pays its full browser startup every time. On the authors' own corpus of 98 live public pages the median latency was 5.2 s for Obscura against 2.1 s for headless Chrome, so Obscura was about 2.5x slower in the realistic test (derived from page data), though it used about 3x less memory and rendered more pages (94 vs 85, mostly because Chrome was served anti-bot walls).

**Why tier C:** First-party; the harnesses (head-to-head.py, scale.py, the obstacle course and the live-page list) are public in a separate repository, but no CPU, OS, Chrome version or date is given for the speed tables, and the README rows are rounded approximations for Chrome.

## Use it when

- You fan out many cold page loads of light or server-rendered pages where browser startup and RAM per process dominate
- You need to fit many concurrent headless sessions into little memory

## Skip it when

- Your targets are heavy client-rendered single-page apps, where the authors found Obscura slower than headless Chrome
- You can reuse one warm Chrome across many tabs, which removes the startup cost the small-page benchmarks measure
- You need full Chrome web-platform fidelity: the authors report about 83% of in-scope WPT core subtests passing

## How it is fast

A single small process embeds V8 and its own DOM and networking with no GPU, compositor or multi-process browser stack to start, so per-page startup and memory are a fraction of Chrome's; that advantage shrinks or reverses once a page's own JavaScript and network waits dominate.

## What it costs

- Not a full browser: long-tail CSS, some Web APIs, media playback and compositor effects are incomplete
- Building from source compiles V8 (about 5 minutes) and, for the stealth build, BoringSSL

## Problems with the evidence

- Cold process per page is Chrome's worst case; the authors note production Chrome usually reuses one browser across tabs
- The realistic 98-site corpus shows the opposite latency result (5.2 s vs 2.1 s median) to the README headline table
- No hardware, OS, Chrome version or date is stated for the speed tables, and the README Chrome figures are rounded to ~100 ms
- Chrome's lower render count on live sites is attributed to anti-bot walls served to a datacenter IP, not an engine failure

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | Static HTML | **51 ms** | ~500 ms | | JS + XHR + fetch | **84 ms** | ~800 ms | | Dynamic scripts | **78 ms** | ~700 ms |
>
> — [github.com/h4ckf0r0day/obscura/blob/59584379b2334ee8eb708da9fd0f0a6…](https://github.com/h4ckf0r0day/obscura/blob/59584379b2334ee8eb708da9fd0f0a6dd91c1473/README.md)

> | react | 81 ms, 30 MB | 815 ms, 190 MB | 10x faster, 6x less memory | | preact | 45 ms, 30 MB | 745 ms, 191 MB | 16x faster, 6x less memory | | vue | 86 ms, 31 MB | 796 ms, 190 MB | 9x faster, 6x less memory |
>
> — [github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f7…](https://github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f770938192e3cede87dbd/README.md)

> Across all 33 obstacle-course fixtures the median is ~21x faster
>
> — [github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f7…](https://github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f770938192e3cede87dbd/README.md)

> | obscura | 12 pg/s, 30 MB | **40 pg/s, 112 MB** | 18 pg/s, 159 MB | | headless Chrome | 1.2 pg/s, 1.1 GB | 3.0 pg/s, 4.2 GB | 3.0 pg/s, **8.1 GB** |
>
> — [github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f7…](https://github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f770938192e3cede87dbd/README.md)

> Throughput and memory as concurrency rises (24 React-app loads, idle host):
>
> — [github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f7…](https://github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f770938192e3cede87dbd/README.md)

> | obscura | 94 / 98 (95.9%) | 5.2 s | **64.2 MB** | | headless Chrome | 85 / 98 (86.7%) | 2.1 s | 201.2 MB |
>
> — [github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f7…](https://github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f770938192e3cede87dbd/README.md)

> obscura is much faster on static content pages and slower on heavy client-rendered SPAs
>
> — [github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f7…](https://github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f770938192e3cede87dbd/README.md)

> production Chrome would reuse one browser across tabs (the cold-process numbers are Chrome's worst case).
>
> — [github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f7…](https://github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f770938192e3cede87dbd/README.md)

> - chrome: `google-chrome --headless --dump-dom --virtual-time-budget=<W>ms <url>`
>
> — [github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f7…](https://github.com/h4ckf0r0day/obscura-benchmark/blob/2d7bc304fbb7ebefc44f770938192e3cede87dbd/compare/README.md)

</details>
