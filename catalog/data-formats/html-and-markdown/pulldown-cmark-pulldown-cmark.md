# pulldown-cmark (CommonMark pull parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust's default CommonMark parser: renders Markdown to HTML 1.05x-1.8x faster than md4c (C) and about 3.8x faster than comrak, though ferromark is now 2.3x-2.7x faster still.

| | |
|---|---|
| **Beats** | md4c (the fast C CommonMark parser, commit 65c6c9d) rendering to HTML; comrak (the Rust port of GitHub's cmark-gfm) in the July 2026 run |
| **Claimed result** | Claimed: Fast; a bare minimum of allocation and copying, with no numbers. Throughput relative to ferromark v2 (higher is faster), fresh parse and render of the 14 documents all six engines agree on: pulldown-cmark 0.42× vs md4c 0.24× on AMD EPYC, 0.37× vs 0.21× on Apple M1 Pro; on the 50 documents five engines agree on: 0.40× vs 0.31× and 0.37× vs 0.28×. July 2026 Apple Silicon run, CommonMark 5 KB: pulldown-cmark 254.5 MiB/s, md4c 243.1 MiB/s, comrak 67.9 MiB/s; 50 KB: 275.2, 253.3 and 71.8 MiB/s. pulldown-cmark 1.3x-1.8x (September, fresh) and 1.05x-1.09x (July) faster than md4c and 3.7x-3.8x faster than comrak (ratios derived from page data) |
| **Workload** | Markdown to HTML with GFM tables, strikethrough and task lists: 57 frozen real-world documents (37 to 113,609 bytes) scored on the subsets whose HTML all engines agree on, fresh parser per call (September 2026); synthetic wiki-style 5 KB and 50 KB CommonMark documents with output buffers reused (July 2026). |
| **Metric** | throughput relative to ferromark v2; MiB/s |
| **Hardware** | AMD EPYC 7763 (4 vCPU GitHub-hosted runner); Apple M1 Pro (MacBook Pro); Apple Silicon M-series for the July 2026 run |
| **OS** | Linux 6.17 (Ubuntu 24.04 runner); macOS 27.0 |
| **Toolchain** | rustc 1.99.0-nightly (2026-07-19), opt-level 3, fat LTO, codegen-units 1, target-cpu=generic; md4c built with clang 18.1.3 (Linux) and Apple clang 21; all engines allocate through mimalloc |
| **Measured** | 2026-09-24 |
| **Last commit** | 2026-11-30 |
| **Platforms** | portable; optional simd feature for x86-64 |
| **Install** | cargo add pulldown-cmark |
| **Links** | [repository](https://github.com/pulldown-cmark/pulldown-cmark) · [documentation](https://docs.rs/pulldown-cmark) · [benchmark](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/README.md) |

## Verdict

The README's "Fast" holds against C: in ferromark's pinned September 2026 comparisons pulldown-cmark 0.13.4 rendered Markdown to HTML 1.3x-1.8x faster than md4c on both an AMD EPYC and an Apple M1 Pro, and the July 2026 Apple Silicon run had it 1.05x-1.09x ahead of md4c and 3.7x-3.8x ahead of comrak. The newer ferromark beats it by about 2.3x-2.7x.

**Why tier A:** Public harness with pinned engine versions, the CPU, rustc, clang and build flags stated; run by a competing parser's author, independent of pulldown-cmark.

## Use it when

- You render Markdown to HTML in Rust and want a fast, spec-compliant parser with source ranges and an event stream you can filter or rewrite.
- You are considering binding md4c or cmark from C for speed: pulldown-cmark was already faster than md4c in both 2026 runs.

## Skip it when

- Markdown rendering throughput is the bottleneck and HTML output is all you need: ferromark was 2.32x-2.41x faster on EPYC and 2.35x-2.72x faster in its other runs.
- You need a mutable AST or GFM-exact output (autolink literals, cmark-gfm compatibility): comrak is slower but closer to GitHub's renderer.

## How it is fast

It is a pull parser: a first pass finds the block structure, and inline markup is resolved as the caller drives the event iterator, so there is no full document tree for HTML rendering to walk. Events hand out text as slices borrowed from the input (CowStr) rather than copies, keeping allocation to a minimum, and an opt-in simd feature speeds up scanning for special characters. comrak, by contrast, builds an arena AST of every node before rendering.

## What it costs

- No mutable AST: transformations are done on the event stream.
- Writing HTML straight to an unbuffered writer is slow because of many tiny writes; the README recommends buffering.

## Problems with the evidence

- Both runs were published by ferromark's author; the harness pins every engine and checks byte-identical HTML, but ferromark's own lead is the headline, not pulldown-cmark's.
- Relative scores only: the reports say absolute times on the shared GitHub runner are not comparable with other runs.
- md4c is a callback renderer configured through the harness's adapter; cmark (the reference C library) itself is not in these runs.
- The July 2026 figures are from one Apple Silicon machine with output buffers reused; the report notes x86-64 ordering was not re-measured for that table.

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> Fast; a bare minimum of allocation and copying
>
> — [github.com/pulldown-cmark/pulldown-cmark/blob/a9dc6d93641238c5256e6…](https://github.com/pulldown-cmark/pulldown-cmark/blob/a9dc6d93641238c5256e6e7a6a6ed072483c6e5e/README.md)

> Safe; written in pure Rust with no unsafe blocks (except in the opt-in SIMD feature)
>
> — [github.com/pulldown-cmark/pulldown-cmark/blob/a9dc6d93641238c5256e6…](https://github.com/pulldown-cmark/pulldown-cmark/blob/a9dc6d93641238c5256e6e7a6a6ed072483c6e5e/README.md)

> AMD EPYC 7763 64-Core Processor
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/README.md)

> | Engine | Fresh, 14 agreeing across six | Reuse, same 14 | Fresh, 50 agreeing across five | Reuse, same 50 |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/README.md)

> | md4c | 0.24× | 0.20× | 0.31× | 0.29× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/README.md)

> | pulldown-cmark | 0.42× | 0.36× | 0.40× | 0.39× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/README.md)

