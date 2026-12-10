# Numerics and media

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Linear algebra](linear-algebra/README.md)

**The default:** nalgebra and ndarray.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**la-stack (fixed-dimension stack-allocated linear algebra)**](linear-algebra/acgetchell-la-stack.md) | Small fixed-dimension f64 linear algebra on stack arrays, with LU, LDLT and certified determinants; 1.3x to 3.2x faster than nalgebra's SMatrix for LU solves up to D=8. | A | ✅ Holds up |
| [**nalgebra with SIMD AoSoA types (f32x4/f32x8/f32x16)**](linear-algebra/dimforge-nalgebra.md) | nalgebra's generic SIMD AoSoA types (Vector3<f32x4> and friends) ran 2x to 4x faster than plain f32 nalgebra on batched math in a 2020 benchmark, on par with ultraviolet. | A | ✅ Holds up |
| [**CFAVML (SIMD vector math, against ndarray with OpenBLAS and SimSIMD)**](linear-algebra/chillfish8-cfavml.md) | no_std SIMD vector math: ties OpenBLAS on dot, 2.4-3.7x ndarray on distances and sums, but SimSIMD wins on cosine. | C | ✅ Holds up |
| [**glam (SIMD 3D math types)**](linear-algebra/bitshifter-glam-rs.md) | 3D math library with SIMD-backed Vec4/Mat4/Quat; 2-12x faster than nalgebra on matrix and transform ops, slower on some vector ops. | A | 🟡 Holds up in part |
| [**OxiBLAS**](linear-algebra/cool-japan-oxiblas.md) | Pure-Rust BLAS/LAPACK that runs GEMM at 92-120% of OpenBLAS on one Apple M3 core; its bigger multi-thread wins come from OpenBLAS scaling poorly onto efficiency cores. | A | 🟡 Holds up in part |
| [**ultraviolet (scalar and SoA "wide" graphics math)**](linear-algebra/fu5ha-ultraviolet.md) | Non-generic graphics math with scalar and SoA "wide" types; 1.5-17x faster than nalgebra on matrix inverse and determinant, about even elsewhere. | A | 🟡 Holds up in part |
| [**vek (generic 2D-4D game math)**](linear-algebra/yoanlcq-vek.md) | Generic 2D-4D math for game engines; 1.2-4x faster than nalgebra on 4x4 determinant, inverse, multiply and transforms in mathbench, even elsewhere. | A | 🟡 Holds up in part |
| [**faer (dense linear algebra)**](linear-algebra/sarah-quinones-faer-rs.md) | Pure-Rust dense linear algebra; 5-13x faster than nalgebra on large decompositions, about even on matmul and slower on tiny matrices. | C | 🟡 Holds up in part |
| [**iter_num_tools (linspace and numeric range iterators)**](linear-algebra/conradludgate-iter-num-tools.md) | linspace/logspace/arange iterators for floats that beat itertools-num by about 1.8x but are level with a hand-written std map. | C | 🟡 Holds up in part |
| [**micro_ndarray (minimal n-dimensional array)**](linear-algebra/tudbut-micro-ndarray.md) | Dependency-free n-dimensional array that is slower than ndarray in 2D to 4D and only wins in 7D against ndarray's dynamic-dimension path with a different loop body. | C | 🟡 Holds up in part |
| [**numeris**](linear-algebra/ssmichael1-numeris.md) | no_std numerics library whose small-matrix QR, SVD and eigendecompositions beat nalgebra by 1.5-2.5x, while nalgebra keeps the edge on matmul, LU and Cholesky. | C | 🟡 Holds up in part |
| [**Rust kernels for the Python Tensor Toolbox (pyttb), Sandia study, against Python loops, Numba and pyttb's NumPy code**](linear-algebra/arxiv-org-abs-2510-01495.md) | Study of Rust extension kernels for pyttb: 100x+ over pure-Python loops but level with Numba, and about 10x over pyttb's NumPy sparse tensor-times-vector, figures only. | D | 🟡 Holds up in part |
| [**cgmath (computer graphics math)**](linear-algebra/rustgd-cgmath.md) | Graphics math library with 2D-4D types; 17x faster than nalgebra on 4x4 determinant but 1.8-3.2x slower on 3x3 and transform ops in mathbench. | A | ❌ Doesn't hold up |
| [**SciRS2 (SciPy-style scientific computing in pure Rust)**](linear-algebra/cool-japan-scirs.md) | Large pure-Rust SciPy-style library whose README speedup table (1.15x to 30x) never names what it was compared against. | D | ❌ Doesn't hold up |
| [**spaceform (SIMD 3D math, against cgmath)**](linear-algebra/sparkypotato-spaceform.md) | SIMD 3D math library whose 'blows cgmath out of the water' table times loop-invariant work at about one cycle per op. | D | ❌ Doesn't hold up |

## [Automatic differentiation](automatic-differentiation/README.md)

**The default:** num-dual (forward-mode dual numbers).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**echidna (automatic differentiation: forward, reverse, bytecode tape, Taylor)**](automatic-differentiation/entrolution-echidna.md) | Rust AD library with an Adept-style reverse tape; about 1.8x faster than ad_trait's reverse mode on Rosenbrock gradients, and 13x faster than forward-mode num-dual at 100 inputs. | C | 🟡 Holds up in part |

## [Differential equations](differential-equations/README.md)

**The default:** SUNDIALS CVODE/IDA through bindings, or SciPy solve_ivp.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**diffsol (ODE and DAE solvers)**](differential-equations/martinjrobins-diffsol.md) | Pure-Rust ODE/DAE solver library with BDF and SDIRK methods; roughly SUNDIALS-speed on small stiff problems, faster on large heat2d grids, up to 2 times slower on others. | C | 🟡 Holds up in part |

## [Interpolation and spline curves](interpolation-and-splines/README.md)

**The default:** The splines and bspline crates.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**NeoPDF (parton distribution function interpolation)**](interpolation-and-splines/qcdlab-neopdf.md) | Rust PDF interpolation library with an LHAPDF-compatible API; in its paper at least 5x faster per interpolation than LHAPDF with identical results, 2.5x+ faster set loading and half-size files. | C | ✅ Holds up |
| [**enterpolation (B-spline sampling)**](interpolation-and-splines/nicolasklenert-enterpolation.md) | Generic linear, Bezier and B-spline interpolation; about 3x faster than the bspline crate only with compile-time-sized curves, slightly slower with Vec-backed ones. | C | 🟡 Holds up in part |

## [Numerical optimization and LP/MILP solvers](optimization-solvers/README.md)

**The default:** argmin for nonlinear optimization; HiGHS (via the highs crate) for LP/MILP.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**botorch-rust (BoTorch-compatible Bayesian optimization with a native Rust backend)**](optimization-solvers/m-colley-botorch-rust.md) | A Rust reimplementation of BoTorch's API that runs small Bayesian-optimization loops tens of times faster, converging to BoTorch's speed as the GP grows. | A | ✅ Holds up |
| [**Clarabel (interior-point conic optimization solver)**](optimization-solvers/oxfordcontrol-clarabel-rs.md) | Rust interior-point conic solver (CVXPY's LP/SOCP default); in its paper fastest on QP sets, 15x ahead of ECOS and 33x of MOSEK on Maros-Meszaros, but behind Gurobi/MOSEK on some LP and cone sets. | A | ✅ Holds up |
| [**ddo (decision-diagram optimization framework)**](optimization-solvers/xgillard-ddo.md) | Rust decision-diagram branch-and-bound framework; independently measured at about 2x faster than DD-suite's C++ builder, whose Python twin is another 5-6x slower. | B | ✅ Holds up |
| [**Basin (numerical optimization)**](optimization-solvers/jolars-basin.md) | Pure-Rust optimization library modelled on argmin; 1.3-5x faster on scalar solves and 3.5x on dense BFGS in its author's benchmarks, level on L-BFGS. | C | ✅ Holds up |
| [**cvxgenrust (CVXPY-to-Rust custom solver generator using Clarabel)**](optimization-solvers/dxogrp-cvxgenrust.md) | Generates Rust solver crates from parameterized CVXPY problems; median 2.7x (Python) to 6.3x (Rust) faster than direct CVXPY solves, on par with CVXPYgen's C code. | C | ✅ Holds up |
| [**apex-solver (nonlinear least squares for pose graphs, SLAM and bundle adjustment)**](optimization-solvers/amin-abouee-apex-solver.md) | Rust nonlinear least-squares solver for SLAM and bundle adjustment; beat Ceres on two of four BAL problems but was slower on the rest and on most pose graphs. | A | 🟡 Holds up in part |
| [**microlp (LP/MILP solver)**](optimization-solvers/specy-microlp.md) | Pure-Rust LP/MILP solver (a fork of minilp) that beats HiGHS on small LPs and some MILPs in its own suite, but loses on harder MILPs and to SCIP. | C | 🟡 Holds up in part |
| [**TRust-BO (trust-region Bayesian optimization with an MLP-ensemble surrogate in Rust)**](optimization-solvers/k092203-trust-bo.md) | A CPU-only TuRBO variant with a neural-ensemble surrogate; its 5-10x speed over BoTorch is optimizer overhead on synthetic functions, from a different surrogate rather than from Rust. | C | 🟡 Holds up in part |
| [**Optimization Engine (OpEn, embedded nonconvex optimization solver)**](optimization-solvers/alphaville-optimization-engine.md) | Rust PANOC-based solver for embedded nonconvex optimization; 1.4 ms vs IPOPT's 8.2 ms on one small example in its 2020 paper, without hardware or matched accuracy. | D | 🟡 Holds up in part |
| [**globalopt (Rust translation of the 1989 GlobalMinimum Bayesian optimizers)**](optimization-solvers/audrism-globalopt.md) | Rust port of Mockus's 1989 GlobalMinimum optimizers that ran up to 12x slower than the wrapped Fortran until a translation bug was fixed, and only reaches near parity afterwards. | C | ❌ Doesn't hold up |
| [**haru_cmaes (CMA-ES optimizer, against the cmaes crate and Hansen's purecma)**](optimization-solvers/maulberto3-haru-cmaes.md) | CMA-ES crate whose 3.6x and 525x claims time a diagonal f32 run against full-covariance f64 and a Python process launch. | C | ❌ Doesn't hold up |
| [**hungarian (Kuhn-Munkres assignment solver)**](optimization-solvers/nwtnni-hungarian.md) | Hungarian-algorithm assignment solver whose own README says the pathfinding crate is significantly faster (2x to 16.5x in its table) and recommends using that instead. | C | ❌ Doesn't hold up |

## [SAT and SMT solvers](sat-and-smt-solvers/README.md)

**The default:** Z3 (or cvc5) for SMT; CaDiCaL or MiniSat for SAT.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**STLSat (Signal Temporal Logic satisfiability checker)**](sat-and-smt-solvers/zamponimarco-stlsat.md) | Sound Rust tableau (plus SMT and FOL engines) for STL satisfiability; 100x faster than the Python STLTree on small requirement sets but times out on the largest ones STLTree solves. | C | 🟡 Holds up in part |
| [**Sundance (proof-producing SMT solver for program verification)**](sat-and-smt-solvers/yaspar-org-sundance-smt.md) | Small Rust SMT solver that always emits proofs; beats proof-producing Z3 and cvc5 at 1 s budgets on Verus queries, but default Z3 solves 99.8% to its 90%. | C | 🟡 Holds up in part |
| [**rlfsc (LFSC proof checker)**](sat-and-smt-solvers/alex-ozdemir-rlfsc.md) | Rust re-implementation of the LFSC proof checker that tokenizes faster but checks proofs about 30% slower than the C++ original. | C | ❌ Doesn't hold up |

## [OWL and description-logic reasoners](ontology-reasoners/README.md)

**The default:** Konclude (C++) from the command line, or HermiT (Java) through the OWL API.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Kobayashi-MaRust (KM, agent-written OWL 2 DL reasoner)**](ontology-reasoners/bio-ontology-research-group-kobayashi-marust.md) | Agent-written Rust OWL 2 DL reasoner; half Konclude's single-core total time on the ORE 2015 corpus it was tuned on, about 1.2x faster on the held-out half. | C | 🟡 Holds up in part |
| [**Horned-OWL (OWL2 ontology library)**](ontology-reasoners/phillord-horned-owl.md) | Rust OWL2 library that claims a preliminary 20-40x speedup over the Java OWL API on large ontologies, without published workload numbers. | D | 🟡 Holds up in part |
| [**reasonable (OWL 2 RL reasoner in Rust)**](ontology-reasoners/gtfierro-reasonable.md) | Rust OWL 2 RL materializer for Brick models, claimed about 7x faster than Allegro and 38x faster than Python OWL-RL in a 2020 chart. | D | 🟡 Holds up in part |

## [Forward-chaining rule engines](rule-engines/README.md)

**The default:** CLIPS (C) or Drools (Java).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**modus_ponens (forward-chaining inference engine generator)**](rule-engines/gitlab-com-enriquepablo-modus-ponens.md) | Generator of PEG-based forward-chaining engines claiming 4 orders of magnitude over CLIPS at 200,000 rules; the CLIPS benchmark's rules contain an unformatted placeholder and never fire. | C | 🟡 Holds up in part |

## [Computer algebra](computer-algebra/README.md)

**The default:** Mathematica or SymPy; FLINT for polynomial arithmetic and FORM for large expressions.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Symbolica (computer algebra system)**](computer-algebra/symbolica-dev-symbolica.md) | Rust computer algebra system; a 7-variable polynomial GCD took 2 s vs 89 s in Mathematica and over an hour in SymPy; beat FLINT in 179 of 291 cases but trails it on exact division. | B | ✅ Holds up |
| [**algpath (certified homotopy path tracking)**](computer-algebra/gitlab-inria-fr-numag-algpath.md) | Rust certified homotopy path tracker; minutes-to-hours faster than Macaulay2's certified tracker and within a few times the step count of uncertified HomotopyContinuation.jl. | C | ✅ Holds up |
| [**latred (parallel LLL lattice basis reduction)**](computer-algebra/etairi-latred.md) | Multithreaded LLL reduction in Rust: seconds where fplll takes hours, and 3x to 40x faster than BLASter. | C | ✅ Holds up |
| [**cyclotomic (exact cyclotomic field arithmetic)**](computer-algebra/cyclotomicfields-cyclotomic.md) | Rust cyclotomic field arithmetic; 4.2-6.4x faster than GAP on character-table tensor decompositions when its table preparation is left out of the timing. | C | 🟡 Holds up in part |
| [**kostka (Ehrhart polynomials of Gelfand-Tsetlin polytopes)**](computer-algebra/peralexandersson-kostka.md) | Rust tool computing Gelfand-Tsetlin Ehrhart polynomials in milliseconds where OSCAR/polymake took minutes, thanks to a reciprocity-based algorithm. | C | 🟡 Holds up in part |
| [**lrcalc-rs (Littlewood-Richardson calculator)**](computer-algebra/peralexandersson-lrcalc-rs.md) | Drop-in Rust lrcalc replacement that runs at parity with Buch's C library on ordinary LR coefficients and wins only on new Kostka and stretched-coefficient algorithms. | C | 🟡 Holds up in part |
| [**rssn-advanced (JIT evaluation)**](computer-algebra/apich-organization-rssn-advanced.md) | Symbolic expression engine with a Cranelift JIT; evaluates expressions 1.5-43x faster than NumPy by fusing them into one loop, unmeasured against numexpr or Numba. | C | 🟡 Holds up in part |
| [**square-rulerpack (SIQS integer factoring with a Rust engine for Python)**](computer-algebra/oppressionslayer-square-rulerpack.md) | Self-initialising quadratic sieve with a Rust engine for Python; factors 60-digit semiprimes in under a second where sympy.factorint takes minutes. | C | 🟡 Holds up in part |
| [**wigners (Wigner 3j / Clebsch-Gordan coefficients)**](computer-algebra/luthaf-wigners.md) | Pure-Rust Wigner 3j and Clebsch-Gordan coefficients, 30x to 40x faster than wigner-symbols and far faster than SymPy for small j, but behind a C++ library at small j and behind wigxjpf at large j. | C | 🟡 Holds up in part |

## [Software floating point](soft-float/README.md)

**The default:** Berkeley SoftFloat 3e (C).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**compiler-builtins integer/float conversions (u128 as f64, May 2022)**](soft-float/rustc-compiler-builtins-int-float-conversions.md) | Rewritten integer/float conversion intrinsics in compiler-builtins; u128 as f64 went from 7.7 ns to 4.8 ns in its author's benchmark and is now the default. | C | ✅ Holds up |
| [**softfpu (software IEEE and x87 80-bit floating point, against Berkeley SoftFloat 3e)**](soft-float/robertothais-softfpu.md) | Safe-Rust, no_std soft-float library for 32-, 64- and 80-bit arithmetic and x87 transcendentals that beat Berkeley SoftFloat 3e in 39 of 40 native comparisons, mostly by 1.2x-2x. | C | ✅ Holds up |

## [Quantum circuit simulation](quantum-simulation/README.md)

**The default:** Stim (C++) for stabilizer/QEC sampling, Qiskit Aer for state vectors.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**FaultScope (stabilizer simulator for quantum error correction)**](quantum-simulation/yuguoshao-faultscope.md) | Rust stabilizer simulator for quantum error correction; in its paper 1.7x faster than Stim on large random Clifford circuits and 1.9-3.3x on noisy surface codes, and the only one to finish d=100. | A | ✅ Holds up |
| [**scpn-quantum-engine (Rust XY-Hamiltonian kernels for scpn-quantum-control)**](quantum-simulation/anulum-scpn-quantum-control.md) | Rust Hamiltonian construction for Kuramoto-XY models: ~100x faster than Qiskit on tiny systems, ~2x at 12 qubits, after the project retracted a cold-start '5401x'. | A | ✅ Holds up |
| [**Cqlib (quantum computing SDK with a Rust core)**](quantum-simulation/cq-lib-cqlib.md) | Rust-core quantum SDK; 26x faster gradients than Qiskit's ReverseEstimatorGradient and 3.2x PennyLane up to 12 qubits, but PennyLane wins at 14-16 qubits. | C | 🟡 Holds up in part |
| [**fusion-blossom (parallel MWPM decoder for quantum error correction)**](quantum-simulation/yuewuo-fusion-blossom.md) | Exact MWPM decoder that splits the decoding graph across threads, reaching 95 ns per defect on 64 threads, though its authors say single-threaded PyMatching V2 is 5x to 20x faster. | C | 🟡 Holds up in part |
| [**LogosQ (quantum circuit simulation library)**](quantum-simulation/zazabap-logosq.md) | Rust quantum simulator whose 120-900x QFT wins come from swapping the circuit for an FFT or MPS shortcut; on VQE it is 2-5x faster than Qiskit and only on par with Yao.jl and Q#. | C | 🟡 Holds up in part |

## [Quantum circuit compilers and transpilers](quantum-compilation/README.md)

**The default:** Qiskit's Python transpiler passes (before the Rust port) or tket.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Qiskit LightSABRE (Rust SABRE qubit layout and routing pass)**](quantum-compilation/qiskit-qiskit.md) | Qiskit's Rust LightSABRE router is about 200x faster than the 2022 Python version on one chart, mixing the Rust port, O(1) relative scoring and parallel trials. | D | 🟡 Holds up in part |

## [Computational chemistry and cheminformatics](computational-chemistry/README.md)

**The default:** RDKit (C++/Python) or the reference implementation of each method.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**gorder (lipid order parameters from Gromacs trajectories)**](computational-chemistry/ladme-gorder.md) | Rust tool for lipid order parameters from Gromacs runs; 2.5x faster than gmx order on one thread and 6.9x on eight for an atomistic membrane, 4x-120x faster than other scripts. | A | ✅ Holds up |
| [**MolAR (molecular dynamics trajectory analysis library)**](computational-chemistry/yesint-molar.md) | Rust MD-analysis library: 14.5x faster than MDAnalysis on trajectory RMSD and slightly ahead of CPPTRAJ, Gromacs and Pteros. | A | ✅ Holds up |
| [**assembly-theory (molecular assembly index calculation)**](computational-chemistry/daymudelab-assembly-theory.md) | Rust library for molecular assembly indices; the same branch-and-bound as assembly_go runs 6.5-120x faster in Rust, and up to 410x with new bounds (1.48 h vs 13 s on 55 natural products). | C | ✅ Holds up |
| [**PHENOMS (Rust Baker-Hubbard hydrogen-bond kernel)**](computational-chemistry/popov-lab-unc-phenoms.md) | Python HDX-MS hydrogen-bond analysis package whose Rust kernel detects backbone H-bonds about 17x faster than MDTraj and 24x faster than MDAnalysis. | C | ✅ Holds up |
| [**XRD-Rust (Rust-accelerated pymatgen powder XRD calculator)**](computational-chemistry/bracerino-xrd-rust.md) | Drop-in Rust replacement for pymatgen's powder XRD calculator: about 10.8x median serial speedup on 33k MC3D structures and 10.7x on 515k COD structures, up to 19.5x with 8 threads. | C | ✅ Holds up |
| [**moyo (crystal symmetry finder in Rust; Python binding moyopy)**](computational-chemistry/spglib-moyo.md) | A Rust crystal symmetry finder from the Spglib organisation that is about 4x faster than Spglib in total over the Materials Project set, with 98% space-group agreement. | D | ✅ Holds up |
| [**BioForge (macromolecular structure preparation: cleaning, repair, protonation, solvation)**](computational-chemistry/tkanx-bio-forge.md) | Rust structure preparation library: a median 612x faster than PDBFixer, largely because it skips the OpenMM energy minimization PDBFixer always runs. | C | 🟡 Holds up in part |
| [**fastatomstruct (structural analysis of atomic simulations)**](computational-chemistry/zivgitlab-uni-muenster-de-ag-salinga-fastatomstruct.md) | Rust atomic-structure analysis library for Python; about 20x faster than MDAnalysis for an RDF, but using 36 cores against MDAnalysis's single-threaded code. | C | 🟡 Holds up in part |
| [**molly (xtc trajectory reader and writer)**](computational-chemistry/git-sr-ht-ma3ke-molly.md) | Pure Rust reader and writer for Gromacs xtc trajectories; its author estimates about 2x faster than the Gromacs xdrf C code, without published measurements. | D | 🟡 Holds up in part |

## [Domain scientific simulators (ecology, neuroscience, particle transport)](scientific-simulation/README.md)

**The default:** The field's reference simulator (e.g. necsim, Brian2, NEST, or the published C/C++/Fortran code).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ML-Rules 3 (rule-based simulator for dynamic compartments)**](scientific-simulation/git-informatik-uni-rostock-de-mosi-ml-rules3-official.md) | Rust rewrite of the ML-Rules cell-biology simulator that ran a fission-yeast benchmark in 0.124 s against 12.4 s for the Java ML-Rules 2. | A | ✅ Holds up |
| [**mwa_hyperbeam (MWA primary beam model)**](scientific-simulation/mwatelescope-mwa-hyperbeam.md) | Rust (with Python, C and CUDA interfaces) implementation of the MWA FEE primary beam; about 7-10x faster than the Python mwa_pb and far lighter on memory in its authors' table. | C | ✅ Holds up |
| [**SCPN Fusion Core (tokamak plasma simulation toolkit with optional Rust kernels)**](scientific-simulation/anulum-scpn-fusion-core.md) | A research tokamak-simulation toolkit whose Rust kernels are opt-in; its one stated Rust speedup is 2.1x over its own NumPy kernel on a small runaway-electron case. | C | ✅ Holds up |
| [**SEUIF97 (IAPWS-IF97 water and steam properties)**](scientific-simulation/thermalogic-rustseuif97.md) | IAPWS-IF97 steam-table library that computes water properties 3-7x faster than CoolProp IF97. | C | ✅ Holds up |
| [**AirScout-RS (Rust port of the AirScout aircraft-scatter predictor)**](scientific-simulation/hamradioonline-airscout-rs.md) | A Rust port of the C# AirScout ham-radio app whose UI starts 35x sooner but whose propagation and elevation core runs 2.4-16x slower than .NET 8. | A | 🟡 Holds up in part |
| [**CBET laser-plasma simulator rewritten in Rust ("Rewrite it in Rust" case study, against its C++ and MATLAB versions)**](scientific-simulation/arxiv-org-abs-2410-19146.md) | Academic port of a laser-plasma ray-tracing simulator from C++ to Rust that ran 1.6-5.6x faster, though the two codes differ in data layout and execute 4x different branch and store counts. | C | 🟡 Holds up in part |
| [**lambert-bate**](scientific-simulation/jack-dinsmore-lambert-bate.md) | Universal-variables Lambert's-problem solver in Rust, 36 ms vs 2,700 ms for 10,000 solves against the pure-Python lamberthub 0.1. | C | 🟡 Holds up in part |
| [**necsim-rust / rustcoalescence (parallel neutral biodiversity simulation)**](scientific-simulation/juntyr-necsim-rust.md) | Rust rewrite of the necsim biodiversity simulator; the plain port is only slightly ahead of C++ necsim, and the 48-hours-to-1-hour gains come from new event-skipping and parallel algorithms. | C | 🟡 Holds up in part |
| [**ramu_rs (Rust re-implementation of the Ramulator DRAM simulator)**](scientific-simulation/shenjiangqiu-ramu-rs.md) | Early Rust port of the Ramulator DRAM simulator that its author timed at 13 s against Ramulator's 156 s on one DDR4 read trace. | C | 🟡 Holds up in part |
| [**SCPN Control (plasma-control research toolkit with optional Rust kernels)**](scientific-simulation/anulum-scpn-control.md) | A research plasma-control toolkit whose Rust Kuramoto kernel, run on all cores, is only 0.9x-2.5x faster than single-threaded NumPy at realistic sizes. | C | 🟡 Holds up in part |
| [**Posidonius (N-body code with tidal effects)**](scientific-simulation/marblestation-posidonius.md) | Rust N-body code for tidal evolution of planetary systems; its 2017 paper reports it six times faster than the Fortran Mercury-T it reimplements, with no published timings. | D | 🟡 Holds up in part |
| [**QArray (constant-capacitance quantum-dot array simulator, Rust and JAX cores)**](scientific-simulation/b-vanstraaten-qarray.md) | Quantum-dot charge-stability simulator with Rust and JAX cores; an order of magnitude or more faster than brute-force constant-capacitance solving, mostly thanks to its algorithm. | D | 🟡 Holds up in part |
| [**ten-minute-physics-rs (Rust/WASM ports of the Ten Minute Physics demos)**](scientific-simulation/lucas-schuermann-ten-minute-physics-rs.md) | Rust/WebAssembly ports of Matthias Müller's Ten Minute Physics demos, which the author says often run about 3x faster than the JavaScript originals in Chrome. | D | 🟡 Holds up in part |

