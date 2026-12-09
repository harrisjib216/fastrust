# xsnappy (Snappy port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Rust Snappy port whose 2.5-5x lead over C++ rests on a prebuilt DLL that runs several times slower than C++ Snappy measured elsewhere; snap is faster than xsnappy.

| | |
|---|---|
| **Beats** | Google's C++ Snappy (a prebuilt libsnappy.dll committed to the repository) |
| **Claimed result** | Claimed: compress urls 102.937 M/s (cpp) vs 461.47 M/s; decompress txt2 176.779 M/s vs 488.38 M/s; decompress html 542.587 M/s vs 1.4985 G/s. Reference: rust-snappy README has C++ Snappy 1.1.8 at 916.6 MB/sec (txt2 decompress) and 566.3 MB/sec (urls compress) on an i7-6900K |
| **Workload** | Compress and decompress the Snappy test corpus, allocating a fresh output Vec per call |
| **Metric** | Throughput (Criterion) |
| **Hardware** | Intel i7-8700K |
| **OS** | Windows (prebuilt DLL) |
| **Last commit** | 2021-02-28 |
| **Platforms** | Any Rust target |
| **Install** | cargo add xsnappy |
| **Links** | [repository](https://github.com/blackredscarf/xsnappy) · [documentation](https://docs.rs/xsnappy) · [benchmark](https://github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b3ba452d2622/README.md) |

## Verdict

The README shows xsnappy 2.5-5x faster than 'cpp', but the C++ numbers are far below what C++ Snappy normally does. Its txt2 decompression is 176.779 M/s here, while rust-snappy's README measured C++ Snappy 1.1.8 at 916.6 MB/sec on the same file on a similar i7-6900K. xsnappy's own 488.38 M/s is about half of that and of snap's 1001.8. The C++ side is a libsnappy.dll of unknown version and build flags shipped in the repository, which looks like an unoptimised build. On the same comparison xsnappy also compresses urls at 461.47 M/s against 566.3 MB/sec for C++ and 542.0 for snap. xsnappy is a single 2021 release.

**Why tier C:** First-party Criterion results with the CPU named; the baseline binary's build is unknown.

## Use it when

- Never in preference to snap

## Skip it when

- Always: use snap (BurntSushi/rust-snappy), which matches C++ Snappy

## How it is fast

A straightforward port of the Go/C++ Snappy block format; no technique beyond the reference design.

## What it costs

- Raw block format only

## Problems with the evidence

- The C++ baseline is a committed libsnappy.dll of unknown version and flags
- Single release in 2021

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks were run on an Intel i7-8700K.
>
> — [github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b…](https://github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b3ba452d2622/README.md)

> compress/zflat01_urls           102.937 M/s           461.47 M/s
>
> — [github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b…](https://github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b3ba452d2622/README.md)

> decompress/uflat00_html         542.587 M/s           1.4985 G/s
>
> — [github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b…](https://github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b3ba452d2622/README.md)

> decompress/uflat06_txt2         176.779 M/s           488.38 M/s
>
> — [github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b…](https://github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b3ba452d2622/README.md)

> needn't install anything on Windows because I have added the `libsnappy.dll` in this directory.
>
> — [github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b…](https://github.com/blackredscarf/xsnappy/blob/370c7541ad810f2b94b1d0b0b989b3ba452d2622/snappy_test/README.md)

> decompress/uflat07_txt2 1.09 130.2±0.93µs 916.6 MB/sec 1.00 119.2±0.96µs 1001.8 MB/sec
>
> — [github.com/BurntSushi/rust-snappy/blob/26973271c231caca7619107a4b90…](https://github.com/BurntSushi/rust-snappy/blob/26973271c231caca7619107a4b9033a1cbfd3139/README.md)

> compress/zflat01_urls 1.00 1182.3±8.89µs 566.3 MB/sec 1.04 1235.3±11.99µs 542.0 MB/sec
>
> — [github.com/BurntSushi/rust-snappy/blob/26973271c231caca7619107a4b90…](https://github.com/BurntSushi/rust-snappy/blob/26973271c231caca7619107a4b9033a1cbfd3139/README.md)

> These benchmarks were run with Snappy/C++ 1.1.8.
>
> — [github.com/BurntSushi/rust-snappy/blob/26973271c231caca7619107a4b90…](https://github.com/BurntSushi/rust-snappy/blob/26973271c231caca7619107a4b9033a1cbfd3139/README.md)

> Benchmarks were run on an Intel i7-6900K.
>
> — [github.com/BurntSushi/rust-snappy/blob/26973271c231caca7619107a4b90…](https://github.com/BurntSushi/rust-snappy/blob/26973271c231caca7619107a4b9033a1cbfd3139/README.md)

</details>
