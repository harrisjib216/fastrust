# SonicDB S6 / Carmen (Rust Verkle-trie state database for the Sonic blockchain)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust (S6 Verkle database) and Go (other Carmen schemas)` · `BUSL-1.1 (changes to LGPL-3.0 on 2028-04-16)` · 🟢 active

> Sonic's Rust Verkle-trie state database; 3.2x faster block replay than an authors-extended Geth Verkle (2.85x elsewhere in the paper), BSL-licensed.

| | |
|---|---|
| **Beats** | Geth's Verkle trie (go-verkle), which the authors extended with a LevelDB backend because the original ran in memory only and was removed from Geth in v1.17.0 |
| **Claimed result** | First 40M Sonic blocks: LiveDB 42h43m vs Geth Verkle (LevelDB) 137h53m, 3.2x (2.85x in the contributions list); ArchiveDB 56h12m, 24% slower than LiveDB. LiveDB size 17.9 GiB vs Geth Verkle 25.6 GiB; 97.8% smaller than the unspecialized layout (817.1 or 1,078 GiB); ArchiveDB 16,141 GiB to 809 GiB |
| **Workload** | Replaying the first 40 million blocks of the Sonic mainnet into the state database (live and archive modes), measuring wall time and Mgas/s, plus on-disk size; mainnet block latency over one peak day. |
| **Metric** | time (wall-clock replay) and storage size |
| **Hardware** | AMD Ryzen 5 3600, 64 GB RAM |
| **Toolchain** | rustc 1.92.0, Go 1.25.7 |
| **Measured** | 2026-05 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux x86-64 (Sonic node operators) |
| **Install** | Part of the Sonic client; not published as a crate |
| **Links** | [repository](https://github.com/0xsoniclabs/carmen) · [benchmark](https://arxiv.org/html/2604.06579v2) |

## Verdict

On replaying Sonic's first 40M blocks, the Rust LiveDB took 42h43m against 137h53m for the authors' persistent Geth Verkle build, which is the 3.2x the abstract claims; the contributions list in the same paper says 2.85x. The baseline is a discontinued Geth component that the Sonic team had to extend with LevelDB themselves, so it is their reconstruction rather than a maintained default. The headline 97.8% storage reduction is against the authors' own unspecialized layout (given as 817.1 GiB in one place and 1,078 GiB in another); against Geth Verkle the saving is smaller, 17.9 GiB against 25.6 GiB, and Geth compresses its data while S6 does not. The code is under the Business Source License, which bars production use outside Sonic.

**Why tier C:** First-party (Sonic Labs). The CPU, RAM, Go and rustc versions are stated and the baseline branch is linked, but throughput is shown in figures and the paper gives two different speedups.

## Use it when

- Studying storage layouts for Verkle-trie state on fast, non-forking chains

## Skip it when

- Any production use outside Sonic: the Business Source License forbids it
- Forking chains such as Ethereum, whose state databases must keep diverging versions

## How it is fast

Exploits Sonic's non-forking chain: nodes come in occupancy-specialized sizes chosen by dynamic programming, archive history stores delta nodes with only changed slots, and updates are batched with multi-threaded, work-stealing commitment recomputation that caches Pedersen commitment state homomorphically.

## What it costs

- Relies on the chain never forking
- Stores data uncompressed

## Problems with the evidence

- First-party benchmark against a baseline the authors built from a discontinued Geth component
- The paper states both 3.2x and 2.85x for the same comparison
- The 97.8% storage figure is against the authors' unspecialized layout, with two different baseline sizes

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Our implementation outperforms the Geth Verkle implementation by a factor of 3.2x, taking 42h43m to process the first 40M blocks, compared to 137h53m for the Geth Verkle implementation.
>
> — [arxiv.org/html/2604.06579v2](https://arxiv.org/html/2604.06579v2)

> achieving 2.85× higher throughput than a persistent Geth Verkle baseline while keeping archive performance at production block rate.
>
> — [arxiv.org/html/2604.06579v2](https://arxiv.org/html/2604.06579v2)

> The archive implementation takes 56h12m, 24% slower than the live implementation
>
> — [arxiv.org/html/2604.06579v2](https://arxiv.org/html/2604.06579v2)

> Moreover, the verkle implementation has been discontinued and removed starting from Geth v1.17.0
>
> — [arxiv.org/html/2604.06579v2](https://arxiv.org/html/2604.06579v2)

> To enable a fair comparison, we extended the Geth Verkle implementation to include a LevelDB storage backend.
>
> — [arxiv.org/html/2604.06579v2](https://arxiv.org/html/2604.06579v2)

> Using 10 specializations computed using the dynamic programming model reduces the storage space by 97.8%, from 817.1 GiB to 17.9 GiB.
>
> — [arxiv.org/html/2604.06579v2](https://arxiv.org/html/2604.06579v2)

> First, the dynamic-programming-selected set of 10 node specializations reduces LiveDB storage by 97.8%, from 1,078 GiB to 17.9 GiB
>
> — [arxiv.org/html/2604.06579v2](https://arxiv.org/html/2604.06579v2)

> Geth Verkle uses 25.6 GiB of storage, which is 40% larger than our Rust file implementation. It is worth noting that the Geth Verkle LevelDB backend compresses the stored data, while our file implementation does not.
>
> — [arxiv.org/html/2604.06579v2](https://arxiv.org/html/2604.06579v2)

> The combination of the two optimizations reduces the size by 94.99%, going from 16141 GiB to 809 GiB.
>
> — [arxiv.org/html/2604.06579v2](https://arxiv.org/html/2604.06579v2)

> All experiments were conducted on a commodity machine equipped with an AMD Ryzen 5 3600 CPU and 64 GB of RAM, running Go 1.25.7 and rustc 1.92.0.
>
> — [arxiv.org/html/2604.06579v2](https://arxiv.org/html/2604.06579v2)

> The BSL prohibits Sonic-DB (Carmen) from being used in production by any other project.
>
> — [github.com/0xsoniclabs/carmen/blob/859fbf1b39cf7ecfa2cd918af1ff3ba1…](https://github.com/0xsoniclabs/carmen/blob/859fbf1b39cf7ecfa2cd918af1ff3ba1e3a87b05/README.md)

</details>
