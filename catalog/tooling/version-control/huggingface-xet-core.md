# xet-core / hf-xet (Hugging Face Xet storage client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Python bindings as hf-xet)` · `Apache-2.0` · 🟢 active

> Rust chunk-deduplicating client for Hugging Face's Xet storage; on an iteratively updated dataset it moved data about 2x faster than Git LFS, by not re-sending unchanged chunks.

| | |
|---|---|
| **Beats** | Git LFS, which stores and transfers every version of a large file whole |
| **Claimed result** | CORD-19 dataset with 50 incremental updates, Git LFS vs Xet-backed repository: average download 51 vs 19 minutes, average upload 47 vs 24 minutes, storage 8.9 vs 3.52 GB ('a consistent 50% improvement in storage and transfer performance'); later claim 'by a factor of 2-3x in some cases' |
| **Workload** | Uploading and downloading every version of an iteratively updated dataset (CORD-19 research papers, 2020-2022, 50 incremental updates) through a Git LFS-backed repository and a content-defined-chunking Xet-backed repository. |
| **Metric** | average upload and download time, and stored bytes |
| **Toolchain** | XetHub's previous CDC-backed storage implementation (version and date not given) |
| **Measured** | 2024-11-20 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | pip install hf-xet, which huggingface_hub uses automatically for Xet-enabled repositories |
| **Links** | [repository](https://github.com/huggingface/xet-core) · [documentation](https://huggingface.co/docs/hub/xet/index) · [benchmark](https://huggingface.co/blog/from-files-to-chunks) |

## Verdict

Hugging Face's only published head-to-head against Git LFS is a dataset with 50 incremental updates, where chunk-level deduplication avoids re-sending unchanged data: average download 19 vs 51 minutes, upload 24 vs 47 minutes, storage 3.52 vs 8.9 GB. The run used XetHub's previous CDC implementation, before the current Rust client, and gives no network or hardware; the gain applies to repeatedly edited files, while a first upload of new data has nothing to deduplicate. The later 'faster uploads and downloads (by a factor of 2-3x in some cases)' is not broken down.

**Why tier C:** First-party blog posts by the Xet team; the comparison table names the dataset and averages but no machine, network, client versions or method, and it predates the current xet-core client.

## Use it when

- Repeatedly editing large model or dataset files on the Hugging Face Hub (appends, metadata changes, fine-tune checkpoints)
- Large files with shared content across versions or across files

## Skip it when

- One-off uploads of new data, where there is nothing to deduplicate
- Hosts other than the Hugging Face Hub: the client speaks Xet's CAS protocol, not generic Git LFS

## How it is fast

Files are split with content-defined chunking and addressed by chunk hash, so a new version only uploads the chunks that changed and downloads reuse chunks already in the local cache; Git LFS treats each version as a new whole file.

## What it costs

- Not meant to be used directly: it is driven through huggingface_hub
- Ties large-file storage to the Hub's Xet backend

## Problems with the evidence

- The published comparison used XetHub's earlier implementation, not today's xet-core
- Incremental-update workload chosen to show deduplication
- No hardware, network or version details

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> we benchmarked our previous implementation of CDC-backed storage at XetHub against Git LFS and found a consistent 50% improvement in storage and transfer performance across three iterative development use cases.
>
> — [huggingface.co/blog/from-files-to-chunks](https://huggingface.co/blog/from-files-to-chunks)

> One example was the CORD-19 dataset , a collection of COVID-19 research papers curated between 2020 and 2022 with 50 incremental updates.
>
> — [huggingface.co/blog/from-files-to-chunks](https://huggingface.co/blog/from-files-to-chunks)

> Metric Git LFS-backed Repository Xet-backed Repository Average Download Time 51 minutes 19 minutes Average Upload Time 47 minutes 24 minutes Storage Used 8.9 GB 3.52 GB
>
> — [huggingface.co/blog/from-files-to-chunks](https://huggingface.co/blog/from-files-to-chunks)

> Published November 20, 2024
>
> — [huggingface.co/blog/from-files-to-chunks](https://huggingface.co/blog/from-files-to-chunks)

> to deliver faster uploads and downloads to AI builders (by a factor of 2-3x in some cases)
>
> — [huggingface.co/blog/from-chunks-to-blocks](https://huggingface.co/blog/from-chunks-to-blocks)

> This library is not meant to be used directly, and is instead intended to be used from [huggingface_hub](https://pypi.org/project/huggingface-hub).
>
> — [github.com/huggingface/xet-core/blob/3ff166d55c89838e4600715e9c304f…](https://github.com/huggingface/xet-core/blob/3ff166d55c89838e4600715e9c304f4d0f42cacf/README.md)

</details>
