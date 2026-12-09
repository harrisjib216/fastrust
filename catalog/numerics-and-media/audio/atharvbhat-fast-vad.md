# fast-vad (FFT band-energy + logistic-regression voice activity detection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (with Python bindings)` · `MIT OR Apache-2.0` · 🟢 active

> Tiny logistic-regression VAD in Rust; its streaming mode is reported about 2x faster than WebRTC VAD and 129x faster than Silero ONNX, at lower accuracy than Silero on real-world audio.

| | |
|---|---|
| **Beats** | py-webrtcvad (WebRTC VAD) and Silero VAD through ONNX Runtime |
| **Claimed result** | Relative to Silero ONNX: fast_vad offline 721x, streaming 129x, webrtcvad 63x; streaming about 2x faster than WebRTC VAD |
| **Workload** | Voice activity detection over the AVA-Speech and LibriVAD datasets, 16 kHz audio |
| **Metric** | processing speed relative to Silero ONNX; F1, precision and recall |
| **Hardware** | AMD Ryzen 7700X (8 cores, 16 threads) |
| **Last commit** | 2026-03-25 |
| **Platforms** | Any Rust target; Python wheels; 16 kHz and 8 kHz audio |
| **Install** | cargo add fast-vad (Python: pip install fast-vad) |
| **Links** | [repository](https://github.com/AtharvBhat/fast-vad) · [documentation](https://docs.rs/fast-vad) · [benchmark](https://github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b1084cd47d/docs/README.md) |

## Verdict

The benchmark notes report fast-vad's offline mode at 721x and its streaming mode at 129x the speed of Silero ONNX, against 63x for WebRTC VAD, so streaming is about 2x faster than WebRTC VAD. The large offline figure comes from rayon parallelism across all 16 threads of a Ryzen 7700X, the comparison harness for Silero and WebRTC is not in the repository, absolute times are only in a chart, and fast-vad's F1 on real-world AVA-Speech (0.680) is below Silero's (0.738). The streaming-vs-WebRTC result is the fair one, and it is modest.

**Why tier D:** First-party; ratios are given against a chart, with the CPU named but no harness, audio length, thread settings for the baselines or toolchain.

## Use it when

- You need to gate large volumes of audio cheaply and can accept WebRTC-class accuracy
- You want a pure-Rust or pip-installable VAD with tunable precision/recall presets

## Skip it when

- You need the best accuracy on noisy, real-world audio, where Silero had higher F1

## How it is fast

Each 32 ms frame is reduced to 8 log-energy bands by an FFT and scored by a 32-feature logistic regression compiled into the crate, with SIMD via the wide crate; offline mode processes all frames in parallel with rayon, while Silero runs a neural network per frame.

## What it costs

- Lower F1 than Silero on AVA-Speech (0.680 vs 0.738)

## Problems with the evidence

- The 721x offline figure uses all cores; the baselines' thread settings are not stated
- No comparison harness in the repository; numbers are ratios read with a chart
- Presets were tuned on LibriVAD-style read speech

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks were run on a Ryzen 7700X (8 cores, 16 threads). Your results will vary. Since `fast_vad` uses `rayon` for parallelism, the offline path scales with core count.
>
> — [github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b…](https://github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b1084cd47d/docs/README.md)

> - `fast_vad` offline: **721x** faster than Silero ONNX - `fast_vad` streaming: **129x** faster than Silero ONNX - `webrtcvad`: **63x** faster than Silero ONNX
>
> — [github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b…](https://github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b1084cd47d/docs/README.md)

> Even the streaming path is about 2x faster than WebRTC VAD.
>
> — [github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b…](https://github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b1084cd47d/docs/README.md)

> - `silero_vad`: F1 = 0.738, precision = 0.803, recall = 0.712 - `fast_vad`: F1 = 0.680, precision = 0.659, recall = 0.785
>
> — [github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b…](https://github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b1084cd47d/docs/README.md)

> A logistic regression model with weights compiled into the crate scores these features and compares the result to a mode-specific threshold.
>
> — [github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b…](https://github.com/AtharvBhat/fast-vad/blob/870bcb1b8bff52a78f69abc92b7139b1084cd47d/README.md)

</details>
