# Video codecs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** dav1d/libaom (C) through bindings, or FFmpeg.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**shepherd (distributed ffmpeg chunk encoder)**](martindisch-shepherd.md) | Splits a video into chunks and encodes them on several SSH hosts with ffmpeg; 1.77x faster with four machines and 2.42x with six than the fastest one alone. | C | ✅ Holds up |
| [**vapoursynth-fftspectrum-rs (FFT spectrum VapourSynth plugin)**](sgt0-vapoursynth-fftspectrum-rs.md) | Drop-in FFT-spectrum VapourSynth filter on rustfft; 2.29x faster than the fftspectrum plugin on 1080p frames, at about 4x the CPU time. | C | ✅ Holds up |
| [**wl-screenrec (Wayland screen recorder)**](russelltg-wl-screenrec.md) | A wlroots screen recorder that captures via dma-buf and converts and encodes on the GPU, using about 2.5% CPU where wf-recorder used about 75-500% in its author's 4K test. | D | ✅ Holds up |
| [**avtensor (FFmpeg media decoding into PyTorch tensors)**](runwayml-avtensor.md) | A Rust FFmpeg wrapper that decodes video and audio straight into PyTorch tensors; it ties torchcodec on whole-clip decode and wins 1.75x-5.87x only when resizing at decode time. | A | 🟡 Holds up in part |
| [**rav1d (AV1 decoder, Rust port of dav1d)**](memorysafety-rav1d.md) | Memory-safe Rust port of the dav1d AV1 decoder; it aims for parity with dav1d but runs about 5-9% slower in every published measurement. | A | 🟡 Holds up in part |
| [**rust_h265 (pure-Rust HEVC decoder)**](roticv-rust-h265.md) | Standalone pure-Rust HEVC decoder that by its own benchmarks is 1.5x-1.6x slower than single-threaded FFmpeg on 8-bit video and 1.3x-1.5x faster on 10-bit. | A | 🟡 Holds up in part |
| [**av1oxide (pure-Rust AV1 decoder reimplementing dav1d)**](hakantr-av1oxide.md) | Pure-Rust, libdav1d-ABI-compatible AV1 decoder: 1.2x to 1.4x slower than dav1d overall, faster on one of sixteen workloads. | C | 🟡 Holds up in part |
| [**fframes (programmatic video rendering)**](dmtrkovalenko-fframes.md) | Rust framework for rendering video from code; its GPU backend exported a 99,000-circle stress scene about 27-32x faster than Remotion, its CPU backend about 1.6x. | C | 🟡 Holds up in part |
| [**mpeg2ts-reader (zero-copy MPEG Transport Stream demultiplexer)**](dholroyd-mpeg2ts-reader.md) | Zero-copy MPEG-TS demultiplexer; its 2018 chart shows 10.4 GB/s vs FFmpeg's 1.5 GB/s, but its side only read PES timestamps while FFmpeg assembled every packet. | C | 🟡 Holds up in part |
| [**rusty_h265 (pure-Rust HEVC/H.265 decoder)**](remade-with-rust-rusty-h265.md) | Pure-Rust, forbid(unsafe_code) HEVC decoder that is bit-exact on the conformance suite and within 0.80x to 1.37x of FFmpeg's single-thread speed, slower on mainstream content. | C | 🟡 Holds up in part |
| [**video_reader-rs (Rust/ffmpeg-next video decoding for Python, against OpenCV and decord)**](gcanat-video-reader-rs.md) | Decord-style video loader for ML written in Rust over FFmpeg: 6-10x faster than OpenCV for full decodes on its author's laptop, with the decord comparison run on a different machine. | C | 🟡 Holds up in part |
