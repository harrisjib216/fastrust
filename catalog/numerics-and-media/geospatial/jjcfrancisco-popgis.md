# PopGIS (GeoJSON/Shapefile loader for PostGIS, against ogr2ogr)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Rust PostGIS bulk loader using binary COPY: about 2x ogr2ogr on large Shapefile and GeoJSON imports, but without a spatial index.

| | |
|---|---|
| **Beats** | GDAL's ogr2ogr loading the same file into the same PostGIS database (flags and GDAL version not given) |
| **Claimed result** | Shapefile 1.2GB: 36sec vs 1min 15sec (local), 36min vs 1h 14min (VM); GeoJSON 103.9MB: 2sec vs 5sec (local), 2min 14sec vs 5min (VM) |
| **Workload** | Importing the OSM water-polygons Shapefile (1.2 GB) and the NYC street-centerline GeoJSON (103.9 MB) into a new PostGIS table |
| **Metric** | wall time per import |
| **Hardware** | Unnamed client; PostGIS in a local kartoza/postgis container or on a GCP n2-standard-4 VM |
| **Last commit** | 2024-09-11 |
| **Platforms** | Any platform with Rust and network access to PostgreSQL |
| **Install** | cargo install popgis |
| **Links** | [repository](https://github.com/jjcfrancisco/popgis) · [documentation](https://docs.rs/crate/popgis) · [benchmark](https://github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c05299ec0cd2e/README.md) |

## Verdict

Loading a 1.2 GB Shapefile took 36 s vs 1 min 15 s for ogr2ogr against a local PostGIS container, and 36 min vs 1 h 14 min against a PostGIS VM; a 103.9 MB GeoJSON took 2 s vs 5 s locally and 2 min 14 s vs 5 min remotely, i.e. 2.1-2.5x (derived from page data). The ogr2ogr command line, GDAL version and machine are not given, and the work differs: popgis streams rows with binary COPY and builds no spatial index, while ogr2ogr by default also creates a GiST index and runs its own geometry and schema handling. The README calls the benchmarks 'non extensive', OsmPBF results never appeared, and the last commit is from September 2024.

**Why tier C:** First-party, four single timings; datasets named but no commands, versions or client hardware.

## Use it when

- One-off bulk loads of large flat GeoJSON or Shapefiles into a fresh PostGIS table, especially over a slow link

## Skip it when

- You need nested GeoJSON properties, append mode or the many formats and options ogr2ogr supports
- You want the spatial index ogr2ogr builds for you

## How it is fast

Converts features to WKB in Rust and streams them through PostgreSQL binary COPY in one pass, skipping index creation.

## What it costs

- No nested GeoJSON properties; append mode removed

## Problems with the evidence

- ogr2ogr flags and version unknown; it builds a GiST index by default
- Four single-run timings
- No commits since September 2024

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Although non extensive, the benchmarking shows **PopGIS is twice faster than ogr2ogr**. This is most noticeable with large files.
>
> — [github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c052…](https://github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c05299ec0cd2e/README.md)

> | 1.2GB     | **36sec**      | 1min 15sec     | local [PostGIS](https://hub.docker.com/r/kartoza/postgis/)       |
>
> — [github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c052…](https://github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c05299ec0cd2e/README.md)

> | 1.2GB     | **36min**      | 1h 14min       | virtual machine ([n2-standard-4](https://cloud.google.com/compute/docs/general-purpose-machines)) [PostGIS](https://hub.docker.com/r/kartoza/postgis/) |
>
> — [github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c052…](https://github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c05299ec0cd2e/README.md)

> | 103.9MB   | **2sec**       | 5sec           | local [PostGIS](https://hub.docker.com/r/kartoza/postgis/)       |
>
> — [github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c052…](https://github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c05299ec0cd2e/README.md)

> | 103.9MB   | **2min 14sec** | 5min           | virtual machine
>
> — [github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c052…](https://github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c05299ec0cd2e/README.md)

> let mut writer = BinaryCopyInWriter::new(writer, &types);
>
> — [github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c052…](https://github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c05299ec0cd2e/src/pg/binary_copy.rs)

> Defaults to GIST. Creates a spatial index (GiST) on the geometry column to speed up queries
>
> — [gdal.org/en/stable/drivers/vector/pg.html](https://gdal.org/en/stable/drivers/vector/pg.html)

> PopGIS does not currently support nested GeoJSON properties.
>
> — [github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c052…](https://github.com/jjcfrancisco/popgis/blob/c2cf56332bfeb5a560d6bfec703c05299ec0cd2e/README.md)

</details>
