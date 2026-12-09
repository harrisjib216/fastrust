# RunMat (MATLAB-language runtime with a JIT, against GNU Octave)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Mixed licensing · `Rust` · `BUSL-1.1 for 0.7.0 and later; earlier releases MIT with added attribution and copyleft terms` · 🟢 active

> MATLAB-syntax runtime in Rust; its launch '150-180x faster than Octave' timed whole processes, so every Octave figure is mostly Octave's ~0.9 s startup.

| | |
|---|---|
| **Beats** | GNU Octave 9.4.0 run as octave --no-gui per script |
| **Claimed result** | Apple M2 Max, avg seconds Octave vs RunMat interpreter vs JIT: Startup Time 0.9147 vs 0.0050 vs 0.0053 (172x–183x); Matrix Operations 0.8220 vs 0.0050 vs 0.0050 (164x); Mathematical Functions 0.8677 vs 0.0057 vs 0.0053 (153x–163x); Control Flow 0.8757 vs 0.0057 vs 0.0057 (155x). Headline: 150–180x faster than GNU Octave |
| **Workload** | Four small .m scripts (matrix add/multiply/transpose up to 500x500; sin/cos/exp/log/sqrt/sum/mean/std on up to 500k elements; loops up to 10,000 iterations), each run as a fresh process, one warm-up and three timed runs |
| **Metric** | wall-clock time per process (shell time) |
| **Hardware** | Apple M2 Max, 12 cores, 32 GB |
| **OS** | macOS (Darwin 24.6.0) |
| **Toolchain** | runmat 0.0.1 with BLAS/LAPACK; GNU Octave 9.4.0 |
| **Measured** | 2025-08-07 |
| **Last commit** | 2026-12-08 |
| **Platforms** | macOS, Linux, Windows; browser (WASM) |
| **Install** | Release binaries or installer from runmat.org |
| **Links** | [repository](https://github.com/runmat-org/runmat) · [documentation](https://runmat.org/) · [benchmark](https://runmat.org/blog/introducing-runmat) |

## Verdict

The 150-180x launch figures time whole processes: the runner wraps each 'octave --no-gui --eval run(script)' and each RunMat invocation in the shell's time, so every Octave number includes its roughly 0.9 s startup. All four Octave results, including the 'startup' script, fall between 0.82 and 0.92 s while RunMat's are all about 5 ms, so the table measures process startup, not matrix operations, math functions or loops; the per-operation tic/toc timings the scripts print were never parsed. Octave's stderr was discarded, so a failed run would not show.

**Why tier C:** First-party; the scripts, runner and raw YAML are in the repository with the machine and Octave version, but the method cannot separate startup from the workloads.

## Skip it when

- You want to know whether RunMat computes faster than Octave: compare the in-script tic/toc timings, which the launch table ignored
- You need an OSI open-source license: 0.7.0 and later are under the Business Source License

## How it is fast

A small native binary starts in milliseconds and runs scripts in a bytecode interpreter with a Cranelift JIT for hot code; GNU Octave loads a large runtime at every launch.

## What it costs

- Business Source License from 0.7.0

## Problems with the evidence

- Startup dominates every Octave timing
- Octave stderr discarded during timing
- Microsecond workloads (up to 500x500 matrices) next to a 0.9 s startup

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> In our launch benchmarks on an Apple M2 Max, RunMat was 150–180x faster than GNU Octave across startup, matrix operations, mathematical functions, and control flow.
>
> — [runmat.org/blog/introducing-runmat](https://runmat.org/blog/introducing-runmat)

> Startup Time 0.9147 0.0050 0.0053 172x–183x faster
>
> — [runmat.org/blog/introducing-runmat](https://runmat.org/blog/introducing-runmat)

> Matrix Operations 0.8220 0.0050 0.0050 164x faster
>
> — [runmat.org/blog/introducing-runmat](https://runmat.org/blog/introducing-runmat)

> Mathematical Functions 0.8677 0.0057 0.0053 153x–163x faster
>
> — [runmat.org/blog/introducing-runmat](https://runmat.org/blog/introducing-runmat)

> Control Flow 0.8757 0.0057 0.0057 155x faster
>
> — [runmat.org/blog/introducing-runmat](https://runmat.org/blog/introducing-runmat)

> - **Matrix Operations** (`matrix_operations.m`): add, matmul, transpose, scalar-mul over sizes `[100, 300, 500]`.
>
> — [github.com/runmat-org/runmat/blob/d776132f5d68f76c52d2b15b32f6f4e44…](https://github.com/runmat-org/runmat/blob/d776132f5d68f76c52d2b15b32f6f4e4427164c2/benchmarks/README.md)

> Per-size timings are printed by the scripts via `fprintf`, while the runner measures total wall-clock time per script (warmup + repeated runs) for the YAML.
>
> — [github.com/runmat-org/runmat/blob/d776132f5d68f76c52d2b15b32f6f4e44…](https://github.com/runmat-org/runmat/blob/d776132f5d68f76c52d2b15b32f6f4e4427164c2/benchmarks/README.md)

> time_output=$( { time octave --no-gui --eval "run('$script')" 2>/dev/null ; } 2>&1 )
>
> — [github.com/runmat-org/runmat/blob/d776132f5d68f76c52d2b15b32f6f4e44…](https://github.com/runmat-org/runmat/blob/d776132f5d68f76c52d2b15b32f6f4e4427164c2/benchmarks/run_benchmarks.sh)

> version: "9.4.0"
>
> — [github.com/runmat-org/runmat/blob/d776132f5d68f76c52d2b15b32f6f4e44…](https://github.com/runmat-org/runmat/blob/d776132f5d68f76c52d2b15b32f6f4e4427164c2/benchmarks/results/benchmark_20250807_221200.yaml)

> model: "Apple M2 Max"
>
> — [github.com/runmat-org/runmat/blob/d776132f5d68f76c52d2b15b32f6f4e44…](https://github.com/runmat-org/runmat/blob/d776132f5d68f76c52d2b15b32f6f4e4427164c2/benchmarks/results/benchmark_20250807_221200.yaml)

> Business Source License 1.1
>
> — [github.com/runmat-org/runmat/blob/28f52e4a39e4b375e0dd6ea888d4a5068…](https://github.com/runmat-org/runmat/blob/28f52e4a39e4b375e0dd6ea888d4a5068dfe26c2/LICENSE.md)

</details>
