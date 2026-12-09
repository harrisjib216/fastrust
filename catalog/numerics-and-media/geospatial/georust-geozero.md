# geozero (FlatGeobuf and GeoPackage readers vs GDAL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Zero-copy geometry streaming between formats; FlatGeobuf read through it was 2.9x to 6.8x faster than GDAL reading Shapefiles in 2020, but on the same GeoPackage the lead was 1.08x to 4.35x.

| | |
|---|---|
| **Beats** | GDAL/OGR vector drivers (Shapefile, GeoPackage, GeoJSON) through the gdal 0.6 Rust bindings |
| **Claimed result** | Median times, GDAL Shapefile vs FlatGeobuf (Rust) vs GeoPackage (geozero) vs GeoPackage (GDAL): all 179 countries 1.22 / 0.18 / 1.10 ms / -, countries in a bounding box 1.17 / 0.02 / 0.65 / 2.83 ms, 2.4 million buildings 2.72 / 0.94 / 4.30 s / -, buildings in a bounding box 92.38 / 25.04 / 105.55 / 113.69 ms. FlatGeobuf vs GDAL Shapefile is 6.8x, 2.9x and 3.7x faster on the full countries, full buildings and building bbox reads; geozero's GeoPackage reader vs GDAL's on the same file is 4.35x and 1.08x faster on the two bbox reads, and 1.58x slower than GDAL Shapefile on all buildings (derived from page data). GeoJSON through GDAL: 26.22 ms for the countries. |
| **Workload** | Reading geometries from local files: all 179 generalized country polygons (324 KB GeoPackage), the countries intersecting a bounding box, 2.4 million OpenStreetMap building polygons (764 MB GeoPackage), and 55,000 of them in a bounding box. The Rust paths decode each feature into geo-types geometries; the GDAL path iterates OGR features with attribute fields ignored and fetches each geometry. All files are converted from the same FlatGeobuf so feature order matches. |
| **Metric** | time (criterion median) |
| **Toolchain** | cargo criterion; geozero 0.4 with the flatgeobuf reader from a git branch, sqlx 0.4 pre-release, gdal crate 0.6 and gdal-sys 0.2; rustc, GDAL version and build flags not stated |
| **Measured** | 2020-06-20 |
| **Last commit** | 2026-11-22 |
| **Platforms** | Pure Rust for FlatGeobuf, GeoJSON, WKB/WKT and MVT; GDAL and GEOS integrations are optional features that link the C/C++ libraries |
| **Install** | cargo add geozero (with features such as with-gpkg or with-postgis-sqlx) and cargo add flatgeobuf |
| **Links** | [repository](https://github.com/georust/geozero) · [documentation](https://docs.rs/geozero) · [benchmark](https://github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e20585e/geozero-bench/README.md) |

## Verdict

Reading FlatGeobuf with the Rust reader and geozero was 2.9x to 6.8x faster than GDAL reading the same data as a Shapefile in the June 2020 run, but that compares file formats as much as readers. On the one like-for-like pair, the same GeoPackage file read by geozero over SQLx and by GDAL, geozero led 4.35x on a 6-feature bounding-box query and only 1.08x on a 55,000-building one, while doing less work: GDAL's spatial filter returned 3 countries where geozero's bounding-box join returned 6. Measured in 2020 with geozero 0.4 and gdal 0.6, and not rerun since.

**Why tier C:** The criterion harness, data preparation and per-run medians are in the repository, but no CPU, OS, rustc or GDAL version is stated; first-party.

## Use it when

- You control the file format and can store data as FlatGeobuf for fast full scans and bounding-box reads from Rust
- You want to read GeoPackage, PostGIS or WKB into geo-types without linking GDAL
- You convert between formats and want to avoid materializing an intermediate geometry model

## Skip it when

- You need GDAL's breadth of formats, coordinate transformations or exact spatial filtering: geozero's bounding-box reads return every feature whose box intersects, not only those whose geometry does
- Your data is a large GeoPackage read in full: geozero's GeoPackage reader was slower than GDAL's Shapefile driver on the 2.4 million buildings

## How it is fast

geozero streams coordinates from the source format straight into a processor (here one that builds geo-types geometries) without an intermediate geometry model, where GDAL builds OGR feature and geometry objects for every row. FlatGeobuf adds a format that is a flat buffer per feature behind a packed Hilbert R-tree, so a bounding-box query reads only the matching features and decoding needs no parsing.

## What it costs

- Bounding-box queries are index-based and approximate; exact intersection tests are left to the caller
- FlatGeobuf is a write-once format: appending or editing means rewriting the file and its index

## Problems with the evidence

- Most of the headline ratios compare FlatGeobuf with Shapefile or GeoJSON, so they measure the format as much as the Rust reader; GDAL's own FlatGeobuf driver was not measured.
- The two code paths do different work: the Rust readers build geo-types geometries, GDAL only fetches its OGR geometries, and on the countries bounding box GDAL's filter returns 3 features where the Rust readers return 6.
- Measured in June 2020 with geozero 0.4, a pre-release sqlx and gdal 0.6; GDAL, flatgeobuf and geozero have all changed a lot since, and the README table has not been refreshed.
- No CPU, disk, OS, rustc or GDAL version is stated; the countries runs take well under a millisecond in places, where file open costs dominate.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> !countries
>
> — [github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e2…](https://github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e20585e/geozero-bench/README.md)

> | countries/1-shp | 1.22 | 1.00 | | countries/2-fgb | 0.18 | 0.15 | | countries/3-gpkg | 1.10 | 0.90 | | countries/4-geojson | 26.22 | 21.56 |
>
> — [github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e2…](https://github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e20585e/geozero-bench/README.md)

> | countries_bbox/1-shp | 1.17 | 1.00 | | countries_bbox/2-fgb | 0.02 | 0.02 | | countries_bbox/3-gpkg | 0.65 | 0.56 | | countries_bbox/3-gpkg_gdal | 2.83 | 2.42 |
>
> — [github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e2…](https://github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e20585e/geozero-bench/README.md)

> | buildings/1-shp | 2.72 | 1.00 | | buildings/2-fgb | 0.94 | 0.35 | | buildings/3-gpkg | 4.30 | 1.58 |
>
> — [github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e2…](https://github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e20585e/geozero-bench/README.md)

> | buildings_bbox/1-shp | 92.38 | 1.00 | | buildings_bbox/2-fgb | 25.04 | 0.27 | | buildings_bbox/3-gpkg | 105.55 | 1.14 | | buildings_bbox/3-gpkg_gdal | 113.69 | 1.23 |
>
> — [github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e2…](https://github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e20585e/geozero-bench/README.md)

> * `countries_bbox`: Read 6/179 countries within a bounding box
>
> — [github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e2…](https://github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e20585e/geozero-bench/README.md)

> * `buildings`: Read 2.4 Mio OSM building polygons (GPKG size: 764MB) * `buildings_bbox`: Read 55'000 OSM building polygons within a bounding box
>
> — [github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e2…](https://github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e20585e/geozero-bench/README.md)

> Remark: All data is converted from the FlatGeobuf file and therefore has the same ordering.
>
> — [github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e2…](https://github.com/georust/geozero/blob/0e386300aeb8c0fe94979d16ab78deab2e20585e/geozero-bench/README.md)

> target/criterion/countries_bbox/3-gpkg_gdal/new/estimates.json,2829300.08203125
>
> — [github.com/georust/geozero/blob/03bad16219db35c03be0682070260eea3b5…](https://github.com/georust/geozero/blob/03bad16219db35c03be0682070260eea3b59f0a8/geozero-bench/results/200620/median.csv)

> b.iter(|| gdal::gdal_read("tests/data/countries.shp", &bbox, 3)) // != 6 ! within filter?
>
> — [github.com/georust/geozero/blob/03bad16219db35c03be0682070260eea3b5…](https://github.com/georust/geozero/blob/03bad16219db35c03be0682070260eea3b59f0a8/geozero-bench/benches/geobench.rs)

> b.iter(|| fgb::fgb_to_geo("tests/data/countries.fgb", &bbox, 6))
>
> — [github.com/georust/geozero/blob/03bad16219db35c03be0682070260eea3b5…](https://github.com/georust/geozero/blob/03bad16219db35c03be0682070260eea3b59f0a8/geozero-bench/benches/geobench.rs)

> geozero = { version = "0.4", path = "../geozero" }
>
> — [github.com/georust/geozero/blob/03bad16219db35c03be0682070260eea3b5…](https://github.com/georust/geozero/blob/03bad16219db35c03be0682070260eea3b59f0a8/geozero-bench/Cargo.toml)

> gdal = { version = "0.6", default-features = false }
>
> — [github.com/georust/geozero/blob/03bad16219db35c03be0682070260eea3b5…](https://github.com/georust/geozero/blob/03bad16219db35c03be0682070260eea3b59f0a8/geozero-bench/Cargo.toml)

</details>
