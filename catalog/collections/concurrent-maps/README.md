# Concurrent maps

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** Mutex<HashMap> or RwLock<HashMap>.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**DashMap (sharded RwLock hash map)**](xacrimon-dashmap.md) | Sharded concurrent HashMap with a HashMap-like &self API; scales far past RwLock<HashMap> under contention but is slower single-threaded. | A | ✅ Holds up |
| [**leapfrog (LeapMap concurrent hash map)**](robclu-leapfrog.md) | Lock-free concurrent map using leapfrog probing; about 12x RwLock<HashMap> throughput at 16 threads on reads, with value-type restrictions. | A | ✅ Holds up |
| [**folklore (lock-free fixed-capacity concurrent hash map)**](callumbirks-folklore.md) | Lock-free 'folklore' hash map from Maier et al.: 3.5x RwLock<HashMap> at 8 threads, but 2-byte values and fixed capacity only. | C | ✅ Holds up |
| [**whirlwind (async sharded HashMap)**](fortress-build-whirlwind.md) | Sharded HashMap with async (tokio RwLock) shard locks; scales far past a single RwLock<HashMap> and edges out DashMap in an async benchmark. | C | ✅ Holds up |
| [**evmap (left-right eventually consistent map)**](jonhoo-evmap.md) | Eventually consistent multi-value map built on left-right; lock-free reads that scale, at the cost of slow, batched writes. | A | 🟡 Holds up in part |
| [**flurry (port of Java's ConcurrentHashMap)**](jonhoo-flurry.md) | Rust port of Java's ConcurrentHashMap; scales on reads but has memory and write-throughput problems its author acknowledges. | A | 🟡 Holds up in part |
| [**scc (scalable concurrent HashMap)**](wvwwvwwv-scalable-concurrent-containers.md) | Concurrent HashMap with sync and async APIs; edges past DashMap only at high thread counts and runs at about half its speed on one thread. | A | 🟡 Holds up in part |
| [**chashmap (bucket-locked concurrent HashMap)**](gitlab-redox-os-org-redox-os-chashmap.md) | Concurrent HashMap with a reader-writer lock per bucket: about 6x to 7x the throughput of RwLock<HashMap> under write-heavy contention, but well behind DashMap. | B | 🟡 Holds up in part |
| [**concache (lock-free concurrent hash map)**](saligrama-concache.md) | 2018 MIT PRIMES lock-free hash map, 7-18x faster than a 2019 RwLock<HashMap> but matched or beaten by ccl/dashmap in its own log. | C | 🟡 Holds up in part |
| [**Congee (concurrent adaptive radix tree, ART-OLC)**](xiangpenghao-congee.md) | Concurrent adaptive radix tree for 8-byte keys with optimistic lock coupling; ordered range scans, and point throughput that trails DashMap until very high thread counts in its own charts. | D | 🟡 Holds up in part |
| [**flashmap (single-writer, eventually consistent concurrent map)**](cassy343-flashmap.md) | evmap-style left-right concurrent hash map with near Arc<HashMap>-cost reads that out-scales dashmap on almost read-only workloads and falls well behind it once writes are more than occasional. | D | 🟡 Holds up in part |
| [**Lariv (Linked Atomic Random Insert Vector)**](alonely0-lariv.md) | Lock-free growable ring-buffer vector for short-lived shared entries, shown in chart images beating DashMap on 4 KB elements, in a comparison its author calls not apples to apples. | D | 🟡 Holds up in part |
| [**node-replication (NUMA-replicated data structures)**](vmware-node-replication.md) | Turns a sequential data structure into a NUMA-aware concurrent one by replicating it per node behind an operation log; charts show big wins on a 4-socket box. | D | 🟡 Holds up in part |
| [**papaya (lock-free read-optimized hash map)**](ibraheemdev-papaya.md) | Lock-free concurrent hash table where reads never block; aimed at read-heavy workloads and predictable latency. | D | 🟡 Holds up in part |
| [**sharded (lock-sharded concurrent HashMap)**](nkconnor-sharded.md) | Small lock-per-shard HashMap; its only performance evidence is bustle charts in which DashMap was left on SipHash while sharded used ahash. | D | 🟡 Holds up in part |
