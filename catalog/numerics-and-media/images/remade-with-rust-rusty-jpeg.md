# rusty_jpeg (pure-Rust JPEG decoder and encoder, decode path)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `(MIT OR Apache-2.0) AND IJG` · 🟢 active

> Pure-Rust JPEG codec forked from jpeg-decoder and jpeg-encoder whose decoder measured 1.2x to 1.6x faster than zune-jpeg on every layout in the authors' interleaved runs.

| | |
|---|---|
| **Beats** | zune-jpeg 0.5.15 (the JPEG decoder the image crate uses), single-threaded decode to RGB |
| **Claimed result** | Decode speed vs zune-jpeg 0.5.15 at 3840x2400 (first run, head 6fdb490): baseline 4:2:0 1.21x, 4:2:2 1.19x, 4:4:4 1.17x, progressive 4:2:0 1.41x, progressive 4:4:4 1.42x, greyscale 1.17x, 1024x640 4:2:0 1.22x. Re-measured with the exact kernels shipped in 0.5.0: 1.28x, 1.19x, 1.19x, 1.53x, 1.64x, 1.50x (greyscale, flattered) and 1.19x. Encode against FFmpeg 8.1.2 at 0.3.0: 0.96x (slightly slower) |
| **Workload** | Decode-only loops over in-memory JPEG photos (libjpeg/Pillow or cjpeg quality 90), 3840x2400 unless noted, baseline and progressive, 4:2:0/4:2:2/4:4:4 and greyscale |
| **Metric** | Speed ratio (median of per-round ratios of minimum per-decode time); higher is faster |
| **Toolchain** | One pinned core, RAYON_NUM_THREADS=1, under the rusty_alloc allocator (rustc version not stated) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any Rust target; AVX2/SSE4.1 and NEON kernels; no_std + alloc (ESP32); MSRV 1.87 |
| **Install** | cargo add rusty_jpeg |
| **Links** | [repository](https://github.com/remade-with-rust/rusty_jpeg) · [documentation](https://docs.rs/rusty_jpeg) · [benchmark](https://github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e452ae50e997447885c2/README.md) |

## Verdict

Two first-party ABBA-interleaved runs with null arms both put the decoder ahead of zune-jpeg 0.5.15 on all eight layouts: 1.17x to 1.42x in the first run and 1.19x to 1.64x after the 0.5.0 change to bit-exact x86 kernels. The README itself flags that the greyscale row flatters it (zune-jpeg expands grey to RGB), and the measurement program is not in the repository.

**Why tier C:** First-party README tables with a careful method (pinned core, alternated rounds, null arm, median of per-round ratios), but the comparison program, CPU and OS are not published; the first table's independent downstream verification is a GitHub comment we could not read.

## Use it when

- You decode many large JPEGs in Rust, especially progressive ones, where the reported gap over zune-jpeg is widest
- You need identical decoded pixels on every CPU or a no_std decoder for a microcontroller

## Skip it when

- You need lossless arithmetic-coded (SOF11) JPEGs, which it refuses
- Encode speed is what matters: at 0.3.0 its encoder was at parity with, slightly slower than, FFmpeg

## How it is fast

A series of byte-identical changes to the vendored jpeg-decoder rewrote the hot paths, chiefly the progressive decoder, with AVX2/SSE4.1 and NEON IDCT and colour-conversion kernels; output planes are recycled between frames and rayon threading is off by default because fork-join measured slower than single-thread decoding.

## What it costs

- A young fork with a single vendor; the upstream jpeg-decoder and zune-jpeg have wider use
- 12-bit and arithmetic-coded files decode through scalar code

## Problems with the evidence

- The 0.5.0 bit-exact x86 kernels made decode 0.5-8% slower than 0.4.15; the first table predates that change
- The greyscale row flatters rusty_jpeg because zune-jpeg expands greyscale to RGB by default
- The second run was on a box shared with an unrelated job, so absolute times are not comparable with the first
- No CPU, OS or rustc version is published, and the comparison program is not in the repository

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | case (3840&times;2400 unless noted) | vs 0.4.9 | vs zune-jpeg 0.5.15 | ms per decode (min) | |---|---:|---:|---:| | baseline 4:2:0 | 1.14&times; | 1.21&times; | 17.8 | | baseline 4:2:0, second photo | 1.15&times; | 1.20&times; | 17.6 | | baseline 4:2:2 | 1.17&times; | 1.19&times; | 19.4 | | baseline 4:4:4 | 1.22&times; | 1.17&times; | 25.6 | | progressive 4:2:0 | 1.80&times; | 1.41&times; | 33.2…
>
> — [github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e45…](https://github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e452ae50e997447885c2/README.md)

> *Method:* decode only, at head `6fdb490` of #32; photos written by libjpeg (Pillow, quality 90); one pinned core, `RAYON_NUM_THREADS=1`; an in-process decode loop of at least 400 ms per process, minimum per process; 20 rounds alternated ABBA, ratio = median of the per-round ratios. Every row won 20/20 rounds (sign test z = +4.47); the null arm (0.4.9 against itself) read 0.992&ndash;1.004.
>
> — [github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e45…](https://github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e452ae50e997447885c2/README.md)

> | case (3840&times;2400 unless noted) | exact kernels vs 0.4.15 | exact kernels vs zune-jpeg | |---|---:|---:| | baseline 4:2:0 | 0.96&times; | 1.28&times; | | baseline 4:2:0, second photo | 0.92&times; | 1.25&times; | | baseline 4:2:2 | 0.92&times; | 1.19&times; | | baseline 4:4:4 | 0.97&times; | 1.19&times; | | progressive 4:2:0 | 1.00&times; | 1.53&times; | | progressive 4:4:4 | 0.97&times; | 1…
>
> — [github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e45…](https://github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e452ae50e997447885c2/README.md)

> *Method:* photos written by libjpeg-turbo 3.1.0 `cjpeg`, quality 90; one measurement program built against each library, under rusty_alloc; one pinned core at High priority; minimum per-decode time over in-memory loops of 2.5 s per process; 12 rounds with the arm order rotated; ratio = median of the per-round ratios. A null arm (0.4.15 against itself) in the same run read 0.983&ndash;1.031, so dif…
>
> — [github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e45…](https://github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e452ae50e997447885c2/README.md)

> | **Encode** | parity, but **0.96&times;: slightly slower** | matched output size (ours 3.1% smaller), fixed Huffman tables both sides; N=41, z &minus;3.59 | | **Decode** | parity, median 1.02&times; | byte-identical bitstream, both arms discarding output; N=31, z &minus;0.18, inside noise |
>
> — [github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e45…](https://github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e452ae50e997447885c2/README.md)

> - Decode is 0.5–8% slower than 0.4.15 (still faster than zune-jpeg 0.5.15 on every layout we measured).
>
> — [github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e45…](https://github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e452ae50e997447885c2/CHANGELOG.md)

> | `decode` | [`jpeg-decoder`](https://github.com/image-rs/jpeg-decoder) 0.3.2 | MIT OR Apache-2.0 |
>
> — [github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e45…](https://github.com/remade-with-rust/rusty_jpeg/blob/9844b70188b357ad4075e452ae50e997447885c2/README.md)

</details>
