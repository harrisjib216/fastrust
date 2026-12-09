# ripuniq (order-preserving line de-duplicator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Single-pass uniq that needs no sorted input and keeps first-seen order; claims 5x to 15x over sort -u, but publishes no measurements.

| | |
|---|---|
| **Beats** | sort -u (GNU coreutils) |
| **Claimed result** | "up to 15x faster than sort -u" (README); "5x faster than sort -u" (forum announcement). No measurements published. |
| **Workload** | Not stated |
| **Metric** | not stated |
| **Last commit** | 2025-06-19 |
| **Platforms** | Any platform Rust supports; static x86_64 Linux binaries |
| **Install** | cargo install ripuniq |
| **Links** | [repository](https://codeberg.org/binarycat/ripuniq) · [documentation](https://crates.io/crates/ripuniq) · [benchmark](https://codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703cd7ece3437af27a/README.md) |

## Verdict

The README says "up to 15x faster than sort -u" and the 2024 announcement said 5x, but neither gives a measurement: no input, timings, machine or command line is published, and the repository has no benchmark. The design (one pass with a hash set, no sort) makes a large gap over sorting plausible for inputs that fit in memory, but the size of the gap is unverified.

**Why tier D:** Directional first-party claims only; two different figures (5x, up to 15x) and no published benchmark data.

## Use it when

- You need to drop duplicate lines while keeping the original order, in a pipeline
- The set of distinct lines fits in memory

## Skip it when

- You need sorted output anyway, or inputs larger than RAM, where sort -u spills to disk
- You need set operations across several files, which zet covers with published benchmarks

## How it is fast

Reads stdin once and keeps every distinct line in a hashbrown set with aHash, printing each line the first time it appears, so it avoids sort -u's O(n log n) sort and its temporary files.

## What it costs

- Reads stdin only; one option (-z)
- Output order differs from sort -u (input order, not sorted)

## Problems with the evidence

- No benchmark data published; the two quoted speedups disagree
- Memory grows with the number of distinct lines

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> `ripuniq` is heavily optimized, up to 15x faster than `sort -u`.
>
> — [codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703…](https://codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703cd7ece3437af27a/README.md)

> it does not require its input to be sorted (and unlike `sort -u`, the order of the input lines will actually be preserved).
>
> — [codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703…](https://codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703cd7ece3437af27a/README.md)

> use hashbrown::{HashMap, hash_map::EntryRef};
>
> — [codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703…](https://codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703cd7ece3437af27a/src/main.rs)

> use ahash::RandomState;
>
> — [codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703…](https://codeberg.org/binarycat/ripuniq/raw/commit/8921271581c6ed5fb3cd85703cd7ece3437af27a/src/main.rs)

> in the process somehow made it 5x faster than sort -u
>
> — [users.rust-lang.org/t/ripuniq-fast-async-uniq/112020](https://users.rust-lang.org/t/ripuniq-fast-async-uniq/112020)

</details>
