# RustSASA (solvent accessible surface area)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust, with Python bindings, a CLI and an MDAnalysis package` · `MIT` · 🟢 active

> Rust Shrake-Rupley SASA calculator; 5x faster than FreeSASA and 63x than Biopython on a whole proteome with 8 cores, about 1.8x single-threaded, and tied on a single protein.

| | |
|---|---|
| **Beats** | FreeSASA (C library, Shrake-Rupley mode, run with GNU parallel or through its C API) and Biopython; mdakit-sasa (FreeSASA-based) for MD trajectories |
| **Claimed result** | E. coli proteome, 8 cores: RustSASA ~5 seconds, FreeSASA ~28 seconds, Biopython ~328 seconds (5x and 63x); single-threaded: 26.0 s vs FreeSASA 46.2 s (~43% improvement); single protein: 4.0 ms vs 4.0 ms (Biopython 250.8 ms); MD trajectory: 22.7 s vs mdakit-sasa 448.4 s (~20x) |
| **Workload** | Shrake-Rupley SASA for all structures of the AlphaFold E. coli proteome (multi- and single-threaded), one protein, and a GPCRmd trajectory, timed with hyperfine. |
| **Metric** | time |
| **Hardware** | Apple MacBook Air (2024), M3, 24 GB unified memory; 8 cores |
| **OS** | macOS |
| **Measured** | 2025-07 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target; Python wheels |
| **Install** | cargo add rust-sasa (Python: pip install rust-sasa-python) |
| **Links** | [repository](https://github.com/maxall41/RustSASA) · [documentation](https://docs.rs/rust-sasa) · [benchmark](https://github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbcdc52aeb/paper/paper.md) |

## Verdict

The RustSASA JOSS paper times the AlphaFold E. coli proteome on 8 cores: ~5 s against ~28 s for FreeSASA and ~328 s for Biopython (5x and 63x). Single-threaded through FreeSASA's C API the gap is smaller, 26.0 s vs 46.2 s (about 1.8x), and on a single protein the two tie at 4.0 ms. The 20x on an MD trajectory (22.7 s vs 448.4 s) is against mdakit-sasa, which the author says uses FreeSASA inefficiently.

**Why tier C:** First-party (the RustSASA author); the hyperfine script is in the repository and the machine is stated, but no Rust or FreeSASA versions are given, and all runs were on a laptop.

## Use it when

- Proteome-scale SASA over many structures
- SASA along long MD trajectories from MDAnalysis

## Skip it when

- One-off calculations on a single protein, where FreeSASA is as fast
- You need FreeSASA's default Lee & Richards algorithm

## How it is fast

The same Shrake-Rupley algorithm as FreeSASA, with a spatial grid for neighbour lookup, SIMD distance checks through the pulp crate, Rayon parallelism inside the process instead of one process per file, and a profile-guided-optimized CLI build.

## What it costs

- Results match FreeSASA closely but not exactly (RMSE about 44 at chain level)

## Problems with the evidence

- First-party benchmark on a laptop
- The 5x multi-threaded result compares in-process threads with GNU parallel processes; single-threaded the gain is about 1.8x
- The README states 17x over mdakit_sasa while the paper says ~20x

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> RustSASA processed the entire proteome in ~5 seconds compared to ~28 seconds for FreeSASA and ~328 seconds for Biopython, representing 5× and 63× speed improvements, respectively.
>
> — [github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbc…](https://github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbcdc52aeb/paper/paper.md)

> RustSASA processed the protein in 4.0 ms (±0.5), FreeSASA processed the protein in 4.0 ms (±0.2), and Biopython processed the protein in 250.8 ms (±2.0). On the single-threaded benchmark (Figure 2C), RustSASA processed the proteome in 26.0 seconds compared to 46.2 seconds for FreeSASA, representing a ~43% performance improvement
>
> — [github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbc…](https://github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbcdc52aeb/paper/paper.md)

> RustSASA processed the trajectory in 22.7 seconds (±1.4), where mdakit-sasa processed the trajectory in 448.4 seconds (±1.3), representing a ~20× performance improvement. The magnitude of the improvement can be attributed to the inefficiency with which mdakit-sasa utilizes FreeSASA.
>
> — [github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbc…](https://github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbcdc52aeb/paper/paper.md)

> All methods utilized parallel processing across eight cores. GNU parallel [@Tange2011a] was used to parallelize FreeSASA and Biopython, while RustSASA utilized its internal parallelization.
>
> — [github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbc…](https://github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbcdc52aeb/paper/paper.md)

> All experiments were conducted on a 2024 Apple MacBook Air with an M3 processor and 24GB of unified memory.
>
> — [github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbc…](https://github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbcdc52aeb/paper/paper.md)

> FreeSASA was configured to use the Shrake-Rupley algorithm over its default algorithm, Lee & Richards
>
> — [github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbc…](https://github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbcdc52aeb/paper/paper.md)

> - **63X faster** than Biopython, **17X faster** than mdakit_sasa, and **5X faster** than FreeSASA.
>
> — [github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbc…](https://github.com/maxall41/RustSASA/blob/69d6a6f3f1595d50e02449351e20a6bbcdc52aeb/README.md)

</details>
