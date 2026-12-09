# fast-axolotl (Rust data-loading extensions for Axolotl fine-tuning, against Hugging Face datasets)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3) with a Python API` · `MIT` · 🟡 stale

> Rust helpers for Axolotl data loading: the 77x streaming win compares batched reads to load_dataset plus per-row iteration, and packing and padding are about 2x slower.

| | |
|---|---|
| **Beats** | Hugging Face datasets (load_dataset on Parquet, iterated row by row) and plain-Python packing, padding and hashlib hashing |
| **Claimed result** | Linux x86_64, 16 cores, Python 3.11.13: streaming Parquet load 50,000 rows 0.0094 s vs 0.7237 s (77.26x); parallel SHA256 100,000 rows 0.0273 vs 0.0520 s (1.90x); token packing 10,000 sequences 0.0786 vs 0.0327 s (0.42x); batch padding 0.1998 vs 0.1051 s (0.53x). Headline: 77x faster streaming |
| **Workload** | Reading a 50,000-row Parquet file of short text rows, SHA256-hashing 100,000 rows, packing and padding 10,000 token sequences |
| **Metric** | mean wall time (5-10 iterations) |
| **Hardware** | x86_64, 16 cores, 62 GB RAM (CPU model not stated) |
| **OS** | Linux 6.17.7 (xanmod) |
| **Toolchain** | Python 3.11.13; fast-axolotl 0.2.0 |
| **Measured** | 2025-12-11 |
| **Last commit** | 2026-07-02 |
| **Platforms** | CPython wheels from PyPI |
| **Install** | pip install fast-axolotl |
| **Links** | [repository](https://github.com/neul-labs/fast-axolotl) · [benchmark](https://github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a9369c3704aa1/BENCHMARK.md) |

## Verdict

The 77x streaming figure times datasets.load_dataset (which builds its Arrow cache) followed by row-by-row iteration of 50,000 rows into Python dicts, against a Rust reader returning 1,000-row batches on 4 threads, so the two sides do different work. In the same table the Rust token packing (0.42x) and batch padding (0.53x) are about twice as slow as the Python versions, and parallel SHA256 hashing gains only 1.90x on 16 cores.

**Why tier C:** First-party; the benchmark script and a generated report with the kernel, core count and Python version are in the repository, but the inputs are small synthetic sets and the CPU model is not named.

## Use it when

- Axolotl runs whose dataset loading, not GPU time, is the bottleneck, after measuring on your own data

## Skip it when

- Token packing and batch padding, which measured slower than the Python paths
- Workloads already using datasets' cached Arrow files repeatedly

## How it is fast

Parquet and other files are read by Rust on several threads and handed to Python in batches, skipping datasets' Arrow cache build and per-row dict materialisation.

## Problems with the evidence

- The streaming comparison includes datasets' cache build on the Python side only
- Small synthetic datasets; the README's promise of gains on larger data is not measured

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **77x faster streaming** - Rust-based data loading vs HuggingFace datasets
>
> — [github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a…](https://github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a9369c3704aa1/README.md)

> | Streaming Data Loading (Parquet) | 50,000 rows | 0.0094 | 0.7237 | **77.26x** | | Token Packing | 10,000 sequences | 0.0786 | 0.0327 | **0.42x** | | Parallel Hashing (SHA256) | 100,000 rows | 0.0273 | 0.0520 | **1.90x** | | Batch Padding | 10,000 sequences | 0.1998 | 0.1051 | **0.53x** |
>
> — [github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a…](https://github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a9369c3704aa1/BENCHMARK.md)

> | Platform Release | 6.17.7-x64v3-xanmod1 | | Architecture | x86_64 | | Processor | x86_64 | | CPU Cores | 16 | | Python Version | 3.11.13 | | Memory | 62 GB |
>
> — [github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a…](https://github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a9369c3704aa1/BENCHMARK.md)

> Generated: 2025-12-11 10:12:22
>
> — [github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a…](https://github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a9369c3704aa1/BENCHMARK.md)

> fast_axolotl.streaming_dataset_reader(                     parquet_path, "parquet", batch_size=1000, num_threads=4                 )
>
> — [github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a…](https://github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a9369c3704aa1/scripts/benchmark.py)

> ds = load_dataset("parquet", data_files=parquet_path, split="train")             # Force iteration             for _ in ds:                 pass
>
> — [github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a…](https://github.com/neul-labs/fast-axolotl/blob/e5a819aeff772b819915c8562c5a9369c3704aa1/scripts/benchmark.py)

</details>
