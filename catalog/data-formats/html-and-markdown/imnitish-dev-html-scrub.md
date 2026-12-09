# html-scrub (HTML sanitizing and HTML-to-Markdown for JavaScript runtimes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust (ammonia and htmd) HTML sanitizer and HTML-to-Markdown converter for JavaScript that measured 1.5x-2x faster than sanitize-html and 4x-8x faster than turndown on real pages.

| | |
|---|---|
| **Beats** | sanitize-html 2.18 and DOMPurify 3.5 on jsdom for sanitizing; turndown 7.2 and node-html-markdown 2.0 for HTML-to-Markdown |
| **Claimed result** | Node 24, Apple Silicon, time per call on 1 KB / 221 KB / 685 KB inputs. Sanitize: html-scrub native 0.019 / 3.7 / 12.6 ms, Wasm 0.027 / 5.0 / 17.0 ms, sanitize-html 0.039 / 6.1 / 19.0 ms, DOMPurify + jsdom 0.252 / 40.7 / 124.4 ms. HTML to Markdown: native 0.016 / 3.5 / 15.7 ms, Wasm 0.026 / 5.0 / 21.9 ms, turndown 0.135 / 17.4 / 60.1 ms, node-html-markdown 0.086 / 35.0 / 508.2 ms. Native is 2.1x, 1.6x and 1.5x faster than sanitize-html and 8.4x, 5.0x and 3.8x faster than turndown (derived from page data) |
| **Workload** | sanitize() and toMarkdown() on a 1 KB user comment, the MDN <a> element page (221 KB) and the Wikipedia JavaScript article (685 KB), each library with default options, repeated for 1.5 s |
| **Metric** | time per call (lower is better) |
| **Hardware** | Apple Silicon Mac (model not stated) |
| **OS** | macOS |
| **Toolchain** | Node 24; html-scrub 0.1 (ammonia 4.2, html5ever, htmd 0.6); sanitize-html 2.18.2, dompurify 3.5.0 with jsdom 31.0.1, turndown 7.2.5, node-html-markdown 2.0.0 |
| **Measured** | 2026-11-26 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Native addon for Node.js and Bun; WebAssembly for browsers, Deno and edge runtimes, picked automatically |
| **Install** | npm install html-scrub |
| **Links** | [repository](https://github.com/imnitish-dev/html-scrub) · [documentation](https://www.npmjs.com/package/html-scrub) · [benchmark](https://github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217880886ad6b1e5/README.md) |

## Verdict

On real Wikipedia and MDN pages and a 1 KB comment, the native addon sanitized 1.5x-2.1x faster than sanitize-html and 9.9x-13x faster than DOMPurify on jsdom, and converted to Markdown 3.8x-8.4x faster than turndown and 5.4x-32x faster than node-html-markdown, matching the README's 1.5-14x and 3.8-32x ranges. The Wasm build kept most of the lead.

**Why tier C:** First-party run with a public script, fixtures fetched from named URLs and a lockfile pinning the JavaScript libraries, but hardware is only 'Apple Silicon' and Node only '24'.

## Use it when

- You sanitize user HTML on a Node.js or Bun server and DOMPurify-on-jsdom or sanitize-html shows up in profiles
- You convert scraped pages to Markdown for LLM input in bulk

## Skip it when

- You sanitize in the browser, where DOMPurify uses the browser's own DOM and the jsdom cost does not apply
- You depend on sanitize-html's or turndown's exact configuration hooks and output rules

## How it is fast

Parsing uses html5ever, Servo's spec-compliant tokenizer and tree builder, and sanitizing walks that tree once with ammonia's allowlists; Markdown conversion walks the same kind of tree with htmd. All of it runs in one native or Wasm call per document. sanitize-html drives htmlparser2 with JavaScript callbacks and string building, DOMPurify needs a full jsdom DOM on the server, and turndown and node-html-markdown build and traverse a JavaScript DOM before emitting text.

## What it costs

- A native addon (or Wasm module) instead of pure JavaScript
- Fewer customisation hooks than sanitize-html's per-tag transforms or turndown's rule plugins

## Problems with the evidence

- Hardware is only 'Apple Silicon' and the Node.js minor version is not stated
- Each library ran with default settings, so allowlists and Markdown rules differ; the README says html-scrub kept slightly more content, not less
- A young project (0.1.x) maintained by one author

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> - **Fast.** Rust core: 1.5–14× faster than `sanitize-html` / `DOMPurify`, 3.8–32× faster than `turndown` / `node-html-markdown` ([benchmarks](#benchmarks)).
>
> — [github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217…](https://github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217880886ad6b1e5/README.md)

> Real pages (Wikipedia article 685 KB, MDN docs page 221 KB, 1 KB user comment). Node 24, Apple Silicon. Lower is better.
>
> — [github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217…](https://github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217880886ad6b1e5/README.md)

> | **html-scrub (native)** | **0.019 ms** | **3.7 ms** | **12.6 ms** | | html-scrub (wasm) | 0.027 ms | 5.0 ms | 17.0 ms | | sanitize-html | 0.039 ms | 6.1 ms | 19.0 ms | | DOMPurify + jsdom | 0.252 ms | 40.7 ms | 124.4 ms |
>
> — [github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217…](https://github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217880886ad6b1e5/README.md)

> | **html-scrub (native)** | **0.016 ms** | **3.5 ms** | **15.7 ms** | | html-scrub (wasm) | 0.026 ms | 5.0 ms | 21.9 ms | | turndown | 0.135 ms | 17.4 ms | 60.1 ms | | node-html-markdown | 0.086 ms | 35.0 ms | 508.2 ms |
>
> — [github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217…](https://github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217880886ad6b1e5/README.md)

> The outputs are comparable in size: html-scrub keeps slightly *more* content than `sanitize-html` and `turndown` on the same page, so the speed doesn't come from doing less.
>
> — [github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217…](https://github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217880886ad6b1e5/README.md)

> Built on [ammonia](https://github.com/rust-ammonia/ammonia) and [html5ever](https://github.com/servo/html5ever), the HTML parser from Servo.
>
> — [github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217…](https://github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217880886ad6b1e5/README.md)

> 'large (Wikipedia article)': 'https://en.wikipedia.org/wiki/JavaScript',
>
> — [github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217…](https://github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217880886ad6b1e5/bench/bench.js)

> "node_modules/sanitize-html": {       "version": "2.18.2",
>
> — [github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217…](https://github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217880886ad6b1e5/bench/package-lock.json)

> "node_modules/turndown": {       "version": "7.2.5",
>
> — [github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217…](https://github.com/imnitish-dev/html-scrub/blob/af3eb97fa19adbaf47d44fc4217880886ad6b1e5/bench/package-lock.json)

</details>
