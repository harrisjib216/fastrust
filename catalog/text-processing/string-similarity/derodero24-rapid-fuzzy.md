# rapid-fuzzy (Rust fuzzy search on the nucleo matcher plus string metrics for Node.js and WebAssembly, against fuse.js, fuzzysort and uFuzzy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Fuzzy search and string metrics for JavaScript from a Rust core: about 180x fuse.js and 1.6x fuzzysort on 10,000 items, but slower than fuzzysort on small lists.

| | |
|---|---|
| **Beats** | fuse.js (the most-used JavaScript fuzzy search library), with fuzzysort, uFuzzy, leven, fastest-levenshtein and string-similarity also in the tables |
| **Claimed result** | Node.js v22.22.0, 4-vCPU Xeon VM: 10K items, indexed search 4,803 ops/s against fuse.js 27 ops/s and fuzzysort 2,977 ops/s (README: about 180x and 1.6x); 1K items 50,318 against fuse.js 249 but fuzzysort 54,110; 20 items 208,250 against fuzzysort 1,271,223; Levenshtein 333,490 against fastest-levenshtein 400,349 |
| **Workload** | Top-5/10 fuzzy search over generated lists of 20 to 100K items (single, rotating and type-ahead queries), and single-pair string distance calls |
| **Metric** | operations per second (Vitest bench) |
| **Hardware** | Intel Xeon @ 2.10GHz, 4 logical CPUs (shared cloud VM) |
| **OS** | Linux x64 |
| **Toolchain** | Node.js v22.22.0, release build of the napi-rs addon, Vitest bench |
| **Measured** | 2026-10-04 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Node.js 22+ native addon for macOS, Linux (glibc and musl) and Windows on x64 and arm64; WebAssembly for browsers, Deno, Bun and Cloudflare Workers |
| **Install** | npm install rapid-fuzzy |
| **Links** | [repository](https://github.com/derodero24/rapid-fuzzy) · [documentation](https://derodero24.github.io/rapid-fuzzy/) · [benchmark](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md) |

## Verdict

The '180x faster than fuse.js and 1.6x faster than fuzzysort' claim matches the 10K-item row (4,803 indexed ops/s against 27 and 2,977). The same tables show where it loses, and the README says so: fuzzysort is several times faster on 20 items and level at 1K, and fastest-levenshtein beats it on single Levenshtein calls.

**Why tier A:** Vitest bench files are in the repository; the run states date, Node.js version, CPU and core count and notes ±10% run-to-run variance. First-party, on a shared cloud VM.

## Use it when

- You search lists of ten thousand items or more in Node.js and currently use fuse.js
- You need both fuzzy search and similarity scores (Levenshtein, Jaro-Winkler, token ratios) from one library

## Skip it when

- Your lists have a few dozen items: fuzzysort and uFuzzy are faster there
- Bundle size matters most: the WebAssembly build is about 195 KB gzipped
- You need full-text document search (the README points to MiniSearch or Orama)

## How it is fast

Matching uses the nucleo matcher (from the Helix editor) in Rust, a persistent FuzzyIndex keeps prepared targets across queries, and large searches are split across every CPU core in Node.js. On tiny lists or single distance calls the cost of crossing into Rust outweighs the work, which is why fuzzysort and fastest-levenshtein win there.

## What it costs

- Native addon in Node.js, about 195 KB gzipped WebAssembly elsewhere
- Requires Node.js 22 or later

## Problems with the evidence

- The libraries match differently, so the README says the numbers compare the cost of a search, not identical work
- Shared 4-vCPU cloud VM with about ±10% run-to-run variance
- First-party benchmarks

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Fuzzy search and string similarity for JavaScript and TypeScript, powered by Rust.
>
> — [github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c…](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md)

> a persistent `FuzzyIndex` answers a query over 10,000 items in about 0.2 ms, about 180x faster than fuse.js and 1.6x faster than fuzzysort with prepared targets
>
> — [github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c…](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md)

> Measured on 2026-10-04 with Node.js v22.22.0 on linux x64 (Intel(R) Xeon(R) Processor @ 2.10GHz, 4 logical CPUs, a shared cloud VM)
>
> — [github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c…](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md)

> Numbers vary by up to about ±10% between runs; treat them as relative, not absolute.
>
> — [github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c…](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md)

> the libraries match differently, so these numbers compare the cost of a search, not identical work
>
> — [github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c…](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md)

> | Small (20 items) | 157,995 ops/s | 208,250 ops/s | 73,144 ops/s | **1,271,223 ops/s** | 383,890 ops/s | | Medium (1K items) | 3,502 ops/s | 50,318 ops/s | 249 ops/s | **54,110 ops/s** | 16,858 ops/s | | Large (10K items) | 508 ops/s | **4,803 ops/s** | 27 ops/s | 2,977 ops/s | 1,404 ops/s |
>
> — [github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c…](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md)

> | Levenshtein | 333,490 ops/s | **400,349 ops/s** | 131,383 ops/s | — |
>
> — [github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c…](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md)

> fuzzysort and uFuzzy are faster on lists of a few dozen items, and fastest-levenshtein on single Levenshtein calls, because crossing into Rust costs more than such small jobs.
>
> — [github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c…](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md)

> the WebAssembly build is about 195 KB gzipped
>
> — [github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c…](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md)

> ## License  MIT
>
> — [github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c…](https://github.com/derodero24/rapid-fuzzy/blob/5a55dcccd8e87ca6b49d20bc0b5c060df8c9f078/README.md)

</details>
