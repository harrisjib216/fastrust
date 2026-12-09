# yolow64 (SIMD Base64, against the base64 crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> SIMD Base64 codec that encoded and decoded 1 MiB about 10x faster than the base64 crate's default engine and 2x-2.5x faster than its SIMD engine on an AVX2 desktop, with strict RFC 4648 validation.

| | |
|---|---|
| **Beats** | The base64 crate 0.23.1, with its default scalar GeneralPurpose engine and with its runtime-AVX2 Simd engine |
| **Claimed result** | Intel Core i7-10700, one pinned core, GB/s at 1 MiB: encode yolow64 22.6, base64 scalar 2.5, base64 Simd engine 9.2; decode 21.5, 2.1 and 10.7. Short 32-byte input, ns/call: encode 7.90 vs 19.12 and 20.59; decode 5.69 vs 32.17 and 35.82. That is about 9x-10x the scalar engine and 2x-2.5x the SIMD engine at 1 MiB (derived from page data) |
| **Workload** | Standard-alphabet Base64 encode and strict decode of 8 B to 4 MiB inputs in 64-byte aligned, preallocated, reused buffers, eight libraries in one process with rotating order |
| **Metric** | throughput (GB/s) and latency (ns/call), median of three process medians |
| **Hardware** | Intel Core i7-10700 (Comet Lake, AVX2/BMI2, no AVX-512), pinned to one core; shared machine |
| **OS** | Linux x86-64 |
| **Toolchain** | Rust 1.99.0, release profile, fat LTO, one codegen unit |
| **Measured** | 2026-11-27 |
| **Last commit** | 2026-12-06 |
| **Platforms** | x86-64 (SSE to AVX-512 VBMI) and AArch64 NEON with scalar fallback; MSRV 1.89 |
| **Install** | cargo add yolow64 |
| **Links** | [repository](https://github.com/yolow92/yolow64) · [documentation](https://docs.rs/yolow64) · [benchmark](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md) |

## Verdict

On an i7-10700 with AVX2, yolow64 encoded 1 MiB at 22.6 GB/s and decoded it at 21.5 GB/s, about 9-10x the base64 crate's scalar engine (2.5 and 2.1 GB/s) and 2-2.5x its SIMD engine (9.2 and 10.7 GB/s); on 32-byte inputs it was 2.4x-5.7x faster. Against other SIMD crates (base64-turbo, encodify, simdutf) its lead is a few percent to about 1.3x.

**Why tier A:** First-party, but the comparison harness (benchmarks/compare) and raw CSVs are in the repository, all libraries run in one process on the same buffers, and the CPU, OS, Rust 1.99.0 and fat-LTO profile are stated.

## Use it when

- Base64 is a measurable cost: large payloads, MIME bodies, data URLs or many short tokens
- You can depend on a crate with substantial unsafe SIMD and inline assembly

## Skip it when

- You need a small, widely audited dependency; base64 is the conservative default
- You already use a SIMD Base64 crate (base64-turbo, encodify, simdutf), where the measured gains are mostly a few percent to 1.3x

## How it is fast

Runtime-dispatched SSE, AVX2, AVX-512 VBMI and NEON kernels translate 12-48 bytes per instruction group with shuffle-based lookups, software-pipelined so loads, translation and stores overlap; short inputs take dedicated 128-bit paths, and large buffers can use non-temporal stores or several threads. The base64 crate's default engine works a few bytes at a time through lookup tables.

## What it costs

- Large unsafe and inline-asm surface compared with the base64 crate
- A different API (slice, uninit and raw-pointer entry points) from base64's Engine trait

## Problems with the evidence

- The full eight-library tables are the v0.4.0 snapshot (2026-11-27); the README's newer v0.5 tables compare only SIMD crates
- The benchmark machine is shared with schedutil active, and the author says run-to-run noise is not negligible
- A very young single-author crate (0.1 to 0.5 in weeks) with heavy unsafe and inline assembly
- On Zen 5 with AVX-512 the newer tables show other libraries ahead at some sizes (64 KiB encode, 4 MiB decode)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> - Intel Core i7-10700 (Comet Lake), Linux x86-64, AVX2/BMI2, no AVX-512. - Rust 1.99.0, release profile, fat LTO, one codegen unit. - Pinned to CPU 4 with `taskset -c 4` (and `taskset -c 0-7` for 8-worker parallel runs on i7-10700; `taskset -c 0-3` for 4-worker parallel runs); the machine is shared and `schedutil` is active, so run-to-run noise is not negligible.
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | base64-scalar | [`base64`](https://crates.io/crates/base64) 0.23.1 | `GeneralPurpose` (default features disabled for this engine) | | base64-simd-engine | `base64` 0.23.1 | `Simd` engine, runtime AVX2 |
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 32 | **7.90** | 19.12 | 20.59 | 13.77 | 13.04 | 12.96 | 13.86 | 9.41 |
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 32 | **5.69** | 32.17 | 35.82 | 10.48 | 13.56 | 15.78 | 37.90 | 10.79 |
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> Encode:  | Input | yolow64 | base64-scalar | base64-simd-engine | base64-simd | base64-turbo | encodify | simdutf | Turbo-Base64 (default) | |---:|---:|---:|---:|---:|---:|---:|---:|---:| | 8192 | 23.0 | 2.5 | 10.1 | 10.8 | 21.0 | 21.4 | 19.4 | **23.8** | | 65536 | 23.3 | 2.5 | 10.0 | 10.7 | 21.1 | 21.3 | 19.2 | **23.5** | | 1048576 | **22.6** | 2.5 | 9.2 | 10.1 | 18.3 | 18.9 | 16.8 | 20.1 |
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> Decode:  | Input | yolow64 | base64-scalar | base64-simd-engine | base64-simd | base64-turbo | encodify | simdutf | Turbo-Base64 (full) | |---:|---:|---:|---:|---:|---:|---:|---:|---:| | 8192 | **21.7** | 2.1 | 12.4 | 8.1 | 18.9 | 19.7 | 16.1 | 19.4 | | 65536 | **21.5** | 2.1 | 12.2 | 7.9 | 17.8 | 18.0 | 14.3 | 19.5 | | 1048576 | **21.5** | 2.1 | 10.7 | 7.7 | 15.9 | 16.2 | 12.8 | 16.2 |
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> the full 8-library tables below remain at the v0.4.0 snapshot (2026-11-27)
>
> — [github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7…](https://github.com/yolow92/yolow64/blob/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

</details>
