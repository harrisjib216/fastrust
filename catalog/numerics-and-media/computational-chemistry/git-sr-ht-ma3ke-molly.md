# molly (xtc trajectory reader and writer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computational chemistry and cheminformatics](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure Rust reader and writer for Gromacs xtc trajectories; its author estimates about 2x faster than the Gromacs xdrf C code, without published measurements.

| | |
|---|---|
| **Beats** | xdrf/xdrfile, the Gromacs C xtc implementation (via the xdrfile crate), and chemfiles |
| **Claimed result** | Around 2× faster than xdrf and around 4× faster than chemfiles reading xtc trajectories; buffered reading around 20% slower than unbuffered once disk I/O is factored out |
| **Workload** | Read every frame of an xtc trajectory (hyperfine over example readers) |
| **Metric** | Wall time to read a trajectory |
| **Last commit** | 2026-09-16 |
| **Platforms** | Any Rust target; Python bindings in the repository |
| **Install** | cargo add molly |
| **Links** | [repository](https://git.sr.ht/~ma3ke/molly) · [documentation](https://docs.rs/molly) · [benchmark](https://static.crates.io/readmes/molly/molly-0.7.0.html) |

## Verdict

The README says molly is around 2x faster than xdrf and around 4x faster than chemfiles, but publishes no measurements, no machine and no trajectory, and says itself that this is not yet the time for hard promises. The repository's hyperfine script compares whole-file reads against the xdrfile crate, which is a reasonable setup, but the results are not shown. The chemfiles comparison was dropped after 0.6.0. Treat the figures as directional.

**Why tier D:** Approximate first-party figures with no published data; benchmark scripts exist but their results are not given.

## Use it when

- Reading large xtc trajectories where you only need a subset of atoms from the top of each frame
- You want xtc I/O without a C dependency

## Skip it when

- You need a measured speedup to justify switching
- You need trr, dcd or other formats that chemfiles or MDAnalysis cover

## How it is fast

Decompresses xtc's packed integer coordinates in Rust with a tuned bit reader, and can stop decoding a frame after the atoms you selected, skipping the rest.

## What it costs

- xtc only

## Problems with the evidence

- No published numbers, machine or trajectory
- Author: not yet the time for hard promises

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> It looks like molly is around 2× faster than xdrf (the widely-used Gromacs implementation), and around 4× faster than the chemfiles implementation.
>
> — [static.crates.io/readmes/molly/molly-0.7.0.html](https://static.crates.io/readmes/molly/molly-0.7.0.html)

> this is not yet the time for hard promises.
>
> — [static.crates.io/readmes/molly/molly-0.7.0.html](https://static.crates.io/readmes/molly/molly-0.7.0.html)

> When disk I/O is factored out, buffered reading is around 20% slower than unbuffered reading.
>
> — [static.crates.io/readmes/molly/molly-0.7.0.html](https://static.crates.io/readmes/molly/molly-0.7.0.html)

</details>
