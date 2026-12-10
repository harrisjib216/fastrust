# Text Generation Inference (TGI v3)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (launcher, router, batching and radix-trie prefix cache) with a Python model server and CUDA kernels` · `Apache-2.0` · 🟡 stale

> Hugging Face's LLM server with a Rust router; its 13x-faster-than-vLLM claim rests on one prefix-cached 70B case, and it is now in maintenance mode.

| | |
|---|---|
| **Beats** | vLLM (the chart names v0.6.4post1) with prefix caching enabled, serving the same Llama 3.1 8B or 70B model on the same GPUs |
| **Claimed result** | Docs: TGI processes 3x more tokens, 13x faster than vLLM on long prompts; a 13x speedup over vLLM with prefix caching, and up to 30x speedup without prefix caching. Table, second run, TGI v3 vs vLLM seconds to finish: L4 8B small 17.5 vs 19.9, long 53 vs 57; 4xL4 8B small 4.8 vs 6, long 3.2 vs 12.5; 8xH100 70B small 6.2 vs 7.4, long 2 vs 27.5. First run: L4 small 19.9 vs 19.9, long 49.8 vs 55; 4xL4 small 13 vs 12.6, long 47 vs 50.3; 8xH100 small 7.5 vs 7.6, long 12.1 vs 28.3. Second run 1.14x-1.25x on the small test, 1.08x-13.75x on the long test; first run 0.97x-1.10x except 2.34x on the 70B long test (derived from page data). Neither table shows a 30x case. |
| **Workload** | k6 load tests: a small scenario of the first 200 Orca requests (about 8k prompt tokens in all) and a long scenario of 20 requests totalling 200k prompt tokens (10 on the single L4), timing how long each engine takes to finish a fixed set of requests; prefix caching on, with the second run reported as the headline. Models Llama 3.1 8B Instruct (L4, 4xL4) and Llama 3.1 70B Instruct (8xH100). |
| **Metric** | time to complete a fixed request set |
| **Hardware** | 1x NVIDIA L4 (24 GB), 4x L4, 8x H100 |
| **Toolchain** | TGI v3; vLLM launched with --enable-prefix-caching (version named only in the chart image) |
| **Measured** | 2024-12 |
| **Last commit** | 2026-03-21 |
| **Platforms** | NVIDIA and AMD GPUs, Intel Gaudi and GPUs, AWS Inferentia, plus a llama.cpp backend |
| **Install** | docker run ghcr.io/huggingface/text-generation-inference --model-id <model> |
| **Links** | [repository](https://github.com/huggingface/text-generation-inference) · [documentation](https://huggingface.co/docs/text-generation-inference) · [benchmark](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md) |

## Verdict

The 13x headline is one case, a 70B long-prompt test measured on its second run after TGI's prefix cache had kept the conversation; on the small test the two engines differ by 1.25x or less, and on the first run the gap is 1.0x to 2.3x. The comparison is two years old, against a vLLM release from late 2024, and TGI is now in maintenance mode with its maintainers recommending vLLM and SGLang, the very default it claimed to beat.

**Why tier C:** First-party. The k6 load scripts, dataset preparation and launch commands are in the repository and the GPUs are stated, but the vLLM version appears only in a chart image, no raw logs or driver and CUDA versions are given, and nobody independent has reproduced it.

## Use it when

- You already run TGI and your traffic resends long shared prefixes (long documents or chat histories) to the same replica, the case where the 13.75x result came from.

## Skip it when

- You are choosing a server today: TGI accepts only minor fixes and its README recommends vLLM or SGLang going forward.
- Your prompts are short or rarely repeat: the small test was at most 25% faster than vLLM, and first runs without a warm cache were within about 10% except the 70B long test.
- You run several replicas without sticky sessions; the docs note the prefix cache then gives no speed benefit.

## How it is fast

The Rust router keeps a radix trie of past prompts' KV-cache blocks, so a follow-up that repeats a long conversation skips its prefill (the docs put the lookup at about 5 to 6 microseconds). Chunked prefill, flashinfer and flash-decoding kernels and dropping prompt logits by default cut memory use, letting one L4 hold about 30k tokens of Llama 3.1 8B against about 10k for vLLM.

## What it costs

- The prefix cache helps only when requests sharing a prefix reach the same replica.
- Prompt logits are off by default to save memory; --enable-prefill-logprobs restores them at the cost of shorter prompts.

## Problems with the evidence

- The headline numbers are from the second run, chosen so that prefix caching applies; on the first run the 70B long test was 2.34x, and the other five tests 0.97x to 1.10x (derived from page data).
- The 30x without prefix caching is not supported by either published table.
- vLLM's version is given only in the chart image (v0.6.4post1); vLLM has had many releases since, including its V1 engine.
- Only the router and prefix cache are Rust; the model execution runs in a Python server with CUDA kernels, so most of the gain is not attributable to Rust.
- First-party benchmark with no independent reproduction found.
- The only independent comparison found, a single-author paper (Kolluru, arXiv 2511.17593, November 2025, 4x A100 80GB, Llama 2 7B to 70B), tested TGI v2.3.0, the release before v3, against vLLM v0.6.1 and found vLLM ahead on throughput: it peaked at 3.67x TGI's tokens per second on 7B and 2.1x on 70B, while TGI had the lower time to first token at 25 concurrent users.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> Performance leap: TGI processes 3x more tokens, 13x faster than vLLM on long prompts. Zero config !
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> Our benchmarking results show significant performance gains, with a 13x speedup over vLLM with prefix caching, and up to 30x speedup without prefix caching.
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> |2nd run ||**TGI v3** (time in s)|**vLLM** (s)|**Amount of req**| |**Llama 3.1 8b**|Small test - L4 - 8B|17.5|19.9|200| |**Llama 3.1 8b**|Long test* - L4 - 8B|53|57|10| |**Llama 3.1 8b**|Small test - 4xL4 - 8B|4.8|6|200| |**Llama 3.1 8b**|Long test - 4xL4 - 8B|3.2|12.5|20| |**Llama 3.1 70b**|Small test - 8XH100 - 70B|6.2|7.4|200| |**Llama 3.1 70b**|Long test - 8H100 - 70B|2|27.5|20|
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> |1st run ||TGI (s)|vLLM (s)|Amount of req| |**Llama 3.1 8b**|Small test - L4|19.9|19.9|200| |**Llama 3.1 8b**|Long test (10) - L4|49.8|55|10| |**Llama 3.1 8b**|Small test - 4xL4|13|12.6|200| |**Llama 3.1 8b**|Long test - 4xL4|47|50.3|20| |**Llama 3.1 70b**|Small test - 8XH100|7.5|7.6|200| |**Llama 3.1 70b**|Long test - 8H100|12.1|28.3|20|
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> We benchmarked engines with prefix caching on, so we are reporting the results of the 2nd run, not the first one.
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> This scenario consists of the first 200 requests from the orca datasets being prompted to the model. The 200 requests total 8k tokens together
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> This scenario consists of 20 requests totalling 200k prompt tokens
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> A single L4 (24GB) can handle 30k tokens on llama 3.1-8B, while vLLM gets barely 10k.
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> The overhead of the lookup is ~5us.
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> Our optimized prefix caching structure allows for fast query matching, even for long prompts. The overhead is roughly 6us.
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> vLLM: `vllm serve $MODEL_ID --tensor-parallel $N —enable-prefix-caching` (or docker variant)
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> there's no reason for every query from a particular user to hit the same replica, therefore the cache will not be present, meaning no speed benefit
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/docs/source/conceptual/chunking.md)

