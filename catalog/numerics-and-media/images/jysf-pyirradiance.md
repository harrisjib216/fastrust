# irradiance (Rust DNG raw decoder and developer for Python/PyTorch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> Rust DNG decoder for PyTorch data loading that packs raw Bayer tensors about 2x faster than rawpy/LibRaw; full develop is only about 13% faster.

| | |
|---|---|
| **Beats** | rawpy 0.28.0 (LibRaw 0.22.2) |
| **Claimed result** | Canon 5D Mark III (23.4 MP): pack 11 ms vs 26 ms; develop 410 ms vs 472 ms. Pack with 8 threads: 481.9 vs 240.3 files/s |
| **Workload** | Decoding uncompressed Bayer DNGs to a normalised float32 [4, H/2, W/2] tensor, or fully developing to linear sRGB |
| **Metric** | Median milliseconds per decode; files per second |
| **Hardware** | Apple M4 Pro, 14 cores |
| **OS** | macOS (Darwin 25.6.0) |
| **Toolchain** | Python 3.14.4, irradiance 0.0.4, rawpy 0.28.0, torch 2.15.0, numpy 2.5.4 |
| **Measured** | 2026-11-10 |
| **Last commit** | 2026-11-10 |
| **Platforms** | CPython wheels on PyPI (0.3 MB) |
| **Install** | pip install irradiance |
| **Links** | [repository](https://github.com/jysf/pyirradiance) · [documentation](https://pypi.org/project/irradiance/) · [benchmark](https://github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5fb84983/bench/README.md) |

## Verdict

For the ML-loading path (raw Bayer to a normalised 4-channel tensor) irradiance takes 11 ms against rawpy's 26 ms on a 23.4 MP Canon DNG, with bit-identical output on the shared pixels, and 481.9 vs 240.3 files/s with 8 threads. Full development is closer (410 vs 472 ms) and uses different demosaic algorithms, which the write-up says plainly. Only two DNG files were measured, on a machine that was not idle, and irradiance reads uncompressed DNG only, while rawpy handles nearly every RAW format.

**Why tier A:** First-party, but with method, date, commit, machine and every library version stated and a runnable harness.

## Use it when

- Training on uncompressed DNG raw data where decode is the data-loader bottleneck

## Skip it when

- Compressed or proprietary RAW formats (CR2, NEF, ARW): rawpy/LibRaw reads nearly all of them

## How it is fast

Decodes straight from in-memory bytes into the packed Bayer layout ML pipelines want, in Rust with the GIL released, so threads scale instead of needing DataLoader worker processes.

## What it costs

- Uncompressed DNG only; prototype API

## Problems with the evidence

- Two test files only
- Develop uses a different demosaic algorithm from rawpy's

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | CANON-EOS-5D-MARK-III | pack | 11 ms | 26 ms | | CANON-EOS-5D-MARK-III | develop | 410 ms | 472 ms |
>
> — [github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5…](https://github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5fb84983/bench/README.md)

> | pack | 8 | 481.9 | 240.3 |
>
> — [github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5…](https://github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5fb84983/bench/README.md)

> Machine: Apple M4 Pro, 14 cores, Darwin 25.6.0, Python 3.14.4, irradiance 0.0.4 (DEVELOP_VERSION 4), rawpy 0.28.0 (LibRaw 0.22.2), torch 2.15.0, numpy 2.5.4
>
> — [github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5…](https://github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5fb84983/bench/README.md)

> Files: CANON-EOS-5D-MARK-III (23.4 MP), NIKON-D300S (12.5 MP)
>
> — [github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5…](https://github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5fb84983/bench/README.md)

> On the pixels both cover the outputs are **bit-identical** (checked on both files).
>
> — [github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5…](https://github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5fb84983/bench/README.md)

> Different algorithms, so the   timings compare two reasonable defaults, not identical work.
>
> — [github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5…](https://github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5fb84983/bench/README.md)

> Run on 2026-11-10 with the 0.0.4 code
>
> — [github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5…](https://github.com/jysf/pyirradiance/blob/c153c989193a4829fbc81bf4a12f308f5fb84983/bench/README.md)

</details>
