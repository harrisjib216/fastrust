# Geospatial formats and algorithms

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** GEOS, PROJ, GDAL and H3 C/C++ libraries through bindings (tippecanoe for vector tiling).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fast-mvt (Mapbox Vector Tile reader and writer)**](nyurik-fast-mvt.md) | Integer-only MVT reader and writer; 10.8x faster decoding than mvt-reader and 5.4x faster encoding than the mvt crate in its author's benchmark. | A | ✅ Holds up |
| [**manby (tippecanoe-compatible vector tiler)**](birkskyum-manby.md) | Drop-in tippecanoe replacement that makes the same vector tiles 10x to 20x faster, mostly by parallelizing the whole pyramid. | A | ✅ Holds up |
| [**sgp4**](neuromorphicsystems-sgp4.md) | Pure-Rust SGP4 satellite propagator that ran the full Celestrak catalogue 7% faster than the C++ reference at equal accuracy (2020 benchmark). | A | ✅ Holds up |
| [**tzfpy (coordinates to time zone, Python package)**](ringsaturn-tzfpy.md) | Python binding to tzf-rs for longitude/latitude to time zone lookups; 2.5x faster median and 7.8x faster mean than timezonefinder on random cities, 10x near borders. | A | ✅ Holds up |
| [**Martin (PostGIS, MBTiles and PMTiles vector tile server)**](maplibre-martin.md) | Rust vector tile server for PostGIS, MBTiles and PMTiles; an independent thesis found it 3-49x quicker per tile than Tegola and pg_tileserv on the same PostGIS data. | B | ✅ Holds up |
| [**h3o (pure-Rust H3)**](hydroniumlabs-h3o.md) | From-scratch Rust rewrite of Uber's H3 hexagonal grid; faster than the C library in 862 of 911 author benchmarks, from a few percent to 55x. | C | ✅ Holds up |
| [**open-geocode (self-hosted geocoder)**](open-geocode-rs-open-geocode.md) | A memory-mapped, single-file geocoder whose benchmark answers 3x to 26x faster than Photon and Pelias on a twentieth of the memory. | C | ✅ Holds up |
| [**osmflow (OpenStreetMap PBF reader, against osmpbf)**](nyurik-osmflow.md) | Parallel OpenStreetMap PBF reader that read files from a city extract to the planet 1.4x-1.7x as fast as osmpbf (with zlib-ng) and 4x-7x as fast as osmpbfreader on 16 Graviton4 cores. | C | ✅ Holds up |
| [**geotiff-rust (tiff-reader / geotiff-reader, pure-Rust GeoTIFF and COG)**](roteiro-gis-geotiff-rust.md) | Pure-Rust GeoTIFF/COG reader; 1.1-1.4x faster than single-threaded GDAL (via Python) on single-band rasters while decoding on all cores; its 26-38x planar results time a Python loop. | A | 🟡 Holds up in part |
| [**richdem-rs (pure-Rust port of RichDEM terrain analysis)**](opengeos-richdem-rs.md) | Pure-Rust RichDEM: 1.3x to 3.5x faster than the C++ original on filling, flats and slope, slightly slower on breaching and D8. | A | 🟡 Holds up in part |
| [**geo (pure-Rust algorithms vs GEOS)**](georust-geo.md) | Pure-Rust 2D geometry algorithms; 2.3x to 12x faster than GEOS on area and centroid in an independent 2022 test, but 11x slower on bounding rectangles once GEOS is built at -O3. | B | 🟡 Holds up in part |
| [**butterfly-route (road routing engine, against OSRM)**](butterfly-osm-butterfly-osm.md) | Edge-based CCH routing server that beats OSRM on large distance matrices (2.7-4.8x over HTTP, up to 19x against an untiled libosrm wrapper) but is 15x slower on batched routes and uses 12x the memory. | C | 🟡 Holds up in part |
| [**cheap-ruler (flat-Earth approximations for geodesic distance)**](vipera-cheap-ruler-rs.md) | Port of Mapbox's cheap-ruler approximations; claims 16x over geo's haversine for distance, but that number comes from a benchmark the compiler can optimise away. | C | 🟡 Holds up in part |
| [**flat_projection (flat-surface geodesic distance approximation)**](turbo87-flat-projection-rs.md) | Projects WGS84 points onto a local flat plane (cheap-ruler style) so distances are a multiply and a sqrt; its 40x-over-haversine benchmark looks constant-folded, an earlier run showed about 3x. | C | 🟡 Holds up in part |
| [**geozero (FlatGeobuf and GeoPackage readers vs GDAL)**](georust-geozero.md) | Zero-copy geometry streaming between formats; FlatGeobuf read through it was 2.9x to 6.8x faster than GDAL reading Shapefiles in 2020, but on the same GeoPackage the lead was 1.08x to 4.35x. | C | 🟡 Holds up in part |
| [**lonlat_bng (WGS84 to British National Grid)**](urschrei-lonlat-bng.md) | Multithreaded Rust conversion between WGS84 and the British National Grid (OSTN15) for Python and C callers; beats single-threaded pyproj only on 8 or more cores in a 2016 benchmark. | C | 🟡 Holds up in part |
| [**PopGIS (GeoJSON/Shapefile loader for PostGIS, against ogr2ogr)**](jjcfrancisco-popgis.md) | Rust PostGIS bulk loader using binary COPY: about 2x ogr2ogr on large Shapefile and GeoJSON imports, but without a spatial index. | C | 🟡 Holds up in part |
| [**roaring-landmask (land/ocean lookup)**](gauteh-roaring-landmask.md) | Land-or-ocean lookup for lat/lon points from a roaring-bitmap mask; about as fast as opendrift-landmask-data per core and 3x faster in parallel, with far less memory and disk. | C | 🟡 Holds up in part |
| [**geographiclib-rs (pure-Rust geodesics)**](georust-geographiclib-rs.md) | Pure-Rust port of GeographicLib's geodesic solver; 2% to 20% slower than the C library in its own benchmark, so not a speed pick. | C | ❌ Doesn't hold up |
