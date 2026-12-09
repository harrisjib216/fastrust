# data-core (Rust/Arrow data loader for LeRobot imitation learning)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Deep learning frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Apache Arrow, FFmpeg) with Python bindings` · `MIT` · 🟢 active

> Rust/Arrow data loader for LeRobot datasets; 3.94x torchcodec in isolation, but its own paper shows no measurable change in end-to-end training time.

| | |
|---|---|
| **Beats** | LeRobot's default video data path: torchcodec decoding with torchvision v2 augmentation in a PyTorch DataLoader (PyAV as the older backend) |
| **Claimed result** | Isolated single-process throughput (samples/s, no-aug / heavy-aug): data-core arrow_uint8 135.5 / 48.1 vs torchcodec 34.4 / 26.3 (3.94x no-aug; 1.83x heavy-aug) and PyAV 19.5 / 16.0. End-to-end ACT training loop: 324 ± 1 s vs torchcodec 326 ± 4 s (-0.6%); data path 1.0-3.5% of per-step training time |
| **Workload** | LeRobot ACT and SmolVLA policy training on aloha_static_coffee (480x640, 4 cameras), a MimicGen coffee set (84x84) and LIBERO-10, varying batch size, resolution, augmentation and data backend; plus isolated single-process decode-and-load throughput. |
| **Metric** | throughput |
| **Hardware** | RTX 4070 Ti Super (16 GB) with 32 CPU cores and 32 GB RAM; L40S server for SmolVLA |
| **OS** | Ubuntu 24.04.3 (kernel 6.17); RHEL 9 on the server |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Linux (relies on fork copy-on-write); needs FFmpeg development libraries |
| **Install** | Build from source with maturin (see GETTING_STARTED.md); a lerobot-train fork adds it as a dataset backend |
| **Links** | [repository](https://github.com/PAIR-data-platform/data-core-rs) · [documentation](https://github.com/PAIR-data-platform/data-core-rs/blob/main/GETTING_STARTED.md) · [benchmark](https://arxiv.org/html/2611.40047v1) |

## Verdict

The isolated numbers are large: 3.94x torchcodec's single-process throughput on a 4-camera 480x640 dataset, 1.83x under heavy augmentation, and about 0.8 µs frame reads against about 800 µs from disk. But the same authors show they vanish in training. The data path is only 1.0-3.5% of each LeRobot training step, and end-to-end wall-clock times are within noise (324 s vs 326 s for torchcodec, -0.6%). Only the unindexed-PyAV configuration was data-bound.

**Why tier C:** First-party; hardware, OS, datasets and scripts are public, and the authors report their own null end-to-end result. Rust toolchain details are not given.

## Use it when

- The data path really is the bottleneck, e.g. unindexed video that forces sequential seeks
- You want one shared decoded copy across workers instead of per-worker caches, or fork-safe decoding

## Skip it when

- Standard LeRobot training where model compute dominates: wall-clock time did not change
- Datasets too large to decode into RAM up front (the pre-decode costs about 50 s per 100 episodes)

## How it is fast

Video is decoded once in the parent process into zero-copy Arrow buffers that forked DataLoader workers share copy-on-write, so a frame read is an O(1) memory lookup; crops, jitter, noise and flips run in one fused Rayon pass over uint8 pixels, with normalisation left to the GPU.

## What it costs

- One-time pre-decode and the memory to hold decoded frames
- Linux-only copy-on-write sharing

## Problems with the evidence

- Isolated speedups are single-process with no DataLoader workers
- End-to-end comparison is three seeds on one configuration
- First-party, though the authors report the null result themselves

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> backend no-aug heavy-aug vs torchcodec (no-aug) arrow_uint8 (ours, / 255 /255 on GPU) 135.5 48.1 3.94 × \times arrow_f32 (ours, / 255 /255 on CPU) - 25.5 - torchcodec (baseline) 34.4 26.3 1.0 × \times PyAV 19.5 16.0 0.57 × \times
>
> — [arxiv.org/html/2611.40047v1](https://arxiv.org/html/2611.40047v1)

> Yet in the active training loop, both advantages vanish: across three seeds, end-to-end wall-clock differences between backends are within run-to-run noise (Table 3 ).
>
> — [arxiv.org/html/2611.40047v1](https://arxiv.org/html/2611.40047v1)

> backend training-loop wall-clock vs torchcodec torchcodec (baseline, 3 seeds) 326 ± 4 326\pm 4 s - CoW raw-pixel (3 seeds) 324 ± 1 324\pm 1 s - 0.6 % -0.6\%
>
> — [arxiv.org/html/2611.40047v1](https://arxiv.org/html/2611.40047v1)

> First, across all reachable configurations on consumer hardware, the data path accounts for a mere 1.0-3.5% of per-step training time; second, substantial data-path optimizations yielding massive isolated micro-benchmark speedups translate to zero measurable wall-clock improvement in full training
>
> — [arxiv.org/html/2611.40047v1](https://arxiv.org/html/2611.40047v1)

> Consumer PC Server node GPU RTX 4070 Ti Super L40S GPU VRAM 16 GB 48 GB CPU cores 32 32 Memory 32 GB 32 GB OS Ubuntu 24.04.3 RHEL9
>
> — [arxiv.org/html/2611.40047v1](https://arxiv.org/html/2611.40047v1)

> Under heavy augmentation the whole pipeline runs 1.83× faster than   torchcodec with torchvision v2 (48.1 vs 26.3 samples/s)
>
> — [github.com/PAIR-data-platform/data-core-rs/blob/14212717e3129ea5137…](https://github.com/PAIR-data-platform/data-core-rs/blob/14212717e3129ea5137aa2c446d2cbdc5ee8ef36/README.md)

> With torchcodec or data-core, > the GPU waits on data for only 1 to 3.5% of each step, so in standard LeRobot > setups end-to-end wall-clock time does not measurably change.
>
> — [github.com/PAIR-data-platform/data-core-rs/blob/14212717e3129ea5137…](https://github.com/PAIR-data-platform/data-core-rs/blob/14212717e3129ea5137aa2c446d2cbdc5ee8ef36/README.md)

</details>
