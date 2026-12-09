# Qiskit LightSABRE (Rust SABRE qubit layout and routing pass)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Quantum circuit compilers and transpilers](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust core with a Python API (also a C API)` · `Apache-2.0` · 🟢 active

> Qiskit's Rust LightSABRE router is about 200x faster than the 2022 Python version on one chart, mixing the Rust port, O(1) relative scoring and parallel trials.

| | |
|---|---|
| **Beats** | Qiskit's own SabreSwap/SabreLayout in qiskit-terra 0.20.1, the last pure-Python version (released with the release-valve fix), and the original SABRE of Li et al. (2018) for circuit quality |
| **Claimed result** | SABRE in Qiskit 1.2.0 approximately 200 times faster than in Qiskit 0.20.1 (chart, one 50q QV circuit, 20 layout and 20 routing trials for versions >= 0.23); average decrease of 18.9% in CNOT count vs original SABRE |
| **Workload** | Layout and routing of a 50-qubit Quantum Volume circuit onto 57-qubit heavy-hex connectivity, 100 runs per Qiskit release from 0.20.1 to 1.2.0; quality on the original SABRE benchmark circuits; scaling on Bernstein-Vazirani circuits up to 19,998 qubits on a 142x142 grid. |
| **Metric** | time (pass runtime across releases) and CNOT count |
| **Hardware** | AMD Ryzen Threadripper 3970X |
| **OS** | Linux 6.10.3 |
| **Toolchain** | Python 3.9.9; qiskit-terra 0.20.1 to Qiskit 1.2.0 |
| **Measured** | 2024-09 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows (PyPI wheels) |
| **Install** | pip install qiskit (SabreLayout/SabreSwap run by default in transpile) |
| **Links** | [repository](https://github.com/Qiskit/qiskit) · [documentation](https://arxiv.org/abs/2409.08368) · [benchmark](https://arxiv.org/html/2409.08368v1) |

## Verdict

The IBM paper (arXiv 2409.08368) says SABRE in Qiskit 1.2.0 is approximately 200 times faster than in Qiskit 0.20.1, but that figure is read from a chart of one 50-qubit Quantum Volume circuit on a 57-qubit heavy-hex map. The 200x also bundles several changes. Part of the pass moved to Rust in 0.22, and 0.23 added relative scoring, which cuts the cost of choosing each swap from Θ(|F|²) to Θ(|F|) in the front-layer size. Later versions also run 20 layout and 20 routing trials in parallel across threads. The paper credits Rust as the main driver, but Rust's share and the algorithmic share are not separated, and the baseline is a 2022 release. On circuit quality, the paper reports an average 18.9% fewer CNOTs than the original SABRE, using more trials. No timing against other compilers such as tket is reported. The speedup is real and is now Qiskit's default, but the 200x is not a measured Rust-versus-Python ratio.

**Why tier D:** First-party; the 200x is read off a chart of one circuit on a Threadripper 3970X, with trial counts given but no table of timings.

## Use it when

- Transpiling large circuits (thousands of qubits, millions of gates) to constrained hardware connectivity
- Circuits with control flow or targets with disjoint connectivity graphs

## Skip it when

- You need optimal or depth-minimal routing; SABRE is a heuristic and its default objective is swap count

## How it is fast

It ports the pass to Rust and scores each candidate swap by the O(1) change it makes to the heuristic rather than recomputing the whole front layer and extended set. It also runs independent layout and routing trials in parallel threads and keeps the best.

## What it costs

- Default trial counts trade runtime for fewer swaps

## Problems with the evidence

- First-party, chart-only speedup on one circuit
- Speedup bundles algorithmic changes and multithreading with the Rust port
- Old baseline (qiskit-terra 0.20.1, 2022)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Through iterative development within Qiskit, primarily using the Rust programming language, we have achieved a version of the algorithm in Qiskit 1.2.0 that is approximately 200 times faster than the implementation in Qiskit 0.20.1, which already introduced key improvements like the release valve mechanism.
>
> — [arxiv.org/html/2409.08368v1](https://arxiv.org/html/2409.08368v1)

> FIG. 8a: First parts of SABRE ported to Rust was at 0.22.4, resulting in a significant runtime improvement. From 0.20.1 to 1.2.0, SABRE became approximately 200 times faster.
>
> — [arxiv.org/html/2409.08368v1](https://arxiv.org/html/2409.08368v1)

> All data was generated using 4 iterations, and for Qiskit-terra versions >= 0.23, 20 layout and 20 routing trials were run, targeting a 50q QV circuit with 57 qubit heavy-hex connectivity. The tests were conducted on Python 3.9.9 using an AMD Ryzen Threadripper 3970x running Linux 6.10.3.
>
> — [arxiv.org/html/2409.08368v1](https://arxiv.org/html/2409.08368v1)

> Other releases of highlight are 0.23 introduced multiple trials described in II.0.2 and also the relative scoring described in II.0.1 .
>
> — [arxiv.org/html/2409.08368v1](https://arxiv.org/html/2409.08368v1)

> The computational complexity of choosing the best swap in LightSABRE is thus Θ ⁡ ( | F | ) \Theta(\lvert F\rvert) , where the scaling comes only from the number of candidate swaps.
>
> — [arxiv.org/html/2409.08368v1](https://arxiv.org/html/2409.08368v1)

> To ameliorate this impact the LightSABRE algorithm introduces multiple trials where the algorithm is run multiple times in parallel using different random number generator seeds for each trial.
>
> — [arxiv.org/html/2409.08368v1](https://arxiv.org/html/2409.08368v1)

> The key result of our enhancements is the substantial improvement in runtime, driven primarily by the transition to Rust, which has allowed us to optimize performance at a fundamental level.
>
> — [arxiv.org/html/2409.08368v1](https://arxiv.org/html/2409.08368v1)

> The results demonstrate a significant reduction in the number of CNOT gates, with an average decrease of 18.9% across the benchmark circuits.
>
> — [arxiv.org/html/2409.08368v1](https://arxiv.org/html/2409.08368v1)

> done because by default the pass will run parallel seed trials with different random seeds for selecting the random initial layout and then selecting the routed output which results in the least number of swap gates needed.
>
> — [github.com/Qiskit/qiskit/blob/948970185fa7793826e15e53485fd48bb443e…](https://github.com/Qiskit/qiskit/blob/948970185fa7793826e15e53485fd48bb443e0a0/qiskit/transpiler/passes/layout/sabre_layout.py)

> The C API is designed to provide direct access to Qiskit's internal data model (which is written in Rust).
>
> — [github.com/Qiskit/qiskit/blob/948970185fa7793826e15e53485fd48bb443e…](https://github.com/Qiskit/qiskit/blob/948970185fa7793826e15e53485fd48bb443e0a0/README.md)

</details>
