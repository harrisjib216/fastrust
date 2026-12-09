# pestle / @pestle-rs/node (streaming Rust HTML extraction by CSS selector, against htmlparser2 + css-select and cheerio)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Streaming HTML extraction by CSS selector in Rust, 6.6x faster than htmlparser2 + css-select and 28x faster than cheerio on the same scrape, without building a DOM.

| | |
|---|---|
| **Beats** | htmlparser2 + css-select and cheerio (the usual JavaScript way to scrape pages by CSS selector), plus node-html-parser and linkedom |
| **Claimed result** | M-series Mac, Node 24, 9 real pages (4.2 MB), same extraction: pestle 703 MB/s (1,056 MB/s on the thread pool) against htmlparser2 + css-select 107 (6.6×), node-html-parser 110 (6.4×), linkedom 44 (16×), cheerio 25 (28×); the author's per-page read 108 ms to 14.5 ms (7.5×) |
| **Workload** | Extracting links with text, headings, images and title from 9 real Dutch venue and festival pages; and the author's crawler's full per-page read |
| **Metric** | throughput (MB/s); wall time per batch |
| **Hardware** | Apple M-series Mac (model not stated) |
| **OS** | macOS |
| **Toolchain** | Node 24, Rust stable; published build with the system allocator on macOS |
| **Measured** | 2026-10-24 |
| **Last commit** | 2026-11-03 |
| **Platforms** | Node.js addon (napi-rs) and Rust crates |
| **Install** | npm install @pestle-rs/node |
| **Links** | [repository](https://github.com/the-haus/pestle-rs) · [documentation](https://www.npmjs.com/package/@pestle-rs/node) · [benchmark](https://github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e4e65da45/docs/performance.md) |

## Verdict

The '6–28× faster than the JavaScript parsers' line matches the performance doc: on 9 real pages (4.2 MB) the same extraction runs at 703 MB/s against 110 for node-html-parser (6.4×), 107 for htmlparser2 + css-select (6.6×) and 25 for cheerio (28×); a hand-written htmlparser2 SAX handler without selectors gets within 5.0×.

**Why tier C:** First-party, scripts in the repository, but the pages are not committed and the machine is only 'an M-series Mac' with Node 24.

## Use it when

- You scrape many pages by CSS selector in Node.js with cheerio or htmlparser2
- You extract structured data (JSON-LD, microdata, RDFa) or accessibility snapshots in bulk

## Skip it when

- You need to mutate or serialize a DOM, which cheerio and linkedom provide
- You only touch a few small pages, where parser speed is irrelevant

## How it is fast

It never builds a DOM: the page is tokenized once as it streams in, elements point into the input instead of copying it, only attributes a selector can read are kept, tags become small integers, and each field is tested only on tags its selector can match.

## What it costs

- A native addon per platform
- Read-only extraction from a spec, not a general DOM API

## Problems with the evidence

- The 9 test pages are not committed, so the numbers can't be reproduced exactly
- Machine given only as an M-series Mac
- First-party benchmarks

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> **HTML read as a stream, for scrapers and AI agents.**
>
> — [github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e…](https://github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e4e65da45/README.md)

> 6–28× faster than the JavaScript parsers
>
> — [github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e…](https://github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e4e65da45/README.md)

> The tree is htmlparser2's and the matches are css-select's, so selectors mean what they mean in cheerio.
>
> — [github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e…](https://github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e4e65da45/README.md)

> Measured on an M-series Mac (Node 24, Rust stable) on 9 real Dutch venue and festival pages (4.2 MB)
>
> — [github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e…](https://github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e4e65da45/docs/performance.md)

> | **pestle** | **703** | 1,056 MB/s with `extractAsync` on the thread pool | | htmlparser2 SAX, hand-written, no selectors | 142 | pestle 5.0× faster | | node-html-parser | 110 | 6.4× | | htmlparser2 + css-select (festimap today) | 107 | 6.6× | | linkedom | 44 | 16× | | cheerio (parse5) | 25 | 28× |
>
> — [github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e…](https://github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e4e65da45/docs/performance.md)

> | 9 pages, one thread | 108 ms | 14.5 ms: **7.5×** |
>
> — [github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e…](https://github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e4e65da45/docs/performance.md)

> any pages saved in `bench/.work/` (not committed) are used.
>
> — [github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e…](https://github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e4e65da45/docs/performance.md)

> - Elements point into the input instead of copying it.
>
> — [github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e…](https://github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e4e65da45/docs/performance.md)

> license = "MIT OR Apache-2.0"
>
> — [github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e…](https://github.com/the-haus/pestle-rs/blob/e279f1ecdcd1ad1e905ef3702fa0cf7e4e65da45/Cargo.toml)

</details>
