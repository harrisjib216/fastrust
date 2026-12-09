# kumo (async web crawling framework)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web crawling and scraping frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Scrapy-style async crawler in Rust: 69x Scrapy and 3x Colly on a 0.08 s mock run, 4-31% faster on a real site, less memory.

| | |
|---|---|
| **Beats** | Scrapy 2.16 (Python), the standard crawling framework, and Colly v2.3 (Go) |
| **Claimed result** | Local mock server, 1 000 books: kumo 0.08 s (12 346 items/s) vs Colly 0.24 s (4 098) and Scrapy 5.57 s (180): 3.0x and 69x; real site books.toscrape.com: 13.0 s vs 13.6 s and 18.7 s (4% faster than Colly, Scrapy trails by ~31%); peak RSS 12.5 MB vs 31.4 MB and 77.2 MB |
| **Workload** | Scraping all 1,000 books (50 pages) from books.toscrape.com or an nginx mock of it, concurrency 16, robots.txt ignored |
| **Metric** | wall-clock time from process start to last item written (median of 3); peak RSS |
| **Hardware** | Intel Core i7-9750H (6 cores / 12 threads), 16 GB RAM |
| **OS** | Windows 11 Home, Docker Desktop (WSL2 backend) |
| **Toolchain** | Rust 1.96.0; Go 1.26.3 / Colly v2.3.0; Python 3.14.5 / Scrapy 2.16.0 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Tokio target |
| **Install** | cargo add kumo |
| **Links** | [repository](https://github.com/wihlarkop/kumo) · [documentation](https://docs.rs/kumo) · [benchmark](https://github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe02546/benchmark/README.md) |

## Verdict

Against a real site, where the network dominates, kumo is 13.0 s against Colly's 13.6 s and Scrapy's 18.7 s: 4% and about 31%. The 3.0x and 69x come from a local nginx mock where kumo's whole run takes 0.08 s, timed from process start, so the Scrapy figure (5.57 s) largely measures Python and Scrapy start-up rather than per-page work. Memory use (12.5 MB vs 31.4 and 77.2 MB) is the steadier advantage.

**Why tier A:** First-party, but the Docker-based harness for all three frameworks is public, and the CPU, OS, Rust 1.96.0, Go 1.26.3, Python 3.14.5 and library versions are stated.

## Use it when

- Crawlers where CPU-side parsing or memory per worker matters
- You want Scrapy-like spiders, middleware and pipelines in Rust

## Skip it when

- Network-bound crawls: on a real site the gain is small
- You rely on the Scrapy plugin ecosystem

## How it is fast

Compiled HTML parsing (scraper) and a Tokio JoinSet with bounded concurrency in one small process, versus Python callbacks in Twisted for Scrapy.

## What it costs

- Smaller ecosystem than Scrapy

## Problems with the evidence

- Local-server times (0.08-5.57 s) include process start-up
- Real-site gap is within 4% of Colly
- Benchmarked under Docker Desktop on Windows

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> On this local-server parsing workload, Kumo measured **3.0x faster than Colly, 69x faster than Scrapy**.
>
> — [github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe0…](https://github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe02546/README.md)

> | **kumo** | Rust | **13.0** | **76.7** | **12.5 MB** | | Colly | Go | 13.6 | 73.5 | 31.4 MB | | Scrapy | Python | 18.7 | 53.3 | 77.2 MB |
>
> — [github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe0…](https://github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe02546/benchmark/README.md)

> - kumo is **4% faster** than Colly; Scrapy trails by ~31%
>
> — [github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe0…](https://github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe02546/benchmark/README.md)

> | **kumo** | Rust | **0.08** | **12 346** | **11.3 MB** | | Colly | Go | 0.24 | 4 098 | 15.8 MB | | Scrapy | Python | 5.57 | 180 | 69.9 MB |
>
> — [github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe0…](https://github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe02546/benchmark/README.md)

> | Metric | Wall-clock time from process start to last item written |
>
> — [github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe0…](https://github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe02546/benchmark/README.md)

> - **CPU:** Intel Core i7-9750H @ 2.60 GHz (6 cores / 12 threads)
>
> — [github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe0…](https://github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe02546/benchmark/README.md)

> | `kumo/` | Rust | 1.96.0 / kumo from this repository | | `scrapy/` | Python | 3.14.5 / uv 0.11.16 / Scrapy 2.16.0 installed with `uv sync` | | `colly/` | Go | 1.26.3 / Colly v2.3.0 |
>
> — [github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe0…](https://github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe02546/benchmark/README.md)

> Head-to-head comparison of kumo, Scrapy, and Colly scraping all 1 000 books from [books.toscrape.com](https://books.toscrape.com) — 50 pages, same concurrency (16), median of 3 runs.
>
> — [github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe0…](https://github.com/wihlarkop/kumo/blob/9d005ec77e2f6f3bb654bbe5b7e6ad7ddfe02546/benchmark/README.md)

</details>
