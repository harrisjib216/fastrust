# typeid-python (TypeID identifiers, Rust base32 core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Python with a Rust (PyO3) base32 extension and the Rust-backed uuid-utils` · `MIT` · 🟢 active

> Python TypeID library that moved base32 encoding to Rust and UUIDv7 generation to uuid-utils; 4.9x faster generation and 1.6x faster parsing than its pure-Python predecessor.

| | |
|---|---|
| **Beats** | typeid-python's own earlier pure-Python implementation (benchmark set 0001) |
| **Claimed result** | Mean time, before Rust vs Rust + optimizations: generate 3.467 µs vs 0.701 µs (4.94× faster), parse 2.076 µs vs 1.296 µs (1.60×), workflow 5.516 µs vs 2.247 µs (2.46×) |
| **Workload** | pytest-benchmark of creating a new TypeID, parsing a TypeID string and a generate-stringify-parse workflow, each on a fresh identifier per iteration (cold path). |
| **Metric** | mean time per operation |
| **Hardware** | Apple M4 Pro |
| **OS** | macOS (Darwin 25.1.0) |
| **Toolchain** | CPython 3.13.5, pytest-benchmark; typeid-base32 Rust extension (PyO3 0.29) and uuid-utils |
| **Measured** | 2026-01-01 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Python wheels built with maturin |
| **Install** | pip install typeid-python |
| **Links** | [repository](https://github.com/akhundMurad/typeid-python) · [documentation](https://akhundmurad.github.io/typeid-python/) · [benchmark](https://github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95bf936b644de551f/bench/README.md) |

## Verdict

The committed pytest-benchmark results, both from the same Apple M4 Pro on the same day, have TypeID generation 4.94x faster (3.467 µs to 0.701 µs), parsing 1.60x and an end-to-end workflow 2.46x after the Rust change. The project is explicit that the gain combines Rust base32 and uuid-utils with Python-side changes such as lazy UUID creation.

**Why tier A:** Raw pytest-benchmark JSON for both versions is committed with machine info (Apple M4 Pro, CPython 3.13.5), alongside the benchmark code and run script. First-party.

## Use it when

- You generate TypeIDs at high rates in Python (request IDs, database keys)
- You parse TypeIDs on hot paths and rarely touch the .uuid attribute

## Skip it when

- Plain UUIDs are enough: uuid-utils alone generated one in 0.084 µs in the same run
- You need a pure-Python install with no native wheels

## How it is fast

Base32 encoding and decoding of the 128-bit suffix run in a small Rust extension and UUIDv7 generation in uuid-utils (Rust), and the Python layer creates the UUID object lazily and decodes the suffix once.

## What it costs

- Native dependencies (its own extension plus uuid-utils)
- Still about 1 µs over raw UUID operations, by the project's own account

## Problems with the evidence

- The comparison mixes the Rust code with pure-Python architectural changes, so not all of the gain is Rust
- One machine, first-party, microsecond-scale microbenchmarks

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | **TypeID generate** |           3.467 µs |                **0.701 µs** |       **4.94× faster** |
>
> — [github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95…](https://github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95bf936b644de551f/bench/README.md)

> | **TypeID parse**    |           2.076 µs |                **1.296 µs** |       **1.60× faster** |
>
> — [github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95…](https://github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95bf936b644de551f/bench/README.md)

> | **TypeID workflow** |           5.516 µs |                **2.247 µs** |       **2.46× faster** |
>
> — [github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95…](https://github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95bf936b644de551f/bench/README.md)

> | **0002** | Rust base32 + `uuid-utils` + lazy UUID + single decode optimizations |
>
> — [github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95…](https://github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95bf936b644de551f/bench/README.md)

> * Lazy UUID materialization (`.uuid` created only when accessed) * Single-pass suffix validation (no double decode)
>
> — [github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95…](https://github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95bf936b644de551f/bench/README.md)

> "brand_raw": "Apple M4 Pro"
>
> — [github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95…](https://github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95bf936b644de551f/bench/results/0002_rust_optimized.json)

> "python_version": "3.13.5"
>
> — [github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95…](https://github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95bf936b644de551f/bench/results/0002_rust_optimized.json)

> "datetime": "2026-01-01T15:17:25.666657+00:00"
>
> — [github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95…](https://github.com/akhundMurad/typeid-python/blob/7e962aa2b8bfa339ba3f74a95bf936b644de551f/bench/results/0002_rust_optimized.json)

</details>
