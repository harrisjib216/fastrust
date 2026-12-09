# wrc (weighted reference counting pointer, against Arc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Garbage collection and shared ownership](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · No open-source license · `Rust` · `LicenseRef-HL3-FULL` · 🟢 active

> A thread-safe weighted reference-counting pointer that cloned and dropped about 1.3x faster than Arc in its 2026 single-threaded Criterion run.

| | |
|---|---|
| **Beats** | std::sync::Arc |
| **Claimed result** | Criterion, allocate a String into the pointer then clone and drop it 32 times: Arc 394.70 ns, Wrc 305.44 ns, Rc 50.917 ns; Wrc about 1.29x faster than Arc (derived from page data) |
| **Workload** | One iteration allocates an owned String inside the smart pointer, then clones and drops the pointer 32 times on one thread |
| **Metric** | time per iteration (Criterion mean) |
| **OS** | Linux |
| **Measured** | 2026-01-22 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any target with std and atomics |
| **Install** | cargo add wrc (subject to the Hippocratic License 3.0 terms) |
| **Links** | [repository](https://harton.dev/james/wrc) · [documentation](https://docs.rs/wrc) · [benchmark](https://static.crates.io/readmes/wrc/wrc-2.1.0.html) |

## Verdict

The README's 2026 Criterion run shows a Wrc clone-and-drop loop taking 305 ns against 395 ns for Arc, about 1.3x faster, which fits a design that turns most clones into a write to the pointer's own weight rather than the shared count. The gain is modest, measured on one thread only, and Rc is still far cheaper when you don't need Send.

**Why tier C:** First-party Criterion results with the benchmarks in the repository, but only 'Linux' as the platform: no CPU or compiler version.

## Use it when

- You clone shared pointers far more often than you drop them, especially across threads where the shared counter's cache line is contended
- The Hippocratic License terms work for your use

## Skip it when

- Your data never crosses threads: Rc was about 6x faster than Wrc in the same run
- You need an OSI-approved license; wrc is under HL3-FULL
- Pointer size matters: each Wrc holds its weight next to the pointer

## How it is fast

Each Wrc carries its own weight. Cloning halves that local weight and gives the other half to the new pointer, so the shared total is touched only when a pointer's weight runs out (it starts at 65,536) or when a pointer is dropped. Arc does an atomic read-modify-write on the shared count for every clone and every drop.

## What it costs

- Two words per pointer (weight plus pointer) instead of one
- Licensed under the Hippocratic License 3.0, which restricts some uses

## Problems with the evidence

- Single-threaded microbenchmark; the contended case that motivates weighted counting isn't measured
- No CPU or compiler version
- The README calls the results examples that will vary by machine

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Each benchmark allocates an owned string and places it within the smart pointer before cloning and dropping the pointer 32 times.
>
> — [static.crates.io/readmes/wrc/wrc-2.1.0.html](https://static.crates.io/readmes/wrc/wrc-2.1.0.html)

> Example results (2026, Linux):
>
> — [static.crates.io/readmes/wrc/wrc-2.1.0.html](https://static.crates.io/readmes/wrc/wrc-2.1.0.html)

> arc 32                  time:   [393.03 ns 394.70 ns 396.35 ns] rc 32                   time:   [50.165 ns 50.917 ns 51.705 ns] wrc 32                  time:   [302.98 ns 305.44 ns 308.14 ns]
>
> — [static.crates.io/readmes/wrc/wrc-2.1.0.html](https://static.crates.io/readmes/wrc/wrc-2.1.0.html)

> Wrc is faster than Arc because weight-splitting avoids atomic operations on most clones. Results will vary by machine and workload.
>
> — [static.crates.io/readmes/wrc/wrc-2.1.0.html](https://static.crates.io/readmes/wrc/wrc-2.1.0.html)

> By using weights instead of direct reference counting WRC requires roughly half as many synchronisation operations and writes to the heap.
>
> — [static.crates.io/readmes/wrc/wrc-2.1.0.html](https://static.crates.io/readmes/wrc/wrc-2.1.0.html)

</details>
