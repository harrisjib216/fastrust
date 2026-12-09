# av1oxide (pure-Rust AV1 decoder reimplementing dav1d)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-2-Clause` · 🟢 active

> Pure-Rust, libdav1d-ABI-compatible AV1 decoder: 1.2x to 1.4x slower than dav1d overall, faster on one of sixteen workloads.

| | |
|---|---|
| **Beats** | dav1d (C, GitHub master at 114addd) |
| **Claimed result** | Single thread, eight workloads: total 1,412.11 ms vs dav1d 1,022.08 ms (1.382× dav1d's time); multithreaded, eight workloads: 1,677.64 ms vs 1,396.28 ms (1.202×). Faster than dav1d only on vq002 at t=8: 216.41 ms vs 252.03 ms (0.859×). Versus its own 0.6.1: 0.788× and 0.673× the time |
| **Workload** | Decode-call time for eight single-thread and eight multithreaded AV1 workloads (Argon and dav1d test streams, film grain, 8K 4:4:4, many-tile monochrome), excluding I/O, demuxing and hashing; every run matched dav1d's output MD5. |
| **Metric** | decode time (median of seven runs, five for multithreaded) |
| **Hardware** | AMD Ryzen 9 9950X3D (Zen 5, AVX-512) |
| **OS** | Linux x86_64 |
| **Toolchain** | Rust 1.100.1 |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | x86_64, aarch64, wasm32 (SIMD); scalar fallback on arm32, riscv64, loongarch64, powerpc64le; no_std + alloc |
| **Install** | cargo add av1oxide |
| **Links** | [repository](https://github.com/hakantr/av1oxide) · [documentation](https://docs.rs/av1oxide) · [benchmark](https://github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35eb4c31/README.md) |

## Verdict

Its own tables show it slower than dav1d overall: 1.382x dav1d's decode time across eight single-thread workloads and 1.202x across eight multithreaded ones. The 'faster decoding' headline compares with its own previous release, and the one workload where it beats dav1d is vq002 at 8 threads (216.41 against 252.03 ms). It is a memory-safe dav1d replacement that is within 1.1x to 1.5x of it, not a faster one.

**Why tier C:** First-party; CPU, rustc version, dav1d revision, pinning and medians are stated, but the timing harness is not in the repository.

## Use it when

- You want a memory-safe, pure-Rust AV1/AVIF decoder or a drop-in libdav1d.so with no C toolchain, and can accept 20-40% more decode time

## Skip it when

- Raw decode speed matters most: dav1d is faster on 15 of the 16 measured workloads

## How it is fast

Hand-written SIMD for every DSP slot dav1d has (SSE2 to AVX-512, NEON, wasm simd128) behind capability tokens, tile and frame threading, and a persistent worker pool for post-filters.

## What it costs

- Slower than dav1d in exchange for memory safety and no C dependency

## Problems with the evidence

- The 'faster decoding' release note is relative to av1oxide 0.6.1, not dav1d
- Peak memory is higher than dav1d on small streams, lower on large multithreaded ones
- First-party; harness not published

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> - Faster decoding. Across the eight single-thread benchmark workloads, decode time is 1.382× dav1d's and 0.788× that of `0.6.1`; across the eight multithreaded workloads it is 1.202× dav1d's and 0.673× that of `0.6.1`. `vq002` at `t=8` now decodes faster than dav1d.
>
> — [github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35…](https://github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35eb4c31/README.md)

> They were taken on an AMD Ryzen 9 9950X3D (Zen 5, AVX-512) running Linux `x86_64` with Rust `1.100.1`. All three decoders ran in the same harness, which times only the decode calls (packet submission and picture retrieval) and excludes file I/O, demuxing and hashing.
>
> — [github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35…](https://github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35eb4c31/README.md)

> | **Total** | **1,792.13** | **1,412.11** | **1,022.08** | **1.382×** | **0.788×** | |
>
> — [github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35…](https://github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35eb4c31/README.md)

> | `vq002`, `t=8`, `mfd=1`, 10 passes | 254.66 | 216.41 | 252.03 | 0.859× | 0.850× | 11.3 / 7.0 |
>
> — [github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35…](https://github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35eb4c31/README.md)

> | **Total** | **2,494.07** | **1,677.64** | **1,396.28** | **1.202×** | **0.673×** | |
>
> — [github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35…](https://github.com/hakantr/av1oxide/blob/7da0553887e0137c3f366639b8e97f9b35eb4c31/README.md)

</details>
