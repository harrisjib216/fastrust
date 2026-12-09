# @stll/aho-corasick (BurntSushi's aho-corasick for Node.js and Bun, against pure-JS Aho-Corasick packages)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Node-API bindings to the aho-corasick crate behind ripgrep, 13x to 30x faster than the best pure-JavaScript Aho-Corasick packages.

| | |
|---|---|
| **Beats** | The fastest of four pure JavaScript/TypeScript Aho-Corasick packages: modern-ahocorasick, ahocorasick, @monyone/aho-corasick and @tanishiking/aho-corasick |
| **Claimed result** | Bun 1.3.12 on macOS 26.4.1 (Darwin arm64): bible.txt (4.0 MB, 20 terms) 2.27 ms against 69.25 ms (30.5x); world192.txt (2.5 MB, 20 terms) 1.55 ms against 41.88 ms (26.9x); E.coli (4.6 MB, 16 codons) 0.83 ms against 11.00 ms (13.3x); single-pattern bible.txt 0.67 ms against 20.10 ms (29.9x) |
| **Workload** | Finding all non-overlapping matches of 16 to 20 patterns in Canterbury corpus files |
| **Metric** | time per search |
| **Hardware** | Apple Silicon Mac (Darwin arm64; model not stated) |
| **OS** | macOS 26.4.1 |
| **Toolchain** | Bun 1.3.12; @stll/aho-corasick 2.x on napi-rs 3 |
| **Measured** | 2026-04-17 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Node.js and Bun native addon; @stll/aho-corasick-wasm for browsers |
| **Install** | npm install @stll/aho-corasick |
| **Links** | [repository](https://github.com/stella/aho-corasick) · [documentation](https://www.npmjs.com/package/@stll/aho-corasick) · [benchmark](https://github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b32aa2a9cf3/README.md) |

## Verdict

On public corpora with match counts checked across libraries, the Rust binding beat the best pure-JS Aho-Corasick by 13x to 30x. The comparison leaves out RegExp alternation and indexOf loops, the built-in ways most JavaScript code does this.

**Why tier C:** First-party run from a checked-in harness on public corpora, with Bun and macOS versions stated but no CPU model, and Bun rather than Node.js.

## Use it when

- You search large texts for many fixed strings at once from Node.js or Bun
- You are on one of the pure-JS Aho-Corasick packages

## Skip it when

- You search short strings or a handful of patterns, where a single RegExp alternation or indexOf may be enough (not measured)
- You need it in a browser without loading WebAssembly

## How it is fast

BurntSushi's aho-corasick builds a DFA or contiguous NFA and, for small pattern sets like these, can search with SIMD prefilters (its packed Teddy searcher) that skip most of the haystack without stepping the automaton. The pure-JS packages walk a trie one character at a time with object or Map lookups.

## What it costs

- A native addon per platform; the browser build is a separate WebAssembly package
- Strings cross the Node-API boundary, which costs on very small haystacks

## Problems with the evidence

- The baseline is other Aho-Corasick libraries, not RegExp alternation or String.prototype.indexOf, which most code uses
- Measured on Bun only; Node.js numbers are not given
- No CPU model

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> [NAPI-RS](https://napi.rs/) bindings to the Rust [aho-corasick](https://github.com/BurntSushi/aho-corasick) crate for Node.js and Bun.
>
> — [github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b3…](https://github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b32aa2a9cf3/README.md)

> The harness compares multiple JS/TS implementations on public corpora and verifies equal match counts across libraries.
>
> — [github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b3…](https://github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b32aa2a9cf3/README.md)

> - runtime: Bun `1.3.12` - platform: macOS `26.4.1` (`Darwin arm64`)
>
> — [github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b3…](https://github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b32aa2a9cf3/README.md)

> | `bible.txt`, `4.0 MB`, `20` terms    | `2.27 ms`            | `69.25 ms`                 | `30.5x`  | | `world192.txt`, `2.5 MB`, `20` terms | `1.55 ms`            | `41.88 ms`                 | `26.9x`  | | `E.coli`, `4.6 MB`, `16` codons      | `0.83 ms`            | `11.00 ms`                 | `13.3x`  | | `bible.txt`, single-pattern baseline | `0.67 ms`            | `20.10 ms`              …
>
> — [github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b3…](https://github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b32aa2a9cf3/README.md)

> - [modern-ahocorasick](https://www.npmjs.com/package/modern-ahocorasick) — pure JS, ESM/CJS - [ahocorasick](https://www.npmjs.com/package/ahocorasick) — pure JS - [@monyone/aho-corasick](https://www.npmjs.com/package/@monyone/aho-corasick) — pure TS - [@tanishiking/aho-corasick](https://www.npmjs.com/package/@tanishiking/aho-corasick) — pure TS
>
> — [github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b3…](https://github.com/stella/aho-corasick/blob/69ed1e611bdff479bb00dd2dabe54b32aa2a9cf3/README.md)

</details>
