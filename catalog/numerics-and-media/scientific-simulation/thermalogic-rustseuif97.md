# SEUIF97 (IAPWS-IF97 water and steam properties)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> IAPWS-IF97 steam-table library that computes water properties 3-7x faster than CoolProp IF97.

| | |
|---|---|
| **Beats** | CoolProp IF97 (the C++ header-only IAPWS-IF97 implementation used by CoolProp) |
| **Claimed result** | "3-7x speedup" over CoolProp IF97; "5-20x" over naive powi() loops; "~2× speedup" over the earlier C version of SEUIF97 |
| **Workload** | Enthalpy, entropy and specific volume from (p, t) and other input pairs at four states (high pressure, low pressure, critical, high temperature), 1,000,000 calls each, SEUIF97 called through its C shared library from C++ |
| **Metric** | time per property call |
| **Toolchain** | C++ harness: -O3 -march=native -flto -funroll-loops -ffast-math; Rust library from cargo build --release |
| **Last commit** | 2026-07-03 |
| **Platforms** | Any Rust target; C shared library, Python (PyPI) and WebAssembly (npm) bindings |
| **Install** | cargo add seuif97 (or pip install seuif97) |
| **Links** | [repository](https://github.com/thermalogic/RustSEUIF97) · [documentation](https://docs.rs/seuif97) · [benchmark](https://github.com/thermalogic/RustSEUIF97/blob/aa0e15c242d24d078ea1a71f49185a697c163b18/README.md) |

## Verdict

The README claims a 3-7x speedup over CoolProp IF97, and the C++ harness and its log are in the repository: on four test states at 1,000,000 iterations each, the per-state averages range from about 4.6x to 7.3x for h, s and v. The log subtracts the measured FFI overhead (about 1.5 ns) from the Rust times, which flatters SEUIF97 slightly.

**Why tier C:** First-party; the C++ benchmark (compiled -O3 -march=native -flto -ffast-math) and its output are public, but no CPU, OS or Rust version is stated and the per-case numbers are in a UTF-16 log only.

## Use it when

- Evaluating water/steam properties millions of times (process simulation, optimization, online monitoring)

## Skip it when

- You need other fluids or mixtures that CoolProp covers
- You need IAPWS-95 reference accuracy rather than the IF97 industrial formulation

## How it is fast

Polynomial sums of the IF97 equations are split into cache- and SIMD-friendly tiles, and Gibbs/Helmholtz terms and their derivatives share powers so all properties come from one pass, instead of powi() in loops.

## Problems with the evidence

- First-party benchmark with no machine stated
- Speedups are corrected by subtracting measured FFI overhead from the Rust times
- The C++ harness uses -ffast-math

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> SEUIF97 achieves a **5-20x** speedup over naive implementations that use the Rust standard library's `powi()` in `for` loops
>
> — [github.com/thermalogic/RustSEUIF97/blob/aa0e15c242d24d078ea1a71f491…](https://github.com/thermalogic/RustSEUIF97/blob/aa0e15c242d24d078ea1a71f49185a697c163b18/README.md)

> | **Calculation Speed**                 | Baseline       | **~2× speedup**           |
>
> — [github.com/thermalogic/RustSEUIF97/blob/aa0e15c242d24d078ea1a71f491…](https://github.com/thermalogic/RustSEUIF97/blob/aa0e15c242d24d078ea1a71f49185a697c163b18/README.md)

> SEUIF97 achieves **3-7x speedup** over [CoolProp IF97](https://github.com/CoolProp/IF97). Benchmarking code and data are available in the bench_coolprop_if97 directory.
>
> — [github.com/thermalogic/RustSEUIF97/blob/aa0e15c242d24d078ea1a71f491…](https://github.com/thermalogic/RustSEUIF97/blob/aa0e15c242d24d078ea1a71f49185a697c163b18/README.md)

> CFLAGS= -O3 -march=native -flto -funroll-loops -ffast-math
>
> — [github.com/thermalogic/RustSEUIF97/blob/aa0e15c242d24d078ea1a71f491…](https://github.com/thermalogic/RustSEUIF97/blob/aa0e15c242d24d078ea1a71f49185a697c163b18/bench_coolprop_if97/makefile)

</details>
