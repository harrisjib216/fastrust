# docker-repack (re-layered zstd Docker images, against the original images)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Repacks Docker images into deduplicated zstd layers; image copies are 3-8x faster, measured as skopeo downloads without unpacking.

| | |
|---|---|
| **Beats** | The same image as published upstream (gzip-compressed layers), copied from the same registry |
| **Claimed result** | google/deepsomatic 16.4GB, 2 minutes 14 seconds vs 4.8GB, 16 seconds (8.2x faster); google/cloud-sdk 1.1GB, 5 seconds vs 187MB, 1 second (3.8x faster); tensorflow/tensorflow 3.5GB, 11 seconds vs 2GB, 3 seconds (3.3x faster) |
| **Workload** | skopeo copy --image-parallel-copies=10 of each original and repacked image from ghcr.io to an OCI directory in /dev/shm |
| **Metric** | wall time (hyperfine) |
| **Hardware** | GitHub Actions ubuntu-latest runner |
| **OS** | Linux |
| **Toolchain** | skopeo 1.16.1, hyperfine 1.16.1 |
| **Last commit** | 2025-01-24 |
| **Platforms** | Linux, macOS (CLI); output images need a zstd-capable runtime |
| **Install** | cargo install docker-repack |
| **Links** | [repository](https://github.com/orf/docker-repack) · [documentation](https://orf.github.io/docker-repack/) · [benchmark](https://github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da81eb1856/README.md) |

## Verdict

The README's examples (e.g. google/deepsomatic 16.4GB in 2 minutes 14 seconds against 4.8GB in 16 seconds, '8.2x faster') come from a weekly GitHub Actions job that times skopeo copy of the original and the repacked image from ghcr.io into /dev/shm. That measures download and blob writing only: nothing is decompressed or unpacked into a container store, which is where a real docker pull spends much of its time, so the figures track the size reduction (dedup plus zstd instead of gzip) more than pull-and-start time. The times are rounded to whole seconds, so several ratios cannot be recomputed from the table (2GB in 5 seconds against 1 second is printed as 6.5x). The tool has had no commits since January 2025.

**Why tier C:** First-party; the benchmark workflow (hyperfine, 15 runs, warm-up) and image list are public and run on GitHub-hosted runners, but the README shows rounded figures without the run data.

## Use it when

- Very large images pulled often over the network, such as ML or bioinformatics images
- Your runtime supports zstd-compressed layers

## Skip it when

- Small images, where the gain was a few seconds
- Runtimes or registries that cannot handle zstd layers

## How it is fast

Drops files that later layers delete or overwrite, groups duplicate files so zstd compresses them together, puts small files in the first layer, and recompresses layers with zstd instead of gzip.

## What it costs

- Repacked layers no longer share cache with the upstream base image layers

## Problems with the evidence

- Timed with skopeo copy into /dev/shm, not docker pull with layer extraction
- README times rounded to whole seconds
- No commits since January 2025

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | [google/deepsomatic](https://registry.hub.docker.com/r/google/deepsomatic/tags) | 16.4GB, 2 minutes 14 seconds | 4.8GB, 16 seconds | 3.4x smaller, 8.2x faster |
>
> — [github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da8…](https://github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da81eb1856/README.md)

> | [google/cloud-sdk](https://registry.hub.docker.com/r/google/cloud-sdk/tags)     | 1.1GB, 5 seconds             | 187MB, 1 second   | 3.8x faster, 6.1x smaller | | [mathworks/matlab](https://hub.docker.com/r/mathworks/matlab/tags)              | 2GB, 5 seconds               | 230.7MB, 1 second | 6.5x faster, 9x smaller   | | [tensorflow/tensorflow](https://hub.docker.com/r/tensorflow/tensorflow/t…
>
> — [github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da8…](https://github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da81eb1856/README.md)

> BENCHMARK_DIR: "${{ matrix.disk && '/tmp/image' || '/dev/shm/image'  }}"
>
> — [github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da8…](https://github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da81eb1856/.github/workflows/benchmark.yaml)

> hyperfine "skopeo copy --image-parallel-copies=10 docker://${{ env.tag_prefix }}:{image}-{type} oci:${{ env.BENCHMARK_DIR }}"
>
> — [github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da8…](https://github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da81eb1856/.github/workflows/benchmark.yaml)

> `zstd` is used to compress the layers, which gives a very large reduction in size compared to `gzip`
>
> — [github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da8…](https://github.com/orf/docker-repack/blob/5b5fef6a3298bd6697125056e820c2da81eb1856/docs/about.md)

</details>
