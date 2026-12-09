# model2vec-rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust implementation of Model2Vec static-embedding inference that encodes text 25x (one thread) to 37x (all cores) faster than the Python model2vec package.

| | |
|---|---|
| **Beats** | Python model2vec 0.10.0, the reference Model2Vec implementation (with tokenizers 0.23.3 and numpy 2.5.5) |
| **Claimed result** | blink-8M on 666,808 Wikipedia paragraphs, Apple M3 Pro: single thread 1.13M vs 45K texts/s (25.4×), all cores 4.93M vs 134K texts/s (36.9×), model load 30 vs 464 ms (15.5×). README headline: 'up to 50 times faster' (int8 models, shown only in a chart) |
| **Workload** | Encode every paragraph of a pinned 70 MB English Wikipedia sample (666,808 texts, 16.5 words on average) with a static embedding model in one encode call |
| **Metric** | texts per second (median of 25 timed passes) and model load time |
| **Hardware** | Apple M3 Pro (12 cores), 18 GB RAM |
| **Toolchain** | Rust 1.99.1, release build; Python 3.14.6 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-06 |
| **Platforms** | portable; wasm32 build without default features; CLI and Python bindings |
| **Install** | cargo add model2vec-rs |
| **Links** | [repository](https://github.com/minishlab/model2vec-rs) · [documentation](https://docs.rs/model2vec-rs) · [benchmark](https://github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6eb05c4cdd2e4/benches/README.md) |

## Verdict

On 666,808 Wikipedia paragraphs the Rust encoder was 25.4x faster on one thread and 36.9x faster on all cores, with float32 embeddings matching Python's to 6e-8. The script that produced the table is published; only the 'up to 50x' headline rests on an int8 chart.

**Why tier A:** Pinned corpus with SHA-256, published comparison script, stated hardware, Rust 1.99.1 release build and Python package versions, alternating runs; first-party.

## Use it when

- You serve or batch-embed text with Model2Vec models and Python overhead dominates
- You want embeddings in a Rust service, a CLI or the browser (wasm) without a Python runtime

## Skip it when

- You need bit-identical int8 embeddings with Python: the two quantize differently
- You need a transformer encoder; Model2Vec trades accuracy for speed by design

## How it is fast

Model2Vec models are token-embedding lookup tables, so encoding is tokenization plus a mean over rows; the Rust version does this natively with Rayon across texts instead of crossing into Python per batch, and loads the model in 30 ms instead of importing the Python stack.

## What it costs

- Int8 quantization makes the model 4x smaller and faster but changes its output

## Problems with the evidence

- First-party; the table was measured on model2vec-rs 0.5.1 and the crate is now 0.6.0
- Python's all-cores run used use_multiprocessing=False, which the authors say is faster than its default process pool
- The 'up to 50x' figure is the int8 case and appears only in a chart image

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> `model2vec-rs` is a Rust implementation for [Model2Vec](https://github.com/MinishLab/model2vec) inference. It loads any Model2Vec model and encodes text up to 50 times faster than the Python package. It also comes with a CLI and Python bindings, so you can use it directly from Python as well.
>
> — [github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6…](https://github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6eb05c4cdd2e4/README.md)

> We encoded the same 666,808 Wikipedia paragraphs with [blink-8M](https://huggingface.co/minishlab/blink-8M) in Rust and in Python `model2vec`, on an Apple M3 Pro:
>
> — [github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6…](https://github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6eb05c4cdd2e4/README.md)

> | **Rust**       | 1.13M texts/second | 4.93M texts/second | 30 ms      | | **Python**     | 45K texts/second   | 134K texts/second  | 464 ms     | | **Speedup**    | **25.4×**          | **36.9×**          | **15.5×**  |
>
> — [github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6…](https://github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6eb05c4cdd2e4/README.md)

> - **Hardware:** Apple M3 Pro (12 cores), 18 GB RAM.
>
> — [github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6…](https://github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6eb05c4cdd2e4/benches/README.md)

> - **Software:** `model2vec-rs` 0.5.1 (release build, Rust 1.99.1); Python 3.14.6 with `model2vec` 0.10.0, `tokenizers` 0.23.3 and `numpy` 2.5.5.
>
> — [github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6…](https://github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6eb05c4cdd2e4/benches/README.md)

> - **All cores:** Rust with Rayon parallelism; Python with tokenizer parallelism and `use_multiprocessing=False`. Python's default `use_multiprocessing=True` spreads the texts over a process pool, which makes it slower.
>
> — [github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6…](https://github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6eb05c4cdd2e4/benches/README.md)

> - **Output:** for float32, the Rust and Python embeddings differ by at most 6.0e-8 per value (minimum cosine similarity 0.9999999).
>
> — [github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6…](https://github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6eb05c4cdd2e4/benches/README.md)

> Rust keeps one scale per column plus a power-of-two scale per row and Python one scale for the whole table, so the int8 embeddings differ between the two; these bars compare speed only.
>
> — [github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6…](https://github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6eb05c4cdd2e4/benches/README.md)

> - **Int8 models**: supports f32, f16 and int8 weights, and `quantize_int8()` turns an f32 model into a 4× smaller, faster one.
>
> — [github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6…](https://github.com/minishlab/model2vec-rs/blob/98a77586d2e616ffbdeb4bcef8c6eb05c4cdd2e4/README.md)

</details>
