# cachebox (in-memory caches, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> Rust-backed LRU/LFU/TTL caches and memoizing decorators for Python; 1.4-10.5x faster per operation than cachetools in its benchmark, short of the claimed 10-50x.

| | |
|---|---|
| **Beats** | cachetools 7.2.7 (pure Python), plus lru-dict, cacheing and moka-py; dict as a floor |
| **Claimed result** | README: 10-50x faster than other caching libraries. Benchmark medians (ns per op), cachebox vs cachetools: LRU set new 134.6 vs 510.5, LRU set at capacity 109.8 vs 999.6, LRU lookup 99.7 vs 262.7, LRU missing 92.4 vs 133.5; TTL set new 162.0 vs 756.4, TTL set at capacity 173.0 vs 1,821.3, TTL lookup 128.5 vs 1,068.9; Cache lookup 93.2 vs 171.7 (dict 78.7). Ratios 1.4x-10.5x (derived from page data) |
| **Workload** | Single-threaded per-operation timings with maxsize 4096 and integer keys: insert without eviction, insert at capacity, lookup hit and miss, delete, popitem, hash-colliding lookups and iteration, across LRU, LFU, FIFO, RR and TTL cache classes. |
| **Metric** | latency |
| **Hardware** | Intel Core i3-1115G4 @ 3.00GHz |
| **OS** | Arch Linux (kernel 7.2.11) |
| **Toolchain** | CPython 3.14.8; cachebox 6.2.9, cachetools 7.2.7, lru-dict 1.4.1, moka-py 0.5.0 |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython 3.10+ and PyPy wheels for Linux, macOS and Windows |
| **Install** | pip install cachebox |
| **Links** | [repository](https://github.com/awolverp/cachebox) · [documentation](https://awolverp.github.io/cachebox/) · [benchmark](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md) |

## Verdict

The README claims 10-50x over other caching libraries, but its own benchmark repository shows 1.4x-10.5x against cachetools per operation: LRU lookups 2.6x (99.7 vs 262.7 ns) and LRU eviction 9.1x (109.8 vs 999.6 ns), with TTL caches gaining most (eviction 10.5x, lookups 8.3x). Nothing in the published tables reaches 50x, and plain dict remains faster than cachebox.Cache for inserts and lookups.

**Why tier A:** First-party, but the harness is public with CPU, OS, Python and every library version stated, medians with dispersion, and a described method.

## Use it when

- Cache operations are frequent enough to show in profiles, especially TTL caches and caches that evict constantly
- You want thread-safe caches without your own locks

## Skip it when

- You need no eviction policy: a plain dict was faster than cachebox.Cache for inserts and lookups
- You memoize a few expensive calls, where the cache's own overhead is noise

## How it is fast

Each cache is a Rust hash table plus the policy's ordering structure behind one native call per operation, using Python's own hash and equality for keys; cachetools implements the policies in Python on top of dict and OrderedDict-style links, so every get or set runs several interpreted method calls (and TTL caches also maintain a Python linked list of expiry times).

## What it costs

- v6 broke compatibility with v5
- A compiled dependency in place of a pure-Python one

## Problems with the evidence

- The 10-50x headline is not shown by the linked benchmark, whose cachebox-to-cachetools ratios are 1.4x-10.5x (derived from page data)
- Measured on one low-end laptop CPU, single-threaded

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> - 🚀 Extremely fast (10-50x faster than other caching libraries - [_benchmarks_](https://github.com/awolverp/cachebox-benchmark))
>
> — [github.com/awolverp/cachebox/blob/e1ac345681df8ba127c5d74db0900d814…](https://github.com/awolverp/cachebox/blob/e1ac345681df8ba127c5d74db0900d814a316162/README.md)

> - **Processor**: 11th Gen Intel(R) Core(TM) i3-1115G4 @ 3.00GHz
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> - **Platform**: Linux-7.2.11-arch1-1-x86_64-with-glibc2.44 - **Python**: 3.14.8
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

>   - cachebox: 6.2.9   - cachetools: 7.2.7
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> All implementations use the same working set (`maxsize = 4096`, integer keys/values).
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachebox.LRUCache | 134.6 | 136.0 | 7.6 | 2.0 | 7.4M | 200 | 5.6% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachetools.LRUCache | 510.5 | 512.9 | 10.1 | 5.7 | 1.9M | 200 | 2.0% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachebox.TTLCache | 162.0 | 163.0 | 5.6 | 2.2 | 6.1M | 200 | 3.5% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachetools.TTLCache | 756.4 | 783.4 | 99.4 | 6.5 | 1.3M | 200 | 12.7% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachebox.LRUCache | 109.8 | 112.3 | 13.3 | 3.0 | 8.9M | 200 | 11.8% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachetools.LRUCache | 999.6 | 1,024.2 | 93.7 | 13.3 | 1.0M | 151 | 9.1% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachebox.TTLCache | 173.0 | 173.8 | 5.8 | 2.4 | 5.8M | 200 | 3.3% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachetools.TTLCache | 1,821.3 | 1,849.2 | 121.6 | 20.8 | 0.5M | 107 | 6.6% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | dict | 78.7 | 82.1 | 9.9 | 0.5 | 12.2M | 25 | 12.1% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachebox.Cache | 93.2 | 93.2 | 0.6 | 0.3 | 10.7M | 25 | 0.7% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachebox.LRUCache | 99.7 | 99.8 | 0.5 | 0.5 | 10.0M | 25 | 0.5% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachebox.TTLCache | 128.5 | 128.5 | 0.5 | 0.5 | 7.8M | 25 | 0.4% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachetools.Cache | 171.7 | 171.8 | 0.4 | 0.2 | 5.8M | 25 | 0.2% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachetools.LRUCache | 262.7 | 262.7 | 0.5 | 0.3 | 3.8M | 25 | 0.2% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachetools.TTLCache | 1,068.9 | 1,078.2 | 45.3 | 4.5 | 0.9M | 25 | 4.2% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachebox.LRUCache | 92.4 | 92.7 | 1.2 | 0.7 | 10.8M | 25 | 1.3% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

> | cachetools.LRUCache | 133.5 | 133.8 | 1.0 | 0.4 | 7.5M | 25 | 0.8% |
>
> — [github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b…](https://github.com/awolverp/cachebox-benchmark/blob/33415fc8b1b35f95a38cf6b48a410fc723263344/README.md)

</details>
