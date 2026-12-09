# Text Embeddings Inference (TEI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (axum router, candle and ONNX Runtime backends), with flash-attention CUDA kernels and an optional Python backend` · `Apache-2.0` · 🟢 active

> Hugging Face's Rust embedding server; independently measured 3.2x faster than sentence-transformers on a GPU in 2024, but 4.3x slower on CPU.

| | |
|---|---|
| **Beats** | Serving the same embedding model from Python: Hugging Face Transformers on PyTorch and ONNX Runtime with O4 optimization in Hugging Face's chart; sentence-transformers (PyTorch, fp16 on GPU) and the Infinity server in the independent run |
| **Claimed result** | README: a blazing fast inference solution, with charts (BAAI/bge-base-en-v1.5, NVIDIA A10, 512 tokens) showing TEI ahead of Transformers and ONNX O4 at batch sizes 1 and 32 (numbers in images only). Hugging Face blog: 450+ req/sec at a batch size of 32 on an A10G. Independent (Infinity benchmark, TEI 0.6): NVIDIA L4, bge-large-en-v1.5, 10 requests of 256 sentences: TEI (candle, flashbert) 0.54 req/s in 18.491 s vs infinity (torch + compile + fa2) 0.51 in 19.562 s and sentence-transformers (fp16) 0.17 in 59.107 s; CPU, bge-small-en-v1.5: TEI (candle) 0.009 req/s in 1104.357 s vs sentence-transformers (torch) 0.04 in 256.884 s. TEI 3.2x faster than sentence-transformers and 1.06x faster than Infinity on the L4, 4.3x slower than sentence-transformers on CPU (derived from page data) |
| **Workload** | Text embedding over HTTP. Hugging Face: BAAI/bge-base-en-v1.5 at 512 tokens per sequence, batch 1 and 32, latency and throughput. Infinity: end-to-end REST throughput with multiple clients, each request 256 sentences (about 115,000 tokens), 10 requests per run, outputs required to match torch fp32 embeddings to about 1e-4; bge-large-en-v1.5 on GPU, bge-small-en-v1.5 on CPU. |
| **Metric** | throughput |
| **Hardware** | Hugging Face: NVIDIA A10G. Infinity: GCP g2-standard-16 (Intel Cascade Lake) with 1x NVIDIA L4, CUDA 12.2 |
| **Toolchain** | TEI 0.6 containers (cpu-0.6 and 89-0.6) in the independent run; Infinity 0.0.25; Hugging Face's chart version not stated |
| **Measured** | 2024-02 |
| **Last commit** | 2026-12-02 |
| **Platforms** | x86_64 and aarch64 CPUs, NVIDIA GPUs from Turing to Blackwell, Apple Metal, Intel and AMD through separate images |
| **Install** | docker run ghcr.io/huggingface/text-embeddings-inference:<arch>-1.10 --model-id <model>, or build text-embeddings-router from source |
| **Links** | [repository](https://github.com/huggingface/text-embeddings-inference) · [documentation](https://huggingface.co/docs/text-embeddings-inference) · [benchmark](https://michaelfeil.github.io/infinity/0.0.75/benchmarking) |

## Verdict

On GPU the claim holds: Hugging Face's charts put TEI ahead of Transformers and ONNX O4 on an A10G, and an independent end-to-end run on an L4 measured it 3.2x faster than sentence-transformers in fp16. But its lead over a tuned Python server (Infinity with torch.compile and FlashAttention-2) was only 6%, and on CPU the same run found TEI 0.6's candle backend 4.3x slower than sentence-transformers. All figures are from late 2023 to early 2024 versions.

**Why tier B:** The text figures come from the Infinity project's benchmark page, independent of Hugging Face though written by the maintainer of a competing server, with machines, container tags and reproduction commands; Hugging Face's own comparison exists only as chart images plus one throughput figure in a blog post.

## Use it when

- You serve BERT-family embedding or reranking models on NVIDIA GPUs and would otherwise run sentence-transformers behind a Python web server.
- You want small images and fast boot for autoscaled embedding endpoints.

## Skip it when

- You already run a tuned Python server with torch.compile and FlashAttention-2: the independent run found TEI only 6% ahead of Infinity on that path.
- Your deployment is CPU-only and you rely on the candle backend: TEI 0.6 measured 4.3x slower than sentence-transformers there. Benchmark a current image (which also builds an ONNX Runtime backend) first.

## How it is fast

The router tokenizes in a pool of Rust workers and batches requests dynamically by token count rather than request count, so the GPU sees full batches without padding waste. On NVIDIA GPUs the candle backend runs BERT-family models with flash attention and cuBLASLt, with no graph compilation step, and the server has no Python interpreter or GIL in the request path.

## What it costs

- Supports a fixed list of architectures (BERT, XLM-RoBERTa, NomicBERT, GTE, ModernBERT, Qwen3 and others); anything else needs the Python backend or another server.
- Each GPU generation needs its own container image, and flash attention is off on Turing for precision reasons.

## Problems with the evidence

- The independent numbers come from the maintainer of Infinity, a competing server, and use TEI 0.6 containers from early 2024; TEI is at 1.10 now.
- Hugging Face's comparison with Transformers and ONNX O4 is published only as chart images; the README text has no numbers and states neither versions nor client setup.
- Hugging Face's figure is for an A10G Inference Endpoint; the independent GPU run used an L4 and a larger model, so the two cannot be combined into one ratio.
- Infinity's own torch row on CPU is marked as needing revision on the same page, so its CPU table has at least one suspect row.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> A blazing fast inference solution for text embeddings models.
>
> — [github.com/huggingface/text-embeddings-inference/blob/e5bae877d23aa…](https://github.com/huggingface/text-embeddings-inference/blob/e5bae877d23aa17f2f5d44717efb0a7c72e7de44/README.md)

> Benchmark for [BAAI/bge-base-en-v1.5](https://huggingface.co/BAAI/bge-base-en-v1.5) on an NVIDIA A10 with a sequence length of 512 tokens:
>
> — [github.com/huggingface/text-embeddings-inference/blob/e5bae877d23aa…](https://github.com/huggingface/text-embeddings-inference/blob/e5bae877d23aa17f2f5d44717efb0a7c72e7de44/README.md)

> <img src="assets/bs1-lat.png" width="400" />
>
> — [github.com/huggingface/text-embeddings-inference/blob/e5bae877d23aa…](https://github.com/huggingface/text-embeddings-inference/blob/e5bae877d23aa17f2f5d44717efb0a7c72e7de44/README.md)

> <img src="assets/bs32-lat.png" width="400" />
>
> — [github.com/huggingface/text-embeddings-inference/blob/e5bae877d23aa…](https://github.com/huggingface/text-embeddings-inference/blob/e5bae877d23aa17f2f5d44717efb0a7c72e7de44/README.md)

> In a benchmark for BAAI/bge-base-en-v1.5 on an Nvidia A10G Inference Endpoint with a sequence length of 512 tokens and a batch size of 32, we achieved a throughput of 450+ req/sec
>
> — [huggingface.co/blog/inference-endpoints-embeddings](https://huggingface.co/blog/inference-endpoints-embeddings)

> huggingface/TEI (candle, flashbert) 0.54 18.491 infinity (torch + compile + fa2) 0.51 19.562
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> sentence-transformers (fp16) 0.17 59.107
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> sentence-transformers (torch) 256.884 0.04 infinity (torch) 353.065?? 0.03 (needs revision) huggingface/TEI (candle) 1104.357 0.009
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> Results: NVIDIA L4 ( BAAI/bge-large-en-v1.5 | bert-large )
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> Results: CPU-only ( BAAI/bge-small-en-v1.5 | bert-small )
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> Requests # / sec (1 request = 256 sentences / 115_000 tokens) * time to run benchmark (10 requests = 1_150_000 tokens)
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> CPU and NVIDIA: GCP g2-standard-16 Intel Cascade Lake 1 x NVIDIA L4, cu122
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> ghcr.io/huggingface/text-embeddings-inference:89-0.6 --model-id BAAI/bge-large-en-v1.5 --max-client-batch-size 256
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> pip install "infinity_emb[all]==0.0.25"
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> accuracy: each backend must have a ~1e-4 prevision over the torch fp32 embeddings
>
> — [michaelfeil.github.io/infinity/0.0.75/benchmarking](https://michaelfeil.github.io/infinity/0.0.75/benchmarking)

> cargo build --release --bin text-embeddings-router --features ort,candle,mkl,static-linking,http --no-default-features
>
> — [github.com/huggingface/text-embeddings-inference/blob/e5bae877d23aa…](https://github.com/huggingface/text-embeddings-inference/blob/e5bae877d23aa17f2f5d44717efb0a7c72e7de44/Dockerfile)

</details>