> text-generation-inference is now in maintenance mode. Going forward, we will accept pull requests for minor bug fixes, documentation improvements and lightweight maintenance tasks.
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/README.md)

> This approach is now adopted by downstream inference engines, which we contribute to and recommend using going forward: [vllm](https://github.com/vllm-project/vllm), [SGLang](https://github.com/sgl-project/sglang)
>
> — [github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e7…](https://github.com/huggingface/text-generation-inference/blob/b4adbf2f6e2e721280bd0ea5f91d70f7d033f5ed/README.md)

> Llama-2-7B: vLLM achieves peak throughput of 15,243 tokens/sec at 100 concurrent requests, compared to TGI's 4,156 tokens/sec—a 3.67x advantage.
>
> — [arxiv.org/html/2511.17593v1](https://arxiv.org/html/2511.17593v1)

> Llama-2-70B: With tensor parallelism across 4 GPUs, vLLM maintains 2.1x higher throughput (3,245 vs 1,544 tokens/sec).
>
> — [arxiv.org/html/2511.17593v1](https://arxiv.org/html/2511.17593v1)

> TGI exhibits lower TTFT at low percentiles, making it more responsive for initial user feedback
>
> — [arxiv.org/html/2511.17593v1](https://arxiv.org/html/2511.17593v1)

> HuggingFace TGI v2.3.0
>
> — [arxiv.org/html/2511.17593v1](https://arxiv.org/html/2511.17593v1)

> GPU: 4x NVIDIA A100 80GB (SXM4)
>
> — [arxiv.org/html/2511.17593v1](https://arxiv.org/html/2511.17593v1)

</details>
