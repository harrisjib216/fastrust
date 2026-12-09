# Imageflow (imageflow_tool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (with legacy C components)` · `AGPL-3.0-only (commercial license also offered)` · 🟢 active

> Image resizing tool and library that resized JPEG batches 7.6-17.5x faster than ImageMagick and about 2.5x faster than libvips in the project's 2020 run.

| | |
|---|---|
| **Beats** | ImageMagick 6 `convert` (Q16, resizing in linear light) from Ubuntu 20.04, with libvips `vipsthumbnail --linear` alongside |
| **Claimed result** | 32 copies of a 17-megapixel JPEG resized in parallel: to 200x200, imageflow_tool 373.9 ms vs ImageMagick convert 6555.1 ms (17.53x) and vipsthumbnail 1002.8 ms (2.68x); to 2000x2000, 1.014 s vs 7.714 s (7.61x) and 2.405 s (2.37x) |
| **Workload** | Downscale 32 copies of one 17 MP JPEG (u1.jpg) to 200x200 and to 2000x2000 with GNU parallel, re-encoding as JPEG quality 90, resampling in linear light |
| **Metric** | Wall-clock time for the whole batch (hyperfine mean) |
| **OS** | Ubuntu 20.04 (Docker image imazen/imageflow_bench_ubuntu20) |
| **Measured** | 2020-04 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux, macOS and Windows (release binaries); C ABI with Node, Go, .NET and other bindings |
| **Install** | Download imageflow_tool from GitHub releases or `docker run imazen/imageflow_tool`; libimageflow through a language binding |
| **Links** | [repository](https://github.com/imazen/imageflow) · [benchmark](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/README.md) |

## Verdict

The project's own hyperfine run (Docker image on Ubuntu 20.04, 32 copies of a 17 MP JPEG through GNU parallel) has imageflow_tool 17.53x faster than ImageMagick for 200x200 thumbnails and 7.61x faster at 2000x2000, so the README's "up to 17x" is the best case, not the typical one. Against libvips, the fast baseline most people would pick today, the margin is 2.4-2.7x. The numbers are from April 2020 and have not been re-run since the project swapped in new codecs.

**Why tier C:** First-party benchmark with a public Dockerfile, bench script and hyperfine output, but no CPU, core count or rustc version is stated, and the script in the repository no longer matches the published command lines exactly.

## Use it when

- You resize many large JPEGs into thumbnails on a server
- You want correct linear-light resampling without ImageMagick's speed cost

## Skip it when

- You cannot accept AGPL-3.0 and do not want a commercial license
- You need ImageMagick's breadth of formats and operations
- You already use libvips, where the measured margin was only about 2.5x

## How it is fast

Imageflow decodes, resamples and encodes in one pipeline tuned for photos: it can downscale inside the JPEG decoder (decoding at reduced size before the resampling filter), uses SIMD resampling in linear light, and avoids ImageMagick's general-purpose 16-bit, HDRI pixel cache. The gap is largest for thumbnails, where decoder downscaling skips most of the work.

## What it costs

- AGPL-3.0 or a paid license
- Narrower format and operation set than ImageMagick

## Problems with the evidence

- Hardware for the published run is not stated
- Measured in April 2020 against Ubuntu 20.04's ImageMagick 6 and libvips; never re-run against ImageMagick 7 or current libvips
- ImageMagick was configured to resize in linear light, its slow path; the README's "up to 17x" is the thumbnail case only
- bench.sh in the repository now uses different quality settings than the published table

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Up to 17x faster than ImageMagick.
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/README.md)

> license: Choose AGPLv3 or Commercial
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/README.md)

> To do this, we'll use `hyperfine` and `parallel` to test each tool with 32 copies of a [17-megapixel jpeg]
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/README.md)

> ### Scaling 32 17MP jpegs down to 200x200px
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/README.md)

> | 373.9 ± 30.8 | 310.0 | 409.8 | 1.00 |
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/README.md)

> | 1002.8 ± 77.2 | 872.0 | 1123.7 | 2.68 ± 0.30 |
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/README.md)

> | 6555.1 ± 147.6 | 6352.6 | 6794.0 | 17.53 ± 1.50 |
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/README.md)

> ### Scaling 32 17MP jpegs down to 2000x2000px
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/README.md)

> | 1.014 ± 0.092 | 0.892 | 1.172 | 1.00 |
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/README.md)

> | 2.405 ± 0.019 | 2.373 | 2.449 | 2.37 ± 0.22 |
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/README.md)

> | 7.714 ± 0.160 | 7.493 | 7.918 | 7.61 ± 0.71 |
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/README.md)

> echo 'This benchmark is for ubuntu 20.04. '
>
> — [github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d…](https://github.com/imazen/imageflow/blob/b23ff5f3fbdbd39d232148d8eddad85c8d922fa3/docker/imageflow_bench_ubuntu20/bench.sh)

</details>
