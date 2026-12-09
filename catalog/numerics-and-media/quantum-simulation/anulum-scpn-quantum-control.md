# scpn-quantum-engine (Rust XY-Hamiltonian kernels for scpn-quantum-control)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Quantum circuit simulation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, rayon)` · `AGPL-3.0-or-later` · 🟢 active

> Rust Hamiltonian construction for Kuramoto-XY models: ~100x faster than Qiskit on tiny systems, ~2x at 12 qubits, after the project retracted a cold-start '5401x'.

| | |
|---|---|
| **Beats** | Qiskit SparsePauliOp: knm_to_hamiltonian(K, omega).to_matrix(), warmed up |
| **Claimed result** | Dense XY Hamiltonian, Rust vs Qiskit p50: L=4 2.79 µs vs 269.5 µs (96.5×), L=8 23.1 µs vs 779.0 µs (33.7×), L=10 3.35×, L=12 42.2 ms vs 93.0 ms (2.20×); the earlier '5401×' was a cold-start artefact |
| **Workload** | Building the dense 2^L x 2^L XY Hamiltonian of a Kuramoto coupling matrix (L = 4 to 12 qubits) |
| **Metric** | p50 latency over 8-200 repeats after warm-up, pinned to one core |
| **Hardware** | Intel Core i5-11600K @ 3.90 GHz, pinned to one core (12 logical CPUs) |
| **OS** | Linux 6.17 (glibc 2.39) |
| **Toolchain** | Python 3.12.3; Rust release profile opt-level 3, fat LTO, codegen-units 1 |
| **Measured** | 2026-06-23 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython wheels |
| **Install** | pip install scpn-quantum-engine |
| **Links** | [repository](https://github.com/anulum/scpn-quantum-control) · [documentation](https://pypi.org/project/scpn-quantum-engine/) · [benchmark](https://github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2acdd244698a5bd57a2/docs/native_speedup_benchmark.md) |

## Verdict

The current claim is modest and backed by a committed, pinned-core baseline: the Rust dense-Hamiltonian kernel is 96.5x faster than Qiskit at L=4 (2.79 µs vs 269.5 µs), falling to 3.35x at L=10 and 2.20x at L=12 (42.2 ms vs 93.0 ms), where the dense fill dominates. The project retired its earlier '5401× faster than Qiskit' headline as a cold-start artefact of an un-warmed Qiskit first call, and marks the numbers as a local regression guard. The README's method table, measured on a different 'AMD Ryzen' machine, shows a larger gap for 'Rust Hamiltonian + numpy eigh' vs plain eigh (30 ms vs 164 ms at n=8, ~5 s vs 26.8 s at n=12) than the construction kernel can explain, although it says eigh is the bottleneck in all cases; and the large-n row is an estimate.

**Why tier A:** First-party, with a public harness, committed JSON baseline including CPU model, pinned core, release profile (fat LTO, codegen-units=1), commit, Python version, load average and parity checks; the host was loaded (load average ~4.2-6.3) and the project says the numbers are environment-dependent.

## Use it when

- You build many small XY Hamiltonians in a loop (parameter sweeps at 4-8 qubits)

## Skip it when

- Your systems are 10+ qubits: the gain falls to 2-3x and diagonalization dominates
- AGPL-3.0 is not acceptable for your project (a commercial licence is offered)

## How it is fast

Fills the dense float64 XY Hamiltonian directly from the coupling matrix instead of building a SparsePauliOp and converting it with to_matrix().

## What it costs

- Tied to the scpn-quantum-control model family, not a general Qiskit accelerator

## Problems with the evidence

- Absolute gains at small L are microseconds per call
- The production wrapper's float64 -> complex128 cast is excluded from the comparison and dominates at large L
- Measured on a loaded host; the project marks the numbers as not a production claim

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | L=4 (16×16)     | 2.79 µs    | 269.5 µs   | 96.5× | ✓ | | L=8 (256×256)   | 23.1 µs    | 779.0 µs   | 33.7× | ✓ | | L=10 (1024×1024)| 635.3 µs   | 2131.3 µs  | 3.35× | ✓ | | L=12 (4096×4096)| 42.2 ms    | 93.0 ms    | 2.20× | ✓ |
>
> — [github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2a…](https://github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2acdd244698a5bd57a2/docs/native_speedup_benchmark.md)

> The earlier "5401×" figure was a cold-start artefact: an un-warmed Qiskit first-call timed at ~20.9 ms.
>
> — [github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2a…](https://github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2acdd244698a5bd57a2/docs/native_speedup_benchmark.md)

> workstation (i5-11600K @ 3.90 GHz), pinned to one core for tight samples:
>
> — [github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2a…](https://github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2acdd244698a5bd57a2/docs/native_speedup_benchmark.md)

> 11th Gen Intel(R) Core(TM) i5-11600K @ 3.90GHz
>
> — [github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2a…](https://github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2acdd244698a5bd57a2/benchmarks/baselines/native_speedup.json)

> 2026-06-23T02:22:05Z
>
> — [github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2a…](https://github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2acdd244698a5bd57a2/benchmarks/baselines/native_speedup.json)

> | Exact diagonalisation (numpy eigh) | 0.1 ms | 164 ms | 26.8 s | OOM (32 GB) |
>
> — [github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2a…](https://github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2acdd244698a5bd57a2/README.md)

> | Rust Hamiltonian + numpy eigh | 0.02 ms | 30 ms | ~5 s | ~2 min (est.) |
>
> — [github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2a…](https://github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2acdd244698a5bd57a2/README.md)

> Measured on Ubuntu 24.04, AMD Ryzen, 32 GB RAM. Rust speedup applies to Hamiltonian construction only; the eigh bottleneck is LAPACK in all cases.
>
> — [github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2a…](https://github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2acdd244698a5bd57a2/README.md)

> | System | Rust kernel p50 | Qiskit p50 | Speedup (p50) | Parity |
>
> — [github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2a…](https://github.com/anulum/scpn-quantum-control/blob/7d894be7b5696421d879c2acdd244698a5bd57a2/docs/native_speedup_benchmark.md)

</details>
