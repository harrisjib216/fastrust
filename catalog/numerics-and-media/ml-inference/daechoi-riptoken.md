# riptoken (tiktoken-compatible BPE encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust with Python bindings` · `MIT` · 🟢 active

> tiktoken port with a precompiled DFA pre-tokenizer; its own runs show 2.4-6.5x tiktoken on one thread and up to 7x in batches.

| | |
|---|---|
| **Beats** | OpenAI's tiktoken from Python (version not stated), o200k_base vocabulary |
| **Claimed result** | Single thread, 32-core Sapphire Rapids: 2.36× (multilingual and emoji) to 6.54× (Rust source) tiktoken's tokens per second, English prose 5.52×; Apple Silicon: 2.52× to 6.05×. Parallel batch of 256 documents on the 32-core machine: 2.59× to 7.20×, with tiktoken's slowest of 10 runs at 9,333 ms against 777 ms for riptoken on multilingual text |
| **Workload** | Encode with the o200k_base vocabulary from Python, median of 10 runs; five corpora each built by repeating a snippet 500 to 1,200 times (pangrams, Python and Rust source, multilingual text with emoji, random-ish bytes); batch mode encodes 256 copies of each corpus in one call on rayon's pool with the GIL released. |
| **Metric** | throughput (tokens per second) |
| **Hardware** | 32-core Intel Sapphire Rapids; an Apple Silicon M-series Mac (model not stated) |
| **OS** | Linux (Sapphire Rapids); macOS |
| **Toolchain** | Python 3.12 (Linux) and 3.13 (macOS), release builds; riptoken's MSRV is Rust 1.85; rustc and tiktoken versions not stated |
| **Last commit** | 2026-07-21 |
| **Platforms** | Any Rust target; Python wheels for Linux (x86-64, aarch64), macOS and Windows |
| **Install** | cargo add riptoken, or pip install riptoken |
| **Links** | [repository](https://github.com/daechoi/riptoken) · [documentation](https://docs.rs/riptoken) · [benchmark](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md) |

## Verdict

riptoken's headline of 2.4x to 6.5x tiktoken on one thread and up to 7x in parallel batches matches its own published tables, with outputs verified byte-identical and neither side using a cache that the repeated test text could favor. The evidence is first-party only, the tiktoken version is not pinned and one machine is described only as Apple Silicon (M-series). It has no published comparison with Hugging Face tokenizers, the catalog's default.

**Why tier C:** First-party numbers from a public script with outputs verified; one machine is named (32-core Sapphire Rapids, Python 3.12) and the other only as an M-series Mac, and neither the rustc nor the tiktoken version is stated.

## Use it when

- You run tiktoken-format vocabularies (cl100k, o200k) from Python or Rust and want a drop-in encoder that is several times faster on one thread.
- You batch-encode across many cores, where tiktoken's shared regex cache contends and its tail latency grows.

## Skip it when

- You use Hugging Face tokenizer.json models or need non-BPE vocabularies: riptoken reads tiktoken-format ranks only.
- You need an independent measurement: none is published.

## How it is fast

riptoken keeps tiktoken's algorithm but compiles the stock split patterns into dense DFAs at build time with regex-automata, so there is no backtracking regex and no lazy DFA state shared between threads. It checks whether a whole piece is already a vocabulary entry before running BPE, looks up byte slices without allocating, and switches to a heap with an intrusive linked list for pieces of 500 bytes or more to avoid quadratic merging.

## What it costs

- Precompiled DFAs enlarge the binary; turning off the precompiled-dfa feature brings back a first-call warm-up.
- Ids only for tiktoken vocabularies; no offsets or Hugging Face pipeline features.

## Problems with the evidence

- The corpora are short snippets repeated hundreds of times; neither library caches pieces, so this favors neither much, but it is not natural text.
- The tiktoken version is not pinned in the benchmark, and the Mac is not identified beyond M-series.
- The parallel batch figures depend on tiktoken's thread contention on a 32-core machine; the single-thread table is the cleaner comparison.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> 2.4×–6.5× faster single-threaded and up to 7× faster in parallel batch mode with stable tail latency.
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> All benchmarks: `o200k_base` vocab, release builds, outputs verified byte-identical. Median of 10 runs.
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> ### 32-core Sapphire Rapids (Linux), Python 3.12
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> | English prose          |  40,001 |       11,606,691 |        2,101,547 | **5.52×** |
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> | Rust source code       |  88,001 |       13,354,228 |        2,042,267 | **6.54×** |
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> | Multilingual + emoji   |  85,600 |        5,491,599 |        2,322,834 | **2.36×** |
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> ### Apple Silicon (M-series), Python 3.13
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> | Multilingual + emoji   |  85,600 |        9,167,295 |        3,639,353 | **2.52×** |
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> | Rust source code       |  88,001 |       18,598,146 |        3,072,804 | **6.05×** |
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> | English prose          | 10,240,256 |       32,811,420 |       12,645,922 | **2.59×** | 1,254ms |   534ms |
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> | Multilingual + emoji   | 21,913,600 |       29,405,528 |        4,084,434 | **7.20×** | 9,333ms |   777ms |
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> Parallel batch (256 docs, rayon + GIL release)
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> Corpus("pangrams (English prose)", PANGRAMS * 1000),
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/scripts/bench.py)

> **Pre-compiled dense DFA.** Stock tiktoken patterns (`gpt2`,    `r50k_base`, `p50k_base`, `cl100k_base`, `o200k_base`) are compiled    into fully-materialized dense DFAs at build time via `regex-automata`.
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/README.md)

> rust-version = "1.85"
>
> — [github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b92…](https://github.com/daechoi/riptoken/blob/4cbddaf8824aad4d01db093ab0942e4b9239aca9/Cargo.toml)

</details>
