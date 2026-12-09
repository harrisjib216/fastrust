# RusticSoup (Rust HTML parsing and extraction for Python, against BeautifulSoup)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, scraper crate on html5ever)` · `MIT` · 🟡 stale

> Rust-backed HTML extractor for Python with a declarative field-mapping API, claimed 2.1-12x faster per page than BeautifulSoup on pages and settings that are not published.

| | |
|---|---|
| **Beats** | BeautifulSoup 4 (parser backend not stated; the README's migration example uses 'html.parser') |
| **Claimed result** | Google Shopping page (30 ads): BeautifulSoup 8.1ms vs RusticSoup 3.9ms per page (2.1x); product grid (50 products): 14ms vs 1.2ms per page (12x); 100 pages: BeautifulSoup sequential ~1.4s vs RusticSoup parallel ~14ms (100x) |
| **Workload** | Extracting fields from a Google Shopping results page with 30 ads and a product grid with 50 products; bulk extraction over 100 pages |
| **Metric** | time per page (lower is better) |
| **Last commit** | 2025-12-09 |
| **Platforms** | CPython 3.9+ abi3 wheels |
| **Install** | pip install rusticsoup |
| **Links** | [repository](https://github.com/iristech-systems/rusticsoup) · [documentation](https://pypi.org/project/rusticsoup/) · [benchmark](https://github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f95a7509757f4266e9/README.md) |

## Verdict

A Rust (scraper/html5ever) extractor should beat BeautifulSoup, but the published figures are three unreproducible lines: per-page times on a Google Shopping page and a product grid that are not in the repository, with no BeautifulSoup parser, hardware or versions. The 100x bulk figure compares RusticSoup in parallel with BeautifulSoup run sequentially, and the repository's own benchmark tests time RusticSoup alone.

**Why tier C:** First-party numbers with no benchmark code for the BeautifulSoup comparison, no hardware, no Python version and no BeautifulSoup parser stated.

## Use it when

- You extract a fixed set of fields from many pages with CSS selectors and BeautifulSoup's Python-object tree is the bottleneck

## Skip it when

- You need BeautifulSoup's tree editing, lenient navigation or parser choice
- You want a measured comparison first: lxml or selectolax are established fast alternatives and are not compared

## How it is fast

Parsing and CSS selection run in Rust (scraper over html5ever) and a declarative mapping like 'a.buy-btn@href' extracts fields without a Python loop per element; the bulk mode fans pages out across threads.

## What it costs

- A different, declarative API rather than a BeautifulSoup drop-in
- Compiled wheel

## Problems with the evidence

- The pages behind the 2.1x and 12x figures are not in the repository
- BeautifulSoup's parser backend (html.parser, lxml, html5lib) is not stated, and it changes BeautifulSoup's speed several-fold
- 100x compares parallel RusticSoup with sequential BeautifulSoup
- tests/test_bench_macro.py and tests/test_bench_micro.py benchmark only RusticSoup

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | **Google Shopping** | 8.1ms | 3.9ms | **2.1x faster** | | **Product grids** | 14ms | 1.2ms | **12x faster** | | **Bulk processing** | Sequential | Parallel | **Up to 100x faster** |
>
> — [github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f…](https://github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f95a7509757f4266e9/README.md)

> # Google Shopping: 30 ads per page BeautifulSoup:  8.1ms per page RusticSoup:     3.9ms per page  (2.1x faster)  # Product grids: 50 products per page BeautifulSoup:  14ms per page RusticSoup:     1.2ms per page  (12x faster)  # Bulk processing: 100 pages BeautifulSoup:  Sequential ~1.4s RusticSoup:     Parallel ~14ms   (100x faster)
>
> — [github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f…](https://github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f95a7509757f4266e9/README.md)

> soup = BeautifulSoup(html, 'html.parser')
>
> — [github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f…](https://github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f95a7509757f4266e9/README.md)

> scraper = "0.24"
>
> — [github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f…](https://github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f95a7509757f4266e9/Cargo.toml)

>         doc = rusticsoup.parse_html(html)
>
> — [github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f…](https://github.com/iristech-systems/RusticSoup/blob/75735dd074ad035882bf76f95a7509757f4266e9/tests/test_bench_macro.py)

</details>
