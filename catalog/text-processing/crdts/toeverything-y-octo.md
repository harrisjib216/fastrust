# y-octo (Yjs-compatible CRDT)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [CRDTs for collaborative text](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Thread-safe Rust CRDT binary-compatible with Yjs, up to 75x faster than yrs on trace replay and ahead of it on every measured workload.

| | |
|---|---|
| **Beats** | yrs v0.28.2 (the Rust port of Yjs) and automerge v0.12.0; loro, diamond-types and crdt(pion) also measured |
| **Claimed result** | y-octo v0.4.3 vs yrs v0.28.2 vs automerge v0.12.0: automerge - apply 32.33 ms vs 2438.34 ms vs 2087.10 ms; concurrent list inserts 4.30 ms vs 7.57 ms vs 113.36 ms; text - append 50k 1.61 ms vs 13.57 ms vs 144.56 ms; text - backspace 50k 3.22 ms vs 1774.49 ms vs 97.65 ms; text - tombstone 50k 23.26 ms vs 2120.27 ms vs 320.08 ms; diamond-types automerge - apply 9.57 ms |
| **Workload** | crdt-bench-native: replaying the Automerge editing trace, concurrent list inserts, random inserts, parallel replicas with sync, and four deterministic text-editing patterns |
| **Metric** | mean elapsed time (± standard error over 10 samples) |
| **Hardware** | Apple M5 Max |
| **OS** | macOS (arm64) |
| **Toolchain** | rustc 1.96.0; Criterion |
| **Last commit** | 2026-11-29 |
| **Platforms** | Any Rust target; WebAssembly crate; used from Node, Swift and Kotlin in production by its users |
| **Install** | cargo add y-octo |
| **Links** | [repository](https://github.com/toeverything/y-octo) · [documentation](https://docs.rs/y-octo) · [benchmark](https://github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f940203c5ca7c4/README.md) |

## Verdict

Against yrs, the other Yjs-compatible Rust library, y-octo is faster on every row of its table, by wide margins on the heavy ones: replaying the Automerge trace takes 32.33 ms vs 2438.34 ms, 50k tail backspaces 3.22 ms vs 1774.49 ms and the tombstone workload 23.26 ms vs 2120.27 ms; it also beats automerge throughout. It is not the fastest CRDT overall: diamond-types and crdt(pion) lead several rows.

**Why tier A:** First-party (the harness, crdt-bench-native, is from darkskygit, a listed y-octo author), but it is public and pinned to a revision, and the README states the CPU, OS, rustc version, sample count and statistics.

## Use it when

- Native or server code that must interoperate with Yjs documents
- Delete-heavy or long-trace collaborative text editing

## Skip it when

- You do not need Yjs compatibility: diamond-types and other CRDTs are faster on several workloads
- You need Yjs features still marked in development, such as shared types embedded in text

## How it is fast

A compact item store with Update V1 encoding and an implementation tuned for long editing traces (fast tail deletes and tombstone handling), where yrs degrades on delete-heavy workloads.

## Problems with the evidence

- y-octo and Pion use Update V1 while yrs uses Update V2, so encode/decode rows are not like for like
- Maintainer-authored harness
- No benchmark date; versions in the header date it to late November 2026 or later

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | Tasks | automerge v0.12.0 (2026-09-16) | loro v1.19.1 (2026-11-24) | diamond-types v1.0.0 (2022-08-25) | y-octo v0.4.3 | yrs v0.28.2 (2026-11-19) | crdt(pion) v0.2.1 (`4cd2899`) |
>
> — [github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f9402…](https://github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f940203c5ca7c4/README.md)

> | automerge - apply | 2087.10 ± 1.91 ms | 48.92 ± 0.21 ms | 9.57 ± 0.04 ms | 32.33 ± 0.02 ms | 2438.34 ± 24.32 ms | 36.77 ± 0.23 ms |
>
> — [github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f9402…](https://github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f940203c5ca7c4/README.md)

> | concurrent list inserts | 113.36 ± 0.27 ms | 75.79 ± 1.56 ms | 35.43 ± 0.38 ms | 4.30 ± 0.01 ms | 7.57 ± 0.03 ms | 4.92 ± 0.09 ms |
>
> — [github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f9402…](https://github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f940203c5ca7c4/README.md)

> | text - append 50k | 144.56 ± 0.23 ms | 6.16 ± 0.02 ms | 1.19 ± 0.01 ms | 1.61 ± 0.00 ms | 13.57 ± 0.07 ms | 2.16 ± 0.02 ms |
>
> — [github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f9402…](https://github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f940203c5ca7c4/README.md)

> | text - backspace 50k | 97.65 ± 0.18 ms | 1006.59 ± 6.24 ms | 2.86 ± 0.01 ms | 3.22 ± 0.01 ms | 1774.49 ± 5.07 ms | 3.93 ± 0.01 ms |
>
> — [github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f9402…](https://github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f940203c5ca7c4/README.md)

> | text - tombstone 50k | 320.08 ± 0.35 ms | 152.87 ± 0.87 ms | 3.33 ± 0.01 ms | 23.26 ± 0.06 ms | 2120.27 ± 30.28 ms | 22.76 ± 0.21 ms |
>
> — [github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f9402…](https://github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f940203c5ca7c4/README.md)

> Measured on Apple M5 Max (macOS arm64) with rustc 1.96.0
>
> — [github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f9402…](https://github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f940203c5ca7c4/README.md)

> Values show mean elapsed time ± standard error across 10 samples. The Rust adapters use Criterion. The Pion adapter uses a monotonic clock. y-octo and Pion use Update V1. Yrs uses Update V2.
>
> — [github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f9402…](https://github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f940203c5ca7c4/README.md)

> Y-Octo is a tiny, ultra-fast CRDT collaboration library built for all major platforms.
>
> — [github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f9402…](https://github.com/toeverything/y-octo/blob/847c017b0902d87ac4aef0abb9f940203c5ca7c4/README.md)

</details>
