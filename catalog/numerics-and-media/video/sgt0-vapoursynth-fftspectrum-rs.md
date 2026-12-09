# vapoursynth-fftspectrum-rs (FFT spectrum VapourSynth plugin)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Drop-in FFT-spectrum VapourSynth filter on rustfft; 2.29x faster than the fftspectrum plugin on 1080p frames, at about 4x the CPU time.

| | |
|---|---|
| **Beats** | The fftspectrum VapourSynth plugin (fftspectrum.FFTSpectrum, C++ with FFTW), plus a NumPy/OpenCV ModifyFrame script |
| **Claimed result** | vspipe --end 1999 on a 1080p clip: fftspectrum 31.878 s ± 0.853 s (62.74 fps), NumPy ModifyFrame 62.379 s (32.06 fps), fftspectrum_rs 13.909 s ± 0.146 s (143.79 fps); fftspectrum_rs 2.29 ± 0.07 times faster than fftspectrum and 4.48 ± 0.14 times faster than NumPy. User CPU time 178.334 s vs 44.497 s for fftspectrum. |
| **Workload** | Computing the log-magnitude FFT spectrum of the luma plane for 2,000 frames of a 1080p clip decoded with BestSource, output discarded by vspipe |
| **Metric** | wall time (s, mean of 10) and frames per second |
| **Hardware** | Not stated; the script sets core.set_affinity(range(0, 32, 2), 22000) |
| **Toolchain** | Rust 1.91.0-nightly; hyperfine --warmup 1 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Windows, Linux, macOS (VapourSynth plugin binaries) |
| **Install** | vsrepo install fftspectrum_rs |
| **Links** | [repository](https://github.com/sgt0/vapoursynth-fftspectrum-rs) · [documentation](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md) · [benchmark](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md) |

## Verdict

In a hyperfine run over 2,000 1080p frames (--end 1999) through vspipe, fftspectrum_rs averaged 13.909 s against 31.878 s for fftspectrum (2.29x) and 62.379 s for a NumPy/OpenCV ModifyFrame script (4.48x), 143.79 fps vs 62.74 fps. The wall-clock win comes with much more CPU: user time was 178.334 s against 44.497 s for fftspectrum, so it uses about 4x the CPU time to finish 2.3x sooner (derived from page data).

**Why tier C:** First-party; the full test script and hyperfine output (10 runs, warmup) are in the README, but the clip is private and the CPU and VapourSynth versions are not stated (the script pins 16 of 32 logical CPUs).

## Use it when

- You render FFT spectrum previews of video in VapourSynth (for example to inspect resizing or ringing) and have idle cores

## Skip it when

- CPU time rather than latency is the constraint, for example when many encodes run in parallel

## How it is fast

The README credits fewer allocations, copies and transposes per frame; the measured user time (178 s against 44 s for 31.9 s and 13.9 s of wall time) also shows it keeps far more cores busy than the fftspectrum plugin.

## What it costs

- Requires 32-bit float input and processes only the first plane

## Problems with the evidence

- The C++ plugin was fed 8-bit input and fftspectrum_rs 32-bit float input, as each requires
- CPU model and plugin versions not stated; private clip
- Higher total CPU time than the baseline

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> On 1080p clips, this plugin is about 2.2 times faster than `fftspectrum.FFTSpectrum()`. This is mostly accomplished by minimizing the number of allocations, copies, and transposes done.
>
> — [github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4…](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md)

> core.set_affinity(range(0, 32, 2), 22000)
>
> — [github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4…](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md)

> Benchmark 1: vspipe test.py --end 1999 -o 0 .   Time (mean ± σ):     31.878 s ±  0.853 s    [User: 44.497 s, System: 1.592 s]
>
> — [github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4…](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md)

> Benchmark 2: vspipe test.py --end 1999 -o 1 .   Time (mean ± σ):     62.379 s ±  1.839 s
>
> — [github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4…](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md)

> Benchmark 3: vspipe test.py --end 1999 -o 2 .   Time (mean ± σ):     13.909 s ±  0.146 s    [User: 178.334 s, System: 18.904 s]
>
> — [github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4…](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md)

> 2.29 ± 0.07 times faster than vspipe test.py --end 1999 -o 0 .     4.48 ± 0.14 times faster than vspipe test.py --end 1999 -o 1 .
>
> — [github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4…](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md)

> | fftspectrum       | 62.74 ± 1.68  | 59.38 … 65.21   | | numpy ModifyFrame | 32.06 ± 0.95  | 30.77 … 33.70   | | fftspectrum_rs    | 143.79 ± 1.51 | 141.18 … 146.32 |
>
> — [github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4…](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md)

> Rust v1.91.0-nightly and cargo may be used to build the project.
>
> — [github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4…](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md)

> set_output(src_8.fftspectrum.FFTSpectrum(), "fftspectrum")
>
> — [github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4…](https://github.com/sgt0/vapoursynth-fftspectrum-rs/blob/d9b26b2e64f2a5ba2d4dbe8a4fc3280bc24d1e24/README.md)

</details>
