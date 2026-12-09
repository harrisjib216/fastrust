# MudFish (polite web crawler in Rust with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web crawling and scraping frameworks](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (with PyO3 bindings)` · `Apache-2.0` · 🟢 active

> Rust HTTP crawler with robots.txt, per-host rate limits and SSRF guards; claims ~1.3x faster than Scrapy on one live site, with no data published.

| | |
|---|---|
| **Beats** | Scrapy 2.13.4 |
| **Claimed result** | ~1.3x faster than Scrapy 2.13.4 on the same live site at equal scope |
| **Workload** | Crawling one live website to equal depth/scope |
| **Metric** | Crawl wall time (unstated) |
| **Last commit** | 2026-12-09 |
| **Platforms** | Rust crates/CLI and PyPI package |
| **Install** | pip install mudfish |
| **Links** | [repository](https://github.com/mullassery/mudfish) · [documentation](https://pypi.org/project/mudfish/) · [benchmark](https://github.com/mullassery/mudfish/blob/0c9ea3024a3a25a7c6835cd9f0277cebb7fa3a27/README.md) |

## Verdict

The only speed claim is one sentence: ~1.3x faster than Scrapy 2.13.4 on one live site at equal scope. No timings, page counts, settings or script are published, and the document the README points to for details has no benchmark. On a live site, crawl time depends mostly on network latency and politeness limits (MudFish defaults to 2 req/s per host), so a single run says little. The project's own audit notes call 1.3x vs Scrapy a weak differentiator.

**Why tier D:** Single first-party sentence; no data, script, hardware or repeat runs.

## Use it when

- You want a polite, SSRF-guarded crawler callable from Rust or Python without a browser

## Skip it when

- You need Scrapy's ecosystem (Items, pipelines, sitemaps, middlewares)
- Speed is the reason: politeness limits and network latency dominate crawl time

## How it is fast

Async Rust fetching and HTML parsing in one native process instead of Twisted plus Python parsing callbacks.

## What it costs

- Much smaller feature set than Scrapy (no schema extraction or sitemap ingestion)

## Problems with the evidence

- Benchmark data and script not in the repository

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> In a head-to-head benchmark against Scrapy 2.13.4 on the same live site it was ~1.3x faster at equal scope.
>
> — [github.com/mullassery/mudfish/blob/0c9ea3024a3a25a7c6835cd9f0277ceb…](https://github.com/mullassery/mudfish/blob/0c9ea3024a3a25a7c6835cd9f0277cebb7fa3a27/README.md)

> a per-host token bucket (2 req/s sustained, burst 2 by default)
>
> — [github.com/mullassery/mudfish/blob/0c9ea3024a3a25a7c6835cd9f0277ceb…](https://github.com/mullassery/mudfish/blob/0c9ea3024a3a25a7c6835cd9f0277cebb7fa3a27/README.md)

> 1.3x vs Scrapy is a weak differentiator
>
> — [github.com/mullassery/mudfish/blob/0c9ea3024a3a25a7c6835cd9f0277ceb…](https://github.com/mullassery/mudfish/blob/0c9ea3024a3a25a7c6835cd9f0277cebb7fa3a27/docs/internal/AUDIT_FINDINGS.md)

</details>
