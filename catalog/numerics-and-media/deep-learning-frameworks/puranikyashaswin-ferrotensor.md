# Ferrotensor (LoRA fine-tuning and training on any GPU through wgpu)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Deep learning frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust LoRA fine-tuning and training stack on wgpu that runs steps about 1.1x to 1.9x faster than eager PyTorch + PEFT on an A10G, but still loses to compiled PyTorch.

| | |
|---|---|
| **Beats** | PyTorch 2.15.0 with PEFT 0.21.3 and transformers 5.23.0 in eager mode on the same NVIDIA A10G (compiled PyTorch, Unsloth and MLX-LM also measured) |
| **Claimed result** | A10G, LoRA rank 8, batch 1 x 8, sequence length 256, 250 steps, median seconds per optimizer step, PyTorch + PEFT (eager) vs Ferrotensor: SmolLM2-135M 0.9459 s vs 0.5071 s (1.87x); 360M 1.0128 s vs 0.5549 s (1.83x); 1.7B 0.7606 s vs 0.6709 s (1.13x). Against torch.compile: SmolLM2-135M 0.1288 s vs 0.4958 s (0.26x), batch 8 x 1 0.0516 s vs 0.1769 s (0.29x); SmolLM2-1.7B 0.219 vs 0.249 s per step and Llama-3.2-1B 0.149 vs 0.184 s, with Unsloth at 0.501 and 0.336 s; peak memory 6,199 MiB vs 4,893 MiB for torch.compile on SmolLM2-1.7B. M2 MacBook Air: 0.336 s per step vs MLX-LM 0.356; decode 182 vs MLX-LM 206 tokens/s |
| **Workload** | LoRA supervised fine-tuning of SmolLM2 (135M, 360M, 1.7B) and Llama-3.2-1B on cleaned Alpaca rows, LoRA on q/k/v/o, sequence length 256, 8-sequence optimizer steps, 250 steps, comparing median time per step and held-out loss; plus decode throughput on an Apple M2. |
| **Metric** | time per training step, memory, tokens per second |
| **Hardware** | NVIDIA A10G 24 GB (driver 595.112.07, Vulkan through wgpu, 4 vCPUs, 15 GiB RAM); Apple M2 MacBook Air 8 GB |
| **OS** | Linux (A10G); macOS (M2) |
| **Measured** | 2026-11-19 |
| **Last commit** | 2026-12-05 |
| **Platforms** | GPUs through wgpu (Vulkan, Metal, DX12); run on NVIDIA (A10G, T4) and Apple silicon, with AMD and Intel GPUs not yet tested on real hardware |
| **Install** | cargo add ferrotensor, or the ferrotensor CLI |
| **Links** | [repository](https://github.com/puranikyashaswin/ferrotensor) · [documentation](https://docs.rs/ferrotensor) · [benchmark](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/docs/examples/lora-sft.md) |

## Verdict

Against the default, eager PyTorch + PEFT, Ferrotensor's LoRA fine-tune steps are 1.87x faster for SmolLM2-135M, 1.83x for 360M and 1.13x for 1.7B with matching held-out loss. But the project's own later A10G run shows PyTorch with torch.compile 12% to 19% faster per step on both larger models it tried, and at 135M compiled PyTorch was about 4x faster (0.1288 s vs 0.4958 s per step); Ferrotensor also uses more GPU memory than PyTorch, and on an M2 MLX-LM decodes faster (206 vs 182 tokens/s).

**Why tier A:** First-party, but the authors publish negative results, pin every library version and commit, interleave three repeats per framework, and state the GPU, driver, vCPUs and recipe; the code and scripts are public. No rustc version is given.

## Use it when

- You fine-tune small models with LoRA outside the CUDA and Python stack (Vulkan or Metal) and want a single Rust binary instead of a Python environment
- Your alternative is eager PyTorch + PEFT on small models, where the step-time gain was largest

## Skip it when

- You can use torch.compile on NVIDIA: it was 12% to 19% faster per step on 1B-class models and about 4x faster at 135M
- GPU memory is tight: Ferrotensor peaked above both PyTorch and Unsloth

## How it is fast

Training runs as precompiled wgpu compute kernels (including a cooperative-matrix matmul) driven from Rust, so there is no per-op Python dispatch; that is what eager PyTorch pays and torch.compile with graph capture removes, which is why the advantage disappears against compiled PyTorch.

## What it costs

- More GPU memory than PyTorch and Unsloth for the same fine-tune
- A much smaller model and recipe surface than PyTorch + PEFT

## Problems with the evidence

- First-party, single A10G and single M2 machine, three repeats at most
- The eager comparison (19 November 2026, 0.7.1 code) and the compiled comparison (1 December 2026, a pre-release branch) were run on different days and with different precisions
- The M2 numbers come from builds not yet in a release

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Main at `3deacf6`, the code in 0.7.1, ran against PyTorch 2.15.0 with PEFT 0.21.3 and transformers 5.23.0 in eager mode (no TF32 and no `torch.compile`) on one NVIDIA A10G. The recipe was SmolLM2 with LoRA rank 8 on q, k, v and o, batch 1 × 8, sequence length 256, 250 steps and the same Alpaca split. Each framework ran three times, interleaved.
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/docs/examples/lora-sft.md)

