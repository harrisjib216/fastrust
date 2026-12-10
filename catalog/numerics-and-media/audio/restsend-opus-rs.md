# opus-rs (pure-Rust Opus encoder and decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Pure-Rust, unsafe-free port of libopus; on one AMD Zen 5 it encoded in 0.805 and decoded in 0.911 of libopus's time, per its maintainers.

| | |
|---|---|
| **Beats** | libopus 1.6.1 from nixpkgs, the reference C codec that the opus and audiopus crates and FFmpeg's libopus wrapper bind, with its run-time-detected SIMD kernels at the AVX2 level |
| **Claimed result** | opus-rs time / libopus time, geometric mean over 57 encode and decode cases on an idle AMD Zen 5: encoding 0.805, CELT/Hybrid encoding at complexity 9/10 0.773, decoding 0.911, high-bitrate CELT decoding (256–510 kbit/s) 1.005, deep PLC per concealed frame 0.878. That is about 1.24x faster encoding and 1.10x faster decoding (derived from page data) |
| **Workload** | 57 encode and decode cases: mono and stereo, 8-48 kHz, 2.5-60 ms frames, VoIP and audio applications, complexity 0-10, CBR and VBR, DTX, FEC and packet loss; deep PLC timed per concealed frame against libopus main built with its neural options. |
| **Metric** | time relative to libopus (geometric mean, below 1.0 means opus-rs is faster) |
| **Hardware** | AMD Zen 5 (model not stated), idle |
| **Toolchain** | Both at the AVX2 level with run-time CPU detection; libopus 1.6.1 from nixpkgs (libopus main for the deep PLC row); rustc version and flags not stated |
| **Measured** | 2026-11-18 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Any Rust target, including no_std without alloc; SSE2, SSE4.1 and AVX2 kernels chosen at run time on x86; NEON and wasm simd128 kernels for the SILK quantizer only |
| **Install** | cargo add opus-rs (imported as opus_rs); capi/ builds a libopus.so drop-in through Nix |
| **Links** | [repository](https://github.com/restsend/opus-rs) · [documentation](https://docs.rs/opus-rs) · [benchmark](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md) |

## Verdict

On the one machine measured, an AMD Zen 5 at the AVX2 level, the claim holds: opus-rs took 0.805 of libopus's time to encode and 0.911 to decode, as geometric means over 57 cases. The decode gain is under 10% and high-bitrate CELT decoding is at parity (1.005). aarch64 and wasm32 were not measured. The 57-case harness is not published, and the README's reproduction command names a bench target the repository doesn't have.

**Why tier C:** First-party. The CPU, libopus version and build, and the timing method (interleaved runs, minimum of 20, bootstrap intervals) are stated, but the harness behind the table is not in the repository, the rustc version is not stated, and the published Criterion bench measures internal kernels.

## Use it when

- You want Opus encoding or decoding without a C toolchain or libopus link, including no_std and WebAssembly builds
- You encode Opus on x86_64, where the measured gain is largest (about 0.77-0.81 of libopus's time)
- Your policy forbids unsafe code in dependencies: the crate is forbid(unsafe_code)

## Skip it when

- You decode high-bitrate CELT (256-510 kbit/s), where it measured at parity with libopus
- You run on aarch64 or wasm32 and need the speed: those targets were not benchmarked, and only the SILK quantizer has SIMD kernels there
- You need a codec with a long production track record: the README carries an LLM-generated warning badge

## How it is fast

opus-rs is a line-by-line port of libopus's float build that tracks libopus main and is tested bit for bit against it. On x86 it picks a CPU level at run time as libopus does and reimplements libopus's SSE2, SSE4.1 and AVX2 kernels through fearless_simd's safe API, so it reaches the same SIMD coverage without unsafe code. The README attributes no specific gain to anything beyond that; the margin comes from the Rust codegen of the shared algorithms.

## What it costs

- A young port: the README warns it is LLM-generated, and its maintainers rely on differential fuzzing against libopus for correctness
- No speed advantage measured off x86, where its SIMD coverage is thinner than libopus's NEON paths

## Problems with the evidence

- One machine (an unnamed AMD Zen 5), one run published on November 18, 2026; the 95% intervals cover measurement noise only, not variation across cases
- The README's reproduction command names an opus_vs_c_bench target, but Cargo.toml defines only opus_bench, a Criterion suite of internal kernels; the 57-case harness that produced the table is not in the repository
- The previous README revision reported encoding at 0.70-0.99 and decoding at 0.81-0.98 'in all but three cases', so individual cases vary more than the geometric means suggest
- Apart from the rusty-opus fork's emulation of an older release, no independent measurement found
- The competing rusty-opus fork measured encoding on an i7-14650HX under Windows with its own SIMD kernels switched off to stand in for upstream opus-rs 0.1.23: 105x, 88x and 250x realtime for SILK, Hybrid and CELT, against 390x, 309x and 143x for libopus timed through FFmpeg 8.1.2. Taken together, those rows put that older opus-rs 3.7x and 3.5x slower than libopus on speech and 1.75x faster on CELT music (derived from page data). They describe release 0.1.23, older than the code behind the 0.805 figure, and mix two different harnesses.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> opus-rs is faster than libopus with its SIMD kernels in almost every case measured.
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> Each row is the geometric mean over its cases, with a 95% confidence interval for measurement noise (bootstrap over 10 rounds per case; each round takes the minimum of 20 interleaved runs). Measured on an idle AMD Zen 5 against libopus 1.6.1 from nixpkgs (run-time CPU detection), both at their AVX2 level, over 57 encode and decode cases (mono and stereo, 8–48 kHz, 2.5–60 ms frames, VoIP and audio,…
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> | Encoding, all cases | 0.805 (0.805–0.805) |
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> | Encoding, CELT/Hybrid at complexity 9/10 | 0.773 (0.773–0.773) |
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> | Decoding, all cases | 0.911 (0.910–0.911) |
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> | Decoding, high-bitrate CELT (256–510 kbit/s) | 1.005 (1.004–1.007) |
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> | Deep PLC, per concealed frame | 0.878 (0.877–0.878) |
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> On aarch64 and wasm32, opus-rs runs its scalar code plus NEON or simd128 kernels for the SILK quantizer; these targets were not measured in this round.
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> `cargo bench --bench opus_vs_c_bench` compares opus-rs with the libopus that the `opus` crate links.
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> [[bench]] name = "opus_bench"
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/Cargo.toml)

> It tracks libopus main at f1afc4222a (after 1.6.1) and is tested bit for bit against it
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> the crate is `#![forbid(unsafe_code)]`; its SIMD kernels use [fearless_simd](https://crates.io/crates/fearless_simd)'s safe API.
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> ![WARN: LLM GENERATED]
>
> — [github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f5…](https://github.com/restsend/opus-rs/blob/91f7e8651f6a758b8a2e892b8641b6b2f53a220c/README.md)

> | Decoding, all but three cases | 0.81–0.98 |
>
> — [github.com/restsend/opus-rs/blob/3e1a9870325c1a7999f5e8740d2b6e6b16…](https://github.com/restsend/opus-rs/blob/3e1a9870325c1a7999f5e8740d2b6e6b161015bf/README.md)

> Two comparison profiles, both on an i7-14650HX (24 threads), Windows.
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> Upstream `restsend/opus-rs` v0.1.23 had x86 AVX2 for pitch/PVQ/comb but **scalar** for the three SILK kernels we vectorized, and **no parallelism**.
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> our AVX2 bricks toggled off (`RUSTY_OPUS_NO_AVX2=1`) = the upstream x86 behavior.
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> | SILK — 16k mono speech @24k | 105× | **135× (+29%)** | **878× (~8.4×)** |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> | Hybrid — 48k speech @32k | 88× | **114× (+30%)** | ~similar |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> | CELT — 48k stereo music @128k | 250× | 262× (+5%) | ~similar |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> | SILK — speech @24k | 135× | 390× | 2.9× slower | **878×** |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> | Hybrid — speech @32k | 114× | 309× | 2.7× slower | — |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> | CELT — music @128k | 262× | 143× | **1.8× faster** ⚠ | — |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> libopus is FFmpeg 8.1.2 `-c:a libopus -benchmark`
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

</details>
