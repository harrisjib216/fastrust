# wl-screenrec (Wayland screen recorder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Ships with Rust · `Rust` · `Apache-2.0` · 🟢 active

> A wlroots screen recorder that captures via dma-buf and converts and encodes on the GPU, using about 2.5% CPU where wf-recorder used about 75-500% in its author's 4K test.

| | |
|---|---|
| **Beats** | wf-recorder, the common wlroots screen recorder (C++, encoding through FFmpeg), with its default software encoder and with VAAPI hardware encoding |
| **Claimed result** | CPU usage while recording: wf-recorder ~500%, wf-recorder -c h264_vaapi ~75%, wl-screenrec ~2.5%; GPU 3D increase +44%, +88% and +91%; GPU video increase 0%, +23% and +30% |
| **Workload** | Recording a 4K 60 Hz Wayland output while vkcube animates on screen (so every frame changes), comparing wf-recorder with software encoding, wf-recorder with VAAPI h264 encoding, and wl-screenrec |
| **Metric** | process CPU usage and change in GPU 3D and video-engine utilisation |
| **Hardware** | Intel Core i9-11900H with its integrated GPU; 4K 60 Hz display |
| **OS** | Linux (wlroots Wayland compositor) |
| **Measured** | 2023-10 |
| **Last commit** | 2026-09-26 |
| **Platforms** | Linux Wayland compositors with wlr-screencopy or ext-image-copy-capture plus linux-dmabuf; VAAPI encode support (Intel iGPUs, Radeon) |
| **Install** | cargo install wl-screenrec (or your distribution's package) |
| **Links** | [repository](https://github.com/russelltg/wl-screenrec) · [documentation](https://docs.rs/crate/wl-screenrec/latest) · [benchmark](https://github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c65851687435f6a24be1/README.md) |

## Verdict

Recording a 4K 60 Hz display with vkcube animating, the author saw about 2.5% CPU for wl-screenrec against about 500% for wf-recorder's default software encoding and about 75% for wf-recorder with VAAPI encoding, with visible stutter in vkcube under either wf-recorder setup and none under wl-screenrec. GPU 3D load was slightly higher (+91% vs +88%). The gap comes from keeping frames on the GPU (dma-buf capture, GPU colour conversion and encoding) rather than from Rust itself, and the author calls the test relatively unscientific.

**Why tier D:** First-party, approximate readings ('~') from a single setup the author labels relatively unscientific, with no method for sampling CPU or GPU load and no tool versions; the table dates from the 0.1.0 README (October 2023).

## Use it when

- Recording high-resolution Wayland screens on Intel or AMD GPUs where CPU time or stutter matters
- Screen capture alongside CPU-heavy work such as games or builds

## Skip it when

- Your GPU or driver lacks VAAPI encoding, or your compositor lacks the required protocols
- You need software encoding for quality or codec reasons; the CPU advantage disappears
- Radeon with a rotated (transformed) monitor, which Mesa VAAPI does not support

## How it is fast

Frames are captured as dma-bufs and stay in GPU memory: pixel-format conversion and encoding run on the GPU through FFmpeg's VAAPI path, so raw video never crosses to the CPU. In the author's test wf-recorder still used about 75% CPU with VAAPI encoding, consistent with frames passing through system memory before the encoder.

## What it costs

- Hardware encoding only by default; quality and codec options follow the GPU encoder
- Requires specific Wayland protocols and a VAAPI driver

## Problems with the evidence

- Author describes the benchmark as relatively unscientific; values are approximate and from one machine
- The numbers date from the 0.1.0 README (2023) and have not been re-measured since
- GPU load is slightly higher than wf-recorder's VAAPI mode

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Uses dma-buf transfers to get surface, and uses the GPU to do both the pixel format conversion and the encoding, meaning the raw video data never touches the CPU
>
> — [github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c6585168…](https://github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c65851687435f6a24be1/README.md)

> (relatively unscientific) benchmark setup: - 4kp60 display - i9-11900H CPU/GPU
>
> — [github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c6585168…](https://github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c65851687435f6a24be1/README.md)

> | `wf-recorder`                                 | ~500%     | +44%     | 0%          |
>
> — [github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c6585168…](https://github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c65851687435f6a24be1/README.md)

> | `wf-recorder -c h264_vaapi -d /dev/dri/card0` | ~75%      | +88%     | +23%        |
>
> — [github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c6585168…](https://github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c65851687435f6a24be1/README.md)

> | `wl-screenrec`                                | ~2.5%     | +91%     | +30%        |
>
> — [github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c6585168…](https://github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c65851687435f6a24be1/README.md)

> Additionally, with either `wf-recorder` setup there is visible stuttering in the `vkcube` window. `wl-screenrec` does not seem to stutter at all.
>
> — [github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c6585168…](https://github.com/russelltg/wl-screenrec/blob/32f7810f3ef7543f4460c65851687435f6a24be1/README.md)

> (relatively unscientific) benchmark setup:
>
> — [docs.rs/crate/wl-screenrec/0.1.0/source/README.md](https://docs.rs/crate/wl-screenrec/0.1.0/source/README.md)

</details>
