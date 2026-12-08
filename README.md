<h1 align="center">fastrust</h1>

<!-- fastrust:badges -->
<p align="center">
  <img alt="entries: 432" src="https://img.shields.io/badge/entries-432-2ea44f">
  <img alt="tier A: 159" src="https://img.shields.io/badge/tier_A-159-1f6feb">
  <img alt="categories: 88" src="https://img.shields.io/badge/categories-88-8250df">
  <img alt="claims rejected: 46" src="https://img.shields.io/badge/claims_rejected-46-cf222e">
  <img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-blue">
</p>
<!-- /fastrust:badges -->

<p align="center"><b>Find something faster than the default you reach for in Rust, along with the benchmark, the default it beats, and the catch.</b></p>

**fastrust** is a catalog of Rust crates, standard-library changes and build settings that claim to be faster than
the defaults Rust developers use: serde_json, std's HashMap and its SipHash hasher, Mutex, mpsc, Tokio, the system
allocator, flate2, reqwest, the default linker, `cargo build` and others. Every entry names what it beats, quotes the
published numbers, grades how far those numbers can be trusted, and says what goes wrong if you adopt it. Claims that
don't hold up stay in the catalog, marked as rejected, because knowing what not to switch to is half the value.

It is the Rust edition of [fastplusplus](https://github.com/harrisjib216/fastplusplus) (C++) and
[fastswift](https://github.com/harrisjib216/fastswift) (Swift).

<!-- fastrust:stats -->
**432 entries** across **88 categories** in **10 domains** · 159 tier A · 93 tier B · 138 tier C · 42 tier D · 117 hold up · 269 hold up in part · 46 rejected
<!-- /fastrust:stats -->

## Find something faster

<!-- fastrust:index -->
| Domain | Entries | Categories |
|---|--:|---|
| [**Data formats**](catalog/data-formats/README.md) | 77 | [JSON](catalog/data-formats/json/README.md) 8 · [Binary serialization](catalog/data-formats/binary-serialization/README.md) 21 · [Base64, hex and encoding](catalog/data-formats/base64-and-encoding/README.md) 12 · [Numbers to and from text](catalog/data-formats/numbers-to-and-from-text/README.md) 12 · [Parsers and CSV](catalog/data-formats/parsers-and-csv/README.md) 8 · [Dates and times](catalog/data-formats/dates-and-times/README.md) 4 · [YAML and TOML](catalog/data-formats/yaml-and-toml/README.md) 2 · [HTML and Markdown](catalog/data-formats/html-and-markdown/README.md) 4 · [Schema validation](catalog/data-formats/schema-validation/README.md) 1 · [JSON querying (jq filters and JSONPath)](catalog/data-formats/json-querying/README.md) 1 · [Arrow and Parquet](catalog/data-formats/columnar-data/README.md) 4 |
| [**Collections**](catalog/collections/README.md) | 58 | [Hashers for maps and sets](catalog/collections/hashers/README.md) 7 · [Maps and sets](catalog/collections/maps-and-sets/README.md) 7 · [Small vectors and strings](catalog/collections/small-vectors-and-strings/README.md) 14 · [Sorting and searching](catalog/collections/sorting-and-searching/README.md) 12 · [Concurrent maps](catalog/collections/concurrent-maps/README.md) 6 · [Bloom filters and sketches](catalog/collections/probabilistic-filters/README.md) 2 · [Priority queues](catalog/collections/priority-queues/README.md) 3 · [Bitsets and bit vectors](catalog/collections/bitsets/README.md) 1 · [Persistent collections](catalog/collections/persistent-collections/README.md) 2 · [Entity component systems](catalog/collections/ecs/README.md) 4 |
| [**Concurrency and runtime**](catalog/concurrency-and-runtime/README.md) | 51 | [Locks](catalog/concurrency-and-runtime/locks/README.md) 4 · [Channels](catalog/concurrency-and-runtime/channels/README.md) 9 · [Concurrent and work-stealing queues](catalog/concurrency-and-runtime/concurrent-queues/README.md) 3 · [Thread pools](catalog/concurrency-and-runtime/thread-pools/README.md) 1 · [Async runtimes](catalog/concurrency-and-runtime/async-runtimes/README.md) 5 · [Data parallelism](catalog/concurrency-and-runtime/parallelism/README.md) 4 · [Lazy statics and one-time init](catalog/concurrency-and-runtime/lazy-and-once/README.md) 1 · [Object pools and concurrent slabs](catalog/concurrency-and-runtime/object-pools/README.md) 3 · [WebAssembly runtimes](catalog/concurrency-and-runtime/wasm-runtimes/README.md) 4 · [Embedded scripting](catalog/concurrency-and-runtime/embedded-scripting/README.md) 6 · [Async combinators](catalog/concurrency-and-runtime/async-utilities/README.md) 1 · [Clocks and timers](catalog/concurrency-and-runtime/clocks-and-timers/README.md) 2 · [Memory allocators](catalog/concurrency-and-runtime/allocators/README.md) 8 |
| [**Text processing**](catalog/text-processing/README.md) | 36 | [Regular expressions](catalog/text-processing/regex/README.md) 5 · [String and byte search](catalog/text-processing/string-search/README.md) 9 · [UTF-8 and Unicode](catalog/text-processing/utf8-and-unicode/README.md) 8 · [Glob and path matching](catalog/text-processing/glob-and-path-matching/README.md) 1 · [String similarity and fuzzy matching](catalog/text-processing/string-similarity/README.md) 6 · [Ropes and text buffers](catalog/text-processing/ropes/README.md) 2 · [Diffing](catalog/text-processing/diffing/README.md) 1 · [CRDTs for collaborative text](catalog/text-processing/crdts/README.md) 2 · [Full-text search](catalog/text-processing/full-text-search/README.md) 2 |
| [**Crypto and hashing**](catalog/crypto-and-hashing/README.md) | 23 | [Cryptographic hashes and ciphers](catalog/crypto-and-hashing/crypto-hashes-and-ciphers/README.md) 12 · [Checksums and fast hashes](catalog/crypto-and-hashing/checksums-and-fast-hashes/README.md) 7 · [Random numbers](catalog/crypto-and-hashing/random-numbers/README.md) 4 |
| [**Compression**](catalog/compression/README.md) | 16 | [Deflate, zlib and gzip](catalog/compression/deflate-and-gzip/README.md) 6 · [Zstandard, LZ4, Snappy and Brotli](catalog/compression/other-codecs/README.md) 7 · [Archives (zip, tar)](catalog/compression/archives/README.md) 1 · [Integer and float compression](catalog/compression/numeric-compression/README.md) 2 |
| [**Storage**](catalog/storage/README.md) | 36 | [Embedded databases](catalog/storage/embedded-databases/README.md) 12 · [Dataframes and query engines](catalog/storage/query-engines/README.md) 6 · [SQL drivers and ORMs](catalog/storage/sql-drivers/README.md) 5 · [Connection pools](catalog/storage/connection-pools/README.md) 2 · [Redis, Cassandra and message-queue clients](catalog/storage/datastore-clients/README.md) 4 · [In-memory caches](catalog/storage/caches/README.md) 4 · [Files and directories](catalog/storage/files-and-directories/README.md) 3 |
| [**Server and networking**](catalog/server-and-networking/README.md) | 42 | [Web frameworks](catalog/server-and-networking/web-frameworks/README.md) 8 · [HTTP clients](catalog/server-and-networking/http-clients/README.md) 2 · [Protocol Buffers and RPC](catalog/server-and-networking/protobuf-and-rpc/README.md) 5 · [TLS](catalog/server-and-networking/tls/README.md) 2 · [Logging and tracing](catalog/server-and-networking/logging-and-tracing/README.md) 6 · [WebSockets](catalog/server-and-networking/websockets/README.md) 3 · [HTTP, DNS and wire-protocol parsing](catalog/server-and-networking/protocol-parsing/README.md) 4 · [Packet parsing, capture and eBPF](catalog/server-and-networking/packet-processing/README.md) 2 · [Metrics](catalog/server-and-networking/metrics/README.md) 2 · [HTML templates](catalog/server-and-networking/templates/README.md) 5 · [Proxies, load balancers and web servers](catalog/server-and-networking/proxies/README.md) 3 |
| [**Numerics and media**](catalog/numerics-and-media/README.md) | 56 | [Linear algebra](catalog/numerics-and-media/linear-algebra/README.md) 5 · [SIMD](catalog/numerics-and-media/simd/README.md) 3 · [Elementary math functions](catalog/numerics-and-media/math-functions/README.md) 3 · [FFT and signal processing](catalog/numerics-and-media/fft-and-dsp/README.md) 3 · [ML inference and tokenizers](catalog/numerics-and-media/ml-inference/README.md) 5 · [Images](catalog/numerics-and-media/images/README.md) 15 · [Big integers and decimals](catalog/numerics-and-media/big-numbers/README.md) 5 · [Audio](catalog/numerics-and-media/audio/README.md) 3 · [Video codecs](catalog/numerics-and-media/video/README.md) 1 · [Physics engines](catalog/numerics-and-media/physics/README.md) 2 · [Spatial indexes](catalog/numerics-and-media/spatial-indexes/README.md) 2 · [Polygon clipping and triangulation](catalog/numerics-and-media/computational-geometry/README.md) 3 · [2D graphics and font rendering](catalog/numerics-and-media/graphics-and-fonts/README.md) 5 · [UI layout](catalog/numerics-and-media/ui-layout/README.md) 1 |
| [**Build and tooling**](catalog/tooling/README.md) | 37 | [Linkers](catalog/tooling/linkers/README.md) 6 · [Compile times](catalog/tooling/compile-times/README.md) 12 · [Build settings for faster binaries](catalog/tooling/runtime-build-settings/README.md) 6 · [Test runners and build caching](catalog/tooling/test-runners-and-caching/README.md) 3 · [Developer tools (coverage, spell checking, Cargo subcommands)](catalog/tooling/developer-tools/README.md) 2 · [Language tooling (parsers, compilers, formatters, bundlers)](catalog/tooling/language-tooling/README.md) 8 |
<!-- /fastrust:index -->

Browse everything from the [catalog index](catalog/README.md), or query the export,
[`catalog/catalog.jsonl`](catalog/catalog.jsonl) (one entry per line, [schema](docs/schema.md)).

## Highlights

The strongest entry in each domain whose claim holds up as stated.

<!-- fastrust:featured -->
| Need faster… | Pick | What it is | Tier |
|---|---|---|:-:|
| [Binary serialization](catalog/data-formats/binary-serialization/README.md) | [**rkyv (zero-copy deserialization)**](catalog/data-formats/binary-serialization/rkyv-rkyv.md) | Zero-copy archive format: reads data in place in nanoseconds instead of deserializing, and serializes plain-data arrays 35x faster than bincode 1.3. | **A** |
| [Concurrent maps](catalog/collections/concurrent-maps/README.md) | [**DashMap (sharded RwLock hash map)**](catalog/collections/concurrent-maps/xacrimon-dashmap.md) | Sharded concurrent HashMap with a HashMap-like &self API; scales far past RwLock<HashMap> under contention but is slower single-threaded. | **A** |
| [Memory allocators](catalog/concurrency-and-runtime/allocators/README.md) | [**snmalloc-rs (snmalloc global allocator)**](catalog/concurrency-and-runtime/allocators/microsoft-snmalloc.md) | Rust bindings for Microsoft's message-passing allocator; 7.2x faster than glibc on cross-thread frees and 4-18% faster on real programs. | **A** |
| [UTF-8 and Unicode](catalog/text-processing/utf8-and-unicode/README.md) | [**simdutf8 (SIMD UTF-8 validation)**](catalog/text-processing/utf8-and-unicode/rusticstuff-simdutf8.md) | SIMD drop-in for std::str::from_utf8: up to 23x faster on valid non-ASCII text and up to 4x on ASCII for inputs of 64 bytes or more. | **A** |
| [Cryptographic hashes and ciphers](catalog/crypto-and-hashing/crypto-hashes-and-ciphers/README.md) | [**dryoc (pure-Rust libsodium-compatible crypto with SIMD and asm! kernels)**](catalog/crypto-and-hashing/crypto-hashes-and-ciphers/brndnmtthws-dryoc.md) | Pure-Rust libsodium replacement: 2.7x libsodium's secretbox and 4.3x its Poly1305 throughput on a Xeon 6975P-C, measured in the same binary. | **A** |
| [Deflate, zlib and gzip](catalog/compression/deflate-and-gzip/README.md) | [**zlib-rs (flate2 zlib-rs backend)**](catalog/compression/deflate-and-gzip/trifectatechfoundation-zlib-rs.md) | Rust port of zlib-ng as a flate2 backend; inflates about 1.3x and deflates 1.9x to 2.6x faster than flate2's default miniz_oxide. | **A** |
| [SQL drivers and ORMs](catalog/storage/sql-drivers/README.md) | [**rusqlite (synchronous SQLite driver)**](catalog/storage/sql-drivers/rusqlite-rusqlite.md) | Synchronous SQLite bindings; queries ran 11x to 49x faster than sqlx's async SQLite driver in Diesel's nightly suite. | **A** |
| [Metrics](catalog/server-and-networking/metrics/README.md) | [**fastmetrics (OpenMetrics/Prometheus client)**](catalog/server-and-networking/metrics/koushiro-fastmetrics.md) | OpenMetrics/Prometheus client that encodes scrapes 3.3x faster than the prometheus crate and 1.8x faster than prometheus-client in its own benchmark; updates tie. | **A** |
| [Images](catalog/numerics-and-media/images/README.md) | [**fast_image_resize (SIMD image resizing)**](catalog/numerics-and-media/images/cykooz-fast-image-resize.md) | SIMD image resizer that downsizes 5-27x faster than the image crate's resize, depending on filter, pixel format and CPU. | **A** |
| [Linkers](catalog/tooling/linkers/README.md) | [**mold (ELF linker)**](catalog/tooling/linkers/rui314-mold.md) | Parallel ELF linker by lld's original author; links large programs several times faster than lld and far faster than GNU ld. | **A** |
<!-- /fastrust:featured -->

## The default caught up

Rust's standard library and toolchain keep absorbing the crates that beat them. A crate that was twice as fast as std
in 2019 may be running the same algorithm as std today, so every entry records when, and against which version, it
was measured.

- **Locks.** [parking_lot](catalog/concurrency-and-runtime/locks/amanieu-parking-lot.md) was 1.5x faster than std's
  Mutex uncontended and up to 5x contended, when std wrapped pthread mutexes. Rust 1.62
  [moved std's locks to futexes](catalog/concurrency-and-runtime/locks/std-sync-mutex.md) on Linux, and three
  lock-bench runs since have parking_lot 3.6x to 11x *slower* under extreme contention.
- **Channels.** Rust 1.67 [replaced std's mpsc](catalog/concurrency-and-runtime/channels/std-sync-mpsc.md) with a
  copy of [crossbeam-channel](catalog/concurrency-and-runtime/channels/crossbeam-rs-crossbeam-crossbeam-channel.md).
  What crossbeam still adds is features, not speed, and [flume](catalog/concurrency-and-runtime/channels/zesterer-flume.md)'s
  "always faster than std::sync::mpsc" was charted against the old one.
- **Hash maps.** [hashbrown](catalog/collections/maps-and-sets/rust-lang-hashbrown.md) has been
  [std's HashMap](catalog/collections/maps-and-sets/std-collections-hashmap.md) since Rust 1.36. Its README's "around
  2x faster" is against the table std had before that. The difference left is the hasher: hashbrown defaults to
  [foldhash](catalog/collections/hashers/orlp-foldhash.md), about 4.6x to 5x faster than std's SipHash in
  hashing-heavy benchmarks, without SipHash's resistance to HashDoS.
- **Sorting.** Rust 1.81 made [`sort`](catalog/collections/sorting-and-searching/std-slice-sort.md) driftsort and
  [`sort_unstable`](catalog/collections/sorting-and-searching/std-slice-sort-unstable.md) ipnsort, which narrows
  the leads [glidesort](catalog/collections/sorting-and-searching/orlp-glidesort.md) and radix sorts published
  against the old ones.
- **Float parsing.** [fast-float](catalog/data-formats/numbers-to-and-from-text/aldanor-fast-float-rust.md) was 2x to
  8x faster than `str::parse` on Rust 1.49. Rust 1.55 merged its algorithm into std, which now trails it by
  1.02x to 1.29x and beats it on large integer-valued floats.
- **Linking.** Since Rust 1.90, [rustc links with lld](catalog/tooling/linkers/rustc-lld-default-linux.md) on
  x86_64 Linux. On macOS, Apple's ld-prime is faster than [lld](catalog/tooling/linkers/llvm-llvm-project-lld-macho.md),
  so the alternative linkers that beat Apple's old ld64 no longer help there.
- **JPEG.** The [image crate](catalog/numerics-and-media/images/image-rs-image-zune-jpeg-decoder.md) has decoded JPEG
  with zune-jpeg since 0.25, so adding [zune-jpeg](catalog/numerics-and-media/images/etemesi254-zune-image-zune-jpeg.md)
  yourself no longer beats the default.
- **PNG.** The image crate's own [png decoder](catalog/numerics-and-media/images/image-rs-image-png.md) 0.18 now
  decodes faster on average than libpng, spng and [zune-png](catalog/numerics-and-media/images/etemesi254-zune-image-zune-png.md)
  across a 2,848-image corpus, so [spng](catalog/numerics-and-media/images/aloucks-spng-rs.md)'s "3-5x faster than
  png" no longer holds.
- **Big integers.** In bigint-benchmark-rs, num-bigint 0.5 is now level with or slightly ahead of
  [ibig](catalog/numerics-and-media/big-numbers/tczajka-ibig.md), which was 23x faster than num-bigint 0.4 at
  computing 10 million digits of e.
- **gRPC.** [grpcio](catalog/server-and-networking/protobuf-and-rpc/tikv-grpc-rs.md), the binding to gRPC's C core,
  led tonic 0.4 by 1.17x to 1.47x in grpc_bench's 2021 run. A year later tonic 0.7 was level with it on 2 and 3
  CPUs and ahead on 1, using less memory.
- **TOML.** [toml 0.9](catalog/data-formats/yaml-and-toml/toml-rs-toml.md) parses about 1.7x faster than the
  toml_edit path toml 0.6 to 0.8 used, though only about 1.1x with default features.
- **Full-text search.** [tantivy](catalog/text-processing/full-text-search/quickwit-oss-tantivy.md)'s "approximately
  2x faster than Lucene" held against Lucene 9.6 in 2023. In its own maintainers' May 2026 run, Lucene 10.4 is 1.06x
  to 1.41x faster on four of five query types.

Every change to Rust's own defaults in the catalog, newest release first:

<!-- fastrust:caught-up -->
| Release | Change | What it does | Tier |
|---|---|---|:-:|
| 1.90 | [**rust-lld as the default linker on x86_64 Linux (Rust 1.90)**](catalog/tooling/linkers/rustc-lld-default-linux.md) | Since Rust 1.90, rustc links x86_64 Linux programs with its bundled lld instead of GNU ld, which cuts link time several-fold. | B |
| 1.85 | [**Merged doctests in the Rust 2024 edition (Rust 1.85)**](catalog/tooling/test-runners-and-caching/rustc-rustdoc-merged-doctests.md) | Since Rust 1.85, rustdoc builds a 2024-edition crate's doctests into one executable instead of one per example, cutting doctest time 3x to 39x in its author's runs. | B |
| 1.81 | [**std slice::sort (driftsort, Rust 1.81)**](catalog/collections/sorting-and-searching/std-slice-sort.md) | Since Rust 1.81, slice::sort is driftsort: about 2.4x faster on random u64 and far faster on inputs with many duplicates. | A |
| 1.81 | [**std slice::sort_unstable (ipnsort, Rust 1.81)**](catalog/collections/sorting-and-searching/std-slice-sort-unstable.md) | Since Rust 1.81, slice::sort_unstable is ipnsort: a faster, smaller pdqsort successor with a sorting-network small-sort. | A |
| 1.70 | [**Cargo's sparse registry protocol for crates.io (default since Rust 1.70)**](catalog/tooling/compile-times/rustc-cargo-sparse-registry.md) | Since Rust 1.70, Cargo fetches only the crates.io index files a project needs over HTTPS instead of cloning the whole git index, cutting cold index updates from minutes to seconds. | B |
| 1.67 | [**std str::contains SSE2 fast path for short needles (Rust 1.67)**](catalog/text-processing/string-search/std-str-contains-sse2.md) | Rust 1.67 made str::contains with short needles 6x to 9x faster in long-haystack benchmarks on x86_64 by replacing Two-Way with an SSE2 scan. | B |
| 1.67 | [**std::sync::mpsc (crossbeam-channel implementation, Rust 1.67)**](catalog/concurrency-and-runtime/channels/std-sync-mpsc.md) | Since Rust 1.67 std::sync::mpsc wraps a copy of crossbeam-channel, closing most of the gap that made crossbeam the default recommendation. | D |
| 1.65 | [**MIR inlining in optimized builds (Rust 1.65)**](catalog/tooling/compile-times/rustc-mir-inlining.md) | Since Rust 1.65, rustc inlines small functions in MIR before handing code to LLVM, making optimized builds of real-world crates 3-10% faster to compile. | B |
| 1.62 | [**std::sync::Mutex and RwLock (futex-based, Rust 1.62)**](catalog/concurrency-and-runtime/locks/std-sync-mutex.md) | Since Rust 1.62 std's Mutex, RwLock and Condvar on Linux are futex-based; the Mutex ran 2-4x faster than the pthread one it replaced in lock-bench. | B |
| 1.60 | [**std str::chars().count() word-at-a-time counting (Rust 1.60)**](catalog/text-processing/utf8-and-unicode/std-str-chars-count.md) | Rust 1.60 made str::chars().count() about 4x to 5x faster on medium and large strings by counting a machine word at a time. | B |
| 1.55 | [**std float parsing (Eisel-Lemire, Rust 1.55)**](catalog/data-formats/numbers-to-and-from-text/std-num-f64-from-str.md) | Since Rust 1.55, str::parse::<f64> uses Eisel-Lemire and runs within about 1.2x of fast-float, down from 7x-8x behind. | A |
| 1.45 | [**Bitcode-only rlibs for LTO builds, no bitcode otherwise (Rust 1.45-1.46)**](catalog/tooling/compile-times/rustc-lto-bitcode-only-rlibs.md) | Since Rust 1.45-1.46, Cargo skips codegen for libraries used only by LTO and skips bitcode otherwise: LTO builds 4-20% faster, smaller target dirs. | B |
| 1.45 | [**std Vec growth skips capacities 1 and 2 (Rust 1.45)**](catalog/collections/small-vectors-and-strings/std-vec-min-non-zero-cap.md) | Since Rust 1.45, a Vec grown by push starts at capacity 4 (8 for bytes) instead of 1, removing two reallocations for small Vecs. | B |
| 1.38 | [**Pipelined compilation in Cargo (Rust 1.38)**](catalog/tooling/compile-times/rustc-pipelined-compilation.md) | Since Rust 1.38, Cargo starts compiling a crate as soon as its dependencies' metadata is ready, not after they finish. | B |
| 1.36 | [**std HashMap and HashSet (hashbrown SwissTable, Rust 1.36)**](catalog/collections/maps-and-sets/std-collections-hashmap.md) | Since Rust 1.36, std's HashMap is the hashbrown SwissTable, about 2x faster on lookups than the old Robin Hood table with the same hasher. | C |
| 1.24 | [**Incremental compilation (default in dev builds since Rust 1.24)**](catalog/tooling/compile-times/rustc-incremental-default.md) | rustc reuses cached work from the last build of a crate; a no-change rebuild took 10-22% of a full one in 2016 tests. Default in dev since 1.24, off in CI since 1.99. | B |
| 1.24 | [**std str::find(char) and [u8]::contains via memchr (Rust 1.24)**](catalog/text-processing/string-search/std-str-find-char-memchr.md) | Since Rust 1.24, str::find(char) and [u8]::contains scan with core's word-at-a-time memchr; claimed 10x and 3x faster, with no benchmark published. | C |
<!-- /fastrust:caught-up -->

## Claims that don't hold up

<!-- fastrust:rejected -->
| Claim | Why it doesn't hold up |
|---|---|
| [**arrow-rs `simd` feature (hand-written packed_simd arithmetic kernels)**](catalog/numerics-and-media/simd/apache-arrow-rs-simd-feature.md) | Arrow's own measurements showed the scalar, auto-vectorized add, subtract and multiply kernels running 1.5x to 2.1x faster than its explicit SIMD versions, so the project deleted them in 2022 and removed the whole simd feature in December 2023. Explicit SIMD kept a lead only for checked division, where the scalar loop has a branch per element. |
| [**arrow2 and parquet2 (Parquet reading and writing)**](catalog/data-formats/columnar-data/jorgecarleitao-arrow2.md) | The 5-10x read and 3-10x write claims (10-20x in earlier READMEs) were made in 2021 against arrow-rs 6, and the only results behind them were charts in a Google spreadsheet that has since been deleted. arrow-rs then rewrote its Parquet reader (up to 60x faster in some cases by arrow 9.0, nested types 30% faster by 16.0), arrow2 has been unmaintained since January 2024, and polars carries on as a fork. No published head-to-head shows arrow2 ahead of a current arrow-rs. |
| [**Aya (pure-Rust eBPF library)**](catalog/server-and-networking/packet-processing/aya-rs-aya.md) | Aya makes no runtime speed claim of its own (its pitch is no C toolchain and fast builds), and the one published comparison with libbpf, an independent study, finds it no faster. With Tokio and epoll (AyaAsync) it is at parity: 0.96x and 1.01x libbpf's FIO write throughput under the two event-streaming tools, 1.06x its CPU on rw-tracer and a few points fewer events captured; the synchronous busy-polling variant (AyaSync) used 1.98x libbpf's CPU on rw-tracer and left 0.89x its throughput under rw-tracer-all (derived from page data). Under the write-only workload both Aya variants also used about 14 to 18 MiB more memory than libbpf. |
| [**borsh (Binary Object Representation Serializer for Hashing)**](catalog/data-formats/binary-serialization/near-borsh-rs.md) | borsh.io says skipping serde makes borsh faster than bincode in some cases. In the independent 2026-08-07 run borsh 1.8.0 was within 11% of bincode 1.3.3 everywhere: slower on log and mesh, and 4%-7% faster only on minecraft_savedata. That is not a measurable speed advantage; borsh's real selling point is a canonical, hash-stable encoding. |
| [**brotli (rust-brotli, pure-Rust Brotli)**](catalog/compression/other-codecs/dropbox-rust-brotli.md) | rust-brotli has never been measured faster than the C library. Dropbox's own 2016 numbers put its decompressor at 72% of C's speed (82% with an unsafe build), and a 2026 chart from a competing Rust codec shows rust-brotli 8.0.4 taking about 2.4x C's compress time and about 3x its decompress time at quality 0-5. |
| [**cgmath (computer graphics math)**](catalog/numerics-and-media/linear-algebra/rustgd-cgmath.md) | cgmath's speed story is dimension-specific types and a SIMD path that only builds on a pre-1.33 nightly. In mathbench it is 17x faster than nalgebra on 4x4 determinant and about even on 4x4 multiply, 4x4 inverse and ray-sphere tests, but 1.8x to 3.2x slower on 3x3 inverse, 3x3 multiply, matrix-vector products and point and vector transforms. It is not a faster choice than the default. |
| [**charset-normalizer-rs (encoding detection)**](catalog/text-processing/utf8-and-unicode/nickspring-charset-normalizer-rs.md) | The README's 2023 claim is 4 times faster than the mypyc build of the Python original: 1.5 ms against 8 ms mean per file. The Python project's own November 2026 table reports 0.4 ms mean and 0.2 ms median per file, well under the Rust port's 1.5 ms and 0.7 ms, and the Rust numbers have not been refreshed since 2023. No same-machine comparison exists, but the baseline the claim beat is gone. Against the Rust detectors it is level with chardetng (1.5 vs 1.6 ms mean) and slower than chardet at the median and the tail. |
| [**ciborium (CBOR through serde)**](catalog/data-formats/binary-serialization/enarx-ciborium.md) | CBOR is often picked as a faster "binary JSON", but ciborium is not faster than serde_json: in the independent 2026-11-05 run ciborium 0.2.2 deserialized 1.12x-1.60x slower than serde_json 1.0.154 on all four datasets and serialized between 1.03x slower and 1.58x faster. The output is 1.30x-2.00x smaller, but the speed case for CBOR holds only with other crates (serde_cbor, cbor4ii, minicbor). |
| [**deadpool (async object and connection pool)**](catalog/storage/connection-pools/deadpool-rs-deadpool.md) | deadpool's README says 'Deadpool is fast' and publishes no numbers. The only published comparison, a January 2022 suite by the author of the competing qp pool, had deadpool 0.9.2 taking 2.2x to 3.9x longer than bb8 0.7.1 to hand out pooled objects to 16 to 256 tasks, and within 5% of bb8 once each checkout ran a PostgreSQL query. It was about 4x faster than r2d2 and 10x faster than mobc in the Postgres run, but not faster than the async default. |
| [**DLHN (schemaless binary format, serde implementation)**](catalog/data-formats/binary-serialization/otake84-dlhn.md) | "Blazing fast" doesn't hold in the benchmark its README links to: in the 2026-08-07 run dlhn 0.1.7 was 1.15x-1.26x slower to serialize and 1.27x-1.76x slower to deserialize than bincode 1.3.3 on every dataset. Only the size claim holds (1.4x-1.6x smaller), and postcard produced the same log size faster. |
| [**fast-float (Eisel-Lemire float parsing)**](catalog/data-formats/numbers-to-and-from-text/aldanor-fast-float-rust.md) | The 2-8x lead over from_str was measured on Rust 1.49. Rust 1.55 merged a port of this crate's algorithm into std, and on Rust 1.81 and 1.83 fast-float is only 1.02x-1.29x faster on five datasets and 1.32x-1.60x slower than std on large integer-valued floats. The crate is abandoned with two RustSec advisories; fast-float2 is the patched fork for byte-slice and partial parsing. |
| [**fred (async Redis and Valkey client)**](catalog/storage/datastore-clients/aembke-fred-rs.md) | fred's only published comparison with redis-rs, in its own benchmark README, had the two level without pipelining (159,248 vs 159,787 INCR/s) and fred 10.6x ahead with auto-pipelining. That gap is pipelining against a bb8 pool that gives each task exclusive use of a connection, which switches off the cross-task pipelining redis-rs's MultiplexedConnection does when one connection is cloned and shared, as redis-rs's README recommends. A later revision paired fred with non-multiplexed redis-rs connections, and fred 10.0 deleted the comparison. No like-for-like run was published. |
| [**grpcio (gRPC-rs, Rust bindings to gRPC's C core)**](catalog/server-and-networking/protobuf-and-rpc/tikv-grpc-rs.md) | grpcio wraps the C core of the official gRPC implementation, and in April 2021 grpc_bench did measure it ahead of tonic 0.4: 1.17x on one server CPU and 1.29x to 1.47x on two and three. By the last run grpc_bench published in its wiki (April 2022, tonic 0.7) the lead was gone: grpcio was 12% slower than tonic on one CPU, 1% ahead on two and 7% ahead on three, with up to twice tonic's memory. tonic's single-threaded build beat grpcio by 1.34x on one CPU. |
| [**ibig (pure-Rust big integers, 0.3.6)**](catalog/numerics-and-media/big-numbers/tczajka-ibig.md) | ibig's README points to its author's benchmark for its 'good performance'. In the 2024 run of that benchmark ibig 0.3.6 was 23x faster than num-bigint 0.4.6 on 10 million digits of e, but num-bigint 0.5.1 (July 2026) is now faster than ibig on four of six tasks, ties on one and trails by 4% on the last. ibig keeps clear leads only on decimal parsing and factoring in dashu's report, where dashu, its maintained fork, is faster still. ibig has had no release since 2022, and its main branch is a ground-up rewrite. |
| [**int_hash (pass-through integer hasher, every release yanked)**](catalog/collections/hashers/alexheretic-int-hash.md) | The README promised the fastest option for integer key hashmaps, and its 2018 table had it 1.23-9.61x faster than SipHash on random keys and up to 21.6x on sequential ones. Against FxHash, the hasher it falls back on for larger keys, it was 0.95-1.29x on random keys, a tie. The author then wrote that it does not clearly surpass fx-hash, recommended rustc-hash instead, and every release is now yanked. |
| [**json-rust (json crate, DOM parser)**](catalog/data-formats/json/maciejhirsz-json-rust.md) | The README says it can even outperform parsing to structs, but in the benchmark it links (2021 run) json-rust DOM parsing at 390-520 MB/s was slower than serde_json struct parsing at 550-710 MB/s on all three files. Its lead over serde_json's Value was real but is five years old, and the crate has had no release since 2020, carries an unmaintained advisory with an open soundness report, and was dropped from that benchmark in 2023. |
| [**Koto (embedded scripting language)**](catalog/concurrency-and-runtime/embedded-scripting/koto-lang-koto.md) | Koto's docs claim 'similar performance to other embedded scripting languages for Rust' and cite script-bench-rs. In that suite's October 2026 run Koto 0.16.1 took 49.33 ms to build and sort 10,000 Rust objects, 3.2x slower than Lua 5.5 through mlua (15.47 ms) and 4.2x slower than Luau (11.82 ms); it beat boa (1.6x) and Rhai (2.3x) and trailed rquickjs (1.36x). The June 2025 run gives the same picture, 3.0x slower than Lua 5.4. 'Similar' holds against the other pure-Rust interpreters, not against the default. |
| [**LLVM lld for macOS (ld64.lld)**](catalog/tooling/linkers/llvm-llvm-project-lld-macho.md) | An older Chromium doc (2021 or earlier) reported lld 4x faster than Apple's old ld64, but Apple replaced ld64 with ld-prime in Xcode 15. Chromium's current docs say ld-prime is faster than lld for local arm64 macOS builds, by up to 4-6x, and Bevy's build config now keeps the default macOS linker for the same reason. |
| [**lockfree (queue, stack, map and channels)**](catalog/concurrency-and-runtime/concurrent-queues/gitlab-com-bzim-lockfree.md) | The crate's own 2018 benchmarks show its queue and stack slower than a Mutex<VecDeque> at every thread count from 1 to 16, and its SPSC channel about 4x slower than std::sync::mpsc; the author's verdict is "there is a lot to improve". The map is faster than Mutex<HashMap> for concurrent gets. An independent 2025 benchmark in lfqueue's README has the queue at about half the speed of Mutex<VecDeque> under heavy contention. No release since 2018, and RUSTSEC-2026-0284 reports unsound code with no fix. |
| [**lzma-rs (pure-Rust LZMA/xz decoder)**](catalog/compression/other-codecs/gendx-lzma-rs.md) | In an independent 2026 run on three CPUs, lzma-rs decompressed 3.5x to 4.1x slower than xz2's C liblzma. Its compression only looks faster because its encoder emits byte literals and stops at a 2.11 ratio against liblzma's 4.82. |
| [**nachricht (nachricht-serde self-describing binary format)**](catalog/data-formats/binary-serialization/yasammez-nachricht.md) | The README lists "serialize and deserialize fast" as a goal, but in the independent 2026-08-07 run nachricht-serde 0.4.0 serialized 7.8x-20x slower than bincode 1.3.3 and even 1.35x-1.46x slower than serde_json; it deserialized 2.0x-5.5x slower than bincode 1.3.3 (though 1.5x-4.2x faster than serde_json). Its win is size, not speed. |
| [**once_cell (sync::Lazy)**](catalog/concurrency-and-runtime/lazy-and-once/matklad-once-cell.md) | The only speed claim found, 'about 20% faster in a 32-thread test', links to a once_cell example with no published results that is no longer in the repository. The same page's own benchmark measured 26 vs 27 ns per iteration, within noise. No measured speed difference separates lazy_static, once_cell and std's OnceLock (1.70) and LazyLock (1.80). |
| [**parking_lot (Mutex and RwLock)**](catalog/concurrency-and-runtime/locks/amanieu-parking-lot.md) | The '1.5x faster uncontended, up to 5x faster contended' claim dates from when std wrapped pthread mutexes. Against the futex-based std Mutex (Rust 1.62+), three lock-bench runs from 2022 to 2025 have parking_lot 3.6x to 11x slower under extreme contention, with only a 13-27% edge at light or no contention. The author removed the speed claim from the README in October 2026. |
| [**pcre2 (Rust bindings to PCRE2 with JIT)**](catalog/text-processing/regex/burntsushi-rust-pcre2.md) | In the December 2025 rebar run, PCRE2's JIT has a search geometric mean of 6.00 against 3.08 for the regex crate, so it is slower overall. It wins specific workloads (unstructured-to-json, Unicode character data, some case-insensitive literals) and loses badly on others, such as the Cloudflare ReDoS patterns. |
| [**pdqsort (pattern-defeating quicksort crate)**](catalog/collections/sorting-and-searching/crates-io-crates-pdqsort.md) | The crate's lead was over std's stable sort in early 2017. The same algorithm then went into std as slice::sort_unstable, stable since Rust 1.20, and Rust 1.81 replaced that port with ipnsort, which is faster still on nearly every measured pattern. The crate has had no release since March 2017 and offers nothing sort_unstable doesn't. |
| [**rav1e (AV1 encoder, used for AVIF through ravif and the image crate)**](catalog/numerics-and-media/images/xiph-rav1e.md) | rav1e's README calls it "the fastest and safest AV1 encoder" and pitches it for cases where libaom is too slow, but the only text-level third-party comparison found has it slower than libaom: at matched quality and size on an AVIF still image, SVT-AV1 was about 2x as fast as AOM and 5x as fast as rav1e 0.5.0, and AOM had the fastest top speed. A newer video dataset (mendevi) also concludes SVT-AV1 is significantly faster than rav1e. |
| [**Rhai (embedded scripting, AST interpreter and Grain bytecode VM)**](catalog/concurrency-and-runtime/embedded-scripting/rhaiscript-rhai.md) | Rhai claims only 'fairly efficient evaluation', and its own book puts the standard AST interpreter roughly 2-3x slower than Python 3, with the Grain bytecode VM roughly at par. Against the default it was the slowest engine in script-bench-rs: building and sorting 10,000 Rust objects took 112.02 ms against 15.47 ms for Lua 5.5 through mlua, 7.2x slower, and 6.3x slower than Lua 5.4 in the June 2025 run (read from chart labels). Its case is Rust integration and sandboxing, not speed. |
| [**Rocket 0.5**](catalog/server-and-networking/web-frameworks/rwf2-rocket.md) | Rocket lists speed among its focuses, but it is slower than axum in all three public benchmarks on ordinary request throughput: 36% slower on the-benchmarker's routing test, 38-45% slower on HttpArena's baseline and TLS tests, and 5x to 12x slower in TechEmpower Round 23. It wins only HttpArena's 32,000-connection delay test and a compressed-JSON test where it compresses at a cheaper level than axum. |
| [**Rune (embeddable dynamic language with a stack VM)**](catalog/concurrency-and-runtime/embedded-scripting/rune-rs-rune.md) | Rune's book sets the goal that performance 'should be comparable to Lua and Python'. The last comparison with Lua, script-bench-rs's June 2025 run with Rune 0.13.4, had it building and sorting 10,000 Rust objects in 130 ms against 47.96 ms for Lua 5.4 through mlua (2.7x slower) and 24.55 ms for Luau (5.3x slower), ahead of Rhai and boa but behind rquickjs. Rune's own nightly suite compares it only with Rhai: 1.88x faster on a prime sieve and 1.13x slower evaluating a map literal. |
| [**rushdown (CommonMark/GFM parser and renderer)**](catalog/data-formats/html-and-markdown/yuin-rushdown.md) | The README table puts rushdown at 3.3427 ms against pulldown-cmark's 6.0037 ms, but the benchmark's pulldown-cmark closure also calls comrak::markdown_to_html on the same input, so that row is pulldown-cmark plus comrak. Subtracting comrak's own 4.2451 ms leaves about 1.76 ms for pulldown-cmark, which would make it roughly 1.9x faster than rushdown, not slower. The bug has been in the benchmark since the first commit. |
| [**RustCrypto asm-hashes (the sha2 'asm' feature)**](catalog/crypto-and-hashing/crypto-hashes-and-ciphers/rustcrypto-asm-hashes.md) | The asm feature was removed in sha2 0.11.0 and the asm-hashes repository is archived. Its maintainers only ever described it as 'a bit faster' than the software backend, and sha2 already uses SHA-NI and ARMv8 SHA2 instructions at runtime, which is where large gains come from. |
| [**ruzstd (pure-Rust zstd)**](catalog/compression/other-codecs/killingspark-zstd-rs.md) | No pure-Rust zstd beats the C bindings. ruzstd's own README puts its decoder 1.4x to 3.5x slower, its encoder lacks the default level, and Trifecta's newer libzstd-rs-sys port is about 3% slower than C by default. |
| [**Salvo**](catalog/server-and-networking/web-frameworks/salvo-rs-salvo.md) | Salvo's README says it consistently ranks among the fastest Rust web frameworks and cites TechEmpower Round 23 and the Web Frameworks Benchmark. In both of those benchmarks, and in HttpArena, Salvo is slower than axum on the plaintext, JSON, fortunes and routing tests: 15% slower on the-benchmarker's routing test, 13% to 78% slower in Round 23 with both entries tuned thread-per-core, and 1.9x to 3.8x slower in HttpArena. It draws level only on Round 23's database-bound query and update tests. |
| [**Sanakirja (copy-on-write B-tree KV store)**](catalog/storage/embedded-databases/nest-pijul-com-pijul-sanakirja.md) | The 2021 claim that Sanakirja beats LMDB by 20%-50% is not borne out by the one independent run, redb's January 2025 benchmark of Sanakirja 1.4.1. There its writes were within 5% of LMDB, its single-threaded reads 1.4x slower, removals 1.5x slower and batch writes 1.3x slower, and reads on 16 and 32 threads collapsed to 35x and 107x slower. It does beat RocksDB on bulk load, single commits and single-threaded reads, but trails it on batch writes and badly on multithreaded reads, and its other claimed win was over sled, which this catalog rejects. |
| [**seahash (SeaHash)**](catalog/crypto-and-hashing/checksums-and-fast-hashes/gitlab-redox-os-org-redox-os-seahash.md) | The docs claim 0.24 cycles per byte against 3.21 for SipHash and a 3-20% lead over xxHash, with no machine, date or code. In the November 2026 aHash comparison, seahash 4.1.0 reaches 10.8 GB/s on long inputs against 7.78 GB/s for std's SipHash-1-3 (1.4x, not the 13x the cycle counts imply) and 72.3 GB/s for XXH3, and it is slower than SipHash-1-3 for strings of 31 bytes or less. It beats std only on u64 keys and strings of about 63 bytes or more. |
| [**sled (Bw-tree-style embedded KV store)**](catalog/storage/embedded-databases/spacejam-sled.md) | sled claims LSM-like write speed with B+tree-like reads. Against an actual LSM, its batch writes were 1.9x slower than RocksDB and 2.4x slower than fjall, and its bulk load was the slowest tested. Its reads beat RocksDB but trail redb and LMDB. fjall's author excluded it from durable-write tests because it does not reliably fsync, and redb dropped it over open security advisories and no recent release. |
| [**smartstring (SmartString inline string)**](catalog/collections/small-vectors-and-strings/bodil-smartstring.md) | The allocation savings are real (19 allocation events against 2,017 for String in an independent 2020 test), but the README's claim that inlining makes strings faster overall is contradicted by the current independent string benchmark, which leaves smartstring out of its access test because it is too slow. The repository is archived. |
| [**sold (mold fork for macOS)**](catalog/tooling/linkers/bluewhalesystems-sold.md) | The author archived sold in November 2024 and now recommends Apple's new linker in Xcode 15 or later instead. Bevy's build guide says it is about the same speed as the default macOS linker. No published numbers show a gain over today's default. |
| [**spng (Rust bindings to libspng)**](catalog/numerics-and-media/images/aloucks-spng-rs.md) | The README's "~3-5x faster than the png crate" comes from one 380x287 RGBA image decoded against png 0.17. On the 2848-image QOI corpus png 0.18 decodes 1.38x faster than spng on a Ryzen 9 7950X and 1.85x faster on an Apple M4, and zune-png's author measured png 1.6x to 3.3x faster on four image types. Binding the C library no longer beats the default. |
| [**tantivy (full-text search library)**](catalog/text-processing/full-text-search/quickwit-oss-tantivy.md) | The README still says tantivy is "approximately 2x faster than Lucene" on the benchmark its own team runs. That was true in 2023 (1.9x on top-10, 2.4x on count against Lucene 9.6.0). In the team's May 2026 run, tantivy 0.26 is slower than Lucene 10.4.0 on top-10, top-100, top-1000 and count, by 1.06x to 1.41x. It wins only on top-100-plus-count, by 1.48x, and Lucene with document reordering is twice as fast on top-10. Infino's December 2026 run of the same harness shows the same with tantivy 0.27 against Lucene 10.6.0 (derived from page data). |
| [**thhp (Totemo-Hayai HTTP/1 parser)**](catalog/server-and-networking/protocol-parsing/kei10in-thhp.md) | In thhp's own default build it parsed the long request in 198 ns against 208 ns for httparse, a 5% gap inside the reported spread of +/- 26 and +/- 33 ns, and picohttpparser beat both at 153 ns. thhp only pulls clearly ahead (159 against 279 ns) when built with target-feature=+sse4.2, a setting that switched httparse 1.3 off its AVX2 path and made it slower than its own default build. The crate has been untouched since 2018. |
| [**tiny-keccak (SHA-3, Keccak and KangarooTwelve)**](catalog/crypto-and-hashing/crypto-hashes-and-ciphers/debris-tiny-keccak.md) | The README's only numbers against RustCrypto's sha3 show SHA3-256 of 32 bytes in 569 vs 677 ns and of 4 KiB in 17,185 vs 17,619 ns, gaps smaller than the run's own error bars (±204 and ±4,575 ns). The 2.3x lead in the README's original 2016 table was against the long-abandoned rust-crypto crate. tiny-keccak has not changed since 2020, while sha3 now has runtime-detected ARMv8 SHA3 and SIMD backends, and alloy-primitives switched its default keccak256 from tiny-keccak to sha3 in January 2026. |
| [**ureq (blocking HTTP client)**](catalog/server-and-networking/http-clients/algesten-ureq.md) | ureq does not claim to be faster than reqwest, and the one public head-to-head shows no difference: 108.4 ms vs 108.7 ms for 1,000 requests, inside each other's error bars. Choose ureq for its small blocking API and dependency tree, not for speed. |
| [**warp**](catalog/server-and-networking/web-frameworks/seanmonstar-warp.md) | warp promises 'warp speeds' on the strength of hyper, but axum runs on the same hyper and Tokio and the two are level: warp was 3% ahead on the-benchmarker's routing test and 2% ahead on TechEmpower Round 22 JSON, both within noise, and 2.7x behind on pipelined plaintext. warp's TechEmpower entry failed to start in Round 23, so there is no newer TechEmpower comparison. |
| [**zld (faster fork of Apple ld64)**](catalog/tooling/linkers/michaeleisel-zld.md) | zld claimed links at least 40% faster than ld64, but it was archived in February 2023 and its author points to lld instead. Apple replaced ld64 with ld-prime in Xcode 15, and Chromium now measures ld-prime as faster than lld, so the baseline zld beat is gone. |
| [**zune-jpeg (JPEG decoder)**](catalog/numerics-and-media/images/etemesi254-zune-image-zune-jpeg.md) | The 1.5x-2x lead over jpeg-decoder was real enough that the image crate adopted zune-jpeg as its JPEG decoder in 0.25.0 (March 2024). Anyone decoding JPEG through image 0.25 already uses zune-jpeg, so adding it directly no longer beats the default. |
<!-- /fastrust:rejected -->

## What an entry tells you

Each entry has its own page with the same parts:

- **Beats.** The specific default, with its version where that matters ("std's Mutex before the 1.62 futex
  rewrite").
- **Claimed result.** The published numbers, quoted, and the workload, metric, hardware, OS and toolchain behind
  them, when the source states them.
- **Verdict.** *Holds up*, *holds up in part* (a narrower workload, a smaller gap, an old rustc, or only with
  `target-cpu=native`), or *doesn't hold up* (newer data contradicts it, the baseline was misrepresented, or the
  "faster" option is slower).
- **Use it when, skip it when, how it is fast, what it costs.** Costs include `unsafe` code, lost HashDoS
  resistance, compile time, binary size and MSRV.
- **Problems with the evidence.** Debug builds, old toolchains, microbenchmarks, tiny samples, numbers that exist
  only in a chart image, benchmarks run by a competitor.
- **Evidence.** The quotes the numbers come from, each linked to its source.

### Evidence tiers

| Tier | Meaning |
|:-:|---|
| **A** | Public benchmark code that someone else can run, with the toolchain or flags and the hardware stated. |
| **B** | Independent of the crate's authors: a third-party benchmark, a paper, a talk with numbers, or the Rust project measuring its own change. |
| **C** | First-party numbers without enough detail to reproduce. |
| **D** | Directional: no numbers in text, or numbers only in a chart image. |

The tier grades the evidence, not the crate. A tier D entry can be the right choice; it just hasn't been measured in
a way you can check.

## How it's built

Each entry is a JSON record in [`data/entries/`](data/entries). The Rust tool in [`tools/`](tools) does the rest:

```sh
cargo run -p catalog -- check    # every record against the schema
cargo run -p catalog -- verify   # fetch every source and find every quote on it
cargo run -p catalog -- render   # write catalog/, the exports, and this README's tables
```

`check` also makes sure every number in an entry's claimed result appears in one of its quotes; only ratios and
clauses marked "derived from page data" are exempt. `verify` fetches each evidence URL again (GitHub files from
their raw source) and checks that every quote is on the page, ignoring case and whitespace. A quote that has been
paraphrased, or that a page has since dropped, fails the check.

## Contributing

Corrections are the most useful contribution: a newer benchmark that changes a verdict, a default that caught up, or
a number that's wrong. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. The catalog quotes published benchmarks for commentary. Each quote links to its source.
