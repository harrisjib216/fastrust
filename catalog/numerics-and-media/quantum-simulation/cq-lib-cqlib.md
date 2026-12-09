# Cqlib (quantum computing SDK with a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Quantum circuit simulation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core with Python (PyO3) and C bindings` · `Apache-2.0` · 🟢 active

> Rust-core quantum SDK; 26x faster gradients than Qiskit's ReverseEstimatorGradient and 3.2x PennyLane up to 12 qubits, but PennyLane wins at 14-16 qubits.

| | |
|---|---|
| **Beats** | Qiskit 2.5.0 (circuit construction; ReverseEstimatorGradient for gradients) and PennyLane adjoint differentiation |
| **Claimed result** | Full-gradient evaluation, 2-12 qubits: geometric mean relative time 3.163 (PennyLane) and 26.148 (Qiskit) vs Cqlib; Qiskit-to-Cqlib ratio 2.458 to 45.052 (geometric mean 15.240) over all 32 configurations; PennyLane faster at 14 and 16 qubits. Circuit construction: Cqlib faster in five of seven tasks vs Qiskit (chart only) |
| **Workload** | Full parameter gradient of <Z0> for RY/RZ circuits with linear CX entanglers at 2-16 qubits and depths 2-8 (Cqlib and PennyLane adjoint, Qiskit ReverseEstimatorGradient); seven Benchpress circuit-construction tasks; QASMBench compilation to four topologies and FakeTorino. |
| **Metric** | time |
| **Hardware** | Apple M2 (Benchpress and compilation runs) |
| **OS** | macOS |
| **Toolchain** | Release build with LTO and codegen-units=1; CPython 3.14.5; Qiskit 2.5.0 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Linux, macOS, Windows; x86-64 SIMD paths and aarch64 |
| **Install** | pip install "cqlib>=2.0.0" |
| **Links** | [repository](https://github.com/cq-lib/cqlib) · [documentation](https://qc.zdxlz.com/cqlib) · [benchmark](https://arxiv.org/html/2611.29983v1) |

## Verdict

The 26x gradient advantage is real but is against Qiskit's Python ReverseEstimatorGradient path. Against PennyLane's adjoint differentiation, Cqlib is 3.2x faster up to 12 qubits but slower at 14 and 16 qubits. In circuit construction, Cqlib wins five of seven common tasks against Qiskit's own Rust-backed core and loses parameterized SU2 and QV100; those ratios are only in a figure. The compiler comparison reports gate counts and depth, roughly on par (geometric-mean ratios 0.93-1.02), not compile time.

**Why tier C:** First-party (China Telecom's Tianyan group); Benchpress runs state the Apple M2, CPython 3.14.5, Qiskit 2.5.0 and release/LTO/codegen-units=1 build, but the gradient table's machine is not separately stated and the construction ratios are chart-only.

## Use it when

- Variational or QML workloads on small to mid-sized circuits (up to about 12 qubits) where gradient time dominates
- You target QCIS hardware on the Tianyan cloud

## Skip it when

- Gradients on 14+ qubit circuits, where PennyLane's adjoint path was faster
- Quantum-volume-style circuit construction, where Qiskit's native builder was faster

## How it is fast

Circuits, state vectors and compilation passes live in one Rust core shared by the Python and C interfaces, avoiding conversions between representations; state-vector kernels use runtime-selected SIMD and switch to Rayon parallelism at 14 qubits, and gradients use adjoint differentiation.

## What it costs

- Smaller ecosystem than Qiskit or PennyLane

## Problems with the evidence

- First-party benchmark
- Gradient comparison mixes differentiation methods (adjoint vs Qiskit's reverse estimator path)
- Qiskit's core is itself largely Rust, so construction margins are not Rust vs Python

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> For 2-12 qubits, Cqlib gives the shortest time in all 24 configurations across the four circuit depths. Relative time is defined as the reference-framework time divided by the Cqlib time. Over this range, the geometric mean relative times of PennyLane and Qiskit are 3.163 and 26.148, respectively.
>
> — [arxiv.org/html/2611.29983v1](https://arxiv.org/html/2611.29983v1)

> For the eight configurations with 14 or 16 qubits, PennyLane is faster than Cqlib, indicating a performance crossover at larger state-vector sizes. Cqlib remains faster than Qiskit in all 32 configurations. The Qiskit-to-Cqlib time ratio ranges from 2.458 to 45.052, with a geometric mean of 15.240.
>
> — [arxiv.org/html/2611.29983v1](https://arxiv.org/html/2611.29983v1)

> Cqlib and PennyLane use adjoint differentiation, while Qiskit uses the ReverseEstimatorGradient path.
>
> — [arxiv.org/html/2611.29983v1](https://arxiv.org/html/2611.29983v1)

> As shown in Figure 3 , Cqlib achieves lower execution time in five of the seven commonly supported tasks.
>
> — [arxiv.org/html/2611.29983v1](https://arxiv.org/html/2611.29983v1)

> In contrast, Qiskit shows lower median execution times for the parameterized SU2 and QV100 circuit-construction tasks.
>
> — [arxiv.org/html/2611.29983v1](https://arxiv.org/html/2611.29983v1)

> were run on a macOS computer equipped with an Apple M2 chip. The system platform identifier was Darwin, and the Python runtime environment was CPython 3.14.5. The experiments used Cqlib and Qiskit 2.5.0.
>
> — [arxiv.org/html/2611.29983v1](https://arxiv.org/html/2611.29983v1)

> The core was compiled in release mode with link-time optimization enabled and codegen-units=1
>
> — [arxiv.org/html/2611.29983v1](https://arxiv.org/html/2611.29983v1)

> The current kernel therefore uses 14 qubits as the parallelization threshold.
>
> — [arxiv.org/html/2611.29983v1](https://arxiv.org/html/2611.29983v1)

</details>
