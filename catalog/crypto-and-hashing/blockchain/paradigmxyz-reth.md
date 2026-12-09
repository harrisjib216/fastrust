# Reth (Ethereum and OP Stack execution client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust Ethereum client: Base measured 1.4x faster median and 3.3x faster p99 block building than Geth archive nodes on 6x less disk; independent mainnet replays are mixed.

| | |
|---|---|
| **Beats** | go-ethereum (op-geth on Base) as an archive node with LevelDB and the hash-based state scheme, in Base's December 2024 replay; Geth v1.14.0 and Nethermind v1.25.4 in Paradigm's own 2024 RPC and sync benchmarks |
| **Claimed result** | Base mainnet archive nodes, Geth vs Reth: block building p50 374ms vs 260ms, p95 1660ms vs 560ms, p99 2319ms vs 698ms, p999 3079ms vs 889ms; disk 16.61TB vs 2.74TB, weekly growth ~560GB vs ~50GB; provisioning a new node 15 hours vs 3 hours. Ratios: 1.4x faster median and 3.3x faster p99 block building, 6.1x less disk (derived from page data) |
| **Workload** | Base: blocks 13087231 to 13092230 of Base mainnet (5,000 blocks picked for their many expensive blocks) replayed into Reth and Geth archive nodes with the replayor tool, recording block-building latency, plus disk usage and node provisioning time from production. Nethermind: identical historical Ethereum mainnet payloads (blocks 22,360,000 to 22,370,000) replayed back to back into each client from the same snapshot, and the same blocks merged 100 at a time into 1.1-gigagas payloads. |
| **Metric** | block building latency; disk usage; provisioning time |
| **Hardware** | AWS i3en.12xlarge with its NVMe drives in RAID0 formatted as ext4 (Base); an OVH Advance-2 class machine (Nethermind); Latitude c3.large bare metal (Paradigm 2024) |
| **Toolchain** | Release binaries; Reth and Geth versions not stated by Base; Geth configured with LevelDB and hashdb |
| **Measured** | 2024-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x86_64 and aarch64; also usable as a library (the Reth SDK) for custom nodes and L2s |
| **Install** | Prebuilt binaries or Docker image ghcr.io/paradigmxyz/reth; cargo install from the repository with --profile maxperf |
| **Links** | [repository](https://github.com/paradigmxyz/reth) · [documentation](https://reth.rs) · [benchmark](https://www.base.org/blog/scaling-base-with-reth) |

## Verdict

As an archive node it holds, independently: Base measured Reth building blocks at 260 ms median against 374 ms for Geth and 698 ms against 2319 ms at p99, on 2.74TB of disk against 16.61TB, replaying 5,000 expensive Base blocks. As a general claim of a faster execution client it is mixed: Paradigm's own Geth comparisons are charts plus the words state of the art, and Nethermind's December 2025 replay of mainnet blocks found Reth slightly slower than Geth on real blocks and twice as slow on merged 1.1-gigagas blocks (a tooling issue Reth later identified).

**Why tier B:** The numbers in text come from Base, a Reth user rather than its author, with the instance type, storage setup, block range and replay tool stated; Reth and Geth versions are not given, and Paradigm's own benchmarks publish their Geth comparisons only as images.

## Use it when

- Archive nodes, where Reth's flat storage needs a fraction of Geth's disk and grows far more slowly
- RPC-heavy, indexing, tracing and block-building infrastructure on OP Stack chains or Ethereum mainnet
- You want to build a custom node or L2 from Rust libraries (the Reth SDK)

## Skip it when

- You assume it executes mainnet blocks faster than every other client: Nethermind's replay put Reth slightly behind Geth on real blocks
- You run a Geth full node with the path-based scheme, which prunes old trie nodes; Base's disk comparison is between archive nodes

## How it is fast

Reth executes with revm and stores state in MDBX, a memory-mapped B+tree, with immutable history (headers, transactions, receipts, and since 2.0 changesets) moved to append-only static files and history indices compressed as Roaring bitmaps, which is what keeps an archive node near 2-3 TB where a hash-scheme Geth archive node on LevelDB keeps every trie node. Initial sync runs as stages (headers, bodies, sender recovery, execution, hashing, Merkle) with ETL batching to cut write amplification, and at the tip the state root is computed in parallel with execution over an in-memory sparse trie.

## What it costs

- MDBX memory-maps the database, so it relies on fast NVMe storage and the page cache; Paradigm recommends over 16K IOPS on cloud disks
- Major versions have required resyncs when the database format changed (beta, storage v2)

## Problems with the evidence

- Base's Geth archive node used LevelDB and the hash-based scheme, the configuration archive mode required at the time; Geth's newer Pebble database and path-based archive mode are not compared
- Base reports neither the Reth nor the Geth version, and op-geth is Base's fork of Geth
- Nethermind's December 2025 benchmark comes from a competing client team, publishes per-client throughput only in figures, and says the merged-block run will be repeated after Reth identified the cause
- Paradigm's 2024 comparisons with Geth v1.14.0 and Nethermind (sync time, database size, RPC latency) are charts, and the text states only that the results are state of the art; Reth 2.0's 1.7 gigagas per second figure is first-party and not a comparison
- Block-building latency depends heavily on the chain's workload; Base chose an expensive block range

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Geth (archival) Reth (archival) Improvement % Current Disk Usage 16.61TB 2.74TB 83.5% Weekly Disk Growth ~560GB ~50GB 91.1% Block Building p50 374ms 260ms 30.5% Block Building p95 1660ms 560ms 66.3% Block Building p99 2319ms 698ms 69.9% Block Building p999 3079ms 889ms 71.1% Provisioning New Node 15 hours 3 hours 80%
>
> — [base.org/blog/scaling-base-with-reth](https://www.base.org/blog/scaling-base-with-reth)

> Tests were run on an i3en.12xlarge The NVMes were RAID0’d together and formatted as EXT4 Blocks were then ingested via the replayor and the results were recorded. Both Reth and Geth were configured as archive nodes Geth was configured to use LevelDB and hashdb. 5,000 block range on Base mainnet (from 13087231 to 13092230), note this range was chosen due to having a large number of expensive blocks…
>
> — [base.org/blog/scaling-base-with-reth](https://www.base.org/blog/scaling-base-with-reth)

> Currently, OP Stack chains primarily use Geth , as it is the canonical OP Stack execution client.
>
> — [base.org/blog/scaling-base-with-reth](https://www.base.org/blog/scaling-base-with-reth)

> With the small blocks, the performance of Reth was slightly slower than Geth and Besu.
>
> — [nethermind.io/blog/getting-ethereum-ready-for-gigagas](https://www.nethermind.io/blog/getting-ethereum-ready-for-gigagas)

> While Besu and Geth improved their average processing performance, Reth interestingly experienced 2x performance degradation compared to the non-merged tests.
>
> — [nethermind.io/blog/getting-ethereum-ready-for-gigagas](https://www.nethermind.io/blog/getting-ethereum-ready-for-gigagas)

> EDIT: The issue has been reported to Reth and the root cause has been identified. Tests will be rerun once improvements to the tooling are implemented.
>
> — [nethermind.io/blog/getting-ethereum-ready-for-gigagas](https://www.nethermind.io/blog/getting-ethereum-ready-for-gigagas)

> Nethermind used modest hardware: an OVH Advance-2 class machine with over 2 TB of snapshot storage and standard CPU/RAM, to align with EIP-7870 and home-staker viability.
>
> — [nethermind.io/blog/getting-ethereum-ready-for-gigagas](https://www.nethermind.io/blog/getting-ethereum-ready-for-gigagas)

> We benchmark Reth (beta.1 & alpha.21), Geth (v1.14.0) and Nethermind (v1.25.4) nodes on Latitude c3.large bare metal instances .
>
> — [paradigm.xyz/2024/03/reth-beta](https://www.paradigm.xyz/2024/03/reth-beta)

> At the time of the benchmark, Reth outperforms the tested clients in all RPC queries.
>
> — [paradigm.xyz/2024/03/reth-beta](https://www.paradigm.xyz/2024/03/reth-beta)

> If you’re running on AWS or other cloud storage options, ensure you have >16K IOPS.
>
> — [paradigm.xyz/2024/06/reth-prod](https://www.paradigm.xyz/2024/06/reth-prod)

> Reth 2.0 achieves 1.7 Gigagas/s performance
>
> — [paradigm.xyz/2026/04/releasing-reth-2-0](https://www.paradigm.xyz/2026/04/releasing-reth-2-0)

</details>
