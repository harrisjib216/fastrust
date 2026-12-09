# tmf (compact 3D mesh format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Pure-Rust lossy mesh format that reads about 10x faster than Draco on a small test mesh, at several times Draco's file size.

| | |
|---|---|
| **Beats** | Google Draco (C++) for compressed meshes, and uncompressed .obj |
| **Claimed result** | Suzanne (subdivided) read: tmf ~0.6 ms vs Draco 7-10 ms; write ~7 ms vs 10-18 ms; decode 678.18 µs for 15.7k triangles; size 308.3 kB (142.4 kB tuned) vs Draco ~22 kB vs .obj 1.3 MB |
| **Workload** | Reading and writing the Blender Suzanne test mesh, subdivided twice (15.7k triangles) |
| **Metric** | read and write time; file size |
| **Measured** | 2023-02 |
| **Last commit** | 2024-06-20 |
| **Platforms** | Any Rust target |
| **Install** | cargo add tmf |
| **Links** | [repository](https://github.com/FractalFir/tmf) · [documentation](https://docs.rs/tmf) · [benchmark](https://github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745f0e4/README.md) |

## Verdict

The README reports Suzanne reading in about 0.6 ms vs 7-10 ms for Draco and writing in about 7 ms vs 10-18 ms, but gives no Draco settings, harness or machine, and Draco's file is far smaller (about 22 kB at max compression vs 142.4 kB to 308.3 kB for tmf), so the comparison trades size for speed rather than beating Draco outright.

**Why tier D:** Directional first-party figures; no benchmark code for the Draco side and no hardware.

## Use it when

- Pure-Rust projects that want smaller-than-.obj meshes with fast loads and no C++ build

## Skip it when

- File size is the priority: Draco compresses far better
- Large meshes in the millions of triangles, where the README says tmf's savings shrink

## How it is fast

Vertex data is quantized to just the precision it needs and stored in bit-packed fields that decode with shifts and masks, with optional multi-threaded decoding; there is no entropy coder to undo.

## What it costs

- Lossy, and several times larger than Draco at max compression

## Problems with the evidence

- Single test mesh; Draco settings, version and harness not given
- Read times are ranges and approximations, not a published benchmark

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | 3D model(Suzanne) read time | 7-10 ms | ~0.6 ms |
>
> — [github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745…](https://github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745f0e4/README.md)

> | 3D model(Suzanne) write time | 10-18 ms | ~7 ms |
>
> — [github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745…](https://github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745f0e4/README.md)

> subdivided 2 times(15.7k triangles, 8.2k points) takes just **678.18 µs**(*0.67818 ms*)!
>
> — [github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745…](https://github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745f0e4/README.md)

> | .obj   | 1.3 MB |
>
> — [github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745…](https://github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745f0e4/README.md)

> | .tmf |  308.3 kB |
>
> — [github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745…](https://github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745f0e4/README.md)

> | .tmf with pre-encode optimisations and hand-picked quality settings | **142.4 kB** |
>
> — [github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745…](https://github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745f0e4/README.md)

> | draco on max compression settings| ~22 kB |
>
> — [github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745…](https://github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745f0e4/README.md)

> Draco is noticeably better at compression than TMF.
>
> — [github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745…](https://github.com/FractalFir/tmf/blob/c669292388f61702815bbaf2f20543204745f0e4/README.md)

</details>
