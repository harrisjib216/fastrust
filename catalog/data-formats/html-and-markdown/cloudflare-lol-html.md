# lol_html (streaming HTML rewriter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Cloudflare's spec-following streaming HTML rewriter; a 2022 third-party run had it 4x-7.9x faster than html5ever's tokenizer with nothing to rewrite.

| | |
|---|---|
| **Beats** | html5ever's tokenizer (0.25.1 in the only published numbers), which html5ever and scraper run before tree building |
| **Claimed result** | Cloudflare's post: tag scanner typically twice as fast as LazyHTML, both scanner and lexer a few times faster than html5ever's tokenizer (chart only). tl author's run: wikipedia.html 788.91 us vs 6.2233 ms; medium-fragment.html 11.519 us vs 60.182 us; lipsum.html 5.9258 us vs 23.532 us. 7.9x, 5.2x and 4.0x (ratios derived from page data) |
| **Workload** | Pass three files through an HtmlRewriter with default Settings (no element or document handlers) writing output into a Vec, against html5ever's tokenizer with a sink that discards tokens: a ~320 KB Wikipedia article, a 4.5 KB article fragment and 12.7 KB of tagless lorem ipsum. |
| **Metric** | time |
| **Measured** | 2022-03-21 |
| **Last commit** | 2026-11-12 |
| **Platforms** | portable; C and JavaScript (wasm) bindings in the repository |
| **Install** | cargo add lol_html |
| **Links** | [repository](https://github.com/cloudflare/lol-html) · [documentation](https://docs.rs/lol_html) · [benchmark](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md) |

## Verdict

Cloudflare's post says lol_html's tag scanner and lexer are 'a few times faster' than html5ever's tokenizer but shows the numbers only in a chart. The one benchmark with numbers in text, run by tl's author, has lol_html 4x-7.9x faster than html5ever's tokenizer, but with no selectors registered, which is lol_html's fast path that skips tokenizing most content, and with 2022 versions of both crates.

**Why tier B:** The numbers come from a third party (the author of tl, a competing parser) with public criterion code and pinned versions; no hardware or toolchain stated. Cloudflare's own figures are chart-only.

## Use it when

- You rewrite or inspect HTML as it streams (proxies, edge workers, injecting or stripping tags) and do not need a DOM
- Memory per document must stay bounded regardless of page size
- You need spec-compliant tokenization but html5ever's tokenizer is your bottleneck

## Skip it when

- You need a tree to query or traverse in any order: lol_html exposes elements only as they stream past
- You only need to read a few values from known, well-formed pages, where a DOM parser such as tl may be simpler

## How it is fast

Two parsers share one input: a cheap tag scanner that only finds tag names and boundaries, and a full lexer that is switched on only where a registered CSS selector could match, so content outside every selector's scope is never tokenized. Tokens are kept as 'outlines' of byte ranges into the input and materialized lazily, tag names are compared as hashes, and selectors are compiled to a small matching VM. Output is streamed as input arrives instead of buffering a document.

## What it costs

- Streaming API only: no random access to the document, and handlers see elements once
- Not a drop-in replacement for html5ever or scraper; code that walks a tree must be restructured around selectors and callbacks

## Problems with the evidence

- The published comparison registered no handlers, so it measures the tag-scanner fast path; no published number compares lol_html with selectors and content handlers against html5ever
- Versions are lol_html 0.3.1 and html5ever 0.25.1 (March 2022); lol_html is now 3.0.3 and html5ever 0.40.1
- The third-party run was published by the author of tl, a competing parser, as part of tl's README; no hardware or toolchain is given
- Cloudflare's 2019 post gives its comparison against LazyHTML and html5ever only as a chart
- html5ever's input was split into 1024-character chunks to simulate network reads, while lol_html received the whole buffer in one write call
- lipsum.html has no tags, so that row is a pure text scan

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> LOL HTML’s tag scanner is typically twice as fast as LazyHTML and the lexer has comparable performance, outperforming LazyHTML on bigger inputs. Both are a few times faster than the tokenizer from html5ever
>
> — [blog.cloudflare.com/html-parsing-2/](https://blog.cloudflare.com/html-parsing-2/)

> Average parsing time depending on the input size - lower is better
>
> — [blog.cloudflare.com/html-parsing-2/](https://blog.cloudflare.com/html-parsing-2/)

> we realised we can skip the content that is not in this scope and not produce tokens for it.
>
> — [blog.cloudflare.com/html-parsing-2/](https://blog.cloudflare.com/html-parsing-2/)

> lol_html-wikipedia.html/lol_html-wikipedia.html   time:   [788.51 us 788.91 us 789.36 us]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> html5ever-wikipedia.html/html5ever-wikipedia.html   time:   [6.2213 ms 6.2233 ms 6.2255 ms]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> lol_html-medium-fragment.html/lol_html-medium-fragment.html   time:   [11.508 us 11.519 us 11.532 us]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> html5ever-medium-fragment.html/html5ever-medium-fragment.html   time:   [60.170 us 60.182 us 60.195 us]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> lol_html-lipsum.html/lol_html-lipsum.html   time:   [5.9172 us 5.9258 us 5.9349 us]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> html5ever-lipsum.html/html5ever-lipsum.html   time:   [23.506 us 23.532 us 23.560 us]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> let mut rewriter = HtmlRewriter::new(Settings::default(), |c: &[u8]| {
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/benches/bench.rs)

> let mut tokenizer = Tokenizer::new(Sink, Default::default());
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/benches/html5ever.rs)

> // Break the input into chunks of 1024 chars (= a few kB).
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/benches/html5ever.rs)

> html5ever = "0.25.1" lol_html = "0.3.1"
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/Cargo.toml)

</details>
