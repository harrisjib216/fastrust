# latred (parallel LLL lattice basis reduction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer algebra](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Multithreaded LLL reduction in Rust: seconds where fplll takes hours, and 3x to 40x faster than BLASter.

| | |
|---|---|
| **Beats** | fplll 5.5.0 (the standard LLL library); also BLASter and flatter, the recent fast reducers |
| **Claimed result** | Mean time per basis, q-ary bases, 8 threads (fplll on one thread): dimension 128 0.053 s vs fplll 0.810 s (15.2×); 256 0.466 s vs 420 s (900×); 512 2.12 s vs 4.7 h (7896×); 1024 4.10 s vs BLASter 62.1 s (15.1×), flatter 968 s (236×), fplll 30.4 h (26701×). One thread, dimension 1024: 11.5 s vs BLASter 133 s and fplll 30.4 hours, about 9,500× longer |
| **Workload** | LLL-reduce the q-ary lattice bases of sets S2/S2X from Ducas, Pulles and Stevens (BLASter, 2025), 10 bases per dimension from 128 to 2048, whole program run including I/O. |
| **Metric** | mean wall time per basis |
| **Hardware** | Shared VM with 128 cores of AMD EPYC (Milan), runs pinned to one 16-core NUMA node |
| **Measured** | 2026 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Linux, macOS, Windows (Rust 1.88+) |
| **Install** | cargo add latred, or cargo install latred-cli |
| **Links** | [repository](https://github.com/etairi/latred) · [documentation](https://docs.rs/latred) · [benchmark](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/docs/performance.md) |

## Verdict

On the q-ary bases of the BLASter paper, latred with 8 threads reduced dimension 1024 in 4.10 s against 30.4 hours for single-threaded fplll; even on one thread it took 11.5 s, about 9,500x less. It is also 3.1x to 40x faster than BLASter, whose algorithm it builds on, and 33x to 236x faster than flatter. The fplll gap is mostly algorithmic (segmented, Seysen-reduced LLL in double precision versus fplll's provable floating-point LLL), and latred returns an error on lattices that double precision cannot handle.

**Why tier C:** First-party; the benchmark harness that builds every competitor at pinned versions is public and the machine is described, but no rustc version is stated and the 128-core server was shared and loaded.

## Use it when

- Reducing large q-ary or NTRU-like lattices (dimension 256 and up) in cryptanalysis or lattice-crypto research
- You want a reduced basis plus its unimodular transform and an independent verifier

## Skip it when

- Bases whose reduction needs entries beyond 256 bits, or that double precision cannot handle: latred returns an error
- You need fplll's provable guarantees or its BKZ and enumeration routines

## How it is fast

Segmented LLL with parallel reduction of disjoint segments, Seysen size reduction and dense linear algebra for the global steps (the BLASter design), in exact 64/128/256-bit integers with double-precision Gram-Schmidt, falling back to wider arithmetic only when needed.

## What it costs

- The final LLL check rests on a rounding-error estimate rather than a proof

## Problems with the evidence

- fplll runs on one thread against latred's eight; the one-thread comparison is still about 9,500x at dimension 1024
- Times from latred 0.2.0; a later rounding check makes 0.2.1+ 4-6% slower at dimensions 512 and 1024
- First-party numbers on a shared, loaded server

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> latred. fplll runs on one thread, as it is single-threaded.
>
> — [github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1…](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/README.md)

> | 128 | 0.053 s | 0.635 s (11.9×) | 1.76 s (33.1×) | 0.810 s (15.2×) |
>
> — [github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1…](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/README.md)

> | 256 | 0.466 s | 1.46 s (3.1×) | 23.9 s (51.2×) | 420 s (900×) |
>
> — [github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1…](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/README.md)

> | 512 | 2.12 s | 11.5 s (5.4×) | 168 s (79.4×) | 4.7 h (7896×) |
>
> — [github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1…](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/README.md)

> | 1024 | 4.10 s | 62.1 s (15.1×) | 968 s (236×) | 30.4 h (26701×) |
>
> — [github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1…](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/README.md)

> | 2048 | 8.67 s | 348 s (40.1×) | not comparable | not finished |
>
> — [github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1…](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/README.md)

> On one thread, latred reduces the dimension-1024 bases in 11.5 s, against 133 s for BLASter and 30.4 hours for fplll, about 9,500× longer.
>
> — [github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1…](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/README.md)

> The times were measured on one shared 128-core AMD EPYC server. Since 0.2.1 a check of rounding errors at the end makes latred slower on some bases, at dimensions 512 and 1024 by 6% and 4% in this comparison
>
> — [github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1…](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/README.md)

> A virtual machine with 128 cores of an AMD EPYC (Milan) processor, shared with other users' jobs: the load average was between 81 and 85 when the runs started.
>
> — [github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1…](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/docs/performance.md)

> fplll 5.5.0 with its defaults, on one thread.
>
> — [github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1…](https://github.com/etairi/latred/blob/07c64e89106ca073a8a7cca18e72ea8307bc1112/docs/performance.md)

</details>
