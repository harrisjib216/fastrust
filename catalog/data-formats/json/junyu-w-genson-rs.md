# genson-rs (JSON Schema inference CLI, Rust rewrite of Python GenSON)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Rust rewrite of Python's GenSON schema generator: 23x to 63x faster on 50 MB to 3 GB of JSON, mostly from multi-core parsing.

| | |
|---|---|
| **Beats** | GenSON, the Python library and CLI that builds a JSON Schema from sample JSON documents (version not stated) |
| **Claimed result** | GenSON (Python) vs genson-rs: 50 MB 1.61s vs 0.07s; 500 MB 16.07s vs 0.61s; 1 GB 34.21s vs 1.19s; 3 GB 107.86s vs 4.56s; 3 GB single large JSON array 443.83s vs 7.06s. README headline: 25x ~ 75x faster. The table works out to about 23x to 63x (derived from page data). A single-core one-to-one port alone runs 2x faster |
| **Workload** | Generating one JSON Schema from files of 50 MB to 3 GB produced by the repository's json_gen.py (newline-delimited objects, plus one 3 GB file holding a single large array). |
| **Metric** | time (median of 3 runs) |
| **Hardware** | 2023 MacBook Pro, M2 Pro (10 cores), 16 GB RAM |
| **OS** | macOS 13.0 |
| **Measured** | 2024-05 |
| **Last commit** | 2024-05-25 |
| **Platforms** | Any platform with a Rust toolchain (CLI) |
| **Install** | cargo install genson-rs |
| **Links** | [repository](https://github.com/junyu-w/genson-rs) · [documentation](https://docs.rs/genson-rs) · [benchmark](https://github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a538d684c4/README.md) |

## Verdict

On the author's M2 Pro MacBook, genson-rs inferred schemas from 50 MB to 3 GB of generated JSON in 0.07 s to 7.06 s against 1.61 s to 443.83 s for Python GenSON, about 23x to 63x (derived from page data). The README's own range of 25x to 75x runs a little ahead of its table, and most of the gain comes from using all ten cores, simd-json tape parsing and mimalloc: the author says a single-core one-to-one port was only 2x faster. It is not feature-complete with GenSON and has not been touched since May 2024.

**Why tier C:** First-party, median of three manual runs; the machine and OS are stated and the data generator is in the repository, but the GenSON version and the exact commands are not.

## Use it when

- Inferring a JSON Schema from gigabytes of sample JSON or JSON Lines, where Python GenSON takes minutes

## Skip it when

- You rely on GenSON features genson-rs has not implemented, or need its Python API inside a program

## How it is fast

Native code, plus parallel map-reduce over large arrays and inputs on every core, simd-json used only to build the parse tape rather than fully deserializing values, and mimalloc as the global allocator.

## What it costs

- Parallel processing uses all cores and holds large inputs in memory

## Problems with the evidence

- Not at feature parity with GenSON
- The 75x top of the README's range is not in its table, whose largest ratio is about 63x
- Benchmarked against single-threaded Python on a 10-core machine
- No commits since May 2024

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> It offers MUCH better performance (**25x ~ 75x faster**) compared to the Python `GenSON` library
>
> — [github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a53…](https://github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a538d684c4/README.md)

> While not having full feature parity yet
>
> — [github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a53…](https://github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a538d684c4/README.md)

> The following benchmarks are executed manually on my local `2023 Macbook Pro with the M2 Pro Chip (10 cores, 4 high-efficiency + 6 high-performance), 16GB RAM, running macOS 13.0`.
>
> — [github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a53…](https://github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a538d684c4/README.md)

> each test was executed 3 times. The median was used out of the 3 runs.
>
> — [github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a53…](https://github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a538d684c4/README.md)

> | GenSON (Python) | 50 MB | 1.61s | | genson-rs | 50 MB | 🔥 **0.07s** | | GenSON (Python) | 500 MB | 16.07s | | genson-rs | 500 MB | 🔥 **0.61s** | | GenSON (Python) | 1 GB | 34.21s | | genson-rs | 1 GB | 🔥 **1.19s** | | GenSON (Python) | 3 GB | 107.86s (1min 47s) | | genson-rs | 3 GB | 🔥 **4.56s** | | GenSON (Python) | 3 GB (Large JSON Array) | 443.83s (7min 23s) | | genson-rs | 3 GB (Large JSON A…
>
> — [github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a53…](https://github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a538d684c4/README.md)

> a 1-to-1 port in Rust running on a single CPU core runs 2x faster than the Python version already
>
> — [github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a53…](https://github.com/junyu-w/genson-rs/blob/c330bb6ee1cc1941bea9808b11da53a538d684c4/README.md)

</details>
