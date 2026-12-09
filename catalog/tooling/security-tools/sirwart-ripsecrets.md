# ripsecrets (pre-commit secret scanner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust secret scanner for pre-commit hooks built on ripgrep's search libraries; claims 95x over trufflehog from a single 2022 run with unstated versions.

| | |
|---|---|
| **Beats** | trufflehog and Yelp's detect-secrets (versions and modes not stated) |
| **Claimed result** | Average runtime scanning the Sentry repo on an M1 air laptop: ripsecrets 0.32s, trufflehog 31.2s (95x), detect-secrets 73.5s (226x). README: '95 times faster or more than other tools'. |
| **Workload** | Scanning a checkout of the getsentry/sentry repository for secrets, averaged over an unstated number of runs |
| **Metric** | time |
| **Hardware** | Apple M1 MacBook Air |
| **Measured** | 2022-04 |
| **Last commit** | 2025-11-11 |
| **Platforms** | Linux, macOS and Windows; single static binary |
| **Install** | brew install ripsecrets, cargo install ripsecrets (or --git from the repository), or a release binary; ripsecrets --install-pre-commit adds the hook |
| **Links** | [repository](https://github.com/sirwart/ripsecrets) · [documentation](https://github.com/sirwart/ripsecrets/blob/main/README.md) · [benchmark](https://github.com/sirwart/ripsecrets/blob/34c9e03cfa9a0b2c4576dcce6bd624e743c1c355/README.md#performance) |

## Verdict

The '95 times faster or more' is one 2022 run on the Sentry repository on an M1 Air, against trufflehog and detect-secrets in unstated versions and modes. It has not been rerun since the README table was written in the initial commit of April 2022, TruffleHog has since been rewritten in Go, and there is no comparison with Gitleaks. ripsecrets also only scans the files it is given, not Git history, so the work is not obviously equal.

**Why tier C:** First-party README table with a laptop model and nothing else: no tool versions, commands, Sentry commit or number of runs. The cargo bench suite in the repository measures ripsecrets alone.

## Use it when

- Pre-commit hooks, where a native binary with no interpreter start-up keeps each commit fast
- Scanning working trees offline, where its local-only scanning (no verification calls) is a feature

## Skip it when

- You need Git history scanned or found keys verified against provider APIs, which TruffleHog, Kingfisher or Gitleaks' git mode do
- You are choosing on speed against current Gitleaks or TruffleHog: no comparison with either as they ship today has been published

## How it is fast

All secret patterns are compiled into a single regex and run through ripgrep's libraries, so each file is read and matched once by a native binary with no interpreter start-up; it scans only the files and directories it is given, not Git history, and never makes network calls.

## What it costs

- No verification of found keys, so more false positives than a verifying scanner, which the README acknowledges
- No Git history scanning

## Problems with the evidence

- One run from April 2022, written in the repository's initial commit and never updated
- No versions, commands or modes for trufflehog or detect-secrets; TruffleHog was being rewritten in Go (v3) around then, and the two versions perform very differently
- It is unclear whether trufflehog scanned Git history or verified findings over the network, either of which is far more work than ripsecrets does
- No Gitleaks comparison, though Gitleaks is the README's third listed alternative

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Using a secret scanner shouldn't slow down your development workflow, so `ripsecrets` is 95 times faster or more than other tools.
>
> — [github.com/sirwart/ripsecrets/blob/34c9e03cfa9a0b2c4576dcce6bd624e7…](https://github.com/sirwart/ripsecrets/blob/34c9e03cfa9a0b2c4576dcce6bd624e743c1c355/README.md)

> To compare real-world performance, here's the runtime of a few different scanning tools to search for secrets in the [Sentry repo](https://github.com/getsentry/sentry) on an M1 air laptop:
>
> — [github.com/sirwart/ripsecrets/blob/34c9e03cfa9a0b2c4576dcce6bd624e7…](https://github.com/sirwart/ripsecrets/blob/34c9e03cfa9a0b2c4576dcce6bd624e743c1c355/README.md)

> | ripsecrets     | 0.32s        | 1x           | | trufflehog     | 31.2s        | 95x          | | detect-secrets | 73.5s        | 226x         |
>
> — [github.com/sirwart/ripsecrets/blob/34c9e03cfa9a0b2c4576dcce6bd624e7…](https://github.com/sirwart/ripsecrets/blob/34c9e03cfa9a0b2c4576dcce6bd624e743c1c355/README.md)

> 2. This regex is fed to [ripgrep](https://github.com/BurntSushi/ripgrep), which is specially optimized for running a regex against a large number of files quickly.
>
> — [github.com/sirwart/ripsecrets/blob/34c9e03cfa9a0b2c4576dcce6bd624e7…](https://github.com/sirwart/ripsecrets/blob/34c9e03cfa9a0b2c4576dcce6bd624e743c1c355/README.md)

> | trufflehog     | 31.2s        | 95x          |
>
> — [github.com/sirwart/ripsecrets/blob/638ceab0ade0b687ba9e8d46172a1cf5…](https://github.com/sirwart/ripsecrets/blob/638ceab0ade0b687ba9e8d46172a1cf57b4aae27/README.md)

</details>
