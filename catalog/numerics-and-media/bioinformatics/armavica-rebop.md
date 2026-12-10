# rebop (Gillespie stochastic simulation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with Python bindings)` · `MIT` · 🟢 active

> A Gillespie stochastic simulator for chemical reaction networks that ran a 100-simulation benchmark about 8x faster than GillesPy2 and BioNetGen in its authors' 2021 test.

| | |
|---|---|
| **Beats** | GillesPy2 (C++ solver driven from Python) and BioNetGen (C++ and Perl), plus DiffEqJump.jl in Julia |
| **Claimed result** | Vilar oscillator (9 species, 16 reactions), t=0 to t=200, wall time including initialization or compilation: 100 simulations take 2.377 s with the rebop macro DSL vs 19.965 s (GillesPy2), 21.002 s (BioNetGen) and 36.611 s (DiffEqJump.jl), and 5.811 s with the Python bindings; 1 simulation takes 0.5423 s vs 3.828, 0.451 and 29.853 s, and 0.0904 s via Python. 8.4x GillesPy2 and 8.8x BioNetGen at 100 simulations (derived from page data). |
| **Workload** | N repeated stochastic simulations of the Vilar genetic oscillator (9 species, 16 mass-action reactions) from t=0 to 200, recording the state every time unit, including start-up and compilation |
| **Metric** | time (wall clock for N simulations) |
| **Toolchain** | cargo run --release under hyperfine for the macro DSL; rustc version not stated |
| **Measured** | 2021-08 |
| **Last commit** | 2026-08-24 |
| **Platforms** | Any Rust target; Python wheels on PyPI |
| **Install** | cargo add rebop (or pip install rebop) |
| **Links** | [repository](https://github.com/Armavica/rebop) · [documentation](https://docs.rs/rebop) · [benchmark](https://github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1ef2a/benchmarks/benches/vilar/vilar.csv) |

## Verdict

In the authors' Vilar-oscillator benchmark, 100 simulations take 2.4 s with rebop's macro DSL (compilation included) against 20.0 s for GillesPy2 and 21.0 s for BioNetGen, about 8x, and 5.8 s through the Python bindings. The data is from August 2021, with no hardware and no versions for the other tools, and BioNetGen was faster for a single run (0.451 vs 0.5423 s).

**Why tier C:** First-party; the model files and commands for every tool and the CSV are in the repository, but no hardware, OS or tool versions are stated and the data is from 2021.

## Use it when

- You run many stochastic simulations of mass-action reaction networks
- You want a fast Gillespie SSA from Python without writing Rust

## Skip it when

- You need features it lacks: compartments, arbitrary rate laws, tau-leaping, SBML, events or spatial models
- You run a single simulation once, where start-up dominates and BioNetGen was faster

## How it is fast

The define_system! macro turns a reaction network into specialized Rust code at compile time (fixed species and propensity updates, no interpretation); the run-time Gillespie API used by the Python bindings is an optimized direct-method SSA and is typically 2-3x slower than the macro.

## What it costs

- The fastest path needs a Rust compile per model change
- Mass-action kinetics only

## Problems with the evidence

- The benchmark data is from 2021; versions of GillesPy2, BioNetGen and DiffEqJump.jl are not recorded
- No hardware or OS is stated
- Timings include compilation and start-up, which dominate DiffEqJump.jl's 29.9 s single run
- The authors note the other tools have more features and some write more or less output
- The jumpax project, a competing JAX jump-process library, re-ran rebop's Vilar benchmark in July 2026 (no hardware or versions stated): 101 simulations took 4.19 s through rebop's Python API against 13.53 s for Julia's JumpProcesses including start-up and compilation, but 0.199 s once Julia was warmed up, about 21x faster than rebop's Python bindings (derived from page data); rebop's faster macro DSL was not measured.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> #N,rebop macro,GillesPy2,BioNetGen,DiffEqJump.jl,rebopy 1,0.5423,3.828,0.451,29.853,0.0904
>
> — [github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1…](https://github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1ef2a/benchmarks/benches/vilar/vilar.csv)

> 100,2.377,19.965,21.002,36.611,5.811
>
> — [github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1…](https://github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1ef2a/benchmarks/benches/vilar/vilar.csv)

> we used a real-world model of low-medium size (9 species and 16 reactions): the Vilar oscillator
>
> — [github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1…](https://github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1ef2a/README.md)

> we simulate this model from `t=0` to `t=200`, reporting the state at time intervals of `1` time unit.
>
> — [github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1…](https://github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1ef2a/README.md)

> This means that we always include initialization or (re-)compilation time if applicable.
>
> — [github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1…](https://github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1ef2a/README.md)

> It is   typically 2 or 3 times slower than the macro DSL, but still faster   than all other software tried.
>
> — [github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1…](https://github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1ef2a/README.md)

> `hyperfine 'touch vilar.rs && cargo run --release --bin vilar'`
>
> — [github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1…](https://github.com/Armavica/rebop/blob/987c861ac3d3ea7a686d7316e4be42693cc1ef2a/benchmarks/benches/vilar/README.md)

> Benchmark code taken from [https://github.com/Armavica/rebop/tree/main/benches/vilar](https://github.com/Armavica/rebop/tree/main/benches/vilar).
>
> — [github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029…](https://github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029b2f/README.md)

> ds = vilar.run({"Da": 1, "Dr": 1}, tmax=200, nb_steps=200)
>
> — [github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029…](https://github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029b2f/benchmarking/rebop_benchmark.py)

> 101,4.190399885177612
>
> — [github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029…](https://github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029b2f/benchmarking/results/rebop_vilar.csv)

> sol = solve(prob_jump_warm, SSAStepper(), saveat=1.)
>
> — [github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029…](https://github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029b2f/benchmarking/julia_benchmark.jl)

> 101,0.1987171173095703
>
> — [github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029…](https://github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029b2f/benchmarking/results/julia_vilar_no_compile.csv)

> 101,13.528779029846191
>
> — [github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029…](https://github.com/lockwo/jumpax/blob/9c776eae8dff5ce07a0baa2f3f949e4c2d029b2f/benchmarking/results/julia_vilar_with_compile.csv)

</details>
