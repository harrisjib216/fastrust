# presse (PDF compressor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🟢 active

> PDF compressor that is about 7x faster than Ghostscript /ebook per document, but shrinks files far less (19.5% vs 60.5%).

| | |
|---|---|
| **Beats** | Ghostscript pdfwrite with -dPDFSETTINGS=/ebook, the usual command-line way to shrink PDFs |
| **Claimed result** | 100 PDFs: total 81 s vs Ghostscript /ebook 319 s; median per document 16 ms vs 144 ms (6.9×), mean 0.81 s vs 3.22 s; mean size reduction 19.5 % vs 60.5 % |
| **Workload** | Compress 100 public PDFs (arXiv papers, IRS forms, specs, pdf.js test files; about 300 MB, 5,268 pages) once each: presse press -q 50 against gs -sDEVICE=pdfwrite -dPDFSETTINGS=/ebook. |
| **Metric** | wall time per document and in total; output size reduction |
| **Hardware** | 16-core machine (unspecified) |
| **OS** | Linux |
| **Toolchain** | release build with RUSTFLAGS="-C target-cpu=native", mimalloc |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-23 |
| **Platforms** | Linux, macOS, Windows (optional CUDA path) |
| **Install** | cargo install presse |
| **Links** | [repository](https://github.com/simonbure/presse) · [documentation](https://crates.io/crates/presse) · [benchmark](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/benches/docker/RESULTS.md) |

## Verdict

presse is faster per document (16 ms against 144 ms median, 81 s against 319 s for 100 PDFs), but it does less work: it re-encodes image streams as JPEG q50 and repacks objects, while Ghostscript /ebook also downsamples images and recompresses every stream. Ghostscript shrank files by 60.5% on average against presse's 19.5%, so the two are not producing comparable output.

**Why tier C:** First-party, on a public 100-PDF corpus with a public harness and stated build flags (target-cpu=native), but the machine is only "a 16-core machine"; one run per PDF.

## Use it when

- You want fast, resolution-preserving JPEG recompression of image-heavy PDFs
- Batch jobs where speed matters more than maximum size reduction

## Skip it when

- You need the smallest files: Ghostscript /ebook reduces size about three times as much
- Text-only PDFs: the speedup is about 1.5x and mostly noise

## How it is fast

Re-encodes only image streams, in parallel with rayon, deduplicates identical images, and uses mimalloc and the zlib-rs deflate backend; it skips the full re-render and downsampling Ghostscript does.

## What it costs

- Much smaller size reduction than Ghostscript /ebook

## Problems with the evidence

- Not equal work: Ghostscript /ebook downsamples images and recompresses all streams
- One run per PDF; hardware only described as 16 cores

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> **~7× faster** than ghostscript (median, per-document on a 100-PDF corpus)
>
> — [github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65a…](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/README.md)

> | Total wall time (100 PDFs) | **81 s** | 123 s | 319 s |
>
> — [github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65a…](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/README.md)

> | Mean size reduction | 19.5 % | 19.5 % | 60.5 % |
>
> — [github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65a…](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/README.md)

> ghostscript's `/ebook` downsamples images, so it shrinks files more but changes their resolution.
>
> — [github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65a…](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/README.md)

> Measured on a 16-core machine with the release build (`RUSTFLAGS="-C target-cpu=native"`), `presse press -q 50`.
>
> — [github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65a…](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/benches/docker/RESULTS.md)

> | presse parallel (rayon) | 0.81 s | 16 ms | 81 s |
>
> — [github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65a…](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/benches/docker/RESULTS.md)

> | ghostscript /ebook | 3.22 s | 144 ms | 319 s |
>
> — [github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65a…](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/benches/docker/RESULTS.md)

> ghostscript: **mean 98×, median 6.9×** (total wall time ~4× faster than gs).
>
> — [github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65a…](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/benches/docker/RESULTS.md)

> 100 public real-world PDFs (≈300 MB, 5,268 pages):
>
> — [github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65a…](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/benches/docker/RESULTS.md)

> presse's advantage is speed, not size.
>
> — [github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65a…](https://github.com/SimonBure/presse/blob/cba10639a7d2b7664df767184f1edcc65ab51cbb/benches/docker/RESULTS.md)

</details>
