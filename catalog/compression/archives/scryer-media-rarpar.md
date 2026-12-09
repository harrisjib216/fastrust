# rarpar (RAR extraction and PAR2/PAR3 repair CLI, with the par2-rs and reedsolomon-rs crates)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Mixed licensing · `Rust` · `GPL-3.0-or-later AND UnRAR restriction for the CLI; Apache-2.0 for the par2-rs, par3-rs and reedsolomon-rs crates` · 🟢 active

> RAR extractor and PAR2/PAR3 repair tool; 1.3x to 3.1x faster than UnRAR and 1.4x to 3.1x faster than par2cmdline-turbo on heavy repairs across ten machines, with a few PAR2 shapes still slower.

| | |
|---|---|
| **Beats** | RARLAB's UnRAR 7.23 for RAR extraction, and par2cmdline-turbo 1.5.0 for PAR2 repair (1.4.0 on the carried-over Apple row); par3cmdline 0.0.1 for PAR3 |
| **Claimed result** | Geometric-mean speedup (reference time / rarpar time) on AMD EPYC 9R14 (Zen 4): 2.2× on stored-media extraction, 1.6× on compressed extraction and 3.1× on heavy PAR2 repair; across the other x86-64 and Arm machines 1.8× to 3.1×, 1.3× to 1.7× and 1.4× to 2.7× (7.8× on the carried-over Apple M5 Max row, against a slow macOS par2 build). Encrypted extraction gains up to 12.7×. Losing shapes: PAR2 missing-volume repair 0.80×–0.96× and PAR2 verification 0.75×–0.97×. PAR3 against par3cmdline: create 4.4×–7.1×, verify 5.2×–6.0×, repair 6.2×–10×. |
| **Workload** | The 43-case rarpar-bench corpus of real media, source text and machine code: RAR4/RAR5 store-mode, LZ, PPMd and encrypted extraction, and PAR2 verify, generate and repair (heavy repair = 28 and 250 damaged blocks); each case is a whole CLI run including discovery and integrity checks |
| **Metric** | wall time ratio (median of 7 runs), geometric mean per workload class |
| **Hardware** | 11 machines, including AMD EPYC 9R14 (Zen 4, 4 vCPU), Intel Xeon Platinum 8488C, Intel Core i5-1240P, AMD Ryzen 5 3600, Intel Atom C3538, Arm Cortex-A72, Neoverse N1 and V2, and Apple M5 Max |
| **OS** | Linux (Ubuntu 24.04 on the Zen 4 cloud machine), Windows and macOS |
| **Toolchain** | Rust 1.97.1; Linux rows measure the published static-musl release binary (rarpar 0.9.0 or 0.9.1) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (x86-64 and arm64, static musl builds), macOS, Windows |
| **Install** | Release binaries or Homebrew for the CLI; cargo add par2-rs or reedsolomon-rs for the libraries |
| **Links** | [repository](https://github.com/scryer-media/rarpar) · [documentation](https://docs.rs/par2-rs) · [benchmark](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md) |

## Verdict

Geometric means across ten re-measured machines put rarpar ahead of UnRAR on stored media (1.8x to 3.1x) and compressed archives (1.3x to 1.7x), and ahead of par2cmdline-turbo on heavy PAR2 repair (1.4x to 3.1x). The record itself lists the shapes that still lose: PAR2 missing-volume repair, PAR2 verification on cloud x86-64, and dense source text on two machines.

**Why tier A:** Whole-CLI runs of published release binaries on a 43-case corpus, with the harness in the repository, Rust 1.97.1, CPUs, OS versions, reference binaries and their SHA-256 values stated; median of 7 repeats with alternating order. First-party.

## Use it when

- You extract many stored or encrypted RAR archives, where the gain is largest
- You repair heavily damaged PAR2 sets or use PAR3, where par3cmdline is far slower

## Skip it when

- You mostly verify intact PAR2 sets or repair missing volumes on cloud x86-64 machines, where par2cmdline-turbo was as fast or faster
- You need to create RAR archives, which rarpar cannot do, or need a tool with an OSI-approved license end to end

## How it is fast

Reed-Solomon over GF(2^16) uses runtime-dispatched SIMD kernels (GFNI with AVX-512 or AVX2, AVX-512, AVX2, SSSE3, NEON), extraction and verification overlap on several threads, and stored or encrypted members avoid extra copies; UnRAR's decode is largely single-threaded.

## What it costs

- The CLI's licence combines GPL-3.0 with the UnRAR source restriction
- Only the library crates are on crates.io; the CLI ships as release binaries

## Problems with the evidence

- The Apple M5 Max row is from an older release (rarpar 0.3.3 against par2cmdline-turbo 1.4.0) measured under desktop load, and its PAR2 ratios are inflated by the macOS par2cmdline-turbo build being much slower than its Linux build
- rarpar 0.9.0 added a fixed cost of about 4 ms per small RAR5 case, which the record calls a regression
- PAR2 cases use canonical placement with rarpar's content-based relocation scan turned off; with it on, timings differ
- On Linux arm64 UnRAR is a source build because RARLAB publishes no binary, which the record notes changes its speed

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> How many times faster than the reference tools a whole `rarpar` run is (2.0× is half the time). The references are RARLAB's UnRAR and par2cmdline-turbo 1.5.0.
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/README.md)

> Encrypted extraction gains the most, up to 12.7×.
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/README.md)

> PAR3, against par3cmdline 0.0.1 on Alder Lake, Zen 2 and Denverton: creating is 4.4×–7.1× faster, verifying 5.2×–6.0×, repairing 6.2×–10×.
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/README.md)

> | AMD EPYC 9R14 (Zen 4) | x86-64 | GFNI + AVX-512 | 2.2× | 1.6× | 3.1× |
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

> | Intel Core i5-1240P (Alder Lake) | x86-64 | GFNI + AVX2 | 2.2× | 1.4× | 2.7× | | Intel Xeon Platinum 8124M (Skylake-SP) | x86-64 | AVX-512 | 1.8× | 1.3× | 2.2× |
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

> | AMD Ryzen 5 3600 (Zen 2) | x86-64 | AVX2 | 2.2× | 1.7× | 1.9× |
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

> | Apple M5 Max † | arm64 | NEON | 1.3× | 1.5× | 7.8× | | Arm Cortex-A72 | arm64 | NEON | 2.3× | 1.5× | 1.4× |
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

> | Arm Neoverse V2 | arm64 | NEON | 3.1× | 1.7× | 1.9× |
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

> PAR2 missing-volume repair   runs 0.80×–0.96× on eight of the ten machines. PAR2 verification runs   0.75×–0.97× on the four Intel and AMD cloud machines
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

> **Protocol.** One warmup and seven measured repeats per case, in a deterministic plan order, with the candidate and the reference alternating which one runs first so that ordering cannot bias a pair.
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

> | Rust toolchain | 1.97.1 |
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

> 4 vCPU · Ubuntu 24.04, Linux 6.17 · dispatch tier GFNI + AVX-512
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

> That binary is markedly   slower on macOS than the Linux and Windows builds of the same version, which   lifts every macOS PAR2 ratio here, including the 7.8× heavy-repair figure.
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

> Each small RAR5 case takes about 4 ms longer, so this is a fixed per-run cost and not a slower decoder. That is a regression in `rarpar 0.9.0`
>
> — [github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb24767056…](https://github.com/scryer-media/rarpar/blob/0f9009f61a23742776bfabb2476705600b538229/docs/benchmark.md)

</details>
