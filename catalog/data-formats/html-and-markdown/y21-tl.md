# tl (non-spec-compliant HTML DOM parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Zero-copy HTML DOM parser that built a tree about 10x faster than html5ever tokenized the same page in its author's 2022 run, by not following the HTML spec.

| | |
|---|---|
| **Beats** | html5ever 0.25.1's tokenizer alone (no tree builder), as the benchmark ran it; scraper and html5ever's DOM add tree construction on top |
| **Claimed result** | ~320KB wikipedia.html: tl 629.78 us (496.65 MiB/s) vs html5ever tokenizer 6.2233 ms (50.276 MiB/s); lol_html 788.91 us. medium-fragment.html: tl 7.9999 us vs html5ever 60.182 us. lipsum.html (plain text, no tags): tl 531.60 ns vs html5ever 23.532 us. 9.9x, 7.5x and 44x faster than html5ever; 1.25x faster than lol_html on the Wikipedia page (ratios derived from page data) |
| **Workload** | Parse three files repeatedly from memory: a ~320 KB Wikipedia article, a 4.5 KB article fragment and 12.7 KB of lorem ipsum. tl builds its DOM with default options (simd feature on); html5ever runs only its tokenizer, fed in 1024-character chunks, with a sink that discards tokens; lol_html runs a rewriter with no handlers. |
| **Metric** | time |
| **Toolchain** | nightly rustc (tl's simd feature uses portable_simd); version and flags not stated |
| **Measured** | 2022-03-21 |
| **Last commit** | 2024-01-30 |
| **Platforms** | portable; the simd feature needs nightly |
| **Install** | cargo add tl |
| **Links** | [repository](https://github.com/y21/tl) · [documentation](https://docs.rs/tl) · [benchmark](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md) |

## Verdict

In its author's 2022 run tl built a tree from a 320 KB Wikipedia page 9.9x faster than html5ever could only tokenize it. But tl gets there by not following the HTML specification and dropping tags it considers invalid, lol_html's spec-compliant tokenizer was only 1.25x behind it in the same run, the numbers are against html5ever 0.25 (now 0.40), and the author removed the benchmark section from the README in 2024 and has not released since.

**Why tier B:** Independent rerun. tl's own numbers are a 2022 criterion run with public code and pinned versions but no CPU, OS or rustc version. In 2026 the author of the competing domq parser timed tl 0.7 against html5ever 0.40 (into its RcDom) and scraper 0.29 with a public benchmark, finding tl 5x to 9x faster, in line with the original 7.5x to 9.9x.

## Use it when

- You scrape well-formed HTML you control or know, and need a queryable tree fast
- You only need to find elements by tag, id, class or a simple selector, not browser-identical parsing

## Skip it when

- The input is arbitrary or malformed HTML: tl silently ignores tags it considers invalid, so large parts of a document can go missing
- You need the tree a browser would build (implied end tags, foster parenting, template contents): use html5ever or scraper
- You want to rewrite HTML as a stream: lol_html is spec-compliant and was within 1.25x in the same run

## How it is fast

It does not implement the HTML5 tokenizer and tree-construction state machines: it scans for markup with byte searches (16 bytes at a time with portable_simd on nightly, an unrolled stable fallback otherwise), stores nodes in a flat vector addressed by handles, and borrows tag names, attributes and text from the input instead of copying them. Id and class indexes are off by default.

## What it costs

- Not spec-compliant: invalid or unexpected markup is dropped rather than recovered the way browsers do
- The DOM borrows the input string, which must outlive it
- Unmaintained since its last release in January 2024
- The fastest path needs a nightly compiler for the simd feature

## Problems with the evidence

- The baseline is html5ever's tokenizer only; html5ever's tree builder, which scraper and markup5ever_rcdom use, does more work, so the gap to the usual default is wider than shown, but tl also does less than either
- Measured in March 2022 with tl 0.7.4, html5ever 0.25.1 and lol_html 0.3.1; html5ever is now 0.40.1 and lol_html 3.0.3, and the only newer comparison is by a competing parser
- The 0.7.8 release (January 2024) removed the benchmark section from tl's README; the numbers survive only in git history and the benchmark repository
- lipsum.html contains no tags at all, so its 44x figure measures a text scan, not HTML parsing
- First-party benchmark with no hardware or toolchain given; an earlier December 2021 table said only 'codespaces hardware'
- The author of the competing domq parser reran tl 0.7 in November 2026 (cargo bench, Apple M4 Pro): on generated markup tl parsed 326 to 462 MB/s against 51 to 54 MB/s for html5ever 0.40 building its RcDom tree, 6.4x to 8.7x, and 5.3x on text-heavy input (derived from page data); on five real pages on a GitHub Actions EPYC runner tl was 7.8x to 8.7x faster than scraper 0.29.

## Evidence

<details>
<summary>31 quotes from the sources, checked 2026-12-10</summary>

> Results for parsing a ~320KB [HTML document]
>
> — [github.com/y21/tl/blob/97a791d8e5c9d0492802a71b9250337ad506e0e6/REA…](https://github.com/y21/tl/blob/97a791d8e5c9d0492802a71b9250337ad506e0e6/README.md)

> tl¹           629.78 us       496.65 MiB/s      ❌
>
> — [github.com/y21/tl/blob/97a791d8e5c9d0492802a71b9250337ad506e0e6/REA…](https://github.com/y21/tl/blob/97a791d8e5c9d0492802a71b9250337ad506e0e6/README.md)

> lol_html      788.91 us       396.47 MiB/s      ✅
>
> — [github.com/y21/tl/blob/97a791d8e5c9d0492802a71b9250337ad506e0e6/REA…](https://github.com/y21/tl/blob/97a791d8e5c9d0492802a71b9250337ad506e0e6/README.md)

> html5ever     6.2233 ms       50.276 MiB/s      ✅
>
> — [github.com/y21/tl/blob/97a791d8e5c9d0492802a71b9250337ad506e0e6/REA…](https://github.com/y21/tl/blob/97a791d8e5c9d0492802a71b9250337ad506e0e6/README.md)

> Comparing the performance of a parser that doesn't follow the specification to one that does isn't fair and doesn't yield meaningful results, but it can be interesting to see what the theoretical difference is.
>
> — [github.com/y21/tl/blob/97a791d8e5c9d0492802a71b9250337ad506e0e6/REA…](https://github.com/y21/tl/blob/97a791d8e5c9d0492802a71b9250337ad506e0e6/README.md)

> This crate (currently) does *not* strictly follow the full specification of the HTML standard, however this usually is not a problem for most use cases.
>
> — [github.com/y21/tl/blob/604f644ada25d8aac78f423b4117932d766d6b79/REA…](https://github.com/y21/tl/blob/604f644ada25d8aac78f423b4117932d766d6b79/README.md)

> It is important to note that tl currently silently ignores tags that are invalid, sort of like browsers do. Sometimes, this means that large chunks of the HTML document do not appear in the resulting tree.
>
> — [github.com/y21/tl/blob/604f644ada25d8aac78f423b4117932d766d6b79/REA…](https://github.com/y21/tl/blob/604f644ada25d8aac78f423b4117932d766d6b79/README.md)

> html5ever-wikipedia.html/html5ever-wikipedia.html   time:   [6.2213 ms 6.2233 ms 6.2255 ms]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> tl-wikipedia.html/tl-wikipedia.html   time:   [629.01 us 629.78 us 630.59 us]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> html5ever-medium-fragment.html/html5ever-medium-fragment.html   time:   [60.170 us 60.182 us 60.195 us]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> tl-medium-fragment.html/tl-medium-fragment.html   time:   [7.9875 us 7.9999 us 8.0129 us]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> html5ever-lipsum.html/html5ever-lipsum.html   time:   [23.506 us 23.532 us 23.560 us]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> tl-lipsum.html/tl-lipsum.html   time:   [530.83 ns 531.60 ns 532.42 ns]
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> A collection of benchmarks measuring raw performance (no interaction with the final tree) of HTML parsers written in Rust.
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/README.md)

> tl = { version = "0.7.4", features = ["simd"] } html5ever = "0.25.1" lol_html = "0.3.1"
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/Cargo.toml)

> let mut tokenizer = Tokenizer::new(Sink, Default::default());
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/benches/html5ever.rs)

> // Break the input into chunks of 1024 chars (= a few kB).
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/benches/html5ever.rs)

> let _ = tl::parse(&input, tl::ParserOptions::default());
>
> — [github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818…](https://github.com/y21/rust-html-parser-benchmark/blob/c45c89871a34396d6818c73c51275241dee8ad34/benches/bench.rs)

> Benchmarked using criterion on codespaces hardware.
>
> — [github.com/y21/tl/blob/0524e1624ff65f5ad2a2c2fb2c4acd2b86519ae6/REA…](https://github.com/y21/tl/blob/0524e1624ff65f5ad2a2c2fb2c4acd2b86519ae6/README.md)

> **Generated inputs** (Apple M4 Pro, `cargo bench`):
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/README.md)

> | input | domq | [tl] | [scraper] | [html5ever]¹ |
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/README.md)

> | small (0.5 KiB) | **400 MB/s** | 395 MB/s | 53 MB/s | 48 MB/s |
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/README.md)

> | medium (21 KiB) | **491 MB/s** | 462 MB/s | 60 MB/s | 53 MB/s |
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/README.md)

> | large (420 KiB) | **512 MB/s** | 358 MB/s | 61 MB/s | 54 MB/s |
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/README.md)

> | text-heavy (547 KiB) | 7.7 GB/s | **8.5 GB/s** | 1.9 GB/s | 1.6 GB/s |
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/README.md)

> <sub>¹ into its reference `RcDom`.</sub>
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/README.md)

> | PEP index (419 KB) | 1,526 | **984** | 1,189 | 9,570 |
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/README.md)

> tl = "0.7"
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/benchmarks/Cargo.toml)

> html5ever = "0.40"
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/benchmarks/Cargo.toml)

> scraper = "0.29"
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/benchmarks/Cargo.toml)

> | table-heavy (712 KiB) | **422 MB/s** | 326 MB/s | 58 MB/s | 51 MB/s |
>
> — [github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b…](https://github.com/iamsaquib8/domq/blob/8ff6fc8899e871f95becda56ccd36c4f71b5a00c/README.md)

</details>
