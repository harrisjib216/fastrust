# iscc-sum (ISCC Data-Code and Instance-Code hashing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> A Rust implementation of ISCC Data-Code and Instance-Code hashing with Python bindings, about 80-180x faster than the pure-Python ISO reference code.

| | |
|---|---|
| **Beats** | The pure-Python ISCC reference implementation (iscc-core's gen_data_code, bundled in the repo as code_data_ref) |
| **Claimed result** | 50-130x faster than reference implementations; 950-1050 MB/s vs 7-8 MB/s reference; docs table: 476.17 vs 5.97 MB/s (79x) on 1 MB, 1121.44 vs 6.09 MB/s (184×) on 100 MB |
| **Workload** | Generating an ISCC Data-Code from 1-100 MB of random in-memory data |
| **Metric** | Throughput (MB/s) |
| **Last commit** | 2025-07-30 |
| **Platforms** | Python wheels (PyPI) and a Rust CLI (isum) |
| **Install** | uv tool install iscc-sum (or pip install iscc-sum) |
| **Links** | [repository](https://github.com/bio-codes/iscc-sum) · [documentation](https://pypi.org/project/iscc-sum/) · [benchmark](https://github.com/bio-codes/iscc-sum/blob/0bba367be9b61e065bea1b8b1291c44277b2a16e/docs/index.md) |

## Verdict

The docs table gives 476-1121 MB/s against about 6 MB/s for the Python reference on in-memory data (79x to 184x), and the bundled benchmark script times exactly that pair. A compiled implementation beating pure Python by two orders of magnitude on chunking and MinHash is expected; the README's own range (50-130x) and the docs table (79-184x) do not agree, and no hardware is given.

**Why tier C:** First-party numbers with a benchmark script in the repo, but no hardware, versions or run counts.

## Use it when

- You compute ISCC codes over multi-GB scientific datasets

## Skip it when

- You need codes from a maintained, released implementation: this is a 0.1.0 with a breaking-changes warning

## How it is fast

Content-defined chunking, MinHash and BLAKE3 run in compiled Rust with SIMD and parallelism instead of the reference implementation's Python loops.

## What it costs

- Pre-1.0 package with a warning that breaking changes may be released at any time

## Problems with the evidence

- The baseline is pure Python, so the ratio says little about Rust versus C
- README range (50-130x) and docs table (79x-184x) disagree; no hardware stated
- In-memory data only; disk I/O excluded

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> **50-130x faster** performance than reference implementations, processing data at over 1 GB/s.
>
> — [github.com/bio-codes/iscc-sum/blob/0bba367be9b61e065bea1b8b1291c442…](https://github.com/bio-codes/iscc-sum/blob/0bba367be9b61e065bea1b8b1291c44277b2a16e/README.md)

> - **950-1050 MB/s** processing speed (vs 7-8 MB/s reference)
>
> — [github.com/bio-codes/iscc-sum/blob/0bba367be9b61e065bea1b8b1291c442…](https://github.com/bio-codes/iscc-sum/blob/0bba367be9b61e065bea1b8b1291c44277b2a16e/README.md)

> | 1 MB      | 5.97 MB/s     | 476.17 MB/s  | 79x     |     | 10 MB     | 6.48 MB/s     | 956.14 MB/   | 147×    |     | 100 MB    | 6.09 MB/s     | 1121.44 MB/s | 184×    |
>
> — [github.com/bio-codes/iscc-sum/blob/0bba367be9b61e065bea1b8b1291c442…](https://github.com/bio-codes/iscc-sum/blob/0bba367be9b61e065bea1b8b1291c44277b2a16e/docs/index.md)

> from iscc_sum.code_data_ref import gen_data_code
>
> — [github.com/bio-codes/iscc-sum/blob/0bba367be9b61e065bea1b8b1291c442…](https://github.com/bio-codes/iscc-sum/blob/0bba367be9b61e065bea1b8b1291c44277b2a16e/scripts/benchmark.py)

</details>
