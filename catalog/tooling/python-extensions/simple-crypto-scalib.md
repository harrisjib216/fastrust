# SCALib (side-channel analysis library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core with Python bindings (PyO3)` · `AGPL-3.0` · 🟢 active

> Rust-backed side-channel analysis library for Python; SNR, t-test and CPA 6x to over 100x faster than lascar and scared in SCABench, though thread counts are not equalised.

| | |
|---|---|
| **Beats** | lascar (Ledger) and scared (eshard), the established Python/NumPy side-channel analysis libraries |
| **Claimed result** | AMD Threadripper 3990X, lascar / SCALib / scared: SNR (16 8-bit variables, 1k points, 100k traces) 17.4s / 0.15s / 17.9s; SNR (1 4-bit variable, 10k points, 1M traces) 14.9s / 1.2s / 7.3s; T-test (1k points, 500k traces) 2.2s / 0.02s / 1.0s; T-test (10k points, 1M traces) 33.1s / 0.61s / 5.7s; CPA (16 8-bit variables, 1M traces) 21.0s / 0.19s / 53.2s; CPA (1 4-bit variable, 10k points, 1M traces) 24.9s / 1.17s / 36.1s |
| **Workload** | Leakage metrics on synthetic traces: signal-to-noise ratio, first-order Welch t-test and correlation power analysis, at two sizes each (100k to 1M traces, 1k to 10k points per trace), timed with pyperf. |
| **Metric** | time |
| **Hardware** | AMD Ryzen Threadripper 3990X 64-core, 256 GiB RAM |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | scalib 0.6.2, lascar 1.1, scared 1.1.4, numpy 2.x/1.26, pyperf |
| **Measured** | 2025-04 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Linux, macOS, Windows (Python wheels) |
| **Install** | pip install scalib |
| **Links** | [repository](https://github.com/simple-crypto/SCALib) · [documentation](https://scalib.readthedocs.io/) · [benchmark](https://github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f4f0af4df/README.md) |

## Verdict

SCALib's JOSS paper says its SNR and t-test are 'significantly faster' than lascar's and scared's, and points to SCABench for numbers. On a 64-core Threadripper 3990X, SCABench's pinned-version runs give: SNR with 16 8-bit variables over 100k traces, 0.15 s against 17.4 s (lascar) and 17.9 s (scared); first-order t-test over 1M traces of 10k points, 0.61 s against 33.1 s and 5.7 s; CPA over 1M traces, 0.19 s against 21.0 s and 53.2 s. The smallest margin is the 4-bit SNR case against scared (1.2 s vs 7.3 s, about 6x, derived from page data). The gains hold on every case, but thread counts are not controlled: SCALib's Rust core uses all cores while the NumPy libraries mostly do not.

**Why tier A:** Benchmark suite with pinned library versions in requirements files, a Makefile driving pyperf, and the CPU, RAM and OS stated; written by SCALib's lead author (first-party), who warns results depend on configuration.

## Use it when

- Side-channel evaluations over millions of traces (SNR, t-tests, CPA, profiled template/LDA attacks, key rank estimation)

## Skip it when

- You rely on lascar's or scared's broader attack catalogue or engine framework for things SCALib does not implement

## How it is fast

Incremental single-pass algorithms in Rust over 16-bit integer traces, with fine control of memory access and parallelism across the thousands of points per trace, instead of generic NumPy array code.

## What it costs

- AGPL-3.0 licence

## Problems with the evidence

- First-party benchmark suite
- SCALib uses all cores by default; per-thread efficiency is not reported
- Synthetic traces only; the author asks users to rerun at their own sizes

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> for leakage metrics, we implement the Welch t-test and the computation of the signal-to-noise ratio, and our implementations are significantly faster than the ones of `lascar` and `SCAred` [@scabench].
>
> — [github.com/simple-crypto/SCALib/blob/bff0995087117e7ff88ba0002b3ecf…](https://github.com/simple-crypto/SCALib/blob/bff0995087117e7ff88ba0002b3ecf1e83ee0995/paper/paper.md)

> Here are some results on a `AMD Ryzen Threadripper 3990X 64-Core Processor` (256 GiB RAM), Ubuntu 24.04:
>
> — [github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f…](https://github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f4f0af4df/README.md)

> | SNR (16 8-bit variables, 1k points per trace, 100k traces) | 17.4s | 0.15s | 17.9s |
>
> — [github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f…](https://github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f4f0af4df/README.md)

> | SNR (1 4-bit variable, 10k points per trace, 1M traces) | 14.9s | 1.2s | 7.3s |
>
> — [github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f…](https://github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f4f0af4df/README.md)

> | T-test (1st order, 1k points per trace, 500k traces) | 2.2s | 0.02s | 1.0s |
>
> — [github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f…](https://github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f4f0af4df/README.md)

> | T-test (1st order, 10k points per trace, 1M traces) | 33.1s | 0.61s | 5.7s |
>
> — [github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f…](https://github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f4f0af4df/README.md)

> | CPA (16 8-bit variables, 1k points per trace, 1M traces) | 21.0s | 0.19s | 53.2s |
>
> — [github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f…](https://github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f4f0af4df/README.md)

> | CPA (1 4-bit variable, 10k points per trace, 1M traces) | 24.9s | 1.17s | 36.1s |
>
> — [github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f…](https://github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f4f0af4df/README.md)

> We tried to make this benchmark as fair as possible, but performance may widely depends on configuration and settings.
>
> — [github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f…](https://github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f4f0af4df/README.md)

> scalib==0.6.2
>
> — [github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f…](https://github.com/cassiersg/SCABench/blob/704130fb4eb7093cad1a7d6e54d69d0f4f0af4df/requirements_scalib.txt)

</details>
