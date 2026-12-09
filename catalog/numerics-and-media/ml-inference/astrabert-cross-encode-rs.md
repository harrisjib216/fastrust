# cross-encode-rs (cross-encoder reranking)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (on ONNX Runtime through ort)` · `MIT` · 🟢 active

> Rust cross-encoder reranking on ort; 1.1x faster than Python fastembed and sentence-transformers at the median on a small model, 1.4x on a larger one.

| | |
|---|---|
| **Beats** | Python fastembed (TextCrossEncoder) and sentence-transformers CrossEncoder with its ONNX backend pinned to the CPU execution provider, all three on onnxruntime with the same models |
| **Claimed result** | Blog: only 1.1x faster at the median on a small reranking model, about 1.4x on a larger model. MiniLM (Xenova/ms-marco-MiniLM-L-6-v2), per request of about 30 pairs: p50 25.4345 ms vs fastembed 27.45 ms and sentence-transformers 28.73 ms; p99 36 ms vs 49 ms and 51 ms. Jina (jina-reranker-v2-base-multilingual): p50 131 ms vs 189 ms and 191 ms, 1.3 to 1.5x faster at every percentile except the slowest request (581 ms vs fastembed's 480 ms). Model load (session creation): fastembed 33.5 ms vs cross-encode-rs 37.6 ms. Server load test, 10,000 requests: Axum server 295.90 req/s vs FastAPI with fastembed 261.17 and with sentence-transformers 115.94. MiniLM p50 1.08x and 1.13x, Jina p50 1.44x and 1.46x, server 1.13x and 2.55x (derived from page data) |
| **Workload** | Rerank each query of mteb/scidocs-reranking (test split, 3,978 queries) by scoring its positive and negative documents together, about 30 query-document pairs per request, on two cross-encoders; per-request and per-document latency percentiles. Model load times ONNX session creation only, 11 warmup and 41 measured runs. The server test fires 1,000 and 10,000 concurrent POST /rerank requests from a Go client at an Axum server and at FastAPI servers wrapping each Python library. |
| **Metric** | latency |
| **Hardware** | MacBook M4 Max, 48 GB RAM, all 14 CPU cores (ARM) |
| **OS** | macOS |
| **Toolchain** | cross-encode-rs 0.4.1 on ort 2.0.0-rc.13 and tokenizers 1.0.0-rc.2; rustc version and release profile not stated; Python fastembed>=0.7 and sentence-transformers[onnx]>=5,<6 |
| **Measured** | 2026-09-25 |
| **Last commit** | 2026-09-25 |
| **Platforms** | Wherever ort's ONNX Runtime builds run; measured on aarch64 macOS |
| **Install** | cargo add cross-encode-rs |
| **Links** | [repository](https://github.com/AstraBert/cross-encode-rs) · [documentation](https://docs.rs/cross-encode-rs) · [benchmark](https://qdrant.tech/blog/oxidizing-cross-encoders/) |

## Verdict

The claim is modest and the numbers back it: about 1.1x faster than both Python libraries at the median on a small MiniLM reranker (1.4x at p99) and 1.3x to 1.5x on the larger Jina reranker, with the raw latency summaries in the repository. The post itself says model load time is no faster and that the language is not the main factor, since all three spend their time in onnxruntime.

**Why tier C:** First-party: the crate's author benchmarks it on Qdrant's blog. The benchmark binary, Python script, model load script and raw results are public and the machine is stated, but no rustc version or Python package versions beyond ranges are given and there is no independent run.

## Use it when

- You serve a cross-encoder reranker as its own service and want to drop Python: the Axum server sustained 13% more requests per second than a FastAPI server on fastembed.
- Your reranker is base-sized or larger and requests carry tens of documents of varying length, where length-sorted batching gave 1.3x to 1.5x.

## Skip it when

- Reranking runs inside an existing Python pipeline with a small model: the median gain on MiniLM was about 8% to 13%, and the quickest requests were faster in Python.
- Cold-start time matters more than steady-state latency: session creation was 4.1 ms slower than fastembed on MiniLM; only the Python interpreter start-up (about 134 ms) favours the Rust binary.

## How it is fast

All three libraries run the same onnxruntime engine, so the gain comes from how inputs reach it: cross-encode-rs tokenizes every pair in one batched pass with the tokenizers 1.0 release candidate, sorts documents by token length and runs batches of similar length so less work is spent on padding, and adds no Python interpreter or GIL around the call.

## What it costs

- Depends on the tokenizers 1.0 release candidate and an ort release candidate.
- Smaller surface than fastembed: cross-encoders only, no embedding or sparse models.

## Problems with the evidence

- First-party: the crate's author wrote the benchmark and the blog post.
- sentence-transformers was switched from its default PyTorch backend to ONNX on the CPU provider; the post notes Optimum otherwise picked CoreML and took 213 ms at p50.
- One Apple Silicon machine; no x86 or GPU results.
- In the server test the FastAPI sentence-transformers server timed out on 219 of 10,000 requests, so that 2.55x mostly measures the Python serving setup rather than inference.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> We rewrote cross-encoder inference in Rust, benchmarked it against Python, and on a small reranking model it came out only 1.1x faster at the median.
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> where it does pull ahead (about 1.4x on a larger model), and where it does not (model load time)
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> On MiniLM, the three libraries stay within 1.5x of each other at every percentile: at p99, a request takes 36 ms with cross-encode-rs, 49 ms with fastembed, and 51 ms with sentence-transformers.
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> On the larger Jina model, cross-encode-rs is 1.3 to 1.5x faster than both Python libraries from min to p99 (131 ms versus 189 ms and 191 ms at p50). Only the single slowest request goes to fastembed: 480 ms, against 581 ms for cross-encode-rs and 585 ms for sentence-transformers.
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> fastembed creates the MiniLM session in 33.5 ms on average, 4.1 ms faster than cross-encode-rs at 37.6 ms.
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> When we timed the whole process instead, fastembed took about 134 ms longer than cross-encode-rs on both models
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> All benchmarks ran on a MacBook M4 Max with 48 GB of RAM, using all 14 CPU cores.
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> On macOS, Optimum otherwise picks CoreML first: in our first run, that put its MiniLM p50 at 213 ms per request, against 29 ms on the CPU provider.
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> Each library got 11 warmup runs and 41 measured runs per model
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> using the mteb/scidocs-reranking dataset ( test split, about 3.98K queries)
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> (30 query-document pairs per query, on average)
>
> — [qdrant.tech/blog/oxidizing-cross-encoders/](https://qdrant.tech/blog/oxidizing-cross-encoders/)

> Per-request latency (3978 entries)   min: 16.626792ms   p50: 25.4345ms
>
> — [github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f…](https://github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f0c85da56f63fecb/crates/benchmarks/results/xenova/cross-encode-rs.txt)

> Per-request latency (3978 entries)   min: 13.79ms   p50: 27.45ms
>
> — [github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f…](https://github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f0c85da56f63fecb/crates/benchmarks/results/xenova/fastembed-py.txt)

> Per-request latency (3978 entries)   min: 13.71ms   p50: 28.73ms
>
> — [github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f…](https://github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f0c85da56f63fecb/crates/benchmarks/results/xenova/sentence-transformers-py.txt)

> Total requests: 10000 Successful requests: 10000 Failed requests: 0 Success rate: 100.00% Average response time: 3195.19 ms Total test duration: 33.794937173s Requests per second: 295.90
>
> — [github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f…](https://github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f0c85da56f63fecb/load-test/results/cross-encode-rs/1.txt)

> Requests per second: 261.17
>
> — [github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f…](https://github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f0c85da56f63fecb/load-test/results/fastembed/1.txt)

> Total requests: 10000 Successful requests: 9781 Failed requests: 219 Success rate: 97.81% Average response time: 8498.02 ms Total test duration: 1m26.254723331s Requests per second: 115.94
>
> — [github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f…](https://github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f0c85da56f63fecb/load-test/results/sentence-transformers/1.txt)

> ort = "2.0.0-rc.13" tokenizers = { version = "1.0.0-rc.2", default-features = false, features = [] }
>
> — [github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f…](https://github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f0c85da56f63fecb/crates/cross-encode-rs/Cargo.toml)

> #   "fastembed>=0.7", #   "sentence-transformers[onnx]>=5,<6",
>
> — [github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f…](https://github.com/AstraBert/cross-encode-rs/blob/1cf1826288784e6a6b4ff8c3f0c85da56f63fecb/scripts/benchmark-python.py)

</details>
