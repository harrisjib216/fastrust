# safelz4 (Python bindings for the lz4_flex Rust crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, lz4_flex)` · `MIT` · 🟡 stale

> Pure-Rust LZ4 for Python whose '2x faster streaming' claim is half benchmark artifact; on whole buffers it is level with or slower than python-lz4.

| | |
|---|---|
| **Beats** | python-lz4 (the lz4 package on PyPI, wrapping the C liblz4), lz4.frame |
| **Claimed result** | Streamed writer 'compression' 2.51x faster (artifact: empty generator after first call); streamed reader 2.03x faster at 1024-byte reads; whole-buffer frame.compress 1.01x slower and frame.decompress 1.26x slower than lz4 |
| **Workload** | LZ4 frame compression and decompression of 8 sample files (725 B to 9.99 MB) via lz4.frame and safelz4, whole-buffer and through file objects with 1024-byte chunks |
| **Metric** | pyperf mean time per call |
| **Hardware** | Apple M4 Max, 36GB unified memory |
| **OS** | macOS |
| **Toolchain** | pyperf; lz4_flex =0.12 |
| **Last commit** | 2026-03-02 |
| **Platforms** | CPython and PyPy 3.8+ wheels |
| **Install** | pip install safelz4 |
| **Links** | [repository](https://github.com/LVivona/safelz4) · [documentation](https://pypi.org/project/safelz4/) · [benchmark](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md#bechmarks) |

## Verdict

The headline is that in chunked reader/writer use safelz4 'consistently' beats lz4 by more than 2x 'in both compression and decompression'. The compression half is a benchmark artifact: in bench_ctx_*_compression.py the chunk generator is created once and handed to pyperf's bench_func, so it is exhausted after the first call and every later timed call opens and closes an empty frame file. That is why the writer times are flat at about 23 us (lz4) and 9 us (safelz4) whether the input is 725 bytes or 9.99 MB (dickens.txt); 9.16 us cannot compress 10 MB. The streaming-read result (2.03x geometric mean, e.g. 4.11 ms vs 8.67 ms on dickens.txt) does decompress the whole file on every call, but with 1024-byte reads it mostly measures per-read() call overhead. In the README's own whole-buffer runs safelz4 is 1.01x slower at frame compression and 1.26x slower at frame decompression (1.88x slower on dickens.txt).

**Why tier C:** First-party pyperf scripts and sample files are public and the machine is stated (Apple M4 Max, 36GB), but Python and library versions are not, and the writer benchmark is broken.

## Use it when

- You want an LZ4 frame implementation without C code (memory-safe Rust) and can accept parity or a small slowdown

## Skip it when

- You decompress whole buffers for speed: python-lz4 was 1.26x faster in the README's own runs
- You need lz4 features beyond the frame and block formats lz4_flex provides

## How it is fast

Wraps lz4_flex, a safe pure-Rust LZ4, behind a Python file-object API; the measured streaming-read gain comes from lower per-call overhead in its reader, not faster LZ4 decoding.

## What it costs

- Memory-safe pure-Rust codec in exchange for slower whole-buffer decompression than C liblz4

## Problems with the evidence

- Streamed compression benchmark reuses an exhausted generator, so it times empty writes
- Streamed read win is at 1024-byte read() calls; larger reads not measured
- Python and lz4 package versions not stated

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> In reader/writer scenarios (chunked input, 1024 bytes), `safelz4` significantly outperforms `lz4`, consistently achieving more than 2x speed improvement in both compression and decompression.
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md)

> | ctx_compression_writer_compression_1k.txt       | 22.5 us       | 8.84 us: 2.54x faster |
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md)

> | ctx_compression_writer_dickens.txt              |  23.9 us   | 9.16 us: 2.61x faster  |
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md)

> | **Geometric mean**                              | **(ref)**     | **2.51x faster**      |
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md)

> | ctx_decompression_writer_dickens.txt              | 8.67 ms    | 4.11 ms: 2.11x faster  |
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md)

> | **Geometric mean**                                | **(ref)**      | **2.03x faster**      |
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md)

> | **Geometric mean**                   | **(ref)** | **1.01x slower**     |
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md)

> | decompress_dickens.txt              | 2.13 ms | 4.00 ms: 1.88x slower |
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md)

> | **Geometric mean**                  | **(ref)**  |  **1.26x slower**  |
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md)

> **NOTE**: All benchmarks were performed using python package `pypref`, on a system equipped with an Apple M4 Max processor and 36GB of unified memory.
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/README.md)

> with open(filename, "rb") as f:         output = chunk_compression(f)         temp_file = tempfile.NamedTemporaryFile()         py_runner.bench_func(f"ctx_compression_writer_{name}", compressor_func, temp_file, output)
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/benches/bench_ctx_safelz4_compression.py)

> while _ := output.read(chunk_size):
>
> — [github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5f…](https://github.com/LVivona/safelz4/blob/09eb147e2757e3adcdddd8cb6f21647fa5fa3629/benches/bench_ctx_safelz4_decompression.py)

</details>
