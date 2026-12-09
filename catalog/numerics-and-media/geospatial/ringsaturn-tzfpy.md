# tzfpy (coordinates to time zone, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3, tzf-rs) with a Python API` · `MIT` · 🟢 active

> Python binding to tzf-rs for longitude/latitude to time zone lookups; 2.5x faster median and 7.8x faster mean than timezonefinder on random cities, 10x near borders.

| | |
|---|---|
| **Beats** | timezonefinder 9.0.0 (TimezoneFinder(in_memory=True)), the common Python package for this lookup |
| **Claimed result** | pytest-benchmark per lookup, Python 3.14.0 on Apple M3 Max, tzfpy vs timezonefinder: random cities median 708.0016 vs 1,791.9956 ns (2.53), mean 913.7036 vs 7,158.5244 ns (7.83); random edge cities median 1,125.0013 vs 11,875.0031 ns, mean 1,283.9529 vs 16,081.5488 ns. tzfpy README: later calls take under 1 µs; median 0.6825 µs on M3 Max |
| **Workload** | Look up the IANA time zone for a random world city's longitude/latitude, and for a random point near a time-zone border, one call per benchmark iteration. |
| **Metric** | latency |
| **Hardware** | Apple M3 Max |
| **OS** | macOS (darwin/arm64) |
| **Toolchain** | CPython 3.14.0; tzfpy 2.1.2 (lite), timezonefinder 9.0.0 |
| **Measured** | 2026-09-11 |
| **Last commit** | 2026-12-07 |
| **Platforms** | CPython 3.11+ wheels for Linux, macOS and Windows |
| **Install** | pip install tzfpy |
| **Links** | [repository](https://github.com/ringsaturn/tzfpy) · [documentation](https://pypi.org/project/tzfpy/) · [benchmark](https://github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555049555c2ddbe5/README.md) |

## Verdict

In the author's cross-library benchmark, a tzfpy lookup for a random world city has a median of 708 ns against 1,792 ns for timezonefinder (2.53x), and near time-zone borders 1,125 ns against 11,875 ns (about 10.6x); mean latencies are 7.8x and 12.5x apart because timezonefinder has long tails. 'Probably the fastest Python package' holds against the one Python alternative measured. The lite data is simplified, which is part of the speed.

**Why tier A:** The benchmark harness is public in a separate repository, with the CPU, OS, Python version and pinned library versions stated; it is by tzfpy's author.

## Use it when

- You geocode many points to time zones in Python (log enrichment, scheduling, analytics)

## Skip it when

- Points within about 111 m of a zone border must be exact: the default lite data is simplified (full-precision wheels exist on tzfpy's own index only)
- You call it once: the finder is built on the first call (15 ms on the README's machine)

## How it is fast

The boundary polygons ship as an embedded binary dataset that tzf-rs pre-indexes (Y-stripes) so a lookup tests only a few candidate polygons in Rust; the whole query is one native call. timezonefinder checks shortcut cells and polygons with NumPy arrays and Python control flow.

## What it costs

- About 40 MB of memory after import and first query
- Simplified polygons in the default build

## Problems with the evidence

- The benchmark repository is maintained by tzfpy's author
- Timings include Python call overhead and random coordinate generation

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Benchmarks ran [`53547e6`][commit] locally on an Apple M3 Max (macOS, darwin/arm64);
>
> — [github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555…](https://github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555049555c2ddbe5/README.md)

> platform darwin -- Python 3.14.0, pytest-9.1.1, pluggy-1.5.0
>
> — [github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555…](https://github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555049555c2ddbe5/README.md)

> test_tzfpy_random_cities 374.9956 (1.0) 27,500.0057 (1.0) 913.7036 (1.0) 734.0160 (1.0) 708.0016 (1.0)
>
> — [github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555…](https://github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555049555c2ddbe5/README.md)

> test_tzfpy_random_edge_cities 457.9997 (1.22) 207,083.9982 (7.53) 1,283.9529 (1.41) 1,175.4593 (1.60) 1,125.0013 (1.59)
>
> — [github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555…](https://github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555049555c2ddbe5/README.md)

> test_timezonefinder_random_city 957.9962 (2.55) 10,931,041.0044 (397.49) 7,158.5244 (7.83) 76,258.0336 (103.89) 1,791.9956 (2.53)
>
> — [github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555…](https://github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555049555c2ddbe5/README.md)

> test_timezonefinder_random_edge_city 1,041.0004 (2.78) 780,792.0047 (28.39) 16,081.5488 (17.60) 13,241.5370 (18.04) 11,875.0031 (16.77)
>
> — [github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555…](https://github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555049555c2ddbe5/README.md)

> "timezonefinder==9.0.0",
>
> — [github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555…](https://github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555049555c2ddbe5/python/pyproject.toml)

> tf = TimezoneFinder(in_memory=True)
>
> — [github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555…](https://github.com/ringsaturn/tz-benchmark/blob/3df25c0aa0618844a11c3001555049555c2ddbe5/python/tz_test.py)

> machine used in [Performance](#performance); later calls take under 1 µs.
>
> — [github.com/ringsaturn/tzfpy/blob/a70288742fce2ecef00aea48c00a7f330f…](https://github.com/ringsaturn/tzfpy/blob/a70288742fce2ecef00aea48c00a7f330fa65759/README.md)

> | Default (pre-index + YStripes) | 0.6825 | 0.8990 | 1112.3 | ~40.4 MB |
>
> — [github.com/ringsaturn/tzfpy/blob/a70288742fce2ecef00aea48c00a7f330f…](https://github.com/ringsaturn/tzfpy/blob/a70288742fce2ecef00aea48c00a7f330fa65759/README.md)

</details>
