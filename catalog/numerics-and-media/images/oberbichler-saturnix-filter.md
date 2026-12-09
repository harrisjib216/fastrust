# saturnix-filter (Rust film-look photo filters for Pillow images, aimed at Raspberry Pi)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3, rayon; also a WebAssembly build)` · `MIT` · 🟡 stale

> Rust film-look filters for Pillow images on a Raspberry Pi; the 47-134x speedups are against unpublished Python code and use all four cores.

| | |
|---|---|
| **Beats** | An unpublished 'Original Python' implementation of the same filters |
| **Claimed result** | 16 MP on a Raspberry Pi Zero 2 W: S-Gold 16.729 s vs 0.241 s (~69.4x), S-Vivid 16.711 s vs 0.354 s (~47.2x), S-Saturnix 32.083 s vs 0.240 s (~133.7x), S-MonoX 31.841 s vs 0.249 s (~127.9x) |
| **Workload** | Apply a film-look filter to a 4656 x 3496 (16 MP) camera image in memory, warm, excluding file I/O |
| **Metric** | wall time per image |
| **Hardware** | Raspberry Pi Zero 2 W (ARM Cortex-A53 quad-core @ 1.0 GHz) |
| **Last commit** | 2026-08-17 |
| **Platforms** | CPython wheels including Raspberry Pi (aarch64) |
| **Install** | pip install saturnix-filter |
| **Links** | [repository](https://github.com/oberbichler/saturnix-filter) · [documentation](https://pypi.org/project/saturnix-filter/) · [benchmark](https://github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b5e014587907774e40/README.md) |

## Verdict

The ~47x to ~134x figures compare against 'Original Python' code that is not in the repository, so the baseline cannot be inspected. There is also no benchmark script. The README says the Rust side spreads rows across all cores with rayon (4 on the Pi Zero 2 W); the baseline's threading and whether it used NumPy or per-pixel loops are not stated. The two largest ratios come from baseline rows that take about twice as long (32.083 s vs about 16.7 s), while the Rust times stay the same (0.240-0.249 s). The ~130x figures therefore come from a slower baseline, not a faster Rust path. The Rust path also uses 10-bit fixed-point math, so its output is not the same arithmetic as the baseline.

**Why tier D:** First-party table only; the baseline code and harness are not published.

## Use it when

- You want these particular film-look filters on a Pi camera pipeline

## Skip it when

- You need evidence against NumPy, Pillow ImageOps/LUTs or OpenCV (not measured)

## How it is fast

Works on Pillow's pixel buffer in place with 10-bit fixed-point integer math, splitting rows across cores with rayon.

## What it costs

- 10-bit fixed-point precision

## Problems with the evidence

- Baseline code not published
- Multi-core Rust vs a baseline of unknown threading
- Fixed-point output may differ slightly from float math

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | S-Gold       | 16.729 s        | 0.241 s               | **~69.4x**  | –                       | | S-Vivid      | 16.711 s        | 0.354 s               | **~47.2x**  | mix                     | | S-Natural    | 16.702 s        | 0.240 s               | **~69.6x**  | –                       | | S-Saturnix   | 32.083 s        | 0.240 s               | **~133.7x** | –                       | | S-…
>
> — [github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b…](https://github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b5e014587907774e40/README.md)

> Hardware: Raspberry Pi Zero 2 W (ARM Cortex-A53 quad-core @ 1.0 GHz)
>
> — [github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b…](https://github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b5e014587907774e40/README.md)

> Parallel Execution: Distributes row-by-row pixel computations across all available CPU cores using `rayon`.
>
> — [github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b…](https://github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b5e014587907774e40/README.md)

> All numbers are pure in-memory processing times at full 16 MP camera resolution (4656 x 3496 pixels), measured with a warm-up pass and excluding file I/O.
>
> — [github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b…](https://github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b5e014587907774e40/README.md)

> delivers a ~47x to ~134x speedup over traditional pure-Python image processing
>
> — [github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b…](https://github.com/oberbichler/saturnix-filter/blob/f83015c68f61c5531db865b5e014587907774e40/README.md)

</details>
