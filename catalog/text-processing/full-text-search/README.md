# Full-text search

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md)</sub>

**The default:** Apache Lucene, usually through Elasticsearch, OpenSearch or Solr.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**infino (BM25 search over Parquet)**](infino-ai-infino.md) | Rust search library storing BM25 and vector indexes inside Parquet files; 1.9x to 2.4x faster than Lucene 10.6 on top-k in its own run of the search-benchmark-game. | A | ✅ Holds up |
| [**Quickwit (log search engine on object storage)**](quickwit-oss-quickwit.md) | Log search engine on tantivy that searches straight from object storage; far faster than Loki on keyword search in its own test, level with Elasticsearch on ClickBench. | B | 🟡 Holds up in part |
| [**tantivy (full-text search library)**](quickwit-oss-tantivy.md) | Lucene-style full-text search library in Rust; its README claims 2x faster than Lucene, but the current runs of its own benchmark have Lucene 10 ahead on top-k. | A | ❌ Doesn't hold up |
