# Kingfisher (secret scanner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Secret scanner derived from Nosey Parker; in MongoDB's own run about 2.6x to 9x faster than Gitleaks and 4x to 94x faster than TruffleHog across nine repositories.

| | |
|---|---|
| **Beats** | Gitleaks 8.30.1 and TruffleHog OSS 3.100.0 with live verification disabled, each scanning local clones and their full Git history with default detection settings |
| **Claimed result** | Median wall-clock seconds over five trials, Kingfisher 2.20 vs TruffleHog 3.100.0 vs Gitleaks 8.30.1: croc 0.36 / 2.54 / 2.35; rails 4.93 / 21.42 / 25.26; ruby 17.83 / 102.05 / 46.92; gitlab 83.96 / 462.59 / 726.61; django 3.96 / 372.25 / 19.60; lucene 11.12 / 87.03 / 50.22; mongodb 17.45 / 223.09 / 161.34; linux 86.92 / 626.05 / 588.86; typescript 20.07 / 145.31 / 177.60; sum of medians 246 / 2,042 / 1,798, which the page states as 86% less time than Gitleaks and 88% less than TruffleHog. Separate head-to-head with NoseyParker 0.24.0: sum 246 vs 444, Kingfisher faster on seven of nine, NoseyParker faster on ruby (14.56) and lucene (10.65). Per repository that is 2.6x to 9.2x faster than Gitleaks and 4.3x to 94x faster than TruffleHog (derived from page data). |
| **Workload** | Detection-only secret scanning of nine local Git clones (croc, rails, ruby, gitlab, django, lucene, mongodb, linux, typescript) including full history; each tool run five times per repository, sequentially with a rotating starting tool, page cache left warm |
| **Metric** | time |
| **Hardware** | Apple M4 Max, 16 logical CPUs, 48 GiB RAM |
| **OS** | macOS 27.2 (arm64) |
| **Toolchain** | Kingfisher 2.20, TruffleHog 3.100.0, Gitleaks 8.30.1, NoseyParker 0.24.0 (rustc version not stated) |
| **Measured** | 2026-11-20 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS and Windows release binaries |
| **Install** | brew install kingfisher, uv tool install kingfisher-bin, or a release binary (the kingfisher crate on crates.io is an unrelated project) |
| **Links** | [repository](https://github.com/mongodb/kingfisher) · [documentation](https://github.com/mongodb/kingfisher/blob/main/docs/USAGE.md) · [benchmark](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md) |

## Verdict

In MongoDB's November 2026 run Kingfisher had the lowest median time on all nine repositories, from 2.6x to 9.2x faster than Gitleaks and 4.3x to 94x faster than TruffleHog, about 7x less total time than either, while also unpacking archives the others skip. Against Nosey Parker, the Rust scanner it derives from, the lead is smaller and not universal: faster on seven of nine repositories, slower on ruby and lucene.

**Why tier A:** First-party, but the Go harness that clones the repositories, runs each tool five times and reports medians is in the repository, the exact tool versions are given, and the machine is stated (Apple M4 Max, 16 logical CPUs, 48 GiB, macOS 27.2); the rustc version is not.

## Use it when

- Scanning large repositories or monorepos with full Git history in CI or audits, where Gitleaks and TruffleHog took minutes (726.61 s and 462.59 s on GitLab against 83.96 s)
- You want live validation and revocation as well as detection, without TruffleHog's per-finding network traffic in detection runs

## Skip it when

- You already run Nosey Parker and only need detection speed: the gap is under 2.5x and Nosey Parker won on two of the nine repositories
- Your compliance or review process is built around Gitleaks' rule format and allowlists

## How it is fast

All detection rules are compiled into one Vectorscan (Hyperscan fork) database and matched with SIMD in a single pass over each blob, on all cores, and each Git blob is scanned once however many commits reach it. Regex confirmation and language-aware checks run only on the candidate spans the prefilter reports, rather than every rule's regex being run over every file.

## What it costs

- Builds against Vectorscan, a C++ library, so building from source needs cmake and Boost
- Live validation, when enabled, calls third-party APIs with the credentials it finds

## Problems with the evidence

- First-party benchmark on one Apple M4 Max laptop; no Linux or x86 numbers are published
- The tools have different rules, file-size limits, archive handling and deduplication, so equal runtime does not mean equal recall; finding counts are not comparable
- Kingfisher also extracted archives and decoded Base64, which is extra work, but it may also enumerate working-tree files the Git-history scanners don't
- TruffleHog logged errors parsing Git dates and compressed streams, and the Linux checkout had pre-existing local changes
- The NoseyParker column comes from a separate run that the harness merges into a head-to-head chart

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Scanned November 20, 2026 using Kingfisher 2.20, TruffleHog 3.100.0, and Gitleaks 8.30.1. Each value is the median wall-clock time of five sequential trials over the local repositories and their available Git history. Kingfisher and TruffleHog ran with live credential checks disabled.
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> | croc | 0.36 | 2.54 | 2.35 | | rails | 4.93 | 21.42 | 25.26 | | ruby | 17.83 | 102.05 | 46.92 | | gitlab | 83.96 | 462.59 | 726.61 | | django | 3.96 | 372.25 | 19.60 | | lucene | 11.12 | 87.03 | 50.22 | | mongodb | 17.45 | 223.09 | 161.34 | | linux | 86.92 | 626.05 | 588.86 | | typescript | 20.07 | 145.31 | 177.60 | | **Sum of medians** | **246** | 2,042 | 1,798 |
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> Kingfisher had the lowest median on **all nine repositories**. Across the summed per-repository medians, it used **86% less time than Gitleaks** and **88% less time than TruffleHog OSS**. These figures measure detection-only runtime for this workload.
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> TruffleHog logged localized errors while parsing Git dates and reading compressed streams. The Linux checkout had pre-existing changes, and scanners handle working trees and Git history differently.
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> Apple M4 Max, macOS 27.2 (arm64), 16 logical CPUs, 48 GiB RAM.
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> | ruby | 17.83 | 14.56 |
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> | lucene | 11.12 | 10.65 |
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> | **Sum of medians** | **246** | 444 |
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> \* Kingfisher extracted and scanned archive contents and decoded embedded Base64. NoseyParker ran without those preprocessing steps.  Kingfisher was **faster** on seven of nine repositories and took 44.6% less time across the sum of the medians.
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/COMPARISON.md)

> Each tool runs five times per repository with full available Git history and its default detection settings. Trials run sequentially and the starting scanner rotates each round. Each cell is the median of the five values for that metric.
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/benchmark/README.md)

> Different rules, file-size limits, archive handling, filters, provenance collection, and deduplication mean finding counts do not measure equivalent recall.
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/docs/benchmark/README.md)

> Kingfisher's scanning engine and architecture derive from Nosey Parker.
>
> — [github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d1…](https://github.com/mongodb/kingfisher/blob/6ca999982326b786437f7975e8fb58d136d4e09a/NOTICE)

</details>
