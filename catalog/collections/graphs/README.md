# Graph data structures and algorithms

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** petgraph.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**elk-rs (@openedges/elk-layout)**](openedges-elk-rs.md) | Rust port of the Eclipse Layout Kernel with an elkjs-compatible API: about 140x-185x faster than elkjs and 11x-15x faster than Java ELK on 26 layouts. | A | ✅ Holds up |
| [**graphrs (parallel betweenness and closeness centrality, against NetworkX, igraph and graph-tool)**](malcolmvr-graphrs.md) | NetworkX-style graph library in Rust whose Rayon-parallel centrality runs hundreds of times faster than NetworkX and about 12x faster than igraph on 16 vCPUs, a little behind graph-tool. | A | ✅ Holds up |
| [**rust-graph (all_pairs_dijkstra_path_length for Python, against NetworkX)**](deargen-rust-graph.md) | Single-function Rust replacement for NetworkX's all_pairs_dijkstra_path_length with a cutoff: 12-23x faster on three machines, about 7x of it without multithreading. | C | ✅ Holds up |
| [**Temporal Hypergraph Engine (hypergraph-engine-native, Rust temporal knowledge graph for RAG)**](divyansh151005-temporal-hypergraph-engine.md) | A Rust temporal hypergraph store for RAG that answers multi-hop as-of queries about 8x faster than the same filter in NetworkX, in its own committed benchmark. | C | ✅ Holds up |
| [**aph_disjoint_set (union-find with parallel unions)**](crates-io-crates-aph-disjoint-set.md) | Union-find whose parallel unions beat union-find and ena, while its serial path roughly ties union-find. | C | 🟡 Holds up in part |
| [**scene-graph (arena-backed scene graph)**](sanbox-irl-scene-graph.md) | Parent/child scene graph on a thunderdome arena that iterates about 1.4x faster than a petgraph DFS but adds and removes nodes 6x slower. | C | 🟡 Holds up in part |
| [**ultragraph (DeepCausality's CSR graph library)**](deepcausality-rs-deep-causality.md) | Graph library whose builder freezes into a dual CSR layout; up to 1,358x faster than its own petgraph-MatrixGraph predecessor, never compared with petgraph's list or CSR types. | C | 🟡 Holds up in part |
| [**webcola-wasm (WebCola graph layout with a Rust/WebAssembly core)**](ameobea-webcola.md) | Fork of the WebCola graph-layout library with its force computation in Rust/Wasm; 2x faster on the layout step in the author's profile, 'up to 4x' unbenchmarked. | C | 🟡 Holds up in part |
