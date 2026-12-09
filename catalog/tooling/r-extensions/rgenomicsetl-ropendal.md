# Ropendal (Apache OpenDAL storage access for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Apache OpenDAL) with R bindings` · `GPL-3.0-or-later` · 🟢 active

> An R binding of Apache OpenDAL that uploaded a 64 MB object to local MinIO 2.3x faster than paws.storage and downloaded it 1.3-2x faster.

| | |
|---|---|
| **Beats** | paws.storage, the standard AWS SDK client for S3 in R (single PUT/GET) |
| **Claimed result** | 64 MB object, local MinIO, median: ropendal_replace 317ms, ropendal_replace_concurrent 415ms, paws_put 732ms (67.7MB allocated); ropendal_read 48.1ms, ropendal_read_aio_concurrent 31.6ms, paws_get 63.8ms |
| **Workload** | Uploading and downloading one 64 MB object to and from a local MinIO S3 endpoint |
| **Metric** | median time and memory allocated (bench::mark, 3 iterations) |
| **Toolchain** | Ropendal 0.0.1.9000 on OpenDAL 0.57, rustc >= 1.88 |
| **Last commit** | 2026-11-02 |
| **Platforms** | R via r-universe (Linux binaries for Ubuntu noble; source builds need Rust >= 1.88) |
| **Install** | install.packages("Ropendal", repos = c("https://rgenomicsetl.r-universe.dev", "https://cloud.r-project.org")) |
| **Links** | [repository](https://github.com/RGenomicsETL/Ropendal) · [documentation](https://rgenomicsetl.github.io/Ropendal) · [benchmark](https://github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30097bf8bc9f3/README.md) |

## Verdict

Against a local MinIO server, writing a 64 MB object took 317 ms with Ropendal's default call against 732 ms for paws_put (about 2.3x), and reading it took 31.6-48.1 ms against 63.8 ms (about 1.3-2x, derived from page data). These are three-iteration bench::mark runs on localhost, so they show client overhead rather than network throughput, and the concurrent upload path was slower than the default one.

**Why tier C:** First-party; the bench::mark code and output are in the rendered README, but with three iterations against a local MinIO on an unstated machine.

## Use it when

- Moving large objects between R and S3-compatible or other OpenDAL-supported stores
- Fetching many objects concurrently from R

## Skip it when

- You need the wider AWS API surface that paws covers
- Small objects over real networks, where latency dominates both clients

## How it is fast

Requests are made by OpenDAL's Rust HTTP stack straight from R raw vectors, without paws building and copying the body through R-level request machinery; reads can be split into concurrent ranged GETs.

## What it costs

- GPL-3 licence
- Early-stage package (0.0.1 development version)

## Problems with the evidence

- Localhost MinIO removes network latency, so these numbers mostly reflect client overhead
- Three iterations on an unstated machine
- Explicit write concurrency made the upload slower here (415 ms vs 317 ms)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Local MinIO removes most network latency, so concurrency helps most when the object is large enough or when the store is remote
>
> — [github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30…](https://github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30097bf8bc9f3/README.md)

> payload_size <- 64 * 1024 * 1024
>
> — [github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30…](https://github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30097bf8bc9f3/README.md)

> #> 1 ropendal_replace               247ms    317ms      3.18        0B #> 2 ropendal_replace_concurrent    341ms    415ms      2.56        0B #> 3 paws_put                       732ms    732ms      1.37    67.7MB
>
> — [github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30…](https://github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30097bf8bc9f3/README.md)

> #> 1 ropendal_read                  48.1ms   48.1ms      20.8      64MB
>
> — [github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30…](https://github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30097bf8bc9f3/README.md)

> #> 4 ropendal_read_aio_concurrent   31.6ms   31.6ms      31.6      64MB #> 5 paws_get                       56.2ms   63.8ms      15.8    64.3MB
>
> — [github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30…](https://github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30097bf8bc9f3/README.md)

> iterations = 3,   check = FALSE
>
> — [github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30…](https://github.com/RGenomicsETL/Ropendal/blob/ab4edcca8d4dcfe2eac4f7a235f30097bf8bc9f3/README.md)

</details>
