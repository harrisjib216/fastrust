# geo (pure-Rust algorithms vs GEOS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust 2D geometry algorithms; 2.3x to 12x faster than GEOS on area and centroid in an independent 2022 test, but 11x slower on bounding rectangles once GEOS is built at -O3.

| | |
|---|---|
| **Beats** | GEOS 3.10.1 (C++) through the geos 8.0.3 Rust bindings |
| **Claimed result** | Mean ratio of geo's queries per second to geos's (standard deviation in brackets), GEOS built at -O2 / at -O3: Minimum Bounding Rectangle 1.45 (std 0.21) / 0.09 (std 0.004); Area 8.13 (std 0.10) / 2.27 (std 0.02); Centroid 47.61 (std 1.39) / 11.70 (std 0.27). At -O3, GEOS is about 11x faster on the bounding rectangle (derived from page data). |
| **Workload** | Minimum bounding rectangle, planar area and centroid of a geometry holding the polygons of all administrative districts of India, each operation repeated until a run takes at least a few milliseconds; geo and geos measured alternately in each iteration over 100 to 150 iterations, reporting the mean and deviation of the paired queries-per-second ratio. |
| **Metric** | queries per second ratio (geo / geos) |
| **Hardware** | Google Cloud e2-medium VM (shared, unknown physical CPU) |
| **OS** | GCP-optimized Debian with Linux 4.19 |
| **Toolchain** | rustc 1.56.1, cargo release profile; libgeos 3.10.1 with gcc 8.3.0 at CMake RelWithDebInfo (-O2), and again at -O3; geo 0.18.0, geos crate 8.0.3 |
| **Measured** | 2022-02-27 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Pure Rust, any target including WebAssembly; GEOS needs a C++ library built or installed |
| **Install** | cargo add geo |
| **Links** | [repository](https://github.com/georust/geo) · [documentation](https://docs.rs/geo) · [benchmark](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html) |

## Verdict

In an independent 2022 comparison of geo 0.18 with the geos crate on India's district polygons, geo did 1.45x, 8.13x and 47.61x as many bounding-rectangle, area and centroid queries per second, but GEOS had been built at -O2 by CMake's RelWithDebInfo. With GEOS at -O3 the ratios fell to 0.09x, 2.27x and 11.70x: GEOS was about 11x faster on bounding rectangles, while geo still led on area and centroid. Three simple operations on one dataset, measured on a cloud VM with geo 0.18 and GEOS 3.10.

**Why tier B:** Independent of both projects, with the harness and notebooks public and the rustc, gcc, crate versions, build types, VM type and OS stated; run on a shared cloud VM, mitigated by interleaving the two libraries and reporting paired ratios.

## Use it when

- Your geometries already live in geo-types and you run simple measures (area, centroid) over many polygons
- You want no C++ dependency, for WebAssembly or static builds

## Skip it when

- You need GEOS's breadth and robustness (buffers, overlay with snapping, validity repair) or exact parity with PostGIS and shapely results
- Your hot path is bounding rectangles and GEOS is built at -O3, where GEOS was faster
- You are choosing on these numbers alone: three simple operations do not predict overlay or predicate performance

## How it is fast

geo works directly on Vec-backed coordinate slices of its own types, so rustc inlines the iteration and vectorizes the shoelace and centroid sums. Through the geos crate, GEOS's bounding rectangle allocates a temporary polygon per input polygon and then frees it, its centroid walks the rings several times through non-inlined accessors, and a -O2 build leaves the arithmetic scalar. Building GEOS at -O3 recovers much of the gap and reverses it on bounding rectangles.

## What it costs

- geo covers fewer operations than GEOS and its results are not guaranteed to match GEOS bit for bit
- Floating-point only, with no fixed-precision model or snapping

## Problems with the evidence

- The author says it is not a broadly applicable comparison of geo and geos, only a root-cause exercise on three simple operations.
- The headline 47.61x and 8.13x compare against GEOS built at -O2 (CMake RelWithDebInfo); at -O3 they are 11.70x and 2.27x and the bounding rectangle reverses.
- Measured in February 2022 with geo 0.18 and GEOS 3.10.1; both have had many releases since, including changes to GEOS's coordinate storage, and nothing has been remeasured.
- The geos side includes the Rust binding layer, and GEOS's bounding-rectangle path through it allocates intermediate geometries.
- Run on a shared cloud VM; drift was handled by interleaving and pairing, not by controlling the machine.

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> On average, geo computes 1.4 times as many queries per second as geos (mean from 150 observations with standard deviation of 0.2).
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> Minimum Bounding Rectangle 1.45 (std 0.21) 0.09 (std 0.004)
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> Area 8.13 (std 0.10) 2.27 (std 0.02)
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> Centroid 47.61 (std 1.39) 11.70 (std 0.27)
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> In the case of minimum bounding rectangle, geos even performs better than geo.
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> My performance evaluation below is not a broadly applicable comparison of Rust and C++, or even geo and geos.
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> The geo crate used was version 0.18.0. The geos crate used was version 8.0.3 with libgeos version 3.10.1.
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> geo and geos were compiled with rustc 1.56.1 using cargo’s release profile. libgeos was compiled with gcc 8.3.0 using cmake’s RelWithDebInfo CMAKE_BUILD_TYPE.
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> The benchmarks were run on a Google Cloud Project e2-medium VM instance, often repeatedly over the course of many days.
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> I use as input a set of polygons that represent the boundaries of all the administrative districts of India
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> geos allocates polygons to represent the minimum bounding rectangle of each polygon in the input, uses those to compute the overall minimum bounding rectangle, and then destroys the intermediate polygons.
>
> — [callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html](https://callpraths.github.io/geoscience/2022/02/27/geo-geos-perf.html)

> Compiled from source at [git-tag:3.10.1](https://github.com/libgeos/geos/releases/tag/3.10.1)
>
> — [github.com/callpraths/explore-georust/blob/754cb965814b94a13be75aa8…](https://github.com/callpraths/explore-georust/blob/754cb965814b94a13be75aa8745c638effd5ac38/README.md)

</details>
