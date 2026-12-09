# rwkv-tokenizer (RWKV World tokenizer, against the reference Python tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Rust RWKV World tokenizer with Python bindings: 17x the reference Python tokenizer on Wikipedia with identical tokens.

| | |
|---|---|
| **Beats** | BlinkDL's reference RWKV World TRIE_TOKENIZER (pure Python, from the rwkv package), plus the Hugging Face RWKV tokenizers and tiktoken |
| **Claimed result** | Simple English Wikipedia: Rust 90.32 MB/s vs original Python 5.31 MB/s, HF RWKV (Eleuther) 4.92 MB/s, tiktoken o200k 9.34 MB/s (README: around 17x faster than the original tokenizer and 9.6x faster than OpenAI Tiktoken) |
| **Workload** | Encoding each article of the 20220301.simple English Wikipedia dump (205,328 rows, 216 MB) one call per row from Python |
| **Metric** | bytes encoded per second (mean of 3 passes, encode call only) |
| **Hardware** | Apple M2 Mac mini |
| **OS** | macOS |
| **Last commit** | 2025-07-16 |
| **Platforms** | Rust crate, Python wheels (pyrwkv-tokenizer), WebAssembly |
| **Install** | pip install pyrwkv-tokenizer  or  cargo add rwkv-tokenizer |
| **Links** | [repository](https://github.com/cahya-wirawan/rwkv-tokenizer) · [documentation](https://docs.rs/rwkv-tokenizer) · [benchmark](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/README.md) |

## Verdict

Encoding all 205,328 articles of simple-English Wikipedia (216 MB) row by row from Python on an M2 Mac mini, the Rust tokenizer ran at 90.32 MB/s against 5.31 MB/s for BlinkDL's reference tokenizer (about 17x) and 4.92 MB/s for EleutherAI's Hugging Face RWKV tokenizer, producing exactly the same 53,619,552 tokens. The reference is pure Python, so a large gap is expected. The '9.6x faster than OpenAI Tiktoken' line (9.34 MB/s) compares a greedy longest-match trie on the RWKV vocabulary with BPE on o200k_base, which is different work. Numbers date from mid-2024; the last commit is July 2025.

**Why tier C:** First-party; the notebook with its outputs is public and the machine is named, but Python and package versions are not stated and each figure is the mean of three passes.

## Use it when

- Tokenizing training or inference text for RWKV models from Python or Rust

## Skip it when

- Models with other vocabularies: it only implements the RWKV World tokenizer

## How it is fast

Greedy longest-match over a byte trie of the RWKV World vocabulary in Rust, called through PyO3, instead of a Python trie walk; batch encoding is parallelised.

## What it costs

- Single-purpose: RWKV World vocabulary only

## Problems with the evidence

- Reference baseline is pure Python
- The tiktoken comparison uses a different vocabulary and algorithm
- No commits since July 2025

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> The comparison is done using this jupyter notebook in a M2 Mac mini. The Rust RWKV  tokenizer is around 17x faster than the original tokenizer and 9.6x faster than OpenAI Tiktoken.
>
> — [github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d…](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/README.md)

> We compared the encoding results of the Rust RWKV Tokenizer and the original tokenizer using the English Wikipedia and Chinese poetries datasets. Both results are identical.
>
> — [github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d…](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/README.md)

> results["The Original RWKV Tokenizer (BlinkDL)"] = result
>
> — [github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d…](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/tools/rwkv_tokenizers.ipynb)

> MBytes per second: 5.31 MB/s
>
> — [github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d…](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/tools/rwkv_tokenizers.ipynb)

> MBytes per second: 4.92 MB/s
>
> — [github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d…](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/tools/rwkv_tokenizers.ipynb)

> MBytes per second: 9.34 MB/s
>
> — [github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d…](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/tools/rwkv_tokenizers.ipynb)

> MBytes per second: 90.32 MB/s
>
> — [github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d…](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/tools/rwkv_tokenizers.ipynb)

> Number of tokens: 53619552
>
> — [github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d…](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/tools/rwkv_tokenizers.ipynb)

> tokenizer_tiktoken = tiktoken.get_encoding("o200k_base")
>
> — [github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d…](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/tools/rwkv_tokenizers.ipynb)

> tokenizer_hf_rwkv_eleuther = AutoTokenizer.from_pretrained("EleutherAI/Hermes-RWKV-v5-3B-HF", trust_remote_code=True)
>
> — [github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d…](https://github.com/cahya-wirawan/rwkv-tokenizer/blob/63b21e891d0c8efd95997d797049bb7f92098d8c/tools/rwkv_tokenizers.ipynb)

</details>
