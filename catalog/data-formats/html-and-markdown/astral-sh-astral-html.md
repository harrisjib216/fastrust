# astral-html (Astral's HTML tokenizer and document parser, used by uv)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Astral's HTML parser for uv: about 10x faster than scraper and 1.5x to 2.6x faster than tl at extracting links.

| | |
|---|---|
| **Beats** | scraper (html5ever) for document parsing; also tl 0.7.8, lol_html and html5gum |
| **Claimed result** | Link extraction, PEP index (418,744 bytes): astral-html Reader 1,116.75 µs vs scraper 11,346.75 µs, tl 1,766.79 µs, lol_html 2,857.74 µs, html5gum 2,914.33 µs; iniconfig page 5.7 µs vs scraper 66.8 µs. Document construction, PEP index: 1,024 µs vs scraper 9,958 µs and tl 1,124 µs. About 10x over scraper (derived from page data) |
| **Workload** | Parse five real HTML pages (package index pages, a Bootstrap dashboard, a Rust Book page, PEP 8 and the PEP index), collect owned href/title/rel attributes of links and drop the output; separately, build each library's native document. |
| **Metric** | time per document (µs, median of three session means) |
| **Hardware** | Shared KVM VM on an AMD EPYC-Milan processor, pinned to one vCPU |
| **OS** | Linux 6.8.0, glibc 2.39 |
| **Toolchain** | rustc 1.98.1-dev (f62703110 2026-09-08), thin LTO, one codegen unit, system allocator |
| **Measured** | 2026 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target (depends only on memchr) |
| **Install** | cargo add astral-html |
| **Links** | [repository](https://github.com/astral-sh/astral-html) · [documentation](https://docs.rs/astral-html) · [benchmark](https://github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3637baceeba2/benchmarks/results/README.md) |

## Verdict

Extracting links from Python package-index pages, astral-html's streaming Reader took 1,116 µs on the 418,744-byte PEP index against 11,346 µs for scraper, about 10x, and the Document mode 1,024 µs against 9,958 µs; it also led tl, lol_html and html5gum on all five fixtures. The comparison with scraper is partly apples to oranges: astral-html runs a spec-conformant tokenizer but not the full HTML5 tree-construction algorithm that html5ever implements.

**Why tier A:** First-party, but the Criterion harness, pinned fixtures and lockfile are public, and the results page states the CPU, OS, rustc build and profile (thin LTO, one codegen unit).

## Use it when

- Scraping links, attributes or text from many HTML pages, such as package indexes
- You need a WHATWG-conformant tokenizer without html5ever's cost

## Skip it when

- You need browser-identical DOM trees (MathML, foreign content, full insertion-mode handling): use html5ever/scraper
- Sanitizing HTML for rendering: the README says not to use its output for that

## How it is fast

A memchr-driven tokenizer over borrowed UTF-8 input with a single dependency, a streaming Reader that never builds a tree, and a lightweight Document that skips html5ever's full tree-construction insertion modes.

## What it costs

- Simplified document semantics compared with html5ever

## Problems with the evidence

- Not a full HTML5 tree builder, so the scraper comparison measures less work on astral-html's side
- First-party numbers on a shared VM with five fixtures; the page itself says they do not establish performance across all websites
- All code was written by an AI agent (GPT-6 Astra in Codex), per the README; version 0.0.x

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> | astral-html |       5.7 |                31.2 |       146 |   301 |     1,116 |
>
> — [github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02d…](https://github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02dceb82b5d7ee/README.md)

> | scraper     |      66.8 |                 399 |     1,589 | 3,193 |    11,346 |
>
> — [github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02d…](https://github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02dceb82b5d7ee/README.md)

> | astral-html |      5.46 |                  35 |       147 |   325 |     1,024 |
>
> — [github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02d…](https://github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02dceb82b5d7ee/README.md)

> | tl          |       8.2 |                  48 |       192 |   394 |     1,124 |
>
> — [github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02d…](https://github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02dceb82b5d7ee/README.md)

> | scraper     |      63.1 |                 378 |     1,570 | 3,090 |     9,958 |
>
> — [github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02d…](https://github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02dceb82b5d7ee/README.md)

> This README was written by a human, but all code changes, PR summaries, and > additional documentation were authored entirely by GPT-6 Astra in Codex.
>
> — [github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02d…](https://github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02dceb82b5d7ee/README.md)

> | Fixture | astral-html Reader | astral-html Document | tl | html5gum | lol_html | scraper |
>
> — [github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3…](https://github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3637baceeba2/benchmarks/results/README.md)

> | PEP index | 1,116.75 | 1,297.77 | 1,766.79 | 2,914.33 | 2,857.74 | 11,346.75 |
>
> — [github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3…](https://github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3637baceeba2/benchmarks/results/README.md)

> 418,744 bytes and 2,099 extracted links
>
> — [github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3…](https://github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3637baceeba2/benchmarks/results/README.md)

> These measurements came from a shared KVM VM on an AMD EPYC-Milan processor, running Linux 6.8.0 with glibc 2.39.
>
> — [github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3…](https://github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3637baceeba2/benchmarks/results/README.md)

> The compiler was `rustc 1.98.1-dev (f62703110 2026-09-08)` from `ohm-1.98.1-1`, with Ohm's experimental Cargo defaults disabled. The release profile used thin LTO and one codegen unit, with the system allocator.
>
> — [github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3…](https://github.com/astral-sh/astral-html/blob/7ea072add99590685672de232f2a3637baceeba2/benchmarks/results/README.md)

> `Tokenizer` emits tokens without selecting tree-construction insertion modes.
>
> — [github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02d…](https://github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02dceb82b5d7ee/docs/conformance.md)

> MathML and namespace and attribute adjustments remain unsupported.
>
> — [github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02d…](https://github.com/astral-sh/astral-html/blob/b2df21e0e3d89de7945e8ef4ec02dceb82b5d7ee/docs/conformance.md)

</details>
