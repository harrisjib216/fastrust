# assembly-theory (molecular assembly index calculation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computational chemistry and cheminformatics](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust, with a Python interface (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> Rust library for molecular assembly indices; the same branch-and-bound as assembly_go runs 6.5-120x faster in Rust, and up to 410x with new bounds (1.48 h vs 13 s on 55 natural products).

| | |
|---|---|
| **Beats** | assembly_go (Jirasek et al., 2024), the previous open Go implementation, with its default parameters |
| **Claimed result** | Mean time per dataset, assembly_go vs assembly-theory bb-logbound / bb-allbounds: gdb13_1201 0.968 s vs 0.149 s / 0.142 s; gdb17_200 46.189 s vs 3.446 s / 2.946 s; checks 212.000 s vs 1.767 s / 1.297 s; coconut_55 1.48 h vs 57.123 s / 12.996 s. bb-logbound speedup 6.5-120.0x; up to 410.0x with all bounds |
| **Workload** | Compute the molecular assembly index of every molecule in four reference datasets (1201 GDB-13 molecules, 200 GDB-17, a checks set, 55 COCONUT natural products) in sequence, excluding .mol parsing; 20 samples each. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 7950X (16 cores, 5.7 GHz), 64 GB RAM |
| **OS** | Linux |
| **Measured** | 2025-07 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Any Rust target; Python wheels |
| **Install** | cargo add assembly-theory (Python: pip install assembly-theory) |
| **Links** | [repository](https://github.com/DaymudeLab/assembly-theory) · [documentation](https://docs.rs/assembly-theory) · [benchmark](https://arxiv.org/html/2507.08852v1) |

## Verdict

The assembly-theory paper (also in JOSS) times whole reference datasets: on 200 GDB-17 molecules assembly_go takes 46.189 s against 3.446 s for the same branch-and-bound with a logarithmic bound in Rust, and on 55 COCONUT natural products 1.48 h against 57.123 s (13.0 s with all bounds). The like-for-like algorithm (bb-logbound) is 6.5x-120x faster, which the authors attribute to Rust versus Go; new bounds add up to 410x on large molecules. On the smallest dataset the gap is only about 6.5x.

**Why tier C:** First-party (the assembly-theory authors); the benchmark suite (criterion) and datasets are in the repository and the CPU is stated, but the Rust and Go versions are not, and the slowest assembly_go run was measured once.

## Use it when

- You compute assembly indices for large molecule sets or for big natural products
- You want to compare assembly algorithms on equal footing from Python or Rust

## Skip it when

- You need the closed-source algorithm of Seet et al. (2024), which the paper uses only for ground truth

## How it is fast

The same exhaustive branch-and-bound search over duplicate subgraphs, but in compiled Rust with compact molecular graph representations and optional parallelism; new integer and vector addition-chain bounds prune far more of the search tree on large molecules.

## What it costs

- Exact assembly index is still exponential in the worst case, so very large molecules remain slow

## Problems with the evidence

- First-party benchmark
- Speedups mix language and algorithm: only the bb-logbound column is like-for-like with assembly_go
- The coconut_55 assembly_go time is a single run
- Benchmarks exclude .mol parsing

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> assembly_go bb-naive bb-logbound bb-intbound bb-allbounds gdb13_1201 0.968 s 0.147 s 0.149 s 0.140 s 0.142 s gdb17_200 46.189 s 4.586 s 3.446 s 2.988 s 2.946 s checks 212.000 s 12.635 s 1.767 s 1.357 s 1.297 s coconut_55 1.48 h ∗ 175.687 s 57.123 s 13.188 s 12.996 s
>
> — [arxiv.org/html/2507.08852v1](https://arxiv.org/html/2507.08852v1)

> The 6.5–120.0x speedup of bb-logbound over assembly_go most clearly represents the efficiency of Rust over Go, since both use the same branch-and-bound approach with a logarithmic bound. Algorithmic improvements such as the bb-allbounds combination of an integer addition chain bound ( Seet et al., 2024 ) and our novel vector addition chain bound yield more dramatic speedups for larger molecules, l…
>
> — [arxiv.org/html/2507.08852v1](https://arxiv.org/html/2507.08852v1)

> The benchmark times the MA calculation of all molecules in a given dataset in sequence, excluding the time required to parse and load .mol files into internal molecular graph representations. assembly_go uses its default parameters while assembly-theory tests each of its algorithm variants independently. Each benchmark was run on a Linux machine with a 5.7 GHz Ryzen 9 7950X CPU (16 cores) and 64 G…
>
> — [arxiv.org/html/2507.08852v1](https://arxiv.org/html/2507.08852v1)

> Means are reported over 20 samples per software–dataset pair, except those marked with an ∗ \ast which have prohibitively long runtimes and thus ran only once.
>
> — [arxiv.org/html/2507.08852v1](https://arxiv.org/html/2507.08852v1)

> cargo add assembly-theory
>
> — [github.com/DaymudeLab/assembly-theory/blob/2cf734a59fba0e1dabe74abc…](https://github.com/DaymudeLab/assembly-theory/blob/2cf734a59fba0e1dabe74abc203da809bdc53754/README.md)

</details>
