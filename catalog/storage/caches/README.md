# In-memory caches

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** A HashMap with hand-written eviction, or the lru crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fliplru (two-generation LRU cache with a sizing signal)**](ddalton-fliplru.md) | Two-generation LRU: 2.2x faster puts and 1.2x faster gets than the lru crate, but a lower hit ratio at equal memory. | A | ✅ Holds up |
| [**MemoCache (fixed-size memoization cache, against HashMap and BTreeMap)**](codeberg-org-krisvanrens-memo-cache-rs.md) | Fixed-size no_std memoization cache: lookups beat SipHash HashMap up to about 16-32 entries, then its linear scan loses. | C | ✅ Holds up |
| [**quick_cache (S3-FIFO concurrent cache)**](arthurprs-quick-cache.md) | Sharded S3-FIFO cache: up to 5.5x the hit ratio of Mutex<LRU> at similar per-op cost, about 4x faster than Mini Moka. | C | ✅ Holds up |
| [**rust-node-cache (off-heap LRU/TTL cache for Node.js in Rust via napi-rs)**](robertolima-dev-rust-node-cache.md) | An off-heap Rust cache for Node that is about 3-8x slower per operation than lru-cache but takes 102 MB off the V8 heap and cuts a full GC from 26 ms to 1 ms. | C | ✅ Holds up |
| [**cachebox (in-memory caches, Python package)**](awolverp-cachebox.md) | Rust-backed LRU/LFU/TTL caches and memoizing decorators for Python; 1.4-10.5x faster per operation than cachetools in its benchmark, short of the claimed 10-50x. | A | 🟡 Holds up in part |
| [**schnellru (LRU map on one hash table)**](koute-schnellru.md) | LRU map built into one hashbrown table; 1.06x-1.43x faster than the lru crate in a third-party run, short of the README's 'up to 2x'. | A | 🟡 Holds up in part |
| [**moka (TinyLFU concurrent cache, with Mini Moka)**](moka-rs-moka.md) | Caffeine-style cache with TTL and listeners; 4.5x the hit ratio of Mutex<LRU> on a search trace, but 7.3x the per-op cost. | B | 🟡 Holds up in part |
| [**TinyUFO (Pingora's S3-FIFO + TinyLFU concurrent cache)**](cloudflare-pingora-tinyufo.md) | Lock-free S3-FIFO + TinyLFU cache: 21x a Mutex<lru> on contended reads of 100 keys, but slower than Mutex<LRU> on every eviction-heavy trace. | B | 🟡 Holds up in part |
| [**django-vcache (Django cache backend for Valkey/Redis with a Rust I/O driver)**](gitlab-com-glitchtip-django-vcache.md) | An async-native Django cache backend for Valkey that is 7x-17x faster than Django's RedisCache in async ASGI apps under heavy concurrency, but only about 1.2x faster for synchronous calls. | C | 🟡 Holds up in part |
| [**lazy-lru (LRU cache with lazy eviction)**](behzadnouri-lazy-lru.md) | LRU cache that lets itself grow to 2x capacity and evicts in batches: about 1.3x faster gets and 1.6x faster puts than the lru crate in its own benchmark. | C | 🟡 Holds up in part |
| [**OffHeap (off-heap Node.js cache in Rust through napi-rs)**](ryangustav-offheap.md) | Off-heap Rust cache for Node: shorter worst-case GC pauses for very large caches, but 8x slower per operation than lru-cache; its 1.38x win needs forced GCs. | C | 🟡 Holds up in part |
| [**rocket-file-cache (in-memory file cache for Rocket)**](hgzimmerman-rocket-file-cache.md) | Size-bounded in-memory file cache for Rocket 0.4 that served a 1 MB file 11.3x faster than NamedFile, but only 2.2-3.4x faster for 5-10 MB files. | C | 🟡 Holds up in part |
| [**stretto (Rust port of Ristretto)**](al8n-stretto.md) | TinyLFU cache ported from Go's Ristretto; wins hit ratio only on small caches over skewed keys, and 0.8 measured broken. | C | 🟡 Holds up in part |
| [**local_lru (thread-local LRU cache, against moka)**](a-agmon-locallru.md) | Per-thread LRU cache claimed 'nearly twice as fast as moka', but each thread has a private cache while moka shares one; chart only. | D | 🟡 Holds up in part |
