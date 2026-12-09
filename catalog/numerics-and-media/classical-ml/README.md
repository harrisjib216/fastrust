# Classical machine learning (clustering, trees, regression)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** scikit-learn.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**betula-cluster (BETULA CF-tree clustering in Rust for Python)**](ilgrad-betula-cluster.md) | BIRCH-family clustering in Rust for Python: about 10x faster than scikit-learn KMeans and 33x faster than its Birch at a million points, at matching quality on most published datasets. | A | ✅ Holds up |
| [**femtocut (dense linear SVM with warm-start incremental updates)**](ealdent-femtocut.md) | Dense linear SVM that trains 3-5x faster than LIBLINEAR on small dense data and updates a model 23-26x faster than a LIBLINEAR retrain. | A | ✅ Holds up |
| [**biosphere (random forests, against scikit-learn)**](mlondschien-biosphere.md) | Random forests that presort features once: faster than scikit-learn at every size, from 7x on tiny data to 1.17x at 2M rows. | C | ✅ Holds up |
| [**kmedoids (FasterPAM k-medoids clustering)**](kno10-rust-kmedoids.md) | FasterPAM k-medoids in Rust (with a Python wrapper) that runs PAM 7x faster than scikit-learn-extra and FasterPAM 3x to 4x faster than the authors' Java original. | C | ✅ Holds up |
| [**Omikuji (Parabel/Bonsai extreme multi-label classifier)**](natlibfi-omikuji.md) | Rust reimplementation of Parabel and Bonsai extreme multi-label tree classifiers that trains 1.3-1.7x (Parabel) and 2.6-4.6x (Bonsai) faster on four cores at the same precision. | C | ✅ Holds up |
| [**Fwumious Wabbit (Vowpal Wabbit-compatible logistic regression and FFMs)**](outbrain-inc-fwumious-wabbit.md) | A Rust re-implementation of a slice of Vowpal Wabbit (logistic regression and field-aware factorization machines) that trains about 5x to 8x faster than VW 8.9.2 on its own benchmark. | A | 🟡 Holds up in part |
| [**hdbscan-rs (HDBSCAN density clustering)**](jasonlovesdoggo-hdbscan-rs.md) | HDBSCAN in Rust with scikit-learn-compatible labels; 3.3x to 126x faster than sklearn's single-threaded default on 4 cores, 1.2x to 3.4x faster than fast-hdbscan. | A | 🟡 Holds up in part |
| [**crfs (pure Rust port of CRFsuite tagging)**](messense-crfs-rs.md) | Pure Rust reader and Viterbi tagger for CRFsuite models; 579 vs 1185 ns per call on a toy model, where the C side pays for its binding's string conversions. | C | 🟡 Holds up in part |
| [**ferrolearn (Rust scikit-learn equivalent with Python bindings, against scikit-learn)**](dollspace-gay-ferrolearn.md) | Rust scikit-learn clone whose 1.4-9.8x geomeans lean on 50-row datasets; at 10,000 rows predict is mostly slower than scikit-learn, though iterative linear-model fits are 2-116x faster. | C | 🟡 Holds up in part |
| [**holomap (deterministic UMAP)**](mnmal-ai-holomap.md) | Seeded, bit-reproducible UMAP in pure Rust; its README times it at ~4.6 s against umap-learn's ~28 s on 1,000 points, with no published baseline harness. | C | 🟡 Holds up in part |
| [**OchreML (scikit-learn-compatible estimators in Rust)**](arufadesuwa-ochreml.md) | Rust reimplementation of 63 scikit-learn estimators; its 103x-over-sklearn headline is measured on datasets of a few hundred rows, where sklearn's Python overhead dominates. | C | 🟡 Holds up in part |
| [**Redwood (extremely randomized trees)**](mikebenfield-redwood.md) | 2018 extra-trees forest, 2x faster training and about 30x faster prediction than scikit-learn in one run, using half-precision features and AVX2. | C | 🟡 Holds up in part |
| [**varlingam-rs (LiNGAM causal discovery, against Python lingam)**](edy-os-varlingam-rs.md) | Rust rewrite of Python lingam's VarLiNGAM, DirectLiNGAM and RCD, claiming 15-50x speedups with no published benchmark code. | C | 🟡 Holds up in part |
| [**vtext**](rth-vtext.md) | Rust text vectorizers with Python bindings that built bag-of-words matrices 5x faster than scikit-learn 0.20 on one core. | C | 🟡 Holds up in part |
| [**boruta-rs (Rust Boruta feature selection with Python bindings, against BorutaPy and R Boruta)**](nurtal-borusta.md) | Rust Boruta feature selector claiming 2.4x over BorutaPy on one synthetic dataset, using a different importance measure that selects different features, with no published harness. | D | 🟡 Holds up in part |
| [**LeNLP (Rust-backed text vectorizers and FlashText for Python)**](raphaelsty-lenlp.md) | Rust CountVectorizer, TfidfVectorizer, BM25 and FlashText for Python; about 2x scikit-learn in its original charts, with the newer charts extrapolated rather than measured. | D | 🟡 Holds up in part |
| [**fast-umap (GPU parametric UMAP, against umap-rs)**](eugenehp-fast-map.md) | GPU parametric UMAP whose '4.7x faster than umap-rs' pits 50 GPU epochs against 200 CPU epochs plus a naive k-NN written into the benchmark. | C | ❌ Doesn't hold up |
| [**sklears (scikit-learn-compatible machine learning in Rust, against scikit-learn)**](cool-japan-sklears.md) | Rust scikit-learn clone whose 4-52x speedup table has no harness and is contradicted by its own README, which says parity with scikit-learn is still ongoing. | D | ❌ Doesn't hold up |
