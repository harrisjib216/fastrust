# ForkUnion (NUMA-aware fork-join pool, Rust API over a C++ core, against Rayon)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Data parallelism](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `C++ core with Rust bindings (also C, Zig and Mojo)` · `Apache-2.0` · 🟢 active

> Fork-join thread pool for OpenMP-style parallel-for loops whose Rust API dispatched about 12x faster than Rayon on 128-192-core servers, but only about 1.5x faster, or slower, on desktops.

| | |
|---|---|
| **Beats** | Rayon's parallel iterators (static and dynamic scheduling), with C++ OpenMP and Taskflow alongside |
| **Claimed result** | N-body, N=512, µs per iteration (static / dynamic), Rust ForkUnion vs Rayon: 128× Intel SPR 40 / 67 vs 483 / 739; 192× Graviton 5 42 / 137 vs 490 / 580; 18× M5 Pro 28 / 32 vs 222 / 339; 24× Intel RPL Windows 112 / 91 vs 151 / 151. Connected components, GTEPS: Graviton 258.7 / 87.3 vs 8.4 / 6.2; SPR 65.2 / 31.4 vs 8.5 / 6.5; M5 Pro 19.4 / 20.2 vs 23.8 / 14.6. README: ~3–6× faster than OpenMP, up to ~12–16× faster than Rayon and Taskflow |
| **Workload** | N-body with 512 bodies (equal-cost tasks, so time is dispatch latency) and connected components by label propagation on a ~27M-edge R-MAT graph (88 fork-join rounds per pass), on every logical core |
| **Metric** | µs per N-body iteration (lower is better) and billions of traversed edges per second (higher is better), one 30-second window per cell |
| **Hardware** | 18-core Apple M5 Pro (macOS); 24-thread Intel Raptor Lake (Windows); 128-thread Intel Sapphire Rapids (Linux); 192-core AWS Graviton 5 (Linux) |
| **OS** | macOS, Windows, Linux |
| **Toolchain** | -O3 and target-cpu=native on all sides, no LTO; compiler versions not stated |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, FreeBSD, Windows, macOS, Android, iOS and WebAssembly with threads; NUMA memory placement on Linux, FreeBSD and Windows |
| **Install** | cargo add forkunion (3.0.2 on crates.io; 4.0.0-rc.1 in the repository) |
| **Links** | [repository](https://github.com/ashvardanian/ForkUnion) · [documentation](https://docs.rs/forkunion) · [benchmark](https://github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec63fde7ad4eb7/README.md) |

## Verdict

In the README's N-body dispatch benchmark the Rust ForkUnion took 28-137 µs per iteration where Rayon took 151-739 µs: about 11x-12x faster with static scheduling on 128-thread Sapphire Rapids and 192-core Graviton, but only 1.35x-1.66x on a 24-thread Windows desktop (derived from page data). In the fork-join-heavy connected-components test it was 4.8x-30.8x ahead of Rayon on the two big servers, while Rayon's static schedule was faster on the 18-core M5 Pro and the 24-thread desktop. The many-core claim holds; on desktop-sized machines the gain is small or reversed.

**Why tier A:** First-party, but all benchmark sources are in the repository, inputs are bit-identical across languages, compiler flags are stated and equal (-O3, target-cpu=native, no LTO) and four named machines were measured; compiler versions are not given.

## Use it when

- Tight parallel-for loops that run many times per second on servers with dozens to hundreds of cores
- NUMA machines where pinning threads and allocating node-local memory matters

## Skip it when

- Desktop-sized machines, where Rayon was close or faster in these runs
- Recursive, nested or unbalanced task parallelism and parallel-iterator adaptors, which Rayon handles and a fork-join pool does not
- You want a pure-Rust dependency without a C++ 23 build

## How it is fast

Workers claim work from private fetch_add cursors, so a dispatch makes no heap allocations, system calls or CAS loops and avoids false sharing; idle workers park on hardware address monitors (UMONITOR/UMWAIT, WFE) instead of futexes; threads and memory can be pinned per NUMA node. Rayon distributes and steals jobs through CAS-based Chase-Lev deques.

## What it costs

- Builds a C++ 23 core through CMake from build.rs
- A lower-level API (indexed loops over a fixed pool) than Rayon's iterators

## Problems with the evidence

- First-party benchmarks, one 30-second window per cell, no compiler versions
- The 16x end of the headline is against Taskflow; against Rayon the N-body maximum is about 12x (derived from page data)
- The README's numbers are for the 4.0 release candidate, whose core is C++; crates.io has 3.0.2

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> ForkUnion is often __~3–6× faster than OpenMP__ and up to __~12–16× faster than Rayon and Taskflow__ on many-core servers
>
> — [github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec…](https://github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec63fde7ad4eb7/README.md)

> | 18× Apple M5 Pro, macOS    |      32 / 37 |  __28 / 32__ | 115 / 137 | 222 / 339 |     83 / 94 | | 24× Intel RPL, Windows     |    148 / 143 | __112 / 91__ | 360 / 627 | 151 / 151 |  812 / 1026 | | 128× Intel SPR, Linux      |      54 / 86 |  __40 / 67__ | 115 / 226 | 483 / 739 |   666 / 694 | | 192× AWS Graviton 5, Linux | 47 / __136__ | __42__ / 137 | 266 / 216 | 490 / 580 |   602 / 639 |
>
> — [github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec…](https://github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec63fde7ad4eb7/README.md)

> | 18× Apple M5 Pro, macOS    | __29.2 / 23.5__ |      19.4 / 20.2 |    23.0 / 18.3 | 23.8 / 14.6 |  21.4 / 1.3 | | 24× Intel RPL, Windows     |  10.0 / __7.2__ |        5.2 / 5.5 | __11.4__ / 0.1 |   9.4 / 5.2 |   6.6 / 0.7 | | 128× Intel SPR, Linux      |     46.5 / 20.9 |  __65.2 / 31.4__ |     28.2 / 0.4 |   8.5 / 6.5 |  25.1 / 0.5 | | 192× AWS Graviton 5, Linux |    192.6 / 77.6 | __258.7 / 87…
>
> — [github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec…](https://github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec63fde7ad4eb7/README.md)

> Microseconds per iteration — µs ↓, lower is better — at `N=512` bodies on every logical core, as `static / dynamic`, one fixed 30-second window per cell.
>
> — [github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec…](https://github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec63fde7ad4eb7/README.md)

> Parity, deliberately enforced: identical `-O3` + `target-cpu=native` on all sides, no LTO anywhere, unchecked hot loops in Rust, identical kernels, a 1-second warm-up, and the same one-vertex dynamic grain in every runtime.
>
> — [github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec…](https://github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec63fde7ad4eb7/README.md)

> The core is a C++ 23 library; the C 99, Rust, Zig, and Mojo APIs bind it
>
> — [github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec…](https://github.com/ashvardanian/ForkUnion/blob/77e367475a12d8895ffcbd73e2ec63fde7ad4eb7/README.md)

</details>
