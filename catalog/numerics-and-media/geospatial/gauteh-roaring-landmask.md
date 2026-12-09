# roaring-landmask (land/ocean lookup)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with Python bindings via PyO3)` · `MIT` · 🟢 active

> Land-or-ocean lookup for lat/lon points from a roaring-bitmap mask; about as fast as opendrift-landmask-data per core and 3x faster in parallel, with far less memory and disk.

| | |
|---|---|
| **Beats** | opendrift-landmask-data (pure Python, memory-mapped 3.7 GB raster mask plus shapely polygons) |
| **Claimed result** | Global half-degree lat/lon grid through Python: parallel 36,167.6438 µs mean, sequential 130,863.7110 µs mean, vs opendrift-landmask-data about 120 ms (sequential about 1.09x slower, parallel about 3.3x faster, derived from page data). Single point (Rust): 24 ns in the ocean, 3,795 ns on land. |
| **Workload** | contains_many over a 0.5-degree global lat/lon grid (720 x 360 points) from Python; Rust microbenchmarks for one ocean and one land point |
| **Metric** | time per batch (pytest-benchmark mean), ns per lookup |
| **Measured** | 2021-09 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target; Python wheels on PyPI |
| **Install** | pip install roaring-landmask, or cargo add roaring-landmask |
| **Links** | [repository](https://github.com/gauteh/roaring-landmask) · [documentation](https://docs.rs/roaring-landmask) · [benchmark](https://github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef1bf1e1db397f2/README.md) |

## Verdict

The README is candid: checking every point of a global 0.5-degree grid (259,200 points) sequentially took 130.9 ms against about 120 ms for opendrift-landmask-data, so the single-threaded path is slightly slower; only the parallel version (36.2 ms) is faster, by about 3.3x, because it uses every core. The real win is footprint: a compressed roaring-bitmap mask instead of a 3.7 GB memory-mapped file. The numbers date from September 2021 and an unstated machine.

**Why tier C:** First-party pytest-benchmark and cargo bench output with the test code in the repository; hardware and versions not stated, and the baseline figure is a rounded number in prose.

## Use it when

- Particle-tracking or ocean-model code that must classify many points without a multi-gigabyte mask on disk or in memory

## Skip it when

- Single-threaded batch classification where opendrift-landmask-data is already installed and memory is not a concern

## How it is fast

A rasterized GSHHG/OSM mask stored as compressed Roaring bitmaps answers most points with one bitmap probe (24 ns in the ocean); positives near the coast are confirmed against the vector shoreline, and batch queries can be split across threads.

## What it costs

- Points on land cost about 160x more than ocean points because of the polygon check

## Problems with the evidence

- Sequential path is slightly slower than the baseline by the README's own numbers
- Baseline time is quoted as 'about 120 ms' without its run details
- 2021 numbers on an unstated machine; the crate has since added an OSM-based provider

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> An alternative is the [opendrift-landmask-data](https://github.com/OpenDrift/opendrift-landmask-data), which is slightly faster, is pure Python, but requires more memory and disk space (memory-mapped 3.7Gb).
>
> — [github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef…](https://github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef1bf1e1db397f2/README.md)

> test tests::test_contains_in_ocean         ... bench:          24 ns/iter (+/- 0) test tests::test_contains_on_land          ... bench:       3,795 ns/iter (+/- 214)
>
> — [github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef…](https://github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef1bf1e1db397f2/README.md)

> test_landmask_many_par          34,335.6220 (>1000.0)   39,922.9660 (>1000.0)   36,167.6438 (>1000.0)
>
> — [github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef…](https://github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef1bf1e1db397f2/README.md)

> test_landmask_many             130,760.1480 (>1000.0)  131,155.3400 (>1000.0)  130,863.7110 (>1000.0)
>
> — [github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef…](https://github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef1bf1e1db397f2/README.md)

> The parallel version is significantly faster, while the sequential version is slightly slower than the equivalent benchmark in `opendrift-landmask-data`, which uses about `120 ms`.
>
> — [github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef…](https://github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef1bf1e1db397f2/README.md)

> x = np.arange(-180, 180, .5) y = np.arange(-90, 90, .5)
>
> — [github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef…](https://github.com/gauteh/roaring-landmask/blob/c9dcfc36380703c79072e9368ef1bf1e1db397f2/tests/test_roaring.py)

</details>
