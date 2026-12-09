# Candle (CPU embedding inference)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust, with CUDA and Metal kernels` · `MIT OR Apache-2.0` · 🟢 active

> Hugging Face's pure-Rust ML framework; an independent CPU benchmark found it 6x-7x slower than ONNX Runtime (ort) on a small embedding model.

| | |
|---|---|
| **Beats** | ONNX Runtime through the ort crate (2.0.0-rc.12) running an optimum-exported fp32 ONNX of the same model, at equal thread counts; Python sentence-transformers (PyTorch) in an older independent run |
| **Claimed result** | No speed figures from the authors; the README says Candle is a minimalist ML framework for Rust with a focus on performance. Independent, all-MiniLM-L6-v2 on CPU (Apple M4 Max): p50 latency at batch 1, 1 thread, short/medium/long text: candle 8.15/17.15/43.56 ms vs ort 1.10/2.89/6.89 ms; throughput at batch 32, 8 threads: candle 603/119/31 vs ort fp32 3052/848/261 embeddings/s. Candle 5.9x-7.4x slower per query and 5.1x-8.4x lower throughput (derived from page data). Early 2024, bge-small-en-v1.5 on CPU: TEI (candle) 1104.357 s vs sentence-transformers (torch) 256.884 s for the same 10 requests, 4.3x slower (derived from page data) |
| **Workload** | Sentence embeddings with sentence-transformers/all-MiniLM-L6-v2 (22M parameters) over 29 sentences in three length buckets (5-20, 50-100 and 200-256 tokens), batch sizes 1, 8 and 32 and 1, 4 or 8 threads, each runner a separate Rust binary with the same CLI; vectors compared with Python sentence-transformers fp32 (cosine 1.000000 for candle and ort). The 2024 point is the Infinity project's end-to-end REST benchmark of 10 requests of 256 sentences against TEI 0.6's CPU container. |
| **Metric** | latency and throughput |
| **Hardware** | MacBook Pro, Apple M4 Max (12 performance + 4 efficiency cores), 48 GB; 2024 point on GCP g2-standard-16 (Intel Cascade Lake) |
| **OS** | macOS 26.3.1 |
| **Toolchain** | rustc 1.95.0 (Homebrew), release profile opt-level 3, thin LTO, codegen-units 1; candle-core 0.10.2 with default features (no accelerate or metal); ort 2.0.0-rc.12 |
| **Last commit** | 2026-12-03 |
| **Platforms** | x86_64 and aarch64 CPUs (optional MKL or Accelerate), NVIDIA CUDA, Apple Metal, wasm32 |
| **Install** | cargo add candle-core candle-nn candle-transformers (0.11.1 on crates.io; the benchmark used 0.10.2) |
| **Links** | [repository](https://github.com/huggingface/candle) · [documentation](https://docs.rs/candle-core) · [benchmark](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md) |

## Verdict

Candle presents itself as a framework with a focus on performance that removes Python overhead, but in an independent, reproducible CPU benchmark of all-MiniLM-L6-v2 on an M4 Max, candle 0.10.2 was 5.9x to 7.4x slower per query than ort at batch 1 and reached a fifth to an eighth of ort's batch-32 throughput, with identical vectors. An older independent run (early 2024) found Hugging Face's own TEI server on its candle CPU backend 4.3x slower than sentence-transformers on PyTorch.

**Why tier A:** Independent of the Candle authors: a third-party harness with every runner, the release profile, crate versions, rustc 1.95.0, the machine and OS published, and vectors checked against a Python reference. The corroborating 2024 figures come from a competing embedding server's benchmark page.

## Use it when

- You need a Python-free, single-binary deployment and the model runs on GPU (CUDA or Metal), where its kernels and flash attention apply; the CPU result here does not cover that.
- You want to write or port model architectures in Rust that have no ONNX export.

## Skip it when

- You serve BERT-class embedding models on CPU and the model exports to ONNX: ort with the same weights was 5.9x to 7.4x faster per query in the independent benchmark.
- Throughput on CPU is the goal: ort fp32 produced five to eight times as many embeddings per second at batch 32, and fastembed (which wraps ort) about as many.

## How it is fast

Candle's advantage is deployment rather than kernels: one static binary with no Python interpreter or PyTorch install, so cold starts and container images are small. Its CPU path runs its own Rust matmul and elementwise kernels unless built with the mkl or accelerate features, whereas ONNX Runtime fuses the BERT graph (attention, layer norm, GELU) into optimized kernels; on GPU it relies on CUDA or Metal kernels and optional flash attention.

## What it costs

- Exporting to ONNX for ort adds a conversion step and the ONNX Runtime C++ library (downloaded or linked), which Candle avoids.
- Candle covers model families with no ONNX export and runs on wasm, where ort is harder to use.

## Problems with the evidence

- The candle runner was built with default features, without accelerate (Apple's BLAS) or metal; Candle's README offers MKL for x86 and Accelerate for Macs, which this benchmark does not measure.
- The candle and ort runners mean-pool and normalize in Rust after the model, while fastembed pools inside ONNX Runtime; the report notes a small part of the gaps comes from this.
- One machine, one 22M-parameter model and a 29-sentence corpus; the report expects library choice to matter less for 100M to 1B parameter models.
- The report is undated; its repository's commit is from 2026-09-13. Candle has since released 0.11.
- The 2024 TEI figure (TEI 0.6 container, Infinity 0.0.25) is stale, comes from the maintainer of a competing server, and measures a whole HTTP server; current TEI CPU images also build an ONNX Runtime backend.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> Candle is a minimalist ML framework for Rust with a focus on performance (including GPU support)
>
> — [github.com/huggingface/candle/blob/27c71477232e245c413d7f8d8ce8d466…](https://github.com/huggingface/candle/blob/27c71477232e245c413d7f8d8ce8d466d97fe5a5/README.md)

> Optimized CPU backend with optional MKL support for x86 and Accelerate for macs.
>
> — [github.com/huggingface/candle/blob/27c71477232e245c413d7f8d8ce8d466…](https://github.com/huggingface/candle/blob/27c71477232e245c413d7f8d8ce8d466d97fe5a5/README.md)

> **Per-query latency, p50 ms (batch=1, threads=1):**
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> | ort | 1.10 | 2.89 | 6.89 |
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> | candle | 8.15 | 17.15 | 43.56 |
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> **Throughput, embeddings/sec (batch=32, threads=8 for CPU backends):**
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> | ort fp32 | 3052 | 848 | 261 |
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> | candle | 603 | 119 | 31 |
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> | fastembed, candle, ort, ort-qdrant | 1.000000 | 1.000000 |
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> Corpus: 29 sentences across three length buckets (short: 5–20 tokens; medium: 50–100; long: 200–256)
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> | Chip | Apple M4 Max | | Cores | 16 (12 performance + 4 efficiency) | | Memory | 48 GB unified | | OS | macOS 26.3.1 |
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> | Rust | 1.95.0 (Homebrew) |
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> | ort | 2.0.0-rc.12 |
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> | candle-core / candle-nn / candle-transformers | 0.10.2 |
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> The candle and ort runners use scalar mean-pool/normalize in Rust after the model returns hidden states. Fastembed and llama-cpp-2 do pooling inside their respective engines. A small amount of the gap between them is likely this.
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> Embedding models in the 100M–1B parameter range would have a different ratio of overhead to compute, and the library choice would matter less.
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/REPORT.md)

> [profile.release] opt-level = 3 lto = "thin" codegen-units = 1
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/Cargo.toml)

> candle-core = "0.10" candle-nn = "0.10" candle-transformers = "0.10"
>
> — [github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da…](https://github.com/jerrythomas/rust-embedding-bench/blob/96b1519ef6598941da89d3a3f59cd6319ac3f858/runners/candle_runner/Cargo.toml)

> sentence-transformers (torch) 256.884 0.04
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> huggingface/TEI (candle) 1104.357 0.009
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> ghcr.io/huggingface/text-embeddings-inference:cpu-0.6 --model-id BAAI/bge-small-en-v1.5 --max-client-batch-size 256
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> time to run benchmark (10 requests = 1_150_000 tokens)
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

</details>
