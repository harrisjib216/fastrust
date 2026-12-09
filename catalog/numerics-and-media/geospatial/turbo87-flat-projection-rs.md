# flat_projection (flat-surface geodesic distance approximation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Projects WGS84 points onto a local flat plane (cheap-ruler style) so distances are a multiply and a sqrt; its 40x-over-haversine benchmark looks constant-folded, an earlier run showed about 3x.

| | |
|---|---|
| **Beats** | The haversine great-circle distance formula (hand-written in the benchmark, as in geo's Haversine); Vincenty's ellipsoidal formula is also shown |
| **Claimed result** | Current README: distance/flat 323.82 ps, haversine 12.831 ns, vincenty 348.00 ns per call, 'about 40x faster than the Haversine formula'. Previous README: flat 22.955 ns, haversine 64.046 ns, vincenty 363.16 ns, 'about 3x faster'. Ratios: 2.8x vs haversine and 16x vs Vincenty in the earlier run, 40x and 1075x in the current one (derived from page data) |
| **Workload** | One distance between two fixed points about 76 km apart (Aachen and Meiersberg, Germany); the flat path builds a FlatProjection at the midpoint latitude on every call, projects both points and takes the Euclidean distance |
| **Metric** | time per distance call |
| **Toolchain** | cargo bench with Criterion 0.3 (rustc version not stated); the repository pins Rust 1.65.0 as its MSRV |
| **Measured** | 2019-09-22 |
| **Last commit** | 2024-05-04 |
| **Platforms** | Any Rust target (generic over num-traits Float) |
| **Install** | cargo add flat_projection |
| **Links** | [repository](https://github.com/Turbo87/flat-projection-rs) · [documentation](https://docs.rs/flat_projection/) · [benchmark](https://github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2f8f1323cc0c3b9ce/README.md) |

## Verdict

The README's 40x over haversine comes from a 2019 rerun in which the flat path took 323 ps per call, although each call builds a new FlatProjection (one cos and one sqrt) and then projects and measures two points; that is about one clock cycle, which points to the benchmark's constant inputs being folded at compile time rather than to real work. The same benchmark in the previous README measured 22.955 ns against 64.046 ns, about 2.8x (derived from page data), which the README then summarised as about 3x. The approach is genuinely cheaper than haversine for short distances, but 3x is the defensible figure.

**Why tier C:** First-party Criterion benchmark in the repository with no CPU, OS or rustc version stated; the headline 40x run shows signs of constant folding, and the earlier 3x run is the more credible one.

## Use it when

- Many distance or bearing computations among points within a few hundred km of a shared reference latitude, such as flight tracks or a city's points
- You can build the FlatProjection once and reuse it for every point, which is where the saving comes from

## Skip it when

- Distances beyond about 500 km or across a wide spread of latitudes, where the flat approximation's error grows
- You need geodesic accuracy (use Vincenty or Karney's algorithm, as in geographiclib or geo's Geodesic)

## How it is fast

A port of Mapbox's cheap-ruler: FlatProjection::new computes two scale factors (km per degree of longitude and latitude) from the WGS84 radii of curvature at one reference latitude, using one cos and one sqrt. Projected points are then plain x/y coordinates, so distance is dx*dx + dy*dy and a sqrt, and bearing is one atan2, against haversine's several sin/cos calls, an atan2 and two sqrts per pair.

## What it costs

- An approximation: accurate only near the reference latitude and for distances up to about 500 km, per the README

## Problems with the evidence

- The 2019 figure of 323 ps for a call that computes a cos and a sqrt is about one CPU cycle, which only constant folding of the fixed benchmark inputs explains; the haversine time also fell five-fold between the two runs, so machine and compiler changed too
- The benchmark rebuilds the projection on every call, so it measures neither the reuse case the crate is designed for nor a black-boxed input
- Haversine and Vincenty are hand-written in the benchmark file, not taken from a library such as geo

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> distance/flat           time:   [322.21 ps 323.82 ps 326.41 ps] distance/haversine      time:   [12.604 ns 12.831 ns 13.162 ns] distance/vincenty       time:   [346.79 ns 348.00 ns 349.61 ns]
>
> — [github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2…](https://github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2f8f1323cc0c3b9ce/README.md)

> According to these results the flat surface approximation is about 40x faster than the [Haversine] formula.
>
> — [github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2…](https://github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2f8f1323cc0c3b9ce/README.md)

> distance/flat           time:   [22.727 ns 22.955 ns 23.196 ns] distance/haversine      time:   [63.349 ns 64.046 ns 64.787 ns] distance/vincenty       time:   [358.10 ns 363.16 ns 369.46 ns]
>
> — [github.com/Turbo87/flat-projection-rs/blob/91efb20b56ceb72846b85e49…](https://github.com/Turbo87/flat-projection-rs/blob/91efb20b56ceb72846b85e495bdf2f683cded75a/README.md)

> According to these results the flat surface approximation is about 3x faster than the [Haversine] formula.
>
> — [github.com/Turbo87/flat-projection-rs/blob/91efb20b56ceb72846b85e49…](https://github.com/Turbo87/flat-projection-rs/blob/91efb20b56ceb72846b85e495bdf2f683cded75a/README.md)

> The precision of these calculations is very precise for distances up to about 500 km.
>
> — [github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2…](https://github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2f8f1323cc0c3b9ce/README.md)

> // -> 75.648 km
>
> — [github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2…](https://github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2f8f1323cc0c3b9ce/README.md)

> let proj = FlatProjection::new((p1.0 + p2.0) / 2., (p1.1 + p2.1) / 2.);
>
> — [github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2…](https://github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2f8f1323cc0c3b9ce/benches/distance_benchmark.rs)

> group.bench_with_input("flat", &input, |b, &(from, to)| {         b.iter(|| flat_distance(from, to))     });
>
> — [github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2…](https://github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2f8f1323cc0c3b9ce/benches/distance_benchmark.rs)

> let cos_lat = latitude.to_radians().cos();         let w2 = one / (one - e2 * (one - cos_lat * cos_lat));         let w = w2.sqrt();
>
> — [github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2…](https://github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2f8f1323cc0c3b9ce/src/lib.rs)

> criterion = "0.3.6"
>
> — [github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2…](https://github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2f8f1323cc0c3b9ce/Cargo.toml)

> channel = "1.65.0"
>
> — [github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2…](https://github.com/Turbo87/flat-projection-rs/blob/e97a8acf1b7384777ad3bff2f8f1323cc0c3b9ce/rust-toolchain.toml)

</details>
