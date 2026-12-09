# rwalk (web directory scanner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Async Rust web path brute-forcer; 3.5x faster than dirsearch, but level with ffuf (2.41 s vs 2.55 s, within error) in its own benchmark.

| | |
|---|---|
| **Beats** | ffuf (Go) and dirsearch (Python), each with 100 threads; gobuster, the category default, was not measured |
| **Claimed result** | hyperfine, 10 runs, 100 threads, common.txt against http://ffuf.me/cd/basic from a 2023 MacBook Pro (M3 Pro) on a 10 Gbps connection via WiFi: rwalk 2.406 ± 0.094 s, ffuf 2.552 ± 0.181 s (relative 1.06 ± 0.09), dirsearch 8.528 ± 0.149 s (relative 3.54 ± 0.15) |
| **Workload** | Brute-forcing paths from SecLists' common.txt wordlist against ffuf's public practice target http://ffuf.me/cd/basic |
| **Metric** | time (mean of 10 runs) |
| **Hardware** | 2023 MacBook Pro, Apple M3 Pro; 10 Gbps connection via WiFi |
| **OS** | macOS |
| **Toolchain** | hyperfine; rwalk 0.3.15 release build; ffuf and dirsearch versions not stated |
| **Measured** | 2024-02 |
| **Last commit** | 2025-05-16 |
| **Platforms** | Linux, macOS and Windows (CLI) |
| **Install** | cargo install rwalk |
| **Links** | [repository](https://github.com/cestef/rwalk) · [documentation](https://rwalk.cstef.dev) · [benchmark](https://github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a14/README.md) |

## Verdict

rwalk was 3.5x faster than dirsearch, but against ffuf the gap is 2.406 s vs 2.552 s (1.06x) with overlapping error bars, a tie within noise on a scan run over WiFi against a public test server. gobuster was not in the comparison.

**Why tier C:** First-party; the hyperfine task is in braise.toml and the machine and target are stated, but the ffuf and dirsearch versions are not, and the run goes over a WiFi link to a public host.

## Use it when

- You want a Rust-native ffuf-style scanner built for recursive scans with large wordlists
- Replacing dirsearch, which was 3.5x slower in the same run

## Skip it when

- You already use ffuf or gobuster for speed: the measured difference with ffuf is within noise
- You need results that reflect your network: scan speed is dominated by the target and link, not the client

## How it is fast

Requests are issued concurrently from a Tokio runtime with a reqwest client across the configured number of tasks (100 here), so throughput is bounded by the network and target rather than by the client; dirsearch is a Python tool.

## What it costs

- A smaller user base and wordlist/plugin ecosystem than ffuf or gobuster
- Aggressive concurrency can trip rate limits or WAFs on real targets

## Problems with the evidence

- Network-bound benchmark over WiFi against a public server; the README itself says to take the results with a grain of salt
- No versions for ffuf or dirsearch, and gobuster, the most common default, was not measured
- Numbers date from February 2024 (rwalk 0.3.15); the scanner has been reworked through 0.9 since

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> The following benchmarks were run on a 2023 MacBook Pro with an M3 Pro chip on a 10 Gbps connection via WiFi. The target was [http://ffuf.me/cd/basic](http://ffuf.me/cd/basic) and the wordlist was [common.txt]
>
> — [github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a…](https://github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a14/README.md)

> Each tool was run `10` times with `100` threads. The results are below:
>
> — [github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a…](https://github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a14/README.md)

> | `rwalk`     | 2.406 ± 0.094 |   2.273 |   2.539 |        1.00 | | `dirsearch` | 8.528 ± 0.149 |   8.278 |   8.743 | 3.54 ± 0.15 | | `ffuf`      | 2.552 ± 0.181 |   2.380 |   3.005 | 1.06 ± 0.09 |
>
> — [github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a…](https://github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a14/README.md)

> Please take these results with a grain of salt.
>
> — [github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a…](https://github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a14/README.md)

> Run the benchmarks against ffuf and dirsearch
>
> — [github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a…](https://github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a14/braise.toml)

> tokio = { version = "1.37.0"
>
> — [github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a…](https://github.com/cestef/rwalk/blob/40922cd3b125d9cce0b7bb171b8d221dacb46a14/Cargo.toml)

</details>
