# Quantum circuit simulation

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Stim (C++) for stabilizer/QEC sampling, Qiskit Aer for state vectors.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**FaultScope (stabilizer simulator for quantum error correction)**](yuguoshao-faultscope.md) | Rust stabilizer simulator for quantum error correction; in its paper 1.7x faster than Stim on large random Clifford circuits and 1.9-3.3x on noisy surface codes, and the only one to finish d=100. | A | ✅ Holds up |
| [**scpn-quantum-engine (Rust XY-Hamiltonian kernels for scpn-quantum-control)**](anulum-scpn-quantum-control.md) | Rust Hamiltonian construction for Kuramoto-XY models: ~100x faster than Qiskit on tiny systems, ~2x at 12 qubits, after the project retracted a cold-start '5401x'. | A | ✅ Holds up |
| [**Cqlib (quantum computing SDK with a Rust core)**](cq-lib-cqlib.md) | Rust-core quantum SDK; 26x faster gradients than Qiskit's ReverseEstimatorGradient and 3.2x PennyLane up to 12 qubits, but PennyLane wins at 14-16 qubits. | C | 🟡 Holds up in part |
| [**fusion-blossom (parallel MWPM decoder for quantum error correction)**](yuewuo-fusion-blossom.md) | Exact MWPM decoder that splits the decoding graph across threads, reaching 95 ns per defect on 64 threads, though its authors say single-threaded PyMatching V2 is 5x to 20x faster. | C | 🟡 Holds up in part |
| [**LogosQ (quantum circuit simulation library)**](zazabap-logosq.md) | Rust quantum simulator whose 120-900x QFT wins come from swapping the circuit for an FFT or MPS shortcut; on VQE it is 2-5x faster than Qiskit and only on par with Yao.jl and Q#. | C | 🟡 Holds up in part |
