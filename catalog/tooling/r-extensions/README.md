# Rust-powered R packages

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** base R or the usual CRAN package for the job (data.table, stringi, sf, jsonlite, readr).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ahocorasick (multi-pattern string matching for R)**](yousa-mirage-r-ahocorasick.md) | BurntSushi's aho-corasick for R: 10-188x faster than stringr loops at counting matches of 32-2,000 patterns, though a stringr loop wins at detect-only. | A | ✅ Holds up |
| [**jiebaRS (Chinese word segmentation for R)**](yousa-mirage-jiebars.md) | jiebaR replacement on the jieba-rs crate: 8x to 11x faster segmentation of whole texts and up to 25x on batched sentences, but slower than jiebaR when tagging many short strings one call at a time. | A | ✅ Holds up |
| [**annsearchR (approximate nearest-neighbour search for R)**](bixverse-annsearchr.md) | Rust ANN indexes (HNSW, Annoy, NN-Descent, IVF) for R: about 2x RcppHNSW's queries/s at equal recall and a 1M-cell kNN graph in 4.6-8.5 s vs RcppAnnoy's 62 s. | C | ✅ Holds up |
| [**b64 (base64 for R)**](extendr-b64.md) | Vectorized base64 encoder/decoder for R on the Rust base64 crate; its README times file encoding at 2.8x and file decoding at 13x base64enc. | C | ✅ Holds up |
| [**datasusr (DATASUS .dbc reader for R)**](strategicprojects-datasusr.md) | Rust reader for Brazil's DATASUS .dbc health files; about 1.4x to 2.4x faster than healthbR and microdatasus on five real files, at similar peak memory. | C | ✅ Holds up |
| [**fastgeojson (JSON and GeoJSON writer for R)**](firstzeroenergy-fastgeojson.md) | Parallel Rust JSON/GeoJSON writer for R that its own benchmarks put 6x to 27x ahead of jsonlite and geojsonsf and 1.25x to 3.2x ahead of yyjsonr. | C | ✅ Holds up |
| [**fozziejoin (fuzzy joins for R data frames)**](fozzieverse-fozziejoin.md) | Rust fuzzy joins for R modelled on fuzzyjoin: 4-400x faster string-distance joins and about 100x faster difference joins on CI, but no gain on interval joins. | C | ✅ Holds up |
| [**h3o (H3 geospatial indexing for R)**](extendr-h3o.md) | R bindings to the pure-Rust h3o implementation of Uber's H3; README benchmarks run 4.8x to 34x faster than h3jsr's V8-hosted h3-js. | C | ✅ Holds up |
| [**mixeff (mixed-effects models for R on the mixeff-rs crate)**](bbuchsbaum-mixeff.md) | Mixed-effects models for R with lme4-style formulas and a Rust engine; 1.3-3.5x faster than lme4::lmer on small LMMs that fit in milliseconds either way. | C | ✅ Holds up |
| [**rfastlowess (R binding of the lowess-project LOWESS crate)**](thisisamirv-lowess-project-rfastlowess.md) | LOWESS for R in Rust: up to 7.8x faster than stats::lowess on large exact fits with parallelism on, but level with it single-threaded on typical inputs. | C | ✅ Holds up |
| [**rgbio (GenBank file I/O for R on the gb-io crate)**](richardstoeckl-rgbio.md) | GenBank reading and writing for R on the gb-io crate; 25-30x faster than geneviewer and 38-45x faster than Bioconductor's retired genbankr on 17 archaeal genomes. | C | ✅ Holds up |
| [**tters / tte-expand (target trial emulation data expansion for R, Rust and Polars)**](oldschoolcool2-rust-tte.md) | Rust/Polars engine for TrialEmulation's data expansion, exposed to R: about 200x faster and 5x lighter than R at 1M rows, with identical output rows. | C | ✅ Holds up |
| [**yaml12 (YAML 1.2 for R, in Rust via savvy)**](posit-dev-r-yaml12.md) | A Rust-based YAML 1.2 reader and writer for R that is 2-3.5x faster than the yaml package on ordinary files and avoids yaml's blow-up on multi-megabyte documents. | C | ✅ Holds up |
| [**rsgeo (Rust geo for R)**](josiahparry-rsgeo.md) | R interface to the Rust geo crate; README benchmarks beat sf by 6x to 25x on area, centroids and distances, but polygon union is slower and the package left CRAN in 2024. | C | 🟡 Holds up in part |
| [**timeless (general-purpose date parser for R)**](schochastics-timeless.md) | Rust-backed 'parse any date format' for R; 28x faster than anytime on a ~93-string sample, but anytime failed on a fifth of it and the package is off CRAN. | C | 🟡 Holds up in part |
| [**cellchatr (Rust ligand-receptor screening helpers for CellChat)**](mayankgandhi13-cellchatr.md) | Rust Wilcoxon and lookup helpers for CellChat workflows; its '183x faster than identifyOverExpressedGenes' compares a parallel Rust test with a naive R loop, not CellChat. | D | ❌ Doesn't hold up |
