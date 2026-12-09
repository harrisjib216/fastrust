# shepherd (distributed ffmpeg chunk encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Splits a video into chunks and encodes them on several SSH hosts with ffmpeg; 1.77x faster with four machines and 2.42x with six than the fastest one alone.

| | |
|---|---|
| **Beats** | ffmpeg (libx264, CRF 26, veryslow) encoding the whole video on the author's fastest single machine |
| **Claimed result** | Full video: desktop alone 9356 s; 4 machines 5283 s = 1.77x speedup (theoretical 2.2x); 6 machines 3865 s = 2.42x speedup; short clip on 4 machines 1.32x |
| **Workload** | H.264 encode (libx264, CRF 26, veryslow preset) of a long video split into chunks across 4 and then 6 LAN machines |
| **Metric** | Wall-clock seconds and speedup over the fastest single machine |
| **Hardware** | Author's desktop plus older desktops and a laptop (models not stated) |
| **Last commit** | 2022-09-25 |
| **Platforms** | Unix hosts reachable over SSH with ffmpeg installed |
| **Install** | cargo install shepherd |
| **Links** | [repository](https://github.com/martindisch/shepherd) · [documentation](https://docs.rs/shepherd) · [benchmark](https://github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0bfa144ec879/README.md) |

## Verdict

The author measured the full video at 9356 s on the desktop alone and 5283 s spread over four machines with about 2.2x the desktop's encoding power, a 1.77x speedup and about 80% efficiency; six machines (3.29x the power) took 3865 s, a 2.42x speedup. The README frames this as more hardware rather than faster code, reports the weaker 1.32x on a short clip, and its per-host chunk counts match the measured power levels. The numbers are what a work-stealing chunk scheduler should deliver.

**Why tier C:** First-party write-up with full timings and method; the machines, ffmpeg version and network are not described.

## Use it when

- Long encodes with slow presets or codecs and several idle machines on a fast LAN

## Skip it when

- Short clips: splitting and transfer overhead dominated (1.32x on four machines)
- You have one machine: x264 already uses all its cores

## How it is fast

It cuts the video into fixed-length chunks, copies them to every host over SSH and lets each host pull the next chunk when it finishes one (work stealing), so slow machines never hold up the end. Audio is encoded once locally and the results are concatenated.

## What it costs

- Needs SSH access and ffmpeg on every host
- Splitting rewrites the full input to disk first

## Problems with the evidence

- Speedup comes from extra machines, not from faster encoding
- Machines, ffmpeg version and network not described; single runs
- Chunk boundaries can change rate control compared with a single-pass encode

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | desktop | 9356          | 1.00  |
>
> — [github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0b…](https://github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0bfa144ec879/README.md)

> how much of the theoretical, but unreachable 2.2x speedup we can get.
>
> — [github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0b…](https://github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0bfa144ec879/README.md)

> Encoding the video in parallel took 5283 seconds, so 56.5% of the time using my fastest computer, or a 1.77x speedup.
>
> — [github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0b…](https://github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0bfa144ec879/README.md)

> very fast, but had a somewhat disappointing speedup of only 1.32x.
>
> — [github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0b…](https://github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0bfa144ec879/README.md)

> Encoding the video on these 6 machines in parallel took 3865 seconds, so 41.3% of the time using my fastest computer, or a 2.42x speedup.
>
> — [github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0b…](https://github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0bfa144ec879/README.md)

> | **total** | -            | **3.29** |
>
> — [github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0b…](https://github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0bfa144ec879/README.md)

> By default it encodes in H.264 with a CRF value of 26 and the `veryslow` preset.
>
> — [github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0b…](https://github.com/martindisch/shepherd/blob/6ec1fa2416ad4770da4775dbdaba0bfa144ec879/README.md)

</details>
