# sgp4

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust SGP4 satellite propagator that ran the full Celestrak catalogue 7% faster than the C++ reference at equal accuracy (2020 benchmark).

| | |
|---|---|
| **Beats** | Vallado's C++ SGP4 reference implementation distributed by Celestrak (gcc 9.3.0, with and without -ffast-math) |
| **Claimed result** | Full Celestrak catalogue, 1-minute steps over 24 hours, one thread, median: Rust 8.43 s vs C++ reference 9.03 s (AFSPC mode) and 9.04 s (improved mode), listed as -7 %. C++ with fast-math: 7.76-7.77 s (-14 %), faster than Rust. Maximum position error matches C++ (1.05 km in improved mode against the AFSPC reference) |
| **Workload** | SGP4 propagation of every satellite in the Celestrak catalogue at one-minute steps over 24 hours, single-threaded |
| **Metric** | wall time (100 samples per implementation) |
| **Hardware** | Intel Core i7-8700 @ 3.20 GHz, DDR4-2667 |
| **OS** | Ubuntu 16.04 |
| **Toolchain** | Rust 1.44.1 and gcc 9.3.0 |
| **Measured** | 2020-07 |
| **Last commit** | 2026-02-23 |
| **Platforms** | portable; no_std without alloc for TLE parsing and propagation (libm through num-traits) |
| **Install** | cargo add sgp4 |
| **Links** | [repository](https://github.com/neuromorphicsystems/sgp4) · [documentation](https://docs.rs/sgp4) · [benchmark](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md) |

## Verdict

Propagating the whole Celestrak catalogue for a day, the Rust crate took 8.43 s against 9.03-9.04 s for the C++ reference, 7% less, with the same accuracy. The claim is modest and holds in its own benchmark, but it dates from 2020 (Rust 1.44.1), and the C++ built with -ffast-math was 8% faster than Rust.

**Why tier A:** Public benchmark repository (sgp4-benchmark), CPU, OS, rustc and gcc versions stated, 100 samples per implementation; first-party and from 2020.

## Use it when

- You propagate TLE/OMM orbits in Rust and want reference-level accuracy without binding the C++ code
- You need SGP4 on no_std targets

## Skip it when

- You can build the C++ reference with -ffast-math and only care about throughput: it was 8% faster than Rust in the same run

## How it is fast

A direct reimplementation of the SGP4 equations in which each variable holds one immutable expression; the authors attribute the remaining gap to C++ -ffast-math, which stable Rust cannot enable.

## What it costs

- No fast-math mode in Rust, so the floating-point shortcuts C++ can take are not available

## Problems with the evidence

- Measured in July 2020 with Rust 1.44.1, gcc 9.3.0 and Ubuntu 16.04; not re-run since
- First-party; the benchmark lives in a separate repository, not this crate's bench directory

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> The benchmark code is available at https://github.com/neuromorphicsystems/sgp4-benchmark. It compares two SGP4 implementations in different configurations:
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> -   **CPU** - Intel Core i7-8700 @ 3.20GHz
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> -   **RAM** - Kingston DDR4 @ 2.667 GHz
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> -   **OS** - Ubuntu 16.04
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> -   **Compilers** - Rust 1.44.1 and gcc 9.3.0
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> Speed measures the time it takes to propagate every satellite in the Celestrak catalogue (1 minute timestep over 24 hours) using a single thread. 100 values are sampled per implementation.
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> | `cpp-afspc`          | 8.95 s  | 9.02 s | 9.03 s | 9.06 s | 9.18 s  | (reference)         | | `cpp`                | 8.95 s  | 9.01 s | 9.04 s | 9.06 s | 9.25 s  | + 0 %               |
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> | `cpp-fastmath`       | 7.67 s  | 7.74 s | 7.77 s | 7.79 s | 7.90 s  | - 14 %              | | `cpp-afspc-fastmath` | 7.70 s  | 7.74 s | 7.76 s | 7.79 s | 7.86 s  | - 14 %              |
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> | `rust`               | 8.36 s  | 8.41 s | 8.43 s | 8.45 s | 8.53 s  | - 7 %               |
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> | `rust`               | 1.05 km                | 1.30 × 10⁻³ km.s⁻¹  |
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> Rust fast-math support is a work in progress (see https://github.com/rust-lang/rust/issues/21690). Similarly to C++, it should have a very small impact on accuracy while providing a substantial speed gain.
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

> This crate supports `no_std` environments. TLE parsing and SGP4 propagation do not require `alloc` either. We use [num-traits](https://docs.rs/num-traits/latest/num_traits/) with [libm](https://docs.rs/libm/latest/libm/) for floating point functions when `std` is not available.
>
> — [github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081…](https://github.com/neuromorphicsystems/sgp4/blob/66b63188adf59d3351abd3d081db4683270f2d54/README.md)

</details>
