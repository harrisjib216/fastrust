# TinyUFO (Pingora's S3-FIFO + TinyLFU concurrent cache)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Lock-free S3-FIFO + TinyLFU cache: 21x a Mutex<lru> on contended reads of 100 keys, but slower than Mutex<LRU> on every eviction-heavy trace.

| | |
|---|---|
| **Beats** | The lru crate behind a Mutex (TinyUFO's README), and hashlink's LruCache behind std::sync::Mutex (independent mokabench run) |
| **Claimed result** | README, 8 threads, 100 keys: pure read 148.7 million ops/s vs 7.0 million for lru (21x), mixed read/write 80.9 vs 6.8 million (11.9x); hit ratio +14.21pp over lru at a cache of 0.5% of keys (ratios derived from page data). Its own single-threaded read: lru 30ns vs TinyUFO 39ns per op. Independent mokabench, ARC S3 trace, 100000 entries: hit ratio 4.403% vs 2.327% for LRU+Mutex, but 11.641 s vs 2.422 s (4.8x slower), 8.104 s with 6 clients; Mini Moka 10.436%. ARC DS1, 1000000 entries: 3.687% vs 3.086%, 60.135 s vs 8.901 s (6.8x slower) (ratios derived from page data). |
| **Workload** | First-party: 5 million Zipf(1.03) reads per thread over 100 keys already in the cache (no eviction), and a mixed read/write run, on 8 threads. Independent: mokabench replaying the ARC paper's S3, DS1 and SPC1 traces with 1, 3 and 6 client threads; each miss inserts, so the cache evicts constantly. |
| **Metric** | ops per second; hit ratio and run time |
| **Hardware** | Intel i9-12900H (mokabench run); AMD Ryzen 5 7600 (TinyUFO's own bench source) |
| **OS** | x64 Linux |
| **Measured** | 2024-09-01 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add TinyUFO |
| **Links** | [repository](https://github.com/cloudflare/pingora) · [documentation](https://docs.rs/TinyUFO) · [benchmark](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md) |

## Verdict

TinyUFO's README reports 21x the throughput of a Mutex-wrapped lru on 8 threads, but its benchmark caches only 100 keys and never evicts. On the ARC traces in mokabench, where misses insert and evict, an independent run found TinyUFO slower than a Mutex<LRU> in every row: 3.1x to 6.8x slower single-threaded when the cache was smaller than the trace, and still slower with 6 threads than the LRU on one. Its hit ratio beat the LRU but fell well short of Mini Moka and quick_cache, though the README says it beats moka.

**Why tier B:** Independent run (quick_cache's author, a competing crate) of moka's public mokabench harness with the CPU named; no rustc version stated. The first-party numbers come with runnable code in the repository and a named CPU in the bench source, but not in the README.

## Use it when

- Many threads mostly read a working set that fits, so hits dominate and a single Mutex would be the bottleneck
- You already use Pingora and want its cache

## Skip it when

- The cache misses and evicts often: on the ARC traces a Mutex<LRU> was 3.1x to 6.8x faster single-threaded
- Hit ratio is the goal: Mini Moka and quick_cache had more than twice TinyUFO's hit ratio on the S3 trace at 100,000 entries
- Single-threaded code: its own bench put a Mutex<lru> at 30ns per read against TinyUFO's 39ns

## How it is fast

Entries live in a lock-free concurrent hash map (flurry), and S3-FIFO keeps eviction to FIFO queues with a small probationary queue, so a hit only sets a small counter instead of moving a node under a lock. A TinyLFU frequency sketch decides whether a new key may displace an old one. With no global lock, read-mostly traffic on hot keys scales across threads.

## What it costs

- No time-to-live or eviction listeners
- Takes an estimated size and per-entry weights at construction; a compact mode trades read speed for memory
- Depends on flurry and crossbeam

## Problems with the evidence

- The README's throughput table uses 100 keys, a cache large enough to hold all of them, and an lru behind one Mutex, so it measures lock contention on hits, not eviction
- The independent run is from September 2024 by quick_cache's author; mokabench's lockfile pins TinyUFO 0.1.1. The crate is now 0.9.1. Its commit log since then shows a flurry upgrade, an optional compact storage mode and key removal, but no change to the eviction policy, and no later rerun is published
- The README's hit-ratio claim over moka comes from a synthetic Zipf trace over 10,000 keys; on the ARC traces TinyUFO's hit ratio was well below Mini Moka's
- mokabench charges nothing for a miss, so a higher hit ratio only shows as fewer inserts

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-08</summary>

> The tests are performed using 8 threads on a x64 Linux desktop.
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/README.md)

> | Pure read | 148.7 million ops | 7.0 million ops | 14.1 million ops
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/README.md)

> | Mixed read/write | 80.9 million ops | 6.8 million ops | 16.6 million ops
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/README.md)

> Because of TinyUFO's lock-free design, it greatly outperforms the others.
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/README.md)

