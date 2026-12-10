# Domain scientific simulators (ecology, neuroscience, particle transport)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** The field's reference simulator (e.g. necsim, Brian2, NEST, or the published C/C++/Fortran code).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ML-Rules 3 (rule-based simulator for dynamic compartments)**](git-informatik-uni-rostock-de-mosi-ml-rules3-official.md) | Rust rewrite of the ML-Rules cell-biology simulator that ran a fission-yeast benchmark in 0.124 s against 12.4 s for the Java ML-Rules 2. | A | ✅ Holds up |
| [**mwa_hyperbeam (MWA primary beam model)**](mwatelescope-mwa-hyperbeam.md) | Rust (with Python, C and CUDA interfaces) implementation of the MWA FEE primary beam; about 7-10x faster than the Python mwa_pb and far lighter on memory in its authors' table. | C | ✅ Holds up |
| [**SCPN Fusion Core (tokamak plasma simulation toolkit with optional Rust kernels)**](anulum-scpn-fusion-core.md) | A research tokamak-simulation toolkit whose Rust kernels are opt-in; its one stated Rust speedup is 2.1x over its own NumPy kernel on a small runaway-electron case. | C | ✅ Holds up |
| [**SEUIF97 (IAPWS-IF97 water and steam properties)**](thermalogic-rustseuif97.md) | IAPWS-IF97 steam-table library that computes water properties 3-7x faster than CoolProp IF97. | C | ✅ Holds up |
| [**AirScout-RS (Rust port of the AirScout aircraft-scatter predictor)**](hamradioonline-airscout-rs.md) | A Rust port of the C# AirScout ham-radio app whose UI starts 35x sooner but whose propagation and elevation core runs 2.4-16x slower than .NET 8. | A | 🟡 Holds up in part |
| [**CBET laser-plasma simulator rewritten in Rust ("Rewrite it in Rust" case study, against its C++ and MATLAB versions)**](arxiv-org-abs-2410-19146.md) | Academic port of a laser-plasma ray-tracing simulator from C++ to Rust that ran 1.6-5.6x faster, though the two codes differ in data layout and execute 4x different branch and store counts. | C | 🟡 Holds up in part |
| [**lambert-bate**](jack-dinsmore-lambert-bate.md) | Universal-variables Lambert's-problem solver in Rust, 36 ms vs 2,700 ms for 10,000 solves against the pure-Python lamberthub 0.1. | C | 🟡 Holds up in part |
| [**necsim-rust / rustcoalescence (parallel neutral biodiversity simulation)**](juntyr-necsim-rust.md) | Rust rewrite of the necsim biodiversity simulator; the plain port is only slightly ahead of C++ necsim, and the 48-hours-to-1-hour gains come from new event-skipping and parallel algorithms. | C | 🟡 Holds up in part |
| [**ramu_rs (Rust re-implementation of the Ramulator DRAM simulator)**](shenjiangqiu-ramu-rs.md) | Early Rust port of the Ramulator DRAM simulator that its author timed at 13 s against Ramulator's 156 s on one DDR4 read trace. | C | 🟡 Holds up in part |
| [**SCPN Control (plasma-control research toolkit with optional Rust kernels)**](anulum-scpn-control.md) | A research plasma-control toolkit whose Rust Kuramoto kernel, run on all cores, is only 0.9x-2.5x faster than single-threaded NumPy at realistic sizes. | C | 🟡 Holds up in part |
| [**Posidonius (N-body code with tidal effects)**](marblestation-posidonius.md) | Rust N-body code for tidal evolution of planetary systems; its 2017 paper reports it six times faster than the Fortran Mercury-T it reimplements, with no published timings. | D | 🟡 Holds up in part |
| [**QArray (constant-capacitance quantum-dot array simulator, Rust and JAX cores)**](b-vanstraaten-qarray.md) | Quantum-dot charge-stability simulator with Rust and JAX cores; an order of magnitude or more faster than brute-force constant-capacitance solving, mostly thanks to its algorithm. | D | 🟡 Holds up in part |
| [**ten-minute-physics-rs (Rust/WASM ports of the Ten Minute Physics demos)**](lucas-schuermann-ten-minute-physics-rs.md) | Rust/WebAssembly ports of Matthias Müller's Ten Minute Physics demos, which the author says often run about 3x faster than the JavaScript originals in Chrome. | D | 🟡 Holds up in part |
