# earshot (voice activity detection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Tiny integer neural voice activity detector claimed to be ~15% faster than WebRTC's VAD and over 100x faster than Silero and TEN VAD at near-Silero accuracy; competitor timings unpublished.

| | |
|---|---|
| **Beats** | WebRTC's VAD (the classic lightweight detector), and the neural Silero VAD v6 and TEN VAD run through ONNX Runtime |
| **Claimed result** | On Ryzen 7 5800X, single thread with SIMD: RTF of 0.00005 (20,000x real time), 106x faster than Silero VAD, 125x faster than TEN VAD and ~15% faster than WebRTC's VAD. Accuracy (AUROC): AISHELL-4 WebRTC 0.74, Silero v6 0.94, TEN VAD 0.93, Earshot 0.93; VoxConverse 0.65, 0.95, 0.93, 0.94; FPR at 80% recall Earshot 5.8% and 6.6% vs Silero 4.3% and 4.5%. |
| **Workload** | Streaming voice activity detection on 16 ms frames (256 samples) of 16 kHz audio; accuracy on the AISHELL-4 and VoxConverse datasets |
| **Metric** | real-time factor |
| **Hardware** | AMD Ryzen 7 5800X, single thread |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-27 |
| **Platforms** | SSE2, AVX2, AVX-512, NEON and WASM SIMD with runtime detection; no_std and microcontrollers (Cortex-M0); C/C++ and Python bindings |
| **Install** | cargo add earshot |
| **Links** | [repository](https://github.com/pykeio/earshot) · [documentation](https://docs.rs/earshot) · [benchmark](https://github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf0aca/README.md) |

## Verdict

The README gives an RTF of 0.00005 on one Ryzen 7 5800X thread and ratios of 106x over Silero VAD, 125x over TEN VAD and about 15% over WebRTC's VAD, but publishes no timings or setup for those detectors, and the repository's benchmark only times earshot. Against WebRTC, the usual lightweight default, the claimed lead is 15%; the 100x figures compare a 19 KiB network with ONNX models. Its AUROC is close to Silero's (0.93 vs 0.94 and 0.94 vs 0.95) and far above WebRTC's.

**Why tier C:** First-party with a named CPU, but only ratios for the comparators, no published method or code for running Silero, TEN or WebRTC, and no rustc version.

## Use it when

- Streaming VAD in Rust, C or Python where Silero or TEN through ONNX Runtime is too heavy in CPU, binary size or memory
- Embedded and WASM targets that cannot ship ONNX Runtime

## Skip it when

- You need the lowest false-positive rate: Silero v6 had lower FPR at 80% recall on both published datasets
- Audio is not 16 kHz (it must be resampled first)

## How it is fast

A small fixed-point neural network (19 KiB of weights) runs on each 16 ms frame with hand-written SIMD kernels chosen at runtime, so there is no ONNX Runtime, no floating point and about 5 KiB of state per detector.

## What it costs

- Slightly lower accuracy than Silero v6 on the published datasets
- Fixed 16 kHz, 256-sample frames

## Problems with the evidence

- Only ratios are given for Silero, TEN and WebRTC; how they were run (threads, ONNX Runtime version, frame size) is not stated
- The repository's criterion bench times only earshot's single-frame predict
- Numbers were published with version 2.0.0 in 2026-11; no rustc version or flags stated
- WaveKat's multi-backend VAD crate, which wraps these detectors rather than competing with them, timed earshot 1.2.1 (the release before 2.0's new network) on GitHub Actions ubuntu-latest over the 30-file TEN-VAD test set in 2026: RTF 0.0003 against 0.0020 for Silero and 0.0019 for TEN-VAD through ort 2.0.0-rc.12 and 0.0001 for WebRTC's VAD, with F1 0.928 against Silero's 0.938; 2.0 has not been rerun there.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-10</summary>

> On Ryzen 7 5800X with [SIMD](#simd) on a single thread, Earshot achieves an RTF of 0.00005 (**20,000x real time**): **106x faster** than Silero VAD & 125x faster than TEN VAD. It's even ~15% faster than WebRTC's VAD.
>
> — [github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf…](https://github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf0aca/README.md)

> | AISHELL-4   | WebRTC      | 0.74      | - | |             | Silero v6   | 0.94      | 4.3% | |             | TEN VAD     | 0.93      | 6.2% | |             | **Earshot** | 0.93      | 5.8% |
>
> — [github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf…](https://github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf0aca/README.md)

> | VoxConverse | WebRTC      | 0.65      | - | |             | Silero v6   | 0.95      | 4.5% | |             | TEN VAD     | 0.93      | 7.2% | |             | **Earshot** | 0.94      | 6.6% |
>
> — [github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf…](https://github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf0aca/README.md)

> | **Dataset** |   **VAD**   | **AUROC** ↑ | **FPR** ↓ <sub>(80% recall)</sub> |
>
> — [github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf…](https://github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf0aca/README.md)

> In contrast, Silero's model is 2.2 MiB, TEN's is 308 KiB, but both require ONNX Runtime, which adds at least an additional 8 MB to your binary (+ a whole lot more memory).
>
> — [github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf…](https://github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf0aca/README.md)

> c.bench_function("Single frame - f32", |b| {
>
> — [github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf…](https://github.com/pykeio/earshot/blob/159a700cf71d46a10affa383fe4ccd6466cf0aca/benches/vad.rs)

> Performance measured against the [TEN-VAD testset](https://github.com/TEN-framework/ten-vad/tree/main/testset) — 30 audio files from LibriSpeech, GigaSpeech, and DNS Challenge with manual speech/non-speech annotations. Threshold: 0.5.
>
> — [github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c75…](https://github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c754aaac3300/README.md)

> | WebRTC | 0.821 | 0.983 | 0.895 | 480 (30 ms) | 2.0 µs | 0.0001 |
>
> — [github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c75…](https://github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c754aaac3300/README.md)

> | Silero | 0.938 | 0.938 | 0.938 | 512 (32 ms) | 63.1 µs | 0.0020 |
>
> — [github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c75…](https://github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c754aaac3300/README.md)

> | TEN-VAD | 0.942 | 0.915 | 0.928 | 256 (16 ms) | 30.2 µs | 0.0019 |
>
> — [github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c75…](https://github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c754aaac3300/README.md)

> | Earshot | 0.909 | 0.949 | 0.928 | 256 (16 ms) | 5.2 µs | 0.0003 |
>
> — [github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c75…](https://github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c754aaac3300/README.md)

> Measured with `--release` on GitHub Actions `ubuntu-latest` runners.
>
> — [github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c75…](https://github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c754aaac3300/README.md)

> earshot = { version = "1.2.1", optional = true }
>
> — [github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c75…](https://github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c754aaac3300/crates/wavekat-vad/Cargo.toml)

> ort = { version = "2.0.0-rc.12", optional = true, features = ["ndarray"] }
>
> — [github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c75…](https://github.com/wavekat/wavekat-vad/blob/1fc03394f039c6432e5e6345f351c754aaac3300/crates/wavekat-vad/Cargo.toml)

</details>
