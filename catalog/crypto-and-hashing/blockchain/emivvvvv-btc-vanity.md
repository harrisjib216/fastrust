# btc-vanity (vanity address search, CPU and Metal)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Bitcoin/Ethereum/Solana vanity-address searcher whose single CPU worker tests 15.5% more Bitcoin candidates per second than vgen.

| | |
|---|---|
| **Beats** | vgen 0.3.0, another Rust vanity-address generator, on one CPU worker |
| **Claimed result** | One CPU worker: btc-vanity 304.019 ms / 16,384 candidates (53,891 candidates/s) vs vgen 0.3.0 21.432 µs / candidate (46,659 candidates/s), "approximately 15.5% faster"; Metal: 5.001 s / 524,288 candidates (104,837 candidates/s), "1.95×" btc-vanity's one-worker CPU |
| **Workload** | Fixed-work Bitcoin P2PKH candidate loop: secp256k1 public-key derivation, compressed serialization, address generation and case-sensitive prefix comparison |
| **Metric** | candidates per second (from Criterion medians) |
| **Hardware** | Apple M1 Pro (8 CPU cores, 14-core GPU, 16 GiB) |
| **OS** | macOS 15.7.4 |
| **Toolchain** | release profile; MSRV 1.89 |
| **Measured** | 2026-07-29 |
| **Last commit** | 2026-07-30 |
| **Platforms** | Linux, macOS, Windows for CPU; Metal GPU backend on Apple silicon (experimental) |
| **Install** | cargo install btc-vanity (or cargo add btc-vanity) |
| **Links** | [repository](https://github.com/Emivvvvv/btc-vanity) · [documentation](https://docs.rs/btc-vanity) · [benchmark](https://github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e106c5241b7/docs/src/performance.md) |

## Verdict

On an Apple M1 Pro, Criterion medians give one btc-vanity CPU worker 53,891 Bitcoin P2PKH candidates/s against 46,659 for one vgen worker, the stated 15.5% gain. The write-up is careful about scope: it compares single-worker engine loops only, not full multicore runs, and excludes vgen's GPU path because it failed to compile on that machine.

**Why tier C:** First-party, with the benchmark suite in the repository and the date, tree revision, CPU, OS and vgen revision stated, but no rustc version.

## Use it when

- Generating Bitcoin vanity addresses on your own machine, especially Apple silicon with Metal

## Skip it when

- You need multi-GPU or CUDA search (VanitySearch-class tools); full multicore throughput was not compared

## How it is fast

A cached secp256k1 engine that derives keys in batches and compares address prefixes on raw bytes, with an optional Metal pipeline for batched candidate generation.

## What it costs

- Creates private keys: the whole process and output path are a security boundary, as the README warns

## Problems with the evidence

- Single-worker engine loop only; multicore and end-to-end search speed not compared
- vgen is a small project rather than the usual C/CUDA vanity generators
- One machine

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> On July 29, 2026, the version 3 branch was measured at tree `db218489bd9d716814b3648496ffd9f285213bc2` on:
>
> — [github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e1…](https://github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e106c5241b7/docs/src/performance.md)

> - macOS 15.7.4; and
>
> — [github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e1…](https://github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e106c5241b7/docs/src/performance.md)

> | btc-vanity CPU, one benchmark worker | 304.019 ms / 16,384 candidates | **53,891 candidates/s** |
>
> — [github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e1…](https://github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e106c5241b7/docs/src/performance.md)

> | vgen CPU, one benchmark worker | 21.432 µs / candidate | 46,659 candidates/s |
>
> — [github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e1…](https://github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e106c5241b7/docs/src/performance.md)

> | btc-vanity Metal, batch 262,144 × ring depth 2 | 5.001 s / 524,288 candidates | **104,837 candidates/s** |
>
> — [github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e1…](https://github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e106c5241b7/docs/src/performance.md)

> For this candidate loop, btc-vanity's one-worker CPU path was approximately **15.5% faster than vgen's one-worker CPU path**. btc-vanity's Metal path delivered approximately **1.95× the throughput of its own one-worker CPU path**.
>
> — [github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e1…](https://github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e106c5241b7/docs/src/performance.md)

> The comparison used [vgen 0.3.0 at revision
>
> — [github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e1…](https://github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e106c5241b7/docs/src/performance.md)

> Apple M1 Pro with an 8-core CPU, 14-core integrated GPU, 16 GiB of unified memory, and Metal 3.
>
> — [github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e1…](https://github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e106c5241b7/README.md)

> The study did not compare the tools' full multicore CPU schedulers
>
> — [github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e1…](https://github.com/Emivvvvv/btc-vanity/blob/e9a184a02bd895a1c43efff82b747e106c5241b7/docs/src/performance.md)

</details>
