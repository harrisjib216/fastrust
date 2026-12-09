# warp_cache (Python caching decorator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> Thread-safe SIEVE cache decorator for Python in Rust; 25x faster than cachetools but slower than functools.lru_cache on one thread.

| | |
|---|---|
| **Beats** | functools.lru_cache (with a threading.Lock when shared across threads) and cachetools |
| **Claimed result** | Single-threaded, cache size 256, Zipf keys: lru_cache 31.0M ops/s, warp_cache 20.4M, cachetools 826K (about 25x cachetools, derived from page data). 8 threads with the GIL: warp_cache 20.4M vs lru_cache + Lock 12.6M vs cachetools + Lock 793K |
| **Workload** | Decorated-function calls with Zipf-distributed keys (2000 unique) and a 256-entry cache, single-threaded and with 1 to 16 threads, median of 3 rounds. |
| **Metric** | throughput (cached calls per second) |
| **Hardware** | Apple M-series (arm64) |
| **OS** | macOS |
| **Toolchain** | Python 3.13.2 |
| **Measured** | 2026 |
| **Last commit** | 2026-06-18 |
| **Platforms** | CPython wheels |
| **Install** | pip install warp_cache |
| **Links** | [repository](https://github.com/toloco/warp_cache) · [benchmark](https://github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e1275900fba/README.md) |

## Verdict

The "25x faster than cachetools" claim holds: 20.4M against 826K cached calls per second single-threaded. But against the standard library's functools.lru_cache it is slower on one thread, 20.4M against 31.0M, and only wins, by about 1.6x, when lru_cache has to be wrapped in a lock for thread safety. The README says both.

**Why tier C:** First-party, with the benchmark scripts in the repository and the Python and library versions stated, but the machine is only "Apple M-series" and each figure is a median of 3 rounds.

## Use it when

- You need a thread-safe or cross-process memoizing cache in Python
- You're on cachetools and calls are hot

## Skip it when

- Single-threaded code: functools.lru_cache is about 1.5x faster
- You need LRU semantics exactly: SIEVE evicts differently

## How it is fast

A sharded hashbrown table with a precomputed-hash borrowed key on lookups (no key allocation on a hit), SIEVE eviction so a hit only sets a visited bit instead of reordering a list, and a cell that relies on the GIL instead of taking a lock.

## What it costs

- A compiled dependency instead of the standard library
- SIEVE's hit rate differs from LRU's (better on the project's Zipf tests)

## Problems with the evidence

- Machine described only as Apple M-series
- Microbenchmark of cache hits with a small cache; real functions' own cost dwarfs these per-call differences

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> *Python 3.13.2, Apple M-series (arm64), cache size 256, Zipf-distributed keys (2000 unique), median of 3 rounds. Source: `benchmarks/`*
>
> — [github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e127…](https://github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e1275900fba/README.md)

> | lru_cache | 31.0M | C code, no FFI, no safety overhead | | warp_cache | 20.4M | Rust via PyO3, thread-safe, SIEVE |
>
> — [github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e127…](https://github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e1275900fba/README.md)

> | cachetools | 826K | Pure Python, not thread-safe |
>
> — [github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e127…](https://github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e1275900fba/README.md)

> | 8 | 20.4M | 12.6M | 793K |
>
> — [github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e127…](https://github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e1275900fba/README.md)

> `lru_cache` wins by about 1.5x single-threaded.
>
> — [github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e127…](https://github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e1275900fba/README.md)

> With multiple threads, warp_cache is about 1.6x faster than `lru_cache + Lock`.
>
> — [github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e127…](https://github.com/toloco/warp_cache/blob/80ea25968e1b94394812910b2d213e1275900fba/README.md)

</details>
