# datafox (embeddable Datalog engine in Rust, with npm and Bun bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (napi-rs bindings for Node.js and Bun)` · `MIT` · 🟢 active

> An embeddable Datalog engine that, on its own published suite, runs 1.6-12.9x faster than the fastest of Soufflé, Ascent, Crepe, datafrog and Nemo on one thread and 4.5-20x faster on 16-20 threads.

| | |
|---|---|
| **Beats** | Soufflé 2.5 (interpreted and compiled to C++, with OpenMP), and the Rust Datalog crates Ascent 0.8.1, Crepe and datafrog, plus Nemo 0.10.1 |
| **Claimed result** | README, largest sizes, ms (fastest other engine vs datafox 1 thread vs datafox 16/20 threads): TC 2,000-node chain 172.5 (Ascent) vs 27.1 (6.4×) vs 26.2 (6.6×); TC random graph 231.2 vs 17.9 (12.9×) vs 18.5; reachability 4M nodes 1,702.4 (datafrog) vs 1,046.2 (1.6×) vs 195.5 (8.7×); same generation 306.6 (compiled Soufflé, 20 threads) vs 112.4 (2.7×) vs 68.0 (4.5×); Andersen's points-to 1,322.7 (compiled Soufflé) vs 167.2 (7.9×) vs 87.5 (15.1×); out-degrees 3,134.4 (parallel Ascent) vs 523.5 vs 156.4 (20.0×); code symbols 3,794.6 vs 2,316.4 vs 355.1 (10.7×). Smallest code benchmark: 39.4 ms vs Ascent 36.2 (1.1× slower). |
| **Workload** | Eight Datalog programs (transitive closure, reachability, same generation, Andersen's points-to, unreachable nodes, out-degree aggregates, unused/cross-file code symbols) at several sizes up to millions of facts; one process per run from start to printed answer counts, including fact loading. |
| **Metric** | wall time per run, ms (median of 3) |
| **Hardware** | Mac Studio, Apple M1 Ultra (20 cores), 128 GB |
| **OS** | macOS 26.5 |
| **Toolchain** | rustc 1.95.0; Soufflé 2.5 with OpenMP, compiled C++ via Apple clang 21.0.0 at -O3 |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Rust crate; Node.js/Bun prebuilt for macOS, Linux and Windows; optional wgpu GPU backend |
| **Install** | cargo add datafox (Rust 1.88+); npm install @leostera/datafox |
| **Links** | [repository](https://github.com/leostera/datafox) · [benchmark](https://github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c30769ab/README.md) |

## Verdict

At the largest size of eight workloads on a 20-core M1 Ultra, single-threaded datafox beat the fastest other engine in every row (1.6x to 12.9x), and on 16 or 20 threads it was 4.5x to 20.0x faster; every point is checked against Soufflé's answers before it is timed. Times include process start and fact loading, and at the smallest sizes the lead can vanish: the smallest code benchmark is 1.1x slower than Ascent.

**Why tier A:** First-party, but the harness, workloads and per-engine results files (with rustc 1.95.0, Soufflé 2.5 with OpenMP, Apple clang 21 and nemo-cli 0.10.1 recorded) are public and the hardware is stated; the Mac was also running other work and medians are of only 3 runs.

## Use it when

- You want to embed Datalog-style program analysis or graph reachability queries in a Rust, Node or Bun program
- Inputs are large (millions of facts) and you can use many cores

## Skip it when

- Your programs are tiny: thread start-up and process costs dominate, and Ascent can be slightly faster
- You need Soufflé's full language and ecosystem rather than datafox's subset

## How it is fast

Reads and evaluates the program at run time (no per-program compile step like Ascent, Crepe or compiled Soufflé) with a parallel evaluator on a rayon pool, and can offload six of the eight workloads to the GPU through wgpu.

## What it costs

- Young project (0.9) with a smaller Datalog dialect than Soufflé
- GPU acceleration requires the optional gpu feature and a wgpu backend

## Problems with the evidence

- First-party benchmark on one Mac that was also running other work; median of only 3 runs
- Times include process start and fact loading, not evaluation alone
- Soufflé crashed on some benchmarks at 16 and 20 threads and Nemo timed out on Andersen's, so some rows compare against a weaker field

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Each time is the median of 3 runs on a Mac Studio (M1 Ultra, 20 cores) that was also running other work.
>
> — [github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c3…](https://github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c30769ab/README.md)

> | Transitive closure of a 2,000-node chain | 172.5, Ascent on 1 thread | 27.1, 6.4× faster | 26.2, 6.6× faster | | Transitive closure of a random graph, 2,000 nodes | 231.2, Ascent on 1 thread | 17.9, 12.9× faster | 18.5, 12.5× faster | | Reachability in a random graph, 4M nodes and 16M edges | 1,702.4, datafrog on 1 thread | 1,046.2, 1.6× faster | 195.5, 8.7× faster | | Same generation in a binar…
>
> — [github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c3…](https://github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c30769ab/README.md)

> The smallest code benchmark takes datafox 39.4 ms on one thread, 1.1× slower than Ascent's 36.2.
>
> — [github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c3…](https://github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c30769ab/README.md)

> On 16 and 20 threads, Soufflé couldn't run some of the benchmarks: it crashed. Nemo couldn't run Andersen's analysis within 5 minutes.
>
> — [github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c3…](https://github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c30769ab/README.md)

> 0.8.1, ascent_par!, built by rustc 1.95.0 (59807616e 2026-04-14)
>
> — [github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c3…](https://github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c30769ab/bench/results/xl-peers-mac_studio-16.json)

> 2.5, with OpenMP, Apple clang version 21.0.0 (clang-2100.1.1.101), with -Xpreprocessor -fopenmp -I/opt/homebrew/opt/libomp/include -L/opt/homebrew/opt/libomp/lib -lomp
>
> — [github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c3…](https://github.com/leostera/datafox/blob/9ba16318cb49d57c120233728559cd49c30769ab/bench/results/xl-peers-mac_studio-16.json)

</details>
