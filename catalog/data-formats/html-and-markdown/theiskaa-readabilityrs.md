# readabilityrs (Rust port of Mozilla Readability)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust port of Firefox Reader View's article extractor; 1.3x to 3.6x faster than Readability.js on pages over about 140 KB, but up to 3.7x slower on small pages.

| | |
|---|---|
| **Beats** | Mozilla Readability.js on Node.js, with the page parsed by JSDOM |
| **Claimed result** | Per-document time, readabilityrs vs Readability.js: 001 (12.2 KB) 36.34 ms vs 9.89 ms; ars-1 (54.7 KB) 40.58 ms vs 26.10 ms; medium-1 (116.8 KB) 68.49 ms vs 37.58 ms; 002 (138.9 KB) 63.99 ms vs 84.25 ms (Rust 1.3x); aclu (200.4 KB) 66.50 ms vs 93.10 ms (Rust 1.4x); nytimes-1 (301.9 KB) 58.80 ms vs 157.46 ms (Rust 2.7x); guardian-1 (1.11 MB) 74.76 ms vs 268.98 ms (Rust 3.6x); yahoo-2 (1.56 MB) 133.84 ms vs 368.21 ms (Rust 2.8x). A batch of 10 documents totalling 1.6 MB took about 556 ms vs 2.3 s. Readability.js was 3.7x, 1.6x and 1.8x faster on the three smallest pages (derived from page data). |
| **Workload** | Article extraction from saved news pages in Mozilla's Readability test suite (8 single pages from 12 KB to 1.56 MB, plus a 10-page batch); both sides include HTML parsing (scraper, which wraps html5ever, in Rust; JSDOM in Node) |
| **Metric** | time per document (ms) |
| **Hardware** | Apple Silicon (model not stated) |
| **OS** | macOS (implied by the hardware) |
| **Toolchain** | cargo bench (Criterion) for Rust; Node.js harness in benches/ for JavaScript (no versions stated) |
| **Measured** | 2026-04 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target; MSRV 1.88 |
| **Install** | cargo add readabilityrs |
| **Links** | [repository](https://github.com/theiskaa/readabilityrs) · [documentation](https://docs.rs/readabilityrs) · [benchmark](https://github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35bedc3e28219dca/README.md) |

## Verdict

The README's own table has Readability.js faster on the three pages up to 117 KB (3.7x faster on a 12 KB page) and readabilityrs faster from 139 KB upward, by 1.3x to 3.6x. The win is real for large pages but the README is upfront that small pages go the other way.

**Why tier C:** First-party; both harnesses are in the repository (a Criterion bench for Rust, a Node script for JavaScript), but the hardware is given only as Apple Silicon and no rustc, Node, JSDOM or Readability.js versions are stated.

## Use it when

- You extract articles from large pages (hundreds of KB and up) in a Rust service and want to avoid running Node with JSDOM
- You want Readability-style extraction plus Markdown output in one Rust dependency

## Skip it when

- Most of your pages are small (under about 120 KB), where Readability.js was faster in the author's runs
- You need byte-for-byte parity with Readability.js output: the README lists 11 of Mozilla's 130 test cases where it differs

## How it is fast

A native HTML parser and DOM avoid JSDOM's cost of building a full JavaScript DOM, which grows with page size; on small pages a fixed per-document cost in the Rust implementation dominates and V8 with JSDOM wins.

## What it costs

- A port can drift from upstream Readability.js heuristics as Mozilla changes them
- Slower than the JavaScript original on small pages

## Problems with the evidence

- First-party numbers on one unnamed Apple Silicon machine with no rustc, Node or library versions
- The batch figures are rounded (about 556 ms vs 2.3 s) and the batch is a different set of pages from the per-size table
- The JavaScript time includes JSDOM, the usual way to run Readability.js outside a browser; inside Firefox, Readability runs on the browser's own DOM and that cost does not apply

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Measured against Mozilla's Readability.js on identical documents, Apple Silicon.
>
> — [github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35be…](https://github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35bedc3e28219dca/README.md)

> | 001        | 12.2 KB  | 36.34 ms  | 9.89 ms    | JS faster     | | ars-1      | 54.7 KB  | 40.58 ms  | 26.10 ms   | JS faster     | | medium-1   | 116.8 KB | 68.49 ms  | 37.58 ms   | JS faster     | | 002        | 138.9 KB | 63.99 ms  | 84.25 ms   | **Rust 1.3x** | | aclu       | 200.4 KB | 66.50 ms  | 93.10 ms   | **Rust 1.4x** | | nytimes-1  | 301.9 KB | 58.80 ms  | 157.46 ms  | **Rust 2.7x** …
>
> — [github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35be…](https://github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35bedc3e28219dca/README.md)

> The pattern is consistent: V8 and JSDOM win on small trees, and Rust pulls ahead from roughly 150 KB upward, reaching 2 to 4 times faster on documents over a megabyte. Across a batch of 10 documents totalling 1.6 MB, Rust finishes in about 556 ms against JavaScript's 2.3 s.
>
> — [github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35be…](https://github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35bedc3e28219dca/README.md)

> It passes 119 of the 130 cases in Mozilla's own test suite.
>
> — [github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35be…](https://github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35bedc3e28219dca/README.md)

> const dom = new JSDOM(html, { url });
>
> — [github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35be…](https://github.com/theiskaa/readabilityrs/blob/efe7f78450229b3c7046508a35bedc3e28219dca/benches/benchmark.js)

</details>
