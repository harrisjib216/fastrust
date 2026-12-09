# Fluxion (differentiable audio DSP runtime: IIR/FIR filters)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (CUDA kernels via Burn/CubeCL), with Python, C ABI and WebAssembly bindings` · `MIT` · 🟢 active

> Rust audio DSP runtime for differentiable IIR/FIR filters; 9-41x torchaudio and 1.1-1.7x torchfx on multi-threaded CPU filtering, but slower to train on CPU and only ties SoX on files.

| | |
|---|---|
| **Beats** | torchaudio lfilter, SciPy sosfilt and the torchfx and GRAFX PyTorch filter libraries (PyTorch 2.10), plus SoX for file-to-file filtering |
| **Claimed result** | CPU multi-thread throughput (Msamples/s): 64-signal batch 2603 vs torchfx 1893, torchaudio 64, scipy sosfilt 208; 8-channel 1354 vs torchfx 1202; mono order-16 cascade 109 vs scipy 92, torchfx 63; 9-41x faster than torchaudio and grafx, 1.1-1.7x faster than torchfx. Single thread: batch 897 vs 364, but 8-channel 288 vs torchfx 407. GPU resident 2990 vs torchfx 1580. FIR 2047 taps over 10 s: 2.7 ms vs scipy 4.8 ms, torchaudio 44.5 ms. CLI vs sox 176.2 vs 174.9 ms. CPU training step 1.4-3.2x slower than torchaudio and grafx |
| **Workload** | Exact IIR second-order-section cascades in float32: a 64 x 524k batch (3 sections), 8 x 60 s channels (order 4), one 60 s mono signal (order 16), and a 16384 x 4096 GPU batch (order 8); a 2047-tap FIR; a 60 s stereo WAV through an order-16 cascade on the command line; and forward-plus-backward training steps. |
| **Metric** | throughput |
| **Hardware** | Intel Core i9-10900KF (20 threads, 32 GB) with an NVIDIA RTX 3070 (8 GB, CUDA 12.4); Raspberry Pi 5 for edge runs |
| **OS** | Linux 6.8 |
| **Toolchain** | Rust stable (version not stated); baselines on Python 3.10.12 with PyTorch 2.10.0+cu128 |
| **Measured** | 2026-10 |
| **Last commit** | 2026-10-13 |
| **Platforms** | Linux, macOS, Windows, ARM64 (Raspberry Pi), wasm32; CUDA for the GPU path |
| **Install** | cargo add fluxion-dsp (Python: pip install fluxion-dsp) |
| **Links** | [repository](https://github.com/matteospanio/fluxion) · [documentation](https://docs.rs/fluxion-dsp) · [benchmark](https://arxiv.org/html/2610.24622v1) |

## Verdict

On forward filtering it holds: with multiple threads Fluxion has the highest exact-recurrence CPU throughput, 9-41x torchaudio and GRAFX and 1.1-1.7x torchfx; it beats SciPy sosfilt on the order-16 cascade (109 vs 92 Msamples/s) and FIR convolution (2.7 vs 4.8 ms); and it leads in the resident GPU regime (2990 vs 1580 Msamples/s for torchfx). But single-threaded, torchfx wins the 8-channel workload (407 vs 288); the CLI only ties SoX (176.2 vs 174.9 ms, with more memory); and its CPU training step is 1.4-3.2x slower than torchaudio and GRAFX.

**Why tier C:** First-party; the workstation, CUDA, Python and PyTorch versions are stated and the benchmark examples are in the repository, but the Rust toolchain and flags are not given.

## Use it when

- You run IIR/FIR filter cascades over large audio batches on CPU or keep data on the GPU
- You need the same trained filter graph to run allocation-free in real time or on an edge device without Python

## Skip it when

- Training is the bottleneck on CPU: torchaudio and GRAFX steps were 1.4-3.2x faster
- Single-threaded multichannel filtering, where torchfx was faster
- File-to-file filtering, where SoX is as fast and uses less memory

## How it is fast

Cascades are fused per sample and batches go through an AVX2 8x8-transpose path with padded scratch tiles, parallelised over both sections and signals; FIR uses FFT block convolution; on the GPU the whole cascade is one kernel on device-resident data, while torchaudio's lfilter runs the recursion sample by sample.

## What it costs

- Covers cascaded biquads, FIR and delay-line effects, not a general tensor framework
- GPU training path is slower than its own CPU adjoint for single sections

## Problems with the evidence

- First-party benchmark on one workstation
- Multi-thread cells use each library's default thread count
- Approximate methods (FLAMO's frequency sampling) are much faster on GPU but compute a different result

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> With multiple threads, Fluxion is the fastest exact-recurrence system on the three CPU workloads: 1354 Msamples/s against torchfx's 1202 on the 8-channel workload, 109 against SciPy's 92 and torchfx's 63 on the mono 16th-order cascade, and 2603 against 1893 on the 64-signal batch. With one thread, Fluxion is faster on the batch (897 vs. 364) and on the cascade, and torchfx is faster on the 8-chann…
>
> — [arxiv.org/html/2610.24622v1](https://arxiv.org/html/2610.24622v1)

> system cpu batch cpu 8ch cpu mono k8 gpu res. gpu 1-shot fluxion 2603 (897) 1354 (288) 109 (108) 2990 635 torchfx 1893 (364) 1202 (407) 63 (60) 1580 367 torchaudio 64 (20) 106 (32) 9 (8) 1468 373
>
> — [arxiv.org/html/2610.24622v1](https://arxiv.org/html/2610.24622v1)

> scipy sosfilt ∗ 208 216 92 - -
>
> — [arxiv.org/html/2610.24622v1](https://arxiv.org/html/2610.24622v1)

> A 2047-tap FIR over 10 s of audio takes 2.7 ms with Fluxion's FFT-based block convolution, 4.8 ms with SciPy's overlap-add convolution, and 44.5 ms with torchaudio's FFT convolution.
>
> — [arxiv.org/html/2610.24622v1](https://arxiv.org/html/2610.24622v1)

> the two tools take the same time (Fluxion 176.2 ms, SoX 174.9 ms, medians), and SoX uses less memory (3.8 vs. 5.4 MB peak resident set).
>
> — [arxiv.org/html/2610.24622v1](https://arxiv.org/html/2610.24622v1)

> On CPU it is slower than torchaudio and GRAFX in every measured cell (1.4-3.2 × \times ), and faster than torchfx only at T = 16 T{=}16 k with K ≥ 4 K\geq 4 .
>
> — [arxiv.org/html/2610.24622v1](https://arxiv.org/html/2610.24622v1)

> We ran all cells of Tab. II on one consumer workstation, an Intel i9-10900KF (20 threads, 32 GB RAM) with an NVIDIA RTX 3070 (8 GB; driver 580.159, CUDA 12.4) under Linux 6.8. The baselines run on Python 3.10.12 with PyTorch 2.10.0+cu128.
>
> — [arxiv.org/html/2610.24622v1](https://arxiv.org/html/2610.24622v1)

> batches go through an AVX2 8 × \times 8-transpose path with padded scratch tiling to avoid cache conflicts
>
> — [arxiv.org/html/2610.24622v1](https://arxiv.org/html/2610.24622v1)

</details>
