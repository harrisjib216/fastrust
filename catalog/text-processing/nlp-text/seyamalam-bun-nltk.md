# bun_nltk (NLTK port for Bun/Node.js with a Rust native and WASM core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (native library and WASM) with a TypeScript API` · `Apache-2.0` · 🟢 active

> A Rust/WASM-backed NLTK port for Bun and Node.js that streams bounded-vocabulary frequency counts about 10x faster than Python NLTK, but predicts with decision trees about 20x slower.

| | |
|---|---|
| **Beats** | Python NLTK 3.10.3 (FreqDist and bigrams streaming; the feature decision tree classifier), and the package's own TypeScript implementation for token counting |
| **Claimed result** | docs/BENCHMARKING.md: at 1 GiB 'native streaming's median measured operation time was 14.11 s versus NLTK's 120.31 s (8.53×)'; 'Bun WASM streaming took 11.731 s versus NLTK's 119.003 s (10.14×)', Node WASM 11.633 s (10.23×); at 64 MiB Bun streaming 0.646 s vs NLTK 6.531 s (10.11× faster); feature tree, 12,000 rows: training 28.71 ms Bun / 24.22 ms Node vs 73.41 ms Python (2.56×/3.03× faster), but 3,000 predictions 5.63/6.35 ms vs Python's 0.30 ms. README: token counting 1.67 ms native vs 16.83 ms TypeScript (10.06×). |
| **Workload** | Streaming word frequency distribution plus bigrams over seeded ASCII input from 1 KiB to 1 GiB built by repeating a 1 MiB block over 128 words (three fresh processes per size), compared with NLTK FreqDist/bigrams; feature decision-tree training and prediction on 60-12,000 balanced rows against NLTK's DecisionTreeClassifier; token counting on 1.3 MB. |
| **Metric** | median operation time and peak RSS |
| **Hardware** | 12th Gen Intel Core i3-1215U (8 threads), 24 GB |
| **OS** | Linux 7.0.0-38-generic x64 |
| **Toolchain** | Bun 1.4.2, Python NLTK 3.10.3; Rust release profile opt-level 3, LTO, codegen-units 1 (rustc version not stated) |
| **Measured** | 2026-10-20 |
| **Last commit** | 2026-11-15 |
| **Platforms** | Bun and Node.js; prebuilt native libraries for Linux x64, macOS arm64 and Windows x64, WASM elsewhere including browsers |
| **Install** | npm install bun_nltk |
| **Links** | [repository](https://github.com/Seyamalam/bun_nltk) · [documentation](https://www.npmjs.com/package/bun_nltk) · [benchmark](https://github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b3e90f83d/docs/BENCHMARKING.md) |

## Verdict

The large wins are real but narrow: on a 1 GiB stream that repeats a 128-word vocabulary, Bun WASM streaming took 11.731 s against NLTK's 119.003 s (10.14x) and native 14.11 s against 120.31 s (8.53x), and decision-tree training at 12,000 rows was 2.56x/3.03x faster. But 3,000 decision-tree predictions took 5.63/6.35 ms against Python's 0.30 ms (roughly 19-21x slower, derived from page data), tiny 1 KiB workloads were slower, the native and Python streaming operations are not identical, and the 10.06x token-counting claim cites an artifact that is not in the repository. The authors say themselves that no universal speed claim follows.

**Why tier A:** Runnable harness and raw JSON artifacts in the repository recording the machine (12th Gen Intel Core i3-1215U, Linux 7.0), Bun version, NLTK version and file hashes; release profile (LTO, codegen-units=1) in Cargo.toml. First-party, and the rustc version is not recorded.

## Use it when

- You need NLTK-style frequency distributions or n-gram counts over large text from JavaScript
- You want NLTK-compatible algorithms without running Python

## Skip it when

- You do many small calls (1 KiB inputs, per-row predictions), where marshaling makes it slower than TypeScript or Python
- Your vocabulary grows without bound: the native streaming hash API can collide and WASM memory grows with distinct keys

## How it is fast

Tokenizing and counting run in compiled Rust (native via FFI, or WASM) over byte chunks with hash maps of n-grams, instead of Python objects per token; streaming keeps memory bounded by distinct keys rather than input size.

## What it costs

- About 15.5 MB unpacked package with bundled models
- Per-call marshaling cost into native/WASM

## Problems with the evidence

- The scale workloads repeat a 128-word vocabulary; vocabulary-growth runs show native using slightly more memory than Python
- Native streaming also computes conditional tags, so the native and NLTK operations are not identical
- The README's 10.06x token-counting figure cites artifacts/native-host-linux-x64.json, which is not in the repository
- The 1 GiB run was recorded against a dirty Rust worktree and pre-cleanup binaries
- Baseline is Python NLTK, not a JavaScript NLP package such as natural or wink-nlp

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> At 1 GiB, native streaming's median measured operation time was 14.11 s versus NLTK's 120.31 s (8.53×); peak RSS was 74.46 MiB versus 81.07 MiB (8.2% lower).
>
> — [github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b…](https://github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b3e90f83d/docs/BENCHMARKING.md)

> At 1 GiB, Bun WASM streaming took 11.731 s versus NLTK's 119.003 s (10.14×), with 45.72 MiB peak RSS versus 81.02 MiB (43.6% lower). Node WASM took 11.633 s (10.23×) and used 81.82 MiB, about 1% more RSS than Python.
>
> — [github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b…](https://github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b3e90f83d/docs/BENCHMARKING.md)

> operation time was 0.646 s versus NLTK's 6.531 s (10.11× faster).
>
> — [github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b…](https://github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b3e90f83d/docs/BENCHMARKING.md)

> At 12,000 rows, binary training took 28.71 ms in Bun and 24.22 ms in Node versus 73.41 ms in Python (2.56×/3.03× faster). However, 3,000 predictions took 5.63/6.35 ms versus Python's 0.30 ms, and peak RSS was 69.42/91.35 MiB versus 59.63 MiB.
>
> — [github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b…](https://github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b3e90f83d/docs/BENCHMARKING.md)

> Datasets repeat a seeded 1 MiB ASCII block over 128 words. This measures input-size scaling with bounded vocabulary, not worst-case vocabulary growth.
>
> — [github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b…](https://github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b3e90f83d/docs/BENCHMARKING.md)

> Tiny 1 KiB Rust workloads were slower in operation time.
>
> — [github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b…](https://github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b3e90f83d/docs/BENCHMARKING.md)

> | Native token counting, 1.3 MB / 225k tokens | 1.67 ms native vs 16.83 ms TypeScript median (10.06×; 95% CI 7.74–12.94×) | `artifacts/native-host-linux-x64.json` |
>
> — [github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b…](https://github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b3e90f83d/README.md)

> "cpu": "12th Gen Intel(R) Core(TM) i3-1215U",
>
> — [github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b…](https://github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b3e90f83d/artifacts/large-stream-scale-matrix.json)

> "bunVersion": "1.4.2",
>
> — [github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b…](https://github.com/Seyamalam/bun_nltk/blob/6cdf2760537ee6e3de7f01109178fe3b3e90f83d/artifacts/large-stream-scale-matrix.json)

</details>
