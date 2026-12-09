# glyphux (multi-channel signed distance fields, against msdfgen)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [2D graphics and font rendering](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT-0` · 🟢 active

> Pure-Rust MSDF/MTSDF/SDF generator that was 3.7x-3.9x faster than msdfgen 1.13 single-threaded on two fonts, with TrueType output bit-identical to msdfgen's.

| | |
|---|---|
| **Beats** | msdfgen 1.13 (Viktor Chlumský's C++ generator, built with -O3 and OpenMP), the reference MSDF/MTSDF generator behind msdf-atlas-gen |
| **Claimed result** | 94 printable ASCII glyphs, error correction on, msdfgen vs glyphux: DejaVu Sans MSDF 32 px 144.9 ms vs 36.7 ms (3.9×); 64 px 436.9 ms vs 111.6 ms (3.9×); Inter Regular (CFF) MSDF 32 px 158.3 ms vs 42.0 ms (3.8×); DejaVu SDF 32 px 34.0 ms vs 14.9 ms (2.3×); atlas with 2 threads 88.1 ms vs 18.7 ms (4.7×); 256 px glyphs with 2 threads 3055 ms vs 788 ms (3.9×) |
| **Workload** | Generating MSDF, MTSDF and SDF bitmaps for the 94 printable ASCII glyphs of DejaVu Sans and Inter Regular at 32, 64 and 256 px, with the same shapes and simple edge coloring, single-threaded and with 2 threads |
| **Metric** | time per glyph set (best of several runs) |
| **Hardware** | 2-core Intel Xeon @ 2.1 GHz VM |
| **Toolchain** | msdfgen built with -O3 and OpenMP (OMP_NUM_THREADS=1 for single-thread rows); glyphux via cargo bench, rustc version not stated |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target (MSRV 1.85), with optional GPU (wgpu) generation and atlas and CLI crates |
| **Install** | cargo add glyphux |
| **Links** | [repository](https://github.com/azazel-labs/glyphux) · [documentation](https://docs.rs/glyphux) · [benchmark](https://github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b6998fbf7db03/README.md) |

## Verdict

On a 2-core Xeon VM, single-threaded MSDF and MTSDF generation of 94 ASCII glyphs was 3.7x-3.9x faster than msdfgen for both a TrueType and a CFF font, and plain SDF 2.3x-2.4x faster, with output the README says is bit-identical to msdfgen for TrueType fonts. The gain comes from culling edges, an algorithmic change, so it is plausible; only the glyphux side of the benchmark is in the repository.

**Why tier C:** First-party; the glyphux side runs with cargo bench, but the msdfgen timing harness is not published, the VM is described only as a 2-core Xeon at 2.1 GHz, and results are best of several runs with no date or rustc version.

## Use it when

- You generate MSDF font atlases at build time or at run time and msdfgen is the bottleneck
- You want a pure-Rust generator without a C++ build

## Skip it when

- You need msdfgen's exact output for CFF/cubic fonts; bit-identical output is stated for TrueType only, and its cubic distance differs on purpose
- Your glyph sets are small and generated once offline, where 4x saves little

## How it is fast

msdfgen evaluates the distance to every edge of the glyph for every texel. glyphux computes provable distance bounds for each 8x8 tile and per texel, rejecting edges that cannot be nearest, so only about 1-3 edges per texel get a full evaluation; it also visits texels in serpentine order and starts each search from the previous texel's nearest edges and curve parameters.

## What it costs

- Different (more exact) cubic distance results from msdfgen on CFF fonts
- A younger codebase than msdfgen and msdf-atlas-gen

## Problems with the evidence

- The msdfgen timing harness is not in the repository
- Measured on a 2-core VM, so the threaded rows say little about scaling
- The headline's 3.2x lower bound does not appear in the table, whose MSDF/MTSDF rows are 3.7x-3.9x
- A new project (0.7.0) published in October 2026

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> **Faster:** 3.2 to 3.9× faster than msdfgen 1.13 single-threaded for MSDF/MTSDF, more with threads:
>
> — [github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b699…](https://github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b6998fbf7db03/README.md)

> | Workload (94 printable ASCII glyphs, error correction on) | msdfgen | glyphux | speedup | |---|---:|---:|---:| | DejaVu Sans (TrueType) MSDF 32 px, 1 thread | 144.9 ms | 36.7 ms | **3.9×** | | DejaVu Sans MSDF 64 px, 1 thread | 436.9 ms | 111.6 ms | **3.9×** | | DejaVu Sans MTSDF 32 px, 1 thread | 146.0 ms | 37.0 ms | **3.9×** | | DejaVu Sans SDF 32 px, 1 thread | 34.0 ms | 14.9 ms | 2.3× | | In…
>
> — [github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b699…](https://github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b6998fbf7db03/README.md)

> <sub>2-core Intel Xeon @ 2.1 GHz VM, msdfgen built with `-O3` and OpenMP (`OMP_NUM_THREADS=1` for the single-thread rows), same shapes, same "simple" edge coloring, best of several runs. glyphux side: `cargo bench -p glyphux`.</sub>
>
> — [github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b699…](https://github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b6998fbf7db03/README.md)

> * *Bit-identical to msdfgen* for TrueType fonts in all four modes
>
> — [github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b699…](https://github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b6998fbf7db03/README.md)

> Only about 1 to 3 edges per texel get a   full distance evaluation (msdfgen evaluates every edge).
>
> — [github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b699…](https://github.com/azazel-labs/glyphux/blob/03abe521d0fb63e5cd4da9a44a2b6998fbf7db03/README.md)

</details>
