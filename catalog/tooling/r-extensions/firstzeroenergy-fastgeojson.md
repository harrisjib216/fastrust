# fastgeojson (JSON and GeoJSON writer for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Parallel Rust JSON/GeoJSON writer for R that its own benchmarks put 6x to 27x ahead of jsonlite and geojsonsf and 1.25x to 3.2x ahead of yyjsonr.

| | |
|---|---|
| **Beats** | jsonlite::toJSON for data frames and geojsonsf::sf_geojson for sf objects (with yyjsonr as the fast C alternative) |
| **Claimed result** | 1M rows x 4 columns: jsonlite 1945 ms, yyjsonr 233, fastgeojson 148 (1 thread) / 73 (26.6× vs jsonlite). 1M points: geojsonsf 1858, yyjsonr 573, fastgeojson 327 / 176 (10.6×). 10,000 polygons x 200 vertices: geojsonsf 597, yyjsonr 245, fastgeojson 196 / 92 (6.5×) |
| **Workload** | Serializing a 1M-row, 4-column mixed data frame to JSON, and 1M sf points and 10,000 200-vertex polygons to GeoJSON FeatureCollections, all writers producing the same lossless output |
| **Metric** | fastest of 7 timed blocks (wall time per call) |
| **Toolchain** | fastgeojson 0.3.0 (extendr-api 0.8.2, rayon 1.10); R and competitor versions not stated |
| **Last commit** | 2026-09-14 |
| **Platforms** | CRAN source package; prebuilt Windows/macOS binaries from r-universe |
| **Install** | install.packages("fastgeojson") |
| **Links** | [repository](https://github.com/firstzeroenergy/fastgeojson) · [documentation](https://cran.r-project.org/package=fastgeojson) · [benchmark](https://github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf43d7e5ce0de10cdb4/README.md) |

## Verdict

The README's '6–27× speedups over jsonlite and geojsonsf' match its own table: 73 ms vs jsonlite's 1945 ms for 1M rows x 4 columns (26.6x), 176 vs 1858 ms against geojsonsf for 1M points (10.6x) and 92 vs 597 ms for 10,000 polygons (6.5x), with identical output sizes. Single-threaded the margins fall to 13.1x, 5.7x and 3.0x, and against yyjsonr, the faster C writer, they are 1.25–1.8x single-threaded. jsonlite was run at digits = I(17) to make output lossless; at its default 4-digit rounding the README puts it at 1.1 s, so the gap to stock jsonlite is closer to 15x (derived from page data).

**Why tier C:** First-party; the harness (tools/bench/readme_bench.R, best of 7 blocks) and the CSV it writes are in the repository, but no machine, core count or R version is stated.

## Use it when

- Shiny, Plumber or leaflet code that ships large data frames or sf layers to JavaScript
- You need lossless doubles in JSON without paying jsonlite's digits = I(17) cost

## Skip it when

- Payloads are small; all of these finish in well under a millisecond
- You also need to parse JSON: this package only writes
- You rely on jsonlite's default 4-digit rounding output byte-for-byte without passing digits = 4

## How it is fast

Columns are read straight from R's vectors and formatted with itoa and a shortest-round-trip float printer (zmij/ryu) into byte buffers, rows or features are split across a rayon pool and concatenated, and nothing goes through R-level string building. jsonlite builds JSON through R code and C helpers column by column, and geojsonsf converts in single-threaded C++. The README notes most of the remaining time is R interning the result as one string.

## What it costs

- Two defaults differ from jsonlite: lossless numbers and sf objects becoming GeoJSON
- Uses all cores by default; set fastgeojson_threads(1) in multi-process servers

## Problems with the evidence

- No hardware, core count or R version stated; the multi-threaded figures depend on core count
- jsonlite was run at digits = I(17); at its own default it takes about 1.1 s on the first workload
- Versus yyjsonr the single-threaded advantage is only 1.25–1.8x

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Implemented in Rust via **extendr**, it writes lossless numbers, runs in parallel, and delivers **6–27× speedups** over `jsonlite` and `geojsonsf` on large datasets at equal output, and 2.7–3.2× over `yyjsonr`.
>
> — [github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf…](https://github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf43d7e5ce0de10cdb4/README.md)

> Fastest of 7 runs, every package writing lossless numbers (`jsonlite` at `digits = I(17)`, the others at their defaults) and the same JSON. Reproduce with `Rscript tools/bench/readme_bench.R`.
>
> — [github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf…](https://github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf43d7e5ce0de10cdb4/README.md)

> |jsonlite               |    1945|      61.6|—                   | |jsonify                |    1293|      61.1|1.5×                | |yyjsonr                |     233|      61.1|8.3×                | |fastgeojson (1 thread) |     148|      61.1|13.1×               | |fastgeojson            |      73|      61.1|26.6×               |
>
> — [github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf…](https://github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf43d7e5ce0de10cdb4/README.md)

> |geojsonsf              |    1858|     150.8|—                    | |yyjsonr                |     573|     150.8|3.2×                 | |fastgeojson (1 thread) |     327|     150.8|5.7×                 | |fastgeojson            |     176|     150.8|10.6×                |
>
> — [github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf…](https://github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf43d7e5ce0de10cdb4/README.md)

> |geojsonsf              |     597|      76.4|—                    | |yyjsonr                |     245|      76.4|2.4×                 | |fastgeojson (1 thread) |     196|      76.4|3.0×                 | |fastgeojson            |      92|      76.4|6.5×                 |
>
> — [github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf…](https://github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf43d7e5ce0de10cdb4/README.md)

> ### 10,000 polygons × 200 vertices
>
> — [github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf…](https://github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf43d7e5ce0de10cdb4/README.md)

> `jsonlite`'s own default rounds to 4 decimal places, which is faster for it (1.1 s here) and 20% smaller; `as_json(x, digits = 4)` reproduces that output. Single-threaded, `fastgeojson` is 1.25–1.8× faster than `yyjsonr`.
>
> — [github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf…](https://github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf43d7e5ce0de10cdb4/README.md)

> Most of each call is R interning the result as a string, at about a nanosecond per byte.
>
> — [github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf…](https://github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf43d7e5ce0de10cdb4/README.md)

> rayon = "=1.10.0"
>
> — [github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf…](https://github.com/firstzeroenergy/fastgeojson/blob/06c76cfcfb6bf5dc5b6beaf43d7e5ce0de10cdb4/src/rust/Cargo.toml)

</details>
