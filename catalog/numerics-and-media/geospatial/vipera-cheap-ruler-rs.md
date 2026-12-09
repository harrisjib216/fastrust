# cheap-ruler (flat-Earth approximations for geodesic distance)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `ISC` · 🟡 stale

> Port of Mapbox's cheap-ruler approximations; claims 16x over geo's haversine for distance, but that number comes from a benchmark the compiler can optimise away.

| | |
|---|---|
| **Beats** | The geo crate's haversine distance, haversine destination and bearing (geo 0.17 when measured), with Vincenty distance alongside |
| **Claimed result** | Criterion [low estimate high]: distance cheap_ruler 291.10 ps 292.38 ps 293.89 ps, haversine 4.7215 ns 4.8545 ns 5.0086 ns, vincenty 320.75 ns; bearing cheap_ruler 16.239 ns vs geo 16.576 ns; destination cheap_ruler 25.183 ns vs haversine 82.670 ns. The README rounds these to 'about 16 times faster' for distance and 'over 3 times faster' for destination. |
| **Workload** | One call between two fixed points about 2.7 km apart near 44.7° N (Stinica and Mišnjak, Croatia), with a CheapRuler constructed inside each call |
| **Metric** | time per call |
| **Hardware** | Intel Core i7-8550U |
| **Toolchain** | criterion 0.3, geo 0.17; rustc not stated |
| **Measured** | 2021-03 |
| **Last commit** | 2025-02-06 |
| **Platforms** | Any Rust target |
| **Install** | cargo add cheap-ruler |
| **Links** | [repository](https://github.com/vipera/cheap-ruler-rs) · [documentation](https://docs.rs/cheap-ruler) · [benchmark](https://github.com/vipera/cheap-ruler-rs/blob/c744613054b4f8a51ec3d1de4a59444a235c2e86/README.md) |

## Verdict

The README's headline, distance 'about 16 times faster' than geo's haversine, rests on 292.38 ps per call, which is about one clock cycle on the stated i7-8550U, although the benchmarked function computes a cosine and two square roots. The inputs are constant and never pass through black_box, so the compiler can hoist the work out of the timing loop; the 16x figure is a measurement artifact, not evidence. Destination (25.183 ns vs 82.670 ns, 3.3x) is more plausible, and bearing is level (16.239 vs 16.576 ns).

**Why tier C:** First-party criterion benchmark with code in the repository and the CPU stated, but no rustc version, and dated by git history to March 2021. The harness flaw described in the verdict undermines the distance number.

## Use it when

- Many distance, bearing or point-along-line calculations within a city-sized area at one latitude, where you build the ruler once and reuse it
- Approximate answers within the cheap-ruler error bounds are acceptable

## Skip it when

- Points span large distances or many latitudes, where the flat approximation drifts
- You construct a new ruler for every pair, which adds a cosine and a square root to each call

## How it is fast

For a reference latitude it precomputes two multipliers (from the WGS84 radii of curvature) that turn degree differences into metres, so distance becomes two multiplies and a square root on a locally flat projection, with no trigonometry per pair once the ruler exists.

## What it costs

- Approximation error grows with distance and with distance from the reference latitude

## Problems with the evidence

- The sub-nanosecond distance timing is not credible for the work done; the bench passes constant inputs without black_box, so loop-invariant code motion is likely
- Benchmarks are from 2021 against geo 0.17; geo has since reorganised its distance API (current dev-dependency 0.26)
- No accuracy numbers in the README; it points to the JavaScript cheap-ruler for those

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Cheap ruler's distance calculation is about 16 times faster than the [geo] crate's haversine algorithm implementation. Bearing calculation is on par with geo's implementation, and destination is over 3 times faster.  Times below are from a machine with Intel Core i7-8550U.
>
> — [github.com/vipera/cheap-ruler-rs/blob/c744613054b4f8a51ec3d1de4a594…](https://github.com/vipera/cheap-ruler-rs/blob/c744613054b4f8a51ec3d1de4a59444a235c2e86/README.md)

> distance/cheap_ruler    time:   [291.10 ps 292.38 ps 293.89 ps] distance/haversine      time:   [4.7215 ns 4.8545 ns 5.0086 ns] distance/vincenty       time:   [315.83 ns 320.75 ns 325.93 ns]  bearing/cheap_ruler     time:   [16.201 ns 16.239 ns 16.281 ns] bearing/geo             time:   [16.523 ns 16.576 ns 16.629 ns]  destination/cheap_ruler time:   [24.984 ns 25.183 ns 25.471 ns] destination/ha…
>
> — [github.com/vipera/cheap-ruler-rs/blob/c744613054b4f8a51ec3d1de4a594…](https://github.com/vipera/cheap-ruler-rs/blob/c744613054b4f8a51ec3d1de4a59444a235c2e86/README.md)

> fn cheap_ruler_distance(from: &Point<f64>, to: &Point<f64>) -> f64 {     let ruler = CheapRuler::new(from.lat(), DistanceUnit::Meters);     ruler.distance(from, to) }
>
> — [github.com/vipera/cheap-ruler-rs/blob/347d76d5ce05effac466c85fa660b…](https://github.com/vipera/cheap-ruler-rs/blob/347d76d5ce05effac466c85fa660b6b2fec48d60/benches/distance_benchmark.rs)

>     group.bench_with_input("cheap_ruler", &input, |b, &(from, to)| {         b.iter(|| cheap_ruler_distance(&from, &to))     });
>
> — [github.com/vipera/cheap-ruler-rs/blob/347d76d5ce05effac466c85fa660b…](https://github.com/vipera/cheap-ruler-rs/blob/347d76d5ce05effac466c85fa660b6b2fec48d60/benches/distance_benchmark.rs)

> geo = "^0.17"
>
> — [github.com/vipera/cheap-ruler-rs/blob/347d76d5ce05effac466c85fa660b…](https://github.com/vipera/cheap-ruler-rs/blob/347d76d5ce05effac466c85fa660b6b2fec48d60/Cargo.toml)

>         let coslat = latitude.to_radians().cos();         let w2 = one / (one - e2 * (one - coslat * coslat));         let w = w2.sqrt();
>
> — [github.com/vipera/cheap-ruler-rs/blob/c744613054b4f8a51ec3d1de4a594…](https://github.com/vipera/cheap-ruler-rs/blob/c744613054b4f8a51ec3d1de4a59444a235c2e86/src/lib.rs)

>         self.square_distance(a, b).sqrt()
>
> — [github.com/vipera/cheap-ruler-rs/blob/c744613054b4f8a51ec3d1de4a594…](https://github.com/vipera/cheap-ruler-rs/blob/c744613054b4f8a51ec3d1de4a59444a235c2e86/src/lib.rs)

</details>
