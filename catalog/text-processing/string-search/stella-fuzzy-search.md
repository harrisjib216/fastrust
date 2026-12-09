# @stll/fuzzy-search (Myers bit-parallel approximate substring search for Node.js and Bun)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Approximate substring search (within k edits, with offsets) for Node.js and Bun on a Rust Myers bit-vector engine, 16x to 34x faster than fastest-levenshtein over a sliding window.

| | |
|---|---|
| **Beats** | fastest-levenshtein (the fastest pure-JS Levenshtein distance package) run over a sliding window of the haystack |
| **Claimed result** | Bun 1.3.12 on macOS 26.4.1 (Darwin arm64), substring mode, edit distance 1-2, 5 names: Czech legal 64 KB 2.41 ms vs 80.78 ms (33.5x); Bible 4.0 MB 239.91 ms vs 3903.26 ms (16.3x); Czech news 4.8 MB 262.39 ms vs 4350.52 ms (16.6x); German news 5.5 MB 405.72 ms vs 6816.03 ms (16.8x) |
| **Workload** | Finding all approximate occurrences (edit distance 1-2, substring mode) of 5 names in legal text, the Bible and news corpora from 64 KB to 5.5 MB |
| **Metric** | time per search |
| **Hardware** | Apple Silicon Mac (Darwin arm64; model not stated) |
| **OS** | macOS 26.4.1 |
| **Toolchain** | Bun 1.3.12; @stll/fuzzy-search 1.4.x on napi-rs 3; Rust 1.100.0 pinned for CI builds |
| **Last commit** | 2026-11-19 |
| **Platforms** | Node.js and Bun native addon (napi-rs), with a WASI/WebAssembly build for browsers |
| **Install** | npm install @stll/fuzzy-search |
| **Links** | [repository](https://github.com/stella/fuzzy-search) · [documentation](https://www.npmjs.com/package/@stll/fuzzy-search) · [benchmark](https://github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12730715c2f/README.md) |

## Verdict

On four public corpora the Rust engine found names within edit distance 1-2 16x to 34x faster than fastest-levenshtein over a sliding window. The baseline is the obvious way to do approximate substring search in JS, not a tuned JS implementation of the same Myers algorithm, and fuse.js and fuzzball, also in the harness, solve a different (scoring) problem.

**Why tier C:** First-party numbers from a checked-in harness over downloadable corpora, with Bun and macOS versions stated but no CPU model, and on Bun rather than Node.js.

## Use it when

- You need to find misspelled or OCR-damaged names or terms inside long texts from Node.js or Bun, with offsets you can use for highlighting or replacement
- You currently slide fastest-levenshtein or a hand-written distance function across a document

## Skip it when

- You rank whole records by similarity (fuse.js-style scoring): that is a different problem, and the package's own README says those rows are reference points, not equivalents
- Your haystacks are a few hundred characters, where the Node-API crossing is a larger share (not measured)

## How it is fast

Myers' bit-parallel algorithm computes a whole column of the edit-distance matrix with a few word-sized bit operations and scans the haystack once, reporting every end position within k edits. The JS baseline recomputes a full Levenshtein distance for every window position, which is O(n·m²) work and a function call per window.

## What it costs

- A native addon per platform; browsers load a separate WASI build
- Matches are reported as code-point edit distances with offsets in UTF-16 units, which callers must keep in mind when normalizing text

## Problems with the evidence

- Measured on Bun only, with no CPU model
- The baseline is a naive sliding window over a distance function, not a JS implementation of Myers' algorithm
- No benchmark date is given; the README was read at the 2026-11-19 commit

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> - runtime: Bun `1.3.12` - platform: macOS `26.4.1` (`Darwin arm64`)
>
> — [github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12…](https://github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12730715c2f/README.md)

> | Czech legal, `64 KB`, `5` names  | `2.41 ms`            | `80.78 ms`                 | `33.5x`  | | Bible, `4.0 MB`, `5` names       | `239.91 ms`          | `3903.26 ms`               | `16.3x`  | | Czech news, `4.8 MB`, `5` names  | `262.39 ms`          | `4350.52 ms`               | `16.6x`  | | German news, `5.5 MB`, `5` names | `405.72 ms`          | `6816.03 ms`               | `16.8x`  |
>
> — [github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12…](https://github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12730715c2f/README.md)

> These rows are substring mode (`wholeWords: false`) with edit distance `1-2`, which is the core workload this package is designed for.
>
> — [github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12…](https://github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12730715c2f/README.md)

> - [fastest-levenshtein](https://www.npmjs.com/package/fastest-levenshtein) + sliding window — fastest JS Levenshtein distance
>
> — [github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12…](https://github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12730715c2f/README.md)

> `fuse.js` and `fuzzball` are included as reference points, not as exact drop-in equivalents.
>
> — [github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12…](https://github.com/stella/fuzzy-search/blob/58d5d5504a9cc9779d4e9618bc0ee12730715c2f/README.md)

</details>
