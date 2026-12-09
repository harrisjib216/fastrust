# cqt-rs (constant-Q transform)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [FFT and signal processing](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Multi-rate constant-Q transform: 1.7 ms vs librosa's 18.0 ms on a 30 s signal on one core, and ahead of essentia and other Rust CQT crates.

| | |
|---|---|
| **Beats** | librosa 1.0 librosa.cqt (the usual Python CQT), essentia 2.1 NSGConstantQ, and other Rust CQT crates (cicuetea, dasp-rs, qdft, spectrograms) |
| **Claimed result** | One thread, legacy grid 30 s / fingerprint grid 10 s: cqt-rs 0.2 1.7 ms / 3.9 ms vs librosa 1.0 18.0 ms / 28.5 ms, cicuetea 0.1 30.3 ms / 8.7 ms, essentia 2.1 79.6 ms / 28.9 ms; README summary "7–10× faster than librosa", "at least 7× faster than essentia", "at least 2× faster than the nearest Rust crate" |
| **Workload** | Constant-Q transform of a 30 s signal on a 109-bin, 12-per-octave grid and a 10 s signal on a 169-bin, 24-per-octave grid, each library with its default algorithm |
| **Metric** | batch transform time (median over two runs of the harness) |
| **Hardware** | Intel Core i7-13700H, pinned to one performance core |
| **OS** | Linux |
| **Toolchain** | Rust 1.98, release build with --no-default-features (single-threaded); Python 3.12 |
| **Last commit** | 2026-10-23 |
| **Platforms** | Any Rust target; rayon parallelism optional |
| **Install** | cargo add cqt-rs |
| **Links** | [repository](https://github.com/F0rty-Tw0/cqt-rs) · [documentation](https://docs.rs/cqt-rs) · [benchmark](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md) |

## Verdict

On one pinned core the README times a 30 s legacy-grid batch at 1.7 ms against 18.0 ms for librosa and 79.6 ms for essentia, and a 10 s fingerprint-grid batch at 3.9 ms against 28.5 ms and 28.9 ms, which supports "7-10x faster than librosa". The gap is partly flattered: cqt-rs builds its filterbank outside the timed call while librosa builds its filters inside, which the table notes.

**Why tier A:** First-party, but a reproduction script (scripts/compare/run.sh) is public and the README names the CPU, OS, Rust and Python versions and pins the run to one performance core.

## Use it when

- Computing CQT spectrograms for music analysis or audio fingerprinting in Rust
- You need streaming CQT frames with bit-identical batch output

## Skip it when

- You need an invertible NSGT (essentia, cicuetea) rather than a hop-based CQT
- You need GPU CQT (nnAudio, torchaudio), which was not measured

## How it is fast

A multi-rate engine analyses the top octave at full rate, then low-passes and decimates by two per octave so each octave uses a small FFT; sparse kernels and a vectorized polyphase half-band filter keep work low.

## What it costs

- The multi-rate output agrees with the exact single-FFT engine to within 1% of the frame peak, not exactly

## Problems with the evidence

- cqt-rs's filterbank is built outside the timed call while librosa builds its filters inside it; its build costs 0.67 ms (legacy) and 2.0 ms (fingerprint) in the crate's own benchmark on another machine
- First-party comparison; each library runs its default algorithm, so outputs are not identical
- No benchmark date given

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> core it is 7–10× faster than librosa, at least 7× faster than essentia and at least 2× faster than the nearest Rust crate.
>
> — [github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098…](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md)

> The same two grids and signals, timed on one thread of an Intel i7-13700H (Linux, Rust 1.98, Python 3.12), pinned to one performance core.
>
> — [github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098…](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md)

> | **cqt-rs 0.2** | **1.7 ms** | **3.9 ms** | filterbank built outside the timed call; a reused workspace gives the same times |
>
> — [github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098…](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md)

> | librosa 1.0 (`librosa.cqt`) | 18.0 ms | 28.5 ms | builds its filters inside the call, `res_type` default |
>
> — [github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098…](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md)

> | cicuetea 0.1 (`NsgfCqtSparse`) | 30.3 ms | 8.7 ms |
>
> — [github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098…](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md)

> | essentia 2.1 (`NSGConstantQ`) | 79.6 ms | 28.9 ms |
>
> — [github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098…](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md)

> cqt-rs times are the single-threaded build (`--no-default-features`)
>
> — [github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098…](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md)

> Measured with `cargo bench` on a 4-core container (Rust 1.98).
>
> — [github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098…](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md)

> | Legacy grid (14.6–7902 Hz, 12/oct, 22 kHz, hop 1760) | 109 | 10 | 64, 128 × 9 | 1 323 | 0.67 ms |
>
> — [github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098…](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md)

> | Fingerprint (55–7040 Hz, 24/oct, 44.1 kHz, hop 512) | 169 | 8 | 256, 512 × 7 | 1 891 | 2.0 ms |
>
> — [github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098…](https://github.com/F0rty-Tw0/cqt-rs/blob/1feada2710adc72a7616d7b0ca97683098250882/README.md)

</details>
