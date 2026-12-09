# scrape-rs (scrape-core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (bindings for Python, Node.js and WASM)` · `MIT OR Apache-2.0` · 🟢 active

> HTML parsing and CSS-selector library for Rust, Python and Node; claims 2-3x faster parsing than Rust parsers, but only its Python comparisons come with code.

| | |
|---|---|
| **Beats** | scraper and select.rs in Rust; BeautifulSoup4 and lxml in Python; Cheerio in Node.js |
| **Claimed result** | Parse 100 KB 2.96 ms vs 8.2-9.1 ms for Rust competitors (2.8-3.1x) and 28.2-31.4 ms for Python; parse 1 MB 15.5 ms vs 42-48 ms; find('.class') 20 ns vs BeautifulSoup4 797 µs; peak RSS on 100MB HTML 145 MB vs scraper 389 MB and BeautifulSoup4 3200 MB |
| **Workload** | Parsing generated HTML documents of 1 KB to 1 MB and running find/select queries; peak memory on a 100 MB document |
| **Metric** | time and peak memory |
| **Last commit** | 2026-12-07 |
| **Platforms** | portable; SIMD on SSE4.2, AVX2, NEON and WASM SIMD |
| **Install** | cargo add scrape-core (pip install scrape-rs / npm for the bindings) |
| **Links** | [repository](https://github.com/bug-ops/scrape-rs) · [documentation](https://docs.rs/scrape-core) · [benchmark](https://github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc32eb1f53/README.md) |

## Verdict

The README's tables claim 2.7-3.1x faster parsing than unnamed 'Rust competitors' and 2.7x less memory than scraper, but the repository's benchmark only times scrape-rs itself, so the Rust comparison can't be reproduced; the BeautifulSoup gaps (tens to 40,000x) compare a Rust library against pure-Python parsing. The same README also says '8x faster parsing than BeautifulSoup4', which disagrees with its own 20-80x table.

**Why tier C:** First-party tables with no hardware, toolchain or date; Python and Node comparison scripts are in the repository but no Rust-competitor benchmark is.

## Use it when

- You are replacing BeautifulSoup or Cheerio and want a native parser with the same API across languages
- Your queries are simple class, ID or tag selectors over many documents

## Skip it when

- You are choosing between Rust HTML parsers on speed alone: run your own comparison against scraper, since none is published

## How it is fast

An arena-backed DOM built by an html5ever-based parser, SIMD byte scanning for class and attribute matching, and fast paths for tag-only, class-only and ID-only selectors.

## What it costs

- Builds a full DOM; the streaming parser is a separate API

## Problems with the evidence

- The 'Rust competitors' in the parse table are not named, and the comparison benchmark in the repository does not include scraper or select.rs
- No hardware, compiler or date; the README links a performance guide (docs/src/performance/benchmarks.md) that is not in the repository at this commit
- The README states both '8x faster parsing than BeautifulSoup4' and 20-80x in its own table

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> | 100 KB | **2.96 ms** | 8.2-9.1 ms (2.8-3.1x slower) | 28.2-31.4 ms (9.5-10.6x slower) | 64.8 ms (22x slower) |
>
> — [github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc3…](https://github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc32eb1f53/README.md)

> | 1 MB | **15.5 ms** | 42-48 ms (2.7-3.1x slower) | 1031-1247 ms (66-80x slower) | 2100 ms (135x slower) |
>
> — [github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc3…](https://github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc32eb1f53/README.md)

> | `find(".class")` | 20 ns | 797 µs | **40,000x** |
>
> — [github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc3…](https://github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc32eb1f53/README.md)

> | scrape-rs | **145 MB** | 1x baseline |
>
> — [github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc3…](https://github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc32eb1f53/README.md)

> | scraper | 389 MB | 2.7x |
>
> — [github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc3…](https://github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc32eb1f53/README.md)

> | BeautifulSoup4 | 3200 MB | 22x |
>
> — [github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc3…](https://github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc32eb1f53/README.md)

> <summary><strong>Memory efficiency (Peak RSS on 100MB HTML)</strong></summary>
>
> — [github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc3…](https://github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc32eb1f53/README.md)

> **Fast** — 8x faster parsing than BeautifulSoup4, 2x faster than Cheerio, with 100-7000x query speedups
>
> — [github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc3…](https://github.com/bug-ops/scrape-rs/blob/36c9bbf78f290d69320b79ec986c44bc32eb1f53/README.md)

</details>
