# TPDE codegen backend for rustc (-Zllvm-tpde)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Compile times](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Ships with Rust · `C++ (TPDE) integrated into rustc` · 🟢 active

> Experimental rustc backend for debug builds that is 10-20x faster than LLVM at codegen but cut a clean ripgrep build only about 9% beyond parallel-frontend fixes.

| | |
|---|---|
| **Beats** | rustc's default LLVM backend for unoptimized debug builds, on current rustc main |
| **Claimed result** | Backend work 10-20x faster than LLVM; codegen wall time 13.3 seconds with LLVM vs 13.1 seconds with TPDE (1.5%) before parallelizing IR generation; memory about 20% lower. Clean ripgrep debug build with the parallelism PRs: 6.999 s (main, LLVM) vs 5.739 s (-18.0%, LLVM) vs 5.226 s (-25.3%, TPDE); memory 495.3 MiB vs 550.7 MiB vs 445.9 MiB. With parallel IR generation alone: LLVM 8.9% faster, TPDE 16.8% faster, TPDE ~9% on top |
| **Workload** | Clean debug build of ripgrep (all crates), rustc main vs rustc with parallel IR generation and three other parallelism PRs, with the LLVM and TPDE backends |
| **Metric** | wall time and peak memory (hyperfine mean) |
| **Hardware** | 24-core 5.5GHz Intel i9, 8 frontend threads |
| **OS** | Linux |
| **Toolchain** | rustc main built from source with -Zllvm-tpde and PRs #166135, #166732, #166685, #167038 |
| **Measured** | 2026-12-08 |
| **Platforms** | x86_64 and AArch64 Linux; no macOS yet |
| **Install** | Nightly -Zllvm-tpde, which currently requires building rustc from source with bootstrap options set |
| **Links** | [repository](https://github.com/tpde2/tpde) · [documentation](https://rustc-dev-guide.rust-lang.org/tpde/internals.html) · [benchmark](https://technop.org/blog/tpde/) |

## Verdict

TPDE itself does the backend work 10-20x faster, but on its own it barely moved wall time: codegen took 13.3 s with LLVM and 13.1 s with TPDE (1.5%), because rustc's serial IR generation was the bottleneck. With four unmerged parallelism PRs, a clean ripgrep debug build drops from 6.999 s to 5.739 s with LLVM (-18.0%) and to 5.226 s with TPDE (-25.3%), so TPDE's own share is about 9% plus lower memory. The speedup is real but much smaller than the backend number suggests, needs a from-source compiler and comes from one author's benchmark on one project.

**Why tier C:** Written by the developer of the integration; hyperfine output and hardware are given, but only ripgrep was timed end to end and the PRs were still in review.

## Use it when

- You build rustc from source and want faster opt-level 0 or 1 debug builds on Linux
- Your builds are backend-heavy and you already use the parallel frontend

## Skip it when

- You need a rustup toolchain, LTO, macOS, or optimized builds: TPDE errors on LTO and warns at high optimization levels
- You expect the backend's 10-20x to show up in total build time

## How it is fast

TPDE compiles LLVM IR to machine code in a single fast pass without LLVM's pass pipeline, falling back to LLVM for the 1-2% of functions it can't handle. The end-to-end gain only appears once rustc generates IR in parallel, so backend threads are not starved by the serial frontend.

## What it costs

- Generated code is unoptimized debug code; runtime similar to LLVM only at low optimization levels
- The parallel IR generation it depends on raised memory use with LLVM by 11.2% in the ripgrep run

## Problems with the evidence

- Only ripgrep was benchmarked end to end, on one machine
- Most of the gain comes from parallelism PRs that also speed up the LLVM backend and were still in review
- Before parallel IR generation, TPDE and LLVM wall times were indistinguishable from noise

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> In both Clang and rustc, the same work is 10-20x faster with TPDE than with LLVM, with similar runtime performance
>
> — [technop.org/blog/tpde/](https://technop.org/blog/tpde/)

> the total time spent in codegen is 13.3 seconds with LLVM, but 13.1 seconds with TPDE—a 1.5% difference.
>
> — [technop.org/blog/tpde/](https://technop.org/blog/tpde/)

> Using TPDE did reduce memory consumption by about 20%
>
> — [technop.org/blog/tpde/](https://technop.org/blog/tpde/)

> A debug build across all crates with the LLVM backend becomes 8.9% faster than current main, while a full debug build with TPDE becomes 16.8% faster (so with this change, TPDE is cumulatively ~9% faster).
>
> — [technop.org/blog/tpde/](https://technop.org/blog/tpde/)

> Wall Time 6.999 s ± 0.097 s 6.834 s … 7.169 s Memory 495.3 MiB ± 2.7 MiB
>
> — [technop.org/blog/tpde/](https://technop.org/blog/tpde/)

> Wall Time 5.739 s ± 0.148 s 5.485 s … 5.924 s -18.0% Memory 550.7 MiB ± 5.5 MiB 542.5 MiB … 558.8 MiB +11.2%
>
> — [technop.org/blog/tpde/](https://technop.org/blog/tpde/)

> Wall Time 5.226 s ± 0.140 s 5.008 s … 5.418 s -25.3% Memory 445.9 MiB ± 3.3 MiB
>
> — [technop.org/blog/tpde/](https://technop.org/blog/tpde/)

> Run with 8 frontend threads on a 24-core 5.5GHz Intel i9.
>
> — [technop.org/blog/tpde/](https://technop.org/blog/tpde/)

> It currently requires you to compile rustc from source and tweak some bootstrap options
>
> — [technop.org/blog/tpde/](https://technop.org/blog/tpde/)

> it will error if you try to use LTO, or print a warning if you use a high optimization level
>
> — [technop.org/blog/tpde/](https://technop.org/blog/tpde/)

</details>
