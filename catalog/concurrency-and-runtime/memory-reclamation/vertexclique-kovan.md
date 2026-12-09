# kovan (wait-free memory reclamation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory reclamation for lock-free structures](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Wait-free safe memory reclamation for lock-free structures; pins 4.9x faster than crossbeam-epoch, but whole-structure workloads gain 1.07x to 1.5x.

| | |
|---|---|
| **Beats** | crossbeam-epoch 0.9.18 (seize 0.5.1 and haphazard 0.1.8 also measured) |
| **Claimed result** | pin + drop: kovan 2.79 ns vs crossbeam-epoch 13.66 ns (seize 9.70 ns, haphazard 18.09 ns). Treiber stack, 5k push+pop per thread: 1 thread 541 us vs 580 us, 4 threads 3.00 ms vs 3.74 ms, 8 threads 9.15 ms vs 11.62 ms. Read-heavy (95% load, 5% swap, 10k ops per thread): 2 threads 300 us vs 438 us, 8 threads 664 us vs 998 us. kovan is 4.9x faster than crossbeam-epoch on pin overhead and 1.07x to 1.5x faster on the two structure workloads (derived from page data). |
| **Workload** | Criterion comparison bench: guard pin and drop, a Treiber stack doing 5k push and pop per thread, and a read-heavy loop of 95% loads and 5% pointer swaps with retirement, at 1 to 8 threads |
| **Metric** | time per pin, and total time (with Mops/s) per workload |
| **Hardware** | Intel Xeon W-2295 (18-core Skylake) |
| **Toolchain** | stable Rust (version not stated) |
| **Last commit** | 2026-11-11 |
| **Platforms** | Linux, macOS and Windows; wait-free with native 128-bit atomics (x86-64 with +cmpxchg16b, aarch64, s390x, riscv64gc), spinlock fallback through portable-atomic elsewhere |
| **Install** | cargo add kovan |
| **Links** | [repository](https://github.com/vertexclique/kovan) · [documentation](https://docs.rs/kovan) · [benchmark](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md) |

## Verdict

The README's Xeon run shows kovan's pin-and-drop at 2.79 ns against crossbeam-epoch's 13.66 ns, but on whole data-structure workloads the lead shrinks to 1.07x to 1.5x (a Treiber stack and a 95%-read swap loop) (derived from page data). The cross-library benchmark that produced these numbers is commented out in the repository along with its competitor dependencies, so the published figures cannot be rerun against the current code as checked in.

**Why tier C:** First-party Criterion comparison with the CPU and competitor versions stated, but the rustc version is only "Stable Rust", there is no date, and the comparison code is disabled in the current tree.

## Use it when

- You are building lock-free or wait-free structures and need bounded memory and latency even when a thread stalls inside a critical section
- Read-mostly structures where pin and load overhead dominates

## Skip it when

- The target lacks native 128-bit atomics: kovan falls back to spinlocks and loses its wait-free guarantee
- You use crossbeam's ready-made structures already; the measured end-to-end gains are modest

## How it is fast

Reading a protected pointer costs one atomic load and one comparison, and pin, retire and guard drop each finish in a bounded number of the thread's own steps using 128-bit atomics, so no thread waits for a global epoch to advance. A thread's reservation ends when its outermost guard drops, which keeps memory bounded where epoch schemes let garbage pile up behind a stalled thread.

## What it costs

- Structures must embed a RetiredNode header and use kovan's pin, load and retire API
- On x86-64 it needs cmpxchg16b enabled at compile time for the wait-free path

## Problems with the evidence

- The comparison benchmark and its crossbeam-epoch, seize and haphazard dependencies are commented out in the repository, so the README numbers come from an earlier tree
- The author's own benchmarks on one Xeon, with no rustc version or date

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Comparison against the major memory reclamation approaches: epoch-based (crossbeam-epoch 0.9.18), hyaline-based (seize 0.5.1), and hazard pointers (haphazard 0.1.8). * Stable Rust * Intel Xeon W-2295 (18x Sky Lake)
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md)

> | pin + drop | **2.79 ns** | 13.66 ns | 9.70 ns | 18.09 ns |
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md)

> ### Treiber Stack (push+pop, 5k ops/thread)
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md)

> | 1 | **541 us** (18.50 Mops/s) | 580 us (17.24 Mops/s) |
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md)

> | 4 | **3.00 ms** (13.33 Mops/s) | 3.74 ms (10.69 Mops/s) |
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md)

> | 8 | **9.15 ms** (8.74 Mops/s) | 11.62 ms (6.89 Mops/s) |
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md)

> ### Read-Heavy (95% load, 5% swap, 10k ops/thread)
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md)

> | 2 | **300 us** (66.65 Mops/s) | 438 us (45.67 Mops/s) |
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md)

> | 8 | **664 us** (120.33 Mops/s) | 998 us (80.16 Mops/s) |
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md)

> - **Near-zero read overhead**: One atomic load & one comparison
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/README.md)

> # Other memory-reclamation crates, used only by the comparison benchmark # (`benches/comparison.rs`). Commented out together with that benchmark's # "other"-library code; uncomment both to re-enable the cross-library comparison. # crossbeam-epoch = "0.9.18"
>
> — [github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c15838…](https://github.com/vertexclique/kovan/blob/7355dc8427b1f02da3ef8b6c24c1583873037506/kovan/Cargo.toml)

</details>
