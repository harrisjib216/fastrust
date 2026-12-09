# deepseek-ocr.rs (Candle-based Rust inference for DeepSeek-OCR and other OCR VLMs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust/Candle port of DeepSeek-OCR with a CLI and OpenAI-style server; one request decoded 1.88x faster than the Python reference, though image embedding was slower.

| | |
|---|---|
| **Beats** | The reference Python (PyTorch/transformers) DeepSeek-OCR pipeline, same prompt and image |
| **Claimed result** | Single request, Rust vs Python: decode overall 30077.840 ms vs 56554.873 ms (1.88x), token loop 26930.216 vs 39227.974 ms (1.46x), prefill 3147.337 vs 5759.684 ms (1.83x); vision embedding 6391.435 vs 3953.459 ms (0.62x, Rust slower) |
| **Workload** | One OCR request (one image and prompt) through DeepSeek-OCR, timed per stage |
| **Metric** | per-stage wall time (ms, single request) |
| **Hardware** | Unnamed Mac (Accelerate backend) |
| **OS** | macOS |
| **Last commit** | 2026-02-12 |
| **Platforms** | CPU, Apple Metal and (alpha) NVIDIA CUDA; prebuilt macOS and Windows bundles |
| **Install** | git clone https://github.com/TimmyOVO/deepseek-ocr.rs && cd deepseek-ocr.rs && cargo run -p deepseek-ocr-cli --release -- --help |
| **Links** | [repository](https://github.com/TimmyOVO/deepseek-ocr.rs) · [documentation](https://github.com/TimmyOVO/deepseek-ocr.rs#readme) · [benchmark](https://github.com/TimmyOVO/deepseek-ocr.rs/blob/02b933df24f5658d10b37dd48c9c354d95c530c3/README.md) |

## Verdict

The README's 'Benchmark Snapshot' times one request: the Rust CLI's overall decode took 30,077.840 ms against the Python pipeline's 56,554.873 ms (1.88x), the token loop 1.46x and prefill 1.83x faster, but image embedding was slower in Rust (6,391.435 ms vs 3,953.459 ms, 0.62x). It is a single request on an unnamed Mac with the Accelerate backend, and the Python side's device and precision are not stated, so the result is directional.

**Why tier D:** First-party single-request snapshot; no machine model, Python device or dtype, run count or date. A benchmark suite exists in the repository but the table is not tied to a recorded run of it.

## Use it when

- You want to serve DeepSeek-OCR locally on a Mac or CPU box as a single native binary without a Python stack

## Skip it when

- Your workload is dominated by image encoding, where the Rust path was slower in the snapshot
- You serve at scale on NVIDIA GPUs: CUDA support is alpha and vLLM-class servers were not compared

## How it is fast

Candle tensor kernels (Accelerate, Metal, MKL or CUDA backends) with no Python interpreter in the token-generation loop; prompt tokenization in Rust was about 100x faster than the Python path, though that stage is under 50 ms either way. The README attributes no specific optimization to the decode gain.

## What it costs

- Model support and features trail the upstream Python release

## Problems with the evidence

- One request, unnamed machine, Python device and precision not stated
- Mixed result: vision embedding and input preparation were slower in Rust

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Single-request Rust CLI (Accelerate backend on macOS) compared with the reference Python pipeline on the same prompt and image:
>
> — [github.com/TimmyOVO/deepseek-ocr.rs/blob/02b933df24f5658d10b37dd48c…](https://github.com/TimmyOVO/deepseek-ocr.rs/blob/02b933df24f5658d10b37dd48c9c354d95c530c3/README.md)

> | Decode – Overall (`decode.generate`)              | 30077.840      | 30077.840    | 56554.873    | 1.88x      | | Decode – Token Loop (`decode.iterative`)          | 26930.216      | 26930.216    | 39227.974    | 1.46x      | | Decode – Prompt Prefill (`decode.prefill`)        | 3147.337       | 3147.337     | 5759.684     | 1.83x      |
>
> — [github.com/TimmyOVO/deepseek-ocr.rs/blob/02b933df24f5658d10b37dd48c…](https://github.com/TimmyOVO/deepseek-ocr.rs/blob/02b933df24f5658d10b37dd48c9c354d95c530c3/README.md)

> | Prompt – Build Tokens (`prompt.build_tokens`)     | 0.466          | 0.466        | 45.434       | 97.42x     |
>
> — [github.com/TimmyOVO/deepseek-ocr.rs/blob/02b933df24f5658d10b37dd48c…](https://github.com/TimmyOVO/deepseek-ocr.rs/blob/02b933df24f5658d10b37dd48c9c354d95c530c3/README.md)

> | Vision – Embed Images (`vision.compute_embeddings`)| 6391.435      | 6391.435     | 3953.459     | 0.62x      |
>
> — [github.com/TimmyOVO/deepseek-ocr.rs/blob/02b933df24f5658d10b37dd48c…](https://github.com/TimmyOVO/deepseek-ocr.rs/blob/02b933df24f5658d10b37dd48c9c354d95c530c3/README.md)

</details>