> | 0.5% | 45.26% | +14.21pp | -0.33pp
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/README.md)

> Both TinyUFO and moka greatly improves hit ratio from lru. TinyUFO is the one better in this workload.
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/README.md)

> const ITEMS: usize = 100;
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/benches/bench_perf.rs)

> Below is from Linux + Ryzen 5 7600 CPU
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/benches/bench_perf.rs)

> lru read total 150.423567ms, 30ns avg per operation, 33239472 ops per second
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/benches/bench_perf.rs)

> tinyufo read total 199.007359ms, 39ns avg per operation, 25124698 ops per second
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/benches/bench_perf.rs)

> // we don't bench eviction here so make the caches large enough to hold all
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/benches/bench_perf.rs)

> let lru = Mutex::new(lru::LruCache::<u64, ()>::unbounded());
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/benches/bench_perf.rs)

> const ITEMS: usize = 10_000;
>
> — [github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7f…](https://github.com/cloudflare/pingora/blob/34bda86c92b486ed09f8fc8b37719b7fdbcaff7d/tinyufo/benches/bench_hit_ratio.rs)

> Benchmarks performed with [mokabench](https://github.com/moka-rs/mokabench) in a x64 Linux OS + Intel i9-12900H CPU.
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> ### Trace 1 (S3 from the Arc paper)
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> | LRU+Mutex | 100000 | 1 | 16025830 | 16407702 | 2.327 | 2.422 |
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> | TinyUFO | 100000 | 1 | 15685351 | 16407702 | 4.403 | 11.641 |
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> | TinyUFO | 100000 | 6 | 15918936 | 16407702 | 2.979 | 8.104 |
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> | Mini Moka | 100000 | 1 | 14695340 | 16407702 | 10.436 | 9.399 |
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> ### Trace 2 (DS1 from the Arc paper)
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> | LRU+Mutex | 1000000 | 1 | 42356290 | 43704979 | 3.086 | 8.901 |
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> | TinyUFO | 1000000 | 1 | 42093670 | 43704979 | 3.687 | 60.135 |
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> | LRU+Mutex | 8000000 | 1 | 24896662 | 43704979 | 43.035 | 8.995 |
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> | TinyUFO | 8000000 | 1 | 20143204 | 43704979 | 53.911 | 28.245 |
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> * LRU+Mutex: hashlink crate + std::sync::Mutex
>
> — [github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063…](https://github.com/arthurprs/quick-cache/blob/c5f89f146be06a0a9720afd520063ecfef6a717b/README.md)

> name = "TinyUFO" version = "0.1.1"
>
> — [github.com/moka-rs/mokabench/blob/a0d61f64d007057a72b328c5d17cafc27…](https://github.com/moka-rs/mokabench/blob/a0d61f64d007057a72b328c5d17cafc27c2905a1/Cargo.lock)

</details>
