# speakrs (pyannote-style speaker diarization in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A Rust port of pyannote's community-1 diarization pipeline that matches its DER on VoxConverse while running about 60x faster on an RTX 4090 and about 22x faster on an M4 Pro.

| | |
|---|---|
| **Beats** | pyannote.audio's speaker-diarization-community-1 pipeline (PyTorch) on the same GPU: CUDA on an RTX 4090, MPS on an Apple M4 Pro, batch size 32 |
| **Claimed result** | VoxConverse dev (216 files, 1217.8 min), collar 0 ms: RTX 4090 speakrs cuda 7.0% DER in 38.2s (1912x real time), cuda-fast 7.4% in 20.0s (3646x), pyannote community-1 CUDA 7.2% in 2301.3s (32x); Apple M4 Pro speakrs coreml 7.1% in 138.2s (529x) vs pyannote MPS 7.2% in 2998.8s (24x); RTX 5090 speakrs cuda 25.0s (2922x). README: speakrs cuda 'about 60 times faster' and cuda-fast 'about 115 times faster' than pyannote on the RTX 4090; about 22x on the M4 Pro (derived from page data) |
| **Workload** | Full speaker diarization (segmentation, powerset decoding, aggregation, embedding, PLDA and VBx clustering) of every file in a benchmark corpus, scored with DER at collar 0 ms; speakrs CUDA timings use the batch streaming API with WAV decoding on worker threads, median of 3 runs. |
| **Metric** | time (real-time factor) and DER |
| **Hardware** | NVIDIA RTX 4090 cloud container with 16 CPU cores and 8 GiB RAM (driver 580.126.18); RTX 5090 with Intel Core Ultra 7 270K Plus; Apple M4 Pro |
| **OS** | Linux (CUDA 13.0 driver stack); macOS 26.3 on the M4 Pro |
| **Measured** | 2026 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Linux x86-64 and arm64, macOS on Apple silicon (CoreML), Windows x86-64; CUDA for NVIDIA, ONNX Runtime MIGraphX for AMD; Python wheels |
| **Install** | cargo add speakrs --features cuda (or coreml, cpu); pip install speakrs; or the release CLI |
| **Links** | [repository](https://github.com/avencera/speakrs) · [documentation](https://docs.rs/speakrs) · [benchmark](https://github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd09c691/README.md) |

## Verdict

On VoxConverse dev speakrs reaches the same accuracy as pyannote community-1 (7.0% vs 7.2% DER) while running about 60x faster on an RTX 4090 (38.2 s vs 2301.3 s) and about 22x faster with CoreML on an M4 Pro (138.2 s vs 2998.8 s) (derived from page data), and the per-dataset tables show the same DER on most other corpora. The GPU comparison uses runs made at different times in matching containers, and speakrs is timed through its batch API.

**Why tier C:** First-party; the GPU models, driver versions, CPU counts, RAM and timing method are stated and the raw tables are in the repository, but there is no rustc version or build profile and the pyannote CUDA run was made earlier in a separate container.

## Use it when

- You diarize large volumes of audio and want pyannote community-1 accuracy without a Python and PyTorch runtime
- You run on Apple silicon, where the CoreML backend was about 22x faster than pyannote on MPS

## Skip it when

- You need pyannote's other pipelines, fine-tuning or its exact numerical output: CoreML, CUDA and ONNX Runtime results can differ slightly
- Your audio arrives one short file at a time; the headline CUDA numbers come from the batch streaming API

## How it is fast

The whole pipeline runs natively with no Python: segmentation and embedding models execute on native CUDA or CoreML backends, the clustering stages are Rust, and the batch API keeps the GPU busy by decoding audio on worker threads and clustering one file while the GPU processes the next. The 'fast' modes also halve the number of windows by using a 2 s step.

## What it costs

- No inference backend is enabled by default: you pick cuda, coreml, cpu or migraphx at build time
- Implements the community-1 pipeline only

## Problems with the evidence

- First-party benchmark; the pyannote CUDA run was made earlier in a separate container with the same GPU, CPU count, RAM and driver, not back to back
- speakrs CUDA rows are the median of 3 runs through a batch API that overlaps decoding, GPU work and clustering across files; pyannote was run with batch size 32
- The cuda-fast and coreml-fast modes use a 2 s step and lose some accuracy (7.4% DER on VoxConverse dev)
- The RTX 4090 host did not report its CPU model, and no rustc version or build profile is given
- The competing polyvoice diarizer ran speakrs's CoreML pipeline on the 232-file VoxConverse test set in August 2026 on an Apple M1 Pro with its own scorer: 11.08% DER against speakrs's published 11.1%, at about 144x real time warm; it did not run pyannote, so the speedup over pyannote itself has no independent check.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> On VoxConverse dev on an RTX 4090, speakrs `cuda` is about 60 times faster than an earlier pyannote CUDA run, with 7.0% versus 7.2% DER. `cuda-fast` is about 115 times faster, with 7.4% DER.
>
> — [github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd…](https://github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd09c691/README.md)

> | RTX 4090 | `speakrs` `cuda` | **7.0%** | 38.2s | 1912x | | RTX 4090 | `speakrs` `cuda-fast` | 7.4% | 20.0s | **3646x** | | RTX 5090 | `speakrs` `cuda` | **7.0%** | 25.0s | 2922x |
>
> — [github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd…](https://github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd09c691/README.md)

> | RTX 4090 | pyannote community-1 (CUDA) | 7.2% | 2301.3s | 32x | | Apple M4 Pro | `speakrs` `coreml` | **7.1%** | 138s | **529x** |
>
> — [github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd…](https://github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd09c691/README.md)

> The two speakrs RTX 4090 rows ran in the same container, with 16 CPU cores (the cloud host doesn't report the CPU model), 8 GiB of RAM and NVIDIA driver 580.126.18. Their times are the median of 3 runs. The pyannote row ran earlier in a container with the same GPU, CPU count, RAM and driver, so the speedups compare separate runs. The RTX 5090 rows ran on an Intel Core Ultra 7 270K Plus with
>
> — [github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd…](https://github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd09c691/README.md)

> All results use collar=0ms and pyannote batch size 32.
>
> — [github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd…](https://github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd09c691/benchmarks/README.md)

> ### VoxConverse Dev (216 files, 1217.8 min)
>
> — [github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd…](https://github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd09c691/benchmarks/README.md)

> | pyannote community-1 (MPS) | 7.2% | 2.3% | 2.3% | 2.6% | 2998.8s | 24x | | **speakrs CoreML** | **7.1%** | 2.3% | 2.3% | 2.6% | 138.2s | **529x** |
>
> — [github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd…](https://github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd09c691/benchmarks/README.md)

> Driver 580.126.18; nvidia-smi CUDA 13.0
>
> — [github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd…](https://github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd09c691/benchmarks/voxconverse-dev.txt)

> Hardware: Apple M4 Pro, macOS 26.3
>
> — [github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd…](https://github.com/avencera/speakrs/blob/f359ab16a9c5f6fe4af423801c9f9a5bfd09c691/benchmarks/README.md)

> **Date:** 2026-08-03/04
>
> — [github.com/ekhodzitsky/polyvoice/blob/4797cf2eb3dff724e7c461bd63271…](https://github.com/ekhodzitsky/polyvoice/blob/4797cf2eb3dff724e7c461bd6327174aabdcd907/benchmarks/results/speakrs-h2h-2026-08-03/VERDICT.md)

> **Host:** Apple M1 Pro, macOS arm64
>
> — [github.com/ekhodzitsky/polyvoice/blob/4797cf2eb3dff724e7c461bd63271…](https://github.com/ekhodzitsky/polyvoice/blob/4797cf2eb3dff724e7c461bd6327174aabdcd907/benchmarks/results/speakrs-h2h-2026-08-03/VERDICT.md)

> **speakrs accuracy claim is real** — 11.08% on our scorer ≈ their published 11.1%.
>
> — [github.com/ekhodzitsky/polyvoice/blob/4797cf2eb3dff724e7c461bd63271…](https://github.com/ekhodzitsky/polyvoice/blob/4797cf2eb3dff724e7c461bd6327174aabdcd907/benchmarks/results/speakrs-h2h-2026-08-03/VERDICT.md)

> **Speed:** polyvoice cold CLI ~40× remains strong; speakrs CoreML warm ~144× on M1 Pro (their 631× is M4 Pro / different protocol).
>
> — [github.com/ekhodzitsky/polyvoice/blob/4797cf2eb3dff724e7c461bd63271…](https://github.com/ekhodzitsky/polyvoice/blob/4797cf2eb3dff724e7c461bd6327174aabdcd907/benchmarks/results/speakrs-h2h-2026-08-03/VERDICT.md)

</details>
