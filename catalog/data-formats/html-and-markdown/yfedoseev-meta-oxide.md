# MetaOxide (Rust HTML metadata extractor with Python bindings, against BeautifulSoup)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (scraper/html5ever) with Python, Go, Node.js, Java, C# and WebAssembly bindings` · `MIT OR Apache-2.0` · 🟡 stale

> Rust metadata extractor claiming 233x over BeautifulSoup with no benchmark code, an implausible 8.5 GB/s parse rate and contradictory million-page figures.

| | |
|---|---|
| **Beats** | BeautifulSoup4 with custom extractors (Python), and extruct-style metadata extraction; metascraper, jsoup + Any23 and HtmlAgilityPack for the other bindings |
| **Claimed result** | Python vs BeautifulSoup: small 10KB 0.012ms vs 2.8ms (233x faster), medium 100KB 0.025ms vs 8.4ms (336x faster), large 1MB 0.125ms vs 45.2ms (362x faster). Rust core: 1MB in 0.118ms (8,500/s). 1M pages: 22 seconds vs 140 minutes (381x faster) in one place, 12 seconds vs 46 minutes in another |
| **Workload** | Extracting 13 metadata formats (meta tags, Open Graph, Twitter cards, JSON-LD, microdata, microformats and others) from 10 KB, 100 KB and 1 MB HTML pages |
| **Metric** | average latency per document and documents per second |
| **Hardware** | AMD Ryzen 9 5950X, 64 GB (as stated) |
| **OS** | Ubuntu 22.04 LTS |
| **Measured** | 2025-11 |
| **Last commit** | 2026-01-12 |
| **Platforms** | Rust crate; Python package meta-oxide on PyPI; other bindings in the repository |
| **Install** | pip install meta-oxide (or cargo add meta_oxide) |
| **Links** | [repository](https://github.com/yfedoseev/meta_oxide) · [documentation](https://docs.rs/meta_oxide) · [benchmark](https://github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f5894e661207e/docs/performance/benchmarks.md) |

## Verdict

The figures cannot be real measurements. The repository has no benchmark code at all (no criterion benches, no timing script, no BeautifulSoup comparison), and the table claims the Rust core extracts 13 metadata formats from a 1 MB page in 0.118 ms, about 8.5 GB/s (derived from page data), through the scraper crate's html5ever tree builder, which parses HTML far slower than that. The README also gives two different answers for the same million-page job (12 seconds vs 46 minutes, and 22 seconds vs 140 minutes), and the round throughputs (83,333, 66,666, 55,555 docs/s) are reciprocals of rounded latencies.

**Why tier D:** First-party tables with no benchmark code, raw data or reproducible inputs in the repository; internally inconsistent.

## Skip it when

- You need a trustworthy speed figure: measure it on your own pages against BeautifulSoup with lxml or selectolax plus extruct

## How it is fast

Parsing and extraction run in Rust through the scraper crate (html5ever) with one parse feeding all extractors, instead of BeautifulSoup building a Python object tree; that can plausibly beat BeautifulSoup by a wide margin, but not at the published rates.

## What it costs

- Early 0.1.x release covering many language bindings at once

## Problems with the evidence

- No benchmark code or inputs in the repository
- Published Rust-core latencies imply multi-GB/s HTML parsing through html5ever
- Two inconsistent million-page claims in the README

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | Small (10KB) | 0.012ms | 2.8ms | **233x faster** | | Medium (100KB) | 0.025ms | 8.4ms | **336x faster** | | Large (1MB) | 0.125ms | 45.2ms | **362x faster** |
>
> — [github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f58…](https://github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f5894e661207e/docs/performance/benchmarks.md)

> | Large (1MB) | 8,500/s | 0.118ms | 0.165ms | 12.4MB |
>
> — [github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f58…](https://github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f5894e661207e/docs/performance/benchmarks.md)

> - **CPU**: AMD Ryzen 9 5950X (16 cores, 32 threads) - **RAM**: 64GB DDR4 3600MHz - **OS**: Ubuntu 22.04 LTS - **Test Date**: November 2025
>
> — [github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f58…](https://github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f5894e661207e/docs/performance/benchmarks.md)

> | MetaOxide | **22 seconds** | 0.006 | **$0.0012** | | BeautifulSoup | 140 minutes | 2.33 | $0.47 | | **Savings** | **381x faster** | **388x less** | **391x cheaper** |
>
> — [github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f58…](https://github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f5894e661207e/README.md)

> # Process 1M pages in 12 seconds (vs. 46 minutes with BeautifulSoup)
>
> — [github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f58…](https://github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f5894e661207e/README.md)

> | **MetaOxide** | Python | **83,333** | 233x faster than BeautifulSoup |
>
> — [github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f58…](https://github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f5894e661207e/README.md)

> scraper = "0.20"
>
> — [github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f58…](https://github.com/yfedoseev/meta_oxide/blob/aa2cdeda69b2ebc0391ea2b27d6f5894e661207e/Cargo.toml)

</details>
