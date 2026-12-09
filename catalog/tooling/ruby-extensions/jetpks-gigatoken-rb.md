# gigatoken-rb (gigatoken BPE tokenizer for Ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Zero-copy Ruby bindings to the gigatoken BPE engine; tokenizes a large corpus hundreds of times faster than tiktoken_ruby or the tokenizers gem, mostly by using every core and SIMD on whole files.

| | |
|---|---|
| **Beats** | tiktoken_ruby (single-threaded per-string encode; the gem has no batch API) and ankane's tokenizers gem (encode_batch_fast), the two existing Ruby BPE tokenizers |
| **Claimed result** | Mac Studio M4 Max, OpenWebText, GPT-2 tokenizer, MB/s (median): gigatoken-rb 12,449 on the full 11.9 GB (10,519 on the 1.35 GB slice); tiktoken_ruby 30.7, tokenizers gem 10.0, tiktoken (Python) 69.7, tokenizers (Python) 5.6 on the 1.35 GB slice; README headline 340x faster than tiktoken_ruby and 1,050x faster than the tokenizers gem |
| **Workload** | Encoding an OpenWebText reconstruction split into documents with the GPT-2 (r50k_base) BPE vocabulary; gigatoken on the full 11.9 GB, the other libraries on a 1.35 GB slice |
| **Metric** | throughput (MB/s and Gtok/s, median of three runs) |
| **Hardware** | Mac Studio, Apple M4 Max, 16 cores, 128 GB RAM |
| **OS** | macOS 26 |
| **Toolchain** | Rust nightly-2026-09-18 (pinned); mimalloc with MIMALLOC_PURGE_DELAY=-1 |
| **Measured** | 2026-07-23 |
| **Last commit** | 2026-11-14 |
| **Platforms** | Precompiled gems for arm64 macOS and x86_64/aarch64 Linux; other platforms build from source with a nightly Rust toolchain |
| **Install** | bundle add gigatoken |
| **Links** | [repository](https://github.com/jetpks/gigatoken-rb) · [documentation](https://rubygems.org/gems/gigatoken) · [benchmark](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md) |

## Verdict

On a 1.35 GB OpenWebText slice with the GPT-2 vocabulary the gem tokenized at 10,519 MB/s against 30.7 MB/s for tiktoken_ruby and 10.0 MB/s for the tokenizers gem, with matching token counts, which supports the headline 340x and 1,050x. But the gem spreads one huge input over all 16 cores of an M4 Max while tiktoken_ruby runs on one, and the authors warn that documents under about 1 KB take a copy path and that many small, separate documents will land differently. Treat it as a bulk-corpus result, not a per-call one.

**Why tier C:** First-party, with machine, corpus, protocol and token counts stated, but the cross-library comparison script is not in the repository (bench/ holds only the gem's own microbenchmarks).

## Use it when

- You tokenize large corpora or files from Ruby, for dataset preparation or token counting at scale
- You can pass whole files or large documents and use the batch or packed-buffer APIs

## Skip it when

- You count tokens of short chat messages one at a time: the measured gap comes from bulk, multi-core encoding of large inputs
- You need a tokenizer gigatoken does not support, or a stable toolchain for source builds (nightly Rust is pinned)

## How it is fast

The gem hands Ruby string bytes to gigatoken without copying, releases the GVL and runs the encode on gigatoken's rayon pool, where SIMD pre-tokenization and cache-friendly BPE merging do the work; tokens come back as a packed buffer rather than a Ruby Array of Integers. tiktoken_ruby encodes one string at a time on one thread and returns Ruby Integers.

## What it costs

- Builds from source need nightly Rust
- Uses mimalloc as the extension's allocator; the authors needed MIMALLOC_PURGE_DELAY=-1 to avoid a macOS 26 crash on multi-GB frees

## Problems with the evidence

- Parallel gigatoken on 16 cores against single-threaded tiktoken_ruby
- gigatoken was measured on the full 11.9 GB in one warm process; the others on a 1.35 GB slice in fresh processes (the ratios use the slice)
- Per the authors, documents under roughly 1 KB take a copy path and many small documents will land differently
- One machine, first-party

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Measured 2026-07-23 on a Mac Studio M4 Max (16 cores, 128 GB RAM, macOS 26) against an OpenWebText reconstruction
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md)

> - The two gigatokens are measured on the full 11.9 GB — one warm process, a   discarded warmup, then the median of three timed runs.
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md)

> - The other four libraries are measured on a 1.35 GB slice of the same corpus —   three fresh processes each, median.
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md)

> On the 1.35 GB slice: 10,519.
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md)

> | tokenizers gem (ankane) | 1.35 GB | 10.0 | 0.0023 | `encode_batch_fast`, parallel across documents. | | tiktoken_ruby | 1.35 GB | 30.7 | 0.0070 | single-threaded — the gem has no batch API, only a per-string `encode`. |
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md)

> | tokenizers (Python, Hugging Face) | 1.35 GB | 5.6 | 0.0013 |
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md)

> | tiktoken (Python) | 1.35 GB | 69.7 | 0.0158 | multi-threaded batch encode across documents. |
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md)

> | **gigatoken** (this gem, Ruby, packed) | 0.958 s | **12,449** | **2.82** |
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md)

> documents under roughly a kilobyte take a copy path instead.
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md)

> A workload made of many small documents,   each already its own Ruby object, will land differently, for the reason   above.
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/docs/explanation/benchmarks.md)

> **340x faster** than the fastest existing Ruby gem (tiktoken_ruby) and **1,050x faster** than the tokenizers gem.
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/README.md)

> Mac Studio M4 Max, OpenWebText, GPT-2 tokenizer; every library produces the same tokenization
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/README.md)

> channel = "nightly-2026-09-18"
>
> — [github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32…](https://github.com/jetpks/gigatoken-rb/blob/d2ee7caf7a19604b30a6ddaab8e0f32bfd1f7de8/rust-toolchain.toml)

</details>
