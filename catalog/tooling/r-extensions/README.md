# Rust-powered R packages

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** base R or the usual CRAN package for the job (data.table, stringi, sf, jsonlite, readr).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**jiebaRS (Chinese word segmentation for R)**](yousa-mirage-jiebars.md) | jiebaR replacement on the jieba-rs crate: 8x to 11x faster segmentation of whole texts and up to 25x on batched sentences, but slower than jiebaR when tagging many short strings one call at a time. | A | ✅ Holds up |
| [**b64 (base64 for R)**](extendr-b64.md) | Vectorized base64 encoder/decoder for R on the Rust base64 crate; its README times file encoding at 2.8x and file decoding at 13x base64enc. | C | ✅ Holds up |
| [**datasusr (DATASUS .dbc reader for R)**](strategicprojects-datasusr.md) | Rust reader for Brazil's DATASUS .dbc health files; about 1.4x to 2.4x faster than healthbR and microdatasus on five real files, at similar peak memory. | C | ✅ Holds up |
| [**fastgeojson (JSON and GeoJSON writer for R)**](firstzeroenergy-fastgeojson.md) | Parallel Rust JSON/GeoJSON writer for R that its own benchmarks put 6x to 27x ahead of jsonlite and geojsonsf and 1.25x to 3.2x ahead of yyjsonr. | C | ✅ Holds up |
| [**h3o (H3 geospatial indexing for R)**](extendr-h3o.md) | R bindings to the pure-Rust h3o implementation of Uber's H3; README benchmarks run 4.8x to 34x faster than h3jsr's V8-hosted h3-js. | C | ✅ Holds up |
| [**rsgeo (Rust geo for R)**](josiahparry-rsgeo.md) | R interface to the Rust geo crate; README benchmarks beat sf by 6x to 25x on area, centroids and distances, but polygon union is slower and the package left CRAN in 2024. | C | 🟡 Holds up in part |
| [**timeless (general-purpose date parser for R)**](schochastics-timeless.md) | Rust-backed 'parse any date format' for R; 28x faster than anytime on a ~93-string sample, but anytime failed on a fifth of it and the package is off CRAN. | C | 🟡 Holds up in part |
