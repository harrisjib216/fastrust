# Nosey Parker (secret scanner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Retired Hyperscan-based secret scanner; in a competitor's 2026 run about 3x to 8x faster than Gitleaks and 3x to 70x faster than TruffleHog on nine repositories.

| | |
|---|---|
| **Beats** | truffleHog3 (the Python fork of truffleHog) in Praetorian's 2022 test; Gitleaks 8.30.1 and TruffleHog OSS 3.100.0 (Go, verification off) in MongoDB's November 2026 runs |
| **Claimed result** | Praetorian blog post: 'up to 100x faster than common alternatives'; on over 100 client repositories (roughly 80k commits, 3 GiB) Nosey Parker took 4 minutes on a single core, truffleHog3 44 minutes on all 6 cores and 110 minutes with entropy checks. MongoDB's benchmark, median seconds, NoseyParker 0.24.0 vs TruffleHog 3.100.0 vs Gitleaks 8.30.1: croc 0.52 / 2.54 / 2.35; rails 6.13 / 21.42 / 25.26; ruby 14.56 / 102.05 / 46.92; gitlab 167.78 / 462.59 / 726.61; django 5.27 / 372.25 / 19.60; lucene 10.65 / 87.03 / 50.22; mongodb 21.34 / 223.09 / 161.34; linux 169.94 / 626.05 / 588.86; typescript 48.69 / 145.31 / 177.60; sums 444 / 2,042 / 1,798. That is 3.2x to 7.6x faster than Gitleaks and 2.8x to 70.6x faster than TruffleHog (derived from page data, across two runs). |
| **Workload** | Secret scanning of local Git clones with full history: over 100 confidential client repositories (Praetorian, 2022); nine public repositories from croc to the Linux kernel, median of five runs (MongoDB, November 2026) |
| **Metric** | time |
| **Hardware** | 6-core MacBook Pro (2022 test); Apple M4 Max, 16 logical CPUs, 48 GiB RAM (2026 benchmark) |
| **OS** | macOS 27.2 (arm64) for the 2026 benchmark |
| **Toolchain** | NoseyParker 0.24.0, TruffleHog 3.100.0, Gitleaks 8.30.1 (2026); truffleHog3 version not stated (2022) |
| **Measured** | 2026-11-20 |
| **Last commit** | 2026-02-21 |
| **Platforms** | x86_64 and aarch64 Linux and macOS binaries, Docker image |
| **Install** | brew install noseyparker, a release binary, or docker run ghcr.io/praetorian-inc/noseyparker (not on crates.io) |
| **Links** | [repository](https://github.com/praetorian-inc/noseyparker) · [documentation](https://github.com/praetorian-inc/noseyparker/blob/main/README.md) · [benchmark](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md) |

## Verdict

Praetorian's 2022 test had Nosey Parker scan about 3 GiB of client history in 4 minutes on one core against 44 minutes for truffleHog3 on six. MongoDB's November 2026 benchmark, run by a competitor, puts Nosey Parker 0.24.0 at 444 s summed over nine repositories against 1,798 s for Gitleaks and 2,042 s for TruffleHog: about 3x to 8x faster than Gitleaks and 3x to 70x faster than TruffleHog. That doesn't reach the blog's 'up to 100x', but it was faster on every repository. The project is retired in favour of Titus.

**Why tier B:** The current numbers come from MongoDB's Kingfisher benchmark, independent of Praetorian with a public harness, versions and machine stated; but the Nosey Parker column was a separate run set beside the three-tool table, so the ratios cross runs. Praetorian's own figures are a 2022 blog post on confidential client data.

## Use it when

- Bulk scans of large Git histories where Gitleaks or TruffleHog take many minutes (588.86 s and 626.05 s on the Linux tree against 169.94 s)
- You already have it in a pipeline and need detection only, with no validation network traffic

## Skip it when

- Starting fresh: it is retired, its successor is Titus, and Kingfisher, which derives from it, was faster on seven of the nine repositories in the same benchmark
- You need live verification of found credentials, which it does not do

## How it is fast

Every rule's pattern goes into one Hyperscan/Vectorscan database that scans each input in a single SIMD pass, with the full regex run only where the prefilter hits; Git history is enumerated so that each blob is scanned once no matter how many commits reach it, and inputs are spread over all cores.

## What it costs

- Depends on Vectorscan/Hyperscan, a C++ library, which complicates builds from source
- Detection only: no validation or revocation of what it finds

## Problems with the evidence

- The project is officially retired and gets no rule or security updates
- The 2022 figures are first-party, on confidential data, against truffleHog3, a Python fork that is no longer the TruffleHog most people run
- MongoDB's Nosey Parker numbers come from a separate run from its Gitleaks/TruffleHog table, on one Apple laptop, by the maker of a competing scanner
- Rule sets differ, so the tools do not find the same secrets and runtime says nothing about recall

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> speed, being up to 100x faster than common alternatives
>
> — [praetorian.com/blog/nosey-parker-ai-secrets-scanner-release/](https://www.praetorian.com/blog/nosey-parker-ai-secrets-scanner-release/)

> a client provided us with over 100 git repositories comprising roughly 80k commits and 3 GiB of data. We scanned these repositories with Nosey Parker (with and without the ML denoiser) as well as truffleHog3 (a more actively maintained fork of the truffleHog secrets scanner).
>
> — [praetorian.com/blog/nosey-parker-ai-secrets-scanner-release/](https://www.praetorian.com/blog/nosey-parker-ai-secrets-scanner-release/)

> Nosey Parker scanned the repositories in their entirety in 4 minutes using a single core of a 6-core MacBook Pro, producing 290 distinct findings.
>
> — [praetorian.com/blog/nosey-parker-ai-secrets-scanner-release/](https://www.praetorian.com/blog/nosey-parker-ai-secrets-scanner-release/)

> In comparison, truffleHog3 took 44 minutes to scan the same repositories using all 6 cores, producing 266 findings after deduplication. When run with entropy checks enabled, truffleHog3 took 110 minutes to scan and produced 53k findings after deduplication.
>
> — [praetorian.com/blog/nosey-parker-ai-secrets-scanner-release/](https://www.praetorian.com/blog/nosey-parker-ai-secrets-scanner-release/)

> | Repository | Kingfisher 2.20\* (s) | NoseyParker 0.24.0 (s) | |---|---:|---:| | croc | 0.36 | 0.52 | | rails | 4.93 | 6.13 | | ruby | 17.83 | 14.56 | | gitlab | 83.96 | 167.78 | | django | 3.96 | 5.27 | | lucene | 11.12 | 10.65 | | mongodb | 17.45 | 21.34 | | linux | 86.92 | 169.94 | | typescript | 20.07 | 48.69 | | **Sum of medians** | **246** | 444 |
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> | Repository | Kingfisher | TruffleHog | Gitleaks | |---|---:|---:|---:| | croc | 0.36 | 2.54 | 2.35 | | rails | 4.93 | 21.42 | 25.26 | | ruby | 17.83 | 102.05 | 46.92 | | gitlab | 83.96 | 462.59 | 726.61 | | django | 3.96 | 372.25 | 19.60 | | lucene | 11.12 | 87.03 | 50.22 | | mongodb | 17.45 | 223.09 | 161.34 | | linux | 86.92 | 626.05 | 588.86 | | typescript | 20.07 | 145.31 | 177.60 | | **Sum …
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> Apple M4 Max, macOS 27.2 (arm64), 16 logical CPUs, 48 GiB RAM.
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> toolNoseyParker     = "NoseyParker" // Optional series from a comparable, separate benchmark.
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/benchmark/main.go)

> # Nosey Parker is now Replaced by Titus. Nosey Parker is Officially Retired
>
> — [github.com/praetorian-inc/noseyparker/blob/2e6e7f36ce36619852532bbe…](https://github.com/praetorian-inc/noseyparker/blob/2e6e7f36ce36619852532bbe698d8cb7a26d2da7/README.md)

> Scanned 19.19 GiB from 335,849 blobs in 17 seconds (1.11 GiB/s); 2,178/2,178 new matches
>
> — [github.com/praetorian-inc/noseyparker/blob/2e6e7f36ce36619852532bbe…](https://github.com/praetorian-inc/noseyparker/blob/2e6e7f36ce36619852532bbe698d8cb7a26d2da7/README.md)

</details>
