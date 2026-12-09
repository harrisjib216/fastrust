# llm-multimodal (SMG gateway's image preprocessing for vision-language models)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust image preprocessing for vision-language models in the SMG gateway, 1.9x to 3.9x faster per image than the transformers image processors on one core, except for Llama 4.

| | |
|---|---|
| **Beats** | The Hugging Face transformers 5.17.0 image processor class for each checkpoint (Python 3.12, torch 2.13.0 CPU, Pillow 12.3.0 with libjpeg-turbo), one compute thread |
| **Claimed result** | Reference time over the crate's time, median over 19 image classes (range), by processor configuration: qwen3_vl 3.91x (1.83x .. 5.65x), qwen3_omni 3.76x (1.85x .. 5.52x), llava with the pixtral processor 3.31x (1.52x .. 5.47x), qwen_vl 2.98x (1.68x .. 4.08x), glm53_flash 2.78x (1.62x .. 4.79x), kimi_k25 2.56x (1.48x .. 3.98x), minimax_m3 2.25x (1.37x .. 3.78x), llava 1.98x (1.10x .. 3.66x), gemma4 1.89x (1.26x .. 4.91x), llama4 0.88x (0.49x .. 4.22x). qwen3_vl per image: JPEG 1024x768 3.72 ms vs 19.3 ms (5.18x), JPEG 8192x8192 451 ms vs 1011 ms (2.24x); llama4 JPEG 1024x768 25.9 ms vs 17.0 ms (0.66x) |
| **Workload** | Decode and preprocess one image at a time into model input tensors, per processor configuration, over 19 image classes (JPEG, PNG, WebP, GIF, BMP and TIFF from 256x256 to 8192x8192, plus progressive, CMYK, greyscale, EXIF-rotated and alpha variants), on one pinned core; the crate's figure also includes writing the wire bytes |
| **Metric** | time per image (ratio of the reference's time to the crate's) |
| **Hardware** | x86_64, one core per cell with its SMT sibling checked idle (CPU model not stated) |
| **OS** | Linux |
| **Toolchain** | cargo 1.100.0 (3acc79c0c 2026-11-05), release build with jemalloc, turbojpeg and libwebp 1.2.0; reference: Python 3.12.16, transformers 5.17.0, torch 2.13.0+cpu, Pillow 12.3.0 |
| **Measured** | 2026-11-20 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS (the benchmark harness is Linux-only) |
| **Install** | cargo add llm-multimodal |
| **Links** | [repository](https://github.com/smg-project/smg) · [documentation](https://docs.rs/llm-multimodal) · [benchmark](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md) |

## Verdict

On one core, the crate's image preprocessing beat the transformers image processor in 12 of the 13 configurations the library has a class for, by a median of 1.89x (Gemma 4) to 3.91x (Qwen3-VL) across 19 image classes, while matching its decoded pixels and, for most, its float32 output; the exception is Llama 4, where the crate is slower (0.88x) and its float32 output differs from the reference.

**Why tier C:** First-party harness in the repository with pinned reference versions, binaries' hashes and every round in csv, but the machine is identified only as x86_64 Linux.

## Use it when

- Serving vision-language models behind a Rust gateway where image preprocessing runs on CPU per request
- Qwen-VL, Qwen3-VL/Omni, GLM, MiniMax, Kimi, Gemma 4 or Pixtral-style processors, where every image class came out faster

## Skip it when

- Llama 4 images: the crate was slower than the transformers processor on most classes and its float32 output did not match
- You need exact parity for a processor the library ships only as checkpoint code; those configurations have no reference measurement

## How it is fast

It reimplements each model's resize, crop, patching and normalisation in Rust over decoders backed by libjpeg-turbo and libwebp, writes the model's wire format (bf16 or float32) directly, and runs without Python, NumPy or torch tensor overhead per image.

## What it costs

- Each processor is a reimplementation that must track upstream changes in transformers to stay byte-identical

## Problems with the evidence

- One thread on one machine with synthetic images (one seeded scene in many containers), as the harness README says; no gateway, engine or load
- The reference runs three rounds of 10 repeats against the crate's 15 rounds
- For Kimi K2.5 and Llama 4 the crate's float32 output did not byte-match the reference's (decoded pixels did), so those two comparisons are not identical work

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> | `qwen3_vl` | -12 % | -31 % .. 0 % | -11 % | +1 % | 12 / 7 / 0 | 20 of 20 | 224 of 224 (12 refused on both) | 3.91x (1.83x .. 5.65x) | 20 of 20, 20 of 20 | 20 of 20 |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | `qwen3_omni` | -13 % | -30 % .. +1 % | -13 % | 0 % | 13 / 6 / 0 | 20 of 20 | 224 of 224 (12 refused on both) | 3.76x (1.85x .. 5.52x) | 20 of 20, 20 of 20 | 20 of 20 |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | `llava` with the `pixtral` processor | -29 % | -41 % .. -9 % | -29 % | -25 % | 19 / 0 / 0 | 20 of 20 | 236 of 236 | 3.31x (1.52x .. 5.47x) | 20 of 20, 20 of 20 | 20 of 20 |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | `qwen_vl` | -41 % | -50 % .. -22 % | -41 % | -36 % | 19 / 0 / 0 | 20 of 20 | 224 of 224 (12 refused on both) | 2.98x (1.68x .. 4.08x) | 20 of 20, 20 of 20 | 20 of 20 |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | `glm53_flash` | -51 % | -62 % .. -26 % | -51 % | -45 % | 19 / 0 / 0 | 20 of 20 | 224 of 224 (12 refused on both) | 2.78x (1.62x .. 4.79x) | 20 of 20, 20 of 20 | 20 of 20 |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | `kimi_k25` | -35 % | -47 % .. -8 % | -35 % | -62 % | 19 / 0 / 0 | 20 of 20 | 236 of 236 | 2.56x (1.48x .. 3.98x) | 20 of 20, 0 of 20 | 0 of 20 |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | `minimax_m3` | -36 % | -49 % .. -11 % | -36 % | -47 % | 19 / 0 / 0 | 20 of 20 | 224 of 224 (12 refused on both) | 2.25x (1.37x .. 3.78x) | 20 of 20, 20 of 20 | 20 of 20 |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | `llava` | -17 % | -33 % .. +6 % | -17 % | -9 % | 18 / 0 / 1 | 0 of 20 | 0 of 236 | 1.98x (1.10x .. 3.66x) | 20 of 20, 20 of 20 | 0 of 20 |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | `gemma4` | -47 % | -75 % .. -13 % | -47 % | -67 % | 19 / 0 / 0 | 20 of 20 | 236 of 236 | 1.89x (1.26x .. 4.91x) | 20 of 20, 20 of 20 | 20 of 20 |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | `llama4` | -2 % | -22 % .. +7 % | -2 % | -4 % | 9 / 8 / 2 | 0 of 20 | 0 of 236 | 0.88x (0.49x .. 4.22x) | 20 of 20, 0 of 20 | 0 of 20 |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | JPEG 1024x768 | 3.72 | 0 % | 3.69 | +1 % | yes | 19.3 | 5.18x | yes |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | JPEG 8192x8192 | 451 | -26 % | 448 | -26 % | yes | 1011 | 2.24x | yes |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> | JPEG 1024x768 | 25.9 | -2 % | 25.6 | -2 % | no | 17.0 | 0.66x | pixels yes, float32 no |
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/RESULTS.md)

> loads the image processor class the pinned `transformers` holds for the checkpoint's config and times its decode and its preprocess with one compute thread, three rounds of 10 repeats.
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/README.md)

> One thread on one machine: no cell under load, none through the gateway, no engine and no network. The images are one seeded synthetic scene in many containers, not photographs.
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/README.md)

> "transformers": "5.17.0",
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/environment.json)

> "cargo": "cargo 1.100.0 (3acc79c0c 2026-11-05)",
>
> — [github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0…](https://github.com/smg-project/smg/blob/e2237a1abab156608957519eb7c80b810d0d790b/crates/multimodal/benches/release/environment.json)

</details>
