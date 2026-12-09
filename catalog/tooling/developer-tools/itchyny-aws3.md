# aws3 (aws s3 compatible command in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Single-binary replacement for aws s3: about 5x faster on many small files and 1.5x to 2x on large transfers and listings.

| | |
|---|---|
| **Beats** | AWS CLI 2.42.5 (aws s3); also s5cmd 2.3.0 and s7cmd 1.9.0 |
| **Claimed result** | Default settings: many small files five to six times faster than aws s3; listing 10000 objects about twice as fast; a 256 MiB file downloaded in about 0.4 seconds, two to three times faster than the other tools, and uploaded about 1.5 times faster than aws s3; 26 to 61 MiB of memory |
| **Workload** | List 1,000 and 10,000 objects, upload and download 1,000 files of 16 KiB and one 256 MiB file to S3 in the same region over HTTPS, at default settings and at concurrency 10 and 64. |
| **Metric** | wall time, CPU time and memory (means of five runs, three for 256 MiB) |
| **Hardware** | AWS EC2 c9g.2xlarge (Graviton5, 8 vCPUs, 16 GiB), files on a memory file system |
| **OS** | Amazon Linux 2023 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows single binary; container image |
| **Install** | cargo install aws3 |
| **Links** | [repository](https://github.com/itchyny/aws3) · [benchmark](https://github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090db0/README.md) |

## Verdict

From an EC2 instance in the same region, aws3 with default settings transferred many small files five to six times faster than aws s3, listed 10000 objects about twice as fast, downloaded a 256 MiB file in about 0.4 seconds (two to three times faster than the other tools) and uploaded it about 1.5 times faster, with a tenth to a third of the memory. Much of the small-file gain is concurrency: at the same concurrency of 10 every tool takes about the same time, and s5cmd is level or ahead at high concurrency.

**Why tier C:** First-party, but a careful method: real S3 from a stated EC2 instance type and OS, tool versions, means of five runs with the tools interleaved; no build details, and the per-cell timings are in an unpinned chart.

## Use it when

- Scripts and CI jobs that call aws s3 cp/sync/ls many times or move many small files
- Containers where the 250 MiB AWS CLI install is a burden

## Skip it when

- You already tune the AWS CLI's max_concurrent_requests: at equal concurrency small-file transfers take about the same time
- You need s3api operations it does not cover

## How it is fast

Native code with no Python start-up, and higher default concurrency (up to 64 files at once and 10 parts each) than the AWS CLI's 10 connections.

## What it costs

- Supports the commonly used aws s3 and s3api operations, not all of them

## Problems with the evidence

- First-party benchmark from one region and instance type
- At the same concurrency the small-file advantage over aws s3 largely disappears; s5cmd is a little faster in some cells

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> instance of c9g.2xlarge (Graviton5, 8 vCPUs, 16 GiB) in the same region, with Amazon Linux 2023 and the files on a memory file system. The tools are AWS CLI 2.42.5, s5cmd 2.3.0, s7cmd 1.9.0 and aws3 0.5.1 built for glibc
>
> — [github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090d…](https://github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090db0/README.md)

> results are the means of five runs, or three runs for the files of 256 MiB
>
> — [github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090d…](https://github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090db0/README.md)

> aws3 lists 10000 objects about twice as fast as `aws s3` and about as fast as the other tools
>
> — [github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090d…](https://github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090db0/README.md)

> With the default settings, aws3 transfers many small files five to six times faster than `aws s3`, a little slower than s5cmd with its 256 files at once
>
> — [github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090d…](https://github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090db0/README.md)

> With the same concurrency of 10, the transfers of many small files take about the same time with every tool
>
> — [github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090d…](https://github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090db0/README.md)

> aws3 downloads a file of 256 MiB in about 0.4 seconds with every setting, two to three times faster than the other tools with the default settings, and the fastest of all with the same concurrency. aws3 uploads it about 1.5 times faster than `aws s3` with the default settings
>
> — [github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090d…](https://github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090db0/README.md)

> aws3 uses 26 to 61 MiB of memory for a file of 256 MiB, a tenth to a third of `aws s3`
>
> — [github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090d…](https://github.com/itchyny/aws3/blob/38f58bf6746c8954f6ca7497104d6a31b3090db0/README.md)

</details>
