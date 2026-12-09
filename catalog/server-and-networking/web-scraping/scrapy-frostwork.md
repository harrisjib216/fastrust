# Frostwork (one-pass CSS/XPath extraction for Scrapy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web crawling and scraping frameworks](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust with PyO3 bindings (abi3)` · `Apache-2.0` · 🟢 active

> Scrapy project's streaming HTML extractor that answers a page's selectors in one pass without building a tree; 13.9x faster than Parsel per page on a private production corpus.

| | |
|---|---|
| **Beats** | Parsel (Scrapy's selector library on lxml/libxml2); also lxml + cssselect, selectolax (lexbor) and BeautifulSoup with lxml |
| **Claimed result** | Production corpus (587 pages, 363 MB, 10 115 agreed columns): Frostwork median 645 µs/page vs Parsel 5 985 and lxml + cssselect 4 885; per-page ratio vs Parsel 7.2× (p10), 13.9× (median), 26.9× (p90), 7.6× vs lxml. Columns all six engines express: Frostwork 478 µs/page vs selectolax 3 509, lxml + cssselect 4 434, Parsel 5 210 (13.7× median vs Parsel). Summary table: 7.3× vs selectolax; peak memory 0.4 MB vs Parsel's 20.7 MB on large pages |
| **Workload** | Extracting each page object's production CSS/XPath selectors (about 18 per page) from 587 saved real pages across 116 page objects, schema compiled once; values checked against lxml before timing; median of per-page ratios. |
| **Metric** | time per page, peak memory |
| **Hardware** | Apple arm64 (model not stated) |
| **OS** | macOS |
| **Toolchain** | Rust bench profile with opt-level 3 and lto = true (rustc version not stated) |
| **Last commit** | 2026-11-13 |
| **Platforms** | Python 3.10+ abi3 wheels; also a Rust crate |
| **Install** | pip install frostwork |
| **Links** | [repository](https://github.com/scrapy/frostwork) · [documentation](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/PYTHON.md) · [benchmark](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md) |

## Verdict

On 587 real production pages with their own production selectors, Frostwork's median per-page ratio was 13.9x against Parsel and 7.6x against raw lxml + cssselect, and 13.7x on the narrower column set shared with selectolax and bs4, after checking that values match. The project itself labels these corpus tables historical: they predate later engine changes and the corpus is not public.

**Why tier C:** First-party, on one Apple arm64 machine with no model given; the harness is public but the production corpus is not distributed, so the headline tables cannot be reproduced.

## Use it when

- Your Scrapy spiders spend their CPU in Parsel selectors over large pages
- Your selectors stay inside Frostwork's supported subset (94.3% of the production columns measured)

## Skip it when

- You use positional predicates, XPath outside the downward subset or relative ./x anchors, which it declines
- You need a DOM to traverse or modify rather than a fixed set of extracted fields

## How it is fast

Selectors are compiled once into a plan and matched during a single streaming pass over the HTML, so no DOM tree is built and every field is answered in that pass; Parsel parses the page into a libxml2 tree and then runs a separate XPath query per field.

## What it costs

- Covers 94.3% of the measured production selectors, against 97.5% for Parsel
- A new dependency with native wheels in place of Parsel's lxml

## Problems with the evidence

- The production-corpus and competitive tables are marked historical by the project: measured before later engine changes, on a corpus that is not distributed
- One unnamed Apple arm64 machine; ratios are per-page medians with wide spread (7.2x to 26.9x from p10 to p90)

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> | vs **Parsel** (what Scrapy uses) | **13.9×** faster, median page |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | vs **lxml + cssselect** | **7.6×** faster |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | vs **selectolax / lexbor** | **7.3×** faster |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | peak memory, large real pages | **0.4 MB** vs Parsel's 20.7 MB |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | **Frostwork** | **645** (699 MB/s) | 7.2× – **13.9×** – 26.9× | **7.6×** |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> **median of the per-page ratios**, with p10/p90
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | lxml + cssselect | 4 885 | 1.0× – 1.3× – 3.2× | 1× |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | Parsel | 5 985 | 1× | — |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | **Frostwork** | **478** | 837 | 7.4× – **13.7×** – 26.8× |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | selectolax (lexbor) | 3 509 | 133 | 1.0× – 1.6× – 2.7× |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | lxml + cssselect | 4 434 | 82 | 1.0× – 1.1× – 3.0× |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | Parsel | 5 210 | 70 | 1× |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> 587 real pages across 116 page objects (363 MB, median 468 KB, max 3.7 MB)
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> Scoped to the 10 115 columns Frostwork, Parsel and lxml all express *and* agree on.
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> They predate subsequent engine changes and are historical measurements, not a guaranteed performance floor.
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> Every figure here is measured on one warm Apple arm64 machine
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | **Frostwork** | **94.3%** | positional predicates (125), XPath outside the downward subset (108), the relative child anchor `./x` (33), text-content-predicate shapes (26) |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

> | Parsel / lxml + cssselect | 97.5% | 266 columns cssselect itself rejects |
>
> — [github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2…](https://github.com/scrapy/frostwork/blob/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5/docs/BENCHMARKS.md)

</details>
