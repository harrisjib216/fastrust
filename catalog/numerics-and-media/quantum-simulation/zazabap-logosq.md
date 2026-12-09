# LogosQ (quantum circuit simulation library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Quantum circuit simulation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Rust quantum simulator whose 120-900x QFT wins come from swapping the circuit for an FFT or MPS shortcut; on VQE it is 2-5x faster than Qiskit and only on par with Yao.jl and Q#.

| | |
|---|---|
| **Beats** | Qiskit and PennyLane (Python), Yao.jl (Julia) and Q# |
| **Claimed result** | QFT, 1-24 qubits: 120–900x vs PennyLane and Qiskit, 6–22x vs Yao.jl, competitive with Q#; LogosQ times from approximately 0.72 microseconds at 1 qubit. VQE on H2: 2–5 times faster than Qiskit and PennyLane, competitive with Yao.jl and Q# |
| **Workload** | State preparation by Quantum Fourier Transform on 1-24 qubits, and VQE ground-state energy of molecular hydrogen (STO-3G) with identical ansatz and optimizer settings across frameworks; XYZ Heisenberg time evolution on the MPS backend. |
| **Metric** | time |
| **Hardware** | Intel Core i9-10980XE (18 cores, 36 threads), 125 GB RAM |
| **OS** | Linux |
| **Measured** | 2025-12 |
| **Last commit** | 2026-01-18 |
| **Platforms** | Any Rust target |
| **Install** | cargo add logosq |
| **Links** | [repository](https://github.com/zazabap/LogosQ) · [documentation](https://logosqbook.vercel.app) · [benchmark](https://arxiv.org/html/2512.23183v2) |

## Verdict

The headline numbers come from a Quantum Fourier Transform benchmark that does not compare like with like. For 1-10 qubits LogosQ does not simulate the QFT circuit: it runs a classical inverse FFT (RustFFT) on the amplitude vector. For 11-24 qubits it switches to a matrix-product-state backend that exploits the QFT's low entanglement. The other frameworks execute the gate-level circuit on state vectors, so the 120-900x over Qiskit and PennyLane and 6-22x over Yao.jl measure the special-casing. On the general workload, VQE for H2, the paper reports only 2-5x over Python frameworks and 'competitive' times with Yao.jl and Q#. That is consistent with Python overhead rather than a faster simulator core.

**Why tier C:** First-party paper with public benchmark code and the CPU stated, but no framework versions, and the QFT comparison pits algorithmic shortcuts against gate-by-gate simulation.

## Use it when

- Small variational-circuit experiments from Rust where Python framework overhead dominates

## Skip it when

- Benchmarking general circuit simulation: the QFT numbers do not reflect gate-level performance
- You need Qiskit Aer, Yao.jl or Stim-level maturity and hardware backends

## How it is fast

Direct state-vector gate kernels instead of building full unitaries, Rayon-parallel controlled-phase gates, an FFT replacement for the QFT circuit on small registers and an MPS backend for larger ones, and compile-time-checked parameter-shift gradients.

## What it costs

- Young library with a small ecosystem

## Problems with the evidence

- QFT comparison uses an FFT/MPS shortcut against gate-level simulation in the other frameworks
- Framework versions not stated
- First-party benchmark

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Compared to Python-based libraries (PennyLane and Qiskit), LogosQ achieves speedups of 120–900x. Compared to Yao.jl, LogosQ achieves speedups of 6–22x. LogosQ shows competitive performance with Q# across all tested qubit counts.
>
> — [arxiv.org/html/2512.23183v2](https://arxiv.org/html/2512.23183v2)

> LogosQ automatically switches between the FFT-optimized implementation (Algorithm 2 ) for systems with 1–10 qubits and the MPS backend (Algorithm 3 ) for larger systems (11–24 qubits).
>
> — [arxiv.org/html/2512.23183v2](https://arxiv.org/html/2512.23183v2)

> we leverage the FFT algorithm (specifically using the RustFFT library
>
> — [arxiv.org/html/2512.23183v2](https://arxiv.org/html/2512.23183v2)

> LogosQ (Rust) consistently achieves the lowest execution times across all qubit counts, with performance ranging from approximately 0.72
>
> — [arxiv.org/html/2512.23183v2](https://arxiv.org/html/2512.23183v2)

> faster than Python-based alternatives (Qiskit and PennyLane) and competitive with Julia-based Yao.jl and Q#.
>
> — [arxiv.org/html/2512.23183v2](https://arxiv.org/html/2512.23183v2)

> for state preparation (QFT) and 2–5
>
> — [arxiv.org/html/2512.23183v2](https://arxiv.org/html/2512.23183v2)

> Intel Core i9-10980XE CPU (18 cores, 36 threads) @ 3.00 GHz base frequency (up to 4.8 GHz boost), 125 GB RAM, running Linux.
>
> — [arxiv.org/html/2512.23183v2](https://arxiv.org/html/2512.23183v2)

</details>
