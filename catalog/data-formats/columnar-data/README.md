# Arrow and Parquet

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** The arrow and parquet crates from arrow-rs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**parquet 57: custom Thrift footer metadata decoder**](apache-arrow-rs-parquet-thrift-metadata.md) | parquet 57 replaced the generated Thrift parser for Parquet footers with a hand-written one; the Arrow maintainers measured 2.5x-3.9x faster metadata decoding. | A | ✅ Holds up |
| [**arrow-rs StringViewArray ("German-style" strings) for Parquet reads in DataFusion**](apache-arrow-rs-string-view.md) | Arrow's view-based string array in arrow-rs; its authors report Parquet string loading almost 2x faster than StringArray and string-heavy ClickBench queries 20-200% faster. | C | ✅ Holds up |
| [**Vortex (columnar file format)**](vortex-data-vortex.md) | Columnar file format with cascading lightweight encodings; its own benchmarks show 19-35x faster random access and 7x faster decoding than Parquet, below its 100x and 10-20x headlines. | A | 🟡 Holds up in part |
| [**Lance (columnar format for random access)**](lance-format-lance.md) | Columnar format built for point lookups; beats default Parquet by 100x-2000x, but tuned Parquet closes most of the gap and its files and SQL scans can be larger and slower. | B | 🟡 Holds up in part |
| [**Amadeus (Parquet reader)**](constellation-rs-amadeus.md) | Distributed data-processing library whose forked Parquet reader claimed 1.5-17x faster reads than the 2020 parquet crate. | C | 🟡 Holds up in part |
| [**Minarrow (lightweight Arrow-compatible columnar arrays, against arrow-rs)**](pbower-minarrow.md) | Arrow-compatible columnar arrays with enum dispatch; its edge over arrow-rs in summing 1,000 ints compares a slice loop with arrow's indexed value(i). | C | ❌ Doesn't hold up |
| [**arrow2 and parquet2 (Parquet reading and writing)**](jorgecarleitao-arrow2.md) | Unmaintained Arrow/Parquet rewrite that claimed 5-20x faster Parquet reads than arrow-rs in 2021; arrow-rs has since rewritten its reader and the data is gone. | D | ❌ Doesn't hold up |
| [**KORE (columnar file format and query engine)**](arunkatherashala-kore.md) | A Rust columnar format and query engine advertised as 59x faster than DuckDB and 84x faster than Spark, on benchmarks that time different things for KORE and for its baselines. | D | ❌ Doesn't hold up |
