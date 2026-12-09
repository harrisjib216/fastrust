# MatLivre (MATLAB-language runtime and live script editor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Clean-room Rust implementation of MATLAB with a live script editor; 5.5x faster than MATLAB R2023b and 83x faster than Octave by geomean on a 12-case suite that favours its loops.

| | |
|---|---|
| **Beats** | MATLAB R2023b Update 3 (the reference implementation) and GNU Octave 11.3.0, with Scilab 2025.0.0 on a port of the same suite |
| **Claimed result** | 12-case language benchmark, best of 3, geometric mean: '5.5x faster than MATLAB, 83x faster than Octave, 83x faster than Scilab'; faster than MATLAB in 11 of 12 cases (struct_fields 144.11 ms vs 0.65 ms, scalar_loop 4.57 ms vs 2.69 ms; linsolve_300 0.53 ms vs 0.59 ms, slower). Sparse suite vs MATLAB: tridiagonal solve n = 3,000 0.07 ms vs 0.13 ms (1.7x slower), conjugate gradients 3.02 ms vs 4.16 ms (1.4x slower), elementwise math on 1e7 elements 139.8 ms vs 31.9 ms (4.4x faster). |
| **Workload** | benchmarks/bench.m run unchanged in MATLAB, Octave and MatLivre (Scilab runs a port): scalar loops, Collatz while loop, recursive fib(20), array growth, indexed assignment, vector math on 2M elements, 300x300 matmul and linsolve, sort of 1e6, string building, struct field updates, cell operations; plus a sparse and large-array suite |
| **Metric** | time per case (ms, best of 3), geometric mean of ratios |
| **Hardware** | Intel Core i5-10600K (6 cores / 12 threads), 24 GB RAM |
| **OS** | Windows 11 Pro |
| **Toolchain** | MatLivre release build; rustc version not stated |
| **Measured** | 2026-11-07 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Windows 11 (installer), macOS (Apple Silicon and Intel) and Linux built from source |
| **Install** | Windows installer from GitHub Releases; cargo build on macOS and Linux (AUR package on Arch) |
| **Links** | [repository](https://github.com/campuslivre/matlivre) · [documentation](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/README.md) · [benchmark](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md) |

## Verdict

The published table supports the geometric means (5.5x faster than MATLAB, 83x faster than Octave) on a 12-case suite of loops, recursion, growth, strings and structs, but the author notes the suite is small and favours MatLivre's compiled loops; on numerical kernels it is level with or behind MATLAB (linsolve_300 1.1x slower, sparse tridiagonal solve 1.7x slower, conjugate gradients 1.4x slower), and many cases run in under a millisecond.

**Why tier C:** First-party; the .m and .sce scripts, CPU, RAM, OS and every competitor's version are published and checksums agree, but each case is a best-of-3 single run and the MatLivre build settings and rustc version are not stated.

## Use it when

- You run loop-heavy, struct- or string-heavy MATLAB scripts or live scripts and want them to start and run fast without a MATLAB licence
- You want something faster than GNU Octave for MATLAB code

## Skip it when

- Your code depends on toolboxes or functions MatLivre has not implemented
- Your time goes to dense or sparse linear solves, where MATLAB was level or faster

## How it is fast

Loops are compiled to native code with Cranelift, linear algebra and FFT are multithreaded, chains of elementwise operators are fused and evaluated in cache-sized blocks on several threads, reductions work in place, and a retaining allocator cuts allocation cost; the app is a single native executable, so it starts in 0.3 s where MATLAB's desktop takes about 4 s.

## What it costs

- An independent reimplementation: coverage of MATLAB's 2,149 claimed functions is checked against R2023b output but not against every toolbox behaviour
- Sparse matrices without a native sparse kernel are expanded to dense, which can run out of memory

## Problems with the evidence

- The author says the suite is small and favours MatLivre's native loop compilation and does not measure toolbox breadth
- Several cases finish in under 1 ms, where the author reports run-to-run variation of tens of percent
- Best of 3 runs, one Windows machine; MatLivre's column was re-measured after an allocator change
- Behind MATLAB on linsolve_300, sparse conjugate gradients, rand of 1e7 numbers, QR and symmetric eig

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> All measurements on the same machine: Intel Core i5-10600K (6 cores / 12 threads), 24 GB RAM, Windows 11 Pro. MATLAB R2023b Update 3, GNU Octave 11.3.0, Scilab 2025.0.0, MatLivre release build.
>
> — [github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29…](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md)

> Each case is the best of 3 runs and reports a checksum, and **all 12 checksums agree in all four engines**. Run date: 2026-11-07 (MatLivre column re-measured after the allocator change).
>
> — [github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29…](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md)

> | scalar_loop (2M iterations) | 4.57 | 2,267.82 | 1,662.67 | 2.69 | 1.7x faster | 619x faster |
>
> — [github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29…](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md)

> | linsolve_300 | 0.53 | 1.54 | 0.48 | 0.59 | 1.1x slower | 1.2x slower |
>
> — [github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29…](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md)

> | struct_fields (500k updates) | 144.11 | 4,309.09 | 1,841.38 | 0.65 | 223x faster | 2,846x faster |
>
> — [github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29…](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md)

> Geometric mean: **5.5x faster than MATLAB, 83x faster than Octave, 83x faster than Scilab**. MatLivre is faster than MATLAB in 11 of 12 cases, than Octave in all 12 and than Scilab in 10.
>
> — [github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29…](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md)

> The suite is small and favours MatLivre's native loop compilation; it does not measure toolbox breadth or plotting.
>
> — [github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29…](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md)

> | sparse tridiagonal solve, n = 3,000 | 0.07 | 0.32 | 0.13 | 1.7x slower | 2.5x faster |
>
> — [github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29…](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md)

> | conjugate gradients on the Poisson matrix | 3.02 | 2.87 | 4.16 | 1.4x slower | 1.5x slower |
>
> — [github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29…](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md)

> | elementwise math, 1e7 elements | 139.8 | 485.2 | 31.9 | 4.4x faster | 15.2x faster |
>
> — [github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29…](https://github.com/campuslivre/matlivre/blob/cac17447d4d7af7c1a5919a7ad6e29e478ea2493/docs/performance.md)

</details>
