# Full-text search

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** Apache Lucene, usually through Elasticsearch, OpenSearch or Solr.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**BMP (Block-Max Pruning for learned sparse retrieval)**](pisa-engine-bmp.md) | Block-max pruning query engine for learned sparse retrieval (SPLADE, uniCOIL); 1.9-58.5x faster than PISA's MaxScore/BMW and other exact methods in the SIGIR 2024 paper. | A | ✅ Holds up |
| [**infino (BM25 search over Parquet)**](infino-ai-infino.md) | Rust search library storing BM25 and vector indexes inside Parquet files; 1.9x to 2.4x faster than Lucene 10.6 on top-k in its own run of the search-benchmark-game. | A | ✅ Holds up |
| [**rank-bm25-rs (bit-identical Rust replacement for rank_bm25, PyPI: rank-bm25-rs)**](syntaxspirits-rank-bm25-rs.md) | A drop-in Rust rank_bm25 with bit-identical scores, 635-952x faster per query through an inverted index and 4-6x faster indexing. | A | ✅ Holds up |
| [**rapidbm25 (Rust drop-in replacement for rank_bm25)**](maverick0351a-rapidbm25.md) | A Rust implementation of rank_bm25's BM25Okapi, BM25L and BM25Plus classes with identical scores, scoring queries over a 16,000-chunk corpus about 1,470x faster than rank_bm25. | A | ✅ Holds up |
| [**LiteSearch (WebAssembly full-text search, against MiniSearch)**](otabekoff-litesearch.md) | Rust/WebAssembly port of MiniSearch with the same API and index format; 1.5x-5.5x faster on MiniSearch's own benchmarks, with a 3.3x-3.7x smaller index and a bigger bundle. | C | ✅ Holds up |
| [**SeekStorm (lexical search library and server)**](seekstorm-seekstorm.md) | Rust lexical and vector search engine that shards each index per core; 7-9x lower latency than single-threaded Lucene and tantivy in its own benchmark, much less per core. | A | 🟡 Holds up in part |
| [**Quickwit (log search engine on object storage)**](quickwit-oss-quickwit.md) | Log search engine on tantivy that searches straight from object storage; far faster than Loki on keyword search in its own test, level with Elasticsearch on ClickBench. | B | 🟡 Holds up in part |
| [**ParadeDB pg_search (BM25 full-text search extension for PostgreSQL)**](paradedb-paradedb.md) | Tantivy-based BM25 index inside Postgres; Neon measured 1.4x to 1,100x (median ~17x) faster queries than tuned GIN full-text search on 10M rows. | C | 🟡 Holds up in part |
| [**RISE (Rust inverted index library)**](angelosav-rise-rs.md) | Rust inverted-index library (PEF, BIC, block-max WAND/MaxScore); up to 2x faster than PISA on block-max MaxScore, but the C++ ds2i stays 10-20% faster on ranked OR, WAND and MaxScore. | C | 🟡 Holds up in part |
| [**simdphrase (AVX-512 phrase search, against Meilisearch)**](gab-menezes-simdphrase.md) | AVX-512 phrase-search index answering many phrase queries in microseconds; its '1600x faster than Meilisearch' discounts Meilisearch's time and compares different result sets. | C | 🟡 Holds up in part |
| [**PySubstringSearch (suffix-array substring search for Python, in Rust)**](intsights-pysubstringsearch.md) | A suffix-array substring index for Python whose 95-4100x over ripgrep compares indexed lookups with full scans, without the index build cost. | D | 🟡 Holds up in part |
| [**tantivy (full-text search library)**](quickwit-oss-tantivy.md) | Lucene-style full-text search library in Rust; its README claims 2x faster than Lucene, but the current runs of its own benchmark have Lucene 10 ahead on top-k. | A | ❌ Doesn't hold up |
