# fec (Viterbi and Reed-Solomon decoders)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Forward error correction (Viterbi and Reed-Solomon)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Viterbi and CCSDS Reed-Solomon decoders bit-compatible with libfec; it beats libfec's best by 2-7% on the common k=7 and k=9 codes, about 2.8x on k=9 rate 1/3 and k=15, and 2-3x on Reed-Solomon.

| | |
|---|---|
| **Beats** | Phil Karn's libfec (C), built at -O2 from source; its fastest Viterbi decoders are the SSE2 assembly kernels that only build on 32-bit x86 |
| **Claimed result** | Decoded payload throughput, fec-64 vs libfec-32 (libfec's SSE2 best) vs libfec-64 (portable C): rate 1/2 k=7 158.1 vs 148.4 vs 16.6 Mbps; rate 1/2 k=9 65.9 vs 64.5 vs 2.6 Mbps; rate 1/3 k=9 60.7 vs 22.5 vs 2.4 Mbps; rate 1/6 k=15 1187.2 vs 415.0 vs 40.3 Kbps. fec-32 vs libfec-32: k=7 126.0 vs 148.4 Mbps and k=9 44.9 vs 64.5 Mbps (libfec faster). Reed-Solomon (255,223), clean block, general/CCSDS: fec-64 568/568 Mbps vs libfec-64 157/223 Mbps; two symbol errors 445/443 vs 150/207 Mbps; README: 'about 3x' on the general decoder and 'about 2x' on CCSDS. Rate 1/2 margins over libfec's best about 1.07x (k=7) and 1.02x (k=9) (derived from page data) |
| **Workload** | libfec's vtest programs decode 2048-bit frames with soft decisions (200,000 frames for k=7 and k=9, 2,000 for k=15) and report decoded bits per second; rs_speedtest decodes (255,223) Reed-Solomon blocks over GF(2^8) with the general and CCSDS decoders, clean and with two symbol errors. fec is linked through its C-ABI shim (fec-shim), so the harness is identical; bit error rates are also compared and are equal or slightly better for fec. |
| **Metric** | throughput (decoded bits per second) |
| **Hardware** | AMD Ryzen 7 7840HS (Zen 4 laptop; fec uses AVX-512 where present) |
| **OS** | Linux (gcc multilib for the 32-bit builds); not stated further |
| **Toolchain** | Rust nightly with the simd feature (portable_simd), version not pinned; libfec built with its own configure at -O2 |
| **Measured** | 2026 |
| **Last commit** | 2026-08-07 |
| **Platforms** | Any target on stable Rust for the scalar decoders; the SIMD Viterbi decoder needs nightly and x86 SSE/AVX2/AVX-512 |
| **Install** | cargo add fec (features = ["simd"] on nightly); fec-shim provides libfec's C ABI as a drop-in |
| **Links** | [repository](https://github.com/brian-armstrong/fec) · [documentation](https://docs.rs/fec) · [benchmark](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md) |

## Verdict

Run through libfec's own test programs with only the library swapped, fec's 64-bit AVX-512 build beats libfec's best build on every code, but by 2% to 7% on the two most common Viterbi codes (rate 1/2, k=7 and k=9: 158.1 vs 148.4 Mbps, 65.9 vs 64.5 Mbps), and by about 2.7x to 2.9x only on rate 1/3 k=9 and rate 1/6 k=15. On a 32-bit target, where both sides run SSE, libfec's assembly is faster at k=7 and k=9. The Reed-Solomon win (about 2x to 3x, no SIMD on either side) is clear. Large gains over 64-bit libfec mostly reflect that libfec has no 64-bit SIMD path.

**Why tier A:** First-party, but the harness in shim/bench builds libfec from source and links libfec's own vtest and rs_speedtest programs against both libraries, the CPU is named, libfec's -O2 build is stated, and the results include rows where libfec wins; the nightly rustc version is not pinned.

## Use it when

- Software-defined radio or ground-station code decoding rate 1/3 or 1/6 convolutional codes, or CCSDS Reed-Solomon, on x86-64
- Replacing libfec in a 64-bit C codebase, where libfec has no SIMD path at all (fec-shim keeps the C ABI)

## Skip it when

- You need stable Rust: the SIMD decoder requires nightly
- A 32-bit x86 build of the rate 1/2 k=7 or k=9 codes: libfec's SSE2 assembly was faster there

## How it is fast

The Viterbi add-compare-select loop is written with portable_simd and dispatched at run time to AVX-512, AVX2 or SSE kernels with different layouts for small, wide and ultrawide trellises, so long-constraint and low-rate codes that libfec handles with SSE2 intrinsics get wider vectors; the Reed-Solomon decoder is a scalar table-driven implementation that runs the general and CCSDS codes at the same speed.

## What it costs

- Nightly-only for the SIMD path (portable_simd)
- Reed-Solomon over GF(2^8) only for now; wider fields are on the roadmap

## Problems with the evidence

- One laptop CPU; fec-64 uses AVX-512 on Zen 4, which libfec cannot, so results on AVX2-only machines may differ
- The k=7 and k=9 wins over libfec's best are within a few percent
- The 0.01 second timer in libfec's harness makes short runs noisy; the tables use higher trial counts to compensate

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> With the `simd` feature, `fec` decodes faster than libfec on every code. Measured through libfec's own test programs with only the codec library swapped, on a Zen4 laptop (Ryzen 7840HS).
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/README.md)

> [^a]: libfec's SIMD kernels are gated behind `#ifdef __i386__`, so its fastest     convolutional build is the 32-bit one, running Karn's SSE2 assembly. A     64-bit libfec build has no SIMD path at all.
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/README.md)

> It builds libfec from source (via libfec's own `configure`, at a known `-O2`) and links libfec's `vtest` programs against both libfec and the `fec` shim.
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> | fec-64     | 158.1 Mbps | | libfec-64  |  16.6 Mbps | | fec-32     | 126.0 Mbps | | libfec-32  | 148.4 Mbps |
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> | fec-64     |  65.9 Mbps | | libfec-64  |   2.6 Mbps | | fec-32     |  44.9 Mbps | | libfec-32  |  64.5 Mbps |
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> | fec-64     |  60.7 Mbps | | libfec-64  |   2.4 Mbps | | fec-32     |  43.2 Mbps | | libfec-32  |  22.5 Mbps |
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> | fec-64     | 1187.2 Kbps | | libfec-64  |   40.3 Kbps | | fec-32     |  587.7 Kbps | | libfec-32  |  415.0 Kbps |
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> | fec-64     | 568 Mbps | 568 Mbps | | libfec-64  | 157 Mbps | 223 Mbps |
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> | fec-64     | 445 Mbps | 443 Mbps | | libfec-64  | 150 Mbps | 207 Mbps |
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> The Reed-Solomon comparison uses libfec's `rs_speedtest`, decoding a (255,223) block over GF(2^8).
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> so `fec` leads by more on the general decoder (about 3x) than on the CCSDS decoder (about 2x)
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> **Throughput** is decoded payload bits per second, higher is better. Trial counts are 200,000 frames for the k=7 and k=9 codes and 2,000 frames for k=15.
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> For the smaller codes that is enough frames to be noise-dominated by the 0.01 second timer
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/shim/BENCH.md)

> - **Nightly toolchain** — the SIMD decoder uses `portable_simd`.
>
> — [github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c…](https://github.com/brian-armstrong/fec/blob/7c03cc32431532c9fc6fa1a279c381c7ddc441d3/BENCH.md)

</details>
