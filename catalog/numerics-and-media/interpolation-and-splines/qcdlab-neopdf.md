# NeoPDF (parton distribution function interpolation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Interpolation and spline curves](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust, with Python, C/C++, Fortran and Mathematica interfaces` · `GPL-3.0` · 🟢 active

> Rust PDF interpolation library with an LHAPDF-compatible API; in its paper at least 5x faster per interpolation than LHAPDF with identical results, 2.5x+ faster set loading and half-size files.

| | |
|---|---|
| **Beats** | LHAPDF (C++ library and file format, the standard for collinear PDF interpolation, with its default cubic spline); TMDlib for TMDs |
| **Claimed result** | Interpolation time vs LHAPDF reduced by at least a factor of five; loading time reduced by a factor of at least 2.5 (lazy loading up to an order of magnitude); file size NNPDF4.0 NNLO 100 members 158 MB (LHAPDF) vs 85 MB, 1000 members 1.55 GB vs 830 MB |
| **Workload** | Evaluate the gluon PDF of NNPDF4.0@NNLO at up to 10^6 (x, Q) points, and load PDF sets of 50, 100 and 1000 members (20 runs), through the Python APIs of NeoPDF and LHAPDF. |
| **Metric** | time |
| **Measured** | 2025-10 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Linux and macOS; Python package neopdf-hep |
| **Install** | cargo add neopdf (Python: pip install neopdf-hep) |
| **Links** | [repository](https://github.com/QCDLab/neopdf) · [documentation](https://docs.rs/neopdf) · [benchmark](https://arxiv.org/html/2510.05079v1) |

## Verdict

The NeoPDF paper compares it with LHAPDF through both libraries' Python APIs using the same cubic-spline interpolation: interpolation time per point is at least 5x lower, eager loading of PDF sets is at least 2.5x faster (up to an order of magnitude with lazy loading), and the files are about half the size (158 MB vs 85 MB for NNPDF4.0 with 100 members). The numbers are stated in the text but the curves are only in figures, and the hardware is not given.

**Why tier C:** First-party (the NeoPDF authors); code is public, but no hardware, versions or raw timings are given, and the speed ratios are summarized in text from figures.

## Use it when

- PDF evaluation is a hot spot in Monte Carlo event generation or fits
- You load large replica ensembles (hundreds to thousands of members)
- You can switch through its LHAPDF-compatible C/C++, Fortran or Python API

## Skip it when

- You need LHAPDF's extrapolation strategies: NeoPDF freezes interpolation at the grid boundaries
- Your tooling requires LHAPDF's text grid format

## How it is fast

PDF grids are stored in a binary, LZ4-compressed format with an offset table, deserialized eagerly or lazily per member, instead of LHAPDF's text files parsed on load; interpolation runs over subgrids in Rust, and optional Chebyshev interpolation reaches the same accuracy with far fewer grid points.

## What it costs

- GPL-3.0
- Requires converting LHAPDF sets to the NeoPDF format (a CLI is provided)

## Problems with the evidence

- First-party benchmark, measured through Python APIs, with no hardware stated
- Ratios are summarized from figures; exact timings are not tabulated
- Chebyshev interpolation is faster to converge in accuracy but slower per evaluation than the cubic spline in the TMD comparison

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> We see that NeoPDF (both lazy and eager mode) reduces the average interpolation time by at least a factor of five .
>
> — [arxiv.org/html/2510.05079v1](https://arxiv.org/html/2510.05079v1)

> We see that the eager loading in NeoPDF is significantly faster than the equivalent LHAPDF , with a typical reduction in loading time by a factor of at least 2.5 across the tested ensemble sizes. The lazy loading mode further amplifies this advantage, providing up to an order of magnitude improvement.
>
> — [arxiv.org/html/2510.05079v1](https://arxiv.org/html/2510.05079v1)

> We note that, unless otherwise specified, we always perform the benchmark using the Python APIs of both libraries.
>
> — [arxiv.org/html/2510.05079v1](https://arxiv.org/html/2510.05079v1)

> PDF Set Nb. Members LHAPDF / TMDlib NeoPDF PDF4LHC21 40 31 MB 16 MB NNPDF4.0 NNLO 100 158 MB 85 MB NNPDF4.0 NNLO 1000 1.55 GB 830 MB
>
> — [arxiv.org/html/2510.05079v1](https://arxiv.org/html/2510.05079v1)

> NeoPDF implements its own file format using binary serialisation and lossless compression, prioritising speed and efficiency.
>
> — [arxiv.org/html/2510.05079v1](https://arxiv.org/html/2510.05079v1)

> NeoPDF implements its own file format using binary serialization and <a href="https://lz4.org/">LZ4</a>
>
> — [github.com/QCDLab/neopdf/blob/7c192aa5d29e5fb58e9f9e9aa5515c6fb80a4…](https://github.com/QCDLab/neopdf/blob/7c192aa5d29e5fb58e9f9e9aa5515c6fb80a4ebe/README.md)

</details>
