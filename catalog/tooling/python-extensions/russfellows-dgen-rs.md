# dgen-py (dgen-rs, synthetic data generation for storage and ML benchmarks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (rayon, Xoshiro256++) with PyO3 bindings` · `MIT OR Apache-2.0` · 🟢 active

> Rust data generator for storage and ML benchmarks; its 203x-over-os.urandom headline pits 28 threads of a non-cryptographic PRNG against one thread of the OS CSPRNG.

| | |
|---|---|
| **Beats** | os.urandom (single thread) and NumPy's Generator (rng.bytes, np.random.random + astype + np.linalg.norm) |
| **Claimed result** | Raw bytes: dgen-py streaming 69.09 GB/s on 28 threads vs NumPy best case ~1.4 GB/s (28 threads) and os.urandom 0.34 GB/s (1 thread), 203x; float32 vectors 1,000,000 x 1,536: NumPy 20986.9 ms vs 755.3 ms (27.8x); 10,000 x 512: 65.7 ms vs 4.5 ms (14.7x) |
| **Workload** | Generating 100 GB of random bytes; generating L2-normalised float32 vectors for vector-database benchmarks |
| **Metric** | Throughput (GB/s) and time per batch |
| **Hardware** | Intel Xeon Platinum 8280L, 28 vCPU |
| **OS** | Linux |
| **Last commit** | 2026-07-10 |
| **Platforms** | Python wheels; Rust crate dgen-data |
| **Install** | pip install dgen-py |
| **Links** | [repository](https://github.com/russfellows/dgen-rs) · [documentation](https://pypi.org/project/dgen-py/) · [benchmark](https://github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4cd6beca7a/README.md) |

## Verdict

The 203x headline divides 28-thread Xoshiro256++ output (69.09 GB/s) by single-threaded os.urandom (0.34 GB/s), a cryptographic generator with a different purpose; against NumPy's best multi-threaded attempt the ratio is about 50x. The 28x vector-generation figure compares 28 Rust threads producing float32 directly with NumPy generating float64 on one thread, converting with astype and normalising in separate passes. dgen-py is genuinely much faster for filling buffers with test data, and its dedup/compression controls have no NumPy equivalent, but the ratios mostly measure threads and a non-cryptographic generator.

**Why tier C:** First-party; the CPU and test size are stated and the repository has benchmark scripts, but no Python, NumPy or rustc versions.

## Use it when

- Filling storage or object-store benchmarks with many GB of test data
- Generating large synthetic embedding sets for vector-database benchmarks
- Data that needs controlled dedup or compression ratios

## Skip it when

- Anything security-sensitive: use os.urandom or secrets
- Statistical work needing NumPy's distributions and reproducible streams

## How it is fast

Xoshiro256++ keystreams are generated in parallel chunks with rayon straight into a reusable buffer pool, returned to Python zero-copy, with dedup and compression ratios applied by block reuse rather than separate passes.

## What it costs

- Output is not cryptographically secure
- Returns BytesView buffers rather than NumPy arrays

## Problems with the evidence

- 203x is against single-threaded os.urandom, a CSPRNG
- Vector benchmark compares float64 NumPy plus conversion and normalisation passes with direct float32 generation on 28 threads
- README text also says the 203x was on a 24 vCPU VM, while the table says 28 vCPU

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> **System:** Intel Xeon Platinum 8280L, 28 vCPU — 100 GB test
>
> — [github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4…](https://github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4cd6beca7a/README.md)

> | `os.urandom()` (baseline) | 1 | 0.34 GB/s | 1× | minimal |
>
> — [github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4…](https://github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4cd6beca7a/README.md)

> | NumPy best-case (SFC64, 28 threads)† | 28 | ~1.4 GB/s | 4× | 100 GB RAM |
>
> — [github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4…](https://github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4cd6beca7a/README.md)

> | **dgen-py streaming (32 MB chunks)** | **28** | **69.09 GB/s** | **203×** | **32 MB RAM** |
>
> — [github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4…](https://github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4cd6beca7a/README.md)

> **50× faster than the best NumPy**, **203× faster than `os.urandom`** on a 24 vCPU VM
>
> — [github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4…](https://github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4cd6beca7a/README.md)

> **Real-world speedup vs. NumPy** (`np.random.random((n,dim)).astype(np.float32)` + `np.linalg.norm` + divide
>
> — [github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4…](https://github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4cd6beca7a/README.md)

> | 10,000 × 512      | 65.7 ms   | 4.5 ms   | **14.7×** |
>
> — [github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4…](https://github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4cd6beca7a/README.md)

> | 1,000,000 × 1,536 | 20986.9 ms| 755.3 ms | **27.8×** |
>
> — [github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4…](https://github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4cd6beca7a/README.md)

> use rand_xoshiro::Xoshiro256PlusPlus;
>
> — [github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4…](https://github.com/russfellows/dgen-rs/blob/ef7ed299a47de0fae32ec6f29ae0cd4cd6beca7a/src/generator.rs)

</details>
