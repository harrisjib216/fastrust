# Files and directories

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** std::fs and walkdir.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**io-uring (raw io_uring bindings, file reads)**](tokio-rs-io-uring.md) | Low-level io_uring bindings from the Tokio project; 35x a sync pread loop on queue-depth-128 O_DIRECT NVMe reads, slower than plain read() on cached files. | B | 🟡 Holds up in part |
| [**memmap2 (memory-mapped file reading)**](razrfalcon-memmap2-rs.md) | Memory-mapped files for Rust; in ripgrep's 2016 tests about 25-39% faster than buffered reads on one big file, 2.5-4.8x slower across thousands of small files. | B | 🟡 Holds up in part |
| [**jwalk (parallel directory walk)**](byron-jwalk.md) | Parallel, sorted, streaming directory walker on rayon; about 3.6x walkdir on deep trees with 8 threads, no faster on one thread. | C | 🟡 Holds up in part |
