# rusty_dds (pure-Rust DDS container, BCn and ASTC texture codec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [GPU texture compression (BCn/ASTC)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust DDS toolkit whose BC7 encoder is two orders of magnitude faster than DirectXTex's BC7_QUICK per core; its '24/24 faster' encode headline is mostly threads.

| | |
|---|---|
| **Beats** | Microsoft DirectXTex (TEX_COMPRESS_DEFAULT, BC7 via TEX_COMPRESS_BC7_QUICK) for BC1-BC7 encode and decode; ARM astcenc 5.7.1 for ASTC |
| **Claimed result** | BCn encode vs DirectXTex, shipped parallel vs single-threaded DirectXTex: 24 of 24 cases faster. Serial vs serial: 12 faster, 11 slower, 1 tie; BC7 roughly 125–165x faster (ratios 0.006–0.008), BC4U/BC5U ratios 0.53–0.91, BC1 DirectXTex 1.52–1.85x faster, signed BC4S/BC5S DirectXTex 3.6x to 7.9x faster; a later three-run validation put BC1 at 0.97-1.07 and every non-BC1 case below 0.90. Decode vs DirectXTex: e.g. Bricks097 BC1 1013820 ns vs 10071200 ns (ratio 0.101), Wood095 BC7 8611040 ns vs 23267400 ns (ratio 0.370). ASTC: decode 1.45× to 2.1× astcenc-avx2 single thread; encode 0.65× to 0.86× of astcenc-none at Fast and 0.17× to 0.31× of astcenc-avx2 |
| **Workload** | Encoding and decoding 1024-square ambientCG CC0 albedo, normal and roughness maps to BC1, BC4, BC5 and BC7 (24 cases); ASTC decode of four 2048-square textures at 4x4 to 12x12 |
| **Metric** | Encode/decode time per texture (µs or ns) and rusty/DirectXTex time ratio (below 1 means rusty_dds faster); ASTC in megatexels per second |
| **Hardware** | Intel Core i7-14650HX for the ASTC runs; not stated for BCn |
| **OS** | WSL2 (Linux kernel 6.6.87.2) for the ASTC runs; not stated for BCn |
| **Toolchain** | cargo run --release examples under the rusty_alloc allocator; rustc version not stated |
| **Measured** | 2026-11-21 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Windows, macOS, Linux and WebAssembly; MSRV 1.73 |
| **Install** | cargo add rusty_dds |
| **Links** | [repository](https://github.com/remade-with-rust/rusty_dds) · [documentation](https://docs.rs/rusty_dds) · [benchmark](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/docs/artifacts/corpus-vs-directxtex-serial.md) |

## Verdict

The README's '24 ahead / 0 behind' per-core encode board comes from a run in which rusty_dds encoded strip-parallel and DirectXTex ran single-threaded; the project's own serial-vs-serial artifact says most of that win is thread count (12 faster, 11 slower, 1 tie at first, later BC1 at parity). What survives: BC7 encode roughly 125-165x faster than DirectXTex's BC7_QUICK per core, modest wins on unsigned BC4/BC5, and a decode board 2.7x to 14x faster than DirectXTex; ASTC decode is 1.45x to 2.1x astcenc-avx2 but ASTC encode is much slower.

**Why tier C:** First-party; harness examples and per-case artifacts are committed (harvest_corpus_vs_dxtex), but the BCn artifacts give no CPU, OS or rustc version. The ASTC artifact names the machine (i7-14650HX, WSL2) and method.

## Use it when

- You encode BC7 textures on the CPU in an asset pipeline and DirectXTex's CPU BC7 path is the bottleneck
- You need a DDS reader/encoder without a C++ DirectXTex dependency, including in WebAssembly

## Skip it when

- You encode signed BC4/BC5 normal or mask maps single-threaded, where DirectXTex was several times faster in the serial run
- You encode ASTC at speed: astcenc-avx2 was 3x to 6x faster

## How it is fast

Every BCn block decoder is vectorised with a scalar oracle twin and writes straight into caller memory; the BC7 encoder uses a narrow mode-6-class search rather than DirectXTex's exhaustive CPU BC7 path, and shipped encodes split large surfaces into strips across threads.

## What it costs

- Higher PSNR than DirectXTex on 22 of 24 corpus cases, but at different speed points per format
- Single-vendor project iterating quickly; numbers change release to release

## Problems with the evidence

- The README headline compares multi-threaded rusty_dds with single-threaded DirectXTex (no TEX_COMPRESS_PARALLEL); the serial artifact is the fair per-core comparison
- The serial artifact's table (BC1 and signed BC4/BC5 behind) and its later validation notes (BC1 at parity, every non-BC1 case below 0.90) disagree, so the per-case picture is in flux
- BC7 is compared with DirectXTex's CPU BC7_QUICK, which is not the fastest BC7 encoder available (GPU or ISPC encoders are common in practice)
- Corpus is four ambientCG materials, a proxy rather than a production asset pack, per the README

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> | **Encode speed (per core)** | **24 ahead / 0 behind** — was 20/4 at 0.7.0 | [corpus-vs-directxtex](https://github.com/Remade-With-Rust/rusty_dds/blob/master/docs/artifacts/corpus-vs-directxtex.md) | | **Decode speed** | **24 ahead / 0 behind** |
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/README.md)

> - rusty strip-parallel encode (≥4096 blocks); DX peer is TEX_COMPRESS_DEFAULT (no PARALLEL).
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/docs/artifacts/corpus-vs-directxtex.md)

