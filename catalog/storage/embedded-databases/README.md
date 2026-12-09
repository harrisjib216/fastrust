# Embedded databases

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** SQLite through rusqlite, and RocksDB bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**bbolt-rs (Rust port of Go's bbolt)**](ambaxter-bbolt-rs.md) | A Rust port of etcd's bbolt that beat the Go original on every benchmark pattern in 2024, by up to 2.4x on random-access reads. | A | ✅ Holds up |
| [**TurboKV (async embedded LSM key-value store)**](kingroryg-turbokv.md) | An async embedded LSM key-value store whose crash-recoverable mode ingests about 2-4.5x more keys per second than fjall in the authors' write benchmark on an Apple M4. | A | ✅ Holds up |
| [**anchored-leveldb (LevelDB reader)**](robofinch-anchored-leveldb.md) | A Rust LevelDB reimplementation that scanned a 1 GB Minecraft world about 18% faster than Mojang's C++ fork, and 1.5x faster under memory pressure. | C | ✅ Holds up |
| [**Raft Engine (log-structured store for TiKV's Multi-Raft logs)**](tikv-raft-engine.md) | A bitcask-style append-only store for Raft logs that replaced RocksDB in TiKV, cutting write I/O by up to 40% and CPU by 10%. | C | ✅ Holds up |
| [**AgateDB (Rust port of Badger for TiKV)**](tikv-agatedb.md) | Experimental Rust port of Badger for TiKV; its own CI shows it 5x to 6x slower than RocksDB at writing small values, faster only at large-value reads. | A | 🟡 Holds up in part |
| [**canopydb (B+tree KV store with a WAL)**](arthurprs-canopydb.md) | Pure-Rust B+tree KV store with a write-ahead log; beat redb on every test and RocksDB on reads in its author's run, but LMDB still reads faster. | A | 🟡 Holds up in part |
| [**doublets (links storage)**](linksplatform-doublets-rs.md) | Associative links store that beats SQLite by 10x to 100x on (from, to) link operations but is mostly slower than SQLite when used to store ordinary records. | A | 🟡 Holds up in part |
| [**fjall (pure-Rust LSM-tree)**](fjall-rs-fjall.md) | Pure-Rust LSM-tree engine; beats RocksDB on batch writes and reads in one comparison, builds in seconds, compacts worse. | A | 🟡 Holds up in part |
| [**Grafeo (embeddable graph database)**](grafeodb-grafeo.md) | Embeddable Rust graph database with GQL, Cypher, SPARQL and SQL/PGQ; in its own benchmark suite it leads on many pattern-matching and traversal queries but trails NeuG or LadybugDB on others. | A | 🟡 Holds up in part |
| [**heed (LMDB bindings)**](meilisearch-heed.md) | Typed Rust wrapper over LMDB; fastest reads in redb's comparison, 4.6x RocksDB, but slower batch writes and 3x the disk. | A | 🟡 Holds up in part |
| [**redb (copy-on-write B+tree KV store)**](cberner-redb.md) | Pure-Rust ACID key-value store; 2.6x faster reads and single commits than RocksDB, but slower batch writes and larger files. | A | 🟡 Holds up in part |
| [**Rollblock (rollbackable block key-value store)**](ouziel-slama-rollblock.md) | In-memory block-scoped key-value store with instant rollback; 1.4M ops/s on an M4, 35x a naive per-block LMDB baseline that isn't like for like. | A | 🟡 Holds up in part |
| [**rusqlite bulk inserts (cached prepared statements, multi-row batches, one transaction)**](rusqlite-rusqlite-prepared-batched-inserts.md) | Batching SQLite inserts through rusqlite's cached prepared statements cut 100M inserts from about 3 minutes to 34 seconds. | B | 🟡 Holds up in part |
| [**Bf-Tree (larger-than-memory range index with mini-page buffer pool)**](microsoft-bf-tree.md) | Microsoft Research's Rust range index; paper claims 2.5x RocksDB on scans and 6x a B-Tree on writes, each against the baseline that flatters it. | C | 🟡 Holds up in part |
| [**KiteSQL (formerly FnckSQL, embedded SQL database)**](kipdata-kitesql.md) | Embedded SQL database in Rust over a key-value store; its LMDB backend ran TPC-C about 1.2x faster than SQLite, while the default RocksDB backend was slower. | C | 🟡 Holds up in part |
| [**MPEdb (multi-process SQLite-compatible database)**](punnerud-mpedb.md) | Multi-process, shared-memory SQL database with a sqlite3-compatible C API; 2-3x SQLite's concurrent multi-process writes without fsync, a tie once writes are durable. | C | 🟡 Holds up in part |
| [**Native DB (typed embedded database with secondary indexes on redb)**](vincent-herlemont-native-db.md) | Typed Rust embedded database on redb; its 'Fast' claim links to benchmarks where SQLite wins most rows, by up to 148x. | C | 🟡 Holds up in part |
| [**Stoolap (embedded SQL database)**](stoolap-stoolap.md) | A pure-Rust embedded SQL database with MVCC and hybrid row/columnar storage; its own suite beats in-memory SQLite on 50 of 53 operations, the biggest wins coming from index shortcuts. | C | 🟡 Holds up in part |
| [**SurrealKV (LSM-tree KV store with async commit pipeline)**](surrealdb-surrealkv.md) | Pure-Rust LSM store from SurrealDB; vendor numbers show 7x to 27x RocksDB with per-commit sync, but RocksDB writes 2x faster without it. | C | 🟡 Holds up in part |
| [**SurrealMX (in-memory MVCC key-value engine)**](surrealdb-surrealmx.md) | Lock-free in-memory MVCC key-value store from SurrealDB; 2.6x to 28x the throughput of in-memory RocksDB on its makers' benchmark, with persistence off. | C | 🟡 Holds up in part |
| [**Turso (SQLite-compatible database engine rewritten in Rust), concurrent writes**](tursodatabase-turso.md) | SQLite-compatible Rust database with MVCC concurrent writers; up to 4x SQLite's write throughput only when transactions hold the lock while doing CPU work. | C | 🟡 Holds up in part |
| [**rust-speedb (Rust bindings to Speedb, a RocksDB fork)**](speedb-io-rust-speedb.md) | Rust bindings to Speedb, a RocksDB fork claiming up to 155% faster overwrites from a memtable the bindings' typed API can't select. | D | 🟡 Holds up in part |
| [**Sanakirja (copy-on-write B-tree KV store)**](nest-pijul-com-pijul-sanakirja.md) | Pijul's copy-on-write B-tree store; its 20-50% lead over LMDB did not reproduce: 1.4x slower reads in an independent run, writes at parity. | A | ❌ Doesn't hold up |
| [**sled (Bw-tree-style embedded KV store)**](spacejam-sled.md) | Lock-free embedded KV store whose LSM-like write claim fails: batch writes 1.9x slower than RocksDB, slowest bulk load tested. | A | ❌ Doesn't hold up |
