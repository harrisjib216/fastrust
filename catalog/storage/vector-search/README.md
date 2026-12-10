# Vector similarity search

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** faiss or hnswlib through bindings (pgvector inside Postgres).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**kANNolo (approximate nearest neighbor search library)**](tuskanny-kannolo.md) | Modular Rust ANN library (HNSW, IVF, PQ, RaBitQ); in its authors' 2026 paper 2.2-2.8x hnswlib's throughput at 99% accuracy with half-size indexes, and IVF 1.2-4.1x faster than FAISS. | A | ✅ Holds up |
| [**SutraDB (embedded hybrid vector search engine)**](sam-codesai-sutradb.md) | An embedded Rust vector database (HNSW, BM25, sparse and ColBERT) that built 1.9x faster than ChromaDB and answered queries about 5x faster, filtered ones over 200x, on the same host. | A | ✅ Holds up |
| [**FastPlaid (multi-vector late-interaction search)**](lightonai-fast-plaid.md) | Rust/libtorch rewrite of the PLAID multi-vector (ColBERT) search engine, serving 1.7-6.5x the queries per second of the original on an H100. | C | ✅ Holds up |
| [**VecLite**](thealpha93-veclite.md) | Client-side vector search with a Rust/WASM SIMD flat index: about 4x faster than a plain JavaScript cosine loop at 10k-100k vectors. | C | ✅ Holds up |
| [**vxdb (in-process vector database with a Rust core, for Python)**](getmykhan-vxdb.md) | A small, dependency-free embedded vector DB in Rust that beats Chroma, Qdrant Edge and zvec on QPS at matched recall in its own M4 benchmark. | C | ✅ Holds up |
| [**wasm-similarity (Rust/WebAssembly vector distance functions for JavaScript)**](geoffsee-wasm-similarity.md) | Rust/WebAssembly cosine, Euclidean and Jaccard functions for JavaScript that run 1.3-2.1x faster than plain TypeScript or ml-distance on 3072-dimension Float64Arrays, and slower at 256. | C | ✅ Holds up |
| [**Qdrant (vector database server)**](qdrant-qdrant.md) | Rust vector database server; leads throughput in its own 2024 benchmark against Milvus, Weaviate, Elasticsearch and Redis, but competitors' later runs put Postgres and Milvus ahead. | B | 🟡 Holds up in part |
| [**USearch (HNSW-style vector index, Rust bindings to a C++ core)**](unum-cloud-usearch.md) | Embeddable HNSW-style vector index with Rust bindings; its crate README claims 10x faster than FAISS, but the authors' 2026 reruns show 1.9-4.4x faster builds and level to 3.7x faster search. | B | 🟡 Holds up in part |
| [**arroy (Annoy-style ANN index on LMDB)**](meilisearch-arroy.md) | Rust port of Spotify's Annoy onto LMDB; built its trees 1.3-1.5x faster than Annoy and fit more vectors in RAM, but only build time was compared and Meilisearch has moved to hannoy. | C | 🟡 Holds up in part |
| [**EdgeVec (HNSW vector search in WebAssembly)**](matte1782-edgevec.md) | Browser-side HNSW vector database in Rust/WASM; by its own table native hnswlib searches about 4x faster, and the 24x win is over a k-d tree library. | C | 🟡 Holds up in part |
| [**fast-hnsw**](nataliyakosmyna-fast-hnsw.md) | Pure-Rust HNSW index that inserts and searches 1.4x to 3.7x faster than hnsw_rs single-threaded, at the cost of much lower recall than rust-cv's hnsw on larger high-dimensional sets. | C | 🟡 Holds up in part |
| [**HaystackDB (binary-quantized, disk-backed vector database)**](carsonpo-haystackdb.md) | Rust vector database that brute-forces binary embeddings from disk; claims ~10x over a FAISS flat index, but the FAISS setup is unpublished. | C | 🟡 Holds up in part |
| [**mih-rs (multi-index hashing for Hamming search)**](kampersanda-mih-rs.md) | Multi-index hashing for exact Hamming-space neighbour search; its 19-94x lead over linear search is measured against a scan that allocates and fully sorts all 10 million distances per query. | C | 🟡 Holds up in part |
| [**TriviumDB (embedded vector, graph and document store)**](astrmira-triviumdb.md) | Embedded Rust vector/graph/document store; 6.67x pgvector's QPS on plain vector search and far lower latency under tight RAM caps, but slower on selective filters and hybrid queries. | C | 🟡 Holds up in part |
| [**turbovec (TurboQuant vector index)**](ryancodrai-turbovec.md) | In-process 2- and 4-bit quantized vector index (Google's TurboQuant); 3.8x-5.1x faster search than FAISS FastScan at 100K vectors, with no training step. | C | 🟡 Holds up in part |
| [**Chroma 1.0 (Rust core)**](chroma-core-chroma.md) | Open-source embedding database whose 1.0 release moved the core from Python to Rust; the vendor reports 3-5x faster local writes and queries. | D | 🟡 Holds up in part |
| [**imesde (in-memory streaming vector search, against Qdrant)**](imesde-imesde.md) | RAM-only, sharded brute-force vector search with ONNX embedding; its 8.8x over 'Qdrant' was measured against qdrant-client's Python local mode, not the Rust server. | C | ❌ Doesn't hold up |
| [**vectX, formerly DistX (Qdrant-compatible vector database)**](antonellof-vectx.md) | Qdrant-API-compatible in-memory vector store; announced as 6.3x faster than Qdrant, but its own performance page shows identical numbers and Redis faster. | C | ❌ Doesn't hold up |
