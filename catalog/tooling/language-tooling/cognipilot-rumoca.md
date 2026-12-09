# Rumoca (Rust-native Modelica compiler and simulator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust Modelica compiler; 4.18x faster compilation than OpenModelica, but its interpreted simulator is slower on large models (0.22x throughput), on an easy subset that favours it.

| | |
|---|---|
| **Beats** | OpenModelica 1.26.7 (OMC), the reference open-source Modelica compiler and simulator |
| **Claimed result** | 100 agreeing MSL models vs OpenModelica 1.26.7: compilation faster in every bin, throughput 4.18; simulation throughput 0.22 (OMC faster on large systems; 0.29, 0.05, 0.01 in the top three bins); end to end median per-model speedup 4.79, throughput 3.01, largest bin 0.54 |
| **Workload** | Build and simulate each of the 100 Modelica Standard Library models both tools simulate to the stop time with agreeing traces; 14 core-pinned workers, 10 s timeout, warm caches on both sides; medians per scalar-equation-count bin. |
| **Metric** | time (wall, per model) |
| **Hardware** | AMD Ryzen 9 5950X (16 cores, 32 threads), 64 GB RAM |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | OpenModelica 1.26.7; Rumoca with Cranelift JIT |
| **Measured** | 2026-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows; browser via WebAssembly; VS Code extension, Python and npm packages |
| **Install** | CLI from the GitHub releases; also a VS Code extension, a Python package and npm @cognipilot/rumoca |
| **Links** | [repository](https://github.com/cognipilot/rumoca) · [documentation](https://rumoca.cognipilot.org/) · [benchmark](https://arxiv.org/html/2606.14998v1) |

## Verdict

The Rumoca paper compares build-and-simulate wall time against OpenModelica on the 100 Modelica Standard Library models that both tools simulate and agree on. Compilation is faster in every size bin (2.6-5.2x, throughput 4.18x), because Rumoca JIT-compiles with Cranelift instead of generating C and calling gcc. Simulation is a different story. Rumoca's interpreted integration leads only on tiny models, reaches parity near 25-49 equations, and then falls behind (0.29x, 0.05x, 0.01x in the top bins; throughput 0.22x). End to end, the median per-model speedup is 4.79x and throughput 3.01x, with the 250+ equation bin going to OMC (0.54x). The authors say the agreeing subset 'plausibly favors Rumoca', and that the compile gap may partly reflect caching asymmetry. The speedup is in compilation only.

**Why tier A:** First-party but unusually candid: same workstation, OMC version stated, core-pinned worker pools, per-stage medians plus throughput ratios, and the authors' own list of biases in Rumoca's favour.

## Use it when

- Fast edit-compile-run loops on small and medium Modelica models
- Exporting Modelica models to CasADi, SymPy, JAX or FMI, or running them in the browser

## Skip it when

- Large or stiff models, index reduction, tearing and event-heavy simulations, where OMC is faster and more capable
- Models outside the subset both tools handle (OMC simulates many more MSL models)

## How it is fast

Lowers Modelica to a DAE and a solver IR, then JIT-compiles it with Cranelift in-process, avoiding OpenModelica's C code generation and gcc invocation; IR for shared MSL components is cached across models.

## What it costs

- Narrower Modelica coverage than OpenModelica
- Interpreted integration loop

## Problems with the evidence

- Only models both tools simulate and agree on; the authors say this plausibly favours Rumoca
- Rumoca's warm per-worker IR cache may give it a caching advantage OMC lacks
- Small-model-weighted medians (62 of 100 models have 24 or fewer equations)

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> The two tools have opposite performance profiles: Rumoca’s advantage is concentrated in compilation, while its interpreted integration loop is slower than OMC’s native code on large systems, so a combined figure would hide the crossover.
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> All timings were collected on a single workstation running Ubuntu 24.04 with an AMD Ryzen 9 5950X (16 cores, 32 threads) and 64 GB of RAM.
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> All OMC references were produced with OpenModelica 1.26.7.
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> Compilation (panel b): Rumoca is faster in every bin
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> throughput 4.18
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> reaches parity near 25–49 equations, and then falls behind sharply ( 0.29
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> in the top three bins; throughput 0.22
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> Total (panel a): end to end, Rumoca is faster on all but the very largest systems—median per-model speedup 4.79
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> throughput 3.01
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> only the 250+ bin (two models) tips to OMC, at 0.54
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> ( 0.29 × 0.29\times , 0.05 × 0.05\times , 0.01 × 0.01\times in the top three bins
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> draw models from the 100-model agreeing set
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

> this easy-and-agreeing subset plausibly favors Rumoca, and OMC remains the more robust and capable simulator.
>
> — [arxiv.org/html/2606.14998v1](https://arxiv.org/html/2606.14998v1)

</details>