> | pulldown-cmark | 24 | 2.32× | 2.41× | 2.26× | 2.29× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/README.md)

> 57 documents (37–113,609 UTF-8 bytes)
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/README.md)

> Apple M1 Pro (MacBook Pro), 10 cores, macOS 27.0
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-macos-arm64/README.md)

> | md4c | 0.21× | 0.18× | 0.28× | 0.26× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-macos-arm64/README.md)

> | pulldown-cmark | 0.37× | 0.34× | 0.37× | 0.36× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-macos-arm64/README.md)

> | md4c | `65c6c9d72cebd9a731aaa5597414ce04d9ea5de3` |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/PROVENANCE.md)

> | pulldown-cmark | 0.13.4 from the seeded lock |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/PROVENANCE.md)

> Rust: `rustc 1.99.0-nightly (9f36de775 2026-07-19)`, LLVM 22.1.8
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/PROVENANCE.md)

> C/C++: `Ubuntu clang version 18.1.3 (1ubuntu1)`.
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/PROVENANCE.md)

> "rustflags": "-C target-cpu=generic",   "optimization": {     "opt_level": 3,     "lto": "fat",     "codegen_units": 1,
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-09-24-native-linux-x86-64/build.json)

> Numbers, not adjectives. Apple Silicon (M-series), July 2026.
>
> — [github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0b…](https://github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0bf672b64034ee26ab2f/README.md)

> | pulldown-cmark | 254.5 MiB/s | 0.98x |
>
> — [github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0b…](https://github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0bf672b64034ee26ab2f/README.md)

> | md4c (C) | 243.1 MiB/s | 0.94x |
>
> — [github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0b…](https://github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0bf672b64034ee26ab2f/README.md)

> | comrak | 67.9 MiB/s | 0.26x |
>
> — [github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0b…](https://github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0bf672b64034ee26ab2f/README.md)

> | pulldown-cmark | 275.2 MiB/s | 0.98x |
>
> — [github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0b…](https://github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0bf672b64034ee26ab2f/README.md)

> | md4c (C) | 253.3 MiB/s | 0.90x |
>
> — [github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0b…](https://github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0bf672b64034ee26ab2f/README.md)

> | comrak | 71.8 MiB/s | 0.26x |
>
> — [github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0b…](https://github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0bf672b64034ee26ab2f/README.md)

> **CommonMark 5 KB** (wiki-style, mixed content with tables)
>
> — [github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0b…](https://github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0bf672b64034ee26ab2f/README.md)

> **CommonMark 50 KB** (same style, scaled)
>
> — [github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0b…](https://github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0bf672b64034ee26ab2f/README.md)

> pulldown-cmark 0.13.4, comrak 0.53, md4c @ 65c6c9d.
>
> — [github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0b…](https://github.com/sebastian-software/ferromark/blob/5a10ddd64914f098b1cf0bf672b64034ee26ab2f/README.md)

</details>
