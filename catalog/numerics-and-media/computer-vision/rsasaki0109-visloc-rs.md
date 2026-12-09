# visloc-rs (structure from motion and visual SLAM in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A pure-Rust structure-from-motion and SLAM stack whose COLMAP-port mapper maps the ETH3D DSLR scenes about 7x faster than COLMAP 4.2 on the same matches, at the same accuracy.

| | |
|---|---|
| **Beats** | COLMAP 4.2's incremental mapper and its global mapper (GLOMAP), through pycolmap 4.2.1, on the same features and matches; COLMAP 3.9 CPU and COLMAP 4.1 CUDA in other rows |
| **Claimed result** | 13 ETH3D DSLR training scenes, COLMAP features and matches, 4 threads: mapper time visloc-rs 28.4 s vs COLMAP incremental 200.7 s vs GLOMAP 184.4 s; mean AUC@1/3/5 50.9 / 75.5 / 82.1 vs 50.4 / 75.2 / 81.7 vs 51.6 / 75.5 / 81.7; registered 445/454, 445/454 and 454/454 ('maps about 7x faster'). ETH3D Electro 1,200 images: mapper 3.46x faster than COLMAP 3.9 CPU, 3.50 cm vs 4.68 cm camera-centre error. EuRoC MH_05 200 frames on the same GPU: 2.58 cm in 102 s vs COLMAP 4.1 CUDA 193.7 cm in 764 s. About 7.1x and 6.5x on ETH3D DSLR (derived from page data) |
| **Workload** | Incremental structure-from-motion mapping with fixed PINHOLE intrinsics, fed the same COLMAP SIFT keypoints and verified exhaustive matches (the GLOMAP paper's protocol), scored by pose-error AUC against ETH3D's laser-scan-aligned poses; mapper wall time only. Other rows: full photo SfM on ETH3D Electro and GPU SfM on EuRoC MH_05. |
| **Metric** | time and accuracy |
| **Hardware** | 4 vCPUs (Intel Xeon, 2.1 GHz) for the ETH3D DSLR runs, all mappers on 4 threads, COLMAP CPU-only |
| **Measured** | 2026 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, Windows and macOS binaries; GPU work through wgpu on any GPU; WebAssembly demos in the browser |
| **Install** | Prebuilt binaries or the ghcr.io/rsasaki0109/visloc-rs container from the releases; from source with cargo run --release -p visloc-gsplat-train |
| **Links** | [repository](https://github.com/rsasaki0109/visloc-rs) · [documentation](https://docs.rs/visloc-rs) · [benchmark](https://github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39a774478725a/docs/eth3d_auc_benchmark.md) |

## Verdict

Given identical COLMAP SIFT features and exhaustive matches on the 13 ETH3D DSLR training scenes, the visloc-rs mapper finished in 28.4 s against 200.7 s for COLMAP's incremental mapper and 184.4 s for GLOMAP, about 7.1x and 6.5x faster (derived from page data), registering the same 445 of 454 images as COLMAP incremental with marginally higher AUC. The claim is about the mapper only: feature extraction and matching, which took COLMAP 324 s and 427 s on those scenes, are excluded.

**Why tier C:** First-party; the protocol, scoring script, machine and library versions are documented and the code is public, but no rustc version or build profile is given and the runs are on a small cloud VM.

## Use it when

- You run COLMAP-style incremental SfM on many image sets and mapper time matters
- You want SfM, visual-inertial SLAM and Gaussian splatting without a C++, OpenCV or CUDA toolchain

## Skip it when

- Your pipeline time is dominated by feature extraction and exhaustive matching, which this comparison leaves out
- You need the most accurate poses on every scene: GLOMAP registered all 454 images and scored higher at 1 degree, and COLMAP CUDA was more accurate on 3 of 8 EuRoC sequences

## How it is fast

The mapper is a Rust port of COLMAP's incremental mapper (same algorithm, COLMAP model format), so on identical matches the gain comes from the implementation rather than from a different method; the repository does not break the mapper time down further. GPU stages (SIFT, matching, splat training) run through wgpu.

## What it costs

- Young project (0.5.x), far less battle-tested than COLMAP
- LiDAR is not supported

## Problems with the evidence

- First-party benchmarks; the ETH3D DSLR run is on a 4-vCPU cloud machine and other rows use different machines
- Mapper time only: COLMAP's feature extraction (324 s) and exhaustive matching (427 s) dwarf all three mapper times and are not compared
- The README's 3.46x Electro figure compares against COLMAP 3.9 CPU; the EuRoC GPU row is mostly an accuracy result, since COLMAP's trajectory broke there
- The authors note newer default mapper options postdate the results tables

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> | visloc-rs | 50.9 / 75.5 / 82.1 | 445 / 454 | **28.4 s** | | COLMAP 4.2 incremental | 50.4 / 75.2 / 81.7 | 445 / 454 | 200.7 s | | COLMAP 4.2 global (GLOMAP) | 51.6 / 75.5 / 81.7 | 454 / 454 | 184.4 s |
>
> — [github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39…](https://github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39a774478725a/README.md)

> | Photo SfM | ETH3D Electro, 1,200 images | **3.50 cm**, mapper **3.46× faster** | COLMAP 3.9 CPU 4.68 cm | | GPU SfM | EuRoC MH_05, 200 frames | **2.58 cm, 102 s** | COLMAP 4.1 CUDA 193.7 cm, 764 s |
>
> — [github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39…](https://github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39a774478725a/README.md)

> On the 13 ETH3D DSLR training scenes, the visloc-rs mapper is on par with COLMAP 4.2's incremental mapper and its global mapper (GLOMAP), and maps about 7× faster. All three get the same COLMAP SIFT features and exhaustive matches, the GLOMAP paper's setup, and the scoring follows that paper:
>
> — [github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39…](https://github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39a774478725a/docs/results.md)

> | Mapper (pycolmap 4.2.1, 4 threads) | Mean AUC@1° / 3° / 5° | Registered | Mapper time |
>
> — [github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39…](https://github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39a774478725a/docs/results.md)

> - **Machine:** 4 vCPUs (Intel Xeon, 2.1 GHz). Every mapper uses 4 threads.   The COLMAP runs are CPU-only.
>
> — [github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39…](https://github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39a774478725a/docs/eth3d_auc_benchmark.md)

> COLMAP's feature extraction took 324 s and its exhaustive matching 427 s over the 13 scenes. Neither is part of the mapper times above.
>
> — [github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39…](https://github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39a774478725a/docs/eth3d_auc_benchmark.md)

> **Where it still loses:** COLMAP CUDA is more accurate on 3/8 EuRoC sequences; ORB-SLAM3 wins MH_04 and MH_05; five methods are ahead on LaMAria's test set.
>
> — [github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39…](https://github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39a774478725a/README.md)

> A COLMAP incremental-mapper port with GPU SIFT and matching.
>
> — [github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39…](https://github.com/rsasaki0109/visloc-rs/blob/f9ef6b57cb43c260f400eb386ca39a774478725a/README.md)

</details>
