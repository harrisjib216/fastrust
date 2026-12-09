# simplify-polyline (Douglas-Peucker and radial-distance simplification)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Polygon clipping and triangulation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Rust port of simplify-js (radial distance plus Douglas-Peucker); 2.7x to 3.4x faster than the JavaScript original on the README's eight cases.

| | |
|---|---|
| **Beats** | simplify-js, the JavaScript library it ports (JavaScript engine and version not stated) |
| **Claimed result** | 1118 points, low quality, tolerance 1: 16.584 μs vs 52.907 μs; high quality, tolerance 1: 26.989 μs vs 85.653 μs; 73752 points, low quality, tolerance 1: 82.251 μs vs 273.075 μs; high quality, tolerance 1: 1933.700 μs vs 5376.344 μs; high quality, tolerance 5: 1458.900 μs vs 3921.569 μs. Across the eight rows that is 2.7x to 3.4x faster than simplify-js (derived from page data). |
| **Workload** | Simplifying two fixture polylines (1,118 and 73,752 points) with Douglas-Peucker, preceded by a radial-distance pass (low quality) or not (high quality), at tolerances 1 and 5 |
| **Metric** | time per simplification (μs) |
| **Hardware** | AMD Ryzen 7 5800X |
| **OS** | Pop!_OS 22.04 |
| **Toolchain** | cargo bench (rustc version not stated); JavaScript runtime not stated |
| **Measured** | 2022-10 |
| **Last commit** | 2023-10-15 |
| **Platforms** | Any Rust target; MSRV 1.60; generic over point dimension and number type |
| **Install** | cargo add simplify-polyline |
| **Links** | [repository](https://github.com/kade-robertson/simplify-polyline) · [documentation](https://docs.rs/simplify-polyline) · [benchmark](https://github.com/kade-robertson/simplify-polyline/blob/84bb612b6436278ca83d3cec792e364d8b4c99a7/README.md) |

## Verdict

The port ran 2.7x to 3.4x faster than simplify-js on all eight cases of the README's table, on 1,118-point and 73,752-point lines. It was not compared with geo's Simplify, the Rust default for this job.

**Why tier C:** First-party; CPU and OS stated and the Rust benchmark is in the repository, but the JavaScript side has no benchmark code, engine or version in the repository, and no rustc version is given.

## Use it when

- You are moving a simplify-js pipeline (map tiles, GPS traces) to Rust and want the same output
- You need polyline simplification on generic point types with few dependencies

## Skip it when

- You already use geo: its Simplify and SimplifyVw traits do the same job and were not benchmarked here
- You need topology-preserving simplification, which neither library provides

## How it is fast

The same algorithm as simplify-js compiled to native code over plain structs of numbers, without JavaScript's object property access, boxing of numbers or JIT warm-up.

## What it costs

- Not maintained since 2023
- Douglas-Peucker can produce self-intersections, as in simplify-js

## Problems with the evidence

- The baseline is the JavaScript original, not a Rust default; how simplify-js was timed (engine, warm-up) is not documented
- 2022 numbers on one machine; no rustc version

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-08</summary>

> Measurements taken with an AMD Ryzen 7 5800x, in Pop!\_OS 22.04.
>
> — [github.com/kade-robertson/simplify-polyline/blob/84bb612b6436278ca8…](https://github.com/kade-robertson/simplify-polyline/blob/84bb612b6436278ca83d3cec792e364d8b4c99a7/README.md)

> | 1118 Points, Low Quality, Tolerance 1   |         16.584 μs |   52.907 μs | | 1118 Points, High Quality, Tolerance 1  |         26.989 μs |   85.653 μs | | 1118 Points, Low Quality, Tolerance 5   |          3.987 μs |   12.840 μs | | 1118 Points, High Quality, Tolerance 5  |         19.497 μs |   57.901 μs | | 73752 Points, Low Quality, Tolerance 1  |         82.251 μs |  273.075 μs | | 73752 Po…
>
> — [github.com/kade-robertson/simplify-polyline/blob/84bb612b6436278ca8…](https://github.com/kade-robertson/simplify-polyline/blob/84bb612b6436278ca83d3cec792e364d8b4c99a7/README.md)

> A Rust port of the Javascript [simplify-js](https://github.com/mourner/simplify-js) library.
>
> — [github.com/kade-robertson/simplify-polyline/blob/84bb612b6436278ca8…](https://github.com/kade-robertson/simplify-polyline/blob/84bb612b6436278ca83d3cec792e364d8b4c99a7/README.md)

</details>
