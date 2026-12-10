# base64-turbo (SIMD Base64 codec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `0BSD OR Apache-2.0` · 🟢 active

> Base64 codec with runtime-dispatched AVX-512 VBMI, AVX2 and NEON kernels; 2-6x faster than the base64 crate's SIMD engine, level with C Turbo-Base64 on Zen 5.

| | |
|---|---|
| **Beats** | The base64 crate 0.23.1 with its Simd engine (Simd::standard); base64-simd, base64-ng, encodify and the C Turbo-Base64 as further references |
| **Claimed result** | Encode / decode GiB/s at 64 KiB: c8a.large (Zen 5) 80.0 / 107.5 vs base64 13.5 / 27.6 and Turbo-Base64 80.2 / 107.1; c7i.large (Sapphire Rapids) 27.7 / 41.6 vs 9.2 / 14.1; c8g.large (Graviton4) 10.9 / 10.4 vs 5.5 / 5.2. Peak 109.3 GiB/s encode, 126.2 GiB/s decode at 4 KiB. Encoding 32 bytes on c8a: 3.7765 ns vs 13.603 ns for base64. README headline: 104 GiB/s encode and 108 GiB/s decode on Zen 5 at 64 KiB. |
| **Workload** | Standard-alphabet Base64 encode and decode of in-memory buffers from 32 B to 10 MB, slice APIs, one core |
| **Metric** | throughput (GiB/s) and time per call (criterion median) |
| **Hardware** | AWS c8a.large (AMD EPYC 9R45, Zen 5), c7i.large (Xeon Platinum 8488C, Sapphire Rapids), c8g.large (Graviton4, NEON) |
| **OS** | Ubuntu |
| **Toolchain** | criterion 0.8; default target with runtime dispatch (no target-cpu in the reproduction command); rustc not stated (MSRV 1.93) |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-03 |
| **Platforms** | x86_64 (AVX-512 VBMI, AVX2) and aarch64 (NEON) with runtime dispatch; scalar fallback; no_std slice APIs; MSRV 1.93 |
| **Install** | cargo add base64-turbo |
| **Links** | [repository](https://tee-git.com/hacer-bark/base64-turbo) · [documentation](https://docs.rs/base64-turbo) · [benchmark](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md) |

## Verdict

Against base64 0.23's own SIMD engine it is 5.9x faster to encode and 3.9x to decode at 64 KiB on Zen 5, about 3x on Sapphire Rapids and 2x on Graviton4 (derived from page data), and it ties the C Turbo-Base64 on Zen 5. The headline '104 GiB/s encode at 64 KiB' doesn't match the README's own table (80.0 GiB/s on the same CPU and size).

**Why tier B:** First-party criterion harness and raw results on three named AWS instances, plus an independent run by the author of the competing yolow64 on a named AVX2 CPU with toolchain, pinning and method stated, comparing against the same base64 0.23.1 SIMD engine.

## Use it when

- Base64 throughput matters (large payloads, data URIs, bulk API traffic) on Zen 4/5 or Ice Lake and later
- You want SIMD Base64 without unsafe in your own dependency tree beyond one verified crate

## Skip it when

- Inputs are short strings where per-call overhead dominates and base64 is already fine
- Custom alphabets on AVX2, which fall back to scalar

## How it is fast

On AVX-512 VBMI the 64-symbol alphabet fits one byte-permute lookup, so 48 input bytes become 64 output characters in a handful of instructions; AVX2 computes the RFC 4648 mapping arithmetically and NEON uses table lookups. The crate itself forbids unsafe; vector loads and stores go through cpu-dispatch, whose memory accesses are Kani-proved.

## What it costs

- Custom alphabets lose the AVX2 kernel
- Depends on the cpu-dispatch crate for its unsafe vector operations

## Problems with the evidence

- The README headline (104 GiB/s encode at 64 KiB on Zen 5) disagrees with its own table and raw results (about 80 GiB/s)
- c8a/c7i/c8g .large instances are 2-vCPU machines; one core measured
- Turbo-Base64 comparison uses the author's C harness
- The author of the competing yolow64 measured base64-turbo 0.6.0 independently in November 2026 on an AVX2-only Intel Core i7-10700 (pinned core, shared machine): at 64 KiB it encoded at 21.1 GB/s against 10.0 GB/s for base64 0.23.1's SIMD engine (2.1x) and decoded at 17.8 vs 12.2 GB/s (1.5x), behind the C Turbo-Base64 (23.5 and 19.5 GB/s) and yolow64 (ratios derived from page data).

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-10</summary>

> **A Base64 codec that peaks past 100 GiB/s, without a line of `unsafe` of its own.**  * **Fast.** AVX-512 VBMI, AVX2 and NEON kernels, picked at runtime. 104 GiB/s encode and   108 GiB/s decode on AMD Zen 5, the fastest Rust crate measured at 64 KiB.
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> `cargo bench` ([criterion.rs](https://github.com/bheisler/criterion.rs)), every library on the same core. Encode / decode at **64 KiB**, in GiB/s:  | Library | Lang | Verified `unsafe` | `c8a.large` | `c7i.large` | `c8g.large` | | :--- | :---: | :--- | ---: | ---: | ---: | | **base64-turbo** | Rust | Kani + Fuzz | 80.0 / **107.5** | **27.7** / **41.6** | **10.9** / **10.4** | | [Turbo-Base64](http…
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> * **Peak:** 109.3 GiB/s encode, 126.2 GiB/s decode (both 4 KiB) on `c8a`. At 32 B,   latency is ~3.8 ns to encode and ~5.5 ns to decode. * **Turbo-Base64** is the one to beat. We lead encode by 16–36% at 32 B, 512 B, 4 KiB,   1 MiB and 10 MB, and decode by ~14% at 1 MiB. It leads decode at 512 B and 4 KiB by   4–13%. At 64 KiB, 512 KiB and 10 MB decode, and 64 KiB and 512 KiB encode, the two   tra…
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> * **`base64`** is the only other crate with verification beyond fuzzing (MIRI), and runs   at a quarter to a sixth of the speed.  † Built from upstream with its own per-kernel flags; the C-side harness is ours, so take its margins as approximate.
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> let std_engine = Simd::standard(GeneralPurposeConfig::new());
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/benches/encoding_bench.rs)

> Benchmarking Base64_Performances/Encode/Turbo/32   time:   [3.7734 ns 3.7765 ns 3.7799 ns]   thrpt:  [7.8844 GiB/s 7.8916 GiB/s 7.8980 GiB/s]
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/benches/results/c8a-large-latest.txt)

> Benchmarking Base64_Performances/Encode/Std/32   time:   [13.585 ns 13.603 ns 13.624 ns]   thrpt:  [2.1876 GiB/s 2.1908 GiB/s 2.1938 GiB/s]
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/benches/results/c8a-large-latest.txt)

