# bleuscore (BLEU score calculator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust BLEU scorer with Python and WASM bindings: 137-142x faster than sacrebleu and HF evaluate on 1M pairs, using all cores.

| | |
|---|---|
| **Beats** | sacrebleu 2.6.0 and Hugging Face evaluate's BLEU metric (Python), the standard BLEU implementations |
| **Claimed result** | 1,000,000 WMT sentence pairs: 417.19 ms vs sacrebleu 57.207 s (137.1x) and HF BLEU 59.242 s (142.0x); 1,000 pairs: 0.59 ms vs 38.04 ms (64.2x) and 68.44 ms (115.5x); Rust side runs on all 14 cores (about 10x per core, derived from page data) |
| **Workload** | Corpus BLEU (13a tokenizer, max_order 4, no smoothing) over 1K-1M real WMT17-22 MT outputs and references, called in-process from Python after loading the corpus |
| **Metric** | wall-clock time per corpus score (mean of 5 runs) |
| **Hardware** | Apple M4 Pro (14 cores) |
| **OS** | macOS (Darwin 25.5.0, arm64) |
| **Toolchain** | bleuscore 0.2.0 Python wheel; Python 3.12.13 |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Rust, Python (PyO3 wheels) and JavaScript/WebAssembly |
| **Install** | cargo add bleuscore (pip install bleuscore) |
| **Links** | [repository](https://github.com/shenxiangzhuang/bleuscore) · [documentation](https://docs.rs/bleuscore) · [benchmark](https://github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0fb8b8b06178a7b24/benchmark/README.md) |

## Verdict

The numbers are measured with parity checks against both references, and bleuscore is far faster at every size. But the Python package runs the default 'parallel' feature (Rayon over all 14 cores of the M4 Pro) while sacrebleu and the HF metric are single-threaded Python, so the headline 137-142x is a 14-core vs one-core result; per core it is roughly 10x (derived from page data), and at 1,000 sentences the gap is 64x and 115x.

**Why tier C:** First-party, with the benchmark script, corpus, Python and library versions and the CPU published and raw timings in result.json; no rustc version or thread-count control.

## Use it when

- Scoring large MT eval sets or many checkpoints from Python
- BLEU in the browser via the WASM build

## Skip it when

- You need sacrebleu signatures or tokenizers other than 13a

## How it is fast

A lookup-table and SWAR 13a tokenizer, n-gram matching with u64 bitmasks instead of hash tables for max_order up to 4, and Rayon chunked over sentence pairs with the GIL released.

## What it costs

- Only BLEU, with the 13a tokenizer

## Problems with the evidence

- Rust side parallel over 14 cores, the Python baselines single-threaded
- Benchmarked on one Apple laptop
- Speedups grow with corpus size; small batches see 64-115x

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> An extremely fast BLEU score calculator written in Rust — up to **142× faster** than Hugging Face `evaluate` and **137× faster** than `sacrebleu`
>
> — [github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0f…](https://github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0fb8b8b06178a7b24/README.md)

> | **1,000** | **0.59 ms** ± 0.05 ms | 38.04 ms | 68.44 ms | **64.2x** | **115.5x** | 1,687,907 sent/s |
>
> — [github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0f…](https://github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0fb8b8b06178a7b24/benchmark/README.md)

> | **1,000,000** | **417.19 ms** ± 21.22 ms | 57.207 s | 59.242 s | **137.1x** | **142.0x** | 2,396,991 sent/s |
>
> — [github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0f…](https://github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0fb8b8b06178a7b24/benchmark/README.md)

> **Environment**: `Apple M4 Pro` (14 cores, macOS arm64) · Python `3.12.13` · `bleuscore 0.2.0` · `sacrebleu 2.6.0`.
>
> — [github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0f…](https://github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0fb8b8b06178a7b24/benchmark/README.md)

> and chunked Rayon parallelism with Python GIL release.
>
> — [github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0f…](https://github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0fb8b8b06178a7b24/README.md)

> default = ["parallel"]
>
> — [github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0f…](https://github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0fb8b8b06178a7b24/crates/bleuscore/Cargo.toml)

> "generated_at": "2026-12-08T08:58:04.040716+00:00"
>
> — [github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0f…](https://github.com/shenxiangzhuang/bleuscore/blob/9b36402d97b3da866ddcdfe0fb8b8b06178a7b24/benchmark/result.json)

</details>
