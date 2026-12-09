# tl-parser (Python binding of the astral-tl Rust HTML parser, PyPI: tl-parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3; astral-tl)` · `MIT` · 🟢 active

> A Rust HTML parser for Python that parses about 5x faster than lxml and answers ID/class lookups from indexes built during parsing.

| | |
|---|---|
| **Beats** | lxml.html, BeautifulSoup (lxml and html.parser) and PyQuery |
| **Claimed result** | parse 'around 5x faster than the next-fastest parser' (lxml); class, ID and CSS lookups 'often up to 100x faster' (results.json; per-operation ratios derived from page data) |
| **Workload** | Parse generated HTML documents (639 B, 26.7 KB, 135 KB) and run title, class, ID and CSS lookups |
| **Metric** | median µs per operation, startup-adjusted |
| **Hardware** | Linux x86_64 (processor not recorded) |
| **OS** | Linux |
| **Toolchain** | Python 3.14.4, hyperfine 1.20.0; lxml 6.1.1, beautifulsoup4 4.15.0, pyquery 2.1.0 |
| **Measured** | 2026-07-31 |
| **Last commit** | 2026-07-31 |
| **Platforms** | CPython 3.12-3.14 wheels |
| **Install** | pip install tl-parser |
| **Links** | [repository](https://github.com/mgaitan/tl-parser) · [documentation](https://pypi.org/project/tl-parser/) · [benchmark](https://github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc86856d1b/benches/results.json) |

## Verdict

The committed benches/results.json is hyperfine output: fresh processes, a no-op baseline subtracted, batches calibrated to about 0.2 s. From it, median parse time per document is 5.83 vs 28.19 µs for lxml.html on the small document, 167.52 vs 1073.93 µs on the medium and 830.54 vs 5298.35 µs on the large, 4.8x-6.4x (derived from page data). That supports 'around 5x faster than the next-fastest parser'. The Python binding parses with track_ids() and track_classes(), so ID and class lookups are hash lookups into indexes built during parse, set against tree walks in the other libraries. The large-document ID lookup is 0.64 vs 985.37 µs (derived from page data); that indexing cost is already inside tl's parse time. Lookups are not uniformly faster: large-document title_text takes 48.00 µs in tl vs 10.71 µs in BeautifulSoup (lxml), and CSS queries on medium and large documents are only 6.6x-8.7x ahead of lxml (derived from page data). The processor is recorded as unknown ('desconocido'); the platform is Linux x86_64 with Python 3.14.4 and a 0.7.12b1 build.

**Why tier C:** First-party; public harness and committed raw hyperfine JSON with versions, but the CPU is not recorded.

## Use it when

- You parse lots of HTML and pull elements by ID, class or simple CSS selectors

## Skip it when

- You need BeautifulSoup's tree-editing API or a spec-exact HTML5 tree (not measured here)

## How it is fast

Parses into a zero-copy virtual DOM in Rust and builds ID and class indexes during the parse, so lookups skip tree walks.

## What it costs

- Smaller API than BeautifulSoup or lxml

## Problems with the evidence

- CPU not recorded
- Lookup speedups rely on indexes built during parse
- title_text on large documents is slower than BeautifulSoup (lxml)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> In our benchmarks, `tl-parser` parses HTML around 5x faster than the next-fastest parser and is often up to 100x faster for class, ID, and CSS lookups.
>
> — [github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc8…](https://github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc86856d1b/README.md)

> "processor": "desconocido"
>
> — [github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc8…](https://github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc86856d1b/benches/results.json)

> "tl-parser": "0.7.12b1"
>
> — [github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc8…](https://github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc86856d1b/benches/results.json)

> "python": "3.14.4 (main, Apr 14 2026, 14:26:14) [Clang 22.1.3 ]"
>
> — [github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc8…](https://github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc86856d1b/benches/results.json)

> "generated_at": "2026-07-31T14:15:10.642753+00:00"
>
> — [github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc8…](https://github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc86856d1b/benches/results.json)

> ParserOptions::default().track_ids().track_classes(),
>
> — [github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc8…](https://github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc86856d1b/src/python.rs)

> The chart subtracts that baseline before normalizing each batch to time per operation, so Python startup and imports do not dominate small documents.
>
> — [github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc8…](https://github.com/mgaitan/tl-parser/blob/36caf6034cfee140f2a8169fae40b2bc86856d1b/benches/README.md)

</details>
