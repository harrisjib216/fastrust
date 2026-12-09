# draco-rust (draco-core, pure-Rust Draco codec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pure-Rust Draco mesh and point-cloud codec, bitstream-compatible with Google's; 1.67-3.14x faster encode and 1.30-2.02x faster decode than C++ Draco 1.5.9.

| | |
|---|---|
| **Beats** | Google's C++ Draco 1.5.9 (and 1.5.7), linked into the same process through a test bridge |
| **Claimed result** | Seeded sweep vs C++ Draco 1.5.9, us per 1,000 faces (C++ / Rust): speed 0 encode 400.8 / 239.9 (1.67x), decode 67.4 / 48.7 (1.38x); speed 4 encode 164.7 / 81.4 (2.02x), decode 46.7 / 30.3 (1.54x); speed 10 encode 35.5 / 11.3 (3.14x), decode 13.8 / 6.8 (2.02x). Real models vs 1.5.7: Stanford bunny (69,451 faces) encode 1.08x-1.37x at speeds 0-9 and 3.09x at speed 10; decode 1.01x-1.23x and 2.98x. |
| **Workload** | Encode and decode of 12 seeded position-only synthetic meshes in four families at every Draco speed setting, median over meshes then over three runs; plus real models (Stanford bunny, lamp, car) compressed at every speed and decoded on both sides, one thread. |
| **Metric** | time |
| **Hardware** | AMD Ryzen AI 7 350 with Radeon 860M |
| **OS** | Windows |
| **Toolchain** | rustc 1.100.0; C++ Draco built x64 Release with MSVC 19.44.35223.0 |
| **Measured** | 2026-11-24 |
| **Last commit** | 2026-12-08 |
| **Platforms** | All Rust targets including WebAssembly; MSRV 1.88 |
| **Install** | cargo add draco-core |
| **Links** | [repository](https://github.com/Filyus/draco-rust) · [documentation](https://docs.rs/draco-core) · [benchmark](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE.md) |

## Verdict

In the project's pinned-reference suite every encode and decode cell favours the Rust port: on the seeded synthetic sweep 1.67x-3.14x faster encoding and 1.30x-2.02x faster decoding than stock C++ Draco 1.5.9, with identical output. On real models the margin is smaller at the EdgeBreaker speeds (the Stanford bunny encodes 1.08x-1.37x faster at speeds 0-9) and about 3x at speed 10.

**Why tier A:** Public harness (tools/perf-suite) that refuses unpinned or patched references; the CPU, OS, thread count, rustc and MSVC versions and the Draco tags are stated. First-party, and on one Windows machine.

## Use it when

- You encode or decode Draco meshes or point clouds (glTF KHR_draco_mesh_compression) and want to drop the C++ dependency
- WebAssembly or other targets where building C++ Draco is awkward

## Skip it when

- You need features the port lists as deliberate differences from C++ Draco; check COMPATIBILITY.md first

## How it is fast

A from-scratch reimplementation of the Draco bitstream rather than a translation: rANS coding and symbol planning written for Rust's optimizer, fewer allocations and copies in the attribute paths, and a sequential (speed 10) coder where most of the time is attribute coding, which is where the margin is widest.

## What it costs

- Not an official Google release; compatibility is maintained by the port's own fixture and cross-binary tests

## Problems with the evidence

- All figures are from one Windows laptop with the C++ side built by MSVC; a clang or GCC build of Draco on Linux may close some of the gap
- The headline sweep is synthetic, position-only meshes; on the Stanford bunny the EdgeBreaker-speed encode margin is only 1.08x-1.37x
- The log documents that older figures were taken against a locally patched C++ checkout that was up to 4.8x slower; only the 2026-11-24 runs against stock 1.5.7 and 1.5.9 should be quoted
- Real-model tables were measured against 1.5.7 on 2026-10-10, not 1.5.9

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> 2026-11-24, `180b9de7`, AMD Ryzen AI 7 350 with Radeon 860M, Windows, 16 threads, rustc 1.100.0, MSVC 19.44.35223.0.
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

> Seeded synthetic sweep, position-only, 12 meshes over 4 families: `us` per 1,000 faces, the median over the meshes of a run, then the median over three runs. Measured 2026-11-24 at `180b9de7` with `tools/perf-suite`, against stock C++ Draco 1.5.9:
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE.md)

> | 0 | `400.8` / `239.9` | `1.67x` | `67.4` / `48.7` | `1.38x` |
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE.md)

> | 4 | `164.7` / `81.4` | `2.02x` | `46.7` / `30.3` | `1.54x` |
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE.md)

> | 10 | `35.5` / `11.3` | `3.14x` | `13.8` / `6.8` | `2.02x` |
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE.md)

> On this baseline, the port is ahead at every speed: `1.67x`-`3.14x` on encode and `1.30x`-`2.02x` on decode, with the widest margins at speed 10.
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE.md)

> | Stanford bunny | 69,451 | `1.37x` | `1.32x` | `1.09x` | `1.10x` | `1.08x` | `1.15x` | `1.11x` | `1.17x` | `1.14x` | `1.17x` | `3.09x` |
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE.md)

> | Stanford bunny | 69,451 | `1.20x` | `1.04x` | `1.10x` | `1.21x` | `1.23x` | `1.04x` | `1.09x` | `1.17x` | `1.01x` | `1.17x` | `2.98x` |
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE.md)

> Ryzen AI 7 350, one thread, C++ Draco 1.5.7 release, 10-bit positions, median of 21 runs (5 for the two bunny meshes, over 30k faces). Measured 2026-10-10 at `57d8cb22`; C++/Rust ratio, `>1x` favors Rust.
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE.md)

> the Bunny at speed 5 encodes in `60,950 us` against the patched checkout and `12,621 us` against pristine 1.5.7, a factor of `4.8`.
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE.md)

> Nothing here links the original library; bitstream compatibility is a property of the implementation, checked against reference fixtures and the upstream binaries themselves.
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/README.md)

</details>
