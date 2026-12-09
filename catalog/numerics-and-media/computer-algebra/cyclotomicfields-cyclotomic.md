# cyclotomic (exact cyclotomic field arithmetic)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer algebra](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `LGPL-3.0-only` · 🟢 active

> Rust cyclotomic field arithmetic; 4.2-6.4x faster than GAP on character-table tensor decompositions when its table preparation is left out of the timing.

| | |
|---|---|
| **Beats** | GAP's cyclotomic kernel through unmodified libgap |
| **Claimed result** | Tensor-product decomposition: A5 3.547 us (GAP) vs 0.844 us (4.20x); SL(2,5) 7.151 us vs 1.119 us (6.39x); PSL(2,11) 5.378 us vs 1.133 us (4.75x) |
| **Workload** | Decompose the tensor product of two non-rational irreducible characters of A5, SL(2,5) and PSL(2,11) into multiplicities, using GAP's character tables |
| **Metric** | Microseconds per operation (median of 15 calibrated samples) |
| **Hardware** | arm64 Mac (model not stated) |
| **OS** | macOS 26.3 (core sweep run on 26 April 2026) |
| **Toolchain** | cargo run --release (rustc version not stated) |
| **Measured** | 2026 |
| **Last commit** | 2026-08-19 |
| **Platforms** | Any Rust target with GMP (via rug) |
| **Install** | cargo add cyclotomic (crates.io has 0.2.0 from 2022; the README targets an unpublished 1.x) |
| **Links** | [repository](https://github.com/CyclotomicFields/cyclotomic) · [documentation](https://docs.rs/cyclotomic) · [benchmark](https://github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a7b7f2de25f733db44/README.md) |

## Verdict

The README's GAP comparison decomposes a tensor product of two irreducible characters. Rust takes 0.844, 1.119 and 1.133 us against GAP's 3.547, 7.151 and 5.378 us, 4.20x to 6.39x. The results are checked against GAP before timing. The timings are not like for like, though. The Rust column converts the imported tables and precomputes the weighted complex conjugates before timing starts, while the GAP call does its own scalar-product work, including the conjugates, on every call. The repository also measures an allocation-inclusive Rust mode, but those numbers are not published. The runs are microsecond-scale, use 15 samples and come from one Apple-silicon Mac.

**Why tier C:** Harness and libgap build instructions are in the repository and the OS is stated, but the CPU and rustc version are not, and the headline mode excludes setup on the Rust side only.

## Use it when

- Repeated character-table arithmetic in Rust where the tables can be prepared once
- Exact cyclotomic arithmetic outside a GAP session

## Skip it when

- One-off computations inside GAP, where conversion costs would dominate
- You need GAP's wider algebra system around the arithmetic

## How it is fast

Sparse cyclotomic numbers keep machine-size coefficients inline and promote to GMP rationals only on overflow, use a packed multiplication scratchpad, and precompute weighted conjugates of the character rows so each decomposition is just multiplications and accumulations.

## What it costs

- LGPL-3.0 license
- Depends on GMP through rug

## Problems with the evidence

- The headline Rust mode prepares tables and weighted conjugates before timing while the GAP call does that work on every call; the allocation-inclusive Rust mode is measured but not published
- Microsecond-scale results from 15 samples on one machine; CPU and rustc version not stated
- The crates.io release (0.2.0, 2022) is far behind the repository

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | A5 | 3.547 us | 0.844 us | 4.20x | 0.001 us | 0.062 us |
>
> — [github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a…](https://github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a7b7f2de25f733db44/README.md)

> | SL(2,5) | 7.151 us | 1.119 us | 6.39x | 0.001 us | 0.133 us |
>
> — [github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a…](https://github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a7b7f2de25f733db44/README.md)

> | PSL(2,11) | 5.378 us | 1.133 us | 4.75x | 0.001 us | 0.087 us |
>
> — [github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a…](https://github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a7b7f2de25f733db44/README.md)

> The “Rust arithmetic” column prepares imported tables and invariant weighted conjugates before timing; temporary arithmetic and result construction remain inside. The GAP timing uses its public libgap operation and native object representation.
>
> — [github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a…](https://github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a7b7f2de25f733db44/README.md)

> on arm64 macOS 26.3 on 26 April 2026.
>
> — [github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a…](https://github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a7b7f2de25f733db44/README.md)

> `allocation_inclusive_end_to_end`, where conversion, precomputation, scratch construction, arithmetic, and canonical integer output all occur inside each iteration.
>
> — [github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a…](https://github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a7b7f2de25f733db44/reference/gap-cyclotom/README.md)

> GAP record is labeled `native_representation`; its public libgap call includes GAP's own scalar-product work and result-list construction.
>
> — [github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a…](https://github.com/CyclotomicFields/cyclotomic/blob/b7ba5f2bf6668b0e5f2358a7b7f2de25f733db44/reference/gap-cyclotom/README.md)

</details>
