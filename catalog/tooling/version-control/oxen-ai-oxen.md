# Oxen (data version control)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Git-like version control for large datasets; pushes ImageNet 4.4x faster than DVC + S3 in its own test, though its 18x lead over Git LFS is measured against GitHub's LFS server.

| | |
|---|---|
| **Beats** | Git with Git LFS (pushing to GitHub), DVC with S3, local or DagsHub remotes, and aws s3 cp |
| **Claimed result** | ImageNet (1M+ images), local disk to remote: Oxen 1 hour and 6 mins, tarball + S3 2 hours 21 mins, aws s3 cp 2 hours 48 mins, DVC + local 3 hours, DVC + S3 4 hours and 51 mins, Git-LFS 20 hours. CelebA (202,599 images): Oxen under 6 minutes, aws s3 cp 38.87 mins, DVC + DagsHub ~2 hours 40 minutes, git + LFS to GitHub 264.55 mins for the push. |
| **Workload** | Adding, committing and pushing an image dataset (ImageNet-1k, 1M+ files; CelebA, 202,599 files) from local disk to each tool's remote |
| **Metric** | total wall time from local files to remote |
| **Hardware** | AWS t3.2xlarge (8 vCPU, 32 GiB RAM, 1 TB EBS), transfers within us-west-1 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows CLI and server; Python bindings |
| **Install** | brew install oxen (Python: pip install oxenai) |
| **Links** | [repository](https://github.com/Oxen-AI/Oxen) · [documentation](https://docs.oxen.ai) · [benchmark](https://docs.oxen.ai/examples/data/performance) |

## Verdict

Oxen moved ImageNet to its remote in 1 h 6 min against 20 h for Git LFS and 4 h 51 min for DVC + S3, but the Git LFS runs push to GitHub (the CelebA log shows 1.4 GB at 99 KB/s), so they time GitHub's LFS ingest more than git-lfs. The DVC and S3 runs are a fairer 2.1-4.4x. These are single, undated runs with no tool versions.

**Why tier C:** First-party write-ups with step-by-step commands and the EC2 instance named, but single runs, no dates or tool versions, and different remote services for each tool.

## Use it when

- Versioning datasets with hundreds of thousands of files, where Git LFS and DVC push slowly
- You want to browse and query dataset versions on a hub after pushing

## Skip it when

- Small datasets already handled by Git LFS
- You are tied to an S3/GCS layout that other tools read directly

## How it is fast

Files are hashed with a fast hash into a Merkle tree so unchanged subtrees can be skipped, and pushes go to Oxen's own server with compression and deduplication instead of one object at a time through the Git LFS or S3 APIs.

## What it costs

- Needs an Oxen server or the Oxen hub as the remote
- Not Git: a separate tool and repository format

## Problems with the evidence

- Git LFS was pushed to GitHub, whose LFS throughput (99 KB/s in the CelebA log) dominates its time
- Single runs, undated, with no versions for Oxen, DVC, Git LFS or the AWS CLI
- Each tool used a different remote service

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Tool Time Can view data? 🐂 Oxen.ai 1 hour and 6 mins ✅ Yes Tarball + S3 2 hours 21 mins ❌ No aws s3 cp 2 hours 48 mins ❌ No DVC + Local 3 hours ❌ No DVC + S3 4 hours and 51 mins ✅ Yes w/ Other Tools Git-LFS 20 hours ❌ No
>
> — [docs.oxen.ai/examples/data/performance](https://docs.oxen.ai/examples/data/performance)

> All of the benchmarks were executed on a t3.2xlarge EC2 instance with 8 vCPUs and 32 GiB of RAM and a 1TB EBS volume attached.
>
> — [docs.oxen.ai/examples/data/performance](https://docs.oxen.ai/examples/data/performance)

> Pushing data to the remote takes over 20 hours in the case of ImageNet, even on the same network as our other tests.
>
> — [docs.oxen.ai/examples/data/performance](https://docs.oxen.ai/examples/data/performance)

> git push origin main # 19 hours
>
> — [docs.oxen.ai/examples/data/performance](https://docs.oxen.ai/examples/data/performance)

> ## CelebA Dataset  The CelebA dataset has 202,599 images of celebrity faces and their attributes.  ~ TLDR ~  * ✅ Oxen syncs all the images in under 6 minutes * 👎 aws s3 cp takes almost 40 minutes to sync all 200k images * 😩 DVC+Dags Hub took over 2 hours and 40 minutes with intermittent failures * 🐢 git+git lfs syncing GitHub took over 4 hours
>
> — [github.com/Oxen-AI/Oxen/blob/edb2390125deade683900fd889aeb2c83c99c6…](https://github.com/Oxen-AI/Oxen/blob/edb2390125deade683900fd889aeb2c83c99c6a3/Performance.md)

> The AWS S3 tool syncs each image sequentially and takes about 38 minutes to complete. Oxen optimizes the file transfer, compresses the data, and has a 5-10x performance improvement depending on your network and compute.  ``` time aws s3 cp images/ s3://testing-celeba --recursive ________________________________________________________ Executed in   38.87 mins ```
>
> — [github.com/Oxen-AI/Oxen/blob/edb2390125deade683900fd889aeb2c83c99c6…](https://github.com/Oxen-AI/Oxen/blob/edb2390125deade683900fd889aeb2c83c99c6a3/Performance.md)

> ``` $ git remote add origin git@github.com:Oxen-AI/GitLFS-CelebA.git $ git push origin main # ~264 mins  Uploading LFS objects: 100% (202468/202468), 1.4 GB | 99 KB/s, done. ________________________________________________________ Executed in  264.55 mins    fish           external  ```  Total time: ~4.4 hours
>
> — [github.com/Oxen-AI/Oxen/blob/edb2390125deade683900fd889aeb2c83c99c6…](https://github.com/Oxen-AI/Oxen/blob/edb2390125deade683900fd889aeb2c83c99c6a3/Performance.md)

</details>
