# video_reader-rs (Rust/ffmpeg-next video decoding for Python, against OpenCV and decord)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Python bindings via PyO3, FFmpeg through ffmpeg-next)` · `MIT OR GPL-2.0 OR GPL-3.0` · 🟢 active

> Decord-style video loader for ML written in Rust over FFmpeg: 6-10x faster than OpenCV for full decodes on its author's laptop, with the decord comparison run on a different machine.

| | |
|---|---|
| **Beats** | OpenCV's VideoCapture and decord's VideoReader, both FFmpeg-based Python decoders commonly used to load video for ML training |
| **Claimed result** | Video (2004, 1472, 1472, 3), i7-9750H laptop, OpenCV / decord* / vr.decode / vr.decode_fast: f 1.0 65s / 18s / 9.3s / 6.2s; f 0.5 33.96s / 14.6s / 5.5s / 4.2s; f 0.25 7.16s / 14.03s / 4.2s / 3.8s; f 0.25 + resize 512 6.5s / 13.3s / 3.92s / 3.5s; f 0.25 grayscale 20.2s / 25.7s / 6.6s. Against OpenCV about 7x (decode) to 10x (decode_fast) at f 1.0 and 1.7-1.9x at f 0.25 (derived from page data); decord was timed on a different machine |
| **Workload** | Decoding a whole 2004-frame 1472x1472 video into a NumPy array, optionally keeping a fraction of frames (compression factor), resizing the shorter side or converting to grayscale |
| **Metric** | Wall time in seconds for one full decode |
| **Hardware** | Laptop, Intel i7-9750H (12 threads) @ 2.60GHz, 15 GB RAM (decord on an unnamed larger machine) |
| **OS** | Ubuntu 22.04 |
| **Toolchain** | ffmpeg-next 9 bindings; FFmpeg, OpenCV, decord and Rust versions not stated |
| **Last commit** | 2026-11-02 |
| **Platforms** | Python 3.9+; Linux, with FFmpeg development libraries for source builds |
| **Install** | pip install video-reader-rs |
| **Links** | [repository](https://github.com/gcanat/video_reader-rs) · [benchmark](https://github.com/gcanat/video_reader-rs/blob/76be8d97f01f4ed2965a5265c85e0130809a857c/README.md) |

## Verdict

Against OpenCV on the same laptop the gain is real but depends on the option: 65 s vs 9.3 s (6.2 s for decode_fast) at full frame rate, shrinking to 7.16 s vs 4.2 s when keeping a quarter of the frames. The decord column cannot be compared at all, because the README says decord was run on a different machine with more RAM and cores after it crashed on the laptop; the measured win over decord is its lower memory use rather than a timed speedup. Single run on one video, library versions not stated.

**Why tier C:** First-party README with CPU, RAM, OS and video shape, but no versions for FFmpeg, OpenCV or decord, no script for the decode table (only a get_batch script against decord), and the decord numbers come from another machine.

## Use it when

- ML data loading from videos where decord crashes or exhausts memory on long or large clips
- Replacing an OpenCV VideoCapture loop that reads every frame into Python

## Skip it when

- You need decord's other features or PyAV's fine-grained stream control: only decode and get_batch-style access are implemented
- 4K video, which the README says is outside the intended use case

## How it is fast

Decodes with FFmpeg's multithreaded decoder through ffmpeg-next and writes frames straight into one preallocated NumPy array, skipping frames dropped by the compression factor and resizing or converting colour inside FFmpeg's scaler; get_batch seeks to keyframes and decodes only the frames needed instead of allocating the whole video as decord does.

## What it costs

- Depends on FFmpeg libraries, whose GPL-licensed components affect distribution (hence the MIT or GPL licence choice)

## Problems with the evidence

- decord was timed on a different, larger machine, so the decord column is not a like-for-like comparison
- One video, one run per cell, no library versions
- Both sides use FFmpeg; the gain comes from how frames are pulled and copied, not a faster codec

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Decoding a video with shape (2004, 1472, 1472, 3). Tested on a laptop (12 cores Intel i7-9750H CPU @ 2.60GHz), 15Gb of RAM with Ubuntu 22.04.
>
> — [github.com/gcanat/video_reader-rs/blob/76be8d97f01f4ed2965a5265c85e…](https://github.com/gcanat/video_reader-rs/blob/76be8d97f01f4ed2965a5265c85e0130809a857c/README.md)

> | Options | OpenCV | decord* | vr.decode | vr.decode_fast | |:---:|:---:|:---:|:---:|:---:| | f 1.0 | 65s | 18s | 9.3s | **6.2s** |  | f 0.5 | 33.96s | 14.6s | 5.5s | **4.2s** |  |f 0.25 | 7.16s | 14.03s | 4.2s | **3.8s** | |f 0.25, r 512| 6.5s | 13.3s | 3.92s | **3.5s** | | f 0.25, g | 20.2s | 25.7s | **6.6s** | N/A |
>
> — [github.com/gcanat/video_reader-rs/blob/76be8d97f01f4ed2965a5265c85e…](https://github.com/gcanat/video_reader-rs/blob/76be8d97f01f4ed2965a5265c85e0130809a857c/README.md)

> \* decord was tested on a machine with more RAM and CPU cores because it was crashing on the laptop with only 15Gb. See below.
>
> — [github.com/gcanat/video_reader-rs/blob/76be8d97f01f4ed2965a5265c85e…](https://github.com/gcanat/video_reader-rs/blob/76be8d97f01f4ed2965a5265c85e0130809a857c/README.md)

> Benchmark indicates that `video_reader-rs` is performing equally or better than `decord`, while using less memory.
>
> — [github.com/gcanat/video_reader-rs/blob/76be8d97f01f4ed2965a5265c85e…](https://github.com/gcanat/video_reader-rs/blob/76be8d97f01f4ed2965a5265c85e0130809a857c/README.md)

</details>
