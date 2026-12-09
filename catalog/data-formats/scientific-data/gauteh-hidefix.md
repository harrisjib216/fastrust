# hidefix (concurrent HDF5/NetCDF4 reader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Scientific data formats (HDF5, NetCDF)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A thread-safe HDF5/NetCDF4 reader that indexes chunks once; about 1.7x native HDF5 sequentially and about 26x with 8 concurrent reader threads.

| | |
|---|---|
| **Beats** | The native HDF5 C library through the hdf5 Rust bindings (hdf5-rust) |
| **Claimed result** | ns/iter: cache_sequential 59,778,761 vs native_sequential 103,457,237; cache_concurrent_reads 15,903,406 vs native_concurrent_reads 411,605,868. About 1.7x sequential and 26x concurrent, with native HDF5 about 4x slower concurrently than sequentially (derived from page data) |
| **Workload** | Reading a small chunked, shuffled and gzip-compressed 2D f32 dataset (tests/data/dmrpp/chunked_shufzip_twoD.h5) 100 x 100 times per iteration, sequentially and from 8 threads at once, with hidefix's cached reader and with the HDF5 library's reader. |
| **Metric** | time (ns/iter) |
| **Last commit** | 2026-11-24 |
| **Platforms** | Wherever the HDF5 C library builds (it is needed to create the index); Rust crate and a Python package with an xarray backend |
| **Install** | cargo add hidefix, or pip install hidefix and xr.open_dataset(..., engine='hidefix') |
| **Links** | [repository](https://github.com/gauteh/hidefix) · [documentation](https://docs.rs/hidefix) · [benchmark](https://github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a42ad/README.md) |

## Verdict

In the README's benchmark on a chunked, shuffled, gzip-compressed dataset, hidefix's cached reader is about 1.7x faster than native HDF5 sequentially and about 26x faster when several threads read at once (derived from page data), because native HDF5 serializes on a global lock and got about 4x slower under concurrency. The figures are first-party with no hardware stated and come from an older libtest version of a benchmark that now uses divan.

**Why tier C:** First-party cargo bench output; the benchmark source and test file are in the repository, but hardware, OS and toolchain are not stated.

## Use it when

- Servers or pipelines that read many HDF5 or NetCDF4 variables from several threads in one process
- Repeatedly reading the same files, where a serialized index skips HDF5 at open time
- xarray users who want a faster engine for chunked, compressed NetCDF4

## Skip it when

- You write HDF5 files: hidefix is read-only
- Unusual HDF5 features or filters beyond the supported compression and shuffle
- Single-threaded reads of a few variables, where the gain over HDF5 is modest

## How it is fast

The HDF5 library is used once to build an index of every chunk's file offset, size and filters; after that hidefix reads chunks itself with ordinary file handles, decompresses (libdeflater) and unshuffles them, and caches decoded chunks, so threads never contend for HDF5's global lock.

## What it costs

- Needs an index built with the HDF5 library first (it can be serialized to disk)
- Read-only, and only the HDF5 features it implements

## Problems with the evidence

- No hardware, OS or toolchain stated
- The README output is from libtest's bench harness, but benches/concurrency.rs now uses divan, so the published figures predate the current benchmark
- One small test dataset; the native concurrent case suffers from HDF5's global lock, which is the point but also the worst case for HDF5
- The project describes itself as experimental

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> test shuffled_compressed::cache_concurrent_reads  ... bench:  15,903,406 ns/iter (+/- 220,824) test shuffled_compressed::cache_sequential        ... bench:  59,778,761 ns/iter (+/- 602,316) test shuffled_compressed::native_concurrent_reads ... bench: 411,605,868 ns/iter (+/- 35,346,233) test shuffled_compressed::native_sequential       ... bench: 103,457,237 ns/iter (+/- 7,703,936)
>
> — [github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a…](https://github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a42ad/README.md)

> For basic benchmarks the performance is on-par or slightly better compared to doing standard *sequential* reads than the native HDF5 library
>
> — [github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a…](https://github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a42ad/README.md)

> This is achieved by building an index of the chunks, allowing a thread to use many file handles to read the file.
>
> — [github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a…](https://github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a42ad/README.md)

> The HDF5 library requires internal locks to be _thread-safe_ since it relies on internal buffers which cannot be safely accessed/written to from multiple threads.
>
> — [github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a…](https://github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a42ad/README.md)

> The dataset is chunked, shuffled and compressed (using gzip):
>
> — [github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a…](https://github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a42ad/README.md)

> use divan::Bencher;
>
> — [github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a…](https://github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a42ad/benches/concurrency.rs)

> ///     * 8 threads trying to read the same dataset.
>
> — [github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a…](https://github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a42ad/benches/concurrency.rs)

> const ITERATIONS: usize = 100; const REPETITIONS: usize = 100;
>
> — [github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a…](https://github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a42ad/benches/concurrency.rs)

> description = "Concurrent HDF5 and NetCDF4 reader (experimental)"
>
> — [github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a…](https://github.com/gauteh/hidefix/blob/2bad730253a2d7aed214cf9be15b9b71f60a42ad/Cargo.toml)

</details>
