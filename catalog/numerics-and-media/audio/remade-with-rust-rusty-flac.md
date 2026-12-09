# rusty_flac (pure-Rust FLAC encoder and decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Dependency-free Rust FLAC codec: 17% less CPU than FFmpeg to encode at level 8 and 23% less to decode, with smaller files; mixed against libFLAC.

| | |
|---|---|
| **Beats** | FFmpeg 8.1.2's native flac encoder and decoder; libFLAC 1.5.0 (the flac command-line tool) as the reference implementation |
| **Claimed result** | vs FFmpeg 8.1.2, 180 s of 44.1 kHz stereo music, CPU time: encode level 8 672 ms vs 813 ms (0.83×, 17.3% faster), decode 266 ms vs 344 ms (0.77×, 22.7% faster), 31/31 wins. vs flac 1.5.0, 60 s guitar, whole process, best of 18: encode 44.1 kHz level 8 88.9 ms vs 215.2 ms (2.4x, +1.2% size), level 5 79.4 ms vs 85.9 ms; 96 kHz/24 level 8 256.0 ms vs 1,006.6 ms (3.9x, +4.0% size), level 5 243.3 ms vs 230.2 ms; decode 45.9 vs 54.6 ms and 143.4 vs 144.3 ms |
| **Workload** | Encoding and decoding stereo music clips (44.1 kHz/16-bit and 96 kHz/24-bit) at compression levels 5 and 8, outputs verified lossless in both directions |
| **Metric** | CPU time (paired, 31 ABBA pairs) against FFmpeg; whole-process wall time (best of 18) against flac |
| **Hardware** | One core of an unnamed machine |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Windows, Linux, macOS; no_std + alloc (checked on riscv32 and thumbv7em); runtime-detected AVX2/BMI2 kernels with scalar twins |
| **Install** | cargo add rusty_flac |
| **Links** | [repository](https://github.com/remade-with-rust/rusty_flac) · [documentation](https://docs.rs/rusty_flac) · [benchmark](https://github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67e4bdd7b87f3b8695a/README.md) |

## Verdict

Against FFmpeg's FLAC codec it used 0.83x the CPU time to encode at level 8 and 0.77x to decode, winning all 31 interleaved pairs, with smaller files on 20 of 20 gate clips. Against libFLAC the picture is mixed: level 8 encodes 2.4x-3.9x faster but with 1.2%-4.0% larger files (so not the same search), level 5 is 0.92x-1.06x, and 96 kHz decode is a tie.

**Why tier C:** First-party; a careful method (pinned core, CPU time, ABBA-interleaved, 31 pairs, null arm, outputs verified lossless) and an in-repo bench example, but the machine is not named, the FFmpeg harness lives in another repository, and the FFmpeg numbers are from version 0.2.2.

## Use it when

- You want FLAC encode and decode without C dependencies or the LGPL, including no_std targets
- Pipelines currently using FFmpeg's FLAC codec, where it was faster and smaller

## Skip it when

- You need flac -8's exact compression: rusty_flac's level 8 output was 1.2%-4.0% larger than libFLAC's
- Level 5 encoding against libFLAC, where it was roughly even

## How it is fast

An accumulator bit writer and table CRCs, cached apodization windows, an exact bottom-up Rice partition planner that costs every partition order in one pass, and runtime-detected AVX2/BMI2 kernels for autocorrelation, windowing, Rice coding and LPC residuals, each gated bit-identical against a scalar twin.

## What it costs

- unsafe confined to SIMD kernels, each with a scalar oracle
- Younger than libFLAC, which has decades of deployment

## Problems with the evidence

- The FFmpeg comparison was measured on version 0.2.2; the libFLAC one on 0.3.0
- The machine is not named and was busy during the libFLAC runs (best of 18 quoted)
- Single-vendor project (Mata Network's Remade With Rust)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | **Encode**, `-compression_level 8` | **672 ms** | 813 ms | **0.83× — 31/31 wins, z = 5.57** | | **Decode** (FFmpeg-encoded stream) | **266 ms** | 344 ms | **0.77× — 31/31 wins, z = 5.57** |
>
> — [github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67…](https://github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67e4bdd7b87f3b8695a/README.md)

> Measured against FFmpeg 8.1.2's native `flac` encoder/decoder over a 180 s 44.1 kHz stereo music clip (guitar / piano / vocal corpus):
>
> — [github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67…](https://github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67e4bdd7b87f3b8695a/README.md)

> | Encode CPU (level 8) | 1.00× | **0.83× — 17.3% faster** | | Decode CPU | 1.00× | **0.77× — 22.7% faster** |
>
> — [github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67…](https://github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67e4bdd7b87f3b8695a/README.md)

> **0.3.0 against libFLAC 1.5.0** (`flac`, the C reference), 60 s of stereo guitar at 44.1 kHz/16 and its 96 kHz/24 render. Whole process for both, including file read, write and the STREAMINFO MD5; interleaved, pinned to one core, best of 18 (the host was busy, so medians are not quoted).
>
> — [github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67…](https://github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67e4bdd7b87f3b8695a/README.md)

> | Encode 44.1 kHz/16, level 8 | **88.9 ms** | 215.2 ms | **0.41x (2.4x faster)** | +1.2% | | Encode 44.1 kHz/16, level 5 | **79.4 ms** | 85.9 ms | **0.92x** | **-0.1%** | | Encode 96 kHz/24, level 8 | **256.0 ms** | 1,006.6 ms | **0.25x (3.9x faster)** | +4.0% | | Encode 96 kHz/24, level 5 | 243.3 ms | 230.2 ms | 1.06x | +1.3% | | Decode 44.1 kHz/16 | **45.9 ms** | 54.6 ms | **0.84x** | | | Decode…
>
> — [github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67…](https://github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67e4bdd7b87f3b8695a/README.md)

> both binaries pinned to one core at High priority, measuring **CPU time** not wall (a busy box counts descheduled time against wall), arms **ABBA-alternated**, 31 pairs, reported as a paired win-rate with a z-score.
>
> — [github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67…](https://github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67e4bdd7b87f3b8695a/README.md)

> rusty_flac's files are smaller than FFmpeg's on **20 of 20**   combos
>
> — [github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67…](https://github.com/remade-with-rust/rusty_flac/blob/e7d7ce4050ef16e3e9c6e67e4bdd7b87f3b8695a/README.md)

</details>
