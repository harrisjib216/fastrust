# CBET laser-plasma simulator rewritten in Rust ("Rewrite it in Rust" case study, against its C++ and MATLAB versions)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust (C++ and MATLAB baselines)` · ⚪ unknown

> Academic port of a laser-plasma ray-tracing simulator from C++ to Rust that ran 1.6-5.6x faster, though the two codes differ in data layout and execute 4x different branch and store counts.

| | |
|---|---|
| **Beats** | The authors' own C++ implementation of the same Cross Beam Energy Transfer ray-tracing model (compiled with Clang 14 or GCC 11/12 at -O3 -march=native), and the original MATLAB code it was ported from |
| **Claimed result** | Sequential Rust vs C++: "at least 1.6" times as fast in smaller cases, "up to 5.6" times on the large mesh on the EPYC machine. perf on Xeon, 500x500 mesh, billions of events MATLAB / C++ (clang) / Rust: cycles 215.931 / 32.624 / 18.229 (C++/Rust 1.79); branches 65.708 / 15.475 / 3.663 (4.23); L1-dcache-stores 58.954 / 10.103 / 2.444 (4.13). Parallel Rust (Rayon, all threads): 2500x2500 mesh 24.926s Xeon, 17.727s Threadripper, 15.600s EPYC |
| **Workload** | Two-dimensional Cross Beam Energy Transfer (CBET) simulation of two high-intensity laser beams by ray tracing, on 500x500 and 2500x2500 meshes; sequential runs plus a Rayon-parallel Rust version |
| **Metric** | Program runtime (seconds) and perf hardware-event counts |
| **Hardware** | Intel Xeon W-2295 (18 cores); AMD Ryzen Threadripper PRO 5975WX (32 cores); AMD EPYC 9124 (16 cores) |
| **OS** | Linux |
| **Toolchain** | rustc 1.79.0; Clang 14.0.6; GCC 11.4.0 (Xeon, EPYC) and 12.3.0 (Threadripper); -O3, with -march=native for C++ |
| **Measured** | 2024-10 |
| **Platforms** | Linux x86-64 (as tested) |
| **Install** | Not released; the paper describes the implementation |
| **Links** | [documentation](https://arxiv.org/abs/2410.19146) · [benchmark](https://arxiv.org/html/2410.19146v1) |

## Verdict

The paper reports the sequential Rust version 1.6x to 5.6x faster than C++, but it compares two different programs: the Rust port stores crossings as per-ray vectors of structs while the C++ uses parallel arrays, and perf shows the C++ executing 4.23x as many branches and 4.13x as many L1 stores. The authors say they cannot explain the gap and attribute it tentatively to layout or compiler optimizations, and the code is not published, so the numbers show this Rust port beat this C++ port, not that Rust beats C++ by that margin.

**Why tier C:** First-party academic paper with three named machines, compiler versions and flags, and perf counter tables, but the source code is not released and the per-case sequential runtimes appear only in figures; only the 1.6x and 5.6x bounds are stated in text.

## Use it when

- As evidence that a careful Rust port of a C++ scientific code need not lose speed, and that Rayon parallelism is easy to add

## Skip it when

- As a language-level speed estimate: the two implementations differ in structure, and the gap is not explained

## How it is fast

The Rust version keeps each ray's crossing data in a vector of structs and uses iterators and closures over them, where the C++ spreads crossing fields over parallel arrays; perf shows far fewer loads, stores and branches in the Rust build. Rayon then parallelizes the ray loop.

## What it costs

- Not a reusable library: a research code described in a paper

## Problems with the evidence

- Source code for neither version is published
- The C++ baseline was written by the same group and ported from MATLAB written for expediency
- Per-mesh sequential runtimes are only in figures
- Rust's cache-miss ratio was worse; its advantage is fewer total memory operations and branches

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> They also show that the Rust implementation is at least 1.6 × \times as fast as the C++ version, in smaller cases, with performance gains of up to 5.6 × \times , in the case of the large mesh on the EPYC machine.
>
> — [arxiv.org/html/2410.19146v1](https://arxiv.org/html/2410.19146v1)

> Table 2: Occurrence of selected events, as measured by the perf tool, in billion events. event MATLAB C++ (clang) Rust C++/Rust cycles 215.931 32.624 18.229 1.79 × \times L1-dcache-loads 98.922 17.235 6.420 2.69 × \times L1-dcache-load-misses 4.527 0.6796 0.4432 1.53 × \times L1-dcache-stores 58.954 10.103 2.444 4.13 × \times branches 65.708 15.475 3.663 4.23 × \times
>
> — [arxiv.org/html/2410.19146v1](https://arxiv.org/html/2410.19146v1)

> Table 1: Rust parallel version runtime machine 500x500 2500x2500 Xeon 1.344s 24.926s Threadripper 1.313s 17.727s EPYC 1.347s 15.600s
>
> — [arxiv.org/html/2410.19146v1](https://arxiv.org/html/2410.19146v1)

> The Rust compiler version is 1.79.0 and the Clang compiler version is 14.0.6 on all machines.
>
> — [arxiv.org/html/2410.19146v1](https://arxiv.org/html/2410.19146v1)

> The C++ and Rust implementations were compiled with -O3 optimizations, and the Rust implementation was run with one thread, to make a fair sequential comparison. The C++ code was also compiled to target the CPUs it was being compiled on, using the -march=native compiler option.
>
> — [arxiv.org/html/2410.19146v1](https://arxiv.org/html/2410.19146v1)

> Differences may be explained by more aggressive compiler optimizations on the part of Rust. However, understanding how compiler optimizations affect the performance of CBET is outside of the scope of this paper
>
> — [arxiv.org/html/2410.19146v1](https://arxiv.org/html/2410.19146v1)

</details>
