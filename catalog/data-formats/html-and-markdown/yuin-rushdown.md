# rushdown (CommonMark/GFM parser and renderer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> goldmark's author's extensible Markdown parser; its README shows it beating pulldown-cmark, but the pulldown-cmark timing also includes a comrak render.

| | |
|---|---|
| **Beats** | pulldown-cmark 0.13 (Parser::new plus html::push_html), with comrak 0.50 and markdown-rs 1.0 in the same table |
| **Claimed result** | README: rushdown 3.3427 ms, comrak 4.2451 ms, pulldown-cmark 6.0037 ms, markdown-rs 89.692 ms. The pulldown-cmark row also runs comrak, so pulldown-cmark alone is about 1.76 ms and about 1.9x faster than rushdown (derived from page data) |
| **Workload** | Render one ~200 KB Markdown file (benches/fixtures/data.md) to HTML with each library's default options and no extensions, in criterion; rushdown with raw HTML allowed and XHTML output. |
| **Metric** | time |
| **Toolchain** | cargo bench with the release profile settings (opt-level 3, lto = true, codegen-units = 1); rustc version not stated |
| **Measured** | 2026-03-16 |
| **Last commit** | 2026-11-25 |
| **Platforms** | portable; no_std with alloc |
| **Install** | cargo add rushdown |
| **Links** | [repository](https://github.com/yuin/rushdown) · [documentation](https://docs.rs/rushdown) · [benchmark](https://github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35cda/README.md) |

## Verdict

The README table puts rushdown at 3.3427 ms against pulldown-cmark's 6.0037 ms, but the benchmark's pulldown-cmark closure also calls comrak::markdown_to_html on the same input, so that row is pulldown-cmark plus comrak. Subtracting comrak's own 4.2451 ms leaves about 1.76 ms for pulldown-cmark, which would make it roughly 1.9x faster than rushdown, not slower. The bug has been in the benchmark since the first commit.

**Why tier C:** First-party criterion benchmark with public code and the release profile in Cargo.toml; no CPU, OS or rustc version stated.

## Use it when

- You want goldmark's extension model in Rust: custom block and inline parsers, AST transformers and renderers from outside the crate
- You need an AST-based CommonMark parser that is faster than comrak or markdown-rs

## Skip it when

- Speed is the reason to switch from pulldown-cmark: no correct published comparison shows rushdown ahead of it
- You need Disallowed Raw HTML filtering from GFM, which rushdown does not implement

## How it is fast

Block and inline scanning uses a re2rust-generated state machine and memchr, and the AST lives in an arena of nodes addressed by index rather than individually allocated boxes.

## What it costs

- About 315 unsafe occurrences in the generated scanner, plus a few dozen elsewhere
- Pre-1.0 with frequent breaking changes: ten minor releases, 0.9.0 to 0.19.0, between March and November 2026

## Problems with the evidence

- The pulldown-cmark benchmark closure renders the input with pulldown-cmark and then with comrak; the README numbers come from that code (unchanged since the initial commit)
- The 1.76 ms figure for pulldown-cmark is a subtraction of two separately measured means, so it is approximate; ferromark's independent reports likewise have pulldown-cmark about 2.2x faster than comrak (derived from page data)
- One input file, one unnamed machine, no toolchain version
- The cmark and goldmark rows come from separate C and Go programs, not the same harness
- An independent in-process run by the author of the competing sparkdown (README as of June 2026, Apple Mac Studio, the same 200 KB CommonMark spec fixture) timed rushdown at 1.36 ms against 0.68 ms for pulldown-cmark and 2.00 ms for comrak, so pulldown-cmark was 2.0x faster than rushdown, in line with the corrected reading of rushdown's own benchmark; the rushdown timing code is not in sparkdown's repository (ratio derived from page data).

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> **Performance.**  rushdown is one of the fastest CommonMark parser Rust implementations compared to
>
> — [github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35…](https://github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35cda/README.md)

> rushdown                time: 3.3427 ms markdown-rs             time: 89.692 ms comrak                  time: 4.2451 ms pulldown-cmark          time: 6.0037 ms
>
> — [github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35…](https://github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35cda/README.md)

> c.bench_function(&bname("pulldown-cmark"), |b| {             b.iter(|| {                 let parser = pulldown_cmark::Parser::new(s.as_str());                 let mut html_output = String::new();                 pulldown_cmark::html::push_html(&mut html_output, parser);                 comrak::markdown_to_html(s.as_str(), &comrak::Options::default());
>
> — [github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35…](https://github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35cda/benches/benchmarks.rs)

> c.bench_function(&bname("comrak"), |b| {             b.iter(|| {                 comrak::markdown_to_html(s.as_str(), &comrak::Options::default());
>
> — [github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35…](https://github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35cda/benches/benchmarks.rs)

> [profile.release] opt-level = 3 debug = false lto = true codegen-units = 1
>
> — [github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35…](https://github.com/yuin/rushdown/blob/01d88a36ec781476c52e71269e2adc9487e35cda/Cargo.toml)

> name = "pulldown-cmark" version = "0.13.0"
>
> — [github.com/yuin/rushdown/blob/1cfaf9e3c218bec13a32a037b044afe48aabf…](https://github.com/yuin/rushdown/blob/1cfaf9e3c218bec13a32a037b044afe48aabf211/Cargo.lock)

> name = "comrak" version = "0.50.0"
>
> — [github.com/yuin/rushdown/blob/1cfaf9e3c218bec13a32a037b044afe48aabf…](https://github.com/yuin/rushdown/blob/1cfaf9e3c218bec13a32a037b044afe48aabf211/Cargo.lock)

> | Native | pulldown-cmark | 57/57 | 2.35× | 2.43× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/README.md)

> | Native | Comrak | 57/57 | 5.10× | 5.51× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/README.md)

> On the CommonMark spec itself (`tests/fixtures/data.md`, ~200 KB — the same fixture `cmark` and rushdown benchmark on), default build, Apple Mac Studio, measured in process:
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> | pulldown-cmark               |     0.68 ms |    1.16× |
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> | rushdown (cached)            |     1.36 ms |    2.31× |
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

> | comrak                       |     2.00 ms |    3.45× |
>
> — [github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c2…](https://github.com/momiji-rs/sparkdown/blob/6c0726d118b400b8ba4739cdca486c28748910fd/README.md)

</details>
