# mdream (HTML to Markdown, Rust engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (and TypeScript)` · `MIT` · 🟢 active

> HTML-to-Markdown converter with a single-pass Rust engine; 6x to 10x faster than htmd and html2md in its own tables, but the "fastest" claim skips fast_html2md.

| | |
|---|---|
| **Beats** | The htmd and html2md crates (with html2md-rs, mdka and html_to_markdown alongside); Turndown for JavaScript and Go html-to-markdown for the CLI |
| **Claimed result** | Native Rust, release with LTO and one codegen unit, mean per conversion: 166 KB page 0.34 ms vs 2.13 ms (htmd), 2.71 ms (html2md), 2.65 ms (mdka), 1.72 ms (html_to_markdown), html2md-rs panicked; 420 KB 0.41 ms vs 3.50, 4.25, 1.54 (html2md-rs), 3.56 and 2.72 ms; 1.8 MB 5.20 ms vs 34.4 ms (htmd), over 30 s (html2md), 35.5, 37.6 and 28.5 ms. JavaScript engine vs Turndown: 3.26 vs 11.26 ms, 6.38 vs 13.63 ms, 57.2 vs 264.3 ms. CLI through hyperfine, startup included, vs Go html2markdown: 1.4 vs 4.9 ms, 2.1 vs 5.6 ms, 10.1 vs 75.2 ms. |
| **Workload** | Convert three saved real-world pages (166 KB, 420 KB and 1.8 MB of HTML) to Markdown with each library; for the CLI row, cat file \| tool > /dev/null. |
| **Metric** | time |
| **Toolchain** | Rust release builds with opt-level 3, LTO and codegen-units = 1 (rustc version not stated); Vitest bench for JavaScript; hyperfine for the CLIs |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target; npm packages with a JavaScript engine and a NAPI Rust engine |
| **Install** | cargo add mdream |
| **Links** | [repository](https://github.com/harlan-zw/mdream) · [documentation](https://docs.rs/mdream) · [benchmark](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/README.md) |

## Verdict

In the project's own tables the Rust engine converted three real pages 3.8x to 10.4x faster than every other Rust crate measured (derived from page data), including htmd (0.34 vs 2.13 ms on 166 KB, 5.20 vs 34.4 ms on 1.8 MB). The "fastest" tagline is still not established: fast_html2md is listed as benchmarked but has no result, no machine is named, the crate versions in the doc do not match the harness, and output quality was not compared.

**Why tier C:** First-party. The Rust comparison harness and fixtures are in the repository, but it is a hand-rolled Instant loop, no CPU, OS or rustc version is given, and the documented crate versions (htmd 0.1, mdka 1.5) differ from the harness manifest (htmd 0.5.5, mdka 3.3.0).

## Use it when

- Converting many web pages to Markdown for LLM pipelines, where it was 3.8x to 10.4x faster than the other Rust crates measured
- Large pages that send html2md past 30 seconds or make html2md-rs panic
- You also need the same converter in Node.js, where its JavaScript engine beat Turndown by 2.1x to 4.6x

## Skip it when

- You need Markdown that follows a DOM-based converter's output exactly; output equivalence was not measured
- You already use fast_html2md, which the benchmark lists but does not report

## How it is fast

A single-pass, zero-dependency tokenizer writes Markdown as it reads tags, without building a DOM; htmd and html2md parse into an html5ever tree first. It can be built with profile-guided optimisation from recorded HTML.

## What it costs

- A streaming single-pass converter has less context than a DOM walk, which can matter for malformed or deeply nested HTML

## Problems with the evidence

- fast_html2md is in the list of crates compared but has no column in the results
- No CPU, OS or rustc version; the doc lists htmd 0.1, html2md-rs 0.10 and mdka 1.5 while the harness pins htmd 0.5.5, html2md-rs 0.12.2 and mdka 3.3.0
- Three fixture pages; means from a simple timing loop after three warm-up runs, no spread reported
- First-party; no independent benchmark found
- The README's native table labels its html_to_markdown column as the kreuzberg crate, but the harness's Cargo.toml builds Zed's html_to_markdown 0.1 crate, so that row is not the kreuzberg html-to-markdown-rs project

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Separate from the JavaScript benchmark, we compare mdream's Rust engine against other Rust HTML-to-Markdown crates using release-optimized builds with LTO.
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/README.md)

> | [mdream (engine-rust)](https://github.com/harlan-zw/mdream) | latest | Single-pass, zero-dependency parser | | [htmd](https://crates.io/crates/htmd) | 0.1 | | | [html2md](https://crates.io/crates/html2md) | 0.2 | Extremely slow on large inputs | | [html2md-rs](https://crates.io/crates/html2md-rs) | 0.10 | Panics on some inputs | | [mdka](https://crates.io/crates/mdka) | 1.5 | | | [html_to_markdo…
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/README.md)

> | **166 KB** | 🏆 **0.34ms** | 2.13ms *(6.3x)* | 2.71ms *(8.0x)* | 💀 panicked | 2.65ms *(7.8x)* | 1.72ms *(5.1x)* | | **420 KB** | 🏆 **0.41ms** | 3.50ms *(8.6x)* | 4.25ms *(10.4x)* | 1.54ms *(3.8x)* | 3.56ms *(8.7x)* | 2.72ms *(6.7x)* | | **1.8 MB** | 🏆 **5.20ms** | 34.4ms *(6.6x)* | 💀 >30s | 35.5ms *(6.8x)* | 37.6ms *(7.2x)* | 28.5ms *(5.5x)* |
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/README.md)

> - mdream has the shortest conversion time for every fixture in this table.
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/README.md)

> 9. **Compiled with `opt-level = 3`**: Maximum speed optimization with LTO
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/README.md)

> All crates compiled with `opt-level=3`, LTO, and single codegen unit.
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/README.md)

> | 166 KB | **3.26ms** | 11.26ms *(3.5x)* | 14.31ms *(4.4x)* | 35.19ms *(10.8x)* | | 420 KB | **6.38ms** | 13.63ms *(2.1x)* | 17.11ms *(2.7x)* | 62.10ms *(9.7x)* | | 1.8 MB | **57.2ms** | 264.3ms *(4.6x)* | 26,072ms *(456x)* | 826.7ms *(14.5x)* |
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/README.md)

> End-to-end `cat file | tool > /dev/null` via [hyperfine](https://github.com/sharkdp/hyperfine). Includes process startup overhead (~20ms for Node.js, ~1ms for Go/Rust).
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/README.md)

> | 166 KB | **1.4ms** | 26.9ms | 4.9ms | | 420 KB | **2.1ms** | 24.3ms | 5.6ms | | 1.8 MB | **10.1ms** | 34.8ms | 75.2ms *(7.5x)* |
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/README.md)

> htmd = "0.5.5" html2md = "0.2.17" html2md-rs = "0.12.2" mdka = "3.3.0"
>
> — [github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9b…](https://github.com/harlan-zw/mdream/blob/c49c81538ab4a0026ba547d2b762215b9bf4dda7/bench/rust-compare/Cargo.toml)

> Fastest HTML-to-Markdown converter.
>
> — [crates.io/api/v1/crates/mdream](https://crates.io/api/v1/crates/mdream)

</details>
