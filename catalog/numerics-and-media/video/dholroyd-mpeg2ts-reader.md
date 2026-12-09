# mpeg2ts-reader (zero-copy MPEG Transport Stream demultiplexer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Zero-copy MPEG-TS demultiplexer; its 2018 chart shows 10.4 GB/s vs FFmpeg's 1.5 GB/s, but its side only read PES timestamps while FFmpeg assembled every packet.

| | |
|---|---|
| **Beats** | FFmpeg's libavformat MPEG-TS demuxer through ffmpeg-sys 3.4.1 (av_read_frame), as set up in the 2018 shootout; the mpeg2ts crate 0.1.1 is also shown |
| **Claimed result** | Parsing throughput (GB/s, chart labels): mpeg2ts-reader 10.4, ffmpeg-sys 1.5, mpeg2ts 0.6. Ratios: 6.9x vs FFmpeg, 17x vs mpeg2ts (derived from page data) |
| **Workload** | Checking that video DTS/PTS values increase monotonically over the first 200,000 188-byte packets (about 37.6 MB) of a Big Buck Bunny 1080p H.264 transport stream held in memory, on one core |
| **Metric** | throughput (GB/s) |
| **Toolchain** | Criterion 0.2 (rustc version not stated) |
| **Measured** | 2018-10-07 |
| **Last commit** | 2026-05-01 |
| **Platforms** | Any Rust target |
| **Install** | cargo add mpeg2ts-reader |
| **Links** | [repository](https://github.com/dholroyd/mpeg2ts-reader) · [documentation](https://docs.rs/mpeg2ts-reader) · [benchmark](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/README.md) |

## Verdict

The README chart shows 10.4 GB/s for mpeg2ts-reader against 1.5 GB/s for FFmpeg and 0.6 GB/s for the mpeg2ts crate, about 6.9x and 17x (derived from page data), but the two sides do different work: the mpeg2ts-reader harness reads only each PES header's timestamps and discards payload, while FFmpeg's av_read_frame reassembles every PES packet into an AVPacket. The chart was made in October 2018 and has not been regenerated, although the harness has since been ported to newer FFmpeg bindings and Criterion.

**Why tier C:** First-party; the shootout code is public, but the chart has no hardware, OS or toolchain attached, is from 2018, and its numbers appear only as bar labels in an SVG.

## Use it when

- Inspecting or monitoring transport streams in Rust (timestamps, PSI tables, continuity, SCTE-35 with the companion crate) without decoding
- You want to process elementary-stream payload in place without per-packet allocation

## Skip it when

- You need demuxing plus decoding, seeking or container conversion: FFmpeg does all of it
- You need m2ts 192-byte packets, multi-section tables or recovery after loss of sync, which the README lists as unsupported

## How it is fast

A state machine over borrowed 188-byte packets: it dispatches by PID to filters you implement, parses PAT/PMT and PES headers in place and hands payload to your code as slices of the input, so nothing is copied or allocated per packet. A consumer that only wants headers, as in the benchmark, never touches payload bytes; FFmpeg's demuxer probes streams and copies each PES packet into an AVPacket.

## What it costs

- A low-level, trait-based API marked unstable: you implement filters and PES handlers yourself
- Covers core Transport Stream syntax only; many descriptors are not parsed

## Problems with the evidence

- Unequal work: the mpeg2ts-reader harness ignores payload (continue_packet is empty) while the FFmpeg harness reads every packet through av_read_frame, so the 6.9x mostly measures skipped work
- The chart dates from October 2018 with ffmpeg-sys 3.4.1 and was not regenerated when the harness moved to ffmpeg-sys-next 8.1 and Criterion 0.8
- No hardware or OS is given for the chart

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> Zero-copy access to payload data within an MPEG Transport Stream.
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df0…](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/README.md)

> Comparing this crate to a couple of others which you might use to read a Transport Stream -- [mpeg2ts](https://crates.io/crates/mpeg2ts) and [ffmpg-sys](https://crates.io/crates/ffmpeg-sys):
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df0…](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/README.md)

> * the data is already in memory (no network/disk access)  * test dataset is larger than CPU cache  * processing is happening on a single core (no multiprocessing of the stream).
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df0…](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/README.md)

> - [ ] m2ts 192-byte packets (would be nice if an external crate could support, at least)   - [ ] recovery after loss of synchronisation
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df0…](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/README.md)

> <!-- Parsing throughput -->
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df0…](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/shootout/report.svg)

> <!-- Gigabytes per second -->
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df0…](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/shootout/report.svg)

> <!-- 1.5 -->
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df0…](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/shootout/report.svg)

> <!-- 0.6 -->
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df0…](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/shootout/report.svg)

> <!-- 10.4 -->
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df0…](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/shootout/report.svg)

> bench_names = ["crate:ffmpeg-sys", "crate:mpeg2ts", "crate:mpeg2ts-reader"]
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf2…](https://github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf20e43251a0996b/shootout/report.py)

> '%.1f' % width,
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf2…](https://github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf20e43251a0996b/shootout/report.py)

> let mut f = File::open("../big_buck_bunny_1080p_24fps_h264.ts").expect("file not found");
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf2…](https://github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf20e43251a0996b/shootout/benches/bench.rs)

> let size = l.min(188*200_000);
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf2…](https://github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf20e43251a0996b/shootout/benches/bench.rs)

> while av_read_frame(ctx, &mut pk) >= 0 {
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf2…](https://github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf20e43251a0996b/shootout/src/ffmpeg_timestamps.rs)

> fn continue_packet(&mut self, _data: &[u8]) { }
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf2…](https://github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf20e43251a0996b/shootout/src/mpeg2ts_reader_timestamps.rs)

> ffmpeg-sys = "3.4.1"
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf2…](https://github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf20e43251a0996b/shootout/Cargo.toml)

> criterion = "0.2"
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf2…](https://github.com/dholroyd/mpeg2ts-reader/blob/e1d296e82778204e9abc4c44cf20e43251a0996b/shootout/Cargo.toml)

> ffmpeg-sys-next = { version = "8.1.0", default-features = false, features = ["avcodec", "avformat"] }
>
> — [github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df0…](https://github.com/dholroyd/mpeg2ts-reader/blob/e9f5f5a83621b71675fae1b3df09e4c6ae5a12fd/shootout/Cargo.toml)

</details>