## [Detector readout and raw-data verification](detector-readout/README.md)

**The default:** The experiment's own decoders (for ALICE ITS: rawdata-parser and the Python decode.py).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**oxihipo (Rust reader for CLAS12 HIPO files, with Python bindings)**](detector-readout/mathieuouillon-oxihipo.md) | A Rust HIPO reader that matches the C++ and Java readers per event, avoids Java's cold-start cost, and pulls ahead with its columnar API on many cores. | A | ✅ Holds up |
| [**fastPASTA (ALICE detector raw-data verifier)**](detector-readout/gitlab-cern-ch-mkonig-fastpasta.md) | Rust verifier for ALICE detector readout data, about 8x faster than rawdata-parser and 480x faster than decode.py on RDH checks. | C | ✅ Holds up |
| [**evt3 (Rust decoder for Prophesee/Metavision EVT 3.0 event-camera files, with Python bindings)**](detector-readout/muthmann-evt3.md) | A Rust EVT 3.0 event-camera decoder that converts recordings to CSV 1.6x faster than Prophesee's sample C++ decoder, mostly through faster output formatting. | C | 🟡 Holds up in part |

## [SIMD](simd/README.md)

**The default:** Scalar loops left to LLVM's auto-vectorizer.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cute-nucleotides (SIMD 2-bit DNA encoding)**](simd/daniel-liu-c0deb0t-cute-nucleotides.md) | Bit-twiddling AVX2/BMI2 routines that pack DNA into 2-bit codes about 15x faster than a scalar lookup table, faster than memcpy. | A | ✅ Holds up |
| [**hamming-bitwise-fast (Hamming distance between bit vectors)**](simd/emschwartz-hamming-bitwise-fast.md) | Auto-vectorised Hamming distance for binary embeddings; 4.6x faster than a plain u64 loop on 128-byte vectors on Zen 5 and ahead of simsimd and triple_accel when the size is a compile-time constant. | C | ✅ Holds up |
| [**slipstream**](simd/vorner-slipstream.md) | Stable-Rust "vector" array types that steer LLVM's auto-vectorizer; a float sum ran about 3.7x faster than the plain iterator and near hand-written SSE. | C | ✅ Holds up |
| [**packed_simd (portable SIMD vector types, the std::simd prototype)**](simd/rust-lang-packed-simd.md) | The 2018 prototype of std::simd; its example ports ran 4x to 6x faster single-threaded than scalar Rust built for the native CPU, but the crate is nightly-only and superseded by std::simd. | A | 🟡 Holds up in part |
| [**wide (f32x4/f32x8 SIMD types, measured through ultraviolet and nalgebra/simba AoSoA types)**](simd/lokathor-wide.md) | Stable-Rust SIMD vector types; AoSoA math built on them runs 4-12x faster than one-at-a-time glam in mathbench, with target-cpu=native. | A | 🟡 Holds up in part |
| [**f32/f64 algebraic_add, algebraic_mul and friends (algebraic float operators)**](simd/std-f64-algebraic-ops.md) | Stable float methods that let the compiler reassociate arithmetic; in an independent test they turned a scalar float reduction into SIMD code about 1.7x faster, and a pairwise sum faster than NumPy's. | B | 🟡 Holds up in part |
| [**argminmax (SIMD argmin and argmax)**](simd/jvdd-argminmax.md) | SIMD argmin/argmax for slices, ndarray and arrow; 3x to 20x over a scalar loop for 32-bit and smaller types, little or nothing for 64-bit types on older CPUs and ARM. | C | 🟡 Holds up in part |
| [**argmm (SSE argmin/argmax for slices)**](simd/minimalrust-argmm.md) | SSE argmin/argmax that is 3.5x faster than a scalar loop for f32 but only 1.3-1.5x for i32 and u16, on 512 elements; superseded by argminmax. | C | 🟡 Holds up in part |
| [**black_scholes_pricer (SIMD Black-Scholes)**](simd/ronniec95-black-scholes.md) | Black-Scholes pricer with an 8-wide f32 SIMD path that priced 10 million options about 7.5x faster than its own scalar code built with the same CPU features. | C | 🟡 Holds up in part |
| [**NumKong, formerly SimSIMD (SIMD distance kernels)**](simd/ashvardanian-numkong.md) | SIMD distance kernels in C with Rust bindings; up to 118x faster than GCC's f16 loops, but 1.15-2.1x faster than GCC's auto-vectorized f32 loops, and never measured against Rust. | C | 🟡 Holds up in part |
| [**std::simd (portable SIMD, nightly only)**](simd/std-simd-portable-simd.md) | Portable SIMD vector types in std; can beat auto-vectorized loops, but still nightly-only and with little published Rust benchmark data. | C | 🟡 Holds up in part |
| [**simd-slice (std::simd reductions and math on slices)**](simd/elbaro-simd-slice.md) | Extension trait adding std::simd reductions and elementwise math to slices; its 4.8x over a naive sum comes from an unpublished baseline loop. | D | 🟡 Holds up in part |
| [**arrow-rs `simd` feature (hand-written packed_simd arithmetic kernels)**](simd/apache-arrow-rs-simd-feature.md) | Arrow's hand-written packed_simd kernels lost to auto-vectorized scalar loops (1.5-2.1x slower) and were removed; the default won. | A | ❌ Doesn't hold up |
| [**faster (SIMD iterators)**](simd/adamniederer-faster.md) | A 2018 nightly-only SIMD iterator library that showed up to about 8x over scalar loops in its own microbenchmarks but no longer builds on current Rust. | C | ❌ Doesn't hold up |
| [**memcmp (memcmp for integer slices)**](simd/daramos-rust-memcmp.md) | 2015 workaround that compared integer slices with memcmp, 67x faster than the slice == of the time; std now does the same itself. | C | ❌ Doesn't hold up |
| [**newel (vectorized column evaluator)**](simd/graydon-newel.md) | Bulk SIMD column operations for interpreters; its 6x 'SIMD over scalar' numbers come from a baseline that calls a non-inlined function per element. | C | ❌ Doesn't hold up |
| [**unroll (#[unroll_for_loops] proc macro)**](simd/gitlab-com-elrnv-unroll.md) | Proc macro that textually unrolls constant-bound for loops; its 3x matrix-vector speedup comes from a benchmark with loop-invariant, non-black_boxed inputs. | C | ❌ Doesn't hold up |
| [**polynomial-simd (portable-SIMD polynomial evaluation)**](simd/tiagocavalcante-polynomial-simd.md) | Nightly std::simd polynomial evaluator whose "~2x faster than a simple loop" comes from a single timing that the optimizer can reduce to one call. | D | ❌ Doesn't hold up |

## [Elementary math functions](math-functions/README.md)

**The default:** std's f32/f64 methods, which call the platform libm.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**strength_reduce (division by a runtime-constant divisor via multiply and shift)**](math-functions/ejmahler-strength-reduce.md) | Runtime-constant integer division by multiply and shift; independently 5.5x faster than hardware u64 division on a 2017 Intel, 2.2x when divisors vary. | B | ✅ Holds up |
| [**fast-srgb8 (linear f32 to and from 8-bit sRGB)**](math-functions/thomcc-fast-srgb8.md) | Table-driven linear-float/sRGB-u8 conversion that skips powf; 6.7x to about 50x faster than the naive formula in its own benchmarks, and spec-exact. | C | ✅ Holds up |
| [**fastdiv (division by a runtime-constant divisor)**](math-functions/kitegi-fastdiv.md) | Precomputes a multiplier for a divisor known only at run time so u32/u64 division and remainder run about 3x faster than the hardware divide on an i5-11400. | C | ✅ Holds up |
| [**core-math (Rust API for the correctly rounded CORE-MATH C library)**](math-functions/jdh8-core-math.md) | Rust API for the correctly rounded CORE-MATH C library; faster than glibc on 39 of 54 float/double functions, but slower on exp, log and pow. | C | 🟡 Holds up in part |
| [**fast-math (approximate f32 log2, exp, exp2, atan, atan2)**](math-functions/huonw-fast-math.md) | Approximate f32 log2, exp and atan; its one timing (2015) shows log2 3.6x faster than std at up to 2.2% relative error. | C | 🟡 Holds up in part |
| [**fast-powi**](math-functions/mikem8891-fast-powi.md) | Integer powers through hard-coded shortest multiplication chains for i8/u8 exponents, about 10x faster than f64::powi with runtime exponents in the author's run. | C | 🟡 Holds up in part |
| [**fast_inv_sqrt**](math-functions/emkw-rust-fast-inv-sqrt.md) | The Quake III fast inverse square root as a Rust trait; its 2016 README times it 2.2x to 3.3x faster than an exact 1/sqrt, at the cost of about 0.2% error. | C | 🟡 Holds up in part |
| [**fastapprox (port of Paul Mineiro's fastapprox: fast and faster f32 approximations)**](math-functions/loony-bean-fastapprox-rs.md) | Rust port of fastapprox's f32 approximations; the 15%-error "faster" set beats std 1.2x-5.6x, the 1%-error "fast" set wins on log and pow only. | C | 🟡 Holds up in part |
| [**specialized-div-rem (u128/i128 division algorithms)**](math-functions/aaronkutch-specialized-div-rem.md) | u128/i128 division algorithms that ran up to 11x faster than Rust's built-in division in 2020; compiler-builtins adopted them, so / is now the same code. | A | ❌ Doesn't hold up |
| [**erydanos (scalar and SIMD math routines)**](math-functions/awxkee-erydanos.md) | Scalar, NEON, SSE and AVX math routines (sin, pow, asin and others) whose published speedups over libm come from a broken benchmark. | D | ❌ Doesn't hold up |

## [FFT and signal processing](fft-and-dsp/README.md)

**The default:** RustFFT for pure Rust, or FFTW3 through the fftw crate bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cqt-rs (constant-Q transform)**](fft-and-dsp/f0rty-tw0-cqt-rs.md) | Multi-rate constant-Q transform: 1.7 ms vs librosa's 18.0 ms on a 30 s signal on one core, and ahead of essentia and other Rust CQT crates. | A | ✅ Holds up |
| [**lowpass-filter (first-order low-pass filter)**](fft-and-dsp/phip1611-lowpass-filter.md) | no_std first-order low-pass filter; 1.3-1.5x biquad's throughput per sample and 1.4-6.2x on slices (up to 9x with SIMD) in its own benchmarks. | A | ✅ Holds up |
| [**fast-hrv (Rust ECG heart-rate-variability pipeline with a Python binding, against NeuroKit2)**](fft-and-dsp/omrylcn-fast-hrv.md) | Rust HRV pipeline matching NeuroKit2's results; its 42-182x headline rests on NeuroKit2 computing extra entropy and fractal metrics, while like-for-like steps run 1-12x faster. | A | 🟡 Holds up in part |
| [**idsp (fixed- and floating-point IIR biquads and DSP for microcontrollers)**](fft-and-dsp/quartiq-idsp.md) | no_std DSP crate with fixed-point biquads at ~9-11 cycles/sample on Cortex-M7; its own benchmark shows f32 ties or trails the biquad crate. | A | 🟡 Holds up in part |
| [**RustFFT**](fft-and-dsp/ejmahler-rustfft.md) | Pure-Rust FFT of any length; beat a non-SIMD FFTW build on Apple Silicon at large sizes, but there is no published comparison with a SIMD FFTW. | B | 🟡 Holds up in part |
| [**RustFFT.jl (RustFFT for Julia)**](fft-and-dsp/taaitaaiger-rustfft-jl.md) | RustFFT behind Julia's AbstractFFTs API; ~2x FFTW only for small power-of-two sizes against an unplanned FFTW, and roughly a tie at 65536 points. | B | 🟡 Holds up in part |
| [**Fluxion (differentiable audio DSP runtime: IIR/FIR filters)**](fft-and-dsp/matteospanio-fluxion.md) | Rust audio DSP runtime for differentiable IIR/FIR filters; 9-41x torchaudio and 1.1-1.7x torchfx on multi-threaded CPU filtering, but slower to train on CPU and only ties SoX on files. | C | 🟡 Holds up in part |
| [**microfft (no_std FFT for microcontrollers)**](fft-and-dsp/gitlab-com-teskje-microfft-rs.md) | Allocation-free, table-driven radix-2 FFT for microcontrollers; fewer cycles than the Fourier crate on a Cortex-M4, by 8.5x at 4 points and 1.08x at 512. | C | 🟡 Holds up in part |
| [**PhastFT**](fft-and-dsp/smu160-phastft.md) | In-place, low-memory power-of-two FFT in safe Rust; up to 1.9x faster than RustFFT on large transforms only when given multiple threads. | C | 🟡 Holds up in part |
| [**ferrum-gpu (pure-Rust CUDA FFT kernels with Python bindings)**](fft-and-dsp/alejandro-soto-franco-ferrum-gpu.md) | Pure-Rust GPU FFT kernels written without CUDA C; correct against numpy.fft, but 1.3x to 3.7x slower than cuFFT in its own benchmark. | A | ❌ Doesn't hold up |
| [**yfft (small power-of-two FFT kernels, nightly x86 intrinsics)**](fft-and-dsp/yvt-yfft-rs.md) | 2017 FFT library that beat RustFFT 3 by about 2-3x in a 2020 chart, a lead current AVX-enabled RustFFT has erased; unmaintained and nightly-only. | D | ❌ Doesn't hold up |

## [ML inference and tokenizers](ml-inference/README.md)

**The default:** Hugging Face tokenizers 0.23 for tokenization; onnxruntime through ort or PyTorch through tch for inference; llama.cpp for quantized LLMs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Ferrum (Rust LLM, image and video inference server, against llama.cpp and vLLM)**](ml-inference/sizzlecar-ferrum-infer-rs.md) | Single-binary Rust LLM server: 1.5-1.85x llama.cpp's throughput on a quantized 4B model under concurrent load on an RTX 5090; roughly vLLM parity, mixed by model. | A | ✅ Holds up |
| [**Furnace (pure-Rust model server for Burn models, HTTP and gRPC)**](ml-inference/gilfeather-furnace.md) | Pure-Rust server for Burn models that loads ResNet-18 in 1 ms vs 135 ms for ONNX Runtime with less memory, though ONNX Runtime's CPU inference was about 15% faster. | A | ✅ Holds up |
| [**llguidance (constrained decoding / structured outputs)**](ml-inference/guidance-ai-llguidance.md) | Grammar engine for LLM structured outputs; on MaskBench it averaged 64 vs 728 microseconds per token mask against XGrammar 0.1.17 (11x) and compiled grammars in about a millisecond. | A | ✅ Holds up |
| [**model2vec-rs**](ml-inference/minishlab-model2vec-rs.md) | Rust implementation of Model2Vec static-embedding inference that encodes text 25x (one thread) to 37x (all cores) faster than the Python model2vec package. | A | ✅ Holds up |
| [**tiktoken-fast (BPE tokenizer core as WebAssembly for JavaScript, against tiktoken, gpt-tokenizer and js-tiktoken)**](ml-inference/s3bastiankoch-tiktoken-fast.md) | BPE tokenizer with tiktoken's exact token ids; its WebAssembly npm build encoded unseen text 7.7-9.7x faster than the tiktoken npm package and 10-11x faster than gpt-tokenizer. | A | ✅ Holds up |
| [**bpe-qwen (Qwen BPE tokenizer)**](ml-inference/sweepai-bpe-qwen.md) | Qwen-only BPE tokenizer on GitHub's rust-gems bpe crate, measured 6x faster than Hugging Face tokenizers sequentially and 12x with 8 workers. | B | ✅ Holds up |
| [**cross-encode-rs (cross-encoder reranking)**](ml-inference/astrabert-cross-encode-rs.md) | Rust cross-encoder reranking on ort; 1.1x faster than Python fastembed and sentence-transformers at the median on a small model, 1.4x on a larger one. | C | ✅ Holds up |
| [**llm-multimodal (SMG gateway's image preprocessing for vision-language models)**](ml-inference/smg-project-smg-llm-multimodal.md) | Rust image preprocessing for vision-language models in the SMG gateway, 1.9x to 3.9x faster per image than the transformers image processors on one core, except for Llama 4. | C | ✅ Holds up |
| [**riptoken (tiktoken-compatible BPE encoder)**](ml-inference/daechoi-riptoken.md) | tiktoken port with a precompiled DFA pre-tokenizer; its own runs show 2.4-6.5x tiktoken on one thread and up to 7x in batches. | C | ✅ Holds up |
| [**rwkv-tokenizer (RWKV World tokenizer, against the reference Python tokenizer)**](ml-inference/cahya-wirawan-rwkv-tokenizer.md) | Rust RWKV World tokenizer with Python bindings: 17x the reference Python tokenizer on Wikipedia with identical tokens. | C | ✅ Holds up |
| [**speakrs (pyannote-style speaker diarization in Rust)**](ml-inference/avencera-speakrs.md) | A Rust port of pyannote's community-1 diarization pipeline that matches its DER on VoxConverse while running about 60x faster on an RTX 4090 and about 22x faster on an M4 Pro. | C | ✅ Holds up |
| [**Tesela (Rust CPU inference engine for ONNX models and document OCR, PyPI: tesela)**](ml-inference/tesela-engine-tesela.md) | A Rust CPU ONNX/OCR engine that edges ONNX Runtime on 8 threads, loses to OpenVINO, and wins whole OCR pages through a native pipeline. | C | ✅ Holds up |
| [**tuetoken (Rust BPE tokenizer for Python, tiktoken- and transformers-compatible)**](ml-inference/tuetoken-org-tuetoken.md) | A Rust BPE tokenizer that reproduces tiktoken and Hugging Face token ids and encodes tens of times faster than tiktoken even single-threaded. | C | ✅ Holds up |
| [**wavo (local speech-to-text on GPU and Apple Neural Engine)**](ml-inference/vladkens-wavo.md) | Pure-Rust local transcription engine; ran Parakeet v3 at 200x real time on an M5's Neural Engine vs FluidAudio's 175x, and 160x on GPU vs transcribe.cpp's 107x. | C | ✅ Holds up |
| [**mistral.rs (LLM inference engine)**](ml-inference/ericlbuehler-mistral-rs.md) | Rust LLM inference engine; beats llama.cpp on Arm CPUs and long-context decode, but trails it on x86 prefill and short-context Q8_0 decode. | A | 🟡 Holds up in part |
| [**nanoglia (TensorFlow Lite runtime for microcontrollers)**](ml-inference/alixanneraud-nanoglia.md) | Heapless TFLite runtime for microcontrollers that was the fastest and only bit-exact of five Rust engines on host, but was not compared with TensorFlow Lite Micro or timed against others on a chip. | A | 🟡 Holds up in part |
| [**sam3rs (native Rust/CUDA runtime for Meta SAM 3, against official PyTorch)**](ml-inference/avencera-sam3rs.md) | Native Rust/CUDA and Metal runtime for Meta SAM 3 with no PyTorch: 24-93x faster clicks than the official Python API (mostly mask copying), 1.28x faster image encoding. | A | 🟡 Holds up in part |
| [**tinymind-rs (port of the tinymind C++ embedded neural-network library)**](ml-inference/danmcleran-tinymind-rs.md) | A no_std Rust port of the tinymind C++ embedded neural-network library that matches its outputs bit for bit and beats its portable build on most models, but not its Cortex-M4 DSP build. | A | 🟡 Holds up in part |
| [**fastokens (Crusoe and NVIDIA Dynamo's BPE tokenizer)**](ml-inference/crusoecloud-fastokens.md) | BPE tokenizer for LLM serving; independently about 6x HF tokenizers 0.23 per call, not the 9-10x it claims, and it parallelizes one prompt across cores. | B | 🟡 Holds up in part |
| [**gigatoken (bulk tokenizer for training data)**](ml-inference/marcelroed-gigatoken.md) | Bulk tokenizer for LLM training corpora; independently 15.6x HF tokenizers 0.23 per thread and 23x across 8 instances, not the ~1000x it claims. | B | 🟡 Holds up in part |
| [**kitoken (BPE, Unigram and WordPiece tokenizer)**](ml-inference/systemcluster-kitoken.md) | Tokenizer that loads SentencePiece, Hugging Face and tiktoken models; independently about 3x HF tokenizers 0.23, level with tiktoken, behind newer encoders. | B | 🟡 Holds up in part |
| [**safetensors (tensor file format and loader)**](ml-inference/huggingface-safetensors.md) | Pickle-free tensor format with a Rust loader that memory-maps weights; loaded GPT-2 76.6x faster than torch.load on CPU and 2.1x on GPU in 2022. | B | 🟡 Holds up in part |
| [**splintr (BPE, SentencePiece, Unigram and WordPiece tokenizer)**](ml-inference/ml-rust-splintr.md) | Multi-backend tokenizer claiming 35x HF tokenizers on single texts, measured on repeated text its chunk cache absorbs; a rival's run on fresh text found 2-6x tiktoken. | B | 🟡 Holds up in part |
| [**Text Embeddings Inference (TEI)**](ml-inference/huggingface-text-embeddings-inference.md) | Hugging Face's Rust embedding server; independently measured 3.2x faster than sentence-transformers on a GPU in 2024, but 4.3x slower on CPU. | B | 🟡 Holds up in part |
| [**tiktoken (OpenAI's BPE tokenizer, Rust core)**](ml-inference/openai-tiktoken.md) | OpenAI's BPE tokenizer; independently about 3.2x HF tokenizers 0.23 on one thread, the low end of its 3-6x claim, and well behind the tokenizers 1.0 release candidate. | B | 🟡 Holds up in part |
| [**tokenizers 1.0 release candidate (tk-encode pipeline)**](ml-inference/huggingface-tokenizers-v1.md) | Hugging Face's rewritten tokenizers 1.0 (release candidate) encodes 3x-30x faster than 0.23 on one thread with identical ids, partly by skipping offsets. | B | 🟡 Holds up in part |
| [**tokie (BPE, WordPiece, SentencePiece and Unigram tokenizer)**](ml-inference/feyninc-tokie.md) | Tokenizer for Hugging Face tokenizer.json models claiming up to 190x; independently 2.5-3x HF tokenizers 0.23 on fresh text, with a fast decoder. | B | 🟡 Holds up in part |
| [**wordchipper (byte-level BPE tokenizer for OpenAI-style vocabularies)**](ml-inference/zspacelabs-wordchipper.md) | BPE tokenizer for OpenAI-style vocabularies; independently about 6x HF tokenizers 0.23 per thread, with ids that differed on 4 of 16 cells. | B | 🟡 Holds up in part |
| [**aleph-alpha-tokenizer (fst-based wordpiece-style tokenizer)**](ml-inference/crates-io-crates-aleph-alpha-tokenizer.md) | 2020 fst-based wordpiece-style tokenizer that beat Hugging Face tokenizers 0.10's WordPiece by 1.13-6.6x; the baseline is six years and many releases old. | C | 🟡 Holds up in part |
| [**Ariel-ML (IREE-compiled TinyML inference on Ariel OS, multicore)**](ml-inference/ariel-os-ariel-ml.md) | TinyML pipeline that runs IREE-compiled models on Ariel OS; 2.6x faster than RIOT-ML on a dual-core RP2040, but via IREE and the second core, with 2-4x the RAM and flash. | C | 🟡 Holds up in part |
| [**fastboundlessbpe (BoundlessBPE and SuperBPE tokenizer training and inference)**](ml-inference/kensho-technologies-fastboundlessbpe.md) | Rust trainer and tokenizer for BoundlessBPE/SuperBPE superword tokenization; trains on 1 GB in about 10 minutes instead of the original's 4.7 CPU days, though Rust itself contributes only about 3-4x. | C | 🟡 Holds up in part |
| [**ffsvm**](ml-inference/ralfbiedert-ffsvm-rust.md) | Classifier for libSVM-trained models, reported 2.5-14x faster than libSVM on dense models, from 2018 measurements on a 2015 laptop. | C | 🟡 Holds up in part |
| [**gline-rs (GLiNER inference)**](ml-inference/fbilhaut-gline-rs.md) | Rust GLiNER zero-shot NER runtime on ONNX Runtime, measured about 4x faster than the Python reference on one CPU run. | C | 🟡 Holds up in part |
| [**IgniteMS (batch text-embedding engine)**](ml-inference/artain-ai-ignite-ms.md) | Offline batch embedding engine in Rust on TensorRT: 1.4-3.6x the throughput of Hugging Face TEI on A100s, measured differently from TEI. | C | 🟡 Holds up in part |
| [**json2bin (JSONL to RWKV binidx converter, against Python json2binidx)**](ml-inference/cahya-wirawan-json2bin.md) | Multithreaded JSONL-to-binidx converter for RWKV training data: 70x the Python tool, but with 7 threads against one worker. | C | 🟡 Holds up in part |
| [**lele (ahead-of-time ONNX-to-Rust inference)**](ml-inference/miuda-ai-lele.md) | Compiles ONNX models to Rust ahead of time; beats single-threaded ONNX Runtime on Apple Silicon (1.3-3x) but wins only 2 of 7 models on an AVX-512 EPYC. | C | 🟡 Holds up in part |
| [**llm-tokenizer (SMG gateway's tokenizer crate)**](ml-inference/smg-project-smg-llm-tokenizer.md) | The SMG gateway's tokenizer crate: about 28x faster than tokenizers 0.23.2's default pipeline in its own csv, but behind fastokens on most byte-level BPE vocabularies. | C | 🟡 Holds up in part |
| [**mel_spec (mel spectrogram and filterbank frontends)**](ml-inference/wavey-ai-mel-spec.md) | Pure-Rust mel spectrogram and Kaldi filterbank frontends for ASR; 2x faster than NeMo's TorchScript featurizer on libtorch on one M1 core, with matching output. | C | 🟡 Holds up in part |
| [**MicroFlow (TinyML inference engine for microcontrollers)**](ml-inference/matteocarnelos-microflow-rs.md) | Rust compile-time TinyML engine; 10x faster than TFLM only on a tiny model, 9-15% on a speech model, about 6% slower on MobileNet, but consistently smaller in flash and RAM. | C | 🟡 Holds up in part |
| [**ModelExpress (model-weight and kernel-cache transfer for vLLM and SGLang)**](ml-inference/ai-dynamo-modelexpress.md) | Copies model weights GPU-to-GPU from a running replica; 48x vs a cold Hugging Face download but 6.4x vs local storage, and only 1.1x on time-to-ready unless kernel caches are also moved. | C | 🟡 Holds up in part |
| [**PegaInfer (Rust and CUDA LLM serving engine)**](ml-inference/pegainfer-project-pegainfer.md) | A Rust and CUDA LLM server with no Python runtime that starts in 3 s instead of vLLM's 70 s and uses a fifth of its host memory, and serves Qwen3-4B with lower latency than vLLM 0.24 under heavy load. | C | 🟡 Holds up in part |
| [**QuatronTokenizer (Turkish-first morphological tokenizer in Rust)**](ml-inference/muhamedsahin-quatron-tokenizer.md) | Rust morphological tokenizer for Turkish, English, code and math; its 3-6x over tiktoken compares a different vocabulary at 16 threads against 8. | C | 🟡 Holds up in part |
| [**rs-bpe (Python BPE tokenizer)**](ml-inference/gweidart-rs-bpe.md) | Python bindings for a backtracking BPE tokenizer; about 2.2x faster than tiktoken on large text, with a 15.1x small-text headline that measures call overhead. | C | 🟡 Holds up in part |
| [**rust-bert (text-generation pipelines)**](ml-inference/guillaume-be-rust-bert.md) | Rust port of Hugging Face Transformers pipelines on libtorch; its 2021 benchmark ran beam-search and sampled text generation 1.6x to 4x faster than the Python library, but simple pipelines no faster. | C | 🟡 Holds up in part |
| [**sinter (Rust + Metal 4 LLM inference server for Apple Silicon, against mlx-lm)**](ml-inference/srbryers-sinter.md) | Metal 4 megakernel LLM server for Apple Silicon whose base decode beat mlx-lm by 2.2x-5.5x depending on which of its README's mlx-lm figures you take; the 7x-16x headlines add speculative decoding. | C | 🟡 Holds up in part |
| [**Tenya (compiled distilled Unigram tokenizer)**](ml-inference/spellsaif-tenya.md) | An experimental tokenizer that swaps SentencePiece Unigram's Viterbi search for a greedy trie match: about 9x faster on a tiny sample, but it agrees with SentencePiece on under half the tokens. | C | 🟡 Holds up in part |
| [**tiktoken (goliajp's pure-Rust BPE tokenizer crate)**](ml-inference/goliajp-rust-tiktoken.md) | Pure-Rust tiktoken-compatible encoder claiming 22-76x tiktoken-rs on repeated text; versus HF tokenizers 0.23 it claims at least 3.8x. | C | 🟡 Holds up in part |
| [**bpe and bpe-openai (GitHub's byte-pair encoder)**](ml-inference/github-rust-gems-bpe.md) | GitHub's BPE tokenizer for exact token counting; about 3x faster than tiktoken and 10x faster than HF tokenizers per its README, with the tiktoken gap mostly from the regex. | D | 🟡 Holds up in part |
| [**deepseek-ocr.rs (Candle-based Rust inference for DeepSeek-OCR and other OCR VLMs)**](ml-inference/timmyovo-deepseek-ocr-rs.md) | Rust/Candle port of DeepSeek-OCR with a CLI and OpenAI-style server; one request decoded 1.88x faster than the Python reference, though image embedding was slower. | D | 🟡 Holds up in part |
| [**Candle (CPU embedding inference)**](ml-inference/huggingface-candle.md) | Hugging Face's pure-Rust ML framework; an independent CPU benchmark found it 6x-7x slower than ONNX Runtime (ort) on a small embedding model. | A | ❌ Doesn't hold up |
| [**aprender-serve (formerly realizar, the realizr GGUF inference server)**](ml-inference/paiml-aprender.md) | Pure-Rust GGUF LLM inference server with fused DP4A kernels and CUDA graphs; 1.63x Candle's decode speed but 0.83x llama.cpp's on an RTX 4090, with worse GPU perplexity. | C | ❌ Doesn't hold up |
| [**RAGE-QUANT (quantized GEMV kernels for GGUF CPU inference)**](ml-inference/onceupontry-rage-quant.md) | Q8_0, Q6_K and Q4_K dot-product kernels on GGUF blocks; its 3x and 257x are against the author's own naive engine, never llama.cpp. | C | ❌ Doesn't hold up |
| [**runtoken (Rust BPE tokenizer for Python, tiktoken-compatible)**](ml-inference/thibault00-runtoken.md) | A tiktoken-compatible Rust tokenizer whose 20-80x encode speedups come from caching repeated text in its benchmark, not from faster BPE. | C | ❌ Doesn't hold up |
| [**Text Generation Inference (TGI v3)**](ml-inference/huggingface-text-generation-inference.md) | Hugging Face's LLM server with a Rust router; its 13x-faster-than-vLLM claim rests on one prefix-cached 70B case, and it is now in maintenance mode. | C | ❌ Doesn't hold up |
| [**safetensors-streaming (Rust monkey-patch for safetensors loading)**](ml-inference/lightsofapollo-safetensors-streaming.md) | A Rust safetensors monkey-patch whose up-to-8.4x load speedups come from timing the stock load first and the patched load second in one process. | D | ❌ Doesn't hold up |

## [AI agent frameworks](agent-frameworks/README.md)

**The default:** LangChain/LangGraph (Python).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Flowcat**](agent-frameworks/areevai-flowcat.md) | Rust runtime for real-time voice agents, modelled on pipecat; far lower framework overhead and more calls per box, not lower conversational latency. | C | ✅ Holds up |
| [**AutoAgents (Rust AI agent framework, against LangChain, LangGraph and other Python frameworks)**](agent-frameworks/liquidos-ai-autoagents.md) | Rust agent framework: about 5x less memory than Python frameworks, but its latency lead over LangChain (5%) is within LLM API noise. | C | 🟡 Holds up in part |

## [Model training (gradient boosting and AutoML)](ml-training/README.md)

**The default:** LightGBM or XGBoost tuned with Optuna; AutoGluon for AutoML.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Perpetual (PerpetualBooster, tuning-free gradient boosting)**](ml-training/perpetual-ml-perpetual.md) | Gradient boosting that needs no hyperparameter search; one fit matched a 100-trial Optuna-tuned LightGBM 72x-405x faster in wall time, by skipping the search. | C | 🟡 Holds up in part |
| [**ModelFox tree (formerly Tangram, GBDT training)**](ml-training/modelfoxdotdev-modelfox.md) | Rust gradient boosted tree trainer from Tangram/ModelFox, 1.22x faster than LightGBM on one data set in a chart; abandoned since 2022. | D | 🟡 Holds up in part |
| [**Rustuna (Optuna in Rust)**](ml-training/optuna-rustuna.md) | The Optuna team's Rust reimplementation of Optuna with Python and JavaScript bindings; faster studies per a README chart, with no figures in text. | D | 🟡 Holds up in part |

## [Word embedding training](word-embeddings/README.md)

**The default:** Google's original word2vec C tool, gensim or fastText.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**word2vec-rs (skip-gram word2vec trainer)**](word-embeddings/mklf-word2vec-rs.md) | Skip-gram word2vec trainer in Rust that, in a 2017 README table, trained about 1.6x to 2.1x faster than the original word2vec C tool and gensim with a third of word2vec's memory. | C | 🟡 Holds up in part |

## [Deep learning frameworks](deep-learning-frameworks/README.md)

**The default:** PyTorch in eager mode driven from Python.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**floDl (Rust deep learning framework on libtorch)**](deep-learning-frameworks/flodl-labs-flodl.md) | Rust deep learning framework on libtorch; training epochs ran up to 31% faster than eager PyTorch on dispatch-bound models and tied on compute-bound ones. | A | ✅ Holds up |
| [**Ferrotensor (LoRA fine-tuning and training on any GPU through wgpu)**](deep-learning-frameworks/puranikyashaswin-ferrotensor.md) | A Rust LoRA fine-tuning and training stack on wgpu that runs steps about 1.1x to 1.9x faster than eager PyTorch + PEFT on an A10G, but still loses to compiled PyTorch. | A | 🟡 Holds up in part |
| [**Bagua-Net (Rust NCCL network plugin from Bagua)**](deep-learning-frameworks/baguasys-bagua-bagua-net.md) | Rust replacement for NCCL's TCP transport that balances traffic across sockets; its authors measured VGG16 training on 32 V100s over Ethernet at 4046.6 vs 2744.9 images/s. | C | 🟡 Holds up in part |
| [**burn-flex (Burn's CPU backend)**](deep-learning-frameworks/tracel-ai-burn-burn-flex.md) | Burn's from-scratch CPU backend that replaced burn-ndarray; 2-4x faster on convolutions and large matmul in the team's own run, level on f32 elementwise ops. | C | 🟡 Holds up in part |
| [**data-core (Rust/Arrow data loader for LeRobot imitation learning)**](deep-learning-frameworks/pair-data-platform-data-core-rs.md) | Rust/Arrow data loader for LeRobot datasets; 3.94x torchcodec in isolation, but its own paper shows no measurable change in end-to-end training time. | C | 🟡 Holds up in part |
| [**nabla (GPU tensor and training library, against PyTorch)**](deep-learning-frameworks/fumishiki-nabla.md) | Rust GPU tensor library whose 8-12x over PyTorch is Python dispatch overhead on a toy MLP; PyTorch with CUDA Graphs ties it at batch 1. | C | 🟡 Holds up in part |
| [**RLX (Rust tensor compiler and runtime)**](deep-learning-frameworks/mit-rlx-rlx.md) | Rust ML compiler and runtime with one IR for many backends; on one small encoder on an M4 Pro its Metal path beats eager PyTorch-MPS (16.6 ms vs 26.7 ms at batch 32). | C | 🟡 Holds up in part |
| [**micrograd-rust (Rust port of Karpathy's micrograd scalar autograd engine, with Python bindings)**](deep-learning-frameworks/kiaghods-micrograd-rust.md) | Educational Rust port of micrograd whose 13-75x speedup is the native Rust binary over pure-Python micrograd; PyTorch, the actual default, is faster than it on all but the smallest network. | C | ❌ Doesn't hold up |

## [Classical machine learning (clustering, trees, regression)](classical-ml/README.md)

**The default:** scikit-learn.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**betula-cluster (BETULA CF-tree clustering in Rust for Python)**](classical-ml/ilgrad-betula-cluster.md) | BIRCH-family clustering in Rust for Python: about 10x faster than scikit-learn KMeans and 33x faster than its Birch at a million points, at matching quality on most published datasets. | A | ✅ Holds up |
| [**femtocut (dense linear SVM with warm-start incremental updates)**](classical-ml/ealdent-femtocut.md) | Dense linear SVM that trains 3-5x faster than LIBLINEAR on small dense data and updates a model 23-26x faster than a LIBLINEAR retrain. | A | ✅ Holds up |
| [**kanok (retrieval and classic ML algorithms in Rust, with Python bindings)**](classical-ml/kfuangsung-kanok.md) | scikit-learn-compatible classic ML and retrieval written from scratch in Rust; often 1.4-5x faster, but several headline wins compare 16 threads with single-threaded scikit-learn code. | A | ✅ Holds up |
| [**biosphere (random forests, against scikit-learn)**](classical-ml/mlondschien-biosphere.md) | Random forests that presort features once: faster than scikit-learn at every size, from 7x on tiny data to 1.17x at 2M rows. | C | ✅ Holds up |
| [**kmedoids (FasterPAM k-medoids clustering)**](classical-ml/kno10-rust-kmedoids.md) | FasterPAM k-medoids in Rust (with a Python wrapper) that runs PAM 7x faster than scikit-learn-extra and FasterPAM 3x to 4x faster than the authors' Java original. | C | ✅ Holds up |
| [**ohe-rs (one-hot encoding)**](classical-ml/genpat-it-ohe-rs.md) | A Rust one-hot encoder for Python that is 15-35x faster than scikit-learn's OneHotEncoder on 10M rows, about 5-7x of it on one thread. | C | ✅ Holds up |
| [**Omikuji (Parabel/Bonsai extreme multi-label classifier)**](classical-ml/natlibfi-omikuji.md) | Rust reimplementation of Parabel and Bonsai extreme multi-label tree classifiers that trains 1.3-1.7x (Parabel) and 2.6-4.6x (Bonsai) faster on four cores at the same precision. | C | ✅ Holds up |
| [**Fwumious Wabbit (Vowpal Wabbit-compatible logistic regression and FFMs)**](classical-ml/outbrain-inc-fwumious-wabbit.md) | A Rust re-implementation of a slice of Vowpal Wabbit (logistic regression and field-aware factorization machines) that trains about 5x to 8x faster than VW 8.9.2 on its own benchmark. | A | 🟡 Holds up in part |
| [**hdbscan-rs (HDBSCAN density clustering)**](classical-ml/jasonlovesdoggo-hdbscan-rs.md) | HDBSCAN in Rust with scikit-learn-compatible labels; 3.3x to 126x faster than sklearn's single-threaded default on 4 cores, 1.2x to 3.4x faster than fast-hdbscan. | A | 🟡 Holds up in part |
| [**crfs (pure Rust port of CRFsuite tagging)**](classical-ml/messense-crfs-rs.md) | Pure Rust reader and Viterbi tagger for CRFsuite models; 579 vs 1185 ns per call on a toy model, where the C side pays for its binding's string conversions. | C | 🟡 Holds up in part |
| [**ferrolearn (Rust scikit-learn equivalent with Python bindings, against scikit-learn)**](classical-ml/dollspace-gay-ferrolearn.md) | Rust scikit-learn clone whose 1.4-9.8x geomeans lean on 50-row datasets; at 10,000 rows predict is mostly slower than scikit-learn, though iterative linear-model fits are 2-116x faster. | C | 🟡 Holds up in part |
| [**holomap (deterministic UMAP)**](classical-ml/mnmal-ai-holomap.md) | Seeded, bit-reproducible UMAP in pure Rust; its README times it at ~4.6 s against umap-learn's ~28 s on 1,000 points, with no published baseline harness. | C | 🟡 Holds up in part |
| [**OchreML (scikit-learn-compatible estimators in Rust)**](classical-ml/arufadesuwa-ochreml.md) | Rust reimplementation of 63 scikit-learn estimators; its 103x-over-sklearn headline is measured on datasets of a few hundred rows, where sklearn's Python overhead dominates. | C | 🟡 Holds up in part |
| [**Redwood (extremely randomized trees)**](classical-ml/mikebenfield-redwood.md) | 2018 extra-trees forest, 2x faster training and about 30x faster prediction than scikit-learn in one run, using half-precision features and AVX2. | C | 🟡 Holds up in part |
| [**rusket (Rust market-basket analysis and recommender library for Python)**](classical-ml/bmsuisse-rusket.md) | Rust FP-Growth, Eclat and ALS/BPR recommenders for Python; real gains over LibRecommender, but the 140x-vs-PySpark and 105x-vs-implicit headlines rest on toy or unreproducible setups. | C | 🟡 Holds up in part |
| [**Thermite (thermite-ml, Rust scikit-learn drop-in, against scikit-learn)**](classical-ml/kartavyadikshit-thermite.md) | Young Rust reimplementation of scikit-learn estimators whose 2-18x speedup claims come from selected single-shot rows; its own full results include slower models and mismatched tolerances. | C | 🟡 Holds up in part |
| [**varlingam-rs (LiNGAM causal discovery, against Python lingam)**](classical-ml/edy-os-varlingam-rs.md) | Rust rewrite of Python lingam's VarLiNGAM, DirectLiNGAM and RCD, claiming 15-50x speedups with no published benchmark code. | C | 🟡 Holds up in part |
| [**vtext**](classical-ml/rth-vtext.md) | Rust text vectorizers with Python bindings that built bag-of-words matrices 5x faster than scikit-learn 0.20 on one core. | C | 🟡 Holds up in part |
| [**boruta-rs (Rust Boruta feature selection with Python bindings, against BorutaPy and R Boruta)**](classical-ml/nurtal-borusta.md) | Rust Boruta feature selector claiming 2.4x over BorutaPy on one synthetic dataset, using a different importance measure that selects different features, with no published harness. | D | 🟡 Holds up in part |
| [**LeNLP (Rust-backed text vectorizers and FlashText for Python)**](classical-ml/raphaelsty-lenlp.md) | Rust CountVectorizer, TfidfVectorizer, BM25 and FlashText for Python; about 2x scikit-learn in its original charts, with the newer charts extrapolated rather than measured. | D | 🟡 Holds up in part |
| [**datarust (scikit-learn-style preprocessing and classical ML in Rust)**](classical-ml/genc-murat-datarust.md) | Rust sklearn-style preprocessing; its 153-380x ColumnTransformer win is a harness bug, real gains are 3-13x on encoders/scalers, slower on PCA. | A | ❌ Doesn't hold up |
| [**fast-umap (GPU parametric UMAP, against umap-rs)**](classical-ml/eugenehp-fast-map.md) | GPU parametric UMAP whose '4.7x faster than umap-rs' pits 50 GPU epochs against 200 CPU epochs plus a naive k-NN written into the benchmark. | C | ❌ Doesn't hold up |
| [**sklears (scikit-learn-compatible machine learning in Rust, against scikit-learn)**](classical-ml/cool-japan-sklears.md) | Rust scikit-learn clone whose 4-52x speedup table has no harness and is contradicted by its own README, which says parity with scikit-learn is still ongoing. | D | ❌ Doesn't hold up |

## [Statistical models (mixed-effects and regression)](statistical-models/README.md)

**The default:** R lme4/stats or Python statsmodels.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Evalica (Rust-core Elo and Bradley-Terry leaderboards, against Chatbot Arena's and Arena-Hard's Python code)**](statistical-models/dustalov-evalica.md) | Rust-core toolkit for Elo and Bradley-Terry leaderboards: about 44x faster than Chatbot Arena's scikit-learn Bradley-Terry fit, but only 1.2-2.4x faster than NumPy for most methods. | A | ✅ Holds up |
| [**fixreg / fereg (high-dimensional fixed-effects regression for R, Python and Stata on one Rust core)**](statistical-models/leoliu0-fereg.md) | A Rust fixed-effects regression engine with fixest-compatible R syntax that ran 5x faster than fixest on plain OLS and 16-100x faster on Poisson and hard fixed-effect graphs at 10M rows. | A | ✅ Holds up |
| [**bsts-causalimpact (CausalImpact for Python with a Rust Gibbs sampler)**](statistical-models/yuminosukesato-bsts-causalimpact.md) | A Python CausalImpact whose Rust Gibbs sampler runs the R bsts model 11-31x faster than R's CausalImpact. | C | ✅ Holds up |
| [**changeforest (random-forest multiple change point detection)**](statistical-models/mlondschien-changeforest.md) | Rust random-forest change point detector for Python and R; 2.6 s where R's ecp takes 5356 s on a 13,611-observation data set, and the most accurate method in its study. | C | ✅ Holds up |
| [**dml-rs (double/debiased machine learning in Rust, for Python and R)**](statistical-models/asadgudzevic94-dml-rs.md) | A Rust reimplementation of DoubleML that returns the same estimates 1.7-11x faster, and runs 15-93x faster than causal-inference R packages written in plain R. | C | ✅ Holds up |
| [**infomeasure-rs (information-theoretic measures and estimators)**](statistical-models/codeberg-org-cbueth-infomeasure-rs.md) | Rust port of the infomeasure entropy/MI/transfer-entropy estimators; single-threaded it averages 9.3x faster than the Python reference and 3.7-34.5x faster than JIDT per measure. | C | ✅ Holds up |
| [**PALB (exact least-absolute-deviations line fitting, Rust with Python API)**](statistical-models/sv-97-piecewise-affine-lower-bounding.md) | Exact L1 line fitting in Rust: half the real-data problems within 1.8x of the best time, where CPLEX needs 15.89x and R's L1pack 66.35x, with identical objectives. | C | ✅ Holds up |
| [**pelt (Pruned Exact Linear Time changepoint detection, Rust with Python bindings)**](statistical-models/cemsbv-pelt.md) | Rust PELT changepoint detector, callable from Python, that runs 240-4174x faster than ruptures on the author's synthetic signals. | C | ✅ Holds up |
| [**polars-ols (least-squares regression as a Polars plugin, in Rust)**](statistical-models/azmyrajab-polars-ols.md) | Polars expressions for OLS, ridge, WLS, elastic net, rolling and recursive least squares, several times faster than the NumPy, scikit-learn and statsmodels round trip on small and wide problems. | C | ✅ Holds up |
| [**topica (topic models in Rust for Python: STM, LDA, keyATM and more)**](statistical-models/nealcaren-topica.md) | Rust topic-model library for Python that fits STM 1.8x (1 core) to 5x (8 cores) faster than R stm to convergence, and matches MALLET on LDA. | C | ✅ Holds up |
| [**rscopulas (Rust copula and vine-copula library with Python bindings)**](statistical-models/alexwox-rscopulas.md) | A Rust copula library for Python that is 20-500x faster than R's VineCopula but only about 1.1-1.4x faster than pyvinecopulib at fitting vines. | A | 🟡 Holds up in part |
| [**lme-rs (mixed-effects models in Rust, against R lme4 and Julia MixedModels.jl)**](statistical-models/x4g4p3x-lme-rs.md) | Rust mixed-effects models with lme4-style formulas; beats lme4 on small textbook fits but trails Julia's MixedModels.jl on larger crossed and nested designs. | C | 🟡 Holds up in part |
| [**smoothbp (R package with a Rust MCMC sampler for smoothed piecewise regression)**](statistical-models/abindoff-smoothbp.md) | R package with a Rust Metropolis-within-Gibbs/HMC sampler for smoothed change-point models; 28 s vs brms's 90 s on one fit, but that includes Stan compilation and per-parameter efficiency is mixed. | C | 🟡 Holds up in part |
| [**Vectrix (time-series forecasting library with a built-in Rust engine)**](statistical-models/eddmpython-vectrix.md) | A forecasting library whose Rust extension speeds up its own Python models 5-10x end to end; it has no speed comparison against statsforecast or statsmodels. | D | 🟡 Holds up in part |
| [**Farseer (Prophet-style forecasting with a Rust core, against Prophet)**](statistical-models/ryanbieber-farseer.md) | Prophet look-alike with a Rust core that runs Prophet's own Stan model through the same CmdStan L-BFGS; its 5-10x speedup has no benchmark behind it. | D | ❌ Doesn't hold up |

## [Technical analysis indicators](technical-analysis/README.md)

**The default:** ta-rs (the ta crate) for Rust streaming indicators; TA-Lib in Python.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fugazi (incremental trading indicators and backtesting engine, Rust with Python bindings)**](technical-analysis/acpuchades-fugazi.md) | Streaming (per-bar) indicators that match or beat TA-Lib's array C code on most indicators, with a stated 3.5x loss on stddev for accuracy. | A | ✅ Holds up |
| [**volas (OHLCV DataFrame and technical indicators for Python)**](technical-analysis/kaelzhang-volas.md) | Rust-backed OHLCV DataFrame for Python: refreshes indicators on a new bar in under 1 µs against about 15 µs for TA-Lib recomputing. | A | ✅ Holds up |
| [**ferro-ta (Rust technical-analysis indicators for Python and other languages)**](technical-analysis/pratikbhadane24-ferro-ta.md) | Rust indicator library with TA-Lib-style API; near parity with TA-Lib on a curated 12, slower on 29 of 55 in its own full table. | A | 🟡 Holds up in part |
| [**RaptorBT (Rust strategy runtime's indicator library, against TA-Lib)**](technical-analysis/alphabench-raptorbt.md) | Rust backtesting and live-trading runtime whose indicators are mostly slower than TA-Lib one at a time, and 3-10x faster only when expressions share work or parameters are swept. | A | 🟡 Holds up in part |
| [**talib-rs (pure-Rust TA-Lib replacement, against C TA-Lib)**](technical-analysis/0xcjun-talib-rs.md) | Bit-exact, C-free TA-Lib replacement with 158 indicators: median speed equal to C TA-Lib, with 1.5-10x wins on a handful of indicators at long series. | A | 🟡 Holds up in part |
| [**Wickra (technical-analysis indicators)**](technical-analysis/wickra-lib-wickra.md) | Streaming technical indicators far faster than recompute-per-tick Python libraries; in Rust, ta-rs streams all six measured indicators faster and only its SIMD batch beats kand. | A | 🟡 Holds up in part |
| [**OpenAlgo Python library (indicators moved from Numba to a Rust core)**](technical-analysis/marketcalls-openalgo-python-library.md) | OpenAlgo's indicators rewritten in Rust; the 50-2,500x speedups are against the old Numba kernels run without the JIT, so they overstate the gain. | C | 🟡 Holds up in part |
| [**ta-tools (Rust/WebAssembly technical-analysis indicators for JavaScript)**](technical-analysis/bnn1-ta-tools.md) | Technical-analysis indicators in Rust compiled to WASM that beat JavaScript libraries on large batch calculations but are level or slower on small inputs and single streaming updates. | C | 🟡 Holds up in part |
| [**Haze-Library (Rust technical-analysis indicators for Python, PyPI: haze-library)**](technical-analysis/kwannz-haze.md) | A proprietary-licensed Rust indicator library whose 5-8x-over-TA-Lib table has no benchmark code behind it. | D | ❌ Doesn't hold up |

## [Chess move generation](chess/README.md)

**The default:** Stockfish's move generator (C++), or the chess crate in Rust.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ruci (UCI chess-engine protocol messages, parsing and I/O)**](chess/tigerros-ruci.md) | UCI protocol crate: parses engine info lines 3.4x faster than shakmaty-uci and 23x faster than vampirc-uci, costs that rarely matter next to search. | C | ✅ Holds up |
| [**shakmaty (chess move generation)**](chess/niklasf-shakmaty.md) | Chess and chess-variant rules library used by lichess tooling; its 2019 perft snapshot beat Stockfish 8's perft and trailed the chess crate by about 25%. | C | ✅ Holds up |
| [**ultrachess (Rust chess core compiled to WebAssembly, for JavaScript)**](chess/yahorbarkouski-ultrachess.md) | A magic-bitboard chess move generator in Rust/WASM for JavaScript whose ~55x-over-chess.js perft claim compares a bulk-counting perft against a cited chess.js figure. | C | 🟡 Holds up in part |

## [Game rules, scoring and difficulty calculation](game-logic/README.md)

**The default:** The game's own reference implementation (for osu!: osu!lazer's C# difficulty and performance calculators).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**peace-performance-python (rosu-pp osu! pp calculator for Python)**](game-logic/pure-peace-peace-performance-python.md) | Python bindings to rosu-pp that compute osu! pp 1.4x to 2.1x faster than oppai-ng per map, more on longer maps; stale since 2022. | C | ✅ Holds up |
| [**rosu-pp (osu! difficulty and performance calculation)**](game-logic/maxohn-rosu-pp.md) | Rust port of osu!lazer's star rating and pp calculators for all four modes; about 6-7x faster than the C# originals in its author's 100-map benchmark. | C | ✅ Holds up |

## [Forward error correction (Viterbi and Reed-Solomon)](forward-error-correction/README.md)

**The default:** Phil Karn's libfec (C) for Viterbi and CCSDS Reed-Solomon decoding.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fec (Viterbi and Reed-Solomon decoders)**](forward-error-correction/brian-armstrong-fec.md) | Viterbi and CCSDS Reed-Solomon decoders bit-compatible with libfec; it beats libfec's best by 2-7% on the common k=7 and k=9 codes, about 2.8x on k=9 rate 1/3 and k=15, and 2-3x on Reed-Solomon. | A | 🟡 Holds up in part |

## [GPU compute and graphics APIs](gpu-compute/README.md)

**The default:** CUDA C++ or cuBLAS through bindings (cudarc) for NVIDIA compute; wgpu for portable compute and graphics.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Naga (shader translator, SPIR-V to MSL path)**](gpu-compute/gfx-rs-wgpu-naga.md) | Pure-Rust shader translator behind wgpu; in the gfx-rs team's 2021 Dota 2 test it translated SPIR-V to Metal shading language about 4x faster than SPIRV-Cross. | C | ✅ Holds up |
| [**cuda-oxide (Rust-to-PTX compiler backend)**](gpu-compute/nvlabs-cuda-oxide.md) | NVIDIA's rustc backend for writing CUDA kernels in Rust; an independent study puts it at parity to 41% slower than hand-written CUDA C++, never faster. | B | 🟡 Holds up in part |
| [**CubeCL (GPU kernels in Rust: matmul and GEMV)**](gpu-compute/tracel-ai-cubecl.md) | Write GPU kernels once in Rust and JIT them for CUDA, ROCm, Metal, Vulkan, WebGPU and CPU; its matmul and GEMV match cuBLAS and LibTorch on CUDA rather than beat them. | C | 🟡 Holds up in part |
| [**krnl (Vulkan compute kernels written in Rust)**](gpu-compute/charles-r-earp-krnl.md) | Rust GPGPU kernels on Vulkan; runs saxpy at CUDA's speed on its author's GPU but is not faster than CUDA, except at allocation thanks to a suballocator. | C | 🟡 Holds up in part |
| [**std::offload (GPU offload built into rustc through LLVM Offload)**](gpu-compute/rustc-offload.md) | Experimental rustc support for offloading ordinary Rust functions to NVIDIA and AMD GPUs; near hand-written CUDA/HIP on most RAJAPerf kernels, up to 46% slower on small ones. | C | 🟡 Holds up in part |
| [**Blade (blade-graphics GPU abstraction)**](gpu-compute/kvark-blade.md) | A lean Vulkan/Metal/GLES abstraction from a former wgpu lead; about as fast as wgpu in its own draw-call-heavy bunnymark, and well behind wgpu-hal. | D | 🟡 Holds up in part |
| [**gfx-portability (Vulkan Portability on Metal through gfx-hal)**](gpu-compute/gfx-rs-portability.md) | A 2018 Rust prototype of Vulkan on Metal that ran Dota 2 up to about 1.18x faster than that year's MoltenVK on one laptop and within a few percent elsewhere; unmaintained. | C | ❌ Doesn't hold up |
| [**Emu (em: macro that offloads Rust loops to the GPU)**](gpu-compute/calebwin-emu.md) | Abandoned macro that offloads Rust for loops to OpenCL; its 'up to 300x speedup' was never backed by a published benchmark. | D | ❌ Doesn't hold up |

## [Images](images/README.md)

**The default:** The image crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@neplex/vectorizer (VTracer raster-to-SVG for Node.js, against imagetracerjs and potrace)**](images/neplextech-vectorizer.md) | VTracer's Rust raster-to-SVG tracer for Node.js, 4.5x faster than imagetracerjs and 6.8x faster than potrace on the project's sample image. | A | ✅ Holds up |
| [**butteraugli (pure Rust perceptual image-difference metric)**](images/imazen-butteraugli.md) | Pure Rust port of libjxl's Butteraugli image-difference metric that matches its scores to within 0.0002% and runs 1.5x to 2.2x faster single-threaded, more with rayon. | A | ✅ Holds up |
| [**fast_image_resize (SIMD image resizing)**](images/cykooz-fast-image-resize.md) | SIMD image resizer that downsizes 5-27x faster than the image crate's resize, depending on filter, pixel format and CPU. | A | ✅ Holds up |
| [**irradiance (Rust DNG raw decoder and developer for Python/PyTorch)**](images/jysf-pyirradiance.md) | Rust DNG decoder for PyTorch data loading that packs raw Bayer tensors about 2x faster than rawpy/LibRaw; full develop is only about 13% faster. | A | ✅ Holds up |
| [**jpeg-lossless-wasm (DICOM JPEG Lossless decoder in Rust/WebAssembly, against jpeg-lossless-decoder-js)**](images/arifsisman-jpeg-lossless-wasm.md) | Rust/WebAssembly DICOM JPEG Lossless decoder, a drop-in for jpeg-lossless-decoder-js that decoded 5.2-9.8x faster in Node and 6.6-11.2x in Chromium with identical output. | A | ✅ Holds up |
| [**oxipng (lossless PNG optimizer)**](images/oxipng-oxipng.md) | Multithreaded lossless PNG optimizer; an independent run found it 1.2x-8.4x faster than optipng at default settings on 14 images, with smaller files on 12. | B | ✅ Holds up |
| [**png (image-rs PNG decoder, 0.18)**](images/image-rs-image-png.md) | The image crate's safe-Rust PNG codec; decodes about 1.9x faster than libpng and 1.4x-1.9x faster than spng across the 2848-image QOI corpus. | B | ✅ Holds up |
| [**fast-thumbhash (ThumbHash image placeholder encoder and decoder)**](images/vectorprivacy-fast-thumbhash.md) | Rewrite of the thumbhash crate's ThumbHash encoder and decoder; the author measured both about 12x faster on a 100x75 image, with perceptually identical but not bit-identical hashes. | C | ✅ Holds up |
| [**image 0.25: JPEG decoding switched to zune-jpeg**](images/image-rs-image-zune-jpeg-decoder.md) | Since 0.25.0 the image crate decodes JPEG with zune-jpeg instead of jpeg-decoder; upgrading gets the 1.5-2x faster decoder for free. | C | ✅ Holds up |
| [**Imageflow (imageflow_tool)**](images/imazen-imageflow.md) | Image resizing tool and library that resized JPEG batches 7.6-17.5x faster than ImageMagick and about 2.5x faster than libvips in the project's 2020 run. | C | ✅ Holds up |
| [**jpeg-rusturbo (SIMD JPEG encoder)**](images/naoto256-jpeg-rusturbo.md) | Pure-Rust JPEG encoder with SIMD kernels ported from libjpeg-turbo; about 5x faster than the image crate's scalar encoder on one thread, 7-10x with threads. | C | ✅ Holds up |
| [**jpgfromraw (embedded JPEG extraction from RAW files, against exiftool)**](images/cdown-jpgfromraw.md) | Pulls embedded preview JPEGs out of RAW photos about 15x faster than exiftool by reading only the bytes it needs. | C | ✅ Holds up |
| [**libblur (SIMD Gaussian, stack and box blurs)**](images/awxkee-libblur.md) | Pure-Rust SIMD blur library whose Gaussian blur ran 2.1x to 4.2x faster than OpenCV's (up to 8.8x in fixed point) and stack blur 1.6x to 2.0x faster, in its author's unnamed-hardware tests. | C | ✅ Holds up |
| [**purr / purrmitive (primitive image approximation)**](images/chux0519-purr.md) | Rust port of Fogleman's primitive; the author's hyperfine run is 1.2x to 3.9x faster than the Go original at the same search budget. | C | ✅ Holds up |
| [**qoi (Python QOI image codec, wrapping the qoi Rust crate)**](images/kodonnell-qoi.md) | QOI image encoding and decoding for NumPy arrays from Python, 4-60x faster to encode than PNG via Pillow or OpenCV at the cost of larger files. | C | ✅ Holds up |
| [**quantette (Wu and k-means colour quantization)**](images/ianmanske-quantette.md) | Image colour quantizer whose k-means mode matched imagequant's accuracy at 3.3x to 10.8x its speed without dithering (1.1x to 4.6x with), on its author's unnamed machine. | C | ✅ Holds up |
| [**rebinning (area-conserving 2D rebinning and image downscaling in Rust, PyPI: rebinning)**](images/domidre-rebinning.md) | A single-threaded Rust area-rebinning library that downscales images about 2-4x faster than OpenCV's INTER_AREA in its own benchmark. | C | ✅ Holds up |
| [**rusty_jpeg (pure-Rust JPEG decoder and encoder, decode path)**](images/remade-with-rust-rusty-jpeg.md) | Pure-Rust JPEG codec forked from jpeg-decoder and jpeg-encoder whose decoder measured 1.2x to 1.6x faster than zune-jpeg on every layout in the authors' interleaved runs. | C | ✅ Holds up |
| [**sc_extract (Supercell game asset extractor)**](images/ariusx7-sc-extract.md) | Rust port of the Python Supercell asset extractors; author's timings show sprite extraction under 20 s instead of over 4 minutes. | C | ✅ Holds up |
| [**yuv (yuvutils-rs, YUV and RGB conversion)**](images/awxkee-yuvutils-rs.md) | Pure-Rust YUV/RGB conversion that matches or beats libyuv: 1.2x-2.4x faster on Apple M3 and roughly at parity (0.88x-1.9x) on AVX2/AVX-512 Linux, without a C build. | C | ✅ Holds up |
| [**@next/safe-image-optimization (sandboxed Rust image pipeline for next/image, against sharp)**](images/vercel-labs-next-safe-image-optimization.md) | Vercel's memory-safe, process-isolated image optimizer for next/image: slightly faster than sharp on small images, less than half its throughput on photo-sized ones. | A | 🟡 Holds up in part |
| [**blazediff (Rust image diff, core-native binary)**](images/teimurjan-blazediff.md) | SIMD Rust image differ; 5.1x to 5.9x faster than odiff on differing 4K images, but about 1.5x to 2x on identical or small images. | A | 🟡 Holds up in part |
| [**FerrumPixel (Rust image preprocessing pipeline for Python)**](images/shivammalge-ferrumpixel.md) | A Rust image-preprocessing chain for Python that is slower than OpenCV per image (0.54x) and wins batches only by using all cores against a sequential baseline. | A | 🟡 Holds up in part |
| [**FlashRaw (camera RAW decoder)**](images/ybouane-flashraw.md) | Pure-Rust camera RAW decoder that is 12-19x faster than LibRaw with all cores and 2-3.4x on one thread. | A | 🟡 Holds up in part |
| [**libjpeg-turbo-rs**](images/developer0hye-libjpeg-turbo-rs.md) | Pure-Rust port of libjpeg-turbo; decodes up to 23% faster than C at most x86-64 sizes and beats zune-jpeg in 31 of 34 cases, but portable encoding trails C by 0%-8%. | A | 🟡 Holds up in part |
| [**resize (image resampling)**](images/pistondevelopers-resize.md) | Simple pure-Rust resampler that is 1.3x-2.3x faster than the image crate's resize, but 4x-10x slower than fast_image_resize. | A | 🟡 Holds up in part |
| [**@napi-rs/image (image transform and encoding for Node.js, against sharp)**](images/brooooooklyn-image.md) | Rust image pipeline for Node.js (image-rs with libwebp, libavif, mozjpeg and oxipng) that beat sharp by 1.1x-1.2x at default settings in 2022, and by 1.8x only for WebP with a bigger thread pool. | B | 🟡 Holds up in part |
| [**mozjpeg (MozJPEG/libjpeg-turbo bindings, decoding)**](images/imageoptim-mozjpeg-rust.md) | Rust bindings to MozJPEG's libjpeg-turbo decoder; 1.1-1.3x faster than the image crate's zune-jpeg on baseline JPEGs, about even on progressive ones. | B | 🟡 Holds up in part |
| [**qoi (QOI image format encoder and decoder)**](images/aldanor-qoi-rust.md) | Pure-Rust QOI codec; QOI encodes about 29x faster than libpng's PNG, but its decode lead shrinks against today's png crate and files are 16% larger. | B | 🟡 Holds up in part |
| [**webp (libwebp bindings, decoding)**](images/jaredforth-webp.md) | Rust bindings to Google's libwebp; decodes lossy WebP faster than the image crate's pure-Rust decoder, by up to 1.4x or by 2.5-3x depending on who measured. | B | 🟡 Holds up in part |
| [**zune-png (PNG decoder)**](images/etemesi254-zune-image-zune-png.md) | Pure-Rust PNG/APNG decoder; faster than the png crate on 8-bit interlaced images, but png 0.18 is faster on average across a 2,848-image corpus. | B | 🟡 Holds up in part |
| [**blurhash-rs (Rust BlurHash with Node.js and Python bindings)**](images/rjulius23-blurhash-rs.md) | Rust BlurHash for Node.js and Python whose 445x headline pits native Rust and a downsampling encoder against blurhash-python; the like-for-like decode gain is about 100x. | C | 🟡 Holds up in part |
| [**color-thief-rs for Node (Neon binding of color-thief-rs, against the color-thief npm package)**](images/meriadec-node-color-thief-rs.md) | A 2018 Neon binding of color-thief-rs, 3x faster than the color-thief npm package on one gradient JPEG. | C | 🟡 Holds up in part |
| [**heic-rs (pure-Rust HEIC decoder)**](images/tbraun96-heic-rs.md) | Permissively licensed, unsafe-free HEIC decoder; 1.07x to 4.28x faster than the AGPL heic crate on four synthetic images, mostly from decoding grid tiles in parallel. | C | 🟡 Holds up in part |
| [**imgkit (napi-rs image processing for Bun and Node.js, formerly bun-image-turbo)**](images/nexus-aissam-imgkit.md) | A napi-rs image library for Bun and Node.js whose 950x headline is header-only metadata reading; resizing and transforms are 1.2-1.6x faster than sharp. | C | 🟡 Holds up in part |
| [**LastPNG (lossless PNG encoder)**](images/homm-lastpng.md) | Fast lossless PNG encoder: about 16x libpng at level 6 and 1.65x to 2.8x the png crate's fast presets. | C | 🟡 Holds up in part |
| [**moxcms (ICC color management)**](images/awxkee-moxcms.md) | Pure-Rust ICC color management that its author measured 3x-7x faster than Little CMS, on a benchmark that mostly gives lcms2 a different destination profile and is no longer published. | C | 🟡 Holds up in part |
| [**mozjpeg-rs (safe Rust port of the mozjpeg encoder)**](images/imazen-mozjpeg-rs.md) | Safe Rust mozjpeg encoder with byte-identical output; 6% faster than C with trellis on one synthetic image, 4.6x slower without it. | C | 🟡 Holds up in part |
| [**mtpng (multithreaded PNG encoder)**](images/bvibber-mtpng.md) | Parallel PNG encoder; in 2018 it beat libpng 1.5x on one x86 thread and much more with many, but lost single-threaded on 32-bit ARM and was never compared with the png crate. | C | 🟡 Holds up in part |
| [**picture (image buffers, views and processing)**](images/vxpm-picture.md) | Image buffer and view crate that matched image 0.24 on three of five benchmarks and ran about 2x faster on pixel diffing and Lanczos upsampling. | C | 🟡 Holds up in part |
| [**Puhu (Pillow-compatible image library for Python, in Rust)**](images/bgunebakan-puhu.md) | A Pillow-like image API on Rust's image crate that opens and saves about 1.5-2x faster than Pillow but resizes and thumbnails slower. | C | 🟡 Holds up in part |
| [**ril (Rust Imaging Library)**](images/jay3332-ril.md) | High-level Rust imaging crate with animation and text support; 902 vs 940 ms against image-rs on a GIF benchmark, 1.53 vs 2.43 ms rendering text. | C | 🟡 Holds up in part |
| [**zenjpeg (JPEG decoder and jpegli-style encoder)**](images/imazen-zenjpeg.md) | Pure-Rust JPEG codec descended from jpegli; decodes within 6% of libjpeg-turbo on baseline files and 1.35x faster on progressive ones. | C | 🟡 Holds up in part |
| [**zenwebp (pure-Rust WebP, lossy decoding)**](images/imazen-zenwebp.md) | AGPL-licensed pure-Rust fork of image-webp; measured about 2x faster than image-webp in February 2026 and now reports lossy decoding 10-17% faster than C libwebp. | C | 🟡 Holds up in part |
| [**fastblur (box-blur approximation of Gaussian blur)**](images/fschutt-fastblur.md) | Linear-time Gaussian blur approximation (three box blurs) whose cost is independent of radius: 8 ms where imageproc took 4 ms at 3 px and 28 ms at 10 px. | D | 🟡 Holds up in part |
| [**jxl-rs (JPEG XL decoder in Chrome and Firefox)**](images/libjxl-jxl-rs.md) | The pure-Rust JPEG XL decoder shipping in Chrome and Firefox; claims parity with C++ libjxl, and the one third-party run on a 100 MP lossless image is consistent with that. | D | 🟡 Holds up in part |
| [**rusty_gif (GIF codec fork of image-gif with content-routed quantization, against FFmpeg palettegen)**](images/remade-with-rust-rusty-gif.md) | Fork of the gif crate that picks a quantizer per frame by colour count; its 1.5-2.5x-faster-than-FFmpeg claim is a bare range with no data, hardware or harness. | D | 🟡 Holds up in part |
| [**color-thief-rs (dominant-colour palette extraction, a port of color-thief)**](images/razrfalcon-color-thief-rs.md) | Rust port of color-thief whose '150x faster than JS' has no JavaScript measurement behind it; an independent 2018 Node.js comparison found about 3x. | B | ❌ Doesn't hold up |
| [**rav1e (AV1 encoder, used for AVIF through ravif and the image crate)**](images/xiph-rav1e.md) | Rust AV1 encoder billed as "the fastest"; a third-party AVIF test found it about 2.5x slower than libaom and 5x slower than SVT-AV1 at matched quality. | B | ❌ Doesn't hold up |
| [**spng (Rust bindings to libspng)**](images/aloucks-spng-rs.md) | Rust bindings to the C libspng decoder; its 3-5x lead over the png crate is from png 0.17, and png 0.18 now decodes faster than spng. | B | ❌ Doesn't hold up |
| [**@theresav/graphics (TheresaV Graphics)**](images/blckrose08-theresav-graphics.md) | One-week-old Rust image and canvas addon whose 2.5x-over-sharp and 14.6x-over-Skia claims compare bilinear to Lanczos3 and a near-empty canvas. | C | ❌ Doesn't hold up |
| [**imgrs (Pillow-compatible image library for Python, in Rust)**](images/grandpaej-imgrs.md) | Pillow-like Python image library in Rust; its 196x-faster-loading headline is a lazy open rounded to 0.00 ms, and Pillow still wins rotate, crop and several filters. | C | ❌ Doesn't hold up |
| [**lazy-image (Rust image engine for Node.js, against sharp)**](images/albert-einshutoin-lazy-image.md) | Self-contained Rust image engine for Node; launched as faster than sharp, but its own July 2026 benchmark has sharp faster in 6 of 8 cases. Smaller JPEGs via mozjpeg. | C | ❌ Doesn't hold up |
| [**Photon (photon-rs, Rust and WebAssembly image processing)**](images/silvia-odwyer-photon.md) | Rust/WebAssembly image-effects library advertised as faster than ImageMagick and PIL; its only published comparison has libvips winning on JPEG and no real PIL numbers. | C | ❌ Doesn't hold up |
| [**png_pong (pure Rust PNG/APNG encoder and decoder)**](images/aldaronlau-png-pong.md) | Safe pure-Rust PNG/APNG codec derived from lodepng; faster than lodepng but slower than the default png crate in its own benchmarks. | C | ❌ Doesn't hold up |
| [**zune-jpeg (JPEG decoder)**](images/etemesi254-zune-image-zune-jpeg.md) | Pure-Rust JPEG decoder, 1.5-2x faster than jpeg-decoder per its author; it is now the image crate's default JPEG decoder. | C | ❌ Doesn't hold up |
| [**png-decoder (mpizenberg's nom-based PNG decoder)**](images/mpizenberg-png-decoder.md) | 2019 experiment in a nom-based PNG decoder that beat png 0.15 on 5 of 7 images and by 2-4x in wasm; never published, incomplete, and the png crate has since overtaken libpng. | D | ❌ Doesn't hold up |
| [**png-resizer (PNG resizing CLI on fast_image_resize)**](images/cumulus13-png-resizer.md) | Small PNG resizing CLI over fast_image_resize; its 3-5x-faster-than-ImageMagick figure is not backed by any published measurement. | D | ❌ Doesn't hold up |
| [**saturnix-filter (Rust film-look photo filters for Pillow images, aimed at Raspberry Pi)**](images/oberbichler-saturnix-filter.md) | Rust film-look filters for Pillow images on a Raspberry Pi; the 47-134x speedups are against unpublished Python code and use all four cores. | D | ❌ Doesn't hold up |

## [3D rendering](3d-rendering/README.md)

**The default:** Blender (Cycles or EEVEE) run headless with blender -b.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Jolteon (headless 3D renderer for AI agents)**](3d-rendering/wrong-nebula-jolteon.md) | 1 MB Rust renderer for agent pipelines; its 7x lead over headless Blender pits its GPU path tracer against Cycles on the CPU, and CPU to CPU it was 2x to 6.9x faster per process. | C | 🟡 Holds up in part |

## [GPU texture compression (BCn/ASTC)](texture-compression/README.md)

**The default:** Microsoft DirectXTex (texconv) for BCn, ARM astcenc for ASTC.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rusty_dds (pure-Rust DDS container, BCn and ASTC texture codec)**](texture-compression/remade-with-rust-rusty-dds.md) | Pure-Rust DDS toolkit whose BC7 encoder is two orders of magnitude faster than DirectXTex's BC7_QUICK per core; its '24/24 faster' encode headline is mostly threads. | C | 🟡 Holds up in part |

## [Computer vision and OCR](computer-vision/README.md)

**The default:** OpenCV, Pillow or Tesseract.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**realtime_ndt_scan_matcher (TIER IV's Rust port of Autoware's NDT scan matcher)**](computer-vision/tier4-realtime-core.md) | ROS-free, no_std-capable Rust port of Autoware's NDT lidar scan matcher; 0.08x-0.77x the C++ kernel's worst-case align time and a 5x lower median on real on-map frames. | A | ✅ Holds up |
| [**ultrafast-pycocotools (bit-exact Rust replacement for pycocotools' COCO evaluation)**](computer-vision/developer0hye-ultrafast-pycocotools.md) | A drop-in COCO/COCOeval replacement whose Rust core reproduces pycocotools' metric arrays bit for bit, 25-91x faster on COCO val2017 with far less memory. | A | ✅ Holds up |
| [**hotcoco (Rust drop-in replacement for pycocotools, with LVIS, panoptic and tracking metrics)**](computer-vision/derekallman-hotcoco.md) | A Rust COCO evaluator with pycocotools' API and bit-identical metric arrays, 58-133x faster than pycocotools on COCO val2017, plus LVIS, Open Images, panoptic, semantic and tracking metrics. | B | ✅ Holds up |
| [**augrs (Rust image augmentation for Python, Albumentations-style)**](computer-vision/dat-cool-repo-augrs.md) | Rust image-augmentation library for Python that runs an Albumentations-style detection pipeline about 2x faster per thread and scales across threads without worker processes. | C | ✅ Holds up |
| [**digitopo (Rust digital-topology library for Python: simple points, skeletons, topological watershed)**](computer-vision/alainlebret-digitopo.md) | A Rust port of the Pink digital-topology library with identical results; point classification is about 25x faster single-threaded and up to 156x on 11 cores. | C | ✅ Holds up |
| [**EventCV (event-camera processing library)**](computer-vision/eventlab-team-eventcv.md) | Rust-backed Python library for event cameras; builds frame representations 2.8-3.7x faster than Tonic or evlib and decodes files 1.1-3.2x faster than the best reader per format. | C | ✅ Holds up |
| [**visloc-rs (structure from motion and visual SLAM in Rust)**](computer-vision/rsasaki0109-visloc-rs.md) | A pure-Rust structure-from-motion and SLAM stack whose COLMAP-port mapper maps the ETH3D DSLR scenes about 7x faster than COLMAP 4.2 on the same matches, at the same accuracy. | C | ✅ Holds up |
| [**kornia-rs (computer vision library, Rust with Python bindings)**](computer-vision/kornia-kornia-rs.md) | Rust computer vision library with Python bindings whose own Jetson benchmarks beat cv2 by 1.4x-4x on most image ops, tie it on JPEG and color conversion, and overstate the rest. | A | 🟡 Holds up in part |
| [**Faint Light (plate solver)**](computer-vision/fschuindt-faint-light.md) | Rust plate solver serving astrometry.net's Nova API from the same index files; 32x faster than astrometry.net as installed, about 6x faster than its solver alone. | C | 🟡 Holds up in part |
| [**fast_morphology (image erosion/dilation, against OpenCV)**](computer-vision/awxkee-fast-morphology.md) | Pure-Rust morphology with arbitrary structuring elements; 3-7.5x faster than IPP-less OpenCV on large kernels, slower on x86 at 9x9. | C | 🟡 Holds up in part |
| [**Vidformer (drop-in cv2 video rendering accelerator)**](computer-vision/ixlab-vidformer.md) | A cv2-compatible shim that records an OpenCV video script and renders it in a parallel Rust engine; its paper shows 2-3x faster full renders and playback that starts in under half a second. | C | 🟡 Holds up in part |
| [**nude-rs (nude crate: skin-region nudity detection)**](computer-vision/kpcyrd-nude-rs.md) | Rust port of the nude.js/nude.py skin-region heuristic; the README's chart shows it classifying images far faster than both, with no published figures. | D | 🟡 Holds up in part |
| [**RapidTag (Rust ArUco / AprilTag marker detector for Python)**](computer-vision/sujithchristopher-rapidtag.md) | An OpenCV-free Rust ArUco/AprilTag detector with pixel-identical corners; about 1.6x faster than OpenCV per frame, with the larger batch figure coming from multi-core vs one-at-a-time. | D | 🟡 Holds up in part |
| [**SpectRust (locate an image on screen)**](computer-vision/bullesta-spectrust.md) | Pure-Rust template search on screenshots, 53 ms vs 150 ms for PyAutoGUI on one icon search. | D | 🟡 Holds up in part |
| [**RustO! (pure-Rust OCR on PaddleOCR models, against Python PaddleOCR)**](computer-vision/byrizki-rusto-rs.md) | Pure-Rust OCR on PaddleOCR models: far smaller binary and memory, but with the same model its published latency is 1.8x Python PaddleOCR's. | C | ❌ Doesn't hold up |

## [Plotting and charts](plotting/README.md)

**The default:** plotters (matplotlib in Python).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ManimGX (Manim API on a Rust/wgpu engine)**](plotting/academa-labs-manimgx.md) | Manim-compatible animation engine on Rust and wgpu: five 1080p60 scenes in 3.1 s against 279 s for ManimCE. | A | ✅ Holds up |
| [**dataviz (plotting library)**](plotting/dataviz-rs-dataviz.md) | A Rust plotting library with its own rasterizer that beats plotters on most charts in its own benchmarks and matplotlib by 8x to 53x. | C | ✅ Holds up |
| [**rustplotlib (matplotlib-compatible plotting with a tiny-skia renderer)**](plotting/thi4gon-rustplotlib.md) | A from-scratch Rust reimplementation of the matplotlib pyplot API that saves simple figures 2-6x faster, with an 18.7x histogram headline and no gain on large line plots. | C | 🟡 Holds up in part |
| [**sdr-heatmap (rtl_power CSV to heatmap image)**](plotting/j2ghz-sdr-heatmap.md) | Rust renderer for rtl_power sweeps that is 12-14x faster than heatmap.py but does not yet draw its frequency header or palettes. | C | 🟡 Holds up in part |

## [Big integers and decimals](big-numbers/README.md)

**The default:** num-bigint and rust_decimal.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**malachite (arbitrary-precision integers)**](big-numbers/mhogrefe-malachite.md) | Pure-Rust port of GMP and FLINT algorithms; 2.4x to 22x faster than num-bigint 0.5 in an independent benchmark, and ahead of GMP via rug on large inputs. | A | ✅ Holds up |
| [**residue-rs (exact integer arithmetic in a Residue Number System)**](big-numbers/supportlibrariesp4droid-residue-rs2-0.md) | Residue-number-system integers: 6.6x to 49x faster than GMP and num-bigint on dot and matrix products, if the data stays in RNS. | A | ✅ Holds up |
| [**rug (GMP big integers through Rust bindings)**](big-numbers/gitlab-com-tspiteri-rug.md) | Safe Rust API over GMP; 2.4x to 11x faster than num-bigint 0.5 in an independent benchmark, and the fastest library at factoring-sized numbers. | A | ✅ Holds up |
| [**ancdec (anchored decimals with separate integer and fraction fields)**](big-numbers/ktg0413-ancdec.md) | Decimals with separate integer and fraction fields in four widths; the 19+19-digit type is 1.05x-1.4x faster than rust_decimal on arithmetic, slower on rem and parse. | A | 🟡 Holds up in part |
| [**dashu (dashu-int arbitrary-precision integers)**](big-numbers/cmpute-dashu.md) | Pure-Rust, permissively licensed big integers (the ibig successor); 1.2x to 1.9x faster than num-bigint 0.5 on million-digit inputs, level with it below that. | A | 🟡 Holds up in part |
| [**decimax (fixed-size floating-point decimals, formerly lean-decimal)**](big-numbers/wubingzheng-decimax.md) | Fixed-size floating-point decimals packed into one integer; 2x-4x faster than rust_decimal on add and multiply in its author's benchmark, slower on some divisions. | A | 🟡 Holds up in part |
| [**libbeef (Rust translation of libbf)**](big-numbers/lifthrasiir-libbeef.md) | Pure-Rust translation of Bellard's libbf arbitrary-precision floats; faster than the C original at small precisions, up to 1.3x slower at large ones. | A | 🟡 Holds up in part |
| [**rust_decimal (128-bit Decimal)**](big-numbers/paupino-rust-decimal.md) | Copy-type 128-bit decimal (28 significant digits): 4x-16x faster than bigdecimal per operation, but no longer among the fastest fixed-size decimals. | A | 🟡 Holds up in part |
| [**fastnum (fixed-width decimals)**](big-numbers/neogenie-fastnum.md) | Copyable fixed-width decimals (64 to 512+ bits); 1.4x to 145x faster than heap-allocated bigdecimal, but slower than rust_decimal in independent tests. | B | 🟡 Holds up in part |
| [**fixed_num (Dec19x19 fixed-point decimal)**](big-numbers/wdanilo-fixed-num.md) | i128 fixed-point decimal with 19 integer and 19 fraction digits; 6x-40x faster than rust_decimal on add, compare and sum, but slower to multiply, divide and parse. | B | 🟡 Holds up in part |
| [**numext (numext-fixed-uint / numext-fixed-hash)**](big-numbers/cryptape-rust-numext.md) | Fixed-width U256/H256 types from Nervos CKB that divided 3x and shifted 5x faster than ethereum-types 0.8. | B | 🟡 Holds up in part |
| [**fixdec (fixed-point decimals, against rust_decimal)**](big-numbers/abso1ut3zer0-fixdec.md) | Fixed-precision decimal types (8 or 12 places) for trading code, plausibly 6-12x faster than rust_decimal per operation but benchmarked on an unnamed machine. | C | 🟡 Holds up in part |
| [**num-prime (primality testing and factorization)**](big-numbers/uutils-num-prime.md) | Number-theory crate whose u64 primality test ran about 24x faster than primal-check and factorization 3.8x faster than number-theory, but 2.5x to 4.5x slower than glass_pumpkin on big integers. | C | 🟡 Holds up in part |
| [**rusty-money (FastMoney)**](big-numbers/varunsrin-rusty-money.md) | Money library whose opt-in FastMoney (i64 minor units) is 2x to 4.3x faster than its rust_decimal-backed Money on single operations; the README's 'up to 5x' overstates its own table. | C | 🟡 Holds up in part |
| [**ibig (pure-Rust big integers, 0.3.6)**](big-numbers/tczajka-ibig.md) | Pure-Rust big integers whose large lead over num-bigint 0.4 is gone: num-bigint 0.5 now matches or beats ibig 0.3.6 on its author's own benchmark. | A | ❌ Doesn't hold up |
| [**astro-float (arbitrary-precision floats)**](big-numbers/stencillogic-astro-float.md) | Pure-Rust arbitrary-precision floats 'designed for performance'; its author's benchmark has it slower than rug/MPFR in every row, by 2x to 368x. | C | ❌ Doesn't hold up |

## [Audio](audio/README.md)

**The default:** FFmpeg (libavcodec) through bindings, or the platform's decoders.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**chromaprint-next (pure-Rust Chromaprint, against the C library)**](audio/attilagyorffy-chromaprint-next.md) | Pure-Rust Chromaprint with bit-identical fingerprints for all five algorithms, about 2x faster than the C library on long audio and 4x on short clips. | A | ✅ Holds up |
| [**jbonsai (HMM speech synthesis engine, against HTS Engine)**](audio/jpreprocess-jbonsai.md) | Rust rewrite of the HTS Engine speech synthesiser: identical audio 1.5-2.2x faster across x86, Apple M2 and Raspberry Pi. | A | ✅ Holds up |
| [**midly (MIDI file parser)**](audio/kovaxis-midly.md) | Zero-copy MIDI file parser that read medium and large files 3x to 4x faster than nom-midi and augmented-midi, and the only one of four that parsed every test file. | C | ✅ Holds up |
| [**rusty_flac (pure-Rust FLAC encoder and decoder)**](audio/remade-with-rust-rusty-flac.md) | Dependency-free Rust FLAC codec: 17% less CPU than FFmpeg to encode at level 8 and 23% less to decode, with smaller files; mixed against libFLAC. | C | ✅ Holds up |
| [**rusty_mp3 (pure-Rust MP3 decoder and encoder)**](audio/remade-with-rust-remade-ffmpeg-rs-rusty-mp3.md) | Pure-Rust MP3 decoder and encoder, bit-exact with FFmpeg's decoder; about 2x FFmpeg's decode speed and 2x LAME's encode speed on one core. | C | ✅ Holds up |
| [**flacenc (pure-Rust FLAC encoder)**](audio/yotarok-flacenc-rs.md) | Hackable pure-Rust FLAC encoder; it beats flac 1.4.3's speed only with threads or nightly SIMD, at compression between flac -5 and -8. | A | 🟡 Holds up in part |
| [**opus-pure (pure-Rust Opus codec)**](audio/stephenberry-opus-pure.md) | A pure-Rust Opus encoder and decoder that encodes 1.09-1.76x faster than libopus 1.6.1 but decodes at 0.84-1.02x of its speed, in its own published comparison. | A | 🟡 Holds up in part |
| [**Sonora (WebRTC audio processing)**](audio/dignifiedquire-sonora.md) | Pure-Rust port of WebRTC's echo cancellation, noise suppression and gain control that runs within about 25% of the C++ original either way. | A | 🟡 Holds up in part |
| [**sound_rs (Rust audio decode, playback and metadata for Python)**](audio/neksand-sound-rs.md) | A Rust audio I/O package for Python with near-instant import and streaming playback; once import time is excluded, decode speed is mixed against libsndfile and miniaudio. | A | 🟡 Holds up in part |
| [**nanomp3 (pure-Rust port of minimp3)**](audio/robbie01-nanomp3.md) | Safe, bit-exact Rust port of minimp3; 6% to 21% faster than minimp3's SIMD build on three streams on one Windows x86-64 machine. | B | 🟡 Holds up in part |
| [**@ndqp/bun-rusty-opus (Bun/Node binding of the pure-Rust rusty-opus codec, against @discordjs/opus on libopus)**](audio/nemesisqp-bun-rusty-opus.md) | A drop-in @discordjs/opus replacement on the pure-Rust rusty-opus codec: encode about 1.5x faster than libopus, decode about 10% slower, 1.3x overall. | C | 🟡 Holds up in part |
| [**Claxon (pure-Rust FLAC decoder)**](audio/ruuda-claxon.md) | Pure-Rust FLAC decoder that claims libFLAC-like speed; its 2018 measurement has it 10% slower than libFLAC 1.3.2. | C | 🟡 Holds up in part |
| [**earshot (voice activity detection)**](audio/pykeio-earshot.md) | Tiny integer neural voice activity detector claimed to be ~15% faster than WebRTC's VAD and over 100x faster than Silero and TEN VAD at near-Silero accuracy; competitor timings unpublished. | C | 🟡 Holds up in part |
| [**opus-rs (pure-Rust Opus encoder and decoder)**](audio/restsend-opus-rs.md) | Pure-Rust, unsafe-free port of libopus; on one AMD Zen 5 it encoded in 0.805 and decoded in 0.911 of libopus's time, per its maintainers. | C | 🟡 Holds up in part |
| [**rusty-opus (pure-Rust Opus encoder, fork of opus-rs)**](audio/remade-with-rust-rusty-opus.md) | Pure-Rust Opus codec forked from opus-rs; its CELT encoder is 1.5-1.8x libopus's speed, but its own benchmarks contradict each other on speech. | C | 🟡 Holds up in part |
| [**sonara (Rust audio feature extraction for Python, against librosa)**](audio/kkollsga-sonara.md) | Rust audio-analysis library with a librosa-like Python API that claims about 3-4x faster mel, MFCC, beat and onset extraction than librosa, in rounded and unsourced figures. | C | 🟡 Holds up in part |
| [**Symphonia (pure-Rust audio decoding)**](audio/pdeljanov-symphonia.md) | Pure-Rust audio demuxing and decoding; faster than FFmpeg on FLAC, ALAC and MP1/MP2 in its author's 2023 run, slower on AAC and Vorbis. | C | 🟡 Holds up in part |
| [**WaveRs (WAV reader and writer)**](audio/jmg049-wavers.md) | A WAV reader and writer whose own benchmark reads 16-bit files about 60x faster than hound but writes them about 2.8x slower. | C | 🟡 Holds up in part |
| [**@yortyrh/tagpilot-lib (audio tag and cover-art reader/writer for Node.js on the lofty crate via napi-rs)**](audio/yortyrh-tagpilot-lib.md) | Audio tag reading and writing for Node.js on Rust's lofty crate; claims 12.3x over music-metadata, with no environment stated and latency figures that do not match its throughput. | D | 🟡 Holds up in part |
| [**fast-vad (FFT band-energy + logistic-regression voice activity detection)**](audio/atharvbhat-fast-vad.md) | Tiny logistic-regression VAD in Rust; its streaming mode is reported about 2x faster than WebRTC VAD and 129x faster than Silero ONNX, at lower accuracy than Silero on real-world audio. | D | 🟡 Holds up in part |
| [**Hearth (Discord audio streaming server)**](audio/hearth-industries-hearth.md) | Rust alternative to the Java LavaLink audio server for Discord bots, claimed to use 30x less memory but slightly more CPU, with no figures published. | D | 🟡 Holds up in part |
| [**nnnoiseless (RNNoise port)**](audio/jneem-nnnoiseless.md) | Safe-Rust port of Xiph's RNNoise denoiser, reported 15% faster than the C original in 2020; upstream has since added AVX2/SSE4.1 builds. | D | 🟡 Holds up in part |
| [**espeak-ng-rs (pure-Rust port of eSpeak NG)**](audio/eugenehp-espeak-ng-rs.md) | A pure-Rust port of the eSpeak NG speech synthesizer whose '9,000x faster' claim is a comparison with launching the C program in a subprocess, and does not match its own benchmark report. | D | ❌ Doesn't hold up |
| [**pure_vorbis (pure-Rust Vorbis decoder)**](audio/pingw33n-pure-vorbis.md) | Early pure-Rust Vorbis decoder that its author says runs about 2x slower than the reference libvorbis. | D | ❌ Doesn't hold up |

## [Video codecs](video/README.md)

**The default:** dav1d/libaom (C) through bindings, or FFmpeg.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**shepherd (distributed ffmpeg chunk encoder)**](video/martindisch-shepherd.md) | Splits a video into chunks and encodes them on several SSH hosts with ffmpeg; 1.77x faster with four machines and 2.42x with six than the fastest one alone. | C | ✅ Holds up |
| [**vapoursynth-fftspectrum-rs (FFT spectrum VapourSynth plugin)**](video/sgt0-vapoursynth-fftspectrum-rs.md) | Drop-in FFT-spectrum VapourSynth filter on rustfft; 2.29x faster than the fftspectrum plugin on 1080p frames, at about 4x the CPU time. | C | ✅ Holds up |
| [**wl-screenrec (Wayland screen recorder)**](video/russelltg-wl-screenrec.md) | A wlroots screen recorder that captures via dma-buf and converts and encodes on the GPU, using about 2.5% CPU where wf-recorder used about 75-500% in its author's 4K test. | D | ✅ Holds up |
| [**avtensor (FFmpeg media decoding into PyTorch tensors)**](video/runwayml-avtensor.md) | A Rust FFmpeg wrapper that decodes video and audio straight into PyTorch tensors; it ties torchcodec on whole-clip decode and wins 1.75x-5.87x only when resizing at decode time. | A | 🟡 Holds up in part |
| [**rav1d (AV1 decoder, Rust port of dav1d)**](video/memorysafety-rav1d.md) | Memory-safe Rust port of the dav1d AV1 decoder; it aims for parity with dav1d but runs about 5-9% slower in every published measurement. | A | 🟡 Holds up in part |
| [**rust_h265 (pure-Rust HEVC decoder)**](video/roticv-rust-h265.md) | Standalone pure-Rust HEVC decoder that by its own benchmarks is 1.5x-1.6x slower than single-threaded FFmpeg on 8-bit video and 1.3x-1.5x faster on 10-bit. | A | 🟡 Holds up in part |
| [**av1oxide (pure-Rust AV1 decoder reimplementing dav1d)**](video/hakantr-av1oxide.md) | Pure-Rust, libdav1d-ABI-compatible AV1 decoder: 1.2x to 1.4x slower than dav1d overall, faster on one of sixteen workloads. | C | 🟡 Holds up in part |
| [**fframes (programmatic video rendering)**](video/dmtrkovalenko-fframes.md) | Rust framework for rendering video from code; its GPU backend exported a 99,000-circle stress scene about 27-32x faster than Remotion, its CPU backend about 1.6x. | C | 🟡 Holds up in part |
| [**mpeg2ts-reader (zero-copy MPEG Transport Stream demultiplexer)**](video/dholroyd-mpeg2ts-reader.md) | Zero-copy MPEG-TS demultiplexer; its 2018 chart shows 10.4 GB/s vs FFmpeg's 1.5 GB/s, but its side only read PES timestamps while FFmpeg assembled every packet. | C | 🟡 Holds up in part |
| [**rusty_h265 (pure-Rust HEVC/H.265 decoder)**](video/remade-with-rust-rusty-h265.md) | Pure-Rust, forbid(unsafe_code) HEVC decoder that is bit-exact on the conformance suite and within 0.80x to 1.37x of FFmpeg's single-thread speed, slower on mainstream content. | C | 🟡 Holds up in part |
| [**video_reader-rs (Rust/ffmpeg-next video decoding for Python, against OpenCV and decord)**](video/gcanat-video-reader-rs.md) | Decord-style video loader for ML written in Rust over FFmpeg: 6-10x faster than OpenCV for full decodes on its author's laptop, with the decord comparison run on a different machine. | C | 🟡 Holds up in part |

## [Multimedia pipeline elements (GStreamer)](media-pipelines/README.md)

**The default:** GStreamer's stock C elements (udpsrc, queue, proxysrc), each running its own streaming thread.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**gst-plugin-threadshare (thread-sharing GStreamer elements)**](media-pipelines/gitlab-freedesktop-org-gstreamer-gst-plugins-rs-threadshare.md) | Drop-in thread-sharing replacements for GStreamer sources, queues and proxies (ts-udpsrc and friends); in 2018 ts-udpsrc used about a third of udpsrc's CPU for 1000-2000 UDP streams. | C | 🟡 Holds up in part |

## [Physics engines](physics/README.md)

**The default:** Rapier (rapier2d/rapier3d, or bevy_rapier in Bevy); nphysics before 2020.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**box2d-rust (pure-Rust port of Box2D v3)**](physics/larsbrubaker-box2d-rust.md) | Pure-Rust, bit-exact port of Box2D v3; about 1.25x slower than the C library single-threaded (1.13-1.47x per scene), and it has no multithreading. | A | 🟡 Holds up in part |
| [**Rapier (2D and 3D rigid-body physics)**](physics/dimforge-rapier.md) | Dimforge's pure-Rust 2D/3D physics engine; 5-8x faster than nphysics in 2020, but trails Box2D v3 on most 2D scenes and Box3D on some 3D ones. | B | 🟡 Holds up in part |

## [Spatial indexes](spatial-indexes/README.md)

**The default:** The kdtree crate or rstar.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fastquadtree (Rust quadtree for Python with a pyqtree drop-in shim)**](spatial-indexes/elan456-fastquadtree.md) | A Rust point and rectangle quadtree for Python, about 10x faster than pyqtree through its own API or a drop-in pyqtree shim, and about 40x with NumPy output. | A | ✅ Holds up |
| [**fast_hilbert (2D Hilbert curve mapping)**](spatial-indexes/becheran-fast-hilbert.md) | 2D Hilbert-curve encode/decode with a 512-byte lookup table that is about 3x faster than hilbert_curve on a full grid and up to 17x faster on small coordinates. | B | ✅ Holds up |
| [**geo-index (packed static R-tree)**](spatial-indexes/kylebarron-geo-index.md) | Packed, immutable 2D R-tree and k-d tree (a flatbush port); about 2x faster to build and 1.3x faster to search than rstar in its author's one benchmark. | C | ✅ Holds up |
| [**RustKNN (cover trees for exact k-nearest-neighbor search)**](spatial-indexes/crowdstrike-rustknn.md) | Rust cover-tree k-NN from a NeurIPS 2026 study; beats mlpack throughout and the C++ reference 1.6-3.7x on the largest sets, but a kd-tree (kiddo) is 50x faster at 32 dimensions. | A | 🟡 Holds up in part |
| [**bosque (parallel in-place 3D k-d tree)**](spatial-indexes/cavemanloverboy-bosque.md) | In-place, metadata-free 3D k-d tree; 13.5 ms to build and run 1M 1-NN queries vs 55 ms for nabo-rs and 69 ms for SciPy, but kiddo v2 and the kdtree crate were not compared. | C | 🟡 Holds up in part |
| [**FNNTW (Fastest Nearest Neighbor in the West)**](spatial-indexes/cavemanloverboy-fnntw.md) | Parallel-build kd-tree for kNN that beat 2022 kiddo 34 ms to 110 ms on its benchmark; kiddo v5 now answers queries faster. | C | 🟡 Holds up in part |
| [**fux_kdtree (k-d tree, against CGAL)**](spatial-indexes/fulara-kdtree-rust.md) | Static k-d tree whose 2016 harness builds about 3x faster than CGAL's, with lookups slower on small trees and faster on large ones. | C | 🟡 Holds up in part |
| [**kiddo (k-d tree)**](spatial-indexes/sdd-kiddo.md) | k-d tree for nearest-neighbour and radius queries; 1.2-2.7x faster queries than nabo and FNNTW in its author's suite, but slower to build on large trees. | C | 🟡 Holds up in part |
| [**rtbvh (ray-tracing BVH)**](spatial-indexes/meirbon-rtbvh.md) | SAH/binned BVH with 4-wide MBVH and ray packets, 1.4x to 5.8x faster than bvh 0.5 on a teapot, partly because bvh 0.5 was run without closest-hit culling. | C | 🟡 Holds up in part |
| [**Constraint Theory Python (snap 2D vectors to exact Pythagorean points, PyPI: constraint-theory)**](spatial-indexes/superinstance-constraint-theory-python.md) | A Rust unit-circle snapping library whose flat '20x faster than scipy KDTree' table is approximate and has no benchmark code behind it. | D | ❌ Doesn't hold up |

## [Polygon clipping and triangulation](computational-geometry/README.md)

**The default:** geo's algorithms, or Clipper2/earcut.hpp through bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**d3_geo_voronoi_rs (spherical Delaunay/Voronoi, port of d3-geo-voronoi)**](computational-geometry/martinfrances107-rust-d3-geo-voronoi.md) | Rust port of d3-geo-voronoi whose WebAssembly demo rendered the 600-point spherical Delaunay workload in 8.165 ms against 16 ms for the JavaScript original. | C | ✅ Holds up |
| [**simplify-polyline (Douglas-Peucker and radial-distance simplification)**](computational-geometry/kade-robertson-simplify-polyline.md) | Rust port of simplify-js (radial distance plus Douglas-Peucker); 2.7x to 3.4x faster than the JavaScript original on the README's eight cases. | C | ✅ Holds up |
| [**mslicer (open-source MSLA resin printer slicer)**](computational-geometry/connorslade-mslicer.md) | An open-source resin-printer slicer that slices test models in well under a second to a few seconds, where vendor slicers take tens of seconds to minutes. | D | ✅ Holds up |
| [**earcut (Rust port of mapbox/earcut)**](computational-geometry/georust-earcut.md) | Port of mapbox/earcut that reuses its buffers; 1.35-5.4x faster than earcutr and 1.13x faster than earcut.hpp on map tiles, slower on some large outlines. | A | 🟡 Holds up in part |
| [**i_overlay (polygon boolean operations)**](computational-geometry/ishape-rust-ioverlay.md) | Integer-grid polygon boolean engine behind geo's BooleanOps; 6-80x faster than Clipper2 on million-edge inputs, level or slower on small ones. | A | 🟡 Holds up in part |
| [**i_triangle (sweep-line polygon triangulation)**](computational-geometry/ishape-rust-itriangle.md) | O(n log n) sweep-line triangulator; 11-49x faster than earcut.hpp on 16k-point polygons, slower than it below a few hundred points. | A | 🟡 Holds up in part |
| [**polystrata (2D polygon Boolean operations, Rust and WebAssembly)**](computational-geometry/pboyer-polystrata.md) | Float64 polygon clipping that beats clipper2-js on large polygons (up to 3x) and loses to it on small degenerate cases, measured in Node.js. | C | 🟡 Holds up in part |
| [**spade (Delaunay and constrained Delaunay triangulations)**](computational-geometry/stoeoef-spade.md) | Robust 2D Delaunay and constrained Delaunay triangulations; its author's benchmark shows a 10% edge over the cdt crate on a large constrained dataset and a slight loss on small point sets. | C | 🟡 Holds up in part |
| [**startinpy (2.5D Delaunay triangulation for terrains, Rust core startin)**](computational-geometry/hugoledoux-startinpy.md) | Rust-backed Python 2.5D terrain triangulator; 16x faster than SciPy on 33M lidar points, but Triangle (C) beat it at every size tested, by 2.4x to nearly 10x. | C | 🟡 Holds up in part |
| [**binary-greedy-meshing (voxel chunk meshing, against block-mesh-rs)**](computational-geometry/inspirateur-binary-greedy-meshing.md) | Bitmask greedy mesher for 62^3 voxel chunks: ~100 µs with caller-kept masks, ~700 µs without; the 30x vs block-mesh-rs is anecdotal. | D | 🟡 Holds up in part |

## [Geospatial formats and algorithms](geospatial/README.md)

**The default:** GEOS, PROJ, GDAL and H3 C/C++ libraries through bindings (tippecanoe for vector tiling).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fast-mvt (Mapbox Vector Tile reader and writer)**](geospatial/nyurik-fast-mvt.md) | Integer-only MVT reader and writer; 10.8x faster decoding than mvt-reader and 5.4x faster encoding than the mvt crate in its author's benchmark. | A | ✅ Holds up |
| [**manby (tippecanoe-compatible vector tiler)**](geospatial/birkskyum-manby.md) | Drop-in tippecanoe replacement that makes the same vector tiles 10x to 20x faster, mostly by parallelizing the whole pyramid. | A | ✅ Holds up |
| [**mgrs (Python MGRS conversion, Rust GEOTRANS backend)**](geospatial/hobuinc-mgrs.md) | The mgrs Python package now converts MGRS coordinates with a Rust port of GEOTRANS, 1.4-2.1x faster than its previous C++ backend. | A | ✅ Holds up |
| [**proj-rust (proj-core, pure-Rust coordinate transforms, against C PROJ)**](geospatial/roteiro-gis-proj-rust.md) | Pure-Rust coordinate transformation library that matched C PROJ on a parity corpus and ran 1.6-3.3x faster per point and about 2x faster on a 10K-point batch. | A | ✅ Holds up |
| [**sgp4**](geospatial/neuromorphicsystems-sgp4.md) | Pure-Rust SGP4 satellite propagator that ran the full Celestrak catalogue 7% faster than the C++ reference at equal accuracy (2020 benchmark). | A | ✅ Holds up |
| [**tzfpy (coordinates to time zone, Python package)**](geospatial/ringsaturn-tzfpy.md) | Python binding to tzf-rs for longitude/latitude to time zone lookups; 2.5x faster median and 7.8x faster mean than timezonefinder on random cities, 10x near borders. | A | ✅ Holds up |
| [**wkb_wkt_converter (streaming WKT/WKB geometry conversion)**](geospatial/adrien-berchet-wkb-wkt-converter.md) | Zero-dependency Rust (and Python) converter between WKT/EWKT and WKB/EWKB; 9x-37x faster than shapely round-trips per WKT-to-WKB call, but only 1.2x-3x for large WKB-to-WKT conversions. | A | ✅ Holds up |
| [**Martin (PostGIS, MBTiles and PMTiles vector tile server)**](geospatial/maplibre-martin.md) | Rust vector tile server for PostGIS, MBTiles and PMTiles; an independent thesis found it 3-49x quicker per tile than Tegola and pg_tileserv on the same PostGIS data. | B | ✅ Holds up |
| [**h3o (pure-Rust H3)**](geospatial/hydroniumlabs-h3o.md) | From-scratch Rust rewrite of Uber's H3 hexagonal grid; faster than the C library in 862 of 911 author benchmarks, from a few percent to 55x. | C | ✅ Holds up |
| [**open-geocode (self-hosted geocoder)**](geospatial/open-geocode-rs-open-geocode.md) | A memory-mapped, single-file geocoder whose benchmark answers 3x to 26x faster than Photon and Pelias on a twentieth of the memory. | C | ✅ Holds up |
| [**osmflow (OpenStreetMap PBF reader, against osmpbf)**](geospatial/nyurik-osmflow.md) | Parallel OpenStreetMap PBF reader that read files from a city extract to the planet 1.4x-1.7x as fast as osmpbf (with zlib-ng) and 4x-7x as fast as osmpbfreader on 16 Graviton4 cores. | C | ✅ Holds up |
| [**spatial-rules (Rust spatial rules engine for Node/Bun, WASM and Python)**](geospatial/sebastian-schuler-spatial-rules.md) | A Rust spatial rules engine that evaluates geometry batches about 8-60x faster than turf.js (2.8x faster than an rbush+turf hand-rolled index), while Shapely/GEOS stays faster in Python. | C | ✅ Holds up |
| [**Whirlwind (InSAR phase unwrapping)**](geospatial/scottstanie-whirlwind-insar.md) | Rust minimum-cost-flow InSAR phase unwrapper; 28x faster than single-tile SNAPHU on a 74-Mpixel interferogram with 40% of its peak memory, about 5.6x faster than tiled SNAPHU. | C | ✅ Holds up |
| [**geotiff-rust (tiff-reader / geotiff-reader, pure-Rust GeoTIFF and COG)**](geospatial/roteiro-gis-geotiff-rust.md) | Pure-Rust GeoTIFF/COG reader; 1.1-1.4x faster than single-threaded GDAL (via Python) on single-band rasters while decoding on all cores; its 26-38x planar results time a Python loop. | A | 🟡 Holds up in part |
| [**richdem-rs (pure-Rust port of RichDEM terrain analysis)**](geospatial/opengeos-richdem-rs.md) | Pure-Rust RichDEM: 1.3x to 3.5x faster than the C++ original on filling, flats and slope, slightly slower on breaching and D8. | A | 🟡 Holds up in part |
| [**geo (pure-Rust algorithms vs GEOS)**](geospatial/georust-geo.md) | Pure-Rust 2D geometry algorithms; 2.3x to 12x faster than GEOS on area and centroid in an independent 2022 test, but 11x slower on bounding rectangles once GEOS is built at -O3. | B | 🟡 Holds up in part |
| [**butterfly-route (road routing engine, against OSRM)**](geospatial/butterfly-osm-butterfly-osm.md) | Edge-based CCH routing server that beats OSRM on large distance matrices (2.7-4.8x over HTTP, up to 19x against an untiled libosrm wrapper) but is 15x slower on batched routes and uses 12x the memory. | C | 🟡 Holds up in part |
| [**cheap-ruler (flat-Earth approximations for geodesic distance)**](geospatial/vipera-cheap-ruler-rs.md) | Port of Mapbox's cheap-ruler approximations; claims 16x over geo's haversine for distance, but that number comes from a benchmark the compiler can optimise away. | C | 🟡 Holds up in part |
| [**flat_projection (flat-surface geodesic distance approximation)**](geospatial/turbo87-flat-projection-rs.md) | Projects WGS84 points onto a local flat plane (cheap-ruler style) so distances are a multiply and a sqrt; its 40x-over-haversine benchmark looks constant-folded, an earlier run showed about 3x. | C | 🟡 Holds up in part |
| [**geozero (FlatGeobuf and GeoPackage readers vs GDAL)**](geospatial/georust-geozero.md) | Zero-copy geometry streaming between formats; FlatGeobuf read through it was 2.9x to 6.8x faster than GDAL reading Shapefiles in 2020, but on the same GeoPackage the lead was 1.08x to 4.35x. | C | 🟡 Holds up in part |
| [**htg (Rust SRTM elevation library and service with Python bindings, PyPI: srtm-rs)**](geospatial/pedrosanzmtz-htg.md) | A Rust SRTM elevation reader with Python bindings; 3.5x faster than pure-Python srtm.py on repeated warm lookups, with the 241,000x figure coming from srtm4's subprocess-per-query design. | C | 🟡 Holds up in part |
| [**lonlat_bng (WGS84 to British National Grid)**](geospatial/urschrei-lonlat-bng.md) | Multithreaded Rust conversion between WGS84 and the British National Grid (OSTN15) for Python and C callers; beats single-threaded pyproj only on 8 or more cores in a 2016 benchmark. | C | 🟡 Holds up in part |
| [**MPEE (Rust routing + VRP engine: dijeng contraction hierarchies and brooom solver)**](geospatial/punnerud-mpee.md) | A single-process Rust router + VRP solver that streams fleet-sized distance matrices through a fixed memory budget; its 'vs OSRM' wins at scale are not measured against OSRM. | C | 🟡 Holds up in part |
| [**PopGIS (GeoJSON/Shapefile loader for PostGIS, against ogr2ogr)**](geospatial/jjcfrancisco-popgis.md) | Rust PostGIS bulk loader using binary COPY: about 2x ogr2ogr on large Shapefile and GeoJSON imports, but without a spatial index. | C | 🟡 Holds up in part |
| [**roaring-landmask (land/ocean lookup)**](geospatial/gauteh-roaring-landmask.md) | Land-or-ocean lookup for lat/lon points from a roaring-bitmap mask; about as fast as opendrift-landmask-data per core and 3x faster in parallel, with far less memory and disk. | C | 🟡 Holds up in part |
| [**wasm-marker-clusterer (Rust/WebAssembly map-marker clustering, against MarkerClustererPlus)**](geospatial/stefan2718-wasm-marker-clusterer.md) | A Rust/Wasm marker clusterer whose README cut its claim from 5-15x to 10-50% over MarkerClustererPlus; its chart shows 1.52x. | D | 🟡 Holds up in part |
| [**geographiclib-rs (pure-Rust geodesics)**](geospatial/georust-geographiclib-rs.md) | Pure-Rust port of GeographicLib's geodesic solver; 2% to 20% slower than the C library in its own benchmark, so not a speed pick. | C | ❌ Doesn't hold up |

## [Implicit surfaces and solid modeling](implicit-modeling/README.md)

**The default:** libfive (C++).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Fidget (implicit surface JIT and interpreter)**](implicit-modeling/mkeeter-fidget.md) | Implicit-surface evaluation with tape simplification and a hand-written JIT; it rendered a model 2.7x-2.8x faster than libfive on an M1 Max (2023 numbers). | C | ✅ Holds up |

## [Bioinformatics formats and algorithms](bioinformatics/README.md)

**The default:** The established C/C++ tools: htslib/samtools, kseq/seqtk, BWA/minimap2, parasail/ksw2, FastANI/Mash, Kraken2.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**bwa-mem4 (byte-identical Rust port of bwa-mem2)**](bioinformatics/ipnp-bipn-bwa-mem4.md) | Rust reimplementation of bwa-mem2 with byte-identical index and SAM output; 8x faster on a 30x genome on Apple M4 and 5-6x on x86 runners in the authors' tests. | A | ✅ Holds up |
| [**chelae (FASTQ adapter and quality trimmer)**](bioinformatics/fulcrumgenomics-chelae.md) | Rust FASTQ trimmer that ran 2.6x faster than cutadapt and 4.6-5.7x faster than fastp at 8 threads, and was the most accurate on 8 of 11 simulated datasets. | A | ✅ Holds up |
| [**CREST (Chunked Rust Engine for Single-cell Transcriptomics, scanpy-compatible)**](bioinformatics/harshameghadri-crest.md) | A Rust re-implementation of the scanpy pipeline that runs 3-17x faster than scanpy at its best thread count on datasets above ~10k cells, with an out-of-core mode at ~1 GB. | A | ✅ Holds up |
| [**dada2-rs (DADA2 amplicon denoising)**](bioinformatics/hpcbio-dada2-rs.md) | A Rust reimplementation of the DADA2 amplicon denoising pipeline that runs 7.5-13x faster than R DADA2 end to end on the same node. | A | ✅ Holds up |
| [**dupblaster (streaming duplicate marking)**](bioinformatics/fulcrumgenomics-dupblaster.md) | samblaster-style streaming duplicate marker in Rust; about 14x faster than Picard MarkDuplicates and samtools markdup and 2x faster than samblaster on 8x WGS. | A | ✅ Holds up |
| [**fasterp (FASTQ preprocessing, against fastp)**](bioinformatics/drbh-fasterp.md) | Flag-compatible fastp rewrite with record-identical output: about 3.5-6x faster than fastp on paired-end data at equal worker counts in its published CSV. | A | ✅ Holds up |
| [**ferro-hgvs (HGVS variant parsing and normalization)**](bioinformatics/fulcrumgenomics-ferro-hgvs.md) | A Rust HGVS nomenclature parser and normalizer that runs hundreds of times faster than biocommons/hgvs or Mutalyzer on the same local reference data. | A | ✅ Holds up |
| [**FragGeneScanRs (gene prediction in short reads)**](bioinformatics/unipept-fraggenescanrs.md) | Drop-in Rust rewrite of FragGeneScan with equivalent output: about 22x faster single-threaded on short reads, 2-4x on long reads and genomes, and it keeps scaling past 8 threads. | A | ✅ Holds up |
| [**gffbase (DuckDB-backed GTF/GFF3 annotation database with a Rust ingest core; gffutils successor)**](bioinformatics/kuanhao-chao-gffbase.md) | A gffutils-compatible annotation database that ingests human GTF/GFF3 files 1.9-3.6x faster via a Rust producer and DuckDB, with batched Arrow output for ML. | A | ✅ Holds up |
| [**grepq (regex filtering of FASTQ files)**](bioinformatics/rbfinch-grepq.md) | Rust FASTQ regex filter; on an 874 MB file 15x faster than seqkit grep, 18.6x than ripgrep and about 1800x than grep, 4.4x ripgrep on 104 GB, but no faster than ripgrep on large gzip input. | A | ✅ Holds up |
| [**happy-eval (variant-call benchmarking, against hap.py with vcfeval)**](bioinformatics/thomasvangurp-happy-eval-rs.md) | Single-binary replacement for hap.py with vcfeval-style haplotype matching: chr21 benchmarks in 1-3 s instead of 24-142 s, with matching TP/FN counts. | A | ✅ Holds up |
| [**Kun-peng (block-partitioned metagenomic read classification, Kraken2-compatible)**](bioinformatics/eric9n-kun-peng.md) | Kraken2-compatible Rust classifier: 4.73x faster than Kraken2 in full-memory mode, or Kraken2's speed in about a tenth of the memory, on the same 10-thread node. | A | ✅ Holds up |
| [**ldsc-rs (LD score regression)**](bioinformatics/sharifhsn-ldsc.md) | Rust rewrite of LDSC with bit-identical LD scores in compat mode; LD-score computation about 38x faster than Python LDSC on 1000 Genomes and h2/rg about 9x faster. | A | ✅ Holds up |
| [**lightmotif (SIMD position weight matrix scanning)**](bioinformatics/althonos-lightmotif.md) | SIMD motif scanner with position weight matrices; about 93x faster than rust-bio's PSSM at finding the best hit in a 10 kb sequence. | A | ✅ Holds up |
| [**LOSAT (pure-Rust BLAST reimplementation)**](bioinformatics/satoshikawato-losat.md) | Pure-Rust BLAST with byte-identical output to BLAST+ 2.17.0 on its tests; 1.6-3x faster for blastn and blastp on small databases, about even for blastx. | A | ✅ Holds up |
| [**mafsmith (Rust reimplementation of vcf2maf)**](bioinformatics/nf-osi-mafsmith.md) | Rust vcf2maf with field-for-field identical output: 47.6x faster than vcf2maf.pl on one core and 79.4x on 16 cores for pre-annotated VCFs. | A | ✅ Holds up |
| [**pmdshodh (ancient DNA damage scoring and filtering)**](bioinformatics/dpatel511-pmdshodh.md) | Rust reimplementation of PMDtools' ancient-DNA damage scoring; filtering 32-39x faster than the PMDtools pipeline on one thread and over 200x on 8 threads. | A | ✅ Holds up |
| [**psmc-rs (PSMC demographic inference)**](bioinformatics/larryivan-psmc-rs.md) | A Rust reimplementation of Heng Li's PSMC that fits the same curves about 14x faster on one thread and uses a fraction of C psmc's memory. | A | ✅ Holds up |
| [**RastQC (FastQC-compatible sequencing read QC)**](bioinformatics/huang-lab-rastqc.md) | Rust FastQC replacement: 2.9x faster than the C++ Falco on one core and 1.8-3.2x faster than FastQC, with matching module calls. | A | ✅ Holds up |
| [**riker (Picard-compatible sequencing QC metrics)**](bioinformatics/fulcrumgenomics-riker.md) | Rust rewrite of Picard's QC metrics tools; 12-38x faster than Picard single-threaded and 1.2-1.4x faster than mosdepth for WGS depth in a public benchmark pipeline. | A | ✅ Holds up |
| [**rsx (RAD-seq sex-determination toolkit)**](bioinformatics/haozeke-rsx-rs.md) | Rust drop-in for RADSex (C++) sex-marker workflows; 8.38x geometric-mean speedup over 56 paired runs, but only 2.77x on the heavy FASTQ step and far higher RSS. | A | ✅ Holds up |
| [**rust-lapper 2 (interval overlap queries)**](bioinformatics/sstadick-rust-lapper.md) | A sorted-array interval index whose 2.0 rewrite answers genomic overlap queries 1.4-1.6x faster than COITrees and removes the 1.x worst case on long intervals. | A | ✅ Holds up |
| [**sbol-rs (SBOL 2/3 SDK and sbol CLI)**](bioinformatics/synbiodex-sbol-rs.md) | Rust SDK and CLI for the Synthetic Biology Open Language that parses SBOL3 about 5.6x faster than libSBOLj3 and 25x faster than pySBOL3. | A | ✅ Holds up |
| [**simd-minimizers (SIMD random minimizers, against minimizer-iter)**](bioinformatics/rust-seq-simd-minimizers.md) | SIMD minimizer computation over packed DNA, over 15x faster than minimizer-iter: a human genome's canonical minimizers in about 6 s on one thread. | A | ✅ Holds up |
| [**SSUplex (small-subunit rRNA extraction and origin sorting, against Metaxa2)**](bioinformatics/ayobi-ssuplex.md) | Rust reimplementation of Metaxa2's SSU extraction step: 3.2x faster with about half the memory on large Nanopore runs, using the same HMMER search. | A | ✅ Holds up |
| [**twobitreader (Rust crate, Python package and CLI for 2bit DNA files)**](bioinformatics/andrewdelong-twobitreader-rust.md) | Memory-mapped 2bit genome reader for Rust, Python and the command line; extracts exons 11x faster than UCSC twoBitToFa and 2.2x faster than py2bit from Python with a warm page cache. | A | ✅ Holds up |
| [**VarDictRust (variant caller, against VarDictJava)**](bioinformatics/palakpsheth-vardictrust.md) | Rust port of VarDictJava with byte-identical calls by default: 5.6-30x faster than the Java/R/Perl pipeline on WGS/WES slices, 1.5-2.3x faster than the C++ port on most. | A | ✅ Holds up |
| [**vcftools-rs (byte-identical VCFtools statistics)**](bioinformatics/realwalju-vcftools-rs.md) | Byte-identical reimplementation of VCFtools' population-genetics statistics; 6-10x faster on one core and about 45x on 28 threads on 1000 Genomes chr22. | A | ✅ Holds up |
| [**vep-rs (Rust reimplementation of Ensembl VEP)**](bioinformatics/natera-open-source-vep-rs.md) | Drop-in Rust Ensembl VEP: 361-488x faster than VEP 116.3 with --fork 16 on population VCFs, matching its consequence calls. | A | ✅ Holds up |
| [**vepyr (Ensembl VEP reimplementation for Polars/Arrow)**](bioinformatics/biodatageeks-vepyr.md) | Rust/DataFusion VEP reimplementation with identical VCF records: 87-130x faster than Ensembl VEP on Linux at matched process counts, 99-166x on an M3 Max. | A | ✅ Holds up |
| [**Aardvark (small-variant and SV benchmarking against a truth set)**](bioinformatics/pacificbiosciences-aardvark.md) | Rust variant-benchmarking tool with hap.py-compatible genotype scoring plus a basepair score, reported about 18x faster than hap.py. | C | ✅ Holds up |
| [**block-aligner (adaptive SIMD sequence alignment)**](bioinformatics/daniel-liu-c0deb0t-block-aligner.md) | Adaptive block-based SIMD aligner for sequences and PSSMs; about 9-12x faster than Parasail on proteins in its paper, at the cost of occasional suboptimal scores. | C | ✅ Holds up |
| [**bonefish (long-read aligner)**](bioinformatics/dylancosto-bonefish.md) | Rust long-read aligner using minimap2's method and scoring; ONT reads to a sorted BAM about 3x faster than minimap2 plus samtools sort with the same variant-calling accuracy. | C | ✅ Holds up |
| [**cgmlst-dists-rs (cgMLST pairwise distance matrix)**](bioinformatics/genpat-it-cgmlst-dists-rs.md) | Rust port of cgmlst-dists with byte-identical output; about 18-20x faster than the C original on an AVX-512 machine thanks to a vectorized distance loop. | C | ✅ Holds up |
| [**chaintools (UCSC chain file utilities)**](bioinformatics/alejandrogzi-chaintools.md) | A Rust toolkit for UCSC chain files that beats the Kent utilities by 1.5-1.7x on chain processing and 3.8x on liftover with identical output. | C | ✅ Holds up |
| [**chromsize (chromosome sizes from FASTA)**](bioinformatics/alejandrogzi-chromsize.md) | A Rust chrom.sizes generator that is about 4x faster than seqkit and 15-40x faster than samtools faidx or awk on FASTA assemblies. | C | ✅ Holds up |
| [**coitrees (cache-oblivious interval trees)**](bioinformatics/dcjones-coitrees.md) | Static interval tree in van Emde Boas layout for genomic overlap queries; 22x-56x faster than bedtools and 2x-6x faster than cgranges on its author's BED benchmark. | C | ✅ Holds up |
| [**CrossCell (Rust converter between Seurat RDS and AnnData H5AD single-cell files)**](bioinformatics/biodancerwangzhi-crosscell.md) | Rust RDS/H5AD single-cell converter: 2.5-4.9x median speedups over Zellkonverter, anndataR and others, narrowing to 1.1-1.7x on large files. | C | ✅ Holds up |
| [**D4 format and d4tools**](bioinformatics/38-d4-format.md) | Read-depth file format and tools that the authors measured 3-440x faster than BigWig and compressed BED for queries and summaries. | C | ✅ Holds up |
| [**dist2mst-rs (minimum spanning trees from distance matrices)**](bioinformatics/genpat-it-dist2mst-rs.md) | A Rust rewrite of the Python/Numba dist2mst that builds minimum spanning trees from distance matrices 65-912x faster, mostly by fixing an O(V^3) loop. | C | ✅ Holds up |
| [**eskaks (dN/dS estimation)**](bioinformatics/pathogenomics-lab-eskaks.md) | Rust dN/dS calculator using precomputed codon lookup tables; about 860x faster than KaKs_Calculator single-threaded on 500 sequences, with matching Li-model values. | C | ✅ Holds up |
| [**faimm (mmap indexed FASTA)**](bioinformatics/veldsla-faimm.md) | Random access to .fai-indexed FASTA through a memory-mapped file, about 1.9x faster than rust-bio and slightly faster than bedtools nuc for exome GC counting. | C | ✅ Holds up |
| [**fairy (alignment-free multi-sample contig coverage for metagenomic binning)**](bioinformatics/bluenote-1577-fairy.md) | k-mer-sketch replacement for read alignment when computing contig coverage for binning; more than 250x faster than BWA in multi-sample mode with comparable bins. | C | ✅ Holds up |
| [**fast-nnt (neighbour-net splits networks for R, Python and the CLI)**](bioinformatics/rhysnewell-fast-nnt.md) | Scriptable Rust neighbour-net that reproduces SplitsTree: about 11x faster than SplitsTree6 at 3333 taxa with less than half the memory. | C | ✅ Holds up |
| [**FastDedup (FASTX PCR-duplicate removal)**](bioinformatics/raphaelribes-fastdedup.md) | Rust FASTQ deduplicator that hashes each read (pair) to a 64- or 128-bit xxh3 fingerprint: over 10x faster than fastp on paired-end reads. | C | ✅ Holds up |
| [**fg-sra (SRA to FASTQ/SAM/BAM conversion)**](bioinformatics/fg-labs-fg-sra.md) | A multithreaded Rust front end to NCBI's VDB library that dumps SRA archives to FASTQ 2-15x faster than fasterq-dump while also compressing the output. | C | ✅ Holds up |
| [**flopp (polyploid haplotype phasing from long reads)**](bioinformatics/bluenote-1577-flopp.md) | Rust polyploid long-read phaser: 3-30x faster than H-PoPG single-threaded and about 11x faster than WhatsHap polyphase on a real potato chromosome at 10 threads. | C | ✅ Holds up |
| [**Floria (strain haplotyping in metagenomes)**](bioinformatics/bluenote-1577-floria.md) | Rust metagenomic strain phaser: with Flye assembly, a third of Strainberry's CPU time while recovering 21% more strain content. | C | ✅ Holds up |
| [**FMLRC2 (long-read corrector)**](bioinformatics/hudsonalpha-fmlrc2.md) | Rust rewrite of the FMLRC long-read corrector that matched v1's accuracy in about a third of the time on the E. coli example. | C | ✅ Holds up |
| [**gb-io.py (GenBank parsing, Python package)**](bioinformatics/althonos-gb-io-py.md) | Python bindings to the Rust gb-io GenBank parser; 8.55x faster than Bio.SeqIO.parse and 3.5x faster than Biopython's fastest scanner at extracting CDS features. | C | ✅ Holds up |
| [**GGCAT (compacted and colored de Bruijn graph construction and querying)**](bioinformatics/algbio-ggcat.md) | Rust de Bruijn graph builder: 5-39x faster than BiFrost for colored graphs and over 480x for queries; versus Cuttlefish 2, par at small k and up to 20.8x at large k. | C | ✅ Holds up |
| [**GRanges (Rust genomic-range library and granges CLI)**](bioinformatics/vsbuffalo-granges.md) | Rust genomic-ranges library whose proof-of-concept CLI beat bedtools on all ten timed operations, from 1.2x on map to 5.6x on windows. | C | ✅ Holds up |
| [**grfmite-rs (Generic Repeat Finder MITE detection)**](bioinformatics/kgerhardt-grfmite-rs.md) | Rust port of Generic Repeat Finder's MITE mode with byte-identical output; 44-54x faster single-threaded on repeat-dense fragments. | C | ✅ Holds up |
| [**GRIT (genomic interval toolkit)**](bioinformatics/manish59-grit.md) | A Rust reimplementation of common bedtools commands that streams sorted input and runs 4-14x faster with near-constant memory. | C | ✅ Holds up |
| [**guide-counter (CRISPR guide counting, against mageck count)**](bioinformatics/fulcrumgenomics-guide-counter.md) | Drop-in replacement for mageck count: 8x faster (14x exact-only) on a 247M-read screen while matching about 40% more reads. | C | ✅ Holds up |
| [**gxfkit (AGAT-compatible GFF3-to-GTF conversion)**](bioinformatics/benngaihk-gxfkit.md) | Rust reimplementation of AGAT's GFF3-to-GTF conversion; 40-57x faster than AGAT with matching output on its test corpus. | C | ✅ Holds up |
| [**isONclust3 (de novo clustering of long transcriptome reads into gene families)**](bioinformatics/aljpetri-isonclust3.md) | Rust successor to the Python isONclust: single-threaded, 10-100x faster than isONclust and other long-read clusterers, and the only one to finish a 37M-read Revio set. | C | ✅ Holds up |
| [**isONform Rust port (isoform reconstruction from long cDNA reads)**](bioinformatics/aljpetri-isonform.md) | Rust port of the Python isONform isoform caller; 4.7-11.2x faster on ONT corpora and 50x on PacBio HiFi in the same-machine harness, at comparable accuracy but not identical output. | C | ✅ Holds up |
| [**ITSxRust (ITS region extraction for long-read fungal amplicons)**](bioinformatics/ayobi-itsxrust.md) | Rust ITS extractor for long-read amplicons: 4.6x faster than ITSx with more reads recovered, using the same HMMER profiles. | C | ✅ Holds up |
| [**MerKurio (k-mer based read extraction and BAM tagging)**](bioinformatics/lschoenm-merkurio.md) | Rust tool that pulls FASTQ reads containing given k-mers; single-threaded, 24.5x faster than seqkit grep and 3.9-4.1x than grep -f, but only 1.23x ahead of back_to_sequences at 1M k-mers. | C | ✅ Holds up |
| [**Metheor (DNA methylation heterogeneity measures from bisulfite alignments)**](bioinformatics/dohlee-metheor.md) | Rust DNA methylation heterogeneity calculator: up to 300x faster than the R WSHPackage, and 13.7-175.8x faster single-threaded than WSHPackage on 32 threads. | C | ✅ Holds up |
| [**mgikit (demultiplexing MGI FASTQ files)**](bioinformatics/sagc-bioinformatics-mgikit.md) | Rust demultiplexer for MGI FASTQ: 1.2-2.6x faster than MGI's splitBarcode single-threaded, with identical sample assignment and less memory. | C | ✅ Holds up |
| [**mmft**](bioinformatics/aru-life-sciences-mmft.md) | FASTA/FASTQ toolkit and parser library; 0.04 s vs 4.1 s for seqkit stats and 0.05 s vs 1.5 s for samtools faidx on a 600 Mb genome. | C | ✅ Holds up |
| [**Mora (abundance-aware metagenomic read re-assignment for similar strains)**](bioinformatics/afzheng126-mora.md) | Rust metagenomic read re-assigner: 19x faster than Pathoscope2 on short reads and over 200x on a mock community at 8 threads, with better strain-level calls. | C | ✅ Holds up |
| [**NextPolish2 (repeat-aware polishing of HiFi genome assemblies)**](bioinformatics/nextomics-nextpolish2.md) | Rust HiFi assembly polisher: 1-5x faster than Racon + Merfin on real genomes with far fewer overcorrections and switch errors; non-commercial license. | C | ✅ Holds up |
| [**perbase (per-base sequencing depth and metrics)**](bioinformatics/sstadick-perbase.md) | Rust per-base depth and base-count tool; 3.0x faster than sambamba depth base on a 30x human genome with 32 threads, 2.1x with mate-overlap correction. | C | ✅ Holds up |
| [**PHANOTATE-rs (Rust port of the PHANOTATE phage gene caller, with Python bindings, against Python PHANOTATE)**](bioinformatics/yasas1994-phanotate-rs.md) | Rust port of the PHANOTATE phage gene caller that matched its calls on 97 of 100 genomes and ran ~10-15x faster per genome, ~76x on a 100-genome batch. | C | ✅ Holds up |
| [**PhyloDM**](bioinformatics/aaronmussig-phylodm.md) | Rust/PyO3 phylogenetic distance-matrix builder; 183x less CPU time and 94% less memory than DendroPy on a 30,000-taxon tree. | C | ✅ Holds up |
| [**PhyloGrad (gradients of phylogenetic substitution-model likelihoods)**](bioinformatics/soedinglab-phylo-grad.md) | Rust library for analytic gradients of phylogenetic likelihoods: about 8-29x faster than IQ-TREE single-threaded for fitting a global GTR model, and 30-100x faster than PyTorch autodiff. | C | ✅ Holds up |
| [**POASTA (optimal gap-affine partial order alignment)**](bioinformatics/broadinstitute-poasta.md) | Optimal partial order aligner in Rust: 4.1x faster than SPOA on average (up to 9.8x) with less memory, though banded abPOA is faster still. | C | ✅ Holds up |
| [**polars-bio (genomic interval operations for Python)**](bioinformatics/biodatageeks-polars-bio.md) | Genomic interval operations for Polars and pandas on a Rust/DataFusion core, 6.5x to 38x faster than Bioframe in its peer-reviewed benchmark. | C | ✅ Holds up |
| [**prinseq-rust (FASTQ/FASTA QC and filtering)**](bioinformatics/metageni-prinseq-rust.md) | Rust port of PRINSEQ++ read QC and filtering; about 1.7-1.8x faster than the C++ original in the author's table. | C | ✅ Holds up |
| [**protein-translate (DNA/RNA to protein translation)**](bioinformatics/dweb0-protein-translate.md) | Dependency-free codon-to-amino-acid translation with an array lookup table, about 4x faster than a std HashMap codon table in its 2019 benchmark. | C | ✅ Holds up |
| [**psdm (pairwise SNP distance matrix, against snp-dists)**](bioinformatics/mbhall88-psdm.md) | Rust pairwise SNP distance matrix tool: 2.4x faster than snp-dists on one thread, 1.2x at 16 threads, and it can compare two alignments. | C | ✅ Holds up |
| [**ReadChop (barcode demultiplexing of long reads)**](bioinformatics/cherryamme-readchop.md) | Rust long-read demultiplexer: more than 2x faster than Nanoplexer, 6x faster than Dorado and 30x faster than Cutadapt at equal thread counts, with chimera filtering. | C | ✅ Holds up |
| [**RIASO (spatial transcriptomics analysis)**](bioinformatics/opengene-riaso.md) | A Rust spatial-transcriptomics pipeline (CLI and Python bindings) that runs a standard scanpy-style analysis about 6x faster than scanpy on one slice. | C | ✅ Holds up |
| [**rustar-aligner (Rust reimplementation of the STAR RNA-seq aligner)**](bioinformatics/scverse-rustar-aligner.md) | STAR-compatible RNA-seq aligner in Rust; 1.5-1.8x faster than STAR 2.7.11b with 4-8x less memory on yeast and chr21, outputs matching STAR in the parity suite. | C | ✅ Holds up |
| [**RustSASA (solvent accessible surface area)**](bioinformatics/maxall41-rustsasa.md) | Rust Shrake-Rupley SASA calculator; 5x faster than FreeSASA and 63x than Biopython on a whole proteome with 8 cores, about 1.8x single-threaded, and tied on a single protein. | C | ✅ Holds up |
| [**RustScenic (Rust rewrite of pySCENIC and SCENIC+ gene-regulatory-network stages)**](bioinformatics/ekin-kahraman-rustscenic.md) | Rust rewrite of pySCENIC/SCENIC+ stages; network inference on 1.3M cells ran about 3x faster than arboreto (GRNBoost2) with 55-79% less memory. | C | ✅ Holds up |
| [**Sassy (SIMD approximate DNA/ASCII pattern search, against Edlib)**](bioinformatics/ragnargrootkoerkamp-sassy.md) | SIMD approximate string matcher for short DNA patterns, peer-reviewed at 4-15x faster than Edlib and up to 2 Gbp/s. | C | ✅ Holds up |
| [**SKA2 / ska.rust (split k-mer analysis for bacterial outbreak genotyping)**](bioinformatics/bacpop-ska-rust.md) | Rust rewrite of the SKA split k-mer genotyper: 2-4x faster than the C++ SKA1 and 14-20x faster than Snippy-style read mapping on bacterial outbreak data. | C | ✅ Holds up |
| [**skani (average nucleotide identity)**](bioinformatics/bluenote-1577-skani.md) | ANI and aligned fraction for genomes and MAGs via sparse k-mer chaining; over 20x faster than FastANI in its Nature Methods paper, and about as fast as Mash on diverse all-to-all runs. | C | ✅ Holds up |
| [**SOAPnuke 3 (Rust rewrite of the SOAPnuke read preprocessor)**](bioinformatics/bgi-flexlab-soapnuke3.md) | Rust rewrite of BGI's SOAPnuke read preprocessor; 25.8% less wall time than fastp and 3.2x faster than SOAPnuke 2 on a full 30x-plus WGS run at 32 cores. | C | ✅ Holds up |
| [**sracat-rs (SRA read extraction)**](bioinformatics/wwood-sracat-rs.md) | Deterministic, temp-file-free replacement for fasterq-dump that is about 1.2-1.3x faster at 16 threads and ties it single-threaded. | C | ✅ Holds up |
| [**sracha (SRA downloader and SRA-to-FASTQ converter)**](bioinformatics/rnabioco-sracha-rs.md) | Pure-Rust SRA downloader and FASTQ converter; decoded three Illumina paired-end SRA files 5.6x to 13x faster than fasterq-dump in the authors' hyperfine runs. | C | ✅ Holds up |
| [**sylph (metagenome profiling)**](bioinformatics/bluenote-1577-sylph.md) | Species-level metagenome profiler built on k-mer sketches and a Poisson containment-ANI model; over 50x faster than Kraken2, MetaPhlAn4 and mOTUs3 in its paper, with less memory. | C | ✅ Holds up |
| [**Turbo Picard (native Rust Picard commands)**](bioinformatics/dnncha-turbo-picard.md) | Native Rust reimplementation of 35 Picard commands with Picard-checked output; MarkDuplicates 3.6x faster and CollectWgsMetrics 26x faster than Picard on a 36x genome. | C | ✅ Holds up |
| [**uLTRA 0.3 (Rust port, long-read splice alignment)**](bioinformatics/ksahlin-ultra.md) | uLTRA 0.3 replaces the Python long-read splice aligner with a Rust port that is 1.4-2.9x faster end to end with flat memory across threads. | C | ✅ Holds up |
| [**vcf-reformatter (VEP/SnpEff-annotated VCF to TSV, MAF and Parquet)**](bioinformatics/flalom-vcf-reformatter.md) | Rust VCF-to-MAF/TSV converter; 1.65x to 7.84x faster than the Perl vcf2maf on three VEP-annotated files, the gap widening with annotation density. | C | ✅ Holds up |
| [**whittle (annotation-preserving long-read trimming and filtering)**](bioinformatics/erdikilic-whittle.md) | Rust long-read trimmer that keeps base-modification and signal annotations in step: 1.2-1.4x faster than chopper and 5.1-5.8x faster than fastplong at eight threads. | C | ✅ Holds up |
| [**Bigtools (BigWig/BigBed library and UCSC-compatible command-line tools)**](bioinformatics/jackh726-bigtools.md) | Rust BigWig/BigBed library with drop-in replacements for the UCSC kent tools; faster than UCSC on all four benchmarked commands, but the figures exist only in an image. | D | ✅ Holds up |
| [**gtars-tokenizers (genomic interval tokenization)**](bioinformatics/databio-gtars.md) | Rust genomic-interval tokenizer with Hugging Face-style APIs; about 2-3x faster than bedtools/BEDOPS on million-interval universes and on par with bedtk. | D | ✅ Holds up |
| [**bamrescue (BAM corruption check and rescue, against gzip -t)**](bioinformatics/arkanosis-bamrescue.md) | A BAM file checker and rescuer that only beats gzip -t's speed with two or more threads, but finds every corrupt BGZF block and saves nearly all the data. | A | 🟡 Holds up in part |
| [**BINSEQ (BQ/VBQ/CBQ binary sequencing-read formats and Rust library)**](bioinformatics/arcinstitute-binseq.md) | Binary read formats with a Rust library: 40-47x faster than FASTQ.gz to read at 32 threads (lossless VBQ), but only 1.8x on one thread. | A | 🟡 Holds up in part |
| [**caps-sa**](bioinformatics/combine-lab-caps-sa.md) | Rust port of the CaPS-SA parallel suffix-array builder: up to 4x faster than the C++ original on small genomes, a few percent on the human genome. | A | 🟡 Holds up in part |
| [**GSearch (genome search and classification with MinHash-like sketches and HNSW graphs)**](bioinformatics/jean-pierreboth-gsearch.md) | Rust genome search over an HNSW graph of MinHash sketches: 2-4x faster than Dashing/BinDash and 13x faster than GTDB-Tk 2 per query batch, once an hours-long index is built. | A | 🟡 Holds up in part |
| [**parasailors**](bioinformatics/dikaiosune-parasailors.md) | 2016 Rust bindings to the parasail SIMD alignment library; alignment scores came out 70x to 109x faster than rust-bio's scalar aligner, but rust-bio was computing full alignments. | A | 🟡 Holds up in part |
| [**raxtax (k-mer-based taxonomic classifier for DNA barcodes)**](bioinformatics/noahares-raxtax.md) | Rust barcode classifier, 2.7x faster than 48-thread SINTAX on BOLD COX1 at equal accuracy, but slower than SINTAX on Greengenes and heavier on memory. | A | 🟡 Holds up in part |
| [**scvelo-rs (Rust port of scVelo's RNA-velocity kernels)**](bioinformatics/ilaykav-scvelo-rs.md) | A drop-in Rust replacement for scVelo's dynamical-model kernels: 3-6x faster end to end on CI, with the README headlining 9-22x from a workstation run. | A | 🟡 Holds up in part |
| [**Trim Galore v2 (Rust rewrite of the adapter and quality trimmer)**](bioinformatics/felixkrueger-trimgalore.md) | Single-binary Rust rewrite of Trim Galore; 4.5x faster and 5.9x less CPU than Perl Trim Galore + Cutadapt at 8 cores, measured with lighter gzip output. | A | 🟡 Holds up in part |
| [**VariantFlow (selective-execution VCF filtering and population statistics)**](bioinformatics/ehsanestaji-variantflow.md) | Rust VCF engine that decodes only the fields a query needs: 8x faster than VCFtools on missingness and 5.9x on LD, but only 1.1-1.3x on pi, Fst and Tajima's D. | A | 🟡 Holds up in part |
| [**fastq (FASTQ parser)**](bioinformatics/aseyboldt-fastq-rs.md) | Zero-copy FASTQ reader built around memchr; its 2016 table counts records at 1.9GB/s, about twice kseq.h, on one laptop. | B | 🟡 Holds up in part |
| [**salmon 2 (Rust rewrite of the salmon quantifier) as a read-assignment backend for metagenomic functional profiling**](bioinformatics/combine-lab-salmon.md) | salmon 2 (Rust) assigned metagenomic reads to marker genes 2.1-3.4x faster than Bowtie2 and 35x faster than Diamond at similar accuracy, a gain from pseudo-alignment rather than the Rust rewrite. | B | 🟡 Holds up in part |
| [**alevin-fry-atac (single-cell ATAC-seq mapping and fragment processing with piscem + alevin-fry)**](bioinformatics/combine-lab-alevin-fry-atac.md) | piscem pseudoalignment plus alevin-fry's Rust ATAC processing: 2.8x faster than Chromap at 32 threads with a third of the memory, but slower at 4-8 threads. | C | 🟡 Holds up in part |
| [**back_to_sequences (extract reads containing indexed k-mers)**](bioinformatics/pierrepeterlongo-back-to-sequences.md) | Rust tool that extracts reads containing indexed k-mers; the paper's '500 days for grep' is a linear extrapolation, and an independent run found grep -f only about 3.4x slower at a million k-mers. | C | 🟡 Holds up in part |
| [**bqc (read QC and trimming on CBQ files)**](bioinformatics/hillerlab-bqc.md) | All-in-one read QC tool that works on the binary CBQ format; about 2.4x faster than cutadapt and 4x faster than fastp in its own table, not the 4-8x its README headlines. | C | 🟡 Holds up in part |
| [**devider (long-read haplotype reconstruction of diverse strains)**](bioinformatics/bluenote-1577-devider.md) | Rust long-read strain haplotyper: 23 s per sample vs 370-820 s for RVHaplo, HaploDMF and CliqueSNV at 10 threads, though the C++ iGDA was faster. | C | 🟡 Holds up in part |
| [**fastVEP (Rust reimplementation of the Ensembl Variant Effect Predictor)**](bioinformatics/huang-lab-fastvep.md) | Rust reimplementation of Ensembl VEP: 22-24x faster single-threaded on a whole genome per its preprint; the README's 154x uses VEP's slower --gff mode. | C | 🟡 Holds up in part |
| [**FCLQC (concurrent lossless FASTQ quality-score compressor)**](bioinformatics/minhyeok01-fclqc.md) | 2021 Rust research compressor for FASTQ quality scores: 31-46x faster than LCQS at 16 threads, at up to 13.58% worse compression. | C | 🟡 Holds up in part |
| [**GFFx (indexed GFF3 annotation extraction and region queries)**](bioinformatics/baohua-chen-gffx.md) | Rust GFF3 toolkit with an on-disk index: 10-80x faster ID extraction than gffread and 19-62x faster region queries than bedtools once the index is built. | C | 🟡 Holds up in part |
| [**gia (genomic interval arithmetic CLI)**](bioinformatics/noamteyssier-gia.md) | Rust interval-arithmetic CLI, 2-20x faster than bedtools and BEDOPS on medium BED files; its default intersect falls behind BEDOPS at 10M intervals. | C | 🟡 Holds up in part |
| [**Gravlax (annotation-independent molecular archive for single-cell RNA-seq)**](bioinformatics/combine-lab-gravlax.md) | Rust archive of single-cell molecules that requantifies under a new annotation 34-82x faster than re-running STARsolo, because the alignment is already done. | C | 🟡 Holds up in part |
| [**gtfsort (chr/pos/feature GTF/GFF sorter)**](bioinformatics/alejandrogzi-gtfsort.md) | Rust GTF/GFF sorter with gene -> transcript -> feature order: 9.6x faster than gff3sort and far faster than AGAT, but no faster than GNU sort. | C | 🟡 Holds up in part |
| [**hmmibd-rs (parallel identity-by-descent detection, Rust port of hmmIBD)**](bioinformatics/bguo068-hmmibd-rs.md) | Rust port of hmmIBD with the same HMM: about 40% faster per thread, and ~100x on 128 threads because hmmIBD itself is single-threaded. | C | 🟡 Holds up in part |
| [**HyperGen (hyperdimensional genome sketching for ANI estimation)**](bioinformatics/wh-xu-hyper-gen.md) | Rust genome sketcher using hypervectors: sketches 1.8-2.7x smaller than Mash/Dashing 2 and search up to 4.3x faster than Dashing 2; its fastest sketching needs a GPU. | C | 🟡 Holds up in part |
| [**LRGE (genome size estimation from long-read overlaps)**](bioinformatics/mbhall88-lrge.md) | Rust genome-size estimator from long-read overlaps: more accurate than k-mer tools, the same CPU time as GenomeScope2, and the least memory. | C | 🟡 Holds up in part |
| [**minimap2-pure-rs (LLM-assisted line-by-line Rust translation of minimap2)**](bioinformatics/henriksson-lab-minimap2-pure-rs.md) | Faithful Rust translation of minimap2 with byte-identical output; 1.06x to 1.22x faster than C minimap2 in single runs on four HG002 cases. | C | 🟡 Holds up in part |
| [**mmat (FastGA-compatible genome aligner and blastn dc-megablast port)**](bioinformatics/aru-life-sciences-mmat.md) | New Rust port of FastGA and blastn dc-megablast reporting 2.5-4.3x FastGA's speed with identical alignments, from a days-old development log. | C | 🟡 Holds up in part |
| [**Modtector (mutation and RT-stop signal counting for RNA modification and structure probing)**](bioinformatics/tongzhou2017-modtector.md) | Rust mutation/RT-stop counter for RNA probing data: about 2x faster than samtools + bedtools pipelines; its 50x lead over bam-readcount on single-cell data comes without a stated thread count. | C | 🟡 Holds up in part |
| [**nanoq (nanopore read QC)**](bioinformatics/esteinig-nanoq.md) | Nanopore read filter and summary tool; 12-13x faster than the Python NanoStat/NanoFilt, but level with seqtk and slower than seqkit on small files. | C | 🟡 Holds up in part |
| [**Panacus (pangenome growth and core curves from GFA graphs)**](bioinformatics/codialab-panacus.md) | Rust pangenome-graph counter: exact growth curves in a third of odgi heaps' memory, but slower than odgi's growth step unless odgi's index build or many permutations are counted. | C | 🟡 Holds up in part |
| [**Phylo-rs (phylogenetic tree library, crate phylo)**](bioinformatics/sriram98v-phylo-rs.md) | Rust phylogenetics library: about 100x faster tree traversal and 10x faster RF distance than DendroPy and peers, though Gotree simulates trees 10x faster. | C | 🟡 Holds up in part |
| [**pileup-hi (multithreaded samtools-compatible pileup)**](bioinformatics/greninger-lab-pileup-hi.md) | Multithreaded Rust pileup with byte-identical samtools mpileup output: 1.8-2.1x faster than parallelized samtools at equal threads; the 13x headline is 12 threads against one. | C | 🟡 Holds up in part |
| [**rammap (pure-Rust minimap2-compatible sequence aligner)**](bioinformatics/jwanglab-rammap.md) | Pure-Rust aligner with minimap2-identical output; 1.1-1.3x faster than minimap2 on long reads and assemblies but 1.15-1.3x slower on short reads. | C | 🟡 Holds up in part |
| [**rasusa (random read subsampling)**](bioinformatics/mbhall88-rasusa.md) | Random subsampling of FASTQ/FASTA reads (by coverage, bases, count or fraction) and of alignments; as fast as seqtk sample on paired short reads, with coverage-based targets seqtk lacks. | C | 🟡 Holds up in part |
| [**rebop (Gillespie stochastic simulation)**](bioinformatics/armavica-rebop.md) | A Gillespie stochastic simulator for chemical reaction networks that ran a 100-simulation benchmark about 8x faster than GillesPy2 and BioNetGen in its authors' 2021 test. | C | 🟡 Holds up in part |
| [**RUMINA (UMI deduplication and error correction)**](bioinformatics/greninger-lab-rumina.md) | Multithreaded Rust UMI deduplicator: about 10x faster than UMI-tools on a 1.3-billion-read iCLIP set, but with 8 threads against single-threaded UMI-tools and different deduplication rules. | C | 🟡 Holds up in part |
| [**rust-mdbg (minimizer-space de Bruijn graph assembler)**](bioinformatics/ekimb-rust-mdbg.md) | HiFi assembler working on minimizers instead of bases; assembled a human genome in about 10 minutes against 58 hours for 2021 hifiasm, with far lower contiguity. | C | 🟡 Holds up in part |
| [**RustQC (RNA-seq QC suite)**](bioinformatics/seqeralabs-rustqc.md) | A Rust reimplementation of the nf-core/rnaseq QC tools that produced all outputs for a 186M-read BAM in 15 minutes versus ~15.5 hours of sequential tool time. | C | 🟡 Holds up in part |
| [**SABER (seeded, banded Smith-Waterman protein and nucleotide homology search)**](bioinformatics/raw-lab-saber.md) | Seeded banded Smith-Waterman search with BLAST output; 5-21% faster than DIAMOND --very-sensitive with slightly better sensitivity on SCOP40, a lead that shrinks as databases grow. | C | 🟡 Holds up in part |
| [**SNPsplit 1.0 (Rust rewrite, allele-specific read splitting)**](bioinformatics/felixkrueger-snpsplit.md) | SNPsplit 1.0 rewrites the Perl allele-specific read splitter in Rust with the same output, about 9x less memory and an opt-in parallel mode. | C | 🟡 Holds up in part |
| [**synpact (PacBio HiFi read mapper on locally-consistent syncmer blocks)**](bioinformatics/mahmudsami-synpact.md) | Memory-light Rust HiFi mapper: about 13x less memory than minimap2 on human and 10-13x faster on rye, but placement-only and not faster on every genome. | C | 🟡 Holds up in part |
| [**TaxaGO (phylogenetically informed Gene Ontology enrichment)**](bioinformatics/georgakopoulos-soares-lab-taxago.md) | Rust GO enrichment tool: 11x faster than GOATools on one species and 22-70x across 100 species, but multithreaded against single-threaded Python and R tools. | C | 🟡 Holds up in part |
| [**umi-tools-rs (UMI-tools drop-in)**](bioinformatics/vertti-umi-tools-rs.md) | Rust drop-in for UMI-tools with the same flags and output; claims 16-90x speedups, but only as ratios on small test inputs with startup included. | C | 🟡 Holds up in part |
| [**xgt (command-line client for the GTDB API)**](bioinformatics/ebedthan-xgt.md) | Rust GTDB API client: 4.27x faster than a curl + jq loop on a 14-page query, but the task is network-bound and timings are noisy. | C | 🟡 Holds up in part |
| [**xloci (sequence extraction from BED/GTF over FASTA or 2bit)**](bioinformatics/alejandrogzi-xloci.md) | A Rust sequence extractor for BED or GTF over FASTA/2bit that is 1.6-10.6x faster than twoBitToFa, bedtools getfasta and gffread on BED input, slower on GTF. | C | 🟡 Holds up in part |
| [**BioFastq-A (FASTQ quality-control reports)**](bioinformatics/diladeniz-biofastq-a.md) | Single-binary FASTQ QC tool that reports 2.4x faster than fastp and 6.8x faster than FastQC on one synthetic file, from single unpinned runs. | D | 🟡 Holds up in part |
| [**chopper (long-read quality/length filtering and contaminant removal)**](bioinformatics/wdecoster-chopper.md) | Rust replacement for NanoFilt and NanoLyse: one tool for long-read quality, length and contaminant filtering, reported 7x faster than the Python originals. | D | 🟡 Holds up in part |
| [**fastlin (Mycobacterium tuberculosis lineage typing from reads)**](bioinformatics/rderelle-fastlin.md) | Rust MTBC lineage typer that answers in 2-14 s per sample, 'at least an order of magnitude' faster than TB-profiler or SKA, which do much more than lineage typing. | D | 🟡 Holds up in part |
| [**gxf2bed (GTF/GFF3 to BED converter)**](bioinformatics/alejandrogzi-gxf2bed.md) | GTF/GFF3-to-BED converter claiming 2-3x (GTF) and 5x (GFF3) over UCSC/BEDOPS tools, from a chart of an older version. | D | 🟡 Holds up in part |
| [**hmmer-pure-rs (LLM-assisted Rust translation of HMMER 3.4)**](bioinformatics/henriksson-lab-hmmer-pure-rs.md) | LLM-mediated Rust translation of HMMER 3.4 with matching search output; its single-run 1.4-5x speed table is disclaimed by its own authors and does not control thread counts. | D | 🟡 Holds up in part |
| [**kamino (alignment-free amino acid phylogenomic alignments from proteomes)**](bioinformatics/rderelle-kamino.md) | Rust tool that builds phylogenomic amino acid alignments straight from proteomes, orders of magnitude faster than a BUSCO marker pipeline but a different, alignment-free method. | D | 🟡 Holds up in part |
| [**kore (bacterial genome completeness and contamination)**](bioinformatics/treangenlab-kore.md) | A Rust estimator of bacterial genome completeness and contamination from species core genomes, claimed 2-3x faster than CheckM2/BUSCO without published timings. | D | 🟡 Holds up in part |
| [**oarfish (long-read transcript quantification)**](bioinformatics/combine-lab-oarfish.md) | Rust long-read transcript quantifier with a coverage-aware model; its paper reports it as the fastest alignment-based tool, but only in a chart, and lr-kallisto was faster. | D | 🟡 Holds up in part |
| [**blast-rs (LLM-assisted Rust translation of NCBI BLAST+)**](bioinformatics/henriksson-lab-blast-rs.md) | Rust translation of NCBI BLAST+ for library and WebAssembly use; its own benchmarks show it 1.4x to 11.7x slower than BLAST+. | C | ❌ Doesn't hold up |
| [**Sepia (taxonomic read classifier)**](bioinformatics/hcdenbakker-sepia.md) | Rust Kraken 2-style read classifier; its JOSS paper reports Kraken 2 15-30% faster on Illumina reads and equal on Nanopore, so no speed gain over the default. | C | ❌ Doesn't hold up |
| [**Fasten (streaming FASTQ toolkit)**](bioinformatics/lskatz-fasten.md) | Rust FASTQ toolkit for interleaved reads; its own JOSS benchmark chart shows seqtk faster on most core operations, and the paper claims only 'competitive speeds'. | D | ❌ Doesn't hold up |

## [Procedural noise](procedural-noise/README.md)

**The default:** noise-rs (the noise crate).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fastnoise2 (Rust bindings to the C++ FastNoise2 SIMD library)**](procedural-noise/lemonzyy-fastnoise2-rs.md) | Safe Rust wrapper for the C++ FastNoise2 SIMD node-graph noise library; 2.4x-14x faster than noise-rs in a third-party fBm benchmark. | B | ✅ Holds up |
| [**simdnoise (SIMD Simplex and Cellular noise)**](procedural-noise/verpeteren-rust-simd-noise.md) | SIMD block generator for Simplex and Cellular noise with runtime CPU detection; 4.2x-7.6x faster than noise-rs in a third-party benchmark. | B | ✅ Holds up |
| [**quick-noise (SIMD grid and batch noise)**](procedural-noise/alysara-quick-noise.md) | SIMD Perlin, Value, Simplex and Cellular noise; 4x-19x faster than noise-rs per arbitrary point and 32x-257x on uniform grids, in its author's benchmark. | C | ✅ Holds up |
| [**libnoise (Rust noise library inspired by libnoise for C++)**](procedural-noise/cookiephone-libnoise-rs.md) | Generator-combinator noise library (1D-4D, f64); 1.6x-12x faster than noise-rs in noiz's book but on par or slower in quick-noise's fBm table. | B | 🟡 Holds up in part |
| [**noise-functions (static-table noise functions)**](procedural-noise/bluurryy-noise-functions.md) | Lightweight f32 noise functions with static hashing; 2x-5x faster than noise-rs on 2D Perlin, Value and Cellular, slower on 3D Simplex, in a third-party benchmark. | B | 🟡 Holds up in part |
| [**noiz (configurable noise for Bevy)**](procedural-noise/elliottjpierce-noiz.md) | Composable, no_std noise library for Bevy; its own book shows 1.2x-11x over noise-rs, an independent fBm benchmark roughly parity. | B | 🟡 Holds up in part |
| [**fastnoise-lite (Rust port of FastNoise Lite)**](procedural-noise/auburn-fastnoiselite.md) | Rust port of the portable FastNoise Lite library; not faster than noise-rs overall in two third-party benchmarks. | B | ❌ Doesn't hold up |

## [2D graphics and font rendering](graphics-and-fonts/README.md)

**The default:** FreeType/Cairo through bindings, or rusttype.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**AGG.rs (agg-rust, safe-Rust port of Anti-Grain Geometry, against C++ AGG 2.6)**](graphics-and-fonts/larsbrubaker-agg-rust.md) | Safe-Rust port of the Anti-Grain Geometry software renderer with byte-identical output, measured as fast as or faster than C++ AGG 2.6 on 9 of 11 demos. | A | ✅ Holds up |
| [**Skia Canvas (Canvas API for Node.js, against node-canvas)**](graphics-and-fonts/samizdatco-skia-canvas.md) | Rust/Skia implementation of the browser Canvas API for Node.js that ran 1.3x-9.3x faster than Cairo-based node-canvas one operation at a time, and up to 39.5x with its multi-threaded async rendering. | A | ✅ Holds up |
| [**Vello CPU (sparse-strips 2D renderer)**](graphics-and-fonts/linebender-vello-vello-cpu.md) | Linebender's CPU 2D renderer; about 3-5x faster than Cairo and 3-8x faster than tiny-skia single-threaded in the Blend2D benchmark, more with threads. | B | ✅ Holds up |
| [**glyphux (multi-channel signed distance fields, against msdfgen)**](graphics-and-fonts/azazel-labs-glyphux.md) | Pure-Rust MSDF/MTSDF/SDF generator that was 3.7x-3.9x faster than msdfgen 1.13 single-threaded on two fonts, with TrueType output bit-identical to msdfgen's. | C | ✅ Holds up |
| [**tlottie (Lottie animation renderer, Rust, SIMD)**](graphics-and-fonts/dkaraush-tlottie.md) | Dependency-light Lottie renderer with SIMD rasterization; 23%-70% lower frame time than Telegram's rlottie across four platforms and below ThorVG on almost every sticker pack at small sizes. | C | ✅ Holds up |
| [**O3d (@omernach/o3d)**](graphics-and-fonts/omern8878-o3d.md) | Rust/WASM instanced WebGPU renderer: 7x less CPU than three.js per static frame and fewer upload bytes, but the same GPU-inclusive frame time. | A | 🟡 Holds up in part |
| [**svg2png-wasm (resvg compiled to WebAssembly, against sharp)**](graphics-and-fonts/ssssota-svg2png-wasm.md) | resvg as a portable Wasm module: 5.4x faster than sharp on a tiny icon, 1.3x to 3.4x slower on real drawings, slower than resvg-js throughout. | A | 🟡 Holds up in part |
| [**tiny-skia (CPU 2D rasterizer)**](graphics-and-fonts/linebender-tiny-skia.md) | Pure-Rust port of a Skia subset; beats Cairo on gradients, filtered patterns and hairlines but loses on rectangles and blending, and is level with Cairo overall. | A | 🟡 Holds up in part |
| [**fontdue (glyph rasterizer and layout)**](graphics-and-fonts/mooman219-fontdue.md) | no_std pure-Rust glyph rasterizer and simple layout; 2020 charts show it ahead of rusttype, ab_glyph and FreeType, with no numbers in text. | B | 🟡 Holds up in part |
| [**resvg-js (SVG to PNG for Node.js, against sharp and svg2img)**](graphics-and-fonts/yisibl-resvg-js.md) | Node.js and Wasm binding of the resvg SVG renderer; its single 2021 benchmark has it 1.33x faster than sharp and 2x faster than svg2img on one SVG. | B | 🟡 Holds up in part |
| [**@woff2/woff2-rs (pure-Rust WOFF2 to TTF/OTF decoder for Node.js via napi-rs, against wawoff2 and Google's C++ woff2)**](graphics-and-fonts/yisibl-node-woff2-rs.md) | A pure-Rust WOFF2 decoder for Node.js: about 1.3x faster than the wawoff2 WebAssembly package but 35% slower than a native binding of Google's C++ woff2. | C | 🟡 Holds up in part |
| [**ab_glyph (font loading, layout and rasterization)**](graphics-and-fonts/alexheretic-ab-glyph.md) | Rewrite of rusttype by its maintainer; 1.56x faster layout with .ttf fonts and 8.85x with .otf in a 2020 benchmark, with rasterization shared with rusttype. | C | 🟡 Holds up in part |
| [**HarfRust (text shaping)**](graphics-and-fonts/harfbuzz-harfrust.md) | Rust port of HarfBuzz's shaper on Fontations' read-fonts, which aims for parity with HarfBuzz rather than a speedup; its last numbered claim was "less than 25% slower", since withdrawn. | C | 🟡 Holds up in part |
| [**ttf-parser (font parsing and glyph outlining)**](graphics-and-fonts/harfbuzz-ttf-parser.md) | Zero-allocation, safe TrueType/OpenType parser; a 2021 benchmark had it outlining glyphs 1.3x to 5x faster than FreeType, numbers its maintainers have since withdrawn as stale. | C | 🟡 Holds up in part |
| [**WAMR3D**](graphics-and-fonts/aymen94-wamr3d.md) | three.js-style 3D engine with a Rust/WASM core: 5.4x three.js WebGL on 50,000 separate meshes (18x only against three's WebGPU path), 2.7x-3.7x instanced. | C | 🟡 Holds up in part |
| [**rustybuzz (text shaping)**](graphics-and-fonts/harfbuzz-rustybuzz.md) | Pure-Rust port of HarfBuzz's shaper on top of ttf-parser; by its own README 1.5-2x slower than HarfBuzz, and now archived in favour of HarfRust. | C | ❌ Doesn't hold up |
| [**swash (glyph scaling and text shaping)**](graphics-and-fonts/dfrg-swash.md) | Pure-Rust font introspection, shaping and glyph rendering; its 2021 claim of 10-20% over FreeType and HarfBuzz was never backed by published numbers and was withdrawn in 2025. | D | ❌ Doesn't hold up |

## [UI layout](ui-layout/README.md)

**The default:** Yoga (C++) through bindings, such as the yoga crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**taffy (Flexbox, Grid and Block layout)**](ui-layout/dioxuslabs-taffy.md) | Pure-Rust CSS Flexbox, Grid and Block layout used by Servo, Bevy, Zed and Slint; 1.2x to 1.6x faster than Yoga on most Flexbox trees and over 10x on deep auto-sized ones. | C | ✅ Holds up |
| [**Rosin (layout solver)**](ui-layout/sailbrush-rosin.md) | GUI library whose Subform-style single-pass layout claims to lay out 10,000 nodes in 1.8 ms, 2.3x faster than Yoga and Taffy. | C | 🟡 Holds up in part |

## [Web frontend frameworks and GUI toolkits](frontend-and-gui/README.md)

**The default:** React for web frontends; Electron or Qt for desktop apps.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Leptos (fine-grained reactive web framework, WebAssembly)**](frontend-and-gui/leptos-rs-leptos.md) | Rust web framework with fine-grained signals compiled to WebAssembly; in the independent js-framework-benchmark it beats React 19 by about 1.2x and Yew by up to 1.4x, but trails vanilla JS by 1.27x. | B | ✅ Holds up |
| [**Sycamore (fine-grained reactive web framework, WebAssembly)**](frontend-and-gui/sycamore-rs-sycamore.md) | Rust web framework with fine-grained signals compiled to WebAssembly; about 1.2x faster than React 19 in the independent js-framework-benchmark, with less memory, but 1.26x behind vanilla JS. | B | ✅ Holds up |
| [**mocanvas**](frontend-and-gui/symbio-mocanvas.md) | tldraw-compatible infinite canvas with a Rust/WebAssembly engine and WebGL2 renderer: 2.4x-3.1x faster shape creation and up to 2.3x faster drags than tldraw 5.4. | C | ✅ Holds up |
| [**zgui**](frontend-and-gui/zortax-zgui.md) | Native Rust GUI with signals, real CSS and a retained wgpu renderer; fastest hover and sort at scale in its author's benchmark, not faster to build UI. | A | 🟡 Holds up in part |
| [**Dioxus (React-like Rust UI framework, web renderer)**](frontend-and-gui/dioxuslabs-dioxus.md) | React-like Rust UI framework; on the web it is level with Leptos and about 1.2x faster than React 19 on DOM updates, but in the benchmark app its bundle is 2.2x React's and first paint 2.3x slower. | B | 🟡 Holds up in part |
| [**Tauri (desktop and mobile apps on the system webview)**](frontend-and-gui/tauri-apps-tauri.md) | Desktop and mobile app shell on the OS webview with a Rust backend; builds are 54x to 125x smaller than Electron's and memory is lower on macOS and Linux, but not on Windows. | B | 🟡 Holds up in part |
| [**rari (React Server Components framework on a Rust runtime)**](frontend-and-gui/rari-build-rari.md) | React Server Components framework whose server runs on a Rust/V8 runtime; it serves a static test page 4x to 60x faster than Next.js, but ties it on a Suspense streaming route. | C | 🟡 Holds up in part |
| [**Quill (GPUI-based Telegram desktop client)**](frontend-and-gui/shinycake-quill.md) | Telegram desktop client drawn with GPUI on TDLib; its README reports about a third of Telegram Desktop's memory and a 2x to 4x faster launch, as rounded ratios only. | D | 🟡 Holds up in part |
| [**Floem**](frontend-and-gui/lapce-floem.md) | Signals-based native Rust UI library (Lapce's toolkit) that claims high performance; an independent benchmark finds it slow to build UI and memory-hungry at scale. | B | ❌ Doesn't hold up |
| [**Yew (virtual-DOM Rust web framework, WebAssembly)**](frontend-and-gui/yewstack-yew.md) | The longest-standing Rust web framework, React-like with a virtual DOM; in the independent js-framework-benchmark it is no faster than React 19 and about 1.5x to 1.7x slower than vanilla JS. | B | ❌ Doesn't hold up |
| [**matrix-rust-sdk (Element X)**](frontend-and-gui/matrix-org-matrix-rust-sdk.md) | Rust Matrix client SDK behind Element X; the launch claim of 'up to 6000x faster' has no published measurements and the gain came from the sliding sync API. | D | ❌ Doesn't hold up |
| [**Redlib (formerly Libreddit, private Reddit front end)**](frontend-and-gui/redlib-org-redlib.md) | A self-hosted, JavaScript-free Reddit front end in Rust (the continuation of Libreddit) whose speed table against reddit.com mixes a 2024 run with a stale 2022 Time to Interactive figure. | D | ❌ Doesn't hold up |
| [**Table RS (WASM data table for Yew, Dioxus and Leptos)**](frontend-and-gui/opensass-table-rs.md) | Paginated table component for Rust WASM frontends; its 5x-faster-than-TanStack claim compares a 50-row page with a virtualized million-row React table, without published runs. | D | ❌ Doesn't hold up |

## [Terminal UI frameworks](terminal-ui/README.md)

**The default:** ratatui with crossterm.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**SuperLightTUI (immediate-mode terminal UI library)**](terminal-ui/subinium-superlighttui.md) | Immediate-mode terminal UI library that rendered matched screens 2.2x to 27x faster per frame than ratatui 0.30.2 in its authors' text-equivalent harness. | A | ✅ Holds up |
| [**@visulima/tui**](terminal-ui/visulima-vis-tui.md) | Ink-compatible React TUI library; its 1.2x-2.3x faster mounts than Ink come from its TypeScript renderer, not the opt-in Rust diff engine. | C | 🟡 Holds up in part |

## [Browser engine components](browser-engines/README.md)

**The default:** The browser's existing C++ component.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**adblock-rust (Brave's network ad-blocking engine)**](browser-engines/brave-adblock-rust.md) | Brave's Rust ad-block engine (ABP and uBlock syntax); 69x faster on average than the C++ engine it replaced in 2019, 5.7 μs per request with EasyList+EasyPrivacy. | C | ✅ Holds up |
| [**Kitesurf (Cloudflare's Rust/WebAssembly browser engine for agents)**](browser-engines/cloudflare-kitesurf.md) | Cloudflare's agent browser built from Rust engine crates compiled to WebAssembly: 3-7x less CPU and memory than headless Chromium, but 1.7-1.8x slower per page. | C | 🟡 Holds up in part |
| [**Stylo (Quantum CSS, Firefox's parallel style engine)**](browser-engines/servo-stylo.md) | Servo's CSS engine, which replaced Gecko's C++ style system in Firefox 57: 3% to 27% faster page loads on Talos and 1.46x faster on StyleBench single-threaded, for 2% to 8% more memory. | C | 🟡 Holds up in part |
| [**quinn-udp (Firefox's QUIC UDP I/O)**](browser-engines/quinn-rs-quinn-quinn-udp.md) | Quinn's UDP I/O crate, which replaced NSPR for Firefox's HTTP/3 traffic in 2025; Mozilla reports CPU-bound throughput rising from under 1 to 4 Gbit/s in extreme cases, with no details. | D | 🟡 Holds up in part |
