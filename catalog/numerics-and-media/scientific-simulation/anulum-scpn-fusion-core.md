# SCPN Fusion Core (tokamak plasma simulation toolkit with optional Rust kernels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Python with optional Rust (PyO3) kernels; Go, Julia and Lean reference implementations` · `AGPL-3.0-or-later` · 🟢 active

> A research tokamak-simulation toolkit whose Rust kernels are opt-in; its one stated Rust speedup is 2.1x over its own NumPy kernel on a small runaway-electron case.

| | |
|---|---|
| **Beats** | The project's own NumPy implementation of the same kernel (the automatic fallback) |
| **Claimed result** | Runaway kinetic solver, (8, 16, 32) grid: Rust 0.005990588 s vs NumPy 0.012564712 s median, 2.097x, max relative L2 error 5.357e-14 |
| **Workload** | Full three-axis (radius, pitch, momentum) finite-volume runaway-electron kinetic solve, 3 requested outputs, 4 SSPRK3 steps, called from Python |
| **Metric** | median wall time over 11 interleaved repeats after warm-up, with output parity checked |
| **Hardware** | Shared x86_64 Linux host, 12 logical CPUs, load averages 7.6 / 14.6 / 14.6 (CPU model not recorded) |
| **OS** | Linux |
| **Toolchain** | Python 3.12.3, NumPy 2.5.4, Rust PyO3 extension (rustc version not recorded) |
| **Measured** | 2026-11-15 |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython; Rust extension built with maturin (pip install "scpn-fusion[rust]") |
| **Install** | pip install "scpn-fusion[rust]" |
| **Links** | [repository](https://github.com/anulum/scpn-fusion-core) · [documentation](https://pypi.org/project/scpn-fusion/) · [benchmark](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/validation/reports/runaway_kinetic_rust_benchmark.md) |

## Verdict

The one Rust-vs-NumPy speedup the project states is narrow and backed by a committed report: the full runaway-electron kinetic solver on an (8, 16, 32) grid gives the same output (max relative L2 error 5.357e-14) in a 0.005990588 s median vs 0.012564712 s for NumPy, 2.097x. Runs are warm and interleaved, with a median of 11. The host was shared and loaded (load averages up to 14.6 on 12 logical CPUs), and the project says the timing applies to this host and problem only. Other Rust/Python tables are labelled as regression evidence, not speedups: some include process startup or compare Criterion with Python timers. The project has withdrawn its earlier 'at-least-1000x speedup' and sub-2 us controller claims.

**Why tier C:** First-party. The script and report are committed and the problem is stated, but the shared host is unnamed beyond x86_64 Linux with 12 logical CPUs, it was heavily loaded, and the rustc version is not recorded.

## Use it when

- You already use scpn-fusion and run the runaway kinetic solver repeatedly

## Skip it when

- You want a general physics speedup: the project itself declines to claim one beyond this case
- AGPL licensing is a problem

## How it is fast

The runaway-electron finite-volume tendencies are evaluated in compiled Rust over the full 3-D state instead of as many NumPy array passes.

## What it costs

- The Rust backend for this solver is fail-closed (no silent NumPy fallback)

## Problems with the evidence

- Single small grid (8x16x32) on a loaded shared host
- Hall-MHD and Grad-Shafranov polyglot tables compare different harnesses or include process startup; the project labels them regression evidence
- Earlier 1000x and sub-2 us controller claims were withdrawn

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> - NumPy median: `0.012564712 s` - Rust median: `0.005990588 s` - Rust speedup on this host/problem: `2.097x` - Maximum component relative L2 error: `5.357e-14`
>
> — [github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1…](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/validation/reports/runaway_kinetic_rust_benchmark.md)

> - Grid: `[8, 16, 32]` in radius-pitch-momentum order
>
> — [github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1…](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/validation/reports/runaway_kinetic_rust_benchmark.md)

> - Host load averages: `[7.560546875, 14.55517578125, 14.5869140625]`
>
> — [github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1…](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/validation/reports/runaway_kinetic_rust_benchmark.md)

> The timing is host-conditioned: Local shared host; no concurrent workload was declared. Timings are evidence for this host and problem only.
>
> — [github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1…](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/validation/reports/runaway_kinetic_rust_benchmark.md)

> Current sub-2 us latency, at-least-1000x speedup and zero-disruption guarantees are withdrawn: the historical evidence cannot support them.
>
> — [github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1…](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/README.md)

> "logical_cpu_count": 12
>
> — [github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1…](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/validation/reports/runaway_kinetic_rust_benchmark.json)

>     for _ in range(repeats):         for backend in ("numpy", "rust"):
>
> — [github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1…](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/validation/benchmark_runaway_kinetic_rust.py)

> python validation/benchmark_runaway_kinetic_rust.py --repeats 11
>
> — [github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1…](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/docs/BENCHMARKS.md)

> "generated_at_utc": "2026-11-15T19:43:57.172541+00:00"
>
> — [github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1…](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/validation/reports/runaway_kinetic_rust_benchmark.json)

> "numpy_version": "2.5.4"
>
> — [github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1…](https://github.com/anulum/scpn-fusion-core/blob/7c0703e87ccfd2a3e3e23a0ecf1679fbaacff47d/validation/reports/runaway_kinetic_rust_benchmark.json)

</details>
