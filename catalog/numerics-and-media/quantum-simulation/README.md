# Quantum circuit simulation

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Stim (C++) for stabilizer/QEC sampling, Qiskit Aer for state vectors.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**FaultScope (stabilizer simulator for quantum error correction)**](yuguoshao-faultscope.md) | Rust stabilizer simulator for quantum error correction; in its paper 1.7x faster than Stim on large random Clifford circuits and 1.9-3.3x on noisy surface codes, and the only one to finish d=100. | A | ✅ Holds up |
| [**LogosQ (quantum circuit simulation library)**](zazabap-logosq.md) | Rust quantum simulator whose 120-900x QFT wins come from swapping the circuit for an FFT or MPS shortcut; on VQE it is 2-5x faster than Qiskit and only on par with Yao.jl and Q#. | C | 🟡 Holds up in part |
