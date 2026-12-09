# rs-bpe (Python BPE tokenizer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with PyO3 Python bindings` · `MIT` · 🟡 stale

> Python bindings for a backtracking BPE tokenizer; about 2.2x faster than tiktoken on large text, with a 15.1x small-text headline that measures call overhead.

| | |
|---|---|
| **Beats** | tiktoken and Hugging Face tokenizers from Python, releases current on 2025-03-18 (versions not stated) |
| **Claimed result** | Encode, rs_bpe_cached vs tiktoken / tokenizers: small 15.1x / 7.6x, medium 3.7x / 8.8x, large 2.2x / 14.0x (large: tiktoken 0.003613s, tokenizers 0.023054s, rs_bpe_basic 0.001438s, rs_bpe_cached 0.001652s; small: tiktoken 0.000605s vs medium 0.000287s). Batch of 1000: 1,970,002 vs 6,008,200 tokens/sec (3.1x) |
| **Workload** | Encode and decode a 45-character sentence, the project README, and the README repeated 50 times (about 200 KB) with OpenAI cl100k-style vocabularies from Python; batch encoding of 1 to 1000 texts |
| **Metric** | seconds per call (mean of 5), tokens per second |
| **Measured** | 2025-03-18 |
| **Last commit** | 2025-03-19 |
| **Platforms** | Python 3.8+ |
| **Install** | pip install rs-bpe |
| **Links** | [repository](https://github.com/gweidart/rs-bpe) · [documentation](https://pypi.org/project/rs-bpe/) · [benchmark](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/README.md) |

## Verdict

The headline 15.1x over tiktoken is a 45-character string timed with time.time() as the mean of 5 calls, first call included: tiktoken takes 0.605 ms for that small string but 0.287 ms for the medium one, so the small-text figure measures call and warm-up overhead, not tokenization. On the roughly 200 KB text the gain over tiktoken is 2.2x (3.6 ms vs 1.65 ms, where the 'cached' variant is slower than the basic one), and 3.1x at batch size 1000 with multithreading. The gains over Hugging Face tokenizers (8-14x) are larger and more consistent. No hardware or library versions are given.

**Why tier C:** First-party Python benchmark script in the repository; 5 runs per case with a coarse timer, no hardware or versions.

## Use it when

- Chunking text by token count, where interval counting and split-at-N-tokens avoid re-encoding
- Large batches from Python where tokenizer throughput matters

## Skip it when

- Small single strings: the measured gap there is mostly per-call overhead
- You need a maintained package: one 0.1.0 release in March 2025

## How it is fast

A backtracking BPE encoder over an Aho-Corasick token automaton, the design of GitHub's rust-gems bpe crate (the vendored bpe crate has the same module layout), plus a Rust thread pool for batch encoding; it also supports counting tokens over intervals without re-encoding.

## What it costs

- Covers OpenAI-style BPE vocabularies, not the full Hugging Face tokenizer pipeline

## Problems with the evidence

- time.time() mean of 5 runs, first run included
- Small-text baseline slower than medium-text baseline, a warm-up artifact
- No hardware or baseline versions

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> | Small     | 15.1x faster               | 7.6x faster                   | | Medium    | 3.7x faster                | 8.8x faster                   | | Large     | 2.2x faster                | 14.0x faster                  |
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/README.md)

> SMALL TEXT:   tiktoken: 0.000605s
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/README.md)

> MEDIUM TEXT:   tiktoken: 0.000287s
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/README.md)

> LARGE TEXT:   tiktoken: 0.003613s   tokenizers: 0.023054s   rs_bpe_basic: 0.001438s   rs_bpe_cached: 0.001652s
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/README.md)

> | 1000       | 3.1x faster      | 1.8x faster      | 2.5x faster       |
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/README.md)

> tiktoken: 0.032521s, 1,970,002 tokens/sec   rs_bpe_standard_batch: 0.010663s, 6,008,200 tokens/sec
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/README.md)

> !
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/README.md)

> All benchmarks were run on standard hardware and results may vary based on your specific environment.
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/README.md)

> SMALL_TEXT = "This is a small test string for tokenization."
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/benchmark/benchmark.py)

> LARGE_TEXT = MEDIUM_TEXT * 50  # Approximately 200KB
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/benchmark/benchmark.py)

> def __init__(self, tokenizers: "list[TokenizerAdapter]", num_runs: int = 5):
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/benchmark/benchmark.py)

> start_time = time.time()         result = func(*args)         end_time = time.time()
>
> — [github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab…](https://github.com/gweidart/rs-bpe/blob/8af937aa28bd7b8e7d64622b163f93871ab57650/benchmark/benchmark.py)

</details>
