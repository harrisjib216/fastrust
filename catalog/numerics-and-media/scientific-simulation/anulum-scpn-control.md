# SCPN Control (plasma-control research toolkit with optional Rust kernels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Python with optional Rust (PyO3, rayon) kernels` · `AGPL-3.0-or-later` · 🟢 active

> A research plasma-control toolkit whose Rust Kuramoto kernel, run on all cores, is only 0.9x-2.5x faster than single-threaded NumPy at realistic sizes.

| | |
|---|---|
| **Beats** | The project's own NumPy-vectorised Python implementation (single-threaded) |
| **Claimed result** | Kuramoto step: N=64 0.050 vs 0.003 ms (17.3×), N=256 0.029 vs 0.033 ms (0.9×), N=1 000 1.4×, N=65 536 5.010 vs 1.980 ms (2.5×); native handoff wall-time speed-up 1.024x |
| **Workload** | One Kuramoto-Sakaguchi phase-oscillator step (ζ=0.5, Ψ=0.3) for N from 64 to 65,536 oscillators |
| **Metric** | ms per step (Criterion median for Rust; Python timing for NumPy) |
| **Hardware** | AMD Ryzen (model not stated) |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython |
| **Install** | pip install scpn-control |
| **Links** | [repository](https://github.com/anulum/scpn-control) · [documentation](https://pypi.org/project/scpn-control/) · [benchmark](https://github.com/anulum/scpn-control/blob/40802560463d11970daba9297461a0eaa4d38d91/docs/benchmarks.md) |

## Verdict

The only Python-vs-Rust speedup table (Kuramoto-Sakaguchi phase step) compares a rayon-parallel Rust kernel timed with Criterion against single-threaded NumPy timed separately. Even so, the Rust kernel is at parity or only slightly faster from N=256 up: 0.9x at 256, 1.4x at 1 000, 2.5x at 65 536. The 17.3x at N=64 rests on a Python time (0.050 ms) that is higher than its own N=256 time (0.029 ms). The README's own summary of the native handoff is a 1.024x wall-time speed-up, with production claims disallowed. The CPU is given only as 'AMD Ryzen'.

**Why tier C:** First-party with committed harnesses, but different timers for the two sides, a multi-core vs single-thread setup, and an unnamed CPU model.

## Use it when

- You already use scpn-control and want its native path

## Skip it when

- You expect large speedups over NumPy for mean-field oscillator steps

## How it is fast

The phase update runs in Rust over 64-element chunks in parallel with rayon.

## What it costs

- AGPL-3.0 license

## Problems with the evidence

- Multi-threaded Rust vs single-threaded NumPy
- Different timing harnesses on each side
- N=64 Python time looks anomalous

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | 64 | 0.050 | 0.003 | 17.3× | | 256 | 0.029 | 0.033 | 0.9× | | 1 000 | 0.087 | 0.062 | 1.4× | | 4 096 | 0.328 | 0.180 | 1.8× | | 16 384 | 1.240 | 0.544 | 2.3× | | 65 536 | 5.010 | 1.980 | 2.5× |
>
> — [github.com/anulum/scpn-control/blob/40802560463d11970daba9297461a0e…](https://github.com/anulum/scpn-control/blob/40802560463d11970daba9297461a0eaa4d38d91/docs/benchmarks.md)

> Python: NumPy vectorised (AMD Ryzen, single-thread). Rust: Rayon `par_chunks_mut(64)` + criterion harness.
>
> — [github.com/anulum/scpn-control/blob/40802560463d11970daba9297461a0e…](https://github.com/anulum/scpn-control/blob/40802560463d11970daba9297461a0eaa4d38d91/docs/benchmarks.md)

> Single `kuramoto_sakaguchi_step()` with ζ=0.5, Ψ=0.3.
>
> — [github.com/anulum/scpn-control/blob/40802560463d11970daba9297461a0e…](https://github.com/anulum/scpn-control/blob/40802560463d11970daba9297461a0eaa4d38d91/docs/benchmarks.md)

> the wall-time speed-up is 1.024x.
>
> — [github.com/anulum/scpn-control/blob/40802560463d11970daba9297461a0e…](https://github.com/anulum/scpn-control/blob/40802560463d11970daba9297461a0eaa4d38d91/README.md)

</details>
