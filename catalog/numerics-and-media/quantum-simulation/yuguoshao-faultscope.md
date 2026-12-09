# FaultScope (stabilizer simulator for quantum error correction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Quantum circuit simulation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core with a Python API` · `AGPL-3.0-only` · 🟢 active

> Rust stabilizer simulator for quantum error correction; in its paper 1.7x faster than Stim on large random Clifford circuits and 1.9-3.3x on noisy surface codes, and the only one to finish d=100.

| | |
|---|---|
| **Beats** | Stim 1.16.0 (C++ stabilizer simulator, the standard for QEC sampling); also Qiskit Aer 0.17.2, Cirq 1.6.1, QuantumClifford.jl 0.11.5 and SymFT 0.1.1 |
| **Claimed result** | Median speedup over Stim of 1.70x on random Clifford circuits (1024 qubits, 64 layers); 1.93x to 3.31x on surface-code memories; d=20: FaultScope 11.59 s vs Stim 22.62 s (1.95x); d=70: 618.8 s vs 1741.5 s; d=100: FaultScope 2043.1 s, the only simulator to finish |
| **Workload** | Sample 1,000,000 shots per circuit, end to end from reading the circuit to processing measurement records: noiseless random Clifford circuits (16-1024 qubits, 64 layers) and rotated surface-code memories with depolarizing noise at p=10^-3 up to distance 100; one thread per worker. |
| **Metric** | time |
| **Hardware** | Intel Xeon 6986P-C (24 cores), four physical cores allocated, one thread per worker |
| **OS** | Debian 12, kernel 6.1.0-18-amd64 |
| **Toolchain** | FaultScope 0.2.11 from Python 3.12.14; Stim 1.16.0, Qiskit 2.5.0, Aer 0.17.2, Cirq 1.6.1, QuantumClifford 0.11.5 on Julia 1.12.6 |
| **Measured** | 2026-09 |
| **Last commit** | 2026-10-09 |
| **Platforms** | Python wheels (prebuilt for common platforms) |
| **Install** | pip install faultscope |
| **Links** | [repository](https://github.com/yuguoshao/FaultScope) · [documentation](https://yuguoshao.github.io/FaultScope/) · [benchmark](https://arxiv.org/html/2610.41528v1) |

## Verdict

The FaultScope paper times six CPU stabilizer simulators end to end with 1,000,000 shots per circuit. FaultScope has the lowest median runtime at every size that all compared simulators completed: 1.70x faster than Stim on 1024-qubit random Clifford circuits and 1.93x-3.31x faster on noisy surface-code memories (11.59 s vs 22.62 s at d=20, 618.8 s vs 1741.5 s at d=70). It was the only one to finish d=100 within the limits. The margin over Stim is modest, a factor of 2-3, not an order of magnitude.

**Why tier A:** Written by the FaultScope authors (first-party), but the benchmark scripts are in the repository's paper_benchmarks directory and the paper lists the CPU, OS, kernel, Python and every simulator's version.

## Use it when

- You sample millions of shots from large Clifford or surface-code circuits
- You want per-component sensitivities (error attribution) from the same shots, which it adds for under 1% extra runtime

## Skip it when

- Stim already fits your time budget: the gain is 2-3x, not an order of magnitude
- The AGPL license is a problem for your project
- You need non-Clifford simulation

## How it is fast

Circuits are compiled once into symbolic measurement outcomes and a column-packed stabilizer tableau, so each gate is a few word-wide XORs across 64 shots at a time; allocation is avoided with dense ids, preallocated buffers and reuse of compiled samplers, and output is produced directly in the decoder's layout.

## What it costs

- AGPL-3.0 license
- Only uniform depolarizing channels and exactly representable one-qubit Pauli mixtures for DEM sampling

## Problems with the evidence

- First-party benchmark by FaultScope's authors
- Timings include parsing and circuit construction in each simulator's Python API, not only the sampling kernel
- Pre-print from September 2026; Stim is the de facto tool and has been measured more widely

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> We introduce FaultScope, a classical simulator for quantum error correction circuits, implemented in Rust with a Python interface.
>
> — [arxiv.org/html/2610.41528v1](https://arxiv.org/html/2610.41528v1)

> FaultScope achieves the lowest observed median runtime at every circuit size with a completed comparison. For random Clifford circuits with 1024 qubits and 64 layers, it achieves a median speedup of 1.70 × 1.70\times over Stim across matched instances.
>
> — [arxiv.org/html/2610.41528v1](https://arxiv.org/html/2610.41528v1)

> FaultScope has the lowest observed median runtime at all 11 distances with a completed comparison, with speedups over Stim ranging from 1.93 × 1.93\times to 3.31 × 3.31\times . At d = 20 d=20 , the noisy circuit median runtimes are 11.59 s for FaultScope and 22.62 s for Stim, corresponding to a speedup of 1.95 × 1.95\times .
>
> — [arxiv.org/html/2610.41528v1](https://arxiv.org/html/2610.41528v1)

> At d = 70 d=70 , FaultScope and Stim take 618.8 s and 1741.5 s, respectively. FaultScope is the only simulator to complete the d = 100 d=100 circuit, taking 2043.1 s.
>
> — [arxiv.org/html/2610.41528v1](https://arxiv.org/html/2610.41528v1)

> Processor (all experiments) Intel Xeon 6986P-C; 24 physical cores and 48 logical CPUs exposed to the host Host environment Debian 12; kernel 6.1.0-18-amd64 ; Python 3.12.14
>
> — [arxiv.org/html/2610.41528v1](https://arxiv.org/html/2610.41528v1)

> Stim 1.16.0; Qiskit 2.5.0; Aer 0.17.2; Cirq 1.6.1; QuantumClifford 0.11.5; Julia 1.12.6; SymFT 0.1.1 FaultScope (all experiments) 0.2.11
>
> — [arxiv.org/html/2610.41528v1](https://arxiv.org/html/2610.41528v1)

> The timed interval includes input parsing, circuit construction in each simulator’s representation, any required transpilation or sampler compilation, generation of 1,000,000 shots, and conversion and aggregation of the measurement records.
>
> — [arxiv.org/html/2610.41528v1](https://arxiv.org/html/2610.41528v1)

> FaultScope is a stabilizer circuit simulator for quantum error correction, with a Rust core and a Python API.
>
> — [github.com/yuguoshao/FaultScope/blob/4a486e0d741316103470c344a99aa6…](https://github.com/yuguoshao/FaultScope/blob/4a486e0d741316103470c344a99aa692f33d7116/README.md)

> | `fig2a_random_clifford.py` | Six simulators; 16, 32, 64, 128, 256, 512, 1024 qubits; three noiseless depth-64 circuits per size; 1,000,000 shots | Fig. 2(a) |
>
> — [github.com/yuguoshao/FaultScope/blob/4a486e0d741316103470c344a99aa6…](https://github.com/yuguoshao/FaultScope/blob/4a486e0d741316103470c344a99aa692f33d7116/paper_benchmarks/README.md)

</details>
