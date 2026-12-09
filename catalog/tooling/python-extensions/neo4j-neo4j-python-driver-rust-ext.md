# neo4j-rust-ext (Rust PackStream for the Neo4j Python driver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (PyO3) extension loaded by the Python driver` · `Apache-2.0 AND MIT` · 🟢 active

> Drop-in Rust PackStream encoder/decoder for the official Neo4j Python driver; 1.1-9.3x faster in Neo4j's benchmark, near the top only for large records.

| | |
|---|---|
| **Beats** | The official neo4j Python driver's pure-Python PackStream encoder and decoder (driver 5.24.0) |
| **Claimed result** | README: 'up to 10x faster'. Driver manual: 'a 3x to 10x speedup'. Blog: 'up to 10 times faster'; serialization (write-heavy) speedup 'between 1.16 (16 percent faster) and 4.26'; deserialization (read-heavy) 'between 1.09 (9 percent) and 9.27', with few wide records at 1.29-9.27 and many narrow records at 1.09-1.25 |
| **Workload** | A Python client sending large nested list parameters (N lists of M elements) to a local Neo4j 5.23 server, and running queries that return M records each holding an N-element list; time per query with and without the Rust extension. |
| **Metric** | speedup in query time |
| **Hardware** | Lenovo P1 Gen 3, Intel Core i9-10885H, 64 GB DDR4-3200 |
| **OS** | Linux, Neo4j 5.23 Community in Docker on the same machine |
| **Toolchain** | neo4j driver 5.24.0 with neo4j-rust-ext 5.24.0.0 (PyPI wheels) on CPython 3.12.0 |
| **Measured** | 2024-09 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Wheels for common Linux, macOS and Windows targets; versioned in lockstep with the neo4j package |
| **Install** | pip install neo4j-rust-ext (same X.Y.Z as the neo4j driver) |
| **Links** | [repository](https://github.com/neo4j/neo4j-python-driver-rust-ext) · [documentation](https://neo4j.com/docs/python-manual/current/performance/) · [benchmark](https://neo4j.com/blog/developer/python-driver-10x-faster-with-rust/) |

## Verdict

The README says 'up to 10x' and the driver manual '3x to 10x', but Neo4j's own benchmark post measured 1.16-4.26x for writes and 1.09-9.27x for reads. Reads of many narrow records, a common shape, gained only 1.09-1.25x, so the manual's 3x floor does not hold.

**Why tier A:** Neo4j's post names the laptop, CPU, RAM, CPython version, driver, extension and server versions, and links the benchmark code; per-case results are only in charts, but the ranges are given in the text. First-party.

## Use it when

- You move few but large records or large parameter lists between Python and Neo4j
- You want a speedup without code changes: it is a dependency swap for the neo4j package

## Skip it when

- Your queries return many small records: Neo4j measured only 1.09-1.25x there, because record handling is still Python
- You depend on driver internals, which may move between Python and Rust in minor releases

## How it is fast

The driver's bottleneck was converting between Python objects and Neo4j's binary PackStream format; the extension replaces that encoder and decoder with Rust while record handling, networking and the rest of the driver stay in Python.

## What it costs

- Native wheels; unsupported platforms need a Rust toolchain to build
- Its version must match the driver's exactly

## Problems with the evidence

- The only published numbers are Neo4j's own, from September 2024 (driver 5.24); the extension is now at 6.4
- Per-case results are in charts; only the ranges are in the text
- The '3x to 10x' in the driver manual is higher at the bottom end than the blog's measured 1.09x-1.16x

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> The exact speedup depends on the use-case but has been measured to be up to 10x faster. Use-cases moving only few but big records out of the DBMS tend to benefit the most.
>
> — [github.com/neo4j/neo4j-python-driver-rust-ext/blob/e7535dc3c6335e61…](https://github.com/neo4j/neo4j-python-driver-rust-ext/blob/e7535dc3c6335e613d046992225feb3b8338ee17/README.md)

> The Rust extension to the Python driver is an alternative driver package that yields a 3x to 10x speedup compared to the regular driver.
>
> — [neo4j.com/docs/python-manual/current/performance/](https://neo4j.com/docs/python-manual/current/performance/)

> It offers major performance improvements and is up to 10 times faster.
>
> — [neo4j.com/blog/developer/python-driver-10x-faster-with-rust/](https://neo4j.com/blog/developer/python-driver-10x-faster-with-rust/)

> We observe a speedup anywhere between 1.16 (16 percent faster) and 4.26 (326 percent faster).
>
> — [neo4j.com/blog/developer/python-driver-10x-faster-with-rust/](https://neo4j.com/blog/developer/python-driver-10x-faster-with-rust/)

> We’re seeing a speedup of anywhere between 1.09 (9 percent) and 9.27 (827 percent — almost a magnitude).
>
> — [neo4j.com/blog/developer/python-driver-10x-faster-with-rust/](https://neo4j.com/blog/developer/python-driver-10x-faster-with-rust/)

> wide but few records (big N, small M) fare much better (speedup 1.29–9.27) than many narrow records (speedup 1.09–1.25)
>
> — [neo4j.com/blog/developer/python-driver-10x-faster-with-rust/](https://neo4j.com/blog/developer/python-driver-10x-faster-with-rust/)

> All benchmarks were run using version 5.24.0 of the Neo4j Python driver, 5.24.0.0 of the Rust extensions, version 5.23 of Neo4j (community edition) running inside a Docker container.
>
> — [neo4j.com/blog/developer/python-driver-10x-faster-with-rust/](https://neo4j.com/blog/developer/python-driver-10x-faster-with-rust/)

> a Lenovo P1 Gen 3, Intel i9–10885H, 64GB DDR4 RAM@3200 MHz, and CPython 3.12.0 for Linux
>
> — [neo4j.com/blog/developer/python-driver-10x-faster-with-rust/](https://neo4j.com/blog/developer/python-driver-10x-faster-with-rust/)

</details>
