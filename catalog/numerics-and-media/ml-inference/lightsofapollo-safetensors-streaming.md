# safetensors-streaming (Rust monkey-patch for safetensors loading)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3, mmap, HTTP range/S3 fetch)` · `MIT` · 🟡 stale

> A Rust safetensors monkey-patch whose up-to-8.4x load speedups come from timing the stock load first and the patched load second in one process.

| | |
|---|---|
| **Beats** | The stock safetensors package (safe_open / load_file) through transformers, diffusers, sentence-transformers and vLLM |
| **Claimed result** | transformers Phi-3-mini 2.0s vs 0.2s (8.4x), Qwen2.5-7B 7.1x, Qwen2.5-14B 3.9x; diffusers FLUX.2 Klein 29.3s vs 7.6s (3.86x); vLLM 13.2s vs 11.0s (1.21x); baseline always loaded first |
| **Workload** | Load a model from local Hugging Face cache, stock then patched, in one process |
| **Metric** | seconds to load |
| **Hardware** | RTX 4090 (as stated; transformers script loads to CPU) |
| **Measured** | 2026-03-05 |
| **Last commit** | 2026-03-06 |
| **Platforms** | Linux x86_64 (built from source) |
| **Install** | git clone, then maturin develop --release |
| **Links** | [repository](https://github.com/lightsofapollo/safetensors-streaming) · [documentation](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/README.md) · [benchmark](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/benches/compare_transformers.py) |

## Verdict

The 1.21x to 8.4x table comes from scripts that load the model twice in one process, always the stock safetensors load first and the patched load second, each timed once. In benches/compare_transformers.py, both calls are AutoModelForCausalLM.from_pretrained(..., device_map="cpu"). The first call therefore also pays for first-time model-class setup in transformers and for reading the weights into the OS page cache, and the second, patched call reuses both. The order is never swapped and caches are not dropped, so the measured gap cannot be put down to the Rust reader. The README describes stock safetensors as 'a C extension', but the safetensors Python package is itself a Rust (PyO3) extension. The two committed result files in benches/results contain only whitespace. The README credits an RTX 4090, while the transformers script loads to CPU.

**Why tier D:** First-party single runs in a fixed order; committed result files are empty.

## Use it when

- You want to experiment with streaming safetensors weights over HTTP range requests or S3

## Skip it when

- You want a measured local load speedup (the benchmark order is confounded)

## How it is fast

Parses the header in Rust and reads all tensors in bulk from a memory map, instead of one get_tensor call per tensor.

## What it costs

- Monkey-patches safetensors globally; experimental API

## Problems with the evidence

- Baseline always runs first in the same process
- Single runs, no cache dropping
- Result files empty

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Each test loads the model twice — once with the stock `safetensors` library, once with `safetensors-streaming` patched in.
>
> — [github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9…](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/README.md)

> | transformers | Phi-3-mini-4k | 3.8B | 2.0s | 0.2s | **8.4x** |
>
> — [github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9…](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/README.md)

> | transformers | Qwen2.5-7B | 7.6B | 2.2s | 0.3s | **7.1x** |
>
> — [github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9…](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/README.md)

> | transformers | Qwen2.5-14B | 14.8B | 2.8s | 0.7s | **3.9x** |
>
> — [github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9…](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/README.md)

> | diffusers | FLUX.2 Klein 4B | 8.0B | 29.3s | 7.6s | **3.86x** |
>
> — [github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9…](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/README.md)

> | vLLM | Qwen2.5-7B | 7.6B | 13.2s | 11.0s | **1.21x** |
>
> — [github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9…](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/README.md)

> The standard `safetensors` Python library reads weights through a C extension with Python-level iteration.
>
> — [github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9…](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/README.md)

> All benchmarks run on an RTX 4090
>
> — [github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9…](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/README.md)

> Phase 2: Baseline load from cache (standard safetensors) Phase 3: Patched load from cache (our safe_open)
>
> — [github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9…](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/benches/compare_transformers.py)

> device_map="cpu",
>
> — [github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9…](https://github.com/lightsofapollo/safetensors-streaming/blob/5cc6f2e8b2c0c9985db9b14c836ff6a2fc75c249/benches/compare_transformers.py)

</details>
