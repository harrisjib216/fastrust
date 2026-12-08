# Storage

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Embedded databases](embedded-databases/README.md)

**The default:** SQLite through rusqlite, and RocksDB bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**canopydb (B+tree KV store with a WAL)**](embedded-databases/arthurprs-canopydb.md) | Pure-Rust B+tree KV store with a write-ahead log; beat redb on every test and RocksDB on reads in its author's run, but LMDB still reads faster. | A | 🟡 Holds up in part |
| [**fjall (pure-Rust LSM-tree)**](embedded-databases/fjall-rs-fjall.md) | Pure-Rust LSM-tree engine; beats RocksDB on batch writes and reads in one comparison, builds in seconds, compacts worse. | A | 🟡 Holds up in part |
| [**heed (LMDB bindings)**](embedded-databases/meilisearch-heed.md) | Typed Rust wrapper over LMDB; fastest reads in redb's comparison, 4.6x RocksDB, but slower batch writes and 3x the disk. | A | 🟡 Holds up in part |
| [**redb (copy-on-write B+tree KV store)**](embedded-databases/cberner-redb.md) | Pure-Rust ACID key-value store; 2.6x faster reads and single commits than RocksDB, but slower batch writes and larger files. | A | 🟡 Holds up in part |
| [**rusqlite bulk inserts (cached prepared statements, multi-row batches, one transaction)**](embedded-databases/rusqlite-rusqlite-prepared-batched-inserts.md) | Batching SQLite inserts through rusqlite's cached prepared statements cut 100M inserts from about 3 minutes to 34 seconds. | B | 🟡 Holds up in part |
| [**Sanakirja (copy-on-write B-tree KV store)**](embedded-databases/nest-pijul-com-pijul-sanakirja.md) | Pijul's copy-on-write B-tree store; its 20-50% lead over LMDB did not reproduce: 1.4x slower reads in an independent run, writes at parity. | A | ❌ Doesn't hold up |
| [**sled (Bw-tree-style embedded KV store)**](embedded-databases/spacejam-sled.md) | Lock-free embedded KV store whose LSM-like write claim fails: batch writes 1.9x slower than RocksDB, slowest bulk load tested. | A | ❌ Doesn't hold up |

## [SQL drivers and ORMs](sql-drivers/README.md)

**The default:** sqlx and Diesel.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rusqlite (synchronous SQLite driver)**](sql-drivers/rusqlite-rusqlite.md) | Synchronous SQLite bindings; queries ran 11x to 49x faster than sqlx's async SQLite driver in Diesel's nightly suite. | A | ✅ Holds up |
| [**zero-postgres (sync and async PostgreSQL client)**](sql-drivers/elbaro-zero-postgres.md) | New PostgreSQL client that tops Diesel's select benchmarks: 1.3x faster than tokio-postgres, about 2x sqlx on 10,000 rows. | A | ✅ Holds up |
| [**Diesel (sync ORM and query builder)**](sql-drivers/diesel-rs-diesel.md) | Rust ORM with compile-time checked queries; loads 10,000-row results 1.2x to 1.4x faster than sqlx, ties it on single rows. | A | 🟡 Holds up in part |
| [**tokio-postgres (async PostgreSQL driver)**](sql-drivers/rust-postgres-rust-postgres.md) | Async PostgreSQL driver; 1.5x to 1.9x faster than sqlx on 10,000-row results, slower on one-row queries in the same suite. | A | 🟡 Holds up in part |

## [Connection pools](connection-pools/README.md)

**The default:** bb8 (async) or r2d2 (sync).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**qp (Quick Pool, lock-free async resource pool)**](connection-pools/astro36-qp.md) | Lock-free async resource pool; 8-11% faster than bb8 at 64 tasks in its author's charts, slower than bb8 at 16 and 256 tasks; unmaintained since 2022. | D | 🟡 Holds up in part |
| [**deadpool (async object and connection pool)**](connection-pools/deadpool-rs-deadpool.md) | Executor-agnostic async object pool; its 'is fast' claim has no numbers, and the one published comparison has it 2.2-3.9x slower than bb8 at checkout. | D | ❌ Doesn't hold up |