> #### 19 November 2026: the code in 0.7.1
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/docs/examples/lora-sft.md)

> | SmolLM2-135M | 0.9459 s | 0.5071 s | 1.87× | +0.0026 | | SmolLM2-360M | 1.0128 s | 0.5549 s | 1.83× | -0.0037 | | SmolLM2-1.7B | 0.7606 s | 0.6709 s | 1.13× | -0.0005 |
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/docs/examples/lora-sft.md)

> For SmolLM2-135M at batch 1 × 8, PyTorch with graph capture, TF32 and lengths padded to 32 took 0.1288 s per step, and Ferrotensor took 0.4958 s (0.26×). At batch 8 × 1, `torch.compile` took 0.0516 s and Ferrotensor took 0.1769 s (0.29×).
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/docs/examples/lora-sft.md)

> One NVIDIA A10G (23,028 MiB, driver 595.112.07, Vulkan through wgpu, 4 vCPU, 15 GiB RAM), run on 1 December 2026.
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/benchmarks/RESULTS.md)

> | SmolLM2-1.7B | Ferrotensor | 0.249 | 6,199 | 1.0137 | | SmolLM2-1.7B | PyTorch + PEFT, `torch.compile` | 0.219 | 4,893 | 1.0125 | | SmolLM2-1.7B | Unsloth | 0.501 | 4,165 | 1.0129 | | Llama-3.2-1B | Ferrotensor | 0.184 | 4,891 | 1.2086 | | Llama-3.2-1B | PyTorch + PEFT, `torch.compile` | 0.149 | 4,121 | 1.2130 | | Llama-3.2-1B | Unsloth | 0.336 | 3,231 | 1.2130 |
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/benchmarks/RESULTS.md)

> - On the A10G, compiled PyTorch is still faster than Ferrotensor on both   models (12% and 19% less time per step), and Ferrotensor uses more GPU   memory than PyTorch and Unsloth. It is about twice as fast as Unsloth.
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/README.md)

> | Apple M2 MacBook Air 8 GB, Metal | LoRA fine-tune of SmolLM2-135M, batch 8, seconds per step | 0.336 | MLX-LM 0.356 |
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/README.md)

> | Apple M2 MacBook Air 8 GB, Metal | Decode of SmolLM2-135M-Instruct, tokens per second | 182 | MLX-LM 206; Ollama 129 |
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/README.md)

> the branch that became pull request #292 (the cooperative-matrix matmul on by default)
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/benchmarks/RESULTS.md)

> [AMD and Intel are not yet tested on real hardware](#tested-on)
>
> — [github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7…](https://github.com/puranikyashaswin/ferrotensor/blob/e5ece104ce92cf045048c7403c2b57bfb016a966/README.md)

</details>
