# zarrs (Zarr V3 in Rust, and its zarr-python codec pipeline)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Scientific data formats (HDF5, NetCDF)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust implementation of Zarr V3 whose tools read a 2 GB array 2x to 4.5x and round-trip it 5x to 9x faster than zarr-python, with a drop-in codec pipeline that brings part of that to zarr-python.

| | |
|---|---|
| **Beats** | zarr-python 3.1.5, the reference Zarr implementation (tensorstore 0.1.80 and dask 2025.11.0 also measured) |
| **Claimed result** | Seconds, zarrs (Rust) vs tensorstore vs zarr-python vs zarr-python with the zarrs codec pipeline. Read all: uncompressed 0.58 vs 0.77 vs 1.10 vs 0.97; zstd 0.26 vs 0.57 vs 0.84 vs 0.69; zstd + sharded 0.42 vs 0.62 vs 1.88 vs 0.80. Round trip: uncompressed 0.55 vs 1.92 vs 4.04 vs 1.16; zstd 0.43 vs 1.92 vs 3.96 vs 1.08; sharded 1.30 vs 1.44 vs 6.79 vs 1.83, with peak memory 0.31 GB for zarrs vs 2.59 GB for zarr-python on the uncompressed round trip. zarrs Rust is about 1.9x to 4.5x faster than zarr-python on read all and 5.2x to 9.2x on round trip; zarrs-python is 1.1x to 2.3x faster on read all and 3.5x to 3.7x on round trip (derived from page data) |
| **Workload** | Three 1024x1024x1024 uint16 arrays (2 GB uncompressed; 256^3 chunks, uncompressed or zstd level 0; or 256^3 shards of 64^3 inner chunks): read the whole array into memory, read chunk by chunk, and round-trip (read and re-write) the array. Minimum wall time and peak memory of 5 runs with the disk cache cleared between runs. |
| **Metric** | time and peak memory |
| **Hardware** | Dell 14 Pro Premium: Intel Core Ultra 7 268V (8 cores), 32 GB LPDDR5X, KIOXIA EG6 SSD |
| **OS** | Arch Linux, kernel 6.18.2 |
| **Toolchain** | zarrs_tools 0.7.5 installed with cargo binstall (prebuilt release binaries); zarr 3.1.5, tensorstore 0.1.80, dask 2025.11.0; zarrs-python built from a local checkout |
| **Measured** | 2026-01 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target; Python bindings (zarrs-python) as a zarr-python codec pipeline |
| **Install** | cargo add zarrs; for Python, pip install zarrs and set zarr's codec_pipeline to zarrs.ZarrsCodecPipeline |
| **Links** | [repository](https://github.com/zarrs/zarrs) · [documentation](https://docs.rs/zarrs) · [benchmark](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/README.md) |

## Verdict

On a 1024^3 uint16 array the zarrs Rust tools read the whole array 1.9x to 4.5x faster than zarr-python and round-trip it 5.2x to 9.2x faster with about a tenth of the memory, and beat tensorstore everywhere too (derived from page data). Dropping the zarrs codec pipeline into zarr-python itself gains less, 1.1x to 3.7x, because Python still drives the loop.

**Why tier A:** First-party, but the harness (Python scripts plus a justfile that installs zarrs_tools 0.7.5) is public, the laptop, OS and every library version are pinned, the disk cache is cleared between runs and the best of 5 is reported.

## Use it when

- Reading or rewriting large Zarr V3 arrays, especially sharded or compressed ones, from Rust
- You use zarr-python and want faster codec work without changing your code (set the zarrs codec pipeline)

## Skip it when

- Your arrays are small or your time is dominated by network object storage rather than decoding; this benchmark reads a local SSD
- You need Zarr V2-only features or codecs zarrs does not implement

## How it is fast

Chunks are decoded and encoded in parallel across threads in native code, partial decoding reads only the needed inner chunks of a shard, and the Python codec pipeline hands whole chunk batches to Rust instead of running codecs chunk by chunk under the GIL.

## What it costs

- zarrs Rust is a library and a set of command-line tools, not a drop-in Python API; the Python gain comes through zarrs-python's codec pipeline and is smaller
- On the sharded read-all case zarrs Rust used similar memory to the others (about 2.2 to 2.6 GB); its memory advantage is on the round trip

## Problems with the evidence

- First-party benchmark maintained by the zarrs author on one laptop
- The README warns that the Python benchmarks pay Python overheads and may not use optimal APIs or parameters for zarr-python and tensorstore
- zarrs-python was installed from the author's local checkout, not a released wheel
- Synthetic arrays of one shape and dtype

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> - Dell 14 Pro Premium   - CPU: Intel(R) Core(TM) Ultra 7 268V (8) @ 5.00 GHz   - Memory: 32GB LPDDR5X 8533 MT/s    - SSD: 2TB EG6 KIOXIA   - OS: Arch Linux (6.18.2)
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/README.md)

> This benchmark measures the minimum time and peak memory usage to read an entire dataset into memory.  - The disk cache is cleared between each measurement  - These are best of 5 measurements
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/README.md)

> Python benchmarks are subject to the overheads of Python and may not be using an optimal API/parameters.
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/README.md)

> | data/benchmark.zarr                |                        0.58 |                        0.77 |                 1.10 |                  0.97 |
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/measurements/benchmark_read_all.md)

> | data/benchmark_compress.zarr       |                        0.26 |                        0.57 |                 0.84 |                  0.69 |
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/measurements/benchmark_read_all.md)

> | data/benchmark_compress_shard.zarr |                        0.42 |                        0.62 |                 1.88 |                  0.80 |
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/measurements/benchmark_read_all.md)

> | data/benchmark.zarr                |                        0.55 |                        1.92 |                 4.04 |                  1.16 |                         3.90 |                          1.50 |                           0.31 |                        0.35 |                 2.59 |
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/measurements/benchmark_roundtrip.md)

> | data/benchmark_compress.zarr       |                        0.43 |                        1.92 |                 3.96 |                  1.08 |
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/measurements/benchmark_roundtrip.md)

> | data/benchmark_compress_shard.zarr |                        1.30 |                        1.44 |                 6.79 |                  1.83 |
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/measurements/benchmark_roundtrip.md)

> "dask==2025.11.0", # FIXME: 2025.12.0 is slower, investigate
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/pyproject.toml)

> "zarr==3.1.5",
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/pyproject.toml)

> cargo binstall -y zarrs_tools@0.7.5
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/justfile)

> All datasets are $1024x1024x1024$ `uint16` arrays.
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/README.md)

> "zarrs @ file:///home/ljd/dev/zarrs-python",
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/pyproject.toml)

> "tensorstore==0.1.80",
>
> — [github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74…](https://github.com/zarrs/zarr_benchmarks/blob/8f46e53ec2c9d43e9d5ae183d8d74637a0b70c83/pyproject.toml)

</details>
