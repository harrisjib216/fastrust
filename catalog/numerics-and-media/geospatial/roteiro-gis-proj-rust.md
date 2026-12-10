# proj-rust (proj-core, pure-Rust coordinate transforms, against C PROJ)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust coordinate transformation library that matched C PROJ on a parity corpus and ran 1.6-3.3x faster per point and about 2x faster on a 10K-point batch.

| | |
|---|---|
| **Beats** | C PROJ (the library behind pyproj, GDAL and the georust proj crate), called through the proj and proj-sys crates in the same Criterion run |
| **Claimed result** | Apple M1, same-run Criterion: 4326 -> 3857 25.46 ns vs 72.99 ns (2.87x faster); 4326 -> 32618 (UTM) 40.14 ns vs 130.26 ns (3.25x); 4326 -> 3413 1.69x; 4267 -> 4326 (datum shift) 159.79 ns vs 282.16 ns (1.77x); 3D 4326 -> 3857 2.48x; 10K-point 4326 -> 3857 batch 391.65 us vs 771.63 us (1.97x), 25.5 vs 13.0 Melem/s |
| **Workload** | Transforming coordinates between EPSG CRS pairs (WGS84 to Web Mercator, UTM 18N and polar stereographic; NAD27 to WGS84), single points in 2D and 3D and a 10,000-point batch |
| **Metric** | Criterion time per transform (ns per point, us per batch) and batch throughput, as same-run ratios |
| **Hardware** | Apple M1, 8 logical CPUs, 16 GiB |
| **OS** | macOS 13.0 (arm64) |
| **Toolchain** | rustc 1.92.0; C PROJ through proj 0.31 / proj-sys 0.27 (PROJ version not stated in the report) |
| **Measured** | 2026-05-05 |
| **Last commit** | 2026-11-01 |
| **Platforms** | Any Rust target; no C dependencies (WebAssembly included) |
| **Install** | cargo add proj-core (proj-wkt for WKT, PROJ strings and PROJJSON) |
| **Links** | [repository](https://github.com/roteiro-gis/proj-rust) · [documentation](https://docs.rs/proj-core) · [benchmark](https://github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a218875e40ff317b5/docs/benchmark-report.md) |

## Verdict

In same-run Criterion comparisons proj-core beat C PROJ on every case measured: 1.64x to 3.25x per point and 1.97x on a 10,000-point Web Mercator batch, while matching C PROJ on a 161-value parity corpus. The report is careful about its limits (one Apple M1, a 0.6.0 release-candidate snapshot, a handful of CRS pairs), and the gains are modest and specific rather than sweeping.

**Why tier A:** First-party, but the Criterion benches and the script that runs them are in the repository, the report states machine, OS, rustc version and date, and every Rust-versus-C row comes from the same run with absolute timings kept for auditing. The C PROJ version is not stated in the report.

## Use it when

- Rust or WebAssembly code that reprojects many points between common CRSs (Web Mercator, UTM, polar stereographic, NAD27/WGS84) and wants to drop the C PROJ build
- Per-point transforms in hot loops, where it measured 1.6-3.3x faster than calling C PROJ

## Skip it when

- You need PROJ's full coverage of projections, vertical datums and grid-based operations: only the implemented families are supported
- The data path is a GDAL or pyproj pipeline where reprojection is not the bottleneck

## How it is fast

Transforms are resolved once into a fixed Rust pipeline for the supported projection families, so each point runs inlined projection math without PROJ's generic per-call pipeline dispatch and FFI crossing; an embedded binary EPSG registry avoids database lookups.

## What it costs

- Narrower CRS and operation coverage than PROJ; correctness rests on its parity corpus against C PROJ

## Problems with the evidence

- One Apple M1; the report calls itself historical and was taken on a 0.6.0 release candidate, while the crate is now at 0.13
- C PROJ is reached through the Rust proj crate, so its per-point numbers include FFI and wrapper overhead
- Only four CRS pairs and one 10K batch size are timed

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> - Machine: Apple M1 - CPU topology: 8 logical CPUs - Memory: 16 GiB - OS: macOS 13.0 - Architecture: `arm64` - Rust toolchain: `rustc 1.92.0`
>
> — [github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a21887…](https://github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a218875e40ff317b5/docs/benchmark-report.md)

> Date: 2026-05-05
>
> — [github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a21887…](https://github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a218875e40ff317b5/docs/benchmark-report.md)

> | `4326 -> 3857` | 25.46 ns | 72.99 ns | `proj-rust` 2.87x faster | | `4326 -> 32618` | 40.14 ns | 130.26 ns | `proj-rust` 3.25x faster | | `4326 -> 3413` | 55.71 ns | 94.24 ns | `proj-rust` 1.69x faster | | `4267 -> 4326` | 159.79 ns | 282.16 ns | `proj-rust` 1.77x faster |
>
> — [github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a21887…](https://github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a218875e40ff317b5/docs/benchmark-report.md)

> | `3D 4326 -> 3857` | 28.88 ns | 71.72 ns | `proj-rust` 2.48x faster |
>
> — [github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a21887…](https://github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a218875e40ff317b5/docs/benchmark-report.md)

> | `10K 4326 -> 3857` sequential | 391.65 us | 771.63 us | `proj-rust` 1.97x faster | | `10K 4326 -> 3857` throughput | 25.5 Melem/s | 13.0 Melem/s | `proj-rust` 1.97x higher throughput |
>
> — [github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a21887…](https://github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a218875e40ff317b5/docs/benchmark-report.md)

> - The parity corpus currently contains 161 reference values.
>
> — [github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a21887…](https://github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a218875e40ff317b5/docs/benchmark-report.md)

> cargo bench -p proj-core --features c-proj-compat --bench transform_compare_bench -- --noplot
>
> — [github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a21887…](https://github.com/roteiro-gis/proj-rust/blob/fc9e40c5857ab971f88f844a218875e40ff317b5/scripts/run-reference-benchmarks.sh)

</details>
