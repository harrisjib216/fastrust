# MarkupEver (HTML and XML parsing, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3, html5ever and selectors) with a Python API` · `MIT` · 🟢 active

> An html5ever-based HTML/XML parser for Python; 7.3x faster parsing and about 10x faster CSS selection than BeautifulSoup, but slower than lxml/Parsel by its own numbers.

| | |
|---|---|
| **Beats** | BeautifulSoup4 (html.parser and lxml backends) and html5lib; Parsel (lxml) for reference |
| **Claimed result** | Parsing avg: markupever 4927µs, beautifulsoup4 (html.parser) 35828µs, beautifulsoup4 (lxml) 22809µs, parsel 4072µs, html5lib (etree) 63489µs. Selecting (CSS) avg: markupever 310µs, beautifulsoup4 2995µs, parsel 161µs. Serializing avg: markupever 1952µs, beautifulsoup4 14900µs, parsel 1276µs |
| **Workload** | Parse an HTML document, select elements with CSS selectors, and serialize it back, with each library (document not named). |
| **Metric** | latency |
| **Hardware** | Intel Core i3-1115G4, 8 GB |
| **OS** | Manjaro Linux x86_64 |
| **Last commit** | 2026-11-16 |
| **Platforms** | CPython 3.10+ wheels |
| **Install** | pip install markupever |
| **Links** | [repository](https://github.com/awolverp/markupever) · [documentation](https://awolverp.github.io/markupever/) · [benchmark](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md) |

## Verdict

On the docs' benchmark MarkupEver parses in 4,927 µs against 35,828 µs for BeautifulSoup with html.parser (7.3x), 22,809 µs with the lxml backend (4.6x) and 63,489 µs for html5lib, and its CSS selection and serialization are about 9.7x and 7.6x faster than BeautifulSoup's. The page itself says Parsel (lxml) is faster at every step (4,072 µs parsing, 161 µs selecting), so the claim holds against BeautifulSoup, not against lxml.

**Why tier C:** First-party numbers with the machine stated, but no document, library versions, or benchmark code published.

## Use it when

- You use BeautifulSoup for scraping or HTML manipulation and want a spec-compliant (html5ever) parser with full tree editing that is several times faster

## Skip it when

- Raw speed is the priority and lxml-based tools (lxml, Parsel, selectolax) fit: Parsel was faster at parsing, selecting and serializing
- You depend on BeautifulSoup's API or its tolerant navigation helpers

## How it is fast

Parsing uses Servo's html5ever tokenizer and tree builder in Rust and stores the tree in Rust; CSS selectors are matched by Servo's selectors crate, and only matched nodes become Python objects. BeautifulSoup builds a Python object for every node and matches selectors in Python (soupsieve).

## What it costs

- A different API from BeautifulSoup
- A compiled dependency

## Problems with the evidence

- No document, library versions or benchmark script are published
- The docs page says MPL-2.0 while the LICENSE file and Cargo.toml say MIT

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> _MarkupEver is a modern, fast (high-performance), XML & HTML languages parsing library written in Rust._
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/README.md)

> The system on which the benchmarks are done: **Manjaro Linux x86_64, 8G, Intel i3-1115G4**
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | markupever                | 4907µs | 4966µs | 4927µs |
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | beautifulsoup4 (html.parser)| 35283µs| 36460µs| 35828µs|
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | beautifulsoup4 (lxml)     | 22576µs| 23092µs| 22809µs|
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | parsel                    | 3937µs | 4147µs | 4072µs |
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | html5lib (etree)          | 63214µs | 63844µs | 63489µs |
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | markupever                | 308µs | 314µs | 310µs |
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | beautifulsoup4            | 2936µs| 3074µs| 2995µs|
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | parsel                    | 159µs | 165µs | 161µs |
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | markupever                | 1932µs | 1973µs | 1952µs |
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | beautifulsoup4            | 14705µs| 15021µs| 14900µs|
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> | parsel                    | 1264µs | 1290µs | 1276µs |
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> The **Parsel** is the fastest library (Actually `lxml` is) and is specially designed for scraping,
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

> This project is licensed under the terms of the MPL-2.0 license.
>
> — [github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab…](https://github.com/awolverp/markupever/blob/4e6e596f3df5df17312605ca0be5eab9f8755336/docs/docs/index.md)

</details>
