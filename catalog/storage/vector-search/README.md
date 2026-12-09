# Vector similarity search

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** faiss or hnswlib through bindings (pgvector inside Postgres).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**SutraDB (embedded hybrid vector search engine)**](sam-codesai-sutradb.md) | An embedded Rust vector database (HNSW, BM25, sparse and ColBERT) that built 1.9x faster than ChromaDB and answered queries about 5x faster, filtered ones over 200x, on the same host. | A | ✅ Holds up |
| [**Qdrant (vector database server)**](qdrant-qdrant.md) | Rust vector database server; leads throughput in its own 2024 benchmark against Milvus, Weaviate, Elasticsearch and Redis, but competitors' later runs put Postgres and Milvus ahead. | B | 🟡 Holds up in part |
| [**arroy (Annoy-style ANN index on LMDB)**](meilisearch-arroy.md) | Rust port of Spotify's Annoy onto LMDB; built its trees 1.3-1.5x faster than Annoy and fit more vectors in RAM, but only build time was compared and Meilisearch has moved to hannoy. | C | 🟡 Holds up in part |
| [**fast-hnsw**](nataliyakosmyna-fast-hnsw.md) | Pure-Rust HNSW index that inserts and searches 1.4x to 3.7x faster than hnsw_rs single-threaded, at the cost of much lower recall than rust-cv's hnsw on larger high-dimensional sets. | C | 🟡 Holds up in part |
| [**turbovec (TurboQuant vector index)**](ryancodrai-turbovec.md) | In-process 2- and 4-bit quantized vector index (Google's TurboQuant); 3.8x-5.1x faster search than FAISS FastScan at 100K vectors, with no training step. | C | 🟡 Holds up in part |
| [**USearch (HNSW-style vector index, Rust bindings to a C++ core)**](unum-cloud-usearch.md) | Embeddable HNSW-style vector index with Rust bindings; its crate README claims 10x faster than FAISS, but the authors' 2026 reruns show 1.9-4.4x faster builds and level to 3.7x faster search. | C | 🟡 Holds up in part |
| [**vectX, formerly DistX (Qdrant-compatible vector database)**](antonellof-vectx.md) | Qdrant-API-compatible in-memory vector store; announced as 6.3x faster than Qdrant, but its own performance page shows identical numbers and Redis faster. | C | ❌ Doesn't hold up |
