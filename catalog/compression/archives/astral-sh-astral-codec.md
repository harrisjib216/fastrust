# tar-codec (Astral's tar reader and writer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Strict tar parser and writer used by uv; about 2x to 8x faster than astral-tokio-tar, but against the tar crate only faster on many small files and slower on a single large one.

| | |
|---|---|
| **Beats** | The tar crate 0.4.46 (and astral-tokio-tar 0.7.0, uv's previous tar implementation) |
| **Claimed result** | Blog: "roughly twice as fast as our previous tar implementation (astral-tokio-tar)". BENCHMARKS.md (2026-09-30), tar-codec vs tar vs astral-tokio-tar: encode 1 × 16 MiB 9.21 ms vs 6.44 ms (0.70×) vs 67.16 ms (7.29×); encode 1,024 × 1 KiB 20.91 ms vs 37.27 ms (1.78×) vs 178.10 ms (8.52×); extract ustar large 46.12 ms vs 46.46 ms (1.01×) vs 45.46 ms (0.99×); extract ustar many-small 64.33 ms vs 101.62 ms (1.58×) vs 138.32 ms (2.15×), where the multiplier is the baseline's time relative to tar-codec |
| **Workload** | Recursive directory encoding (one 16 MiB file; 1,024 files of 1 KiB) and extraction of ustar archives (large file; many small files); medians of 100 samples, one iteration each |
| **Metric** | wall time (median) |
| **Hardware** | CodSpeed Graviton macro runner (ARM64) |
| **OS** | Ubuntu 22.04 |
| **Toolchain** | Rust 1.98.1, Cargo's default bench profile; codspeed-divan-compat 5.0.2 |
| **Measured** | 2026-09-30 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target uv supports (Linux, macOS, Windows) |
| **Install** | cargo add tar-codec |
| **Links** | [repository](https://github.com/astral-sh/astral-codec) · [documentation](https://docs.rs/tar-codec) · [benchmark](https://github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c9333363f53f1e4/crates/tar-codec/BENCHMARKS.md) |

## Verdict

The "roughly twice as fast" claim is against astral-tokio-tar, and holds there for encoding and many-small extraction. Against the default tar crate the results are mixed: tar-codec is 1.78x and 1.58x faster on many small files, level on a large extraction, and slower encoding a single 16 MiB file (tar takes 0.70x of its time).

**Why tier A:** First-party, but the benches and CI workflow are public, and BENCHMARKS.md states the commit, CodSpeed Graviton runner, Ubuntu 22.04, Rust 1.98.1, the bench profile and the versions of both baselines.

## Use it when

- You parse untrusted tar archives (for example Python source distributions) and want a strict parser that refuses differential-prone input
- Your archives hold many small files, where it beat the tar crate by 1.6x to 1.8x

## Skip it when

- You mostly pack or unpack a few large files, where the tar crate was as fast or faster
- You need to read the malformed archives that lenient parsers accept; tar-codec deliberately refuses some of them

## How it is fast

Separates a zero-copy framing layer (tar-framing) from the codec and processes headers without the per-entry async machinery of the tokio-tar family, which mostly pays off when an archive has many small entries; it also rejects ambiguous archives instead of guessing.

## What it costs

- Strictness: archives that other tools accept may be rejected
- Smaller ecosystem and fewer features than the tar crate

## Problems with the evidence

- The blog's "twice as fast" compares against astral-tokio-tar, an async fork of tar-rs, not against the synchronous tar crate most code uses
- One CI runner type (Graviton) and one run of 100 samples per row
- Version 0.0.x: the API is young

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> tar-codec is roughly twice as fast as our previous tar implementation (astral-tokio-tar) while also reducing uv's exposure to parser differentials and other security risks.
>
> — [astral.sh/blog/tar-codec](https://astral.sh/blog/tar-codec)

> ## Results (2026-09-30)
>
> — [github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c93…](https://github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c9333363f53f1e4/crates/tar-codec/BENCHMARKS.md)

> Wall-clock measurements at `b6c7f43`, on a CodSpeed Graviton macro runner (ARM64, Ubuntu 22.04).
>
> — [github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c93…](https://github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c9333363f53f1e4/crates/tar-codec/BENCHMARKS.md)

> Built with Rust 1.98.1 and Cargo's default bench profile, using `tar` 0.4.46, `astral-tokio-tar` 0.7.0, and `codspeed-divan-compat` 5.0.2.
>
> — [github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c93…](https://github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c9333363f53f1e4/crates/tar-codec/BENCHMARKS.md)

> | large: 1 × 16 MiB | 9.21 ms | 6.44 ms (0.70×) | 67.16 ms (7.29×) | | many-small: 1,024 × 1 KiB | 20.91 ms | 37.27 ms (1.78×) | 178.10 ms (8.52×) |
>
> — [github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c93…](https://github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c9333363f53f1e4/crates/tar-codec/BENCHMARKS.md)

> | ustar large | 46.12 ms | 46.46 ms (1.01×) | 45.46 ms (0.99×) | | ustar many-small | 64.33 ms | 101.62 ms (1.58×) | 138.32 ms (2.15×) |
>
> — [github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c93…](https://github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c9333363f53f1e4/crates/tar-codec/BENCHMARKS.md)

> Times are medians of 100 samples from one run, with one iteration per sample. Parentheses give elapsed time relative to `tar-codec`; below 1.00× is faster.
>
> — [github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c93…](https://github.com/astral-sh/astral-codec/blob/762eacb309ababe552e6d0ae8c9333363f53f1e4/crates/tar-codec/BENCHMARKS.md)

</details>
