# peace-performance-python (rosu-pp osu! pp calculator for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Game rules, scoring and difficulty calculation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3 bindings to rosu-pp)` · `MIT` · 🟡 stale

> Python bindings to rosu-pp that compute osu! pp 1.4x to 2.1x faster than oppai-ng per map, more on longer maps; stale since 2022.

| | |
|---|---|
| **Beats** | oppai-ng (C89) called through a Python wrapper |
| **Claimed result** | Mean ms per call, Rust vs oppai-ng: padoru 1.4447 vs 1.9799; unforgiving 11.1305 vs 23.1481. Ratios 1.37x to 2.08x (ratios derived from page data) |
| **Workload** | Parse a .osu beatmap and calculate osu!standard pp at 98.8% accuracy with 3 misses, six maps of increasing length |
| **Metric** | Mean time per call (pytest-benchmark) |
| **Hardware** | Unnamed machine under Windows Subsystem for Linux |
| **OS** | Linux (WSL) |
| **Toolchain** | PyO3 0.16, rosu-pp 0.8 |
| **Measured** | 2021-08-12 |
| **Last commit** | 2022-12-17 |
| **Platforms** | CPython wheels (2021-2022 builds) |
| **Install** | pip install peace-performance-python |
| **Links** | [repository](https://github.com/pure-peace/peace-performance-python) · [documentation](https://pypi.org/project/peace-performance-python/) · [benchmark](https://github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d55b30de20cf40a139dab48a36/README.md#vs-oppai-ng) |

## Verdict

On six beatmaps the Rust binding's mean time per parse-plus-calculate is 1.37x (padoru, 1.98 vs 1.44 ms) to 2.08x (unforgiving, 23.15 vs 11.13 ms) faster than oppai-ng, growing with map length as the README says. Both sides parse the .osu file and compute pp with the same accuracy and miss count in each call, and the Rust side uses rosu-pp's no_sliders_no_leniency mode to match oppai's algorithm. The numbers are from August 2021 on rosu-pp 0.8 under WSL, and the package has had no commits since December 2022.

**Why tier C:** First-party pytest-benchmark run with the test file public; the machine is only described as 'my subsystem' and versions are not given beyond the dependency pins.

## Use it when

- A Python osu! server or bot that computes pp for many scores and still uses an oppai-ng binding

## Skip it when

- You need current pp values: rosu-pp 0.8 predates later osu! pp reworks; use a current rosu-pp binding

## How it is fast

Beatmap parsing and difficulty calculation run in rosu-pp's Rust code; the gap over oppai-ng's C grows with map length, so it comes from the difficulty algorithm's implementation rather than call overhead.

## What it costs

- The all_included mode for full precision is significantly slower

## Problems with the evidence

- 2021 numbers on rosu-pp 0.8, measured under WSL
- The comparison uses the less precise no_sliders_no_leniency mode to match oppai

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Rust is Faster. The longer the map, the more obvious the advantages of rust.
>
> — [github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d…](https://github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d55b30de20cf40a139dab48a36/README.md)

> peace-performance enables the `no_sliders_no_leniency` feature to be consistent with oppai's algorithm (faster, but loses precision).
>
> — [github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d…](https://github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d55b30de20cf40a139dab48a36/README.md)

> test_rust_padoru             1.3805 (1.0)       1.7463 (1.0)       1.4447 (1.0)
>
> — [github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d…](https://github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d55b30de20cf40a139dab48a36/README.md)

> test_oppai_padoru            1.8734 (1.36)      2.3294 (1.33)      1.9799 (1.37)
>
> — [github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d…](https://github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d55b30de20cf40a139dab48a36/README.md)

> test_rust_unforgiving       10.9350 (7.92)     11.6170 (6.65)     11.1305 (7.70)
>
> — [github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d…](https://github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d55b30de20cf40a139dab48a36/README.md)

> test_oppai_unforgiving      22.8311 (16.54)    23.7671 (13.61)    23.1481 (16.02)
>
> — [github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d…](https://github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d55b30de20cf40a139dab48a36/README.md)

> **This test was run on my subsystem and had performance issues with a minimum time greater than 1ms.**
>
> — [github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d…](https://github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d55b30de20cf40a139dab48a36/README.md)

> Calculator({'acc': 98.8, 'miss': 3}).calculate(Beatmap.create(p))
>
> — [github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d…](https://github.com/pure-peace/peace-performance-python/blob/8c9a20f7929fd4d55b30de20cf40a139dab48a36/tests/test_bench_oppai_vs_rust.py)

</details>
