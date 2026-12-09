# WfmOxide (Rust oscilloscope .wfm parser for Python, PyPI: wfm-oxide)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Scientific data formats (HDF5, NetCDF)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, rayon)` · `MIT` · 🟡 stale

> A Rust oscilloscope waveform parser 5-7x faster than Python parsers, partly by decoding channels in parallel; only the Rigol 1000Z row is scripted.

| | |
|---|---|
| **Beats** | RigolWFM (Python) and an unnamed reference Python parser for Tektronix |
| **Claimed result** | Rigol DS1000Z 375.2 ms vs 53.5 ms (7.0x); DS1000E 13.1 vs 2.7 ms (4.8x); DS2000 153.7 vs 22.6 ms (6.8x); Tektronix 136.7 vs 24.1 ms (5.6x) |
| **Workload** | Parse oscilloscope .wfm files and return scaled voltage arrays for all channels |
| **Metric** | ms end-to-end per file |
| **Hardware** | Intel Core i5-6300U, 2 physical cores |
| **OS** | Arch Linux |
| **Last commit** | 2026-05-16 |
| **Platforms** | CPython wheels |
| **Install** | pip install wfm-oxide |
| **Links** | [repository](https://github.com/sgavrl/wfmoxide) · [documentation](https://pypi.org/project/wfm-oxide/) · [benchmark](https://github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b21cee/tests/benchmark_wfm.py) |

## Verdict

The table reports 4.8x-7.0x end-to-end speedups over a 'Reference Python Parser' on an Intel Core i5-6300U with 2 cores. Only the Rigol DS1000Z row has a committed script: tests/benchmark_wfm.py loads test_data/DS1074Z-C.wfm with RigolWFM and with WfmOxide under pytest-benchmark. The DS1000E, DS2000 and Tektronix rows have no published harness, and the Tektronix baseline is not named. The Rust parser decodes channels in parallel with rayon (into_par_iter over up to 4 channels), while RigolWFM decodes them in turn on one thread. The README itself says larger machines 'will observe proportionally higher parallel scaling', so part of the gain is thread count rather than per-channel decoding speed. No raw benchmark output or library versions are given.

**Why tier C:** First-party; one runnable benchmark with test data for one row and a stated CPU, other rows unscripted.

## Use it when

- You load many Rigol or Tektronix .wfm captures into NumPy

## Skip it when

- You need formats or metadata outside its per-family support matrix

## How it is fast

Parses the binary .wfm layout in Rust, scales samples to volts natively and decodes channels in parallel with rayon.

## What it costs

- Per-family support; some families lack time-axis metadata

## Problems with the evidence

- Parallel channels vs sequential baseline
- Three of four rows unscripted
- Tektronix baseline unnamed

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | **Rigol DS1000Z** | 12.0 MB | 3.0 M | 375.2 ms | 53.5 ms | **7.0x** |
>
> — [github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b…](https://github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b21cee/README.md)

> | **Rigol DS1000E** | 1.0 MB | 1.0 M | 13.1 ms | 2.7 ms | **4.8x** |
>
> — [github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b…](https://github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b21cee/README.md)

> | **Rigol DS2000** | 14.0 MB | 7.0 M | 153.7 ms | 22.6 ms | **6.8x** |
>
> — [github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b…](https://github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b21cee/README.md)

> | **Tektronix (WFM)** | 6.0 MB | 6.0 M | 136.7 ms | 24.1 ms | **5.6x** |
>
> — [github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b…](https://github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b21cee/README.md)

> (Intel Core i5-6300U, 2 Physical Cores, Arch Linux). Deployments utilizing modern multi-core workstations will observe proportionally higher parallel scaling.
>
> — [github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b…](https://github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b21cee/README.md)

> w = rigol.Wfm.from_file(path, '1000Z')
>
> — [github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b…](https://github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b21cee/tests/benchmark_wfm.py)

> let results: Vec<_> = (0..4).into_par_iter().map(|ch_idx| {
>
> — [github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b…](https://github.com/sgavrl/wfmoxide/blob/e511f9798abd5d1a873f405bfe4b674c43b21cee/crates/wfm_oxide/src/parser.rs)

</details>
