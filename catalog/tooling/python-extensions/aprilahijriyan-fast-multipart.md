# fast-multipart (streaming multipart/form-data parser for Python in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, memchr)` · `No license file in the repository` · 🟡 stale

> A callback-based multipart parser in Rust, about 2.5-3x faster than the pure-Python multipart package on large uploads; the 4.1x small-file figure is import time.

| | |
|---|---|
| **Beats** | multipart 1.2.1 (pure-Python PushMultipartParser) |
| **Claimed result** | 413 B: 0.0006s vs 0.0026s (4.1x); 8 MB: 0.0055s vs 0.0165s (3.0x); 80 MB: 0.0433s vs 0.1039s (2.4x); 1000 MB: 0.4324s vs 1.2743s, 2.3 GB/s vs 784.8 MB/s (2.9x) |
| **Workload** | Feeding synthetic multipart bodies in 4 KB chunks to each parser with no-op callbacks |
| **Metric** | mean wall time of 10 iterations (including parser setup and the import statement) |
| **Toolchain** | Release build with opt-level 3 and LTO |
| **Last commit** | 2025-07-25 |
| **Platforms** | CPython wheels |
| **Install** | pip install fast-multipart |
| **Links** | [repository](https://github.com/aprilahijriyan/fast-multipart) · [documentation](https://pypi.org/project/fast-multipart/) · [benchmark](https://github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc711099c79ceb8caa1bf2d91/README.md) |

## Verdict

The 'up to 4.1x faster' headline is the 413-byte case, where both parsers take milliseconds: the timed block calls the setup function that runs `import multipart` / `import fast_multipart` and builds the parser, and the average over 10 iterations includes the first, import-paying one, so that row mostly measures import time. On payloads of 8 MB to 1000 MB the gain is 2.4x to 3.0x, measured on synthetic bodies whose files are a single repeated byte ('x'), with no hardware or Python version given.

**Why tier C:** First-party; the benchmark script is public, but no machine, OS or Python version is stated and each figure is a mean of 10 runs on synthetic payloads.

## Use it when

- Servers parsing large multipart uploads where parser CPU time matters

## Skip it when

- Typical small forms: the parser is not the bottleneck and the measured small-payload gain is an artifact
- You need the multipart package's higher-level form API

## How it is fast

Boundary search uses memchr over each fed chunk in Rust and field data is handed to callbacks as byte slices, instead of the pure-Python parser's generator of event objects.

## What it costs

- Single 0.1.0 release; not updated since July 2025

## Problems with the evidence

- Timed region includes the import statement and parser construction; the 413-byte row is dominated by it
- Synthetic payloads of one repeated byte
- No hardware or Python version stated
- No license file or license field in the repository

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | **Small (413 B)** | fast-multipart | 0.0006s  | 623.1 KB/s     | **4.1x faster**  | |                   | multipart      | 0.0026s  | 152.6 KB/s     |                  |
>
> — [github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc7110…](https://github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc711099c79ceb8caa1bf2d91/README.md)

> | **Medium (8 MB)** | fast-multipart | 0.0055s  | 1.4 GB/s       | **3.0x faster**  | |                   | multipart      | 0.0165s  | 483.6 MB/s     |                  | | **Large (80 MB)** | fast-multipart | 0.0433s  | 1.8 GB/s       | **2.4x faster**  | |                   | multipart      | 0.1039s  | 770.2 MB/s     |                  |
>
> — [github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc7110…](https://github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc711099c79ceb8caa1bf2d91/README.md)

> | **2XL (1000 MB)** | fast-multipart | 0.4324s  | 2.3 GB/s       | **2.9x faster**  | |                   | multipart      | 1.2743s  | 784.8 MB/s     |                  |
>
> — [github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc7110…](https://github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc711099c79ceb8caa1bf2d91/README.md)

> with Timer() as t:                 callback = module_init(self)
>
> — [github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc7110…](https://github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc711099c79ceb8caa1bf2d91/benchmark/benchmark.py)

> def multipart_init(self: Benchmark):     try:         import multipart
>
> — [github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc7110…](https://github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc711099c79ceb8caa1bf2d91/benchmark/benchmark.py)

> file_content = b"x" * (4 * 1024 * 1024)  # 4MB
>
> — [github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc7110…](https://github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc711099c79ceb8caa1bf2d91/benchmark/benchmark.py)

> multipart==1.2.1
>
> — [github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc7110…](https://github.com/aprilahijriyan/fast-multipart/blob/857e467ea7936e9cc711099c79ceb8caa1bf2d91/benchmark/requirements.txt)

</details>
