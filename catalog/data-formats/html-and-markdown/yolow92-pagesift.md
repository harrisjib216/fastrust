# PageSift (@pagesift/node)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust web-page-to-Markdown engine: 614 pages/s main-content extraction vs 90 for trafilatura and 12 for Readability, with comparable F1; slower, polite fetching.

| | |
|---|---|
| **Beats** | Mozilla Readability + Turndown and trafilatura for main-content extraction and HTML-to-Markdown; crw (Rust) and pymupdf4llm for comparison |
| **Claimed result** | i7-10700: HTML → Markdown 0.23 ms/page vs Turndown 1.9 (×8.36); main content p50 1.0 ms/page vs crw 7.4 (×7.26); main content speed, 269 pages, 16 workers 614 pages/s vs crw 387, trafilatura 90, Readability 12; fetching 2.7 pages/s vs spider 153 and Scrapy 82 |
| **Workload** | Main-content extraction on Firecrawl's 597-page set, AEB, WCXB and WebMainBench; HTML-to-Markdown on 600 generated documents; polite fetching of 269 random pages |
| **Metric** | ms per page, pages per second, and extraction F1 / recall |
| **Hardware** | Intel Core i7-10700 (8 cores / 16 threads), 15 GB RAM, NVMe SSD (GTX 1070 present, CPU-only runs) |
| **OS** | Linux 7.0 (Ubuntu) |
| **Toolchain** | rustc 1.99.0 for 1.8.1 runs; PageSift 0.80.0 for the competitor table; tool versions in benchmarks/mix/tools.lock.md |
| **Measured** | 2026-10-27 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Native binary and Node.js addon (napi-rs) for macOS, Linux (glibc and musl) and Windows x64; also a CLI, HTTP server and Python bindings |
| **Install** | npm install @pagesift/node |
| **Links** | [repository](https://github.com/YOLOW92/pagesift) · [documentation](https://www.npmjs.com/package/@pagesift/node) · [benchmark](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/docs/benchmarks.md) |

## Verdict

On the authors' frozen samples PageSift extracts main content at 614 pages/s against 90 for trafilatura and 12 for Readability (16 workers), converts HTML to Markdown at 0.23 ms/page against 1.9 for Turndown, and scores at or above trafilatura and Readability on three of four content F1 sets. It loses on fetching speed (2.7 pages/s, polite crawling, against 82 for Scrapy). Competitor numbers were recorded in October 2026 and not re-run for later releases.

**Why tier A:** Public adapters, frozen inputs, tool lock file and rules in the repository, one stated machine and CPU-only runs; first-party, with competitor rows from earlier runs than PageSift's.

## Use it when

- You convert large volumes of already-fetched HTML to clean Markdown for LLM pipelines
- You want Readability-class extraction quality at much higher throughput from Node.js

## Skip it when

- Raw crawl throughput matters more than politeness: Scrapy and spider fetched far faster
- You need extraction that matches Readability exactly: on WebMainBench Readability scored higher (0.840 vs 0.833)

## How it is fast

Parsing, boilerplate scoring and Markdown emission run in one native pass over the DOM in Rust, with no JavaScript DOM (Readability) or Python tree walking (trafilatura), and parallel workers share nothing per page. Fetching is deliberately rate-limited, which is why crawl throughput trails Scrapy.

## What it costs

- A large native dependency with many subsystems beyond extraction
- Polite fetching by default

## Problems with the evidence

- First-party suite; competitor results were recorded on 2026-10-21 to 2026-10-28 and not re-run for 1.4 or later
- The project expanded from 0.x to 1.8 in about two months; older benchmark sections are marked historical
- Speed tables mix single-thread and 16-worker runs; compare within a row

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | HTML → Markdown | 600 generated documents, per page | ms/page | **0.23** | Turndown | 1.9 | **×8.36** | — | | Main content | Firecrawl 597 pages, single thread | p50 ms/page | **1.0** | crw | 7.4 | **×7.26** | — |
>
> — [github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff391…](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/docs/benchmarks.md)

> | Main content speed, 269 pages, 16 workers | pages/s ↑ | **614** | crw 387 | trafilatura 90, Readability 12 | | Fetching speed, 269 pages, 1 worker | pages/s ↑ | 2.7 | spider **153** | Scrapy 82, Crawl4AI 0.6 |
>
> — [github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff391…](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/docs/benchmarks.md)

> | Main content, WCXB | F1 ↑ | **0.866** | crw 0.815 | trafilatura 0.839, Readability 0.848 | | Main content, WebMainBench | F1 ↑ | 0.833 | crw 0.761 | trafilatura 0.833, Readability **0.840** |
>
> — [github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff391…](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/docs/benchmarks.md)

> PageSift 1.4 was re-measured on 2026-11-14; competitor numbers are the recorded 2026-10-21/22/27/28 data and were not re-run.
>
> — [github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff391…](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/docs/benchmarks.md)

> **Machine:** Intel Core i7-10700 (8 cores / 16 threads), 15 GB RAM, NVMe SSD, Ubuntu (Linux 7.0).
>
> — [github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff391…](https://github.com/YOLOW92/pagesift/blob/c15a7ab45425c1cf2b002787dd9b4ff3919aa293/docs/benchmarks.md)

</details>
