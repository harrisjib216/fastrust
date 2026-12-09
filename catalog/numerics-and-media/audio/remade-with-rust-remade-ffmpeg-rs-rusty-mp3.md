# rusty_mp3 (pure-Rust MP3 decoder and encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pure-Rust MP3 decoder and encoder, bit-exact with FFmpeg's decoder; about 2x FFmpeg's decode speed and 2x LAME's encode speed on one core.

| | |
|---|---|
| **Beats** | FFmpeg 8.0.1's native mp3float decoder (single thread) for decoding, and LAME through FFmpeg's libmp3lame for encoding |
| **Claimed result** | Decode 60-minute 192 kbps stream to f32, median of 20 rounds: rusty_mp3 1.2.4 3.17 s (~1,140× real time) vs FFmpeg mp3float 7.21 s (~500× real time); 2.0× faster by best run, or 1.7× after subtracting the 0.6 s FFmpeg spends demuxing. Encode 10-minute track at 192 kbps CBR: 3.95 s (~155× real time) vs LAME 7.69 s (~80× real time), about 2× faster. PEAQ mean ODG gap to LAME: +0.304 at 96 kbps, +0.084 at 192 kbps |
| **Workload** | Decode a 60-minute LAME 192 kbps CBR stream of real 44.1 kHz stereo music to interleaved f32, and encode a 10-minute track to 192 kbps CBR, one core each |
| **Metric** | wall time of codec work (median of 20 rounds) |
| **Hardware** | Intel Core i7-14650HX, one pinned core |
| **OS** | Linux (WSL2) |
| **Toolchain** | rustc 1.95.0 (rust-toolchain.toml); build flags not stated |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Every Rust target; AVX on x86-64 and NEON on AArch64, with bit-identical WebAssembly output |
| **Install** | cargo add rusty_mp3 |
| **Links** | [repository](https://github.com/Remade-With-Rust/remade_ffmpeg_rs) · [documentation](https://docs.rs/rusty_mp3) · [benchmark](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md) |

## Verdict

Over 20 rotating, core-pinned rounds, rusty_mp3 1.2.4 decoded a 60-minute stream in 3.17 s against FFmpeg's 7.21 s (2.3x by median; the README states 2.0x by best run and 1.7x after removing FFmpeg's 0.6 s of demuxing) and encoded a 10-minute track in 3.95 s against LAME's 7.69 s (1.9x). Output is bit-exact with FFmpeg's decoder, while LAME still scores higher on PEAQ at every bitrate tested except 160 kbps on one clip (derived from page data).

**Why tier C:** First-party measurements with the CPU, OS, FFmpeg version and method stated, but the timing harness is not published and the measurement build's flags are not given; the repository pins rustc 1.95.0.

## Use it when

- You decode or encode MP3 in a Rust program and want no C dependencies
- Batch transcoding where per-core throughput matters

## Skip it when

- You need the best perceptual quality at low bitrates; LAME still scores higher on PEAQ
- You already go through FFmpeg for many formats and MP3 is a small share of the work

## How it is fast

Hot kernels (polyphase synthesis, IMDCT, quantization search) have explicit AVX and NEON versions, each paired with a scalar reference that produces identical output, and the decoder follows FFmpeg's float pipeline without its demuxer and framework overhead.

## What it costs

- Encoder quality trails LAME by up to about 0.3 ODG at 96 kbps

## Problems with the evidence

- First-party numbers measured under WSL2 on a laptop CPU; no harness is published
- The FFmpeg time includes about 0.6 s of demuxing that the README subtracts for its 1.7x figure

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Measured on Linux (WSL2) on one core of an Intel Core i7-14650HX, against FFmpeg 8.0.1. All arms are pinned to the same core, run in rotating order for 20 rounds, and report the time of their own codec work; the table gives medians.
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> **Decode** (a 60-minute LAME 192 kbps CBR stream, output as interleaved f32):
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> **Encode** (a 10-minute track at 192 kbps CBR):
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> | Clip | 96 kbps | 128 kbps | 160 kbps | 192 kbps |
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> | rusty_mp3 1.2.4 | 3.17 s | ~1,140× real time |
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> | FFmpeg `mp3float`, `-threads 1`, `-c:a pcm_f32le` | 7.21 s | ~500× real time |
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> It is 2.0× faster than FFmpeg by best run, or 1.7× after subtracting the 0.6 s FFmpeg spends only demuxing the file (measured with `-c:a copy`).
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> | rusty_mp3 1.2.4 | 3.95 s | ~155× real time |
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> | LAME (FFmpeg `libmp3lame`, default settings) | 7.69 s | ~80× real time |
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> It is about 2× faster than LAME (20 of 20 rounds), though LAME still scores higher on PEAQ: by up to 0.1 ODG at 160 kbps and above, and by more at lower bitrates (see the table above).
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> | **Mean** | **+0.304** | **+0.225** | **+0.091** | **+0.084** |
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/crates/rusty_mp3/README.md)

> channel = "1.95.0"
>
> — [github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f47…](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/blob/72c82849850a78f4794c03a09dbc46a8f67739bc/rust-toolchain.toml)

</details>
