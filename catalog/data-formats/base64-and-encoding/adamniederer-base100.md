# base100 (base💯 emoji encoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0` · 🟡 stale

> Encodes each byte as one emoji; it piped 247 MiB/s against GNU base64's 232 MiB/s, and 2.4x base64 with 2017 AVX2 code since replaced.

| | |
|---|---|
| **Beats** | GNU coreutils base64 8.28 |
| **Claimed result** | Scalar, /dev/urandom through pv: base100 247MiB/s vs base64 232MiB/s encoding, 233MiB/s vs 176MiB/s for encode plus decode. AVX2 build on a weaker machine, /dev/zero: 1.14GiB/s vs 479MiB/s encoding, 412MiB/s vs 110MiB/s round trip. |
| **Workload** | Pipe /dev/urandom or /dev/zero through pv into the encoder (and decoder) and to /dev/null |
| **Metric** | throughput of input bytes (MiB/s shown by pv) |
| **OS** | Linux |
| **Toolchain** | base100 0.4.1; SIMD build with nightly and RUSTFLAGS="-C target-cpu=native" --features simd |
| **Measured** | 2017-10 |
| **Last commit** | 2025-01-09 |
| **Platforms** | Any Rust target; SIMD path needs nightly |
| **Install** | cargo install base100 |
| **Links** | [repository](https://github.com/AdamNiederer/base100) · [documentation](https://docs.rs/base100) · [benchmark](https://github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859373d3bcdc1/README.md) |

## Verdict

The scalar figures are close (247 vs 232 MiB/s encoding, within what a /dev/urandom source and pv can resolve), and the larger AVX2 gap (1.14 GiB/s vs 479 MiB/s) was measured in 2017 with hand-written assembly that the 2025 code replaced with portable_simd. The two tools also produce different encodings, base100 output being about 3x larger than its input, so the comparison does not tell a base64 user anything.

**Why tier C:** First-party pv measurements with both tool versions stated; no hardware, the SIMD run on a different, unnamed machine.

## Use it when

- You want hashes or short binary values shown as emoji for people to compare at a glance

## Skip it when

- You need a standard, compact or interoperable encoding: base64 output is about a third the size
- AGPL licensing is a problem for your project

## How it is fast

Each input byte maps to a fixed 4-byte UTF-8 emoji by two additions and a shift, with no lookup table, 3-byte grouping or padding, so the loop vectorizes; the SIMD build processes many bytes per instruction.

## What it costs

- Output about 3x the input size (4 bytes per input byte)
- SIMD path requires nightly Rust

## Problems with the evidence

- Different encodings with different output sizes; throughput is measured on input bytes
- The scalar runs read /dev/urandom, which may cap both tools; the gap is 6%
- The SIMD numbers came from a different machine and from x86-64 assembly removed in 2025 in favour of portable_simd

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> base64 (GNU coreutils) 8.28
>
> — [github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859…](https://github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859373d3bcdc1/README.md)

> $ cat /dev/urandom | pv | base100 > /dev/null  [ 247MiB/s]  $ cat /dev/urandom | pv | base64 > /dev/null  [ 232MiB/s]  $ cat /dev/urandom | pv | base100 | base100 -d > /dev/null  [ 233MiB/s]  $ cat /dev/urandom | pv | base64 | base64 -d > /dev/null  [ 176MiB/s]
>
> — [github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859…](https://github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859373d3bcdc1/README.md)

> Please note that the below benchmarks were taken on a significantly weaker machine than the above benchmarks, and cannot be directly compared.
>
> — [github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859…](https://github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859373d3bcdc1/README.md)

> $ cat /dev/zero | pv | ./base100 > /dev/null  [1.14GiB/s]  $ cat /dev/zero | pv | base64 > /dev/null  [ 479MiB/s]  $ cat /dev/zero | pv | ./base100 | ./base100 -d > /dev/null  [ 412MiB/s]  $ cat /dev/zero | pv | base64 | base64 -d > /dev/null  [ 110MiB/s]
>
> — [github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859…](https://github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859373d3bcdc1/README.md)

> On a machine supporting AVX2, base💯 gains a 4x performance boost via some hand-tuned x86-64 assembly.
>
> — [github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859…](https://github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859373d3bcdc1/README.md)

> It bloats the size of your data by around 3x,
>
> — [github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859…](https://github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859373d3bcdc1/README.md)

> #![cfg_attr(feature = "simd", feature(portable_simd))]
>
> — [github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859…](https://github.com/AdamNiederer/base100/blob/4d1650f5edffcec935f5cfd5a79859373d3bcdc1/src/lib.rs)

</details>
