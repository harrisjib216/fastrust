# llguidance (constrained decoding / structured outputs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Grammar engine for LLM structured outputs; on MaskBench it averaged 64 vs 728 microseconds per token mask against XGrammar 0.1.17 (11x) and compiled grammars in about a millisecond.

| | |
|---|---|
| **Beats** | XGrammar 0.1.17 in its default configuration (also llama.cpp grammars and Outlines Core 0.2.3), computing token masks for JSON Schema-constrained generation |
| **Claimed result** | MaskBench, single-threaded, LLGuidance vs XGrammar (times in microseconds): TBM avg 64 vs 728, p50 46 vs 9, p99 533 vs 5,687, p99.9 1,695 vs 100,267; TTFM avg 1,850 vs 27,062,414 and p50 1,037 vs 919,459. llama.cpp averaged 16,565 and Outlines 1,858 per mask. Passing schemas 8,909 vs 8,122. The benchmark summarises this as 11x faster on average, with XGrammar 4x and 11x slower at p95 and p99. |
| **Workload** | Token-mask computation (TBM) and grammar compilation (time to first mask, TTFM) for about 10k JSON Schemas with valid instances (about 2M tokens), Llama 3 tokenizer, no LLM involved |
| **Metric** | latency per mask and per grammar compile (microseconds, percentiles) |
| **Hardware** | Azure NC96ads_A100_v4 (96 threads, 48 cores, 880 GiB RAM; GPUs unused) |
| **Toolchain** | llguidance 0.7.10, xgrammar 0.1.17, llama-cpp-python 0.3.8, outlines-core 0.2.3 (Python bindings) |
| **Measured** | 2025-03-27 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Rust library with C and Python bindings; integrated in vLLM, SGLang, llama.cpp and Chromium |
| **Install** | cargo add llguidance (pip install llguidance for Python) |
| **Links** | [repository](https://github.com/guidance-ai/llguidance) · [documentation](https://docs.rs/llguidance) · [benchmark](https://github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b2629172790b968d14/maskbench/README.md) |

## Verdict

On MaskBench's 11,306 schemas, llguidance averaged 64 vs 728 microseconds per mask against XGrammar (11x), with far smaller tails and grammar compilation about 900x faster at the median. XGrammar was faster on the easy majority of masks (p50 9 vs 46), which the benchmark states openly; the claim is about average and tail latency, and it holds.

**Why tier A:** Public benchmark scripts and schema corpus, engine versions, the machine and single-threaded run constraints are stated; the benchmark is first-party (by the llguidance authors) and dated March 2025.

## Use it when

- You serve JSON Schema or grammar-constrained generation at large batch sizes, where p99 mask latency stalls the whole batch
- Schemas change per request, so grammar compilation time matters

## Skip it when

- Your schemas are simple and fixed: XGrammar was faster at the median after its precomputation
- You need JSON Schema features llguidance rejects: it had the most compile errors (2,377) in the benchmark, though few validation errors

## How it is fast

An Earley parser over a lazily built lexer based on derivatives of regular expressions (derivre), and mask computation by walking a token trie; a 'slicer' optimization reuses precomputed slices of the vocabulary, so there is no expensive per-grammar precomputation.

## What it costs

- Rejects some JSON Schema features up front instead of approximating them
- Mask time depends on the grammar and tokenizer; a full non-sliced mask takes about 1.5ms for a 128k tokenizer

## Problems with the evidence

- First-party benchmark from March 2025 with xgrammar 0.1.17; both engines have released many versions since
- Units are not printed in the table; they are microseconds, as the 900 s timeout appears as 900,000,000
- XGrammar by default uses fixed whitespace and ignores some schema keywords, which makes its grammars simpler than llguidance's
- An engine that supports only easy schemas can have artificially good percentiles, as the README warns

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> - **Hardware**: Azure [NC96ads_A100_v4](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nca100v4-series?tabs=sizebasic) with 96 threads (48 cores), 880 GiB RAM, 4x A100 GPUs (GPUs not utilized).
>
> — [github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b…](https://github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b2629172790b968d14/maskbench/README.md)

> - Engines were executed single-threaded to emulate large batch scenarios (where batch size is larger than the number of available cores).
>
> — [github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b…](https://github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b2629172790b968d14/maskbench/README.md)

> - **XGrammar** outperforms **LLGuidance** on simple cases (p25–p90), but becomes 4x and 11x slower at p95 and p99, respectively.   - **LLGuidance** is thus 11x faster on average due to better tail performance. The average dropped in 0.7.10 because computing the mask now drops the GIL, which takes a few microseconds.
>
> — [github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b…](https://github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b2629172790b968d14/maskbench/README.md)

> | metric             | LLGuidance |    XGrammar |   llama.cpp | XGrammar.cpp |    Outlines | |:-------------------|-----------:|------------:|------------:|-------------:|------------:| | TBM avg            |         64 |         728 |      16,565 |       42,158 |       1,858 | | TBM p25            |         29 |           3 |      11,032 |            8 |           2 | | TBM p50            |      …
>
> — [github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b…](https://github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b2629172790b968d14/maskbench/README.md)

> | TBM p99            |        533 |       5,687 |      60,371 |      381,153 |       7,184 | | TBM p99.9          |      1,695 |     100,267 |     297,552 |    2,043,383 |       7,820 | | TBM p100           |     33,055 |   6,283,834 |   1,129,560 |    7,416,822 |   1,121,673 | | TTFM avg           |      1,850 |  27,062,414 |      92,371 |    7,040,547 |  18,351,800 | | TTFM p25           |      …
>
> — [github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b…](https://github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b2629172790b968d14/maskbench/README.md)

> | passing            |      8,909 |       8,122 |       6,505 |        6,387 |       7,050 |
>
> — [github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b…](https://github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b2629172790b968d14/maskbench/README.md)

> * llguidance: 0.7.10 * xgrammar: 0.1.17 * llama-cpp-python: 0.3.8 * outlines-core: 0.2.3
>
> — [github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b…](https://github.com/guidance-ai/jsonschemabench/blob/9a94995b9279ae3af3aed4b2629172790b968d14/maskbench/README.md)

> In llguidance, the full mask computation for a typical JSON schema takes about 1.5ms (for 128k tokenizer). However, very often the "slicer" optimization applies, and thus the average mask computation in [JSON Schema Bench](https://github.com/guidance-ai/jsonschemabench) (2.5M tokens, 10k schemas) is under 50μs, with less than 1% of masks taking longer…
>
> — [github.com/guidance-ai/llguidance/blob/7b94f8c7636d6c9b733ac81e3688…](https://github.com/guidance-ai/llguidance/blob/7b94f8c7636d6c9b733ac81e3688577aec8f3f08/README.md)

</details>
