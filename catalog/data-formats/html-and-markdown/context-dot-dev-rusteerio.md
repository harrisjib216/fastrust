# Rusteerio (Cheerio API on a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (napi) with a JavaScript API` · `MIT` · 🟢 active

> Drop-in Cheerio replacement whose parsing, selectors and serialization run in Rust; about 4x Cheerio's single-core extraction rate, 2.2x on a fuller pipeline.

| | |
|---|---|
| **Beats** | Cheerio 1.2.0 (Node.js) |
| **Claimed result** | Parse and extract, 3,000 Common Crawl pages, one CPU: Cheerio 92 pages/s, Rusteerio 364 (worker pool) or 415 (extractAll); 16 CPUs: 588 vs 1,760. Full pipeline on 5,000 pages: Cheerio 22.5 seconds, Rusteerio 10.2 seconds, "a 2.22× speedup"; per-page 10th/50th/90th percentile 1.26× / 1.64× / 2.20×. |
| **Workload** | Common Crawl pages: (a) load plus title, meta description, links, h1-h3 text and image count; (b) a full extraction pipeline that also walks the DOM, removes scripts and styles, and returns text and serialized HTML. Network fetching excluded; outputs checked equal. |
| **Metric** | pages per second; total time |
| **Hardware** | AMD Ryzen 9 9950X VMs (16 vCPU/32 GB for the 3,000-page runs, 8 vCPU/16 GB for the 5,000-page run) |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | Node 24.18.1; native addon built with Rust 1.99.0 (thin LTO, codegen-units 1) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Node.js 20.19+ on macOS, Linux and Windows (prebuilt native binaries) |
| **Install** | npm install rusteerio, then import it in place of cheerio |
| **Links** | [repository](https://github.com/context-dot-dev/rusteerio) · [benchmark](https://www.context.dev/blog/introducing-rusteerio) |

## Verdict

On 3,000 Common Crawl pages pinned to one CPU it extracted 364 pages/s against Cheerio's 92 (about 4x), and a fuller 5,000-page pipeline took 10.2 s against 22.5 s (2.22x) with identical output on every page. The gain narrows with more cores (3.0x at 16 CPUs) and per-page (median 1.64x), and parse5 alone was within 1.6x on one CPU.

**Why tier A:** Benchmarks, corpus builder and raw results are in the repository with CPU, VM size, Node 24.18.1 and Rust 1.99.0 builds stated; medians across three VMs. First-party (Context.dev built it for its scraper).

## Use it when

- Node.js scrapers or HTML pipelines built on Cheerio where parsing and extraction CPU dominate

## Skip it when

- Many cores with extractAll: it stopped scaling at about 8 CPUs, where parse5 was faster at 16
- You only need a spec-compliant parser: parse5 was within 1.6x on one CPU

## How it is fast

Parsing, selector matching, DOM mutation and serialization run in a native Rust addon rather than JavaScript, and an extractAll path batches whole extraction jobs to avoid per-call crossings of the native bridge; the JavaScript API is unchanged.

## What it costs

- Native binaries per platform instead of pure JavaScript

## Problems with the evidence

- First-party benchmark by the company that ported it for its own workload
- The gain shrinks to 3.0x at 16 CPUs and to a 1.64x per-page median on the full pipeline
- The 3,000-page blog runs measured Rusteerio 1.1.6; the current release is 2.0.0

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Parse and extract on 3,000 Common Crawl pages, with both libraries in the same worker-pool harness pinned to one CPU.
>
> — [context.dev/blog/introducing-rusteerio](https://www.context.dev/blog/introducing-rusteerio)

> Medians across three Linux VMs: AMD Ryzen 9 9950X, 16 vCPUs, 32 GB RAM, Ubuntu 24.04, Node 24.18.1.
>
> — [context.dev/blog/introducing-rusteerio](https://www.context.dev/blog/introducing-rusteerio)

> Cheerio 92
>
> — [context.dev/blog/introducing-rusteerio](https://www.context.dev/blog/introducing-rusteerio)

> Rusteerio 364
>
> — [context.dev/blog/introducing-rusteerio](https://www.context.dev/blog/introducing-rusteerio)

> We also compared a full processing pipeline on 5,000 Common Crawl pages
>
> — [context.dev/blog/introducing-rusteerio](https://www.context.dev/blog/introducing-rusteerio)

> While Cheerio took 22.5 seconds , Rusteerio took 10.2 seconds , which is a 2.22× speedup .
>
> — [context.dev/blog/introducing-rusteerio](https://www.context.dev/blog/introducing-rusteerio)

> | **rusteerio** · extractAll | **415** | **1,390** | **1.7 GB** | **92.7%** | **20/22** | **1** |
>
> — [github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81…](https://github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81d1206c47c571e26/README.md)

> | **rusteerio** · worker pool | **364** | **1,760** | **3.9 GB** | **92.7%** | **20/22** | **1** |
>
> — [github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81…](https://github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81d1206c47c571e26/README.md)

> | cheerio · worker pool | 92 | 588 | 7.2 GB | 92.5% | 17/22 | 23 |
>
> — [github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81…](https://github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81d1206c47c571e26/README.md)

> | parse5 · worker pool | 267 | 1,557 | 5.6 GB | 92.5% | 6/22 | 2 |
>
> — [github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81…](https://github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81d1206c47c571e26/README.md)

> | Per-page speedup, 10th / 50th / 90th percentile | 1.26× / 1.64× / 2.20× |
>
> — [github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81…](https://github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81d1206c47c571e26/README.md)

> With `extractAll`, rusteerio stops scaling at about 8 CPUs
>
> — [github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81…](https://github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81d1206c47c571e26/README.md)

> Both that baseline and the final native addon were built with Rust 1.99.0 and Cargo 1.99.0
>
> — [github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81…](https://github.com/context-dot-dev/rusteerio/blob/831b40876a15475986d52ea81d1206c47c571e26/bench/README.md)

</details>
