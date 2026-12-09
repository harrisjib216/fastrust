# quick-noise (SIMD grid and batch noise)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Procedural noise](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> SIMD Perlin, Value, Simplex and Cellular noise; 4x-19x faster than noise-rs per arbitrary point and 32x-257x on uniform grids, in its author's benchmark.

| | |
|---|---|
| **Beats** | noise-rs (the noise crate) 0.9.0, sampled point by point with NoiseFn::get on f64 coordinates, in quick-noise's own 3-octave fBm comparison (which also times fastnoise2, fastnoise-lite, simdnoise, noiz, libnoise and noise-functions) |
| **Claimed result** | 3-octave fBm, ms, quick-noise batch vs noise-rs: 2D (1024x1024) Perlin 2.65 vs 26.2, Value 2.47 vs 25.0, Simplex 4.11 vs 41.5, Cellular 5.30 vs 86.0; 3D (128x128x128) Perlin 18.8 vs 80.5, Value 8.83 vs 167, Simplex 18.8 vs 153, Cellular 30.6 vs 328. Grid mode: 2D Perlin 0.82, Value 0.60, Cellular 0.85; 3D Perlin 0.73, Value 0.65. Batch is 9.9x to 16x faster in 2D and 4.3x to 19x in 3D; grid is 32x to 101x in 2D and 110x to 257x in 3D; batch vs fastnoise2 2D Perlin 2.65 vs 4.30 (1.6x) (ratios derived from page data) |
| **Workload** | criterion: 3 octaves of fBm over a 1024x1024 2D grid (1,048,576 samples) and a 128x128x128 3D grid (2,097,152 samples) at base frequency 1/128, for Perlin, Value, Simplex and Cellular noise; each library through its own API into a preallocated buffer. |
| **Metric** | time |
| **Hardware** | Not stated for the comparison table (the detailed grid and batch tables name an Intel i7-13700H for AVX2 and a Ryzen 7 9800X3D for AVX-512) |
| **OS** | Not stated for the comparison table; Linux for the detailed tables |
| **Toolchain** | Nightly (rust-toolchain.toml), RUSTFLAGS=-C target-cpu=native, bench profile opt-level 3; rustc version not stated |
| **Measured** | 2026-10-04 |
| **Last commit** | 2026-10-07 |
| **Platforms** | x86_64 (SSE through AVX-512) and aarch64 via the simply-simd crate with runtime feature detection; MSRV 1.95 |
| **Install** | cargo add quick-noise |
| **Links** | [repository](https://github.com/Alysara/quick-noise) · [documentation](https://docs.rs/quick-noise) · [benchmark](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md) |

## Verdict

In its author's table quick-noise is 4x to 19x faster than noise-rs when sampling arbitrary points (batch mode) and 32x to 257x faster on uniform grids, and it also beats the C++ FastNoise2 library, the fastest other entry. The comparison is lopsided by design: noise-rs is driven one f64 point at a time while quick-noise fills SIMD lanes with f32, but no other Rust library in the same run comes close.

**Why tier C:** First-party numbers with public criterion code for every library and the build flag stated (target-cpu=native, nightly toolchain), but no CPU, OS or rustc version for the comparison table.

## Use it when

- You generate dense noise fields (terrain heightmaps, voxel volumes, textures) and can sample a whole grid or batch at once
- You need Perlin, Value or Cellular noise on uniform grids, where the grid path is two orders of magnitude faster than noise-rs

## Skip it when

- You sample one point at a time inside other per-point code; the speedups come from batching
- You need f64 output or noise types quick-noise lacks (grid mode has no Simplex, and no 3D Cellular)
- You need a stable API: the crate is at 0.3 with 917 downloads, first published in 2026

## How it is fast

Batch mode evaluates many arbitrary points at once in SIMD registers (f32 lanes, AVX2 or AVX-512), with octaves and combiners fused through iterators so intermediate values stay in registers. Grid mode goes further for uniform grids: it shares the per-cell work (hashing, gradients, interpolation weights) across all samples that fall in a lattice cell, which is why it is fastest at low frequencies. noise-rs computes each f64 point independently through a trait call.

## What it costs

- f32 only
- Getting full speed without target-cpu=native requires its dispatch macros; the README warns that un-inlined SIMD code can be up to 50x slower
- Nightly toolchain pinned in the repository; MSRV 1.95 for the crate

## Problems with the evidence

- The comparison table states the target-cpu=native flag but not the CPU, OS or rustc version; the CPUs named in the README belong to the detailed grid and batch tables
- noise-rs is benchmarked with f64 output, as its API requires, against f32 for quick-noise
- The README notes grid performance degrades at high frequencies and cannot support frequencies of 1.0 or more
- Written by quick-noise's author; the other libraries were configured by that author

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Time taken to produce 3 octaves of FBM noise for 1024x1024 (1,048,576) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | Library              | Perlin  |  Value  | Simplex | Cellular |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | quick-noise (grid)   | 0.82 ms | 0.60 ms |    X    | 0.85 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | quick-noise (batch)  | 2.65 ms | 2.47 ms | 4.11 ms | 5.30 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | fastnoise2           | 4.30 ms | 3.67 ms | 5.15 ms | 16.2 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-rs             | 26.2 ms | 25.0 ms | 41.5 ms | 86.0 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> Time taken to produce 3 octaves of FBM noise for 128x128x128 (2,097,152) samples.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | quick-noise (grid)   | 0.73 ms | 0.65 ms |    X    |    X     |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | quick-noise (batch)  | 18.8 ms | 8.83 ms | 18.8 ms | 30.6 ms  |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> | noise-rs             | 80.5 ms | 167 ms  | 153 ms  | 328 ms   |
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> This performance is achieved with static dispatch using the `target-cpu=native` flag.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> noise = "0.9.0"
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/quick-noise-benches/Cargo.toml)

> Blazingly fast SIMD procedural noise library for batch and uniform grid sampling with runtime feature detection on stable Rust.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> let mut result = vec![0.0f64; GRID_2D_AREA];
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/quick-noise-benches/benches/perlin.rs)

> channel = "nightly"
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/rust-toolchain.toml)

> performance will significantly degrade, up to 50x times slower.
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

> - AVX2: I7-13700H | XPS 15 9530 Laptop | Linux
>
> — [github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284…](https://github.com/Alysara/quick-noise/blob/e35509e2dcd8a32b6a4fb896f832284f6e6d88fc/README.md)

</details>