> That is a fair report of *what the two libraries do out of the box*, and a poor comparison of *the encoders themselves*: it reads 24/24 in our favour, and most of that is thread count.
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/docs/artifacts/corpus-vs-directxtex-serial.md)

> | rusty faster | **24** | **12** | | DirectXTex faster | 0 | **11** | | tie | 0 | 1 |
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/docs/artifacts/corpus-vs-directxtex-serial.md)

> - **BC7: we win enormously** — ratios 0.006–0.008, so roughly **125–165x**   faster. Far too large for thread count to explain, and it holds with threads   removed. Our mode-6-class search against DirectXTex's `BC7_QUICK`. - **BC4U / BC5U: we are modestly faster** — 0.53–0.91. - **BC1: DirectXTex is faster** — 1.52–1.85x. - **BC4S / BC5S (signed): DirectXTex is much faster** — **3.6x to 7.9x**. Th…
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/docs/artifacts/corpus-vs-directxtex-serial.md)

> **The four BC1 cases are now at parity, not behind.** They were 1.44-1.66 before the PCA seed was gated; they are 0.97-1.07 now. Given a per-case spread of 3-9%, three of the four are statistically indistinguishable from 1.0, and only Rock064 has a median meaningfully above it.
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/docs/artifacts/corpus-vs-directxtex-serial.md)

> Every non-BC1 case is below 0.90 and never changes verdict.
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/docs/artifacts/corpus-vs-directxtex-serial.md)

> | Bricks097_Color__bc1 | bc1 | albedo | 1013820 | 10071200 | 0.101 |
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/docs/artifacts/decode-vs-baselines.md)

> | Wood095_Color__bc7 | bc7 | albedo | 8611040 | 23267400 | 0.370 |
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/docs/artifacts/decode-vs-baselines.md)

> - **Decode speed.** Single thread, 8-bit output, four 2048² textures at 4x4, 6x6, 8x8 and   12x12, ABBA with a null arm, under rusty_alloc. Measured: **1.9× to 2.8×** `astc-decode`   0.3.1 and `texture2ddecoder` 0.1.2 (neither is bit-exact with astcenc), and **1.45× to   2.1×** `astcenc-avx2 -dl -j 1`.
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/README.md)

> `Fast` runs at 0.65× to 0.86× of astcenc's speed, and `Medium` at   0.50× to 0.64× (12x12 is the slowest point). Against `astcenc-avx2`: 0.17× to 0.31×.
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/README.md)

> Machine: Intel Core i7-14650HX, WSL2 (kernel 6.6.87.2), single thread pinned with `taskset -c 2`. Date: 2026-11-21.
>
> — [github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd…](https://github.com/remade-with-rust/rusty_dds/blob/1c0137defad5d63cdacd01cd73e6ecc788710688/docs/artifacts/astc-decode-vs-baselines.md)

</details>
