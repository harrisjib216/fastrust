# runtoken (Rust BPE tokenizer for Python, tiktoken-compatible)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (PyO3)` · `MIT` · 🟡 stale

> A tiktoken-compatible Rust tokenizer whose 20-80x encode speedups come from caching repeated text in its benchmark, not from faster BPE.

| | |
|---|---|
| **Beats** | tiktoken (OpenAI's tokenizer, itself Rust-backed) |
| **Claimed result** | Encode: short 1.3M vs 24.6M tok/s (19x), long code 1.5M vs 88.2M tok/s (59x); count-only long code 1.5M vs 2.6B tok/s (1750x); all on repeated identical text served from runtoken's cache |
| **Workload** | Encode or count the same string repeatedly (29 to 5600 characters, cl100k_base) |
| **Metric** | tokens per second over 10,000 calls after 100 warm-up calls |
| **Hardware** | 2-vCPU cloud instance |
| **Last commit** | 2026-02-23 |
| **Platforms** | CPython wheels |
| **Install** | pip install runtoken |
| **Links** | [repository](https://github.com/thibault00/runtoken) · [documentation](https://pypi.org/project/runtoken/) · [benchmark](https://github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf8164543beaca879/README.md#benchmarks) |

## Verdict

The 19x-59x encode and 381x-1750x count figures measure a cache, not tokenization. Python's encode() calls the tokenizer's encode, which first checks a 2,048-entry full-text LRU cache keyed by a hash of the text (src/lib.rs). tests/benchmark_python.py then encodes the same string 100 times as warm-up and 10,000 times timed. After the first call, every runtoken call is a hash lookup plus a copy of the cached token list, while tiktoken re-tokenizes each time. The README discloses caching only for the count-only rows. Unique-text throughput, which is the normal workload, is not published. Token-ID parity with tiktoken (204 tests) is reported separately and is not in question.

**Why tier C:** First-party; the harness is public but the machine is only 'a 2-vCPU cloud instance' with no versions.

## Use it when

- You tokenize the same strings over and over (e.g. counting identical prompts at a gateway)

## Skip it when

- You tokenize mostly unique text: no uncached numbers are published
- You want a measured faster BPE: see tiktoken or the bpe-openai crate

## How it is fast

Text-level and chunk-level LRU caches return previously computed token IDs for repeated inputs.

## What it costs

- Memory for up to 2,048 cached texts and 8,192 chunks

## Problems with the evidence

- Benchmark repeats one string, so runtoken is served from cache
- Cache lives behind a mutex per tokenizer

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Short text (29 chars, 9 tokens) | 1.3M tok/s | 24.6M tok/s | **19x** |
>
> — [github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf816454…](https://github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf8164543beaca879/README.md)

> | Long code (5600 chars, 2160 tokens) | 1.5M tok/s | 88.2M tok/s | **59x** |
>
> — [github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf816454…](https://github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf8164543beaca879/README.md)

> | Long code | 1.5M tok/s | 2.6B tok/s | **1750x** |
>
> — [github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf816454…](https://github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf8164543beaca879/README.md)

> > Benchmarked on a 2-vCPU cloud instance. Count-only benefits from multi-level caching (text-level + chunk-level LRU).
>
> — [github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf816454…](https://github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf8164543beaca879/README.md)

>         // Level 2: check text-level cache first
>
> — [github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf816454…](https://github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf8164543beaca879/src/lib.rs)

> text_cache: RefCell::new(LruCache::new(NonZeroUsize::new(2048).unwrap())),
>
> — [github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf816454…](https://github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf8164543beaca879/src/lib.rs)

>         Ok(tok.encode(text))
>
> — [github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf816454…](https://github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf8164543beaca879/src/python.rs)

> def benchmark(name, func, text, warmup=100, iterations=10000):
>
> — [github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf816454…](https://github.com/thibault00/runtoken/blob/53f7f32a45b3544abb7bfb2bf8164543beaca879/tests/benchmark_python.py)

</details>