> Benchmarking Base64_Performances/Encode/Turbo/65536   time:   [762.20 ns 762.50 ns 762.79 ns]   thrpt:  [80.016 GiB/s 80.047 GiB/s 80.078 GiB/s]
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/benches/results/c8a-large-latest.txt)

> Benchmarking Base64_Performances/Encode/Std/65536   time:   [4.5344 µs 4.5364 µs 4.5384 µs]   thrpt:  [13.449 GiB/s 13.455 GiB/s 13.460 GiB/s]
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/benches/results/c8a-large-latest.txt)

> | base64-simd-engine | `base64` 0.23.1 | `Simd` engine, runtime AVX2 |
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | base64-turbo | [`base64-turbo`](https://crates.io/crates/base64-turbo) 0.6.0 | `STANDARD` |
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> - Intel Core i7-10700 (Comet Lake), Linux x86-64, AVX2/BMI2, no AVX-512.
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> remain at the v0.4.0 snapshot (2026-11-27)
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | Input | yolow64 | base64-scalar | base64-simd-engine | base64-simd | base64-turbo | encodify | simdutf | Turbo-Base64 (default) |
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 65536 | 23.3 | 2.5 | 10.0 | 10.7 | 21.1 | 21.3 | 19.2 | **23.5** |
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 65536 | **21.5** | 2.1 | 12.2 | 7.9 | 17.8 | 18.0 | 14.3 | 19.5 |
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

</details>
