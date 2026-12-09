# geographiclib-rs (pure-Rust geodesics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust port of GeographicLib's geodesic solver; 2% to 20% slower than the C library in its own benchmark, so not a speed pick.

| | |
|---|---|
| **Beats** | Charles Karney's GeographicLib C library (geodesic.c) through the geographiclib 0.1 binding crate |
| **Claimed result** | Time to solve the 100 bundled test cases, C wrapper vs Rust: direct 23.495 µs vs 23.952 µs, inverse 42.561 µs vs 51.174 µs; the README calls this 2% slower for Direct geodesic calculations and 20% slower for Inverse calculations. Before v0.2.7: direct 24.071 µs vs 26.168 µs, inverse 45.141 µs vs 67.796 µs, described as 10-50% slower. v0.2.7 changed the Rust side by Direct bench: -6.7% and Inverse bench: -22.5%. |
| **Workload** | Solving the direct problem (point and azimuth at a distance) and the inverse problem (distance between two points) on the WGS84 ellipsoid for each of the 100 cases in GeodTest-100.dat, per criterion iteration, with the C library called through the geographiclib crate. |
| **Metric** | time per batch of 100 geodesic problems |
| **Toolchain** | cargo bench with criterion 0.4 (default test mode); geographiclib-rs 0.2.7 against the geographiclib 0.1.0 crate; rustc version and the C library's build flags not stated |
| **Measured** | 2026-02-13 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Pure Rust, any target including WebAssembly |
| **Install** | cargo add geographiclib-rs (used by geo's Geodesic distance and area) |
| **Links** | [repository](https://github.com/georust/geographiclib-rs) · [documentation](https://docs.rs/geographiclib-rs) · [benchmark](https://github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f634f44a839c4ab/README.md) |

## Verdict

The pure-Rust port is not faster than the C library it ports: in the maintainers' own benchmark for v0.2.7 (February 2026) it was 2% slower on direct geodesics and 20% slower on inverse ones, after a release that cut its inverse time by 22.5%; the previous README said 10-50% slower. Pick it for a C-free build and WebAssembly, not for speed.

**Why tier C:** The criterion benchmark against the C bindings is in the repository and uses a bundled 100-case GeodTest sample, but no CPU, OS or rustc version is stated; first-party.

## Use it when

- You want accurate ellipsoidal distances and areas without a C toolchain, for example on WebAssembly
- You already use geo, whose Geodesic measures are built on it

## Skip it when

- Inverse geodesics are your hot path and a C dependency is acceptable: the geographiclib binding crate was about 20% faster
- You need GeographicLib features beyond geodesics and geocentric conversion; only a subset is ported

## How it is fast

It is not faster. It follows Karney's C algorithm line by line; v0.2.7 narrowed the gap by hard-coding the series order, simplifying atan2d and using fixed-size arrays, but the inverse solution remains about 20% slower than the C code.

## What it costs

- The default accurate feature uses the accurate crate for polygon areas; disabling it is faster but less precise

## Problems with the evidence

- One small batch of 100 test cases, one machine of unstated type.
- The C side is called through a binding crate, so its time includes FFI calls, which would favour Rust if anything.
- Only the direct and inverse solvers are compared; polygon area and geocentric conversions are not benchmarked against C.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> To compare the direct and inverse geodesic calculation against the [geographiclib c bindings](https://github.com/savage13/geographiclib), run:
>
> — [github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f…](https://github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f634f44a839c4ab/README.md)

> direct (c wrapper)/default time: [23.420 µs 23.495 µs 23.578 µs] direct (rust impl)/default time: [23.894 µs 23.952 µs 24.017 µs] inverse (c wrapper)/default time: [42.505 µs 42.561 µs 42.627 µs] inverse (rust impl)/default time: [51.093 µs 51.174 µs 51.273 µs]
>
> — [github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f…](https://github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f634f44a839c4ab/README.md)

> Showing that, at least in this benchmark, the Rust implementation is 2% slower for Direct geodesic calculations and 20% slower for Inverse calculations.
>
> — [github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f…](https://github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f634f44a839c4ab/README.md)

> Overall changes in benchmark performance since v0.2.6: Direct bench: -6.7% Inverse bench: -22.5%
>
> — [github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f…](https://github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f634f44a839c4ab/CHANGES.md)

> ## v0.2.7 - 2026-02-17
>
> — [github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f…](https://github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f634f44a839c4ab/CHANGES.md)

> * Speed up Direct/Inverse methods by hardcoding GEODESIC_ORDER.
>
> — [github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f…](https://github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f634f44a839c4ab/CHANGES.md)

> direct (c wrapper)/default time: [24.046 µs 24.071 µs 24.099 µs] direct (rust impl)/default time: [26.129 µs 26.168 µs 26.211 µs] inverse (c wrapper)/default time: [45.061 µs 45.141 µs 45.227 µs] inverse (rust impl)/default time: [67.739 µs 67.796 µs 67.865 µs]
>
> — [github.com/georust/geographiclib-rs/blob/8b62a2bd8c1e44db401ed4ec04…](https://github.com/georust/geographiclib-rs/blob/8b62a2bd8c1e44db401ed4ec04d4f9fbf7674e63/README.md)

> Showing that, at least in this benchmark, the Rust implementation is 10-50% slower than the c bindings.
>
> — [github.com/georust/geographiclib-rs/blob/8b62a2bd8c1e44db401ed4ec04…](https://github.com/georust/geographiclib-rs/blob/8b62a2bd8c1e44db401ed4ec04d4f9fbf7674e63/README.md)

> const BUILTIN_TEST_PATH: &str = "test_fixtures/GeodTest-100.dat";
>
> — [github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f…](https://github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f634f44a839c4ab/benches/util.rs)

> geographiclib = "0.1.0"
>
> — [github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f…](https://github.com/georust/geographiclib-rs/blob/3e5dc0b5964d7c72014617c93f634f44a839c4ab/Cargo.toml)

</details>