## [Redis, Cassandra and message-queue clients](datastore-clients/README.md)

**The default:** redis-rs, cassandra-cpp (DataStax C++ driver), lapin or rdkafka, depending on the backend.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**amqprs (async RabbitMQ / AMQP 0-9-1 client)**](datastore-clients/gftea-amqprs.md) | Lock-free async RabbitMQ client; published twice as fast as lapin 2.1 with a third of the CPU in its author's 2023 test, but level with it on consuming. | C | 🟡 Holds up in part |
| [**kafkit-client (pure-Rust Kafka 4.x client)**](datastore-clients/crates-io-crates-kafkit-client.md) | Young pure-Rust client for Kafka 4.x; its README reports 10x rdkafka's produce rate and 3.7x its consume rate in one local run that cannot be reproduced. | C | 🟡 Holds up in part |
| [**scylla (ScyllaDB Rust Driver, async CQL driver)**](datastore-clients/scylladb-scylla-rust-driver.md) | Pure-Rust shard-aware CQL driver for ScyllaDB and Cassandra; about 3x faster than gocql in a 2021 run, level with the DataStax C++ driver in charts. | C | 🟡 Holds up in part |
| [**fred (async Redis and Valkey client)**](datastore-clients/aembke-fred-rs.md) | Async Redis/Valkey client with automatic pipelining; its own benchmark had it level with redis-rs unpipelined, and its 10x lead came against a pooled, non-sharing redis-rs. | C | ❌ Doesn't hold up |

## [In-memory caches](caches/README.md)

**The default:** A HashMap with hand-written eviction, or the lru crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**quick_cache (S3-FIFO concurrent cache)**](caches/arthurprs-quick-cache.md) | Sharded S3-FIFO cache: up to 5.5x the hit ratio of Mutex<LRU> at similar per-op cost, about 4x faster than Mini Moka. | C | ✅ Holds up |
| [**schnellru (LRU map on one hash table)**](caches/koute-schnellru.md) | LRU map built into one hashbrown table; 1.06x-1.43x faster than the lru crate in a third-party run, short of the README's 'up to 2x'. | A | 🟡 Holds up in part |
| [**moka (TinyLFU concurrent cache, with Mini Moka)**](caches/moka-rs-moka.md) | Caffeine-style cache with TTL and listeners; 4.5x the hit ratio of Mutex<LRU> on a search trace, but 7.3x the per-op cost. | B | 🟡 Holds up in part |
| [**stretto (Rust port of Ristretto)**](caches/al8n-stretto.md) | TinyLFU cache ported from Go's Ristretto; wins hit ratio only on small caches over skewed keys, and 0.8 measured broken. | C | 🟡 Holds up in part |

## [Files and directories](files-and-directories/README.md)

**The default:** std::fs and walkdir.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**io-uring (raw io_uring bindings, file reads)**](files-and-directories/tokio-rs-io-uring.md) | Low-level io_uring bindings from the Tokio project; 35x a sync pread loop on queue-depth-128 O_DIRECT NVMe reads, slower than plain read() on cached files. | B | 🟡 Holds up in part |
| [**memmap2 (memory-mapped file reading)**](files-and-directories/razrfalcon-memmap2-rs.md) | Memory-mapped files for Rust; in ripgrep's 2016 tests about 25-39% faster than buffered reads on one big file, 2.5-4.8x slower across thousands of small files. | B | 🟡 Holds up in part |
| [**jwalk (parallel directory walk)**](files-and-directories/byron-jwalk.md) | Parallel, sorted, streaming directory walker on rayon; about 3.6x walkdir on deep trees with 8 threads, no faster on one thread. | C | 🟡 Holds up in part |
