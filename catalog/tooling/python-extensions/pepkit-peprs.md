# peprs (Rust implementation of the PEP sample-metadata specification)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust, with PyO3 Python bindings, a CLI and WebAssembly` · `MIT` · 🟢 active

> Rust rewrite of the PEP sample-metadata library with Polars/Pandas interop; loads large projects 200x-1,288x faster than peppy and validates them about 20x faster.

| | |
|---|---|
| **Beats** | peppy, the pure-Python reference implementation of PEP, with eido for schema validation |
| **Claimed result** | Initialization (seconds), peppy vs peprs: 1,000 samples 0.851 vs 0.004 (196x); 100,000 samples 87.613 vs 0.068 (1,288x); 600,000 samples 297.433 vs 0.339 (877x). Validation: 1,000 samples 0.166 vs 0.008 (20x); 600,000 samples 84.452 vs 4.339 (19x); 5 samples 0.004 vs 0.012 (0.4x) |
| **Workload** | Loading synthetic PEP projects (config.yaml plus sample table) of 5 to 600,000 samples and validating them against a bedboss eido schema |
| **Metric** | time (seconds, mean of 3 runs) |
| **Toolchain** | maturin develop build of peprs-py (Rust version not stated) |
| **Measured** | 2026-03 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Python wheels via pip; Rust crates; WebAssembly build |
| **Install** | pip install peprs |
| **Links** | [repository](https://github.com/pepkit/peprs) · [documentation](https://pep.databio.org/) · [benchmark](https://github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c7c/README.md) |

## Verdict

The README table has peprs loading a project 7x faster at 5 samples, 196x at 1,000 and 877x-1,288x at 50,000-600,000 samples (0.339 s vs 297.433 s at 600,000), and validating 9x-20x faster from 20 samples up. At 5 samples validation is slower (0.012 s vs 0.004 s); peppy's per-sample object construction is what scales badly.

**Why tier C:** First-party; the benchmark script is in the repository (peprs-py/bench), but the generated test projects, hardware and versions are not published.

## Use it when

- Pipelines that load PEP projects with thousands to hundreds of thousands of samples
- You want PEP metadata as a Polars or Pandas DataFrame quickly

## Skip it when

- Projects with a handful of samples, where both load in milliseconds and validation was slower with peprs
- You rely on peppy plugins or looper features not yet ported

## How it is fast

The sample table is parsed and its modifiers applied as columnar data in Rust, instead of peppy building one Python Sample object per row and applying attribute rules in Python loops.

## What it costs

- The rest of the PEP ecosystem (looper, pipestat, pephub client) is still being ported

## Problems with the evidence

- Author-run benchmark with no hardware or version details; the synthetic projects are generated, not committed
- The near-flat peprs load times from 5 to 100,000 samples suggest fixed costs dominate, so ratios at large sizes mostly reflect peppy's per-sample cost

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Comparison of **peppy** (pure Python) vs **peprs** (Rust bindings). Averaged over 3 runs per sample size.
>
> — [github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c…](https://github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c7c/README.md)

> | peppy | 0.019 | 0.026 | 0.096 | 0.428 | 0.851 | 4.226 | 8.700 | 44.017 | 87.613 | 297.433 | | peprs | 0.003 | 0.002 | 0.002 | 0.003 | 0.004 | 0.014 | 0.036 | 0.043 | 0.068 | 0.339 | | **speedup** | **7x** | **15x** | **50x** | **149x** | **196x** | **306x** | **244x** | **1,021x** | **1,288x** | **877x** |
>
> — [github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c…](https://github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c7c/README.md)

> | peppy | 0.004 | 0.006 | 0.017 | 0.070 | 0.166 | 0.685 | 1.380 | 6.928 | 14.208 | 84.452 | | peprs | 0.012 | 0.001 | 0.002 | 0.008 | 0.008 | 0.038 | 0.079 | 0.423 | 0.794 | 4.339 | | **speedup** | **0.4x** | **9x** | **10x** | **9x** | **20x** | **18x** | **17x** | **16x** | **18x** | **19x** |
>
> — [github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c…](https://github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c7c/README.md)

> | Library | 5 | 20 | 100 | 500 | 1,000 | 5,000 | 10,000 | 50,000 | 100,000 | 600,000 |
>
> — [github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c…](https://github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c7c/README.md)

> project = PeppyProject(path)
>
> — [github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c…](https://github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c7c/peprs-py/bench/pyvrs.py)

> DEFAULT_SCHEMA = f"{_BENCH_PEPS_DIR}/bedboss_schema.yaml"
>
> — [github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c…](https://github.com/pepkit/peprs/blob/c0322fd980e387bf46614735fcef9d1289278c7c/peprs-py/bench/pyvrs.py)

</details>
